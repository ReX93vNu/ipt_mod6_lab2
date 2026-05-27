# Microservice integration with Docker
An activity done by a potato for his subj

Expected Output:     
1. Two independent Django microservices running in separate containers 
2. JSON responses confirming service availability 
![alt text](image.png)
![alt text](image-1.png)


Guide Questions: 
1.  How does Django support microservices development? 
Django supports microservices by its modular design using multiple project directories, making it easier to split a website into smaller independent pieces. Each piece can manage its own and communicate to work with others independently.

2.  What advantages do containers provide for Django deployment? 
Containers ensure that the system can run on multiple different machines, not just on the machine it was developed on. This lets developers mirror a stable production environment to develop a system that wont break on other machines.

3.  How would you enable service-to-service communication? 
Docker Compose automatically creates a shared virtual network for services. One service can make HTTP/REST requests directly using the other service's name as the domain name to communicate with each other. 

4.  How can this setup be scaled using Kubernetes?

    1. Convert Docker Compose definitions into Kubernetes Deployment manifests.

    2. Define Horizontal Pod Autoscalers (HPA) to scale up the number of container instances (Pods) automatically based on CPU or memory thresholds.

    3. Implement Kubernetes Services to act as internal load balancers, automatically distributing incoming traffic evenly across all running instances of a microservice.