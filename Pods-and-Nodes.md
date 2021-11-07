### Pods
A Pod is a group of one or more application containers (such as Docker) and includes shared storage (volumes), IP address and information about how to run them.
Containers should only be scheduled together in a single Pod if they are tightly coupled and need to share resources such as disk.

### Nodes
A node is a worker machine in Kubernetes and maybe a VM or physical machine, depending on the cluster. Multiple Pods can run on one Node.

**Every Kubernetes Node runs at least:**

* **Kubelet**, a process responsible for communication between the Kubernetes control plane and the Node; it manages the Pods and the containers running on a machine.
* A container runtime (like **Docker**) is responsible for pulling the container image from a registry, unpacking the container, and running the application.

### Common kubectl commands:
list resources <br />
**kubectl get** (pods,nodes,deployments)
````
kubectl get pods
````
show detailed information about a resource <br />
**kubectl describe** (pods,nodes,deployments)
````
kubectl describe pods
````
print the logs from a container in a pod  <br />
**kubectl logs** (pod name)
````
kubectl logs $POD_NAME
````
execute a command on a container in a pod<br />
**kubectl exec** (Command)
list the environment variables
````
kubectl exec $POD_NAME -- env
````
Pods are running in an isolated so we need to proxy access
````
kubectl proxy
````
Get pod name
````
export POD_NAME=$(kubectl get pods -o go-template --template '{{range .items}}{{.metadata.name}}{{"\n"}}{{end}}')
````
see the output of our application
````
curl http://localhost:8001/api/v1/namespaces/default/pods/$POD_NAME/proxy/
````

## Connect to bash
````
kubectl exec -ti $POD_NAME -- bash
cat server.js
curl localhost:8080
exit
````

