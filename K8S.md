## Kubernates Notes

## Q1. What is Kubernetes?

Kubernetes is an open-source container orchestration platform used to automate the deployment, scaling, and management of containerized applications.

It helps manage containers across multiple servers and provides features such as:
- Automated deployment and scaling
- Self-healing
- Load balancing and service discovery
- Rolling updates and rollbacks
- Resource management
Originally developed by Google, now maintained by CNCF (Cloud Native Computing Foundation)
# Example:
If an application runs in multiple containers across different servers, Kubernetes manages those containers, monitors their health, and replaces failed containers automatically.

--------------------------------------------------------------------------------------------------------------------------------------------------------------------
## Q2. Why do we need Kubernetes?

We need Kubernetes because managing containers manually becomes difficult when applications grow and run across multiple servers.

Kubernetes provides:
## Feature	                     Explanation
Container management -->	Manages multiple containers efficiently
High availability  	-->   Restarts failed containers and maintains desired replicas
Scalability -->           Increases or decreases application replicas
Load balancing --> 	      Distributes traffic across application instances
Self-healing	-->         Recreates failed Pods
Automation	-->           Automates deployments, updates, and rollbacks
Portability	-->           Supports cloud, on-premises, and hybrid environments

-------------------------------------------------------------------------------------------------------------------------------------------------------------------
## Q3. What is container orchestration?

Container orchestration is the automated management of containerized applications, including deployment, scheduling, scaling, networking, and recovery.

For example, Docker can run individual containers, while Kubernetes orchestrates containers across multiple nodes and manages their lifecycle.

--------------------------------------------------------------------------------------------------------------------------------------------------------------------
## Q4. What are the major advantages of Kubernetes?

The major advantages are:
- High availability
- Automatic scaling
- Self-healing
- Automated deployment
- Efficient resource utilization
- Service discovery
- Load balancing
- Rolling updates and rollback
- Platform portability
-------------------------------------------------------------------------------------------------------------------------------------------------------------------
  ## Q5. What is self-healing in Kubernetes?

Self-healing is the ability of Kubernetes to automatically recover from certain failures and maintain the desired application state.

For example, if a Pod crashes, Kubernetes detects that the desired number of replicas is not available and creates a replacement Pod.

Important: Kubernetes does not necessarily bring back the exact same Pod. It can create a new Pod with a different name and IP address.

--------------------------------------------------------------------------------------------------------------------------------------------------------------------
## Q6. What is the difference between Docker and Kubernetes?
## Docker	                         
- Container platform and tooling	   
- Builds and runs containers	       
- Commonly used for individual containers
- Docker Compose can manage multi-container applications on a host	
- Provides container runtime and image tooling	
## Kubernetes
- Container orchestration platform
- Manages containerized workloads across a cluster
- Manages distributed workloads
- Kubernetes manages workloads across cluster nodes
- Uses container runtimes through CRI
  
Interview answer:
Docker is primarily used to build and run containers, whereas Kubernetes is used to orchestrate and manage containerized applications across multiple nodes.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------
## Kubernates Architechture

<img width="1000" height="820" alt="image" src="https://github.com/user-attachments/assets/1fb0b546-9f24-42fb-ad23-8d3367eba986" />

## Q7. Explain Kubernetes architecture.

Kubernetes architecture is divided into two major parts:
1. Control Plane/Master Node
2. Data plane/Worker Node
The Control Plane manages the cluster and makes decisions, while Worker Nodes run the application workloads.

## The Control Plane/Master Node contains:
- API Server
- etcd
- Scheduler
- Controller Manager
## The Worker Node/Data plane contain:
- Kubelet
- Kube-proxy
- Container Runtime
- Pods
When we deploy an application, we send the request to the API Server. The desired state is stored in etcd. The Scheduler selects an appropriate worker node, and the Kubelet ensures the required Pods are running using the container runtime.

## Interview Answer
"Kubernetes follows a master-worker architecture, which is now commonly referred to as Control Plane and Worker Node architecture.
The Kubernetes architecture is divided into two major parts: Control Plane and Worker Nodes.
The Control Plane is responsible for managing the cluster, making decisions, and maintaining the desired state, whereas Worker Nodes are responsible for running the application workloads.
The Control Plane consists of four major components: API Server, etcd, Scheduler, and Controller Manager.
The API Server acts as the entry point for all Kubernetes requests. etcd stores the cluster's configuration and state. The Scheduler assigns Pods to suitable Worker Nodes, and the Controller Manager continuously monitors the cluster and ensures that the desired state is maintained.
On the Worker Node side, we have Kubelet, Container Runtime, and Kube-proxy, where deployed.
Kubelet communicates with the API Server and ensures that the assigned Pods are running. The Container Runtime is responsible for running containers, and Kube-proxy implements Service networking rules to enable communication between applications.
When we deploy an application using Kubernetes, the API Server processes the request, the controllers create the required Pods, the Scheduler assigns them to Worker Nodes, and Kubelet works with the Container Runtime to start the containers.
Kubernetes continuously monitors the cluster and provides features such as self-healing, scaling, high availability, and automated application management."

--------------------------------------------------------------------------------------------------------------------------------------------------------------------
## Q8. What is the Control Plane in Kubernetes?

The Control Plane is the brain of Kubernetes. It manages the cluster, maintains the desired state, and makes decisions about scheduling and workload management.

Its main components are:
## Component	          Responsibility
API Server	  -->       Entry point for Kubernetes API requests, when we run **kubectl apply** request goes here
etcd	        -->       Database of k8s, Stores cluster state(which pod is running, configs, secrets)
Scheduler	    -->       Assigns Pods to suitable nodes(Ex. if node 1 has more cpu free --> it selects node 1)
Controller Manager -->	Runs controllers to maintain desired state. If a pod crashes it creates a new one.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------
## Q9. What is a Worker Node?

A Worker Node is a machine in the Kubernetes cluster where application containers run.
It can be a physical machine or a virtual machine.

Its main components are:
## Conponent                    Responsibility
Kubelet            -->          Kubelet is an agent running on each Worker Node. It ensures container are running.
Container Runtime  -->          A Container Runtime is responsible for running containers. K8s communicates with compatible runtimes through the Container Runtime Interface (CRI)
Kube-proxy, where deployed -->  Handles networking, Manages service traffic routing
Pods               -->          It is a smallest deployment unit in k8s. (we don't deploy containers directly in k8s, we deploy them inside pod)

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Scenario based Questions

## Q10. A Pod crashes. What happens in Kubernetes?

- If a container crashes inside a Pod, the Kubelet and container runtime can restart it according to the Pod's restart policy.
- If the Pod itself is deleted or fails and is managed by a Deployment or ReplicaSet, Kubernetes creates a replacement to maintain the desired replica count.
- I would check:
kubectl get pods
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl get deployment

## Q11. Your application requires three replicas, but only two Pods are running. What will Kubernetes do?

- If the Pods are managed by a Deployment or ReplicaSet, Kubernetes continuously reconciles the actual state with the desired state.
- It detects that one replica is missing and attempts to create another Pod.
- I would troubleshoot using:
kubectl get deployment
kubectl get replicasets
kubectl get pods
kubectl describe deployment <deployment-name>

- If the new Pod is not starting, I would check events, resource availability, image pull issues, and scheduling constraints.

## Q12. The API Server is down. What impact will it have?

If the API Server becomes unavailable:
- New Kubernetes API requests generally fail.
- kubectl commands cannot communicate with the cluster.
- Controllers and Scheduler cannot perform their normal API interactions.
- Existing containers may continue running on Worker Nodes.
- Cluster management and reconciliation are impaired.
The exact impact depends on cluster configuration and whether other API Server instances remain available.

## Q13. A Worker Node suddenly becomes unavailable. What happens?

- Kubernetes detects that the node is unhealthy through node status and heartbeat monitoring.
- If Pods are managed by controllers such as Deployments, Kubernetes may create replacement Pods on healthy nodes, subject to scheduling constraints and eviction behavior.
- I would check:
kubectl get nodes
kubectl describe node <node-name>
kubectl get pods -o wide
kubectl get events

- I would also verify node health, capacity, and networking.

## Q14. A Pod is stuck in Pending state. How would you troubleshoot it?

- I would first inspect the Pod and its events.
kubectl get pods
kubectl describe pod <pod-name>
kubectl get nodes
kubectl get events --sort-by=.metadata.creationTimestamp

Possible causes include:
- Insufficient CPU or memory
- No suitable node
- Node selector mismatch
- Taints without matching tolerations
- PersistentVolume not available
- Scheduling constraints
I would identify the specific scheduling error and resolve that issue.

## Q15. How do you check which node is running a particular Pod?

kubectl get pods -o wide

This displays additional information, including the node where the Pod is running.

For a specific Pod:
kubectl get pod <pod-name> -o wide

-------------------------------------------------------------------------------------------------------------------------------------------------------------------
## Q16. Explain the complete flow when you execute kubectl apply -f deployment.yaml in Kubernetes.

"When I execute kubectl apply, kubectl sends the YAML configuration to the API Server. The API Server validates the request and stores the desired state in etcd. The Deployment Controller creates a ReplicaSet, and the ReplicaSet Controller creates Pods. The Scheduler assigns the Pods to suitable Worker Nodes. The Kubelet communicates with the container runtime to pull images and start containers. Kubernetes then continuously monitors and reconciles the actual state with the desired state."
OR
-When I execute kubectl apply -f deployment.yaml, Kubernetes follows a series of steps to create and deploy the application

Step 1: kubectl sends request
Kubectl reads the YAML file and sends the deployment configuration as an API request to the Kubernetes API Server.

Step 2: API Server validation
The API Server performs authentication, authorization, admission checks, and validation of the requested resource.

Step 3: Store desired state
The API Server persists the accepted Deployment configuration in etcd.

Step 4: Deployment Controller
The Deployment Controller detects the new Deployment and creates a ReplicaSet to maintain the required number of replicas.

Step 5: ReplicaSet Controller
The ReplicaSet Controller creates the required number of Pod objects according to the replica count specified in the Deployment.

Step 6: Scheduler
The Scheduler identifies Pods that have not been assigned to a node and selects suitable Worker Nodes based on resource availability and scheduling constraints.

Step 7: Kubelet
The Kubelet on the selected Worker Node observes the assigned Pod and instructs the container runtime to create and run the containers.

Step 8: Container Runtime
The container runtime pulls the required image if necessary and creates and starts the containers.

Step 9: Networking
The Pod networking is configured by the cluster's networking components, such as the CNI plugin. Service networking is configured through the cluster's networking implementation.

Step 10: Application becomes available
Once the application is running and passes its configured readiness checks, it can become available to receive traffic through the appropriate Service or ingress mechanism.

Kubernetes continuously monitors the desired and actual state and reconciles differences.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q17. What is a Kubernetes Service?

- A Kubernetes Service gives a stable way to access pods.
- Pods can be created, deleted, or replaced, and their IP addresses can change. So, instead of directly accessing a pod, we use a service.

## Q18. Why do we need Services in Kubernetes?
Suppose we have three application Pods:
- Pod 1 → 10.0.0.11
- Pod 2 → 10.0.0.12
- Pod 3 → 10.0.0.13
If one Pod gets deleted and recreated, its IP address may change.
Instead of accessing each Pod individually, we create a Service that provides a stable endpoint and distributes connections among eligible backend Pods.

## Q19. Types of Kubernetes Services:
Kubernetes Service types:
## Type	             Purpose
ClusterIP	  -->      Internal cluster communication
NodePort	  -->      Exposes service through a port on each node
LoadBalancer	-->    Exposes service through an external load balancer, typically cloud-provided

## Q20. What is ClusterIP?
- ClusterIP is the default Service type in Kubernetes. It exposes an application on an IP address reachable within the cluster.
- It is mainly used for internal communication between applications.
- Example:
Frontend Pod → Backend Service (ClusterIP) → Backend Pods

apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
    - port: 80
      targetPort: 8080

## Scenario question: 
Your frontend application needs to communicate with backend Pods, but you don't want the backend exposed externally. Which Service would you use?
Answer: ClusterIP, because it provides internal cluster access without directly exposing the Service externally.

## Q21. What is NodePort?
- NodePort exposes a Kubernetes Service on a static port across the cluster nodes.
- External clients can access the application using:
- NodeIP:NodePort
- The default NodePort range is 30000–32767.

Example:
apiVersion: v1
kind: Service
metadata:
  name: frontend-service
spec:
  type: NodePort
  selector:
    app: frontend
  ports:
    - port: 80
      targetPort: 8080
      nodePort: 30080

External access:
http://<NodeIP>:30080

## Scenario question: 
You want to expose an application externally for testing without provisioning a cloud load balancer. Which Service type would you use?
Answer: NodePort, because it exposes the application through a port on the Kubernetes nodes.

## Q22. What is LoadBalancer Service?
-LoadBalancer exposes a Kubernetes Service externally using a load balancer provided by the cloud platform or another supported infrastructure integration.
- For example, in AWS, an appropriate Kubernetes integration can provision an AWS load balancer.
- Example:
apiVersion: v1
kind: Service
metadata:
  name: application-service
spec:
  type: LoadBalancer
  selector:
    app: application
  ports:
    - port: 80
      targetPort: 8080

## Scenario question: 
You deployed an application on EKS and want users to access it through a public cloud load balancer. Which Service type could you use?
Answer: LoadBalancer, assuming the cluster has the required AWS load-balancer integration and configuration.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------
## Scenario-Based - K8s Service
## Q23. Your Pod IP changes after restart. How will the frontend access the backend?
- Use a Kubernetes Service with appropriate selectors. The frontend accesses the stable Service DNS name rather than the individual Pod IP.

## Q24. You need internal communication between microservices. Which Service type?
- ClusterIP.

## Q25. You want to expose an application using a node's IP and a port. Which Service type?
NodePort.

## Q26. You want a cloud-managed external load balancer. Which Service type?
LoadBalancer.

## Q27. Your Service is created, but it isn't forwarding traffic to Pods. What will you check?
kubectl get svc
kubectl describe svc <service-name>
kubectl get pods --show-labels
kubectl get endpointslices

I would verify:
- Service selector matches Pod labels.
- Pods are running and ready.
- Service port and targetPort are correct.
- EndpointSlices contain the expected backend endpoints.
- Network policies and networking configuration allow the traffic.
-------------------------------------------------------------------------------------------------------------------------------------------------------------------
