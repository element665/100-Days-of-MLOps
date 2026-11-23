Prompt

The xFusionCorp Industries ML platform team has deployed a Kubernetes Deployment of the fraud-detector model server. This deployment uses an `nginx:alpine` container listening on port `80`. Please note that this task focuses on Kubernetes Service routing, rather than the model itself. Currently, the Deployment is operating with two replicas, and executing `kubectl get deploy fraud-detector`confirms that the status shows `READY 2/2`. However, any requests made to the Service at `fraud-detector-svc:8080` result in a timeout. Your task is to diagnose the issue preventing the Service from routing traffic to its backing pods and to correct the manifest accordingly.

  

A kind cluster named `mlops` is pre-provisioned and `kubectl`is configured to reach it. The Deployment and Service manifests live at `/root/code/k8s/deployment.yaml` and `/root/code/k8s/service.yaml`, and both have already been applied — the `fraud-detector` Deployment reports `READY 2/2`, but requests to `fraud-detector-svc:8080` time out. Inspect the Service and its endpoints to see why traffic never reaches the pods:

```
kubectl describe svc fraud-detector-svc
```

The end state must include:

- Deployment `fraud-detector` is Available.
- Service `fraud-detector-svc` exists; clients still dial it on `8080`.
- `Endpoints/fraud-detector-svc` routes to the port the container is actually listening on (`80`).
- An in-cluster HTTP `GET http://fraud-detector-svc:8080/` returns the nginx default page.

> In a Kubernetes Service, `port` is what clients dial and `targetPort` is what kube-proxy forwards that traffic to on the backing pods. They can legitimately differ (e.g. external 8080 → internal 80), but `targetPort` must match a real listening port on the container.

---

Solution

service.yaml (Original)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: fraud-detector-svc
spec:
  type: NodePort
  selector:
    app: fraud-detector
  ports:
    - port: 8080
      # targetPort bug -- nginx:alpine listens on 80, not 8080.
      targetPort: 8080
      nodePort: 30092

```

deployment.yaml (Original)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fraud-detector
  labels:
    app: fraud-detector
spec:
  replicas: 2
  selector:
    matchLabels:
      app: fraud-detector
  template:
    metadata:
      labels:
        app: fraud-detector
    spec:
      containers:
        - name: server
          image: nginx:alpine
          ports:
            - containerPort: 80

```

Confirm deployment

```shell
kubectl get deploy fraud-detector
```

Output

```shell
NAME             READY   UP-TO-DATE   AVAILABLE   AGE
fraud-detector   2/2     2            2           2m16s
```

Inspect service

```shell
kubectl describe svc fraud-detector-svc
```

Output

```shell
Name:                     fraud-detector-svc
Namespace:                default
Labels:                   <none>
Annotations:              <none>
Selector:                 app=fraud-detector
Type:                     NodePort
IP Family Policy:         SingleStack
IP Families:              IPv4
IP:                       10.96.251.18
IPs:                      10.96.251.18
Port:                     <unset>  8080/TCP
TargetPort:               8080/TCP
NodePort:                 <unset>  30092/TCP
Endpoints:                10.244.0.5:8080,10.244.0.6:8080
Session Affinity:         None
External Traffic Policy:  Cluster
Internal Traffic Policy:  Cluster
Events:                   <none>
```

Update service.yaml to correct port mismatch

```yaml
apiVersion: v1
kind: Service
metadata:
  name: fraud-detector-svc
spec:
  type: NodePort
  selector:
    app: fraud-detector
  ports:
    - port: 8080
      targetPort: 80
      nodePort: 30092
```

Apply updated service config to cluster

```shell
kubectl apply -f k8s/service.yaml
```

Confirm deploy is still available

```shell
kubectl get deploy fraud-detector
```

Output

```shell
NAME             READY   UP-TO-DATE   AVAILABLE   AGE
fraud-detector   2/2     2            2           8m10s
```

Confirm service `fraud-detector-svc` exists; clients still dial it on `8080`

```shell
kubectl get svc fraud-detector-svc
```

Output

```shell
NAME                 TYPE       CLUSTER-IP     EXTERNAL-IP   PORT(S)          AGE
fraud-detector-svc   NodePort   10.96.251.18   <none>        8080:30092/TCP   9m45s
```

Confirm `Endpoints/fraud-detector-svc` routes to the port the container is actually listening on (`80`).

```shell
kubectl get endpoints fraud-detector-svc
```

Output

```shell
NAME                 ENDPOINTS                     AGE
fraud-detector-svc   10.244.0.5:80,10.244.0.6:80   11m
```

Check running pods

```
kubectl get pods
```

Output

```shell
NAME                              READY   STATUS    RESTARTS   AGE
fraud-detector-578844c965-5s2jm   1/1     Running   0          12m
fraud-detector-578844c965-l9k4w   1/1     Running   0          12m
```

Confirm in-cluster HTTP `GET http://fraud-detector-svc:8080/` returns the nginx default page

```shell
kubectl exec fraud-detector-578844c965-5s2jm -- \
  wget -qO- http://fraud-detector-svc:8080/
```

Output

```shell
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, nginx is successfully installed and working.
Further configuration is required for the web server, reverse proxy, 
API gateway, load balancer, content cache, or other features.</p>

<p>For online documentation and support please refer to
<a href="https://nginx.org/">nginx.org</a>.<br/>
To engage with the community please visit
<a href="https://community.nginx.org/">community.nginx.org</a>.<br/>
For enterprise grade support, professional services, additional 
security features and capabilities please refer to
<a href="https://f5.com/nginx">f5.com/nginx</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
```

Confirm result from a temp pod for additional verification

```
kubectl run curl-test \
  --rm -i \
  --restart=Never \
  --image=curlimages/curl \
  -- curl -s http://fraud-detector-svc:8080/
```

Output

```shell
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, nginx is successfully installed and working.
Further configuration is required for the web server, reverse proxy, 
API gateway, load balancer, content cache, or other features.</p>

<p>For online documentation and support please refer to
<a href="https://nginx.org/">nginx.org</a>.<br/>
To engage with the community please visit
<a href="https://community.nginx.org/">community.nginx.org</a>.<br/>
For enterprise grade support, professional services, additional 
security features and capabilities please refer to
<a href="https://f5.com/nginx">f5.com/nginx</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
pod "curl-test" deleted
```