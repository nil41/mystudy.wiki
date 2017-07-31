-docker is design to run 1 process per container
-pods can be dynamically schedule on any node
-pod is outer box of container, it is unit of deployment
-RC-responsible to maintain actual state to desired state. it is type of controller
-controller- non terminationg loop, watches shared state of cluster using api server
 types:- RC, namespace c, endpoint c, service account c.
-#kubectl config use-context "clustername"
     //clustername may be  vagrant (set of vm on vmware)
-#gcloud container cluster list
     //to show gke clusters
-objects:- pod, RC, services.
-api server- frontend, validate and configure pod data
-schedule- schedule pods, finds best m/c according to requirement (like cpu, ram etc) to run pod, until it holds pod.
-etcd- key value database, central location to store current state of cluster
-container in same pod have same hostname, ipaddress, communicate via localhost, shared volumes
-containers inside pod is communicating using localhost.. i.e. IPC (inter process communication)
-each pod is isolated by PID, nw namespace
-labels & selectors-
 lables are used to create logical group the pods of application, becoz each pod is independent and autonomous
 so to identify this pods are belongs to this application, lables are use
-nodeports having reserved specific port range
-replication controller identify pods with lables and selectors, replicaset identify pods with annotations(advance types of lables)
-pods are ephemeral and stateless
-all container in pod can access volumes
-directories in host are exposed as volumes
-kubernetes volume types:-
 1. host based -directories
 2. block storage -AWS EBS, GCE persistent disks
 3. distributed FS -NFS
 4. other -Flocker
-in host based volumes-
if we delete pod, volume is also deleted (actually not deleted but there is no garantee that this pod is again starts on same node,
may be pod starts on another node, so it will again create new directoriesm so he will not get previously 
created directory.)
-in block storage -we need to delete disk manually, one persistent disk to 1 node (not distributed).
persistent volume:-
 PV is piece of storage in the cluster that has been provisioned by an administrator. It is a kind resource. 
 e.g. AWS EBS, GCE persistent disks, Flocker
 -it is like hole disk which is not attached to any pod(user).
 persistent volume claim:-
 PVC is a request for storage by a user, user may consume all size. it is also resource kind.
lifecycle of PV:-
 1. Provisioning
 2. Binding
 3. Using
 4. Reclaiming - if user can delete claim not volume, and again send another claim request.
petsets->statefulsets
-statefulsets provide stable podname, storage backend, stable ip
-to running db or HA containers are challenging
-StatefulSets are a beta feature in 1.7
-StatefulSet is a Controller that provides a unique identity to its Pods.
-pods are created in sequential order with postfix like pod-01, 02 etc
-also do graceful deletion (LIFO order) and termination,deployment and scaling, rolling update
-it is resource kind, uses same as persistent volume structure only addition is persistentclaimtemplate
-means in RC/RS if we delete pod then it will again create new pod as to maintain desired state, but it will not 
 create same pod name and other also, but statefulsets creates new pod with same configuration (state).
-depends on headless service
-different namespace pods can communicate via headless service (mention in service kind ClusterIp = none)
-ConfigMaps:-
 used to hold configuration in key-value pair e.g. apache config, nginx config
