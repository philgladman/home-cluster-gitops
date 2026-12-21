# Agent rules for home-cluster-gitops

Conventions for anyone (human or agent) changing this repo.

## Workflow

- Work only in the repo owner's personal GitHub account. Never read, write, or otherwise touch repos in the repo owner's work GitHub organization.
- Work only on feature branches. Open a pull request to `main`. The repo owner reviews and merges it.
- Never push to `main`, never merge, and never force-push.
- Commits must be GPG-signed and show as Verified on GitHub.
- Match the existing commit message style: a short lowercase sentence, such as `update metallb to 0.16.2`. Keep commits small and logical.
- Ask the repo owner before writing to this repo. Use a token scoped to this repo only. Never print a token or any other secret, and never commit `.env`.
- `main` is protected: a pull request is required, signed commits are required, force-push is blocked, and deletion is blocked.

## Layout

- `ansible/` holds the node bootstrap playbooks. The files currently in this folder are the old 4-Raspberry-Pi install. Do not treat them as the single-node amd64 procedure, and do not run them as-is.
- `charts/` holds the vendored Helm charts: `argo-cd`, `monitoring`, `nginx-ingress`, and `mattermost-operator`.
- `kustomize/argocd/` is the Argo CD install, including KSOPS. It is rendered from `charts/argo-cd` and applied with kubectl. Argo CD does not manage itself.
- `kustomize/apps/` is the app-of-apps root (`parent-app`, which is `master-app`) and the child Applications.
- `kustomize/<app>/` is one folder per app: `metallb`, `nginx-ingress`, `pihole`, `samba`, `wireguard`, `monitoring`, `mattermost`, and `nfs-driver`.
- `.sops.yaml` at the repo root is the SOPS creation rule. Keep it there.

## Cluster facts

- This repo is for one amd64 k3s server on Ubuntu 24.04, at 10.88.0.200.
- k3s is installed with Traefik and the built-in service load balancer disabled.
- MetalLB is v0.16.2, in L2 mode, with pool `10.88.0.201-10.88.0.210`. It is applied by hand from `kustomize/metallb`. Do not replace that manifest with an older MetalLB release.
- Pi-hole DNS is `10.88.0.202`. The ingress address is `10.88.0.203`.
- Argo CD manages the ingress-nginx Deployment in `kustomize/nginx-ingress`. It runs controller v1.15.1 with snippet annotations disabled and routes Samba on TCP ports 139 and 445.
- ingress-nginx stays until it is replaced by Istio ambient mode. That replacement happens in this repo, through Argo CD. Do not remove ingress-nginx before that change.
- Argo CD runs v3.6.7. It is installed from chart 10.20.4 (appVersion v3.6.4), which is still pinned, but `global.image.tag` in `kustomize/argocd/values.yaml` overrides the image tag to v3.6.7 for the Dec 15, 2026 advisories GHSA-32j2-vqvw-hj3m and GHSA-43vj-mr2c-f2gw. The `import-gpg-key` init container follows the repo-server image through the chart template. The TODO next to the override means removing the override and bumping the chart once an argo-cd chart release ships appVersion v3.6.7 or later. The KSOPS init container uses `viaductoss/ksops:v4.5.1` and the command `/usr/local/bin/ksops install /custom-tools`. That image is distroless, so do not use a shell command.
- `master-app` and the child Application manifests use `repoURL: https://github.com/philgladman/home-cluster-gitops.git` and `targetRevision: main`.
- `nfs-app` is present and commented out in `kustomize/apps/child-apps/kustomization.yaml`. Leave it commented out unless the repo owner asks to enable it.
- Secrets stay SOPS-encrypted. Never commit a decrypted secret, a kubeconfig, or the k3s node token.

## Applying manifests

- Do not apply `kustomize/` as a whole when the goal is only MetalLB. Apply `kustomize/metallb` directly.
- On a fresh setup, wait for Argo CD to be ready, then run `kubectl apply -k kustomize/apps/parent-app`. Argo CD syncs the enabled child Applications through `master-app`.
- Do not apply `kustomize/nginx-ingress` by hand. Argo CD deploys it.
- Apply Argo CD with `kubectl apply --server-side --force-conflicts -k kustomize/argocd/`. Plain `kubectl apply` fails because the ApplicationSet CRD exceeds the annotation size limit.
- Regenerating a rendered release uses helm template, for example `helm template argocd charts/argo-cd -n argocd -f kustomize/argocd/values.yaml --include-crds > kustomize/argocd/release.yaml`. Use Helm 3 and keep `-n argocd`; without them the output does not match the committed `kustomize/argocd/release.yaml` byte for byte.
