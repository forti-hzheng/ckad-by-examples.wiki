# JSON background 
What's JSON (JavaScript Object Notation) is a lightweight data-interchange format. It is easy for humans to read and write. It is also easy for machines to parse and generate. JSON is a **text-based** format that is based on a subset of the JavaScript programming language.
History 
JSON was first defined by Douglas Crockford in 2001. It was originally designed as a way to exchange data between JavaScript programs on different web pages. Now , JSON use in any API communication.
Standard
JSON has been standardized by the Internet Engineering Task Force (IETF) as RFC 7159. The latest JSON format standard was published in March **2014** as RFC 7159, replacing RFC 4627.


RFC 7159 defines JSON (JavaScript Object Notation), a lightweight data interchange format. It is built on two structures:

* Objects - Collections of name/value pairs.
* Arrays - Ordered lists of values.
JSON uses six types of tokens:

* Objects - Enclosed in curly braces { "key": value, ...}
* Arrays - Enclosed in square brackets [value, value, ...]
* Strings - Enclosed in double quotes "string"
* Numbers - Represented as unquoted integers -1234
* true
* false
* null
JSON has the following three basic elements:

* Values (strings, numbers, true, false or null)
* Objects (unordered set of name/value pairs)
* Arrays (ordered sequences of values)
Nested structures are allowed:

Objects can contain objects
Arrays can contain arrays and objects.
In summary, JSON provides a simple text format for representing data structures and serializing objects. It is used widely on the web for data interchange.

## JSON Examples

Objects:
```json
{
    "name": "John",
    "age": 30, 
    "married": true,
    "children": null,
    "friends": []
}
```

Arrays:
```json 
[1, 2, 3, "hello", { 
    "name": "John"  
}]
```

Strings:
```json
"This is a string"
```

Numbers:
```json
12
-30
```

Boolean: 
```json
true
false
```

Null:
```json
null
```

Nested objects:
```json
{
    "name": "John",  
    "address": {
        "street": "Main street",
        "city": "Boston"
    }
}
```

Nested arrays:
```json
[
    1, 
    [2, 3],
    4  
]
```

# the kubectl json examples
Uset kubectl to query a pod and output to json `$ k -n kube-system get pod/etcd-controlplane  -o json`

```json
{
    "apiVersion": "v1",
    "kind": "Pod",
    "metadata": {
        "annotations": {
            "kubeadm.kubernetes.io/etcd.advertise-client-urls": "https://172.30.1.2:2379",
            "kubernetes.io/config.hash": "ad88c88ec2dd78ccefbf2738e7534047",
            "kubernetes.io/config.mirror": "ad88c88ec2dd78ccefbf2738e7534047",
            "kubernetes.io/config.seen": "2023-07-05T14:37:40.946524061Z",
            "kubernetes.io/config.source": "file"
        },
        "creationTimestamp": "2023-07-05T14:38:03Z",
        "labels": {
            "component": "etcd",
            "tier": "control-plane"
        },
        "name": "etcd-controlplane",
        "namespace": "kube-system",
        "ownerReferences": [
            {
                "apiVersion": "v1",
                "controller": true,
                "kind": "Node",
                "name": "controlplane",
                "uid": "0ac1d3f5-ed13-4023-baa1-cffffce9d6e3"
            }
        ],
        "resourceVersion": "785",
        "uid": "ba249a15-8ccd-4193-9ff4-33074313dbc9"
    },
    "spec": {
        "containers": [
            {
                "command": [
                    "etcd",
                    "--advertise-client-urls=https://172.30.1.2:2379",
                    "--cert-file=/etc/kubernetes/pki/etcd/server.crt",
                    "--client-cert-auth=true",
                    "--data-dir=/var/lib/etcd",
                    "--experimental-initial-corrupt-check=true",
                    "--experimental-watch-progress-notify-interval=5s",
                    "--initial-advertise-peer-urls=https://172.30.1.2:2380",
                    "--initial-cluster=controlplane=https://172.30.1.2:2380",
                    "--key-file=/etc/kubernetes/pki/etcd/server.key",
                    "--listen-client-urls=https://127.0.0.1:2379,https://172.30.1.2:2379",
                    "--listen-metrics-urls=http://127.0.0.1:2381",
                    "--listen-peer-urls=https://172.30.1.2:2380",
                    "--name=controlplane",
                    "--peer-cert-file=/etc/kubernetes/pki/etcd/peer.crt",
                    "--peer-client-cert-auth=true",
                    "--peer-key-file=/etc/kubernetes/pki/etcd/peer.key",
                    "--peer-trusted-ca-file=/etc/kubernetes/pki/etcd/ca.crt",
                    "--snapshot-count=10000",
                    "--trusted-ca-file=/etc/kubernetes/pki/etcd/ca.crt"
                ],
                "image": "registry.k8s.io/etcd:3.5.7-0",
                "imagePullPolicy": "IfNotPresent",
                "livenessProbe": {
                    "failureThreshold": 8,
                    "httpGet": {
                        "host": "127.0.0.1",
                        "path": "/health?exclude=NOSPACE\u0026serializable=true",
                        "port": 2381,
                        "scheme": "HTTP"
                    },
                    "initialDelaySeconds": 10,
                    "periodSeconds": 10,
                    "successThreshold": 1,
                    "timeoutSeconds": 15
                },
                "name": "etcd",
                "resources": {
                    "requests": {
                        "cpu": "25m",
                        "memory": "100Mi"
                    }
                },
                "startupProbe": {
                    "failureThreshold": 24,
                    "httpGet": {
                        "host": "127.0.0.1",
                        "path": "/health?serializable=false",
                        "port": 2381,
                        "scheme": "HTTP"
                    },
                    "initialDelaySeconds": 10,
                    "periodSeconds": 10,
                    "successThreshold": 1,
                    "timeoutSeconds": 15
                },
                "terminationMessagePath": "/dev/termination-log",
                "terminationMessagePolicy": "File",
                "volumeMounts": [
                    {
                        "mountPath": "/var/lib/etcd",
                        "name": "etcd-data"
                    },
                    {
                        "mountPath": "/etc/kubernetes/pki/etcd",
                        "name": "etcd-certs"
                    }
                ]
            }
        ],
        "dnsPolicy": "ClusterFirst",
        "enableServiceLinks": true,
        "hostNetwork": true,
        "nodeName": "controlplane",
        "preemptionPolicy": "PreemptLowerPriority",
        "priority": 2000001000,
        "priorityClassName": "system-node-critical",
        "restartPolicy": "Always",
        "schedulerName": "default-scheduler",
        "securityContext": {
            "seccompProfile": {
                "type": "RuntimeDefault"
            }
        },
        "terminationGracePeriodSeconds": 30,
        "tolerations": [
            {
                "effect": "NoExecute",
                "operator": "Exists"
            }
        ],
        "volumes": [
            {
                "hostPath": {
                    "path": "/etc/kubernetes/pki/etcd",
                    "type": "DirectoryOrCreate"
                },
                "name": "etcd-certs"
            },
            {
                "hostPath": {
                    "path": "/var/lib/etcd",
                    "type": "DirectoryOrCreate"
                },
                "name": "etcd-data"
            }
        ]
    },
    "status": {
        "conditions": [
            {
                "lastProbeTime": null,
                "lastTransitionTime": "2023-07-05T14:38:04Z",
                "status": "True",
                "type": "Initialized"
            },
            {
                "lastProbeTime": null,
                "lastTransitionTime": "2023-07-05T14:38:12Z",
                "status": "True",
                "type": "Ready"
            },
            {
                "lastProbeTime": null,
                "lastTransitionTime": "2023-07-05T14:38:12Z",
                "status": "True",
                "type": "ContainersReady"
            },
            {
                "lastProbeTime": null,
                "lastTransitionTime": "2023-07-05T14:38:04Z",
                "status": "True",
                "type": "PodScheduled"
            }
        ],
        "containerStatuses": [
            {
                "containerID": "containerd://e4561aa240f58b7a99c91600d8000e71d92df1444d6c1446deb014251c8ccf9c",
                "image": "registry.k8s.io/etcd:3.5.7-0",
                "imageID": "registry.k8s.io/etcd@sha256:51eae8381dcb1078289fa7b4f3df2630cdc18d09fb56f8e56b41c40e191d6c83",
                "lastState": {},
                "name": "etcd",
                "ready": true,
                "restartCount": 0,
                "started": true,
                "state": {
                    "running": {
                        "startedAt": "2023-07-05T14:37:54Z"
                    }
                }
            }
        ],
        "hostIP": "172.30.1.2",
        "phase": "Running",
        "podIP": "172.30.1.2",
        "podIPs": [
            {
                "ip": "172.30.1.2"
            }
        ],
        "qosClass": "Burstable",
        "startTime": "2023-07-05T14:38:04Z"
    }
}
```
## How to find the json path

Official documents at [k8s jsonpath](https://kubernetes.io/docs/reference/kubectl/jsonpath/) 

- Get all pod names:

`kubectl get pod -o=jsonpath='{.items[*].metadata.name}'`

- Get the IP address of a pod:

`kubectl get pod mypod -o=jsonpath='{.status.podIP}'`

- Get the node name where a pod is running:

`kubectl get pod mypod -o=jsonpath='{.spec.nodeName}'`

- Get all container images of all pods:

`kubectl get pod -o=jsonpath='{range .items[*]}{"\n"}{.metadata.name}{":\t"}{range .spec.containers[*]}{.image}{", "}{end}{end}'`

## More jsonpath examples 
* get label 
```bash
controlplane $ k get nodes
NAME           STATUS   ROLES           AGE   VERSION
controlplane   Ready    control-plane   21d   v1.27.1
node01         Ready    <none>          21d   v1.27.1
```
Now , want to get Role 
```bash

```