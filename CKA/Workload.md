# Deployment

```
k create deployment app-cache --image=memcached:1.6.8 --replicas=4
k get deployment
k get pods
k describe deployments app-cache

k get deployments,pods,replicasets
k delete deployments app-cache

k set image deployments app-cache memcached=memcached:1.6.10 --record
k rollout status deployments app-cache
k rollout history deployments app-cache
k rollout history deployments app-cache --revision=2
k rolllout undo deployments app-cache --to-revision=1
k scale deployent app-cache --replicas=6

```

# StatefulSet
```yaml
apiVersion: v1
kind: Service
metadata:
  name: redis
  namespace: default
  labels:
    app: redis
spec:
    ports:
    - port: 6379
      protocol: TCP
    selector:
      app: redis
    type: ClusterIP

---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: redis
  namespace: default
spec:
  selector:
    matchLabels:
      app: redis
    serviceName: redis
    replicas: 1
    template:
      metadata:
        labels:
          app: redis
      spec:
        containers:
        - name: redis
          image: redis:6.2.5
          command: [ "redis-server", "--appendonly", "yes" ]
          ports:
          - containerPort: 6379
            name: web
          volumeMounts:
          - name: redis-vol
            mountPath: /data
    volumeClaimTemplates:
    - metadata:
        name: redis-vol
      spec:
        accessModes: [ "ReadWriteOnce" ]
        resources:
          requests:
            storage: 1Gi  
```

After apply check the StatefulSet

```bash
k create -f redis.yaml
k get statefulset redis
k get pods
k scale statefulset redis --replicas=3
k get statefulset redis
k get pods

```


# Autoscaling a Deployment 
HPA : Horizontal Pod Autoscaler
It's a Kubernetes resource that automatically scales the number of pods in a deployment, replication controller, or replica set based on that resource's CPU utilization or other custom metrics.

Before use HPA , make sure `k top nodes; k top pods` works

```bash
k autoscale deployment app-cache --cpu-percent=50 --min=3 --max=5

The yaml file is like this:

apiVersion: autoscaling/v1
kind: HorizontalPodAutoscaler
metadata:
  name: app-cache
  namespace: default
spec:
  maxReplicas: 5
  minReplicas: 3
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: app-cache
  targetCPUUtilizationPercentage: 80
```
Other command for HPA

```bash
k get hpa
k describe hpa app-cache
```

## HPA V2
the HPA V2 is based on the custom metrics, it's v2/beta2 

```yaml
apiVersion: autoscaling/v2beta2
kind: HorizontalPodAutoscaler
metadata:
  name: app-cache
  namespace: default
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: app-cache
  minReplicas: 3
  maxReplicas: 5
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 80
  - type: Resource
    resource:
      name: memory
      target:
        type: AverageValue
        averageUtilization: 500Mi
```