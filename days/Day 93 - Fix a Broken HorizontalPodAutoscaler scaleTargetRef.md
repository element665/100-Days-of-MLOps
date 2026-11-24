Prompt

The xFusionCorp Industries ML platform team has autoscaled their `fraud-server` Deployment, which serves as a stand-in for the fraud-detector model using `nginx:alpine`. This task focuses on the configuration of the HorizontalPodAutoscaler (HPA), rather than the model itself. Currently, executing `kubectl get hpa`results in `TARGETS <unknown>/70%`, indicating that the HPA is unable to find a metric to measure, and as a consequence, it is not performing any scaling operations. Please investigate the issue and rectify the HPA manifest located at `/root/code/k8s/hpa.yaml`.

  

A kind cluster is pre-provisioned and `kubectl` is configured to reach it. `metrics-server` is installed and patched for kind's kubelet, the `fraud-server` Deployment is running with CPU requests and limits, and the HPA manifest at `/root/code/k8s/hpa.yaml` has already been applied — its `TARGETS` column currently reads `<unknown>/70%`. Inspect the HPA to see why it can't read a metric:

```
kubectl describe hpa fraud-server-hpa
```

The end state must include:

- The `fraud-server` Deployment is Available with 2 or more replicas.
- HPA `fraud-server-hpa` exists, and its `scaleTargetRef`points at a Deployment that exists in the cluster.
- `HPA.status.currentMetrics[].resource.current.averageUtilization` (or `averageValue`) is populated — no longer `<unknown>` (tests poll up to 180 s).

> An HPA is a reference plus a metric target — nothing works if the reference points at a resource that no longer exists. Silent break modes like this are why CI gates on `kubectl apply --dry-run=server` (which validates the scaleTargetRef against live resources) are a useful safety net in pipelines that rename workloads.

---

Solution

Check HPA

```shell
kubectl get hpa
```

Output

```shell
NAME               REFERENCE                  TARGETS              MINPODS   MAXPODS   REPLICAS   AGE
fraud-server-hpa   Deployment/fraud-serving   cpu: <unknown>/70%   2         10        0          2m36s
```

Get HPA details

```shell
kubectl describe hpa
```

Output

```shell
Name:                                                  fraud-server-hpa
Namespace:                                             default
Labels:                                                <none>
Annotations:                                           <none>
CreationTimestamp:                                     Tue, 24 Nov 2026 09:40:17 -0500
Reference:                                             Deployment/fraud-serving
Metrics:                                               ( current / target )
  resource cpu on pods  (as a percentage of request):  <unknown> / 70%
Min replicas:                                          2
Max replicas:                                          10
Deployment pods:                                       0 current / 0 desired
Conditions:
  Type         Status  Reason          Message
  ----         ------  ------          -------
  AbleToScale  False   FailedGetScale  the HPA controller was unable to get the target's current scale: deployments/scale.apps "fraud-serving" not found
Events:
  Type     Reason          Age                   From                       Message
  ----     ------          ----                  ----                       -------
  Warning  FailedGetScale  10s (x11 over 2m40s)  horizontal-pod-autoscaler  deployments/scale.apps "fraud-serving" not found
```

Horizontal pod scaling log shows the error. The deployment is `fraud-server` based on the lab notes. (Update from  "fraud-serving" --> "fraud-server")

hpa.yaml (Original)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: fraud-server-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    # scaleTargetRef bug -- real name is `fraud-server`.
    name: fraud-serving
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70

```

hpa.yaml (Update)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: fraud-server-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: fraud-server
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70

```

Apply updated hpa file to cluster

```shell
kubectl apply -f /root/code/k8s/hpa.yaml
```

Recheck hpa details

```shell
kubectl describe hpa fraud-server-hpa
```

Output

```shell
Name:                                                  fraud-server-hpa
Namespace:                                             default
Labels:                                                <none>
Annotations:                                           <none>
CreationTimestamp:                                     Tue, 24 Nov 2026 09:40:17 -0500
Reference:                                             Deployment/fraud-server
Metrics:                                               ( current / target )
  resource cpu on pods  (as a percentage of request):  0% (0) / 70%
Min replicas:                                          2
Max replicas:                                          10
Deployment pods:                                       2 current / 2 desired
Conditions:
  Type            Status  Reason               Message
  ----            ------  ------               -------
  AbleToScale     True    ScaleDownStabilized  recent recommendations were higher than current one, applying the highest recent recommendation
  ScalingActive   True    ValidMetricFound     the HPA was able to successfully calculate a replica count from cpu resource utilization (percentage of request)
  ScalingLimited  False   DesiredWithinRange   the desired count is within the acceptable range
Events:
  Type     Reason          Age                  From                       Message
  ----     ------          ----                 ----                       -------
  Warning  FailedGetScale  110s (x41 over 11m)  horizontal-pod-autoscaler  deployments/scale.apps "fraud-serving" not found
```


---
### Verification

Confirm the `fraud-server`Deployment is Available with 2 or more replicas.

```shell
kubectl get deploy fraud-server
```

Output

```shell
NAME           READY   UP-TO-DATE   AVAILABLE   AGE
fraud-server   2/2     2            2           19m
```

Confirm HPA `fraud-server-hpa`exists, and its `scaleTargetRef` points at a Deployment that exists in the cluster.

```shell
kubectl get hpa fraud-server-hpa
```

Output

```shell
NAME               REFERENCE                 TARGETS       MINPODS   MAXPODS   REPLICAS   AGE
fraud-server-hpa   Deployment/fraud-server   cpu: 0%/70%   2         10        2          21m
```

Confirm `HPA.status.currentMetrics[].resource.current.averageUtilization` (or `averageValue`) is populated - no longer `<unknown>`

```shell
kubectl get hpa fraud-server-hpa -o json | jq '.status.currentMetrics[] | select(.type == "Resource") | .resource.current'
```

Output

```json
{
  "averageUtilization": 0,
  "averageValue": "0"
}
```

View HPA status through API

```shell
kubectl get hpa fraud-server-hpa -o json | jq '{
  target: .spec.scaleTargetRef,
  minReplicas: .spec.minReplicas,
  maxReplicas: .spec.maxReplicas,
  currentMetrics: .status.currentMetrics,
  conditions: .status.conditions
}'
```

Output 

```json
{
  "target": {
    "apiVersion": "apps/v1",
    "kind": "Deployment",
    "name": "fraud-server"
  },
  "minReplicas": 2,
  "maxReplicas": 10,
  "currentMetrics": [
    {
      "resource": {
        "current": {
          "averageUtilization": 0,
          "averageValue": "0"
        },
        "name": "cpu"
      },
      "type": "Resource"
    }
  ],
  "conditions": [
    {
      "lastTransitionTime": "2026-11-24T14:52:02Z",
      "message": "recommended size matches current size",
      "reason": "ReadyForNewScale",
      "status": "True",
      "type": "AbleToScale"
    },
    {
      "lastTransitionTime": "2026-11-24T14:52:02Z",
      "message": "the HPA was able to successfully calculate a replica count from cpu resource utilization (percentage of request)",
      "reason": "ValidMetricFound",
      "status": "True",
      "type": "ScalingActive"
    },
    {
      "lastTransitionTime": "2026-11-24T14:57:02Z",
      "message": "the desired replica count is less than the minimum replica count",
      "reason": "TooFewReplicas",
      "status": "True",
      "type": "ScalingLimited"
    }
  ]
}
```