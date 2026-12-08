# home-cluster-gitops

GitOps repo for the single-node amd64 k3s server. It combines the k3s and MetalLB bootstrap from [home-rpi-k3s-cluster](https://github.com/philgladman/home-rpi-k3s-cluster) with the Argo CD apps from [home-rpi-ArgoCD-stack](https://github.com/philgladman/home-rpi-ArgoCD-stack).

The server is Ubuntu 24.04 at `10.88.0.200`. k3s runs with Traefik and the built-in service load balancer disabled. MetalLB hands out the LAN addresses. Argo CD deploys the apps.

Argo CD is not reading this repo yet. `master-app` and the child Applications still use `https://github.com/philgladman/home-rpi-ArgoCD-stack.git` at `single-node-amd`. Leave those values until the cutover to this repo.

## Layout

- `ansible/` is the old 4-Raspberry-Pi bootstrap. It is not the install procedure for this single amd64 node.
- `charts/` holds the vendored Helm charts. `charts/argo-cd` is chart 10.20.4, which is Argo CD v3.6.4.
- `kustomize/argocd/` is the Argo CD install, including KSOPS. It is applied with kubectl.
- `kustomize/apps/` is `master-app` and the child Applications.
- `kustomize/metallb/` is MetalLB v0.16.2 and the pool `10.88.0.201-10.88.0.210`.
- `kustomize/nginx-ingress/` is the ingress-nginx install that Argo CD manages, controller v1.9.6.
- The other `kustomize/` folders are the apps: `pihole`, `samba`, `wireguard`, `monitoring`, `mattermost`, and `nfs-driver`.
- `.sops.yaml` is the SOPS rule for the encrypted secrets.

## Step 1.) - Install k3s

- This node is the single amd64 server, not a Raspberry Pi. Ubuntu 24.04 is already installed.
- Install k3s without Traefik and without the built-in service load balancer. Pin the version you intend to run:

```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION="<version>" INSTALL_K3S_EXEC="server --disable traefik --disable servicelb" sh -
```

- Keep those disable flags in `/etc/rancher/k3s/config.yaml` so a later upgrade does not drop them.
- Copy the kubeconfig:

```bash
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown "$USER":"$USER" ~/.kube/config
export KUBECONFIG=~/.kube/config
```

- Install Helm if it is not already installed. Helm is used to render the charts into the `release.yaml` files.

## Step 2.) - Install MetalLB

- The address pool is already set in `kustomize/metallb/metallb-ip-pool.yaml` to `10.88.0.201-10.88.0.210`. Those addresses must stay outside DHCP.
- `kustomize/metallb/metallb-deployment.yaml` is the MetalLB v0.16.2 native manifest.
- Install MetalLB with:

```bash
kubectl apply -k kustomize/metallb/.
```

- If the apply fails because the CRDs are not ready yet, run the same command again.
- Do not apply `kustomize/` as a whole to install MetalLB. That root also includes `apps/`.
- Pi-hole DNS uses `10.88.0.202`. The ingress uses `10.88.0.203`.

## Step 3.) - ingress-nginx

- Do not install ingress-nginx by hand, and do not use the old bootstrap copy. That copy was controller v1.5.1 running as a DaemonSet.
- Argo CD deploys `kustomize/nginx-ingress`. That install is controller v1.9.6, a Deployment, with snippet annotations off.
- Samba is reached through ingress-nginx on TCP ports 139 and 445.
- ingress-nginx stays until it is replaced by Istio ambient mode in this repo.

## Step 4.) - Storage for the apps

- The local volumes are under `/volumes/ssd-1`:
  - Samba: `/volumes/ssd-1/nas-vol`
  - Pi-hole: `/volumes/ssd-1/pihole-vol`
  - WireGuard: `/volumes/ssd-1/wireguard-vol`
  - Grafana: `/volumes/ssd-1/grafana`
  - Mattermost: `/volumes/ssd-1/mattermost-vol`
- These PersistentVolumes select nodes with `kubernetes.io/os=linux`. They do not require the old `disk=disk1` label.
- Cluster backups, when taken, go under `/volumes/hdd-1`.

## Step 5.) - Turn off systemd-resolved for Pi-hole

- On Ubuntu, check whether systemd-resolved is using port 53: `sudo lsof -i :53`.
- If it is, set `DNSStubListener=no` in `/etc/systemd/resolved.conf`, then restart systemd-resolved or reboot.
- Point `/etc/resolv.conf` at the resolved stub or at Pi-hole, depending on how this node is already configured. Do not replace a working resolver without checking it first.
- Confirm systemd-resolved is no longer using port 53: `sudo lsof -i :53`.

## Step 6.) - Clone this repo

- Clone this repo. It is the repo that will hold the cluster config:

```bash
git clone https://github.com/philgladman/home-cluster-gitops.git
cd home-cluster-gitops
```

## Step 7.) - Install tools

- Install `sops`, `gpg`, and `ksops`.
- On macOS these can be installed with Homebrew. On Ubuntu, install the same three tools from their release packages.

## Step 8.) - Configure SOPS

- The SOPS key is already recorded in `.sops.yaml`, and the cluster already has it as the `sops-gpg` secret in the `argocd` namespace. Do not generate a new key for the running cluster.
- For a rebuild, generate a GPG key, create the `argocd` namespace from `kustomize/argocd/argocd-ns.yaml`, and import the secret key:

```bash
gpg --export-secret-keys --armor "<key-id>" |
kubectl create secret generic sops-gpg \
  --namespace=argocd \
  --from-file=sops.asc=/dev/stdin
```

- Put that key fingerprint in `.sops.yaml`.
- Edit encrypted files with `sops <file>`. Do not commit a decrypted secret.

## Step 9.) - Deploy Argo CD

- Argo CD is not self-managed. `kustomize/argocd/release.yaml` is a helm template of `charts/argo-cd`, rendered with `kustomize/argocd/values.yaml`.
- Deploy it with:

```bash
kubectl apply -k kustomize/argocd/.
```

- To render it again:

```bash
helm template argocd charts/argo-cd -f kustomize/argocd/values.yaml --include-crds --debug > kustomize/argocd/release.yaml
```

- KSOPS is `viaductoss/ksops:v4.5.1`. The init container command is `/usr/local/bin/ksops install /custom-tools`. That image has no shell.

## Step 10.) - NFS driver

- The NFS app is not deployed. `nfs-app.yaml` is commented out in `kustomize/apps/child-apps/kustomization.yaml`.
- `kustomize/nfs-driver/kube-nfs-server.yaml` still uses the arm image `itsthenetwork/nfs-server-alpine:11-arm`. Do not enable that app on this amd64 node until that image is replaced.

## Step 11.) - Configure Samba

- The Samba credentials are already encrypted in `kustomize/samba/smb-credentials.enc.yaml`.
- To change them, edit that file with `sops kustomize/samba/smb-credentials.enc.yaml`.
- The volume path is `/volumes/ssd-1/nas-vol`.

## Step 12.) - Configure Pi-hole

- The Pi-hole password is already encrypted in `kustomize/pihole/pihole-credentials.enc.yaml`. Edit it with `sops` if it needs to change.
- Local DNS names for Argo CD, Grafana, and Pi-hole are in `kustomize/pihole/custom.list`, and they point at the ingress address `10.88.0.203`:

```text
10.88.0.203 argocd.phils-home.com
10.88.0.203 grafana.phils-home.com
10.88.0.203 pihole.phils-home.com
```

- The Pi-hole DNS LoadBalancer services use `10.88.0.202`.
- Pi-hole's timezone is `America/New_York`.
- Pi-hole uses a cloudflared sidecar for DNS over HTTPS.

## Step 13.) - Configure Grafana

- The Grafana credentials are already encrypted in `kustomize/monitoring/grafana-credentials.enc.yaml`. Edit them with `sops` if they need to change.

## Step 14.) - Configure WireGuard

### Dynamic DNS

- WireGuard needs a name that follows the public IP. The existing setup uses Dynu.
- The Dynu URL is stored encrypted in `kustomize/wireguard/host-url.enc.yaml`. Edit it with `sops` if it needs to change.

### WireGuard settings

- Peer and network settings are in `kustomize/wireguard/wireguard-cm.yaml`.
- `PEERDNS` is set to the Pi-hole cluster IP.
- On the router, forward UDP port 51820 to the WireGuard service address. That address is known after the apps are deployed.

## Step 15.) - Commit changes

- The Application manifests still point at `home-rpi-ArgoCD-stack`, branch `single-node-amd`. Do not change `repoURL` or `targetRevision` until the cutover.
- Confirm the secret files are still encrypted:
  - `kustomize/samba/smb-credentials.enc.yaml`
  - `kustomize/pihole/pihole-credentials.enc.yaml`
  - `kustomize/monitoring/grafana-credentials.enc.yaml`
  - `kustomize/wireguard/host-url.enc.yaml`
  - `kustomize/mattermost/postgresql/credentials.enc.yaml`
- Commit on a branch and open a pull request. Do not push to `main`.

## Step 16.) - Deploy apps

- The live Applications are still synced from `home-rpi-ArgoCD-stack`. Do not apply this repo's `kustomize/apps` to the cluster until the cutover.
- After the cutover, the app-of-apps root is applied with `kubectl apply -k kustomize/apps/parent-app`.
- Pi-hole DNS is `10.88.0.202`. The router or the clients use that address as DNS.

## Step 17.) - Finish WireGuard setup

- Forward UDP port 51820 to the WireGuard service IP:

```bash
kubectl get svc -n wireguard wireguard -o jsonpath='{.status.loadBalancer.ingress[].ip}'
```

- The WireGuard container logs contain a QR code for each peer:

```bash
kubectl logs -n wireguard "$(kubectl get pods -n wireguard -o jsonpath='{.items[].metadata.name}')"
```

- In the WireGuard app, add a tunnel from that QR code.

## Misc

- Grafana admin password:

```bash
kubectl get secret --namespace monitoring loki-stack-grafana-credentials -o jsonpath="{.data.admin-password}" | base64 --decode; echo
```

- Argo CD admin password:

```bash
kubectl get secret --namespace argocd argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 --decode; echo
```

- To refresh the MetalLB manifest, download the native manifest for the chosen release. Do not use the FRR manifest, and do not go back to v0.14.3:

```bash
curl -fsSL -o kustomize/metallb/metallb-deployment.yaml \
  https://raw.githubusercontent.com/metallb/metallb/v0.16.2/config/manifests/metallb-native.yaml
```
