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

"Suppose we have 20 Docker containers running in our application. Managing all these containers manually becomes difficult, especially when application traffic increases.

Kubernetes helps us automate container management. It provides features like scaling, self-healing, load balancing, and automated deployment. For example, when traffic increases, Kubernetes can increase the number of application Pods based on the configured scaling mechanism."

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
- "Kubernetes follows a master-worker architecture, which is now commonly referred to as Control Plane and Worker Node architecture.
- The Kubernetes architecture is divided into two major parts: Control Plane and Worker Nodes.
The Control Plane is responsible for managing the cluster, making decisions, and maintaining the desired state, whereas Worker Nodes are responsible for running the application workloads.
- The Control Plane consists of four major components: API Server, etcd, Scheduler, and Controller Manager.
The API Server acts as the entry point for all Kubernetes requests. etcd stores the cluster's configuration and state. The Scheduler assigns Pods to suitable Worker Nodes, and the Controller Manager continuously monitors the cluster and ensures that the desired state is maintained.
- On the Worker Node side, we have Kubelet, Container Runtime, and Kube-proxy, where deployed.
Kubelet communicates with the API Server and ensures that the assigned Pods are running. The Container Runtime is responsible for running containers, and Kube-proxy implements Service networking rules to enable communication between applications.
- When we deploy an application using Kubernetes, the API Server processes the request, the controllers create the required Pods, the Scheduler assigns them to Worker Nodes, and Kubelet works with the Container Runtime to start the containers.
- Kubernetes continuously monitors the cluster and provides features such as self-healing, scaling, high availability, and automated application management."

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
- kubectl get pods
- kubectl describe pod <pod-name>
- kubectl logs <pod-name>
- kubectl get deployment

## Q11. Your application requires three replicas, but only two Pods are running. What will Kubernetes do?

- If the Pods are managed by a Deployment or ReplicaSet, Kubernetes continuously reconciles the actual state with the desired state.
- It detects that one replica is missing and attempts to create another Pod.
- I would troubleshoot using:
- kubectl get deployment
- kubectl get replicasets
- kubectl get pods
- kubectl describe deployment <deployment-name>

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

- When I execute kubectl apply -f deployment.yaml, Kubernetes follows a series of steps to create and deploy the application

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
## Q28. What is a DaemonSet in Kubernetes?

- A DaemonSet is a Kubernetes workload object that ensures a copy of a particular Pod runs on each eligible node in the cluster.
- Whenever a new eligible node is added, Kubernetes automatically schedules the DaemonSet Pod on that node. When a node is removed, its associated Pod is no longer needed.
- DaemonSets are commonly used for node-level services such as:
  - Log collection
  - Monitoring agents
  - Security agents
  - Storage-related services
- Examples include Fluent Bit, node-level monitoring agents, and certain networking components.
-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q29. Q2. What is the difference between Deployment and DaemonSet?

## Deployment	
- Runs a specified number of replicas	
- Pods can be scheduled across nodes	
- Used for application workloads	
- Scaling is based on replica count	
## DaemonSet
- Runs a Pod on each eligible node
- Pod placement follows node eligibility
- Used for node-level services
- Pod count follows eligible nodes
-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q30. Does DaemonSet run on every node?
- Not necessarily.
- It runs on every node that satisfies its scheduling requirements.
- Node selectors, affinity, taints, and tolerations can restrict where DaemonSet Pods run.
------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q31. Scenario: You added a new Worker Node, and a monitoring agent must automatically run on it. Which object will you use?
- DaemonSet.
- It ensures the monitoring agent is deployed on every eligible node, including newly added nodes.

## Q32. Scenario: You need a logging agent on all Worker Nodes. How will you implement it?
- I would create a DaemonSet with the logging agent image and configure its required volumes and permissions.
- When nodes join the cluster, Kubernetes automatically schedules the agent on eligible nodes.
------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q33. What is a Job in Kubernetes?
- A Job is a Kubernetes workload object used to run Pods that perform a task and complete successfully.
- Unlike a Deployment, which continuously maintains application replicas, a Job manages task execution until the required successful completions are achieved.
- Jobs are commonly used for:
  - Database migration
  - Data processing
  - Batch operations
  - Backup tasks
  - One-time scripts
------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q34. What happens if a Job Pod fails?
- The Job controller can create replacement Pods and retry the task according to the Job configuration and retry behavior.
- The Job can specify a backoffLimit to control retries before considering the Job failed.
-----------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q35. What is the difference between Job and Deployment?

## Job	
- Runs tasks until completion	
- Used for batch processing	
- Pods can complete successfully	
- Tracks successful completions	
## Deployment
- Runs continuously
- Used for application workloads
- Pods are expected to keep running
- Maintains desired replicas
-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q36. Scenario: You need to run a database migration script only once. Which object will you use?
- Job.
- A Job is suitable for running a task to completion rather than maintaining a continuously running application.
------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q37. What is a CronJob?
- A CronJob is a Kubernetes object that schedules Jobs to run at specified times or intervals using cron syntax.
- It is useful for automating recurring tasks such as:
  - Database backups
  - Daily reports
  - Cleanup tasks
  - Scheduled data processing
------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q38. What is the difference between Job and CronJob?
## Job	
- Executes a task	
- Usually one-time execution	
- No cron schedule required	
- Manages task completion	Creates Jobs according to schedule
## CronJob
- Schedules Jobs periodically
- Repeated execution
- Uses cron schedule
- Creates Jobs according to schedule
------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q39. Give an example of a CronJob.

apiVersion: batch/v1
kind: CronJob
metadata:
  name: backup-cron
spec:
  schedule: "0 2 * * *"
  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: backup
              image: busybox
              command: ["sh", "-c", "echo Backup started"]
          restartPolicy: OnFailure

- This schedules a Job daily at 2:00 AM, subject to the cluster's scheduling and timezone configuration.
-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q40. Scenario: Your company needs to execute a backup every night at 2 AM. What will you use?
- CronJob.
- I would configure a CronJob with the required schedule and define the backup task in its Job template.
-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q41. What is a ConfigMap?
- A ConfigMap is a Kubernetes object used to store non-sensitive configuration data separately from application container images.
- It allows us to configure applications without rebuilding the image for every environment-specific configuration change.
- Examples:
  - Application configuration
  - Environment variables
  - Configuration files
  - Service URLs
-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q42. How can we use ConfigMap inside a Pod?
- We can consume ConfigMaps through:
 - 1. Environment variables
 - 2. Environment variable references
 - 3. Mounted volumes containing configuration files
------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q43. What is the advantage of ConfigMap?
- It separates application configuration from the application image.
- For example, the same Docker image can be deployed in development, testing, and production with different configurations.
-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q44. Scenario: Your application needs a different API URL in Dev and Prod. Do you rebuild the Docker image?
- No.
- I can externalize the configuration using ConfigMaps and provide the appropriate environment-specific values during deployment.
------------------------------------------------------------------------------------------------------------------------------------------------------------------
## Q45. What is a Secret in Kubernetes?
- A Secret is a Kubernetes object used to store sensitive information such as passwords, tokens, and credentials.
- Secrets can be consumed by Pods through environment variables or mounted files.
- They help separate sensitive configuration from application code and container images.
------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q46. What is the difference between ConfigMap and Secret?
## ConfigMap	
- Stores non-sensitive configuration	
- Commonly stores URLs and settings	
- Data is not intended to be confidential	
- Does not provide secrecy by itself	
## Secret
- Stores sensitive configuration
- Commonly stores passwords and tokens
- Designed for sensitive values
- Base64 encoding alone is not encryption

- Important interview point: Kubernetes Secrets are base64-encoded by default, not automatically encrypted just because they are Secrets. Configure encryption at rest, RBAC, and least-privilege access appropriately.
-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q46. How do you create a Secret?
- kubectl create secret generic db-secret \
  --from-literal=username=admin \
  --from-literal=password='StrongPassword'
------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q47. Scenario: Your application needs database credentials. Where would you store them?
- I would use Kubernetes Secrets or an integrated external secrets management solution.
- For production, I would also ensure encryption at rest, restricted RBAC permissions, and secure secret delivery to workloads.
------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q48. What is a Namespace?
- A Namespace is a logical partition within a Kubernetes cluster used to organize and isolate resources.
- It allows multiple teams or environments to use the same cluster while separating their resources and applying policies independently.
- Examples:
   - Development
   - Testing
  - Production
------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q49. Why do we use Namespaces?
- Organize resources
- Separate teams and environments
- Apply resource quotas
- Configure access controls
- Apply namespace-scoped policies
-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q50. How do you list Namespaces?
- kubectl get namespaces
------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q51. How do you create a Namespace?
- kubectl create namespace dev
-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q52. How do you check Pods in a particular Namespace?
- kubectl get pods -n dev
-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q53. Scenario: Multiple teams are using the same Kubernetes cluster. How would you separate their resources?
- I would create separate Namespaces for teams or environments and configure RBAC, ResourceQuotas, and NetworkPolicies where required.
- Namespaces provide logical organization, but they are not by themselves a complete security boundary.
-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q54. You need to run a script once and ensure it completes successfully. Which object?
- Job.

## Q55. You need to execute a cleanup task every Sunday. Which object?
- CronJob.

## Q56. Your application configuration changes between environments, but the image remains the same. Which object?
- ConfigMap.

## Q57. Where should database passwords be stored?
- Secret or a suitable external secret manager.

## Q58. How do you separate Dev and Production workloads in one cluster?
- Namespaces, along with RBAC and appropriate resource and network policies.

## Q59. You need a monitoring agent on each node, a web application with three replicas, and a nightly backup. Which objects?
- Monitoring agent → DaemonSet
- Web application → Deployment
- Nightly backup → CronJob
-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q60. What is a PersistentVolume in Kubernetes?
- A PersistentVolume (PV) is a storage resource in a Kubernetes cluster that provides persistent storage to applications.
- It can be provisioned by an administrator or dynamically created through a StorageClass.
- Unlike a container's temporary filesystem, persistent storage can remain available even when a Pod is deleted or recreated, depending on the storage lifecycle and reclaim policy.
- Examples include:
   - AWS EBS
   - NFS
   - Azure Disk
   - Google Persistent Disk
 ------------------------------------------------------------------------------------------------------------------------------------------------------------------

 ## Q61. Why do we need PersistentVolumes?
- Containers have ephemeral filesystems. If a container is recreated, data stored only in its writable container layer may be lost.
- PersistentVolumes allow applications to store data independently of the container lifecycle.
- For example, a database running in Kubernetes needs persistent storage to retain database files even if its Pod restarts.
------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q62. What are the important PV access modes?
- Access mode	Meaning
- ReadWriteOnce (RWO)	Volume can be mounted read-write by a single node
- ReadOnlyMany (ROX)	Volume can be mounted read-only by multiple nodes
- ReadWriteMany (RWX)	Volume can be mounted read-write by multiple nodes
- ReadWriteOncePod (RWOP)	Volume can be mounted read-write by a single Pod

- Interview note: Access modes describe supported attachment/mount behavior; they do not independently enforce filesystem-level write protection or guarantee that every storage backend supports every mode.
------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q63. What is a PersistentVolumeClaim?
- A PersistentVolumeClaim (PVC) is a request for storage made by an application or user.
- It specifies storage requirements such as capacity, access modes, and optionally a StorageClass.
- Kubernetes matches the PVC with a suitable PersistentVolume or dynamically provisions storage through a StorageClass.
- A Pod uses the PVC to access persistent storage.
------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q64. What is the difference between PV and PVC?
## PV	
- Represents storage resource	
- Cluster-level resource	
- Provides storage capacity	
- Can be statically or dynamically provisioned
## PVC
- Represents a storage request
- Namespaced resource
- Requests storage capacity
- Can bind to a suitable PV
------------------------------------------------------------------------------------------------------------------------------------------------------------------  
## Q65. Explain the PVC binding process.
- When an application requests storage:
1. A PVC is created.
2. Kubernetes searches for a suitable PV.
3. If a matching PV exists, it binds the PVC to that PV.
4. If dynamic provisioning is configured, Kubernetes can provision a new volume.
5. The Pod references the PVC.
6. The storage is mounted into the Pod.
------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q67. What is a StorageClass?
- A StorageClass defines how storage should be dynamically provisioned in Kubernetes.
- It allows administrators to configure different storage types, performance levels, and provisioning parameters.
- For example, in Amazon EKS, a StorageClass can use the EBS CSI driver to dynamically provision EBS volumes when a PVC is created.
-----------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q68. What is Dynamic Provisioning?
- Dynamic provisioning means Kubernetes automatically creates the required storage when an application requests it through a PVC and StorageClass.
- We don't need to manually create a PersistentVolume for every application.
------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q69. What is Static Provisioning?
- Static provisioning means an administrator manually creates PersistentVolumes in advance.
- When a PVC is created, Kubernetes binds it to a suitable available PV.
-----------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q70. Difference between Static and Dynamic Provisioning?
## Static Provisioning	
- Admin creates PV manually	
- Storage exists before PVC binding	
- Requires manual management	
- Suitable for pre-existing storage	
## Dynamic Provisioning
- Storage is provisioned automatically
- PVC can trigger storage creation
- Reduces manual storage management
- Suitable for automated cloud deployments
------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q71. Kubernetes Storage YAML Examples
- PersistentVolumeClaim
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: gp3
  resources:
    requests:
      storage: 5Gi

This PVC requests 5 GiB of storage using a StorageClass named gp3, assuming that StorageClass exists and supports the requested requirements.
Pod using PVC
apiVersion: v1
kind: Pod
metadata:
  name: storage-pod
spec:
  containers:
    - name: app
      image: nginx
      volumeMounts:
        - name: app-storage
          mountPath: /data
  volumes:
    - name: app-storage
      persistentVolumeClaim:
        claimName: app-pvc

The PVC is mounted inside the container at /data.
-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q72. What is a Reclaim Policy?
- A reclaim policy defines what happens to the underlying storage when its PersistentVolumeClaim is released.
- Policy	Meaning
 - Retain	Keeps the underlying storage for manual recovery or cleanup
 - Delete	Deletes the associated storage resource when supported by the provisioner
 - Recycle	Deprecated; not recommended

- For important production data, I would carefully configure the reclaim policy and backups. Retain can help preserve data for recovery, but it does not replace backups.
------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q73. Your database Pod is deleted. Will its data be lost?
- If the database stores data only in the container's ephemeral filesystem, the data may be lost.
- If it uses a properly configured PersistentVolume through a PVC, the data can remain available after Pod deletion or recreation, depending on the storage lifecycle and reclaim policy.
------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q74. Your PVC is stuck in Pending. How will you troubleshoot?
- I would check:
kubectl get pvc
kubectl describe pvc <pvc-name>
kubectl get pv
kubectl get storageclass
kubectl get events

Possible causes:
- No matching PV available
- Incorrect StorageClass
- Insufficient storage capacity
- Unsupported access mode
- CSI driver issues
- Provisioning failures
- Volume topology or availability-zone constraints
-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q75. Your Pod is stuck in ContainerCreating and storage is not mounting. What will you check?

kubectl describe pod <pod-name>
kubectl get pvc
kubectl describe pvc <pvc-name>
kubectl get pv

- I would investigate volume attachment errors, CSI driver health, node compatibility, permissions, and storage availability.
-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q76. In AWS EKS, which storage would you use for a database Pod?
- For block storage, I could use Amazon EBS through the EBS CSI driver and a suitable StorageClass.
- For shared filesystem access across multiple nodes, Amazon EFS through the EFS CSI driver may be appropriate.
- The selection depends on application requirements, access modes, performance, availability, and architecture.
------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q77. What is Kubernetes Networking?
- Kubernetes networking allows communication between:
- Pod to Pod
- Pod to Service
- Pod to External systems
- External users to applications running inside Kubernetes
------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q78. What is CNI?
- CNI stands for Container Network Interface.
- It is a standard used by Kubernetes container runtimes and networking plugins to configure container networking.
- Examples:
 - Calico
 - Cilium
 - Flannel
 - Amazon VPC CNI

- "CNI is responsible for providing network connectivity to Kubernetes Pods. It assigns IP addresses and configures networking so that Pods can communicate with other Pods and network endpoints."
------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q79. What is Kubernetes DNS?
- Kubernetes DNS allows applications to communicate with Services using names instead of remembering their IP addresses.
- For example: http://backend-service
- Instead of accessing a changing Pod IP directly.
------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q80. What is CoreDNS?
- CoreDNS is the DNS server commonly deployed in Kubernetes clusters.
- It resolves Kubernetes service names into IP addresses.
- DNS naming format : A Service's fully qualified domain name (FQDN) commonly follows:
  service-name.namespace.svc.cluster.local
- Example:
backend-service.default.svc.cluster.local
------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q81. How does one Pod communicate with another Pod in a different namespace?
- "Pods can communicate using Kubernetes networking. If the destination application is exposed through a Service, I can use its DNS name. For cross-namespace communication, I use the Service name along with its namespace, such as backend-service.production.svc.cluster.local."
- Practical commands
kubectl get pods -o wide
kubectl get svc -A
kubectl get pods -n kube-system
kubectl exec -it frontend-pod -- nslookup backend-service
-----------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q82. What is Ingress?
- Ingress is a Kubernetes API resource that manages external HTTP and HTTPS access to Services inside a cluster.
- It supports routing based on:
  - Hostname
  - URL path
  - TLS configuration
-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q83. What is an Ingress Controller?
- An Ingress resource defines routing rules, but an Ingress Controller implements those rules.
- Examples:
  - NGINX Ingress Controller
  - Traefik
  - HAProxy Ingress
  - AWS Load Balancer Controller
-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q84. Ingress vs LoadBalancer Service

## Ingress	
- HTTP/HTTPS routing
- Can route multiple applications using host/path rules
- Requires an Ingress Controller
- Can consolidate application routing	
## LoadBalancer Service
- Exposes a Service externally
- Typically exposes an individual Service
- Requires supported load-balancer integration
- Often creates separate external LB per Service

- Example Ingress YAML
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
spec:
  ingressClassName: nginx
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80


- Important: This requires a compatible Ingress Controller to be installed and configured.
-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q84. How do you expose an application to external users?
- "I can expose the application using a LoadBalancer Service or Ingress. For multiple web applications, I generally use an Ingress Controller with hostname or path-based routing, along with TLS configuration."
-----------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q85. What is NetworkPolicy?
- NetworkPolicy is a Kubernetes resource used to control network traffic entering and leaving selected Pods.
- It supports:
  - Ingress rules — incoming traffic
  - Egress rules — outgoing traffic
  - Pod selectors
  - Namespace selectors
  - IP block rules
- Example scenario
You have:
- Frontend Pods
- Backend Pods
- Database Pods
Requirement: Only Backend Pods should communicate with Database Pods.
You can apply a NetworkPolicy selecting database Pods and allowing ingress only from backend Pods.

Interview answer:

"NetworkPolicy provides network-level access control between Pods. I can restrict which Pods or namespaces are allowed to communicate with a particular application. The cluster networking plugin must support NetworkPolicy enforcement."
-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q86. Pod can access its IP but cannot access another Service. How do you troubleshoot?

1. Check Pod status.
2. Verify Service exists.
3. Check Service selector.
4. Verify EndpointSlices.
5. Check DNS resolution.
6. Check NetworkPolicies.
7. Verify CNI/networking health.
   
kubectl get pods -o wide
kubectl get svc
kubectl get endpoints
kubectl get endpointslices
kubectl describe svc backend-service
kubectl get networkpolicy -A

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q87. Ingress is created, but the application is not accessible.
- Check:
 - Ingress Controller is running.
 - Ingress resource and hostname rules.
 - Backend Service name and port.
 - Service endpoints.
 - DNS points to the correct external address.
 - Load balancer and firewall/security group rules.
 - TLS configuration, if HTTPS is used.
-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q88. Two applications are running in different namespaces. Can they communicate?
- Yes. Kubernetes networking normally allows Pod communication across namespaces unless restrictions are applied.
- They can communicate using a Service DNS name, for example:
api-service.dev.svc.cluster.local
------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q89.What is RBAC?
- RBAC stands for Role-Based Access Control.
- It controls who can perform which actions on Kubernetes resources.
For example:
- A developer can view Pods.
- A DevOps engineer can deploy applications.
- An administrator can manage cluster resources.

## RBAC components
## Component	  Purpose
Role	      --> Defines permissions within a namespace
RoleBinding	--> Assigns a Role to a user, group, or ServiceAccount within a namespace
ClusterRole	--> Defines cluster-wide or reusable permissions
ClusterRoleBinding --> Assigns ClusterRole permissions at cluster scope

## Role vs ClusterRole
## Role
Namespace-scoped	
Access to resources within a namespace	
Bound using RoleBinding	
## ClusterRole
Cluster-scoped permissions or reusable rules
Can grant access to cluster-scoped resources or namespaced resources across namespaces when bound cluster-wide
Bound using ClusterRoleBinding or RoleBinding

## Example: Role YAML
Allow viewing Pods in a namespace:
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: dev
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]


Example: RoleBinding
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: pod-reader-binding
  namespace: dev
subjects:
  - kind: User
    name: developer
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
-----------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q90. How do you give a developer read-only access to Pods?
- "I create a Role with get, list and watch permissions for Pods and bind it to the developer using a RoleBinding. This follows the principle of least privilege."
------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q91. What is a ServiceAccount?
- A ServiceAccount provides an identity to applications or processes running inside Kubernetes.
- It allows workloads to authenticate to the Kubernetes API when they need to interact with cluster resources.
Examples:
- A Pod accessing Kubernetes API.
- A deployment automation process.
- An application reading specific Kubernetes resources.
-----------------------------------------------------------------------------------------------------------------------------------------------------------------

## User account vs ServiceAccount
## User	
Represents a human or external identity	
Used by developers and administrators	
Managed through external identity systems or cluster authentication	
## ServiceAccount
Represents an application/workload identity
Used by Pods and automated processes
Kubernetes resource

Example
apiVersion: v1
kind: ServiceAccount
metadata:
  name: app-service-account
  namespace: dev


Assign it to a Pod:
apiVersion: v1
kind: Pod
metadata:
  name: app-pod
spec:
  serviceAccountName: app-service-account
  containers:
    - name: nginx
      image: nginx
      
------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q92. Why do we use ServiceAccounts?
- "We use ServiceAccounts to provide identities to applications running inside Kubernetes. Through RBAC, we grant only the required permissions to these identities, avoiding unnecessary administrative access."
-----------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q93. What is a Secret?
A Secret stores sensitive information such as:
- Database passwords
- API tokens
- Credentials
- Certificates
- --------------------------------------------------------------------------------------------------------------------------------------------------------------

## Secret vs ConfigMap
## ConfigMap	Secret
Non-sensitive configuration	
Plain configuration data	
Used for environment variables or mounted files	
# Secret
Sensitive configuration
Secret data
Used for credentials, tokens and keys

Important interview point: Kubernetes Secret values are base64-encoded by default, which is not encryption. Secure access with RBAC and configure encryption at rest where appropriate.

----------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q94. How do you secure a Kubernetes cluster?
- "I follow least-privilege access using RBAC, use ServiceAccounts for workloads, secure sensitive information, restrict Pod communication using NetworkPolicies, scan container images, avoid privileged containers, and enable monitoring and audit logging."
------------------------------------------------------------------------------------------------------------------------------------------------------------------

##  Kubernetes Troubleshooting
## Q95. Common Pod issues
## Issue	            Meaning	                                                   Troubleshooting
Pending	          --> Pod not scheduled or waiting for required resources	-->    Check events, resources, PVC
CrashLoopBackOff	--> Container repeatedly crashes	                      -->    Check logs and configuration
ImagePullBackOff	--> Image cannot be pulled	                            -->    Check image name, registry credentials
OOMKilled	        --> Container exceeded memory limit	                    -->    Review memory usage and limits
Running but not Ready	--> Readiness checks or application health failing	-->    Check probes and application logs

-----------------------------------------------------------------------------------------------------------------------------------------------------------------

## Important commands
kubectl get pods -A
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl logs <pod-name> --previous
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl top pods
kubectl top nodes

-----------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q96. Scenario: Pod is in CrashLoopBackOff. What do you do?
- "First, I check the Pod status and describe the Pod to understand the events. Then I check current and previous container logs. I verify application configuration, environment variables, Secrets, dependencies, health probes and resource limits. After identifying the root cause, I fix it and verify that the Pod becomes Ready."
----------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q97. Requests vs Limits
## Requests	
Resources Kubernetes uses for scheduling	
CPU and memory reservation for scheduling
## Limits
Maximum resource consumption allowed
CPU throttling or memory termination may occur when exceeded

Example:
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "256Mi"
    
-----------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q98. What happens when a container exceeds its memory limit?
- The container may be terminated due to OOM (Out Of Memory), and Kubernetes may restart it depending on the Pod's restart policy.
----------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q99. What is HPA?
- HPA automatically adjusts the number of Pod replicas based on observed metrics, such as CPU or memory utilization, when configured and supported.

Example:
kubectl autoscale deployment nginx \
  --cpu-percent=50 \
  --min=2 \
  --max=10

This configures scaling between 2 and 10 replicas with a CPU utilization target of 50%.

--------------------------------------------------------------------------------------------------------------------------------------------------------------
## HPA vs Cluster Autoscaler
## HPA	
Scales Pod replicas
Responds to workload metrics	
Workload-level scaling	
## Cluster Autoscaler
	Scales cluster worker nodes
  Responds to unschedulable Pods and node utilization policies
  Infrastructure-level scaling
Interview answer:
- "HPA increases or decreases application replicas based on metrics, whereas Cluster Autoscaler adjusts the number of worker nodes when additional node capacity is required or nodes can be removed."
-----------------------------------------------------------------------------------------------------------------------------------------------------------------
## Important Kubernetes Commands 
## Command	                                         Purpose
kubectl get all	                                    View common resources in current namespace
kubectl get pods -A	                                View Pods across namespaces
kubectl describe pod <name>                        	Detailed Pod information and events
kubectl logs <pod>	                                View container logs
kubectl exec -it <pod> -- sh	                      Open shell inside container
kubectl apply -f file.yaml	                        Apply configuration
kubectl delete -f file.yaml	                        Delete resources defined in file
kubectl rollout status deployment/<name>          	Check rollout status
kubectl rollout history deployment/<name>         	View deployment revisions
kubectl rollout undo deployment/<name>	            Roll back deployment
kubectl scale deployment <name> --replicas=3	      Change replica count
kubectl top pods	                                  View Pod resource usage
kubectl get events	                                View cluster events

They can communicate using a Service DNS name, for example:
api-service.dev.svc.cluster.local

------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q100. What is Helm?
- Helm is a package manager for Kubernetes.
- It helps us deploy, manage, upgrade, and roll back Kubernetes applications using reusable packages called Charts.
- Instead of manually maintaining multiple Kubernetes YAML files, Helm allows us to create templates and manage application configuration centrally.

Interview answer
"Helm is a package manager for Kubernetes. It helps us manage Kubernetes manifests using reusable charts and templates. We use Helm to install, upgrade, rollback, and manage applications in Kubernetes environments."

-----------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q101. What is a Helm Chart?
- A Helm Chart is a package containing the files and templates required to deploy an application into Kubernetes.
- A typical Helm chart structure:

myapp/
├── Chart.yaml
├── values.yaml
├── templates/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── ingress.yaml
└── charts/

----------------------------------------------------------------------------------------------------------------------------------------------------------------

## File	           Purpose
Chart.yaml	  -->  Chart metadata, name, version
values.yaml	  -->  Default configurable values
templates/	  -->  Kubernetes manifest templates
charts/	      -->  Dependencies or subcharts

---------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q102. What is values.yaml?
- values.yaml stores configurable parameters for the application.
- Example:
replicaCount: 2

image:
  repository: nginx
  tag: "1.27"

service:
  type: ClusterIP
  port: 80

These values can be reused inside Kubernetes manifest templates.

------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q103. What are Helm Templates?
- Helm templates are Kubernetes YAML files containing template expressions.
- Example templates/deployment.yaml:
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}
    spec:
      containers:
        - name: nginx
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          ports:
            - containerPort: 80

Here:
- .Release.Name represents the release name.
- .Values.replicaCount reads from values.yaml.
- .Values.image.repository reads the image repository.
-----------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q104. What is a Helm Release?
- A Release is an installed instance of a Helm Chart in a Kubernetes cluster.
-For example, installing the same chart into two environments can create separate releases:
- myapp-dev
- myapp-prod
Each release can have its own configuration and lifecycle.
----------------------------------------------------------------------------------------------------------------------------------------------------------------

## Helm Commands — Important for Interviews
## Command	                      Use
helm version	             -->  Check Helm version
helm repo add stable <url>	 -->  Add a chart repository
helm repo update	         -->  Update repository metadata
helm search repo nginx	     -->  Search charts
helm create myapp	         -->  Create a chart scaffold
helm lint ./myapp	         -->  Validate chart structure
helm template myapp ./myapp	 -->  Render templates locally
helm install myapp ./myapp	 -->  Install chart
helm list	                 -->  List releases
helm upgrade myapp ./myapp	 -->  Upgrade release
helm rollback myapp 1	     -->  Roll back to revision 1
helm uninstall myapp	     -->  Uninstall release
helm history myapp	         -->  View release revisions
helm get values myapp        -->  View release values

---------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q105. You need to deploy the same application in Dev, QA, and Production. How would you use Helm?
- "I create a reusable Helm chart and maintain environment-specific values files, such as values-dev.yaml, values-qa.yaml, and values-prod.yaml. During deployment, I pass the appropriate values file. This keeps the chart reusable and the environments configurable."

Example:
helm upgrade --install myapp ./mychart \
  -f values-prod.yaml
  
-----------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q106. A Helm deployment upgrade caused application issues. How do you roll back?
- helm history myapp
- helm rollback myapp 2
- "I check the release history, identify the last stable revision, and roll back. Then I verify the Pods, Services, and application health."
----------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q107. How do you validate a Helm chart before deployment?
- helm lint ./mychart
- helm template myapp ./mychart
- I validate chart structure and render the templates to inspect the generated Kubernetes manifests before applying them.
----------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q108. What is a Kubernetes upgrade?
- A Kubernetes upgrade means moving a cluster from one supported Kubernetes version to another to get security fixes, bug fixes, and newer features.

For example:
- Control plane upgrade
- Worker node upgrade
- Updating compatible add-ons
- Updating node components and workloads when required
## Why do we upgrade Kubernetes?
- Security patches
- Bug fixes
- New Kubernetes features
- Support for current versions
- Compatibility and maintenance
## Important upgrade considerations
1. Check Kubernetes version compatibility and supported upgrade paths.
2. Review deprecated APIs.
3. Back up important cluster data.
4. Check add-on compatibility, such as CNI, CSI, CoreDNS and kube-proxy.
5. Upgrade control plane and worker nodes using the platform's supported procedure.
6. Drain and upgrade nodes carefully.
7. Validate workloads after the upgrade.

## What is kubectl drain?
It safely marks a node unschedulable and evicts eligible Pods so maintenance can be performed.
kubectl drain worker-1 --ignore-daemonsets

## What is kubectl cordon?
It marks a node as unschedulable for new Pods but does not evict existing Pods.
kubectl cordon worker-1

## What is kubectl uncordon?
It allows new Pods to be scheduled on a node again.
kubectl uncordon worker-1

## Interview question: How do you upgrade a Kubernetes worker node?

"First, I check cluster and node version compatibility and review the upgrade plan. I cordon and drain the node to safely move workloads, upgrade the node components or replace it with a node running the target version, then validate node readiness and application health. I repeat this gradually for other nodes, respecting PodDisruptionBudgets and workload availability."
---------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q109. What is Kubernetes Backup?
- Backup means creating copies of important cluster data so we can recover after accidental deletion, corruption, or failure.
Important things to consider backing up:
- Kubernetes cluster configuration
- etcd data
- Persistent application data
- Kubernetes manifests and Helm values
- Secrets and configuration
- Storage snapshots

## What is etcd?
- etcd is a distributed key-value store that stores Kubernetes cluster state and configuration.
- It stores information about Kubernetes objects such as Pods, Deployments, Services, and other cluster resources.

## Interview answer:
- "etcd is the backing datastore of Kubernetes. It stores cluster state and configuration. Backing up etcd is important for recovering the control plane state in self-managed Kubernetes clusters."

## How do you back up etcd?
- In a self-managed cluster, etcd backup can be performed using etcdctl snapshot save.
- Example:
ETCDCTL_API=3 etcdctl snapshot save snapshot.db

In real environments, you must provide the correct endpoint, certificates, and authentication configuration.

Verify snapshot:
ETCDCTL_API=3 etcdctl snapshot status snapshot.db

## How do you restore etcd?
Restore is performed using the supported etcd snapshot restoration procedure, typically involving restoring the snapshot and bringing up etcd with the appropriate configuration.

Example command:
etcdctl snapshot restore snapshot.db

----------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q110. What is Velero?
- Velero is a tool used for Kubernetes backup and disaster recovery.
- It can help back up and restore Kubernetes resources and, with supported integrations, persistent volume data.
Typical use cases:
- Namespace backup
- Resource recovery
- Migration between clusters
- Disaster recovery
  
## Interview question: A namespace was accidentally deleted. How do you recover it?
- "If backups are configured, I identify the latest valid backup and restore the namespace resources using the backup tool, such as Velero. I also verify persistent volume data recovery, Secrets, ConfigMaps, Services, and application health. I check the recovery process against the organization's RPO and RTO."
----------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q111. What is EKS?
- Amazon EKS stands for Amazon Elastic Kubernetes Service.
- It is AWS's managed Kubernetes service that helps us run Kubernetes clusters without manually managing the Kubernetes control plane infrastructure.
--------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q112. EKS Troubleshooting Scenarios

## Scenario 1: Pod is Pending in EKS
Check:
kubectl describe pod <pod-name>
kubectl get nodes
kubectl get events

Potential reasons:
- Insufficient node CPU or memory
- Node selector or affinity mismatch
- Taints and tolerations
- PVC not bound
- Node group capacity issue

## Scenario 2: Pod cannot pull image from ECR
Check:
- Correct ECR image URI and tag
- Node IAM permissions or configured image-pull credentials
- Network access to ECR
- ECR repository policy
- Required endpoints or NAT connectivity
Scenario 3: Application is not accessible externally
Check:
- Kubernetes Service
- Ingress or AWS Load Balancer Controller
- Target group health
- Security groups
- Subnet and load balancer configuration
- Pod readiness and application port

## Common EKS Commands
aws eks list-clusters --region ap-southeast-1

aws eks describe-cluster \
  --name eks-myntra \
  --region ap-southeast-1

Configure kubectl:
aws eks update-kubeconfig \
  --name eks-myntra \
  --region ap-southeast-1

Verify:
kubectl get nodes
kubectl get pods -A
kubectl get svc -A

-----------------------------------------------------------------------------------------------------------------------------------------------------------------

## Advanced Kubernetes Scenario-Based Interview Questions

1. Deployment Scenarios
## Q1. Your application deployment is successful, but users are getting errors. What will you do?
Investigation:
kubectl get deployments
kubectl get pods
kubectl get svc
kubectl describe deployment <deployment-name>
kubectl logs <pod-name>
kubectl get endpointslices

Check:
- Pod readiness
- Application logs
- Service selector and port
- Ingress configuration
- Database connectivity
- Recent deployment changes
Interview answer:
- "First, I verify whether Pods are running and Ready. Then I check application logs, Service configuration, EndpointSlices, and Ingress routing. I also check dependencies such as databases. If the issue started after a deployment, I compare the changes and consider rolling back to the last stable revision."

## Q2. Your Deployment is stuck during rollout. How do you troubleshoot?
kubectl rollout status deployment/myapp
kubectl rollout history deployment/myapp
kubectl describe deployment myapp
kubectl get pods
kubectl get events

Possible causes:
- ImagePullBackOff
- Readiness probe failure
- Insufficient resources
- PVC issue
- Deployment strategy constraints
Interview answer:
"I inspect rollout status, Deployment events, and Pod conditions. I identify which new ReplicaSet or Pods are failing and check logs and configuration. I resolve the root cause or roll back to a healthy revision if production availability is affected."

2. Scaling Scenarios
## Q3. Application traffic increases suddenly. How will you scale it?
- "I check CPU, memory, request load, and application performance. If horizontal scaling is appropriate, I configure HPA based on suitable metrics. I also verify that the cluster has enough node capacity. If Pods remain unschedulable because of insufficient resources, I investigate Cluster Autoscaler or the configured node scaling mechanism."

Commands:
kubectl top pods
kubectl top nodes
kubectl get hpa
kubectl describe hpa
kubectl get pods -o wide

## Q4. HPA is not scaling Pods. What do you check?
- Is Metrics Server or the required metrics provider working?
- Are resource requests configured for CPU-based utilization?
- Is HPA target configuration correct?
- Are metrics available?
- Are minimum and maximum replica values appropriate?
- Are there scaling restrictions or errors?
kubectl get hpa
kubectl describe hpa <hpa-name>
kubectl top pods

3. Storage Scenarios
## Q5. A PVC is stuck in Pending. What will you do?
Check:
kubectl get pvc
kubectl describe pvc <pvc-name>
kubectl get pv
kubectl get storageclass
kubectl get events

Potential reasons:
- No matching StorageClass
- Storage provisioning failure
- Unsupported access mode
- Insufficient storage capacity
- Cloud permissions or CSI driver problem
Interview answer:
- "I describe the PVC and check events to identify why it is not binding. I verify the StorageClass, access mode, requested capacity, and storage provisioner. In EKS, I also investigate the relevant CSI driver and AWS permissions."

## Q6. A Pod is deleted. How do you ensure its database data is not lost?
- "I use persistent storage rather than relying on the container's writable filesystem. I configure a PVC backed by a suitable PV or dynamic StorageClass. The replacement Pod mounts the same claim, so the data can persist beyond Pod deletion, subject to storage and workload configuration."

4. Networking Scenarios
## Q7. Pods are running, but the Service is not routing traffic.
Check:
kubectl get svc
kubectl get pods --show-labels
kubectl describe svc <service-name>
kubectl get endpointslices
kubectl get networkpolicy

Possible reasons:
- Incorrect Service selector
- Incorrect targetPort
- Pods not Ready
- NetworkPolicy blocking traffic
- CNI issue
Answer:
- "I verify that the Service selector matches the Pod labels and that the targetPort is correct. I inspect EndpointSlices to confirm eligible endpoints are registered. Then I check readiness, NetworkPolicies, and the cluster networking components."

## Q8. DNS resolution is failing inside a Pod.
kubectl get pods -n kube-system
kubectl get svc -n kube-system
kubectl logs -n kube-system deployment/coredns

Check:
- CoreDNS Pod status
- DNS Service configuration
- Pod DNS settings
- Network connectivity to DNS
- DNS configuration and policies
Answer:
- "I test DNS resolution from inside the affected Pod, then inspect CoreDNS health and logs. I check the DNS Service, Pod DNS configuration, and network policies or CNI issues that may block DNS traffic."

5. Node Failure Scenarios
## Q9. One worker node becomes NotReady. What happens?
- Kubernetes detects node health problems.
- Pods on that node may become unavailable.
- Controllers may recreate workloads on healthy nodes.
- Rescheduling depends on capacity, scheduling constraints, storage, and eviction behavior.
- Stateful workloads may require additional recovery steps.
Check:
kubectl get nodes
kubectl describe node <node-name>
kubectl get pods -o wide
kubectl get events

Interview answer:
- "I identify why the node became NotReady by checking node conditions, events, and infrastructure health. I verify workload availability on other nodes and ensure sufficient capacity. If necessary, I cordon and drain the node according to the recovery plan, then repair or replace it."

## Q10. All Pods on a node are experiencing high CPU.
kubectl top nodes
kubectl top pods -A
kubectl describe node <node-name>

Investigate:
- CPU-heavy applications
- Missing or inappropriate resource limits
- Node overcommitment
- Unexpected workload spikes
- Background processes
Don't immediately restart the node; identify the root cause first.

6. Production Incident Scenarios
## Q11. A new deployment causes production downtime. What do you do?
- "First, I focus on restoring service. I check rollout status and application health. If the new version is responsible and rollback is safe, I roll back to the previous stable revision. After service recovery, I investigate logs, configuration changes, and deployment history to identify the root cause and prevent recurrence."
kubectl rollout history deployment/myapp
kubectl rollout undo deployment/myapp
kubectl rollout status deployment/myapp

## Q12. A Pod is OOMKilled repeatedly.
- "I check Pod events, memory usage, application logs, and configured resource limits. I determine whether the application has a memory leak, a workload spike, or an undersized limit. Then I correct the application or right-size resources based on observed usage rather than blindly increasing memory."
kubectl describe pod <pod-name>
kubectl top pod <pod-name>
kubectl logs <pod-name> --previous
-----------------------------------------------------------------------------------------------------------------------------------------------------------------
