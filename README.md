# Example Voting App Helm Chart

This repository contains an umbrella Helm chart for the Example Voting App. It packages the application as separate subcharts so the shared app logic stays reusable while each component remains independently configurable.

## Chart Layout

```text
example-voting-app-helm-chart/
	Chart.yaml
	values.yaml
	values-dev.yaml
	values-staging.yaml
	values-prod.yaml
	charts/
		common/
			Chart.yaml
			templates/_helpers.tpl
		db/
		redis/
		vote/
		result/
		worker/
```

The `common` chart is a library chart that holds shared naming and label helpers. The five application subcharts map directly to the Kubernetes manifests in `example-voting-app/k8s-specifications`.

## Components

- `db` deploys PostgreSQL and exposes it as an internal `ClusterIP` service named `db`.
- `redis` deploys Redis and exposes it as an internal `ClusterIP` service named `redis`.
- `vote` deploys the Python voting UI and exposes it as a `NodePort` service on `31000` by default.
- `result` deploys the Node.js results UI and exposes it as a `NodePort` service on `31001` by default.
- `worker` deploys the background worker and does not create a service.

The application code expects the service names `db` and `redis`, so the chart keeps those names by default. If you change them, you will also need to update the application code or inject matching DNS names another way.

## Configuration

The main tunables are:

- `replicaCount` for each component
- `image.repository`, `image.tag`, and `image.pullPolicy`
- `resources.requests` and `resources.limits`
- `service.type`, `service.port`, `service.targetPort`, and `service.nodePort`
- `vote.env.OPTION_A` and `vote.env.OPTION_B`
- `db.credentials.*` for the Postgres secret values
- `storage.type` for `db` and `redis` (`emptyDir` or `pvc`)

Environment-specific overlays are provided in:

- `values-dev.yaml`
- `values-staging.yaml`
- `values-prod.yaml`

Use these files as overlays when installing to different clusters.

## Local Setup (Helm + Kubernetes)

If you want to test this chart locally, install Helm and connect to a local Kubernetes cluster first.

### 1. Install Helm

On macOS (Homebrew):

```shell
brew update
brew install helm
helm version
```

Other platforms:

- Linux: use your distro package manager or the official install script from Helm docs.
- Windows: use `choco install kubernetes-helm` or `winget install Helm.Helm`.

### 2. Install kubectl

```shell
brew install kubectl
kubectl version --client
```

### 3. Start a Local Kubernetes Cluster

Choose one option:

- Docker Desktop Kubernetes (easiest on macOS): enable Kubernetes in Docker Desktop settings.
- kind:

```shell
brew install kind
kind create cluster --name vote-local
kubectl cluster-info
```

- minikube:

```shell
brew install minikube
minikube start
kubectl cluster-info
```

### 4. Verify Helm Can Reach the Cluster

```shell
kubectl get nodes
helm list -A
```

If `kubectl get nodes` returns nodes and no errors, your local setup is ready.

### 5. Local Test Installation

From this chart directory:

```shell
helm dependency update
helm lint .
helm install vote-app-local . -f values-dev.yaml --namespace voting-app --create-namespace
kubectl get pods -n voting-app
kubectl get svc -n voting-app
```

Open the apps locally using port-forward:

```shell
kubectl port-forward -n voting-app svc/vote 8080:8080
kubectl port-forward -n voting-app svc/result 8081:8081
```

- Vote UI: http://localhost:8080
- Result UI: http://localhost:8081

Clean up:

```shell
helm uninstall vote-app-local -n voting-app
kubectl delete namespace voting-app
```

## Installation

From this directory:

```shell
helm lint .
helm template vote-app . -f values-dev.yaml
helm upgrade --install vote-app . -f values-dev.yaml
```

If you want to use a different environment file:

```shell
helm upgrade --install vote-app . -f values-prod.yaml
```

## Testing & Development

### Quick Template Preview (No Cluster Needed)

Preview the rendered manifests without deploying:

```shell
# Render umbrella chart
helm template vote-app . -f values-dev.yaml

# Render individual subchart (e.g., db)
cd charts/db
helm template my-db .
```

### Lint the Chart

Check for YAML syntax errors and Helm best practices:

```shell
helm lint .

# For verbose output
helm lint . -v
```

### Dry-Run Install (Simulate Deployment)

Simulate installation without creating actual resources:

```shell
# Umbrella chart (recommended, has all dependencies)
helm install vote-app . --dry-run=client --debug -f values-dev.yaml

# Individual subchart (requires Chart.lock from parent)
cd charts/db
helm dependency update  # Update dependencies first
helm install my-db . --dry-run=client --debug
```

**Note:** Each subchart depends on the `common` library chart. When testing subcharts individually, run `helm dependency update` first to fetch the common helpers locally.

### Test with Different Value Files

Create and test custom values:

```shell
# Test ephemeral storage (emptyDir)
helm template my-db charts/db/ | grep -A 5 "volumes:"

# Test with PVC
helm template my-db charts/db/ --set storage.type=pvc | grep -A 10 "persistentVolumeClaim:"

# Test custom image version
helm template my-db charts/db/ --set image.tag=14-alpine | grep "image:"

# Test environment-specific configs
helm template vote-app . -f values-prod.yaml | grep "replicas:"
```

### Validate Rendered YAML

Ensure the output is valid Kubernetes:

```shell
# Check if valid Kubernetes manifests
helm template vote-app . | kubectl apply --dry-run=client -f -

# View specific resource types
helm template vote-app . | grep -A 50 "kind: Deployment"
helm template vote-app . | grep -A 20 "kind: Service"
helm template vote-app . | grep -A 15 "kind: Secret"
```

### Full Development Loop

Typical workflow when modifying the chart:

```shell
# 1. Make changes to templates or values
nano charts/db/values.yaml
nano charts/db/templates/deployment.yaml

# 2. Quick validation
helm lint charts/db/

# 3. Update dependencies
cd charts/db
helm dependency update

# 3b. Preview changes
helm template test-db . > /tmp/manifest-new.yaml

# 4. Full dry-run
helm install test-db . --dry-run=client=client --debug

# 5. Deploy to test cluster
helm install test-db charts/db/ --namespace test
kubectl get all -n test
helm uninstall test-db -n test
```

### Test Against Real Cluster

If you have a Kubernetes cluster running:

```shell
# Install
helm install vote-app . --namespace voting-app --create-namespace

# Watch rollout
kubectl rollout status deployment/db -n voting-app
kubectl rollout status deployment/redis -n voting-app

# Check pod status
kubectl get pods -n voting-app
kubectl logs -n voting-app -l app.kubernetes.io/name=db

# Verify services
kubectl get svc -n voting-app

# Check secrets
kubectl get secrets -n voting-app
kubectl get secret db-credentials -n voting-app -o yaml

# Port forward to test
kubectl port-forward -n voting-app svc/db 5432:5432

# Uninstall
helm uninstall vote-app -n voting-app
```

### Testing Individual Subcharts

Test each subchart independently before testing the umbrella chart:

```shell
# Test db subchart
cd charts/db
helm lint .
helm template db . | kubectl apply --dry-run=client -f -

# Test redis subchart
cd ../redis
helm lint .
helm template redis . | kubectl apply --dry-run=client -f -

# Then test umbrella
cd ../..
helm lint .
helm template vote-app . -f values-prod.yaml | kubectl apply --dry-run=client -f -
```

## Usage

After installation, the application is available through the two NodePort services:

- `vote` on port `31000`
- `result` on port `31001`

To uninstall:

```shell
helm uninstall vote-app
```

## Best-Practice Notes

- The chart follows Helm naming and label conventions through the shared library chart.
- Application-specific manifests are split into subcharts instead of being packed into a single monolithic template folder.
- Values are separated by component so you can scale and tune each service independently.
- Database credentials are stored in a Secret instead of being hardcoded directly in the Deployment.
- The current app is still a demo workload, so Redis and the database remain ephemeral by default unless you switch storage to `pvc`.

## Reference
- https://github.com/andredesousa/helm-best-practices
- https://helm.sh/docs/chart_best_practices/
