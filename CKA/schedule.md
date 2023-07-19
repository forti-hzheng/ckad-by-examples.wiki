# Run pod on Control Plane node
Run a pod on the Control Plane node but not DaemonSet
1. need to determine the node lable

```bash
 k get node -o json | grep label -A 10
                "labels": {
                    "beta.kubernetes.io/arch": "amd64",
                    "beta.kubernetes.io/os": "linux",
                    "kubernetes.io/arch": "amd64",
                    "kubernetes.io/hostname": "controlplane",
                    "kubernetes.io/os": "linux",
                    "node-role.kubernetes.io/control-plane": "",
                    "node.kubernetes.io/exclude-from-external-load-balancers": ""
                },
                "name": "controlplane",


## or use kubectl command 

k get node --show-labels 
NAME           STATUS   ROLES           AGE   VERSION   LABELS
controlplane   Ready    control-plane   13d   v1.27.1   beta.kubernetes.io/arch=amd64,beta.kubernetes.io/os=linux,kubernetes.io/arch=amd64,kubernetes.io/hostname=controlplane,kubernetes.io/os=linux,node-role.kubernetes.io/control-plane=,node.kubernetes.io/exclude-from-external-load-balancers=
```

We looking for **`"node-role.kubernetes.io/control-plane": ""`**
1. in pod yaml file , define:

```yaml
nodeSelector:
  role: control-plane
nodeSelector: 
  node-role.kubernetes.io/master: ""          ## Older version of k8s , "master" is not allow to use in IT
  node-role.kubernetes.io/control-plane: ""   ## Newer version of k8s
tolerations:
  - key: node-role.kubernetes.io/control-plane
    operator: Exists
    effect: NoSchedule
```
# Run deployment on different node
Two case here , A. we know the node name , examples we want to run on node1, node2 and node3 but now on node4 ~ 6
B. It does't matter which node , but one pod per node is OK.

## Case A - in deployment 
```yaml
affinity: 
  nodeAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
    - weight: 1
      preference: 
        matchExpressions:
        - key: kubernetes.io/hostname
          operator: In
          values:
          - node1 
          - node2
          - node3
```
## Case B - in deployment 
Need to replace key to your lable also "myapp" to your lable as well. 
The official documents at  [Pod Topology Spread](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/)
```yaml
affinity:
  podAntiAffinity: 
    requiredDuringSchedulingIgnoredDuringExecution:
    - labelSelector:
        matchExpressions:
         - key: app
             operator: In
             values:
             - myapp
       topologyKey: kubernetes.io/hostname
```

# Run pod on special node

# Run pod on special node base on lable

# Run static pod on special node

