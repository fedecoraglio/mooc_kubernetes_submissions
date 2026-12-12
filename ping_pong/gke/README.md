# Exercise 3.1 — Ping-pong on GKE with an external LoadBalancer

**Status: Infrastructure as code prepared, not deployed or validated in GKE.**
The local k3d configuration under `ping_pong/manifests` stays unchanged.

## Why an overlay?

- `../kustomization.yml` assembles the existing Deployment, ConfigMap, internal Service, PostgreSQL Service, and StatefulSet.
- `loadbalancer.yml` adds a new externally facing `LoadBalancer` Service without modifying the internal `ping-pong-svc` used by Log output.
- `postgres-storage-patch.yml` replaces k3d's `local-path` storage with GKE's `standard-rwo` and requests 10Gi for PostgreSQL.
- The image `ping-pong:1.3` is a local-development image. It **must be replaced with an image accessible to GKE** before deployment.

No credentials or real cloud project identifiers are committed to this repo.

## Render and review locally (no cloud account required)

From the repository root:

```powershell
kubectl kustomize ping_pong/gke
```

This only renders Kubernetes YAML: it does not deploy anything.

## Deploy later (requires a GKE cluster and billing)

Prerequisites: `gcloud`, Docker, `kubectl`, an authenticated GKE account/project, and permissions for Artifact Registry. Use an existing GKE cluster, or create one following the [GKE quickstart](https://cloud.google.com/kubernetes-engine/docs/deploy-app-cluster). Confirm the current context is a **GKE cluster**, not `k3d` or `kind`.

The following PowerShell commands assume the project is already selected through `gcloud config set project PROJECT_ID`. Run from the repository root:

```powershell
$ProjectId = (gcloud config get-value project).Trim()
$Region = "europe-west1"
$RegistryHost = "$Region-docker.pkg.dev"
$Image = "$RegistryHost/$ProjectId/dwk-images/ping-pong:1.3"

gcloud services enable artifactregistry.googleapis.com
gcloud artifacts repositories create dwk-images --repository-format=docker --location=$Region
gcloud auth configure-docker $RegistryHost

docker build -t ping-pong:1.3 ./ping_pong
docker tag ping-pong:1.3 $Image
docker push $Image
```

**Check cluster and storage first** (GKE typically offers `standard-rwo`; the overlay expects that class):

```powershell
kubectl config current-context
kubectl get storageclass standard-rwo
kubectl create namespace exercises --dry-run=client -o yaml | kubectl apply -f -
```

Create the database password Secret once in that cluster; **do not commit passwords**:

```powershell
$DbPassword = [guid]::NewGuid().ToString('N')
kubectl create secret generic ping-pong-db-secret -n exercises --from-literal="POSTGRES_PASSWORD=$DbPassword"
```

Render the overlay and substitute the published image **without changing tracked files**:

```powershell
$Yaml = kubectl kustomize ping_pong/gke | Out-String
if ($LASTEXITCODE -ne 0) { throw "Kustomize rendering failed" }
if (-not $Yaml.Contains('image: ping-pong:1.3')) { throw "Expected image not found" }
$Yaml = $Yaml.Replace('image: ping-pong:1.3', "image: $Image")
$Yaml | kubectl apply -f -

kubectl rollout status statefulset/ping-pong-postgres -n exercises
kubectl rollout status deployment/ping-pong -n exercises
kubectl get svc ping-pong-public -n exercises
```

After `ping-pong-public` has an `EXTERNAL-IP`, check:

```powershell
curl.exe http://EXTERNAL_IP/pingpong
curl.exe http://EXTERNAL_IP/count
```

The counter starts from a new PostgreSQL volume; this example does not migrate local k3d data. The Service provides direct public HTTP access **for learning purposes only**; use network restrictions and authentication before using this pattern for sensitive workloads.

## Costs and cleanup

GKE nodes, Persistent Disks and load balancers can incur costs. When finished, delete the public Service and other project resources and review cloud disks and external IPs. Deleting a StatefulSet does **not necessarily delete its PVC**, and deleting a cluster can leave some chargeable resources behind.

## Portability

The application and base Kubernetes resources remain independent of a provider. On AWS EKS, create a separate overlay that selects an EBS StorageClass (for example `gp3` if installed), publishes the image to ECR or another accessible registry, and uses an appropriate public/internal LoadBalancer Service.
