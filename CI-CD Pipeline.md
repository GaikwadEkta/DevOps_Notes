## Q1. Explain the CI/CD pipeline.

- CI/CD stands for Continuous Integration and Continuous Delivery or Continuous Deployment.
- A CI/CD pipeline is a process used to automate the software development lifecycle, including code integration, building, testing, and deployment.
- It helps us deliver applications faster and reduces manual efforts.
- Let me explain the complete workflow.
- First, developers write the application code and push it to a GitHub repository.
- Whenever new code is pushed, a webhook triggers the Jenkins pipeline automatically.
- Then Jenkins pulls the latest source code from GitHub and starts the CI process.
- In the CI stage, Jenkins builds the application, runs automated tests, and performs code quality analysis using SonarQube.
- Once all these stages are successful, we move towards the CD process.
- In the CD stage, we create a Docker image of the application and push that image to a container registry like Docker Hub or AWS ECR.
- After that, we deploy the application on the target environment, such as AWS EC2 or Kubernetes.
- If we are using Kubernetes, it manages the application pods and ensures the desired number of replicas are running.
- Finally, we monitor the application using tools like Prometheus, Grafana, Datadog, or CloudWatch.
- So, the main purpose of a CI/CD pipeline is to automate the complete process from code integration to application deployment.
  
--------------------------------------------------------------------------------------------------------------------------------------------------------------------
## Q2. What is CI/CD?

- CI/CD stands for Continuous Integration and Continuous Delivery or Continuous Deployment.
- It is a DevOps practice that automates the process of building, testing and deploying application code.
- It helps reduce manual work, improve software quality and deliver applications faster.

--------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q3. What is Continuous Integration?

- Continuous Integration is a practice in which developers frequently push their code changes to a shared repository like GitHub.
- Jenkins automatically triggers the pipeline to build the application and run automated tests to identify errors early.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q4. What is Continuous Delivery?

- Continuous Delivery is a practice in which application code is automatically built, tested and prepared for production deployment.
- However, manual approval is required before deploying to production.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Q5. What is Continuous Deployment?

- Continuous Deployment is a practice in which application code is automatically built, tested and deployed to production whenever all pipeline stages are successful, without requiring manual approval.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------
## Q6. What is the difference between Continuous Delivery and Continuous Deployment?

**Continuous Delivery**
- Production deployment requires manual approval.	
- Code is always ready for release.	
- Human approval is required.	
**Continuous Deployment**
- Production deployment is automatic.
- Successful changes are automatically released.
- No manual approval is required.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------
## Q6. What is a CI/CD pipeline?

- A CI/CD pipeline is an automated workflow that takes application code from the source repository, builds it, tests it and deploys it to the target environment.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------
## Q7. What are the benefits of CI/CD?
Answer:

"The main benefits of CI/CD are:
1. Reduces manual work.
2. Faster software delivery.
3. Early detection of bugs.
4. Improves code quality.
5. Reduces deployment errors.
6. Provides consistent deployment."
Q8. What are the different stages of a CI/CD pipeline?
Answer:

"The common stages of a CI/CD pipeline are:
1. Source Code Management
2. Build
3. Testing
4. Code Quality Analysis
5. Docker Image Build
6. Image Push to Registry
