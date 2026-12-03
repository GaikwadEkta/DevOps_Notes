
**1) What is Docker?**
- Docker is an open-source containerization platform used to build, package, deploy and run applications inside lightweight, isolated environments called containers. 
OR 
- Docker is an open-source containerization platform used to package an application along with its dependencies, libraries, configuration and runtime environments into a container.

------------------
**Real-world use cases of Docker:**
**1. Microservices architecture -**
- Run different application services in separate containers, such as user service, payment service and order service.
**2. CI/CD pipeline -**
- Jenkins can build Docker images and deploy containers as part of an automated pipeline.
**3. Cloud deployment -** 
- Dockerized applications can be deployed using AWS ECS, EKS and other container platforms.
**4. Development environment -**
- Developers can run applications and databases in containers without installing every dependency directly on their laptops.

--------------------------------------------------------------------------------------------------------------------------------------------------------------------
**2) Why we use Docker?**
**Interview answer:**
**"- We use Docker to containerize applications. It helps us maintain consistency across development, testing and production environments. It also provides isolation, portability and efficient resource utilization."**

-------------------
**Advantages:**
- **Portability:** Run the same containerized application across compatible environments.
- **Lightweight:** Containers don't need a separate full guest OS.
- **Scalability:** Easily create multiple container instances when application demand increases.
- **Isolation:** Applications run in separate isolated environments.
- **Faster deployment:** Containers can start quickly.
- **Consistency:** Reduces environment-related issues.
- **Resource efficiency:** Multiple containers can share the host operating system kernel.

Suppose we develop a Python application on our laptop.

Our application works perfectly, but when we deploy it on another server, it fails because:
- Python versions are different.
- Required libraries are missing.
- Dependencies are incompatible.
- Environment configurations are different.
This is a common problem in software development.

**Docker solves this problem by packaging the application and its dependencies into a container.**

समजा आपण आपल्या laptop वर application तयार केले आणि ते व्यवस्थित चालत आहे. पण तेच application दुसऱ्या server वर deploy केल्यावर dependencies किंवा versions वेगळे असल्यामुळे चालत नाही.
Docker application सोबत लागणाऱ्या dependencies आणि configurations एका container मध्ये package करतो.
त्यामुळे वेगवेगळ्या environments मध्ये application चालवणे सोपे होते.

**"Docker helps developers and DevOps engineers build, package and deploy applications consistently across different environments."**
<img width="1717" height="867" alt="image" src="https://github.com/user-attachments/assets/7ba8a028-a65e-4693-9122-585d38930205" />

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

**3) What is Containerization?**
- Containerization is a process of packaging an application and its dependencies into a lightweight, portable and isolated unit called a container.

How does it work?
1. Developer writes application code.
2. Developer creates a Dockerfile.
3. Docker builds an image using the Dockerfile.
4. Docker runs the image as a container.
5. The container executes the application.
<img width="1200" height="675" alt="image" src="https://github.com/user-attachments/assets/fdf3dd7d-698e-4a18-8473-1dd22d915900" />

----------------------
**Important terms:**
- **Dockerfile -->**	Instructions to build an image
- **Docker Image -->**	Read-only template used to create containers
- **Docker Container -->**	Running instance of an image

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

**4) Container vs Virtual Machine (VM)**
- Suppose we have one physical server.
- Using virtualization, we can create three VMs, each having its own operating system.
- Using Docker, we can run multiple containers on the same host OS without installing a separate full operating system for every container.

- "The **main difference** is that virtual machines require a separate guest operating system, whereas Docker containers share the host operating system kernel. - - That's why containers are generally lightweight and start faster than virtual machines."

**Virtual Machine architecture:**
- Physical hardware
- Host operating system
- Hypervisor
- Multiple virtual machines
- Each VM has its own guest OS, libraries and application.
  
**Docker container architecture:**
- Physical hardware
- Host operating system
- Docker Engine
- Multiple containers
- Containers share the host OS kernel while maintaining process and resource isolation.

<img width="1491" height="858" alt="image" src="https://github.com/user-attachments/assets/09c107c7-fbd1-4a98-9144-8e68dcc947c0" />


-------------------------------------------------------------------------------------------------------------------------------------------------------------------

**5) Can Docker containers run different operating systems?**
- "Containers share the host kernel, so they cannot independently run a completely different kernel. For example, Linux containers require a Linux kernel. On Windows and macOS, Docker Desktop uses a Linux virtual machine to run Linux containers."

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

**6) Are Docker containers completely isolated?**
- "No. Docker containers provide process and resource isolation using Linux kernel features such as namespaces and cgroups, but they share the host kernel. They are not equivalent to full virtual machines in terms of isolation."

------------------------------------------------------------------------------------------------------------------------------------------------------------------

**7) Disadvantages / Limitations of Docker**
1. Shared kernel: Containers share the host kernel, so they don't provide the same isolation boundary as VMs.
2. Persistent storage management: Container writable data can be lost when a container is removed unless appropriate storage is configured.
3. Networking complexity: Managing communication between multiple containers can become complicated.
4. Monitoring: Large container environments require proper monitoring and logging.
5. Security risks: Misconfigured containers, excessive privileges and vulnerable images can create security risks.
6. Management complexity: Large-scale container deployments need orchestration tools like Kubernetes.

-----------------------------------------------------------------------------------------------------------------------------------------------------------------

**8) What is the difference between Docker and Containerization?**
"Containerization is a technology or process of packaging applications with their dependencies into containers. Docker is a platform that helps us implement containerization."

----------------------------------------------------------------------------------------------------------------------------------------------------------------
**9) What happens when a Docker container is deleted?**
"When we delete a container, its writable layer and data stored only inside that layer are removed. However, the Docker image and separately stored volume data remain unless we explicitly remove them."

----------------------------------------------------------------------------------------------------------------------------------------------------------------
**10) Can we run multiple containers on a single machine?**
"Yes, we can run multiple containers on a single machine. Docker provides isolation between containers, and they can share the host operating system kernel."

---------------------------------------------------------------------------------------------------------------------------------------------------------------
**11) Is Docker a replacement for Virtual Machines?**
"No. Docker and virtual machines solve different problems. Containers are lightweight and share the host kernel, whereas virtual machines provide separate guest operating systems. Both technologies can be used together."

----------------------------------------------------------------------------------------------------------------------------------------------------------------

**12) Docker Image vs Docker Container**
A **Docker Image** is a read-only template used to create Docker containers. It contains the application code, runtime, libraries, dependencies and configuration required to run an application.
**Example:**
Suppose we want to run an Nginx web server.
First, we download the Nginx Docker image from Docker Hub. This image contains everything required to run Nginx.

A **Docker Container** is an instance of a Docker image. It provides an isolated environment in which an application runs.
container is created from a Docker image and is used to run the application.
**For example:**
- Nginx image → Nginx container
- MySQL image → MySQL container
- Ubuntu image → Ubuntu container

-----------------------------------------------------------------------------------------------------------------------------------------------------------------
**13) Explain Docker Architechture**

<img width="1279" height="720" alt="image" src="https://github.com/user-attachments/assets/86b6aef9-f2b1-4d02-a8d9-e62e4088d62d" />


**Main components of Docker Architecture**
Docker architecture has three main components:

**A. Docker Client**
- First, Docker Client is the interface through which users interact with Docker. 
- We execute Docker commands using the Docker CLI, such as docker run, docker pull and docker build.
- The Docker Client sends these requests to Docker Daemon through the Docker API.

**B. Docker Daemon**
- Second, Docker Daemon is a background service that manages Docker objects such as images, containers, networks and volumes.
- It receives requests from Docker Client and performs the actual operations, such as pulling images, creating containers and starting containers.

**C. Docker Registry**
- Third, Docker Registry is used to store and distribute Docker images.
- For example, Docker Hub is a public registry where we can find and download images like Nginx, Ubuntu and MySQL. We can also use private registries such as Amazon ECR.

**D. Docker Host**
- A Docker Host is a physical or virtual machine on which Docker Engine is installed and Docker containers are built, created and run."
- Example: An AWS EC2 Ubuntu instance with Docker Engine installed is a Docker Host.

**E. Docker Image**
- "A Docker Image is a read-only template used to create containers
- Example. nginx image, ubuntu image, mysql image

**F. Docker Container**
- Docker Container is a running instance of an image.
- Example. Nginx image --> container 1 , container 2, container 3 (one image can be used to create multiple containers).

**G. Docker Hub**
- Docker Hub is a public container registry where docker images can be stored and downloaded.
- Example. **docker pull nginx** - docker searches the registry & downloads nginx image.
- Docker follows a client-server architecture. It mainly consists of three components: Docker Client, Docker Daemon and Docker Registry.
- These components work together to build, download, create and run Docker containers.
**Let me explain this with a practical example.**

- Suppose I want to run an Nginx web server using Docker.
- First, I execute the command **docker run nginx** in my terminal using Docker client.
- The Docker Client sends this request to Docker Daemon.
- The Docker Daemon checks whether the Nginx image is available locally.
- If the image is not available, Docker Daemon pulls the Nginx image from Docker Hub.
- After downloading the image, Docker Daemon creates a container using that image and starts it.
- Finally, the Nginx web server starts running inside the container.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

**14) Explain Docker Volume**

- A Docker Volume is a mechanism used to persist data generated or used by Docker containers. It allows data to be stored outside the container's writable layer, so the data remains available even if the container is deleted or recreated.
- In simple words - **Docker Volume is used to store data permanently, even if a container is deleted.**

- **Why do we use Docker Volume?**
- Suppose we are running a MySQL database inside a Docker container.
- We create a MySQL container.
- We store customer records inside the database.
- Now, suppose the container gets deleted.
- Without persistent storage, data stored only in the container's writable layer will be lost.
- Docker Volume solves this problem.
- We store database data in a Docker Volume instead of keeping it only inside the container.
- Even if the container is deleted, the volume and its data remain available.

- **3. How Docker Volume works**
- Understand this example:
1. We create a Docker Volume.
2. We attach the volume to a container.
3. The application writes data into the volume.
4. The container gets deleted.
5. The volume remains available with the stored data.
6. We can attach the same volume to a new container.

------------------------------------------------------------------------------------------------------------------------------------------------------------------

**15) Explain Docker Network and Types of Docker Network**

- Docker Network provides networking functionality that allows Docker containers to communicate with the Docker Host, other containers, external networks & internet.
- Example: Suppose we have a web application running inside one container and a MySQL database running inside another container.
- Web container needs to communicate with the MySQL container.
- Docker Networking allows these containers to communicate with each other.

-**Types of Docker Network**
- Bridge Network
- Host Network
- None Network
- MacVlan Network
- Overlay Network

- **1) Bridge Network :**

- Bridge is the default network driver in Docker. It allows containers running on the same Docker Host to communicate with each other using a private internal network.
- **How does Bridge Network work?**
- Suppose we have two containers:
- Container 1: Nginx (Web Server) - 172.18.0.2
- Container 2: MySQL (Database) - 172.18.0.3
- Both containers are connected to the same bridge network. They can communicate with each other using their container names or IP addresses (on a user-defined bridge network).
- **(docker run -itd --name c1 ubuntu)** The docker gets an IP address from the docker bridge network. 
- Both containers can communicate through Docker network.

- **2) Host Network :**

- In host network, the container shares the host's network namespace.
- Host Network is a Docker network driver in which the container shares the network namespace of the Docker Host. It does not get a separate container IP address.
- **How does Host Network work?**
- Suppose Docker is installed on an Ubuntu server.
- When we run a container using host networking, the container directly uses the host's network interfaces and IP address.
- **What is the main advantage of Host Network?**
- It can reduce networking overhead because the container directly uses the host network stack without Docker bridge networking and NAT.

- **3) None Network :**

- None Network is a Docker network driver that disables external network connectivity for a container. The container has only its loopback interface and cannot communicate through an external network interface."
- **How does None Network work?**
- When we run a container using None Network, Docker does not connect it to a normal Docker network.

- **4) Macvlan Network :**
- Macvlan is a Docker network driver that allows containers to have their own MAC addresses and appear as separate physical devices on the host network.
- **How does Macvlan Network work?**
- Suppose we have a physical server connected to a LAN network.
- Normally, containers use Docker bridge networking and may communicate externally through NAT.
- With Macvlan:
- Each container can have its own MAC address.
- Containers can receive their own IP addresses from the LAN subnet.
- Containers can appear as separate devices on the physical network.
- External devices on the LAN can communicate directly with those containers, subject to network and firewall configuration.
- Macvlan allows containers to appear as physical devices on the network.
- Each container can have its own MAC address.
- MacVlan is useful when containers need to appear directly on the physical network as separate network devices.

- **5) Overlay Network :**

- Overlay Network is a Docker network driver that enables communication between containers running on different Docker Hosts. It creates a virtual network across multiple Docker hosts.
- **How does Overlay Network work?**
- Suppose we have two different Docker Hosts:
- Docker Host 1: Running Web Container.
- Docker Host 2: Running Database Container.
- Normally, these containers are on different machines.
- **Overlay Network allows containers on different Docker Hosts to communicate through a shared virtual network.**
---------------------------
**Interview Answer**
- Docker Networking is a mechanism that enables communication between Docker containers, the Docker Host and external networks.
- It allows containers to communicate with each other, access applications and services, and connect to external systems such as databases or the internet.
- Docker provides different network drivers depending on the communication and isolation requirements.
- For example, suppose we have a web application running in one container and a MySQL database running in another container.
- The web application needs to communicate with the database.
- We can connect both containers to the same user-defined bridge network. Docker provides network connectivity and DNS-based service discovery, allowing the web container to communicate with the database container using its container name.
- Similarly, Docker networking allows containers to communicate with external networks and other Docker hosts depending on the network driver used.
- **"Docker provides several network drivers. The main ones are Bridge, Host, None, Overlay and Macvlan."**
- **Bridge** --> Used for communication between containers on the same Docker Host.
- **Host** --> Container shares the host's network namespace and does not get a separate container IP.
- **None** --> Provides network isolation without external network connectivity.
- **Overlay** -->	Enables communication between containers running on different Docker Hosts.
- **MacVlan**	--> Makes containers appear as separate physical devices on the LAN with their own MAC addresses.
- **How docker networking works -**
- When we create a container, Docker connects it to a network using the selected network driver. Docker configures the necessary network interfaces and connectivity. Depending on the network driver, containers can communicate with other containers, the host or external networks.
- For example, bridge networking uses a virtual bridge on the host, while overlay networking enables communication across multiple hosts.
- docker network create app-network
docker run -d \
  --name database \
  --network app-network \
  mysql

docker run -d \
  --name web \
  --network app-network \
  nginx

- Here, I created a user-defined bridge network called app-network and connected both containers to it. They can communicate with each other over this network. In a real application, the web application would connect to MySQL using the database container's name and the appropriate database port.
- "So, Docker Networking helps establish secure and flexible communication between containers and external systems. The appropriate network driver is selected based on whether we need single-host communication, host-level networking, isolation, multi-host communication or direct LAN connectivity."
  
-------------------------------------------------------------------------------------------------------------------------------------------------------------------
