# K8S setup with k0s, Cilium and ArgoCD

## Important notes

- k0s is bound to your server's IP. Therefore, ensure your IP is static. See https://github.com/k0sproject/k0s/issues/3450 for more info.

## Base setup on cluster node

1. Cluster node: Ensure system is up-to-date

```bash
sudo apt-get update
sudo apt-get dist-upgrade -y
sudo reboot
```

2. Local machine: Setup basics

```bash
ansible-playbook k8s_host.yml --limit kubo-k8s
```

3. Cluster node

```bash
# Install kubectl (optional, "k0s kubectl" also works)
sudo curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

# Install k0s CLI
curl -sSLf https://get.k0s.sh | sudo sh

# Generate k0s config
k0s config create \
  | yq ".spec.api.sans = [\"${HOSTNAME:?}.jensw.eu\"]" \
  | yq '.spec.network.kubeProxy.disabled = true' \
  | yq '.spec.network.provider = "custom"' \
  > k0s.yaml

# Install k0s
sudo k0s install controller --single --start --config k0s.yaml

# Generate kubeconfig
mkdir -p ~/.kube
sudo k0s kubeconfig admin > ~/.kube/config

# Install Cilium CLI
CILIUM_CLI_VERSION=$(curl -s https://raw.githubusercontent.com/cilium/cilium-cli/main/stable.txt)
CLI_ARCH=amd64
if [ "$(uname -m)" = "aarch64" ]; then CLI_ARCH=arm64; fi
curl -L --fail --remote-name-all https://github.com/cilium/cilium-cli/releases/download/${CILIUM_CLI_VERSION}/cilium-linux-${CLI_ARCH}.tar.gz{,.sha256sum}
sha256sum --check cilium-linux-${CLI_ARCH}.tar.gz.sha256sum
sudo tar xzvfC cilium-linux-${CLI_ARCH}.tar.gz /usr/local/bin
rm cilium-linux-${CLI_ARCH}.tar.gz{,.sha256sum}

# Install Cilium on k0s
cilium install --set bgpControlPlane.enabled=true

# Wait for the install to finish
cilium status --wait

# Enable Hubble
cilium hubble enable

# Test connectivity
cilium connectivity test
cilium connectivity test --cleanup
```

## Finish setup on local machine

These instructions assume `kubectl`, `helm` and `argocd` CLI tools are installed locally.

1. Get and merge the kubeconfig file

```bash
K8S_HOST=kubo-k8s
mkdir -p ~/.kube/configs
ssh ${K8S_HOST:?} -T "cat ~/.kube/config" | yq "
  .clusters[].name = \"${K8S_HOST:?}\" |
  .users[].name = \"${K8S_HOST:?}\" |
  .contexts[].name = \"${K8S_HOST:?}\" |
  .contexts[].context.cluster = \"${K8S_HOST:?}\" |
  .contexts[].context.user = \"${K8S_HOST:?}\"
" > ~/.kube/configs/${K8S_HOST:?}
bash -c 'export KUBECONFIG=$(echo ~/.kube/configs/* | tr " " ":"); kubectl config view --flatten > ~/.kube/config'
kubectl config use-context ${K8S_HOST:?}
```

2. Setup ArgoCD

```bash
# Install ArgoCD
helm repo add argo https://argoproj.github.io/argo-helm
helm install argocd argo/argo-cd -f values/argocd-public.yml --set-string "global.domain=argocd.${K8S_HOST:?}.jensw.eu" --create-namespace -n argo
kubectl -n argo get secret argocd-initial-admin-secret -o jsonpath="{.data}" | jq 'map_values(@base64d)'

# Configure public app-of-apps
kubectl config set-context --current --namespace=argo
argocd app create root-public \
    --core \
    --dest-namespace argo \
    --dest-server https://kubernetes.default.svc \
    --repo https://github.com/JenswBE/setup.git \
    --path server/k8s/gitops/root-public \
    --revision main \
    --helm-set clusterName=${K8S_HOST:?}
argocd app sync root-public --core
```

3. Configure a global webhook in Forgejo pointing to `https://ARGOCD_HOST/api/webhook` (See [ArgoCD webhook docs](https://argo-cd.readthedocs.io/en/stable/operator-manual/webhook/) for more info).

## Based on

- https://docs.k0sproject.io/stable/install/
- https://docs.cilium.io/en/latest/installation/k0s/
