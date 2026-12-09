
**1) What is Docker?**
- Docker is an open-source containerization platform used to build, package, deploy and run applications inside lightweight, isolated environments called containers. 
OR 
- Docker is an open-source containerization platform used to package an application along with its dependencies, libraries, configuration and runtime environments into a container.

------------------
**Real-world use cases of Docker:**

**1. Microservices architecture -** Run different application services in separate containers, such as user service, payment service and order service.
**2. CI/CD pipeline -** Jenkins can build Docker images and deploy containers as part of an automated pipeline.
**3. Cloud deployment -** Dockerized applications can be deployed using AWS ECS, EKS and other container platforms.
**4. Development environment -** Developers can run applications and databases in containers without installing every dependency directly on their laptops.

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

**16) Explain the concept Docker Compose.**

- Docker compose is a tool used to define, configure and run multiple docker containers as a single application.
- Instead of running each container separately using multiple docker run commands, we can define all services in a **docker-compose.yaml** file and start them with a single command.
- **Why do we use Docker Compose?**
- Suppose we have a web application consisting of:
- Frontend container
- Backend container
- MySQL database container
- Redis container
- Without Docker Compose, we may need to create and configure each container separately.
- Docker Compose allows us to define all these services in one YAML file and manage them together.
- Benefits:
- Simplifies multi-container application management.
- Defines services in a single YAML file.
- Supports networking between services.
- Supports persistent storage using volumes.
- Makes application setup repeatable.
- Simplifies local development and testing.

------------------------
- **Docker Compose Architechture :**
- Docker Compose works with a YAML file, usually named compose.yaml or docker-compose.yml.
- It defines:
- Services: Application components such as frontend, backend and database.
- Networks: Communication between services.
- Volumes: Persistent data storage.
- Configuration: Environment variables, ports, images and build instructions.
- Compose creates and manages the containers, networks and volumes defined in the configuration.

- **How Docker Compose works :**
- Suppose we want to run a web application with MySQL.
- 1. We create a compose.yaml file.
- 2. We define frontend and database services.
- 3. We configure ports, environment variables and volumes.
- 4. We execute docker compose up -d.
- 5. Docker Compose creates the required resources and starts the containers.
 
-**Interview Answer**
- Docker Compose is a tool used to define and manage multi-container Docker applications using a YAML configuration file.
- Suppose we have an application consisting of frontend, backend and MySQL database services.
- Instead of creating and managing each container individually, we define all the services, networks, volumes and configurations in a single Compose file.
- Docker Compose allows us to start, stop and manage these services together using commands like `docker compose up` and `docker compose down`.
- It simplifies application deployment, local development and testing by providing a consistent and repeatable environment.

 -----------------------------------------------------------------------------------------------------------------------------------------------------------------

 -**17. Dockerfile Instructions - FROM, RUN vs CMD, ARG vs ENV, CMD vs ENTRYPOINT, ADD vs COPY, WORKDIR, EXPOSE**

 -**1. FROM**
- FROM specifies the base image from which Docker builds a new image.
- Example - **FROM nginx:latest**   --> We are using an existing Nginx image as the base.

-**2. RUN vs CMD**
- **RUN** executes commands during image build time. (RUN installs Nginx while building the image.)
- **CMD** specifies the default command to execute when a container starts. (CMD starts Nginx when the container runs.)

-**3. ARG vs ENVIRONMENT**
- **ARG** defines a variable available during image build time. (Primarily build-time variable)
- **ENV** defines environment variables that are available during image build and persist into the container's runtime environment. (Runtime environment variable)

-**4.CMD vs ENTRYPOINT**
- **CMD** defines the default command or arguments. It can easily be replaced when running the container.
- **ENTRYPOINT** defines the main executable of the container and is generally used when container should always run a specific application.

  -**5. ADD vs COPY**
- Both transfer files from the build context into the image.
- **COPY** Copies files and directories from the build context into the image.
- **ADD** Copies files like COPY, but also supports additional behavior such as automatically extracting local tar archives and fetching remote URLs in certain cases.

-**6. WORKDIR**
- **WORKDIR** sets the working directory inside docker image/container. IT also avoids repeatedly using cd commands.

-**7. EXPOSE**
- **EXPOSE** documents the port on which the application inside the container listens.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

-**18. What is Docker Swarm?**
- Docker Swarm is Docker's native container orchestration and clustering solution.
- It allows us to create a cluster of docker nodes and manage containers/services across those nodes.
- Instead of managing individual containers manually, we can manage them as a services.
- It helps deploy and manage containerized applications across multiple nodes, provides service discovery, load balancing, scaling, and high availability.
- Docker Swarm uses a declarative service model, where we define the desired state of our application, and Swarm tries to maintain that state.

- **Docker Swarm Architechture**
- Docker Swarm has two main types of nodes:
- **Manager Node**
- Manages the cluster.
- Maintains desired state.
- Schedules tasks on worker nodes.
- Handles cluster management and orchestration.
- Participates in Raft consensus for maintaining cluster state.
- **Worker Node**
- Runs the tasks assigned by manager nodes.
- Executes containers for deployed services.
- Reports node status to the cluster.

- **Docker Swarm architecture consists of manager and worker nodes. Manager nodes handle cluster orchestration, scheduling, and desired-state management, while worker nodes execute the assigned tasks. Managers use Raft consensus to maintain consistent cluster state.**

- **What is Container Orchestration?**
-  Container Orchestration means automatically managing containers in a production environment.
-  An orchestration tool help with container deployment, Scaling, Load Balancing, Node management.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

-**19. What are Docker Image Layers?**
- Docker images are built using multiple layers. Each Dockerfile instruction that changes the image filesystem, such as FROM, RUN, COPY or ADD, can create a new filesystem layer. These layers are stacked together to form the final image. Docker reuses existing layers during builds to improve efficiency and reduce build time.

------------------------------------------------------------------------------------------------------------------------------------------------------------------

-**20. What is Docker Image Caching?**
- Docker build cache is a mechanism that reuses previously generated image layers when the corresponding build instruction and its dependencies have not changed. It helps avoid executing the same build steps repeatedly and reduces image build time.

-**21. What is Docker Build Optimization?**
- Docker build optimization means reducing image size, minimizing build time, and improving security by using efficient Dockerfile instructions, caching, smaller base images, multi-stage builds, and excluding unnecessary files from the build context.
- Common techniques:
- Use smaller suitable base images.
- Combine related RUN commands where appropriate.
- Use .dockerignore.
- Order instructions for effective caching.
- Use multi-stage builds.
- Remove unnecessary build dependencies from final images.
- Avoid copying unnecessary files.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

-**22. What is .dockerignore?**
- .dockerignore is a file used to exclude unnecessary files and directories from the Docker build context. It reduces the amount of data sent to the Docker daemon and prevents unwanted files, such as credentials, local dependencies and temporary files, from being included in the build.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

-**23. What happens when a Docker image layer changes?**
- When a Dockerfile instruction or its relevant inputs change, Docker checks whether the corresponding cache can be reused. If the cache is invalidated, Docker rebuilds that layer and subsequent dependent layers, while earlier unchanged layers may still be reused.

------------------------------------------------------------------------------------------------------------------------------------------------------------------

-**24. What is Docker Layer Caching?**
Layer caching means Docker saves build results and reuses them when possible.
Example – inefficient Dockerfile
FROM node:22

WORKDIR /app

COPY . .

RUN npm install

CMD ["npm", "start"]


Problem: If any source file changes, COPY . . changes, potentially invalidating the npm install layer and forcing dependencies to install again.
Optimized Dockerfile
FROM node:22

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

CMD ["npm", "start"]


Now:
- Dependency files copied first.
- Dependencies installed.
- Application source copied later.
- Source changes alone can reuse the dependency-installation cache.
Interview answer:
To optimize Docker caching, I place instructions that change less frequently before instructions that change frequently. I copy dependency manifests first and install dependencies, then copy application source code. This allows Docker to reuse dependency layers when only source files change.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

-**Scenario-based interview questions**

-**Q1. Your Docker image build takes 10 minutes every time. How would you optimize it?**
- I would inspect the Dockerfile instruction order, optimize layer caching, copy dependency manifests before source code, use .dockerignore, and consider multi-stage builds. I would also avoid unnecessarily invalidating cached dependency layers.

-**Q2. Why is your Docker image size very large?**
- I would check the base image, unnecessary packages, build tools included in the final image, and files copied into the build context. I would use a suitable smaller base image, .dockerignore, and multi-stage builds to reduce the final image size.

-**Q3. Does changing one file always rebuild the entire Docker image?**
- No. Docker can reuse unchanged cached layers. However, when a layer is invalidated, Docker may rebuild that layer and subsequent dependent layers.

-**Q4. Does deleting a file in a later Docker layer reduce the image size?**
- Not necessarily. If the file was added in an earlier layer, deleting it in a later layer creates a filesystem change but the original data can remain stored in the earlier layer. To reduce image size, avoid adding unnecessary files or remove them within the same build step where they are created.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

-**25. What is a Multi-Stage Docker Build?**
A Multi-Stage Docker Build is a Docker technique that uses multiple FROM instructions in a single Dockerfile to separate the build environment from the final runtime environment.

It helps create smaller, cleaner, and more secure Docker images by copying only the required application artifacts into the final stage.
2. Why do we use Multi-Stage Builds?
- Reduce final Docker image size.
- Avoid including build tools and compilers in production images.
- Improve security by reducing unnecessary packages.
- Separate build dependencies from runtime dependencies.
- Make production images cleaner and more efficient.

- Dockerfile Example
# Stage 1: Build stage
FROM maven:3.9-eclipse-temurin-17 AS builder

WORKDIR /app

COPY pom.xml .
COPY src ./src

RUN mvn clean package -DskipTests


# Stage 2: Runtime stage
FROM eclipse-temurin:17-jre

WORKDIR /app

COPY --from=builder /app/target/*.jar app.jar

EXPOSE 8080

CMD ["java", "-jar", "app.jar"]


- How it works
- 1. Builder stage: Uses Maven and JDK to compile the application and generate a JAR file.
- 2. Runtime stage: Uses a smaller JRE image instead of the full Maven build environment.
- 3. COPY --from=builder: Copies only the generated JAR from the builder stage into the final image.
- 4. Final image: Contains the runtime and application artifact, not the entire build environment.

----------------------
-**“What is a multi-stage Docker build?”**
- A multi-stage Docker build is a technique where we use multiple FROM instructions in a Dockerfile to create separate build and runtime stages. We build the application in one stage using required tools and then copy only the required artifacts into the final runtime stage using COPY --from. This reduces image size, removes unnecessary build dependencies, and improves security.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

-**26. What is Docker Container Lifecycle?**
- Docker container lifecycle describes the different states a container goes through from creation to termination.
- Created	--> Container is created but not started
- Running	--> Container process is running
- Paused	--> Container processes are temporarily frozen
- Restarting	-->Container is restarting
- Exited	--> Container process has stopped
- Dead	--> Container failed to reach a normal state

-**What are Docker Restart Policies?**
- Restart policies define whether Docker should automatically restart a container when its process exits.
- Four important restart policies
- Policy	Behaviour
- no	Does not automatically restart
- on-failure	Restarts when container exits with a non-zero status
- always	Automatically restarts whenever it stops, subject to Docker daemon behavior
- unless-stopped	Restarts unless the container was explicitly stopped by the user

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

-**Scenario based**
- **Your application container crashes unexpectedly. How can you make Docker restart it automatically?**
- I can configure a Docker restart policy such as unless-stopped or on-failure.
- For example, docker run -d --restart=unless-stopped nginx allows Docker to restart the container automatically after an unexpected failure, unless it was explicitly stopped by the user.

------------------------------------------------------------------------------------------------------------------------------------------------------------------

-**27. Docker restart policy vs Kubernetes restart policy**
- Docker restart policies are configured for individual containers.
- Kubernetes manages restart behavior through Pod specifications and its controllers.
- Kubernetes commonly uses Always, OnFailure, or Never for Pod restart policies.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

-**28. What is Docker Container Security?**
- Docker container security involves protecting containerized applications, their host systems, images, and runtime environments from unauthorized access, vulnerabilities, and malicious activities.
- The objective is to reduce attack surface and isolate containers from the host and other containers.

------------------------------------------------------------------------------------------------------------------------------------------------------------------

-**29. What is Privileged Mode?**
- Privileged mode gives a container significantly expanded access to host devices and capabilities.
- **docker run --privileged nginx**
- It weakens container isolation and can create serious security risks.
- Interview point: Avoid --privileged unless absolutely necessary. Prefer granting only specific capabilities.

------------------------------------------------------------------------------------------------------------------------------------------------------------------

-**30. A developer is running a production container with --privileged. What concerns would you raise? (scenario based)**

- Privileged mode gives the container broad access to host resources and weakens isolation. If the application is compromised, an attacker may gain substantial control over the host.
- I would review why privileged mode is required and replace it with specific capabilities, device permissions, and minimal access wherever possible.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

-**31. What is a Docker Health Check?**

- A Docker health check is a mechanism used to determine whether an application running inside a container is functioning correctly.
- A container may be in the running state even when its application is not responding properly. Health checks help detect this condition.
- Docker health status can be:
- Starting
- Healthy
- Unhealthy

------------------------------------------------------------------------------------------------------------------------------------------------------------------

-**32. Does Docker Automatically Restart an Unhealthy Container?**
- By default, Docker health checks only update the container's health status. They do not automatically restart a container merely because it becomes unhealthy.
- Restart policies respond to container process exits, not just an unhealthy status.
- To automatically recover from unhealthy applications, additional orchestration or monitoring logic may be required.

-**33. Your Docker container is running, but the application is not responding. How will you troubleshoot it?**
- First, I would check the container status using docker ps. Then I would inspect its logs using docker logs, review health-check results using docker inspect, and verify whether the application process and endpoint are responding. I would check resource utilization and network connectivity as well. Based on the root cause, I would restart or troubleshoot the application and address the underlying issue.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------
## Mostly used docker commands

## 1. Docker Image Commands

| Command | Use Case |
|---|---|
| `docker images` | List all locally available Docker images. |
| `docker pull nginx` | Download an image from a Docker registry. |
| `docker build -t myapp:1.0 .` | Build a Docker image from a Dockerfile. |
| `docker rmi nginx` | Remove a Docker image from the local system. |
| `docker tag myapp:1.0 username/myapp:1.0` | Assign a new tag or repository name to an image. |
| `docker push username/myapp:1.0` | Upload an image to Docker Hub or another configured registry. |
| `docker history nginx` | View the image layer history. |
| `docker inspect nginx` | Inspect detailed image configuration and metadata. |
| `docker save -o nginx.tar nginx` | Save an image as a tar archive. |
| `docker load -i nginx.tar` | Load a Docker image from a tar archive. |

## 2. Docker Container Commands

| Command | Use Case |
|---|---|
| `docker run nginx` | Create and start a container from an image. |
| `docker run -d nginx` | Run a container in detached/background mode. |
| `docker run -it ubuntu bash` | Run a container interactively and open a Bash shell. |
| `docker run --name web nginx` | Create a container with a specified name. |
| `docker run -d -p 8080:80 nginx` | Map host port 8080 to container port 80. |
| `docker run --rm nginx` | Automatically remove the container after it exits. |
| `docker run -e APP_ENV=production nginx` | Pass an environment variable to a container. |
| `docker run -v appdata:/data nginx` | Mount a Docker volume inside a container. |
| `docker run --memory=512m --cpus=1.5 nginx` | Limit container memory and CPU resources. |
| `docker create nginx` | Create a container without starting it. |
| `docker ps` | List currently running containers. |
| `docker ps -a` | List all containers, including stopped ones. |
| `docker start container_name` | Start an existing stopped container. |
| `docker stop container_name` | Gracefully stop a running container. |
| `docker restart container_name` | Restart a container. |
| `docker pause container_name` | Pause processes inside a container. |
| `docker unpause container_name` | Resume a paused container. |
| `docker kill container_name` | Immediately send a kill signal to a container. |
| `docker rm container_name` | Remove a stopped container. |
| `docker rm -f container_name` | Forcefully remove a running or stopped container. |
| `docker rename old_name new_name` | Rename a container. |

## 3. Docker Network Commands

| Command | Use Case |
|---|---|
| `docker network ls` | List all Docker networks. |
| `docker network create mynetwork` | Create a custom Docker network. |
| `docker network inspect mynetwork` | View detailed network configuration and connected containers. |
| `docker network connect mynetwork container_name` | Connect an existing container to a network. |
| `docker network disconnect mynetwork container_name` | Disconnect a container from a network. |
| `docker network rm mynetwork` | Remove a Docker network. |
| `docker network prune` | Remove unused Docker networks. |
| `docker run -d --network mynetwork nginx` | Run a container connected to a specified network. |

## 4. Docker Volume Commands

| Command | Use Case |
|---|---|
| `docker volume ls` | List all Docker volumes. |
| `docker volume create myvolume` | Create a named Docker volume. |
| `docker volume inspect myvolume` | View detailed information about a volume. |
| `docker volume rm myvolume` | Remove a volume that is no longer in use. |
| `docker volume prune` | Remove unused Docker volumes. |
| `docker run -d -v myvolume:/data nginx` | Mount a named volume inside a container. |
| `docker run -d --mount source=myvolume,target=/data nginx` | Mount a named volume using the explicit mount syntax. |

## 5. Docker Troubleshooting Commands

| Command | Use Case |
|---|---|
| `docker logs container_name` | View container application logs. |
| `docker logs -f container_name` | Follow container logs continuously. |
| `docker logs --tail 100 container_name` | Display the last 100 log lines. |
| `docker exec -it container_name bash` | Open an interactive Bash shell inside a running container. |
| `docker exec -it container_name sh` | Open a shell when Bash is unavailable. |
| `docker inspect container_name` | Inspect container configuration, state, networking, and mounts. |
| `docker stats` | Monitor live container CPU, memory, network, and block I/O usage. |
| `docker top container_name` | Display processes running inside a container. |
| `docker events` | Monitor real-time events from the Docker Engine. |
| `docker port container_name` | Display the container's port mappings. |

## 6. Docker Registry Commands

| Command | Use Case |
|---|---|
| `docker login` | Authenticate with a container registry. |
| `docker logout` | Log out from a container registry. |
| `docker pull username/myapp:1.0` | Download an image from a registry. |
| `docker push username/myapp:1.0` | Upload an image to a registry. |
| `docker search nginx` | Search Docker Hub for images. |
| `docker tag myapp:1.0 username/myapp:1.0` | Tag an image before pushing it to a registry. |

## 7. Docker Compose Commands

| Command | Use Case |
|---|---|
| `docker compose up` | Create and start services defined in the Compose file. |
| `docker compose up -d` | Start Compose services in the background. |
| `docker compose down` | Stop and remove Compose containers and project networks. |
| `docker compose ps` | List Compose project services and their status. |
| `docker compose logs` | View logs from Compose services. |
| `docker compose logs -f` | Follow Compose service logs continuously. |
| `docker compose build` | Build or rebuild service images. |
| `docker compose pull` | Pull service images from registries. |
| `docker compose restart` | Restart Compose services. |
| `docker compose stop` | Stop Compose services without removing them. |
| `docker compose start` | Start previously stopped Compose services. |
| `docker compose exec app sh` | Execute a command inside a running Compose service container. |
| `docker compose config` | Validate and display the resolved Compose configuration. |

## 8. Docker Cleanup Commands

| Command | Use Case |
|---|---|
| `docker system df` | Display Docker disk usage. |
| `docker container prune` | Remove stopped containers. |
| `docker image prune` | Remove dangling images. |
| `docker image prune -a` | Remove unused images not referenced by containers. |
| `docker volume prune` | Remove unused volumes. |
| `docker network prune` | Remove unused networks. |
| `docker system prune` | Remove unused containers, networks, dangling images, and build cache. |
| `docker system prune -a` | Remove more unused images along with other eligible resources. |
| `docker builder prune` | Remove unused build cache. |

**Caution:** Cleanup commands can delete resources and data. Review what is unused before executing them.

## 9. Docker System Commands

| Command | Use Case |
|---|---|
| `docker --version` | Display Docker CLI version. |
| `docker info` | Display Docker Engine system information. |
| `docker help` | Display Docker command help. |
| `docker system df` | Check Docker resource disk consumption. |
| `docker system events` | View Docker Engine events. |
