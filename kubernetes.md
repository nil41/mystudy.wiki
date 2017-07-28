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
-container in same pod have same hostname, ipaddress, communicate via localhost
-each pod is isolated by PID, nw namespace
-labels & selectors-
 lables are used to create logical group the pods of application, becoz each pod is independent and autonomous
 so to identify this pods are belongs to this application, lables are use
###############################
