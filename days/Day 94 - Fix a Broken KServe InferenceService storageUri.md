Prompt

The xFusionCorp Industries ML platform team has established KServe on their Kind cluster and deployed a `fraud-detector` InferenceService, which is backed by a PVC-mounted Scikit-learn model. However, the InferenceService is not reaching a `Ready` state, as the predictor pod remains in `Pending`. Please investigate the cause of this issue and rectify the manifest located at `/root/code/k8s/inference-service.yaml` to ensure that the InferenceService transitions to `Ready`. After making the necessary adjustments, confirm that the predictor can successfully serve a prediction.

  

KServe is installed on a kind cluster, and a `fraud-detector`InferenceService has been deployed — but it never reaches `Ready` and its predictor pod stays `Pending`. Inspect the predictor pod to see what is blocking it:

```
kubectl describe pod -l serving.kserve.io/inferenceservice=fraud-detector
```

The end state must include:

- `kubectl get isvc fraud-detector` shows the InferenceService.
- `spec.predictor.model.storageUri` references a PVC that exists in the namespace.
- `.status.conditions[?(@.type=="Ready")].status == True` (tests poll up to 360 s).
- A prediction request to the predictor's `/v1/models/fraud-detector:predict` returns a JSON `predictions` array.

> KServe's `pvc://` storage scheme mounts the named PVC into the predictor pod at `/mnt/models` and lets the runtime read model artefacts from there. The reference must name a PVC that exists in the InferenceService's namespace.

---

Solution

inference-service.yaml (Original)

```yaml
apiVersion: serving.kserve.io/v1beta1
kind: InferenceService
metadata:
  name: fraud-detector
  annotations:
    serving.kserve.io/deploymentMode: "RawDeployment"
spec:
  predictor:
    minReplicas: 1
    maxReplicas: 1
    model:
      modelFormat:
        name: sklearn
      # storageUri bug: the real PVC is named `model-storage`.
      storageUri: "pvc://models-storage/"

```

`storageUri` is incorrect set to pvc://models-storage/ instead of model-storage

```yaml
apiVersion: serving.kserve.io/v1beta1
kind: InferenceService
metadata:
  name: fraud-detector
  annotations:
    serving.kserve.io/deploymentMode: "RawDeployment"
spec:
  predictor:
    minReplicas: 1
    maxReplicas: 1
    model:
      modelFormat:
        name: sklearn
      # storageUri bug: the real PVC is named `model-storage`.
      storageUri: "pvc://model-storage/"
```

Inspect the predictor pod as lab states before we apply the update

```shell
kubectl describe pod -l serving.kserve.io/inferenceservice=fraud-detector
```

Output

```shell
Name:             fraud-detector-predictor-7fdc8bf8db-fthsw
Namespace:        default
Priority:         0
Service Account:  default
Node:             <none>
Labels:           app=isvc.fraud-detector-predictor
                  component=predictor
                  pod-template-hash=7fdc8bf8db
                  serving.kserve.io/inferenceservice=fraud-detector
Annotations:      internal.serving.kserve.io/storage-initializer-sourceuri: pvc://models-storage/
                  prometheus.kserve.io/path: /metrics
                  prometheus.kserve.io/port: 8080
                  serving.kserve.io/deploymentMode: RawDeployment
                  serving.kserve.io/enable-metric-aggregation: false
                  serving.kserve.io/enable-prometheus-scraping: false
Status:           Pending
IP:               
IPs:              <none>
Controlled By:    ReplicaSet/fraud-detector-predictor-7fdc8bf8db
Containers:
  kserve-container:
    Image:      kserve/sklearnserver:v0.14.1
    Port:       <none>
    Host Port:  <none>
    Args:
      --model_name=fraud-detector
      --model_dir=/mnt/models
      --http_port=8080
    Limits:
      cpu:     1
      memory:  2Gi
    Requests:
      cpu:        1
      memory:     2Gi
    Readiness:    tcp-socket :8080 delay=0s timeout=1s period=10s #success=1 #failure=3
    Environment:  <none>
    Mounts:
      /mnt/models from kserve-pvc-source (ro)
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-5http (ro)
Conditions:
  Type           Status
  PodScheduled   False 
Volumes:
  kube-api-access-5http:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    ConfigMapOptional:       <nil>
    DownwardAPI:             true
  kserve-pvc-source:
    Type:        PersistentVolumeClaim (a reference to a PersistentVolumeClaim in the same namespace)
    ClaimName:   models-storage
    ReadOnly:    false
QoS Class:       Guaranteed
Node-Selectors:  <none>
Tolerations:     node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                 node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type     Reason            Age   From               Message
  ----     ------            ----  ----               -------
  Warning  FailedScheduling  3m1s  default-scheduler  0/1 nodes are available: persistentvolumeclaim "models-storage" not found. preemption: 0/1 nodes are available: 1 Preemption is not helpful for scheduling.
```

Predictor pod events confirm the error was incorrect persistentvolumeclaim

Apply InferenceService updates to cluster

```shell
kubectl apply -f /root/code/k8s/inference-service.yaml
```

Inspect the predictor pod after update

```shell
kubectl describe pod -l serving.kserve.io/inferenceservice=fraud-detector
```

Output

```shell
Name:             fraud-detector-predictor-7dc8977dc9-crdg7
Namespace:        default
Priority:         0
Service Account:  default
Node:             mlops-control-plane/172.18.0.2
Start Time:       Wed, 25 Nov 2026 09:55:19 -0500
Labels:           app=isvc.fraud-detector-predictor
                  component=predictor
                  pod-template-hash=7dc8977dc9
                  serving.kserve.io/inferenceservice=fraud-detector
Annotations:      internal.serving.kserve.io/storage-initializer-sourceuri: pvc://model-storage/
                  prometheus.kserve.io/path: /metrics
                  prometheus.kserve.io/port: 8080
                  serving.kserve.io/deploymentMode: RawDeployment
                  serving.kserve.io/enable-metric-aggregation: false
                  serving.kserve.io/enable-prometheus-scraping: false
Status:           Running
IP:               10.244.0.12
IPs:
  IP:           10.244.0.12
Controlled By:  ReplicaSet/fraud-detector-predictor-7dc8977dc9
Containers:
  kserve-container:
    Container ID:  containerd://9b07a51a58926dbc3be6b4ba851c360dcbdaf98a700aad3259c3540f53e687cc
    Image:         kserve/sklearnserver:v0.14.1
    Image ID:      docker.io/kserve/sklearnserver@sha256:77737630f32141e3e020b6380722d6f4524cbeee6cb389e86686be0844a9fe29
    Port:          <none>
    Host Port:     <none>
    Args:
      --model_name=fraud-detector
      --model_dir=/mnt/models
      --http_port=8080
    State:          Running
      Started:      Wed, 25 Nov 2026 09:55:43 -0500
    Ready:          True
    Restart Count:  0
    Limits:
      cpu:     1
      memory:  2Gi
    Requests:
      cpu:        1
      memory:     2Gi
    Readiness:    tcp-socket :8080 delay=0s timeout=1s period=10s #success=1 #failure=3
    Environment:  <none>
    Mounts:
      /mnt/models from kserve-pvc-source (ro)
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-bp99b (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True 
  Initialized                 True 
  Ready                       True 
  ContainersReady             True 
  PodScheduled                True 
Volumes:
  kube-api-access-bp99b:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    ConfigMapOptional:       <nil>
    DownwardAPI:             true
  kserve-pvc-source:
    Type:        PersistentVolumeClaim (a reference to a PersistentVolumeClaim in the same namespace)
    ClaimName:   model-storage
    ReadOnly:    false
QoS Class:       Guaranteed
Node-Selectors:  <none>
Tolerations:     node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                 node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type     Reason     Age                  From               Message
  ----     ------     ----                 ----               -------
  Normal   Scheduled  7m26s                default-scheduler  Successfully assigned default/fraud-detector-predictor-7dc8977dc9-crdg7 to mlops-control-plane
  Normal   Pulling    7m25s                kubelet            Pulling image "kserve/sklearnserver:v0.14.1"
  Normal   Pulled     7m2s                 kubelet            Successfully pulled image "kserve/sklearnserver:v0.14.1" in 22.847s (22.847s including waiting). Image size: 175618672 bytes.
  Normal   Created    7m2s                 kubelet            Created container: kserve-container
  Normal   Started    7m2s                 kubelet            Started container kserve-container
  Warning  Unhealthy  7m1s (x2 over 7m2s)  kubelet            Readiness probe failed: dial tcp 10.244.0.12:8080: connect: connection refused
```


---
### Verification

Confirm `kubectl get isvc fraud-detector` shows the InferenceService.

```shell
kubectl get isvc fraud-detector
```

Output

```shell
NAME             URL                                         READY   PREV   LATEST   PREVROLLEDOUTREVISION   LATESTREADYREVISION   AGE
fraud-detector   http://fraud-detector-default.example.com   True                                                                  8m26s
```

Confirm that the InferenceService Ready condition is `True`:

```shell
kubectl get isvc fraud-detector \
  -o jsonpath='{.status.conditions[?(@.type=="Ready")].status}{"\n"}'
```

Output:

```shell
True
```

Send an inference request directly to the predictor container:

```shell
POD=$(kubectl get pod \
  -l serving.kserve.io/inferenceservice=fraud-detector \
  -o name | head -1)

kubectl exec "$POD" -- python3 -c "
import urllib.request, json
d = json.dumps({'instances': [[0, 0, 0, 0]]}).encode()
req = urllib.request.Request(
    'http://localhost:8080/v1/models/fraud-detector:predict',
    data=d,
    headers={'Content-Type': 'application/json'})
print(urllib.request.urlopen(req).read().decode())
"
```

Output:

```shell
{"predictions":[0]}
```
