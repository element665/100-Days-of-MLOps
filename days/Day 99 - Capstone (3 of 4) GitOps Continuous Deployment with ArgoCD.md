Prompt

The xFusionCorp Industries MLOps team is building the GitOps deployment layer for their `fraud-detector` model server (an `nginx` stand-in — the rollout loop is image-agnostic). The server's Kubernetes manifests live in a Gitea repo, and ArgoCD should reconcile the cluster against that repo. The kind cluster, in-cluster Gitea with the seeded `mlops-deploy` repo, and ArgoCD are all in place, but no Application exists yet. Your task is to wire and drive the loop: complete `application.yaml`so ArgoCD tracks the `mlops-deploy` manifests and apply it, sync it to deploy the server, then roll a new image version by bumping the tag in the Gitea repo and syncing again.

  

The **Gitea UI** (port `3000`) and the **ArgoCD UI** (port `5000`) buttons at the top of the lab open the relevant UIs. Both accept ArgoCD `admin` / `adminadmin`, Gitea `gitops-admin` / `adminadmin`. Pre-staged state:

- Gitea repo `gitops-admin/mlops-deploy` contains `manifests/deployment.yaml` (image `nginx:1.25-alpine`) and `manifests/service.yaml` (NodePort `30080`, exposed on host `:8085`).
- ArgoCD is installed with the `mlops-deploy` repository already registered, but **no Application exists yet** — you create it.
- `/root/code/application.yaml` is a scaffold with three `TODO`s. Fill them so the Application tracks the repo:
    - repo URL: `http://gitea-http.gitea.svc.cluster.local:3000/gitops-admin/mlops-deploy.git`
    - manifests path: `manifests`
    - destination namespace: `default`

The target version is `nginx:1.27-alpine`. The end state must include:

- An ArgoCD Application `fraud-detector` exists and is `Synced` + `Healthy` (tests poll up to 240 s).
- `manifests/deployment.yaml` in the Gitea repo references `nginx:1.27-alpine`.
- The `fraud-detector` Deployment in `default` runs image `nginx:1.27-alpine`.
- `http://localhost:8085/` returns HTTP `200` from the running pod.

> The source of truth is the Gitea repo — the rollout runs through the Gitea web editor and the ArgoCD UI. Reference manifests also live under `/root/code/manifests/` for transparency, but edits to those local files are not tracked and will not roll out.

---

Solution

application.yaml (Original)

```yaml
# ArgoCD Application for the fraud-detector model server.
#
# Fill the three TODOs (see the task for the repo URL, manifests path,
# and target namespace), then apply it so ArgoCD reconciles the cluster
# against the mlops-deploy repo:
#   kubectl apply -n argocd -f /root/code/application.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: fraud-detector
  namespace: argocd
spec:
  project: default
  source:
    repoURL: ""        # TODO: the mlops-deploy repository's git URL
    targetRevision: HEAD
    path: ""           # TODO: the folder in the repo holding the manifests
  destination:
    server: https://kubernetes.default.svc
    namespace: ""      # TODO: the namespace the manifests deploy into
```

application.yaml (Updated)

```yaml
# ArgoCD Application for the fraud-detector model server.
#
# Fill the three TODOs (see the task for the repo URL, manifests path,
# and target namespace), then apply it so ArgoCD reconciles the cluster
# against the mlops-deploy repo:
#   kubectl apply -n argocd -f /root/code/application.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: fraud-detector
  namespace: argocd
spec:
  project: default
  source:
    repoURL: "http://gitea-http.gitea.svc.cluster.local:3000/gitops-admin/mlops-deploy.git"
    targetRevision: HEAD
    path: "manifests"
  destination:
    server: https://kubernetes.default.svc
    namespace: "default"
```

Deploy changes to the cluster

```shell
kubectl apply -n argocd -f /root/code/application.yaml
```

Open ArgoCD UI

![screenshot](<../screenshots/Screenshot Day 99 ArgoCD UI.png>)

Application shows `Missing` & `OutOfSync`

![screenshot](<../screenshots/Screenshot Day 99 outofsync.png>)

Synchronize  application 

![screenshot](<../screenshots/Screenshot Day 99 sync app.png>)

Application now shows `Healthy` & `Synced`

![screenshot](<../screenshots/Screenshot Day 99 app healthy.png>)

Open Gitea UI & login in using provided credentials

![screenshot](<../screenshots/Screenshot Day 99 Gitea UI.png>)

Navigate to the repo -> manifests -> deployment.yaml

![screenshot](<../screenshots/Screenshot Day 99 edit manifest.png>)

Update the image version by using Gitea's edit file option & bump image version to `nginx:1.27-alpine`

![screenshot](<../screenshots/Screenshot Day 99 bump image.png>)

Commit Changes "Update image version to nginx:1.27-alpine"

![screenshot](<../screenshots/Screenshot Day 99 commit changes.png>)

In ArgoCD UI after a refresh the Application now shows OutOfSync

![screenshot](<../screenshots/Screenshot Day 99 outofsync-2.png>)

Sync the app

![screenshot](<../screenshots/Screenshot Day 99 sync app-2.png>)

Application now shows `Healthy` & `Synced`

![screenshot](<../screenshots/Screenshot Day 99 final state.png>)

---
### Verification

Confirm an ArgoCD Application `fraud-detector` exists and is `Synced` + `Healthy`

```shell
TOKEN=$(curl -sk -X POST \
  'http://localhost:5000/api/v1/session' \
  -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"adminadmin"}' \
  | jq -r '.token')

curl -s -X GET \
  'http://localhost:5000/api/v1/applications/fraud-detector' \
  -H "Authorization: Bearer $TOKEN" \
  -H 'accept: application/json' \
  | jq '{name: .metadata.name, healthStatus: .status.health.status, syncStatus: .status.sync.status}'
```

Output

```json
{
  "name": "fraud-detector",
  "healthStatus": "Healthy",
  "syncStatus": "Synced"
}
```

Confirm `manifests/deployment.yaml` in the Gitea repo references `nginx:1.27-alpine`

```shell
deploy_contents=$(curl -s -u gitops-admin:adminadmin -X 'GET' -H "Accept: application/json" "http://localhost:3000/api/v1/repos/gitops-admin/mlops-deploy/contents/manifests%2Fdeployment.yaml" | jq -r '.content')

echo $deploy_contents | base64 -d | grep image:
```

Output

```shell
image: nginx:1.27-alpine
```

Confirm the `fraud-detector`Deployment in `default`runs image `nginx:1.27-alpine`

```shell
kubectl describe deployment fraud-detector -n default | grep Image:
```

Output

```shell
Image:         nginx:1.27-alpine
```

Confirm `http://localhost:8085/` returns HTTP `200`from the running pod

```shell
curl -si http://localhost:8085/ | grep HTTP/1.1
```

Output

```shell
HTTP/1.1 200 OK
```
