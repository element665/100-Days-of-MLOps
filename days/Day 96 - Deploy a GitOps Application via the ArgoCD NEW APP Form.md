Prompt

The xFusionCorp Industries ML platform team is adopting GitOps for their Kubernetes workloads: every deployable resource lives in a git repo, and ArgoCD keeps the cluster reconciled against that repo. ArgoCD v3.3.6 is already running on the `mlops` kind cluster and the UI is reachable on port `5000`. Your task is to use the UI to create an Application named `guestbook`pointing at the canonical `argoproj/argocd-example-apps` guestbook path—a small stand-in workload, since the GitOps reconcile loop you are practising is model-agnostic—sync it, and confirm that the cluster matches the repo.

  

ArgoCD is running on the `mlops` kind cluster and its UI is exposed via the **ArgoCD UI** button at the top of the lab (port `5000`); log in as `admin` / `admin`. From the UI, create an Application named `guestbook` (project `default`) that tracks the `guestbook` path of `https://github.com/argoproj/argocd-example-apps` at revision `HEAD`, deploying to the `default`namespace of `https://kubernetes.default.svc`. Enable automatic sync so ArgoCD reconciles the cluster to the repo without manual syncing, then confirm the app converges.

The end state must include:

- `GET /api/v1/applications/guestbook` (after auth) returns an Application.
- `spec.source.repoURL` resolves to `https://github.com/argoproj/argocd-example-apps`.
- `spec.source.path == "guestbook"`.
- `status.sync.status == "Synced"` AND `status.health.status == "Healthy"` (tests poll up to 240 s).

> GitOps is declarative deployment with git as the source of truth: you describe the desired cluster state in a repo, and ArgoCD's controller loop reconciles the real cluster to match. Automatic sync + self-heal means any drift (a teammate `kubectl delete`ing a pod, say) is corrected within one reconciliation cycle without a human clicking a button.

---

Solution

Confirm cluster exists

```shell
kind get clusters
```

Output

```shell
mlops
```

Open ArgoCD UI and login with provided creditenials

![screenshot](<../screenshots/Screenshot Day 96 ArgoCD UI.png>)

Select the `+ NEW APP` button from the top left 

![screenshot](<../screenshots/Screenshot Day 96 new app.png>)

Configure the new app as lab states

```
GENERAL
---
	Application Name: guestbook
	Project Name: default
	SYNC POLICY: Automatic
SOURCE
---
	Repository URL: https://github.com/argoproj/argocd-example-apps
	Revision: HEAD
	Path: guestbook
DESTINATION
---
	Cluster URL: https://kubernetes.default.svc
	Namespace: default
```

![screenshot](<../screenshots/Screenshot Day 96 app config 1.png>)

![screenshot](<../screenshots/Screenshot Day 96 app config 2.png>)

App is created and deployed successfully in ArgoCD UI

![screenshot](<../screenshots/Screenshot Day 96 created.png>)


Confirm app is available in the cluster default namespace

```shell
kubectl get pods
```

Output

```shell
NAME                            READY   STATUS    RESTARTS   AGE
guestbook-ui-85db984648-d8twk   1/1     Running   0          67s
```

---
### Verification

Get a session token for the API

```shell
TOKEN=$(curl -s -X POST http://localhost:5000/api/v1/session \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin"}' | jq -r '.token')
```

`GET /api/v1/applications/guestbook` (after auth) returns an Application

```shell
curl -s -H "Authorization: Bearer $TOKEN"   http://localhost:5000/api/v1/applications/guestbook | jq '.metadata.name'
```

Output

```shell
"guestbook"
```

Confirm lab's end state

```shell
curl -s -H "Authorization: Bearer $TOKEN" \
  http://localhost:5000/api/v1/applications/guestbook | jq '{
    name: .metadata.name,
    repoURL: .spec.source.repoURL,
    path: .spec.source.path,
    sync: .status.sync.status,
    health: .status.health.status
  }'
```

Output

```json
{
  "name": "guestbook",
  "repoURL": "https://github.com/argoproj/argocd-example-apps",
  "path": "guestbook",
  "sync": "Synced",
  "health": "Healthy"
}
```
