### First check 
````
kubectl version
````
### view the nodes in the cluster
````
kubectl get nodes
````
### Create deployment with name and image location
````
kubectl create deployment kubernetes-bootcamp --image=gcr.io/google-samples/kubernetes-bootcamp:v1
````
### kubectl create deployment do:
* searched for a suitable node where an instance of the application could be run (we have only 1 available node)
* scheduled the application to run on that Node
* configured the cluster to reschedule the instance on a new Node when needed
### list deployments 
````
kubectl get deployments
````
### we cant access pods so we should create proxy and use it to access pod
````
kubectl proxy
````
### Now we can access
````
curl http://localhost:8001/version
````
### Get Pod Name
````
export POD_NAME=$(kubectl get pods -o go-template --template '{{range .items}}{{.metadata.name}}{{"\n"}}{{end}}')
````
### Access the pod with curl
````
curl http://localhost:8001/api/v1/namespaces/default/pods/$POD_NAME/
````