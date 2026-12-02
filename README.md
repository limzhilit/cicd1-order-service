Service: Order  
Port: 8082  
Endpoints:
- /orders
    - GET: Get all orders
    - POST: Add one order
- /productId
    - GET: Get product by id

Calls remote microservice CatalogService on port 8081<br/>


```
Browser / Swagger
|
+--> Catalog Service :8081 --> temporary Product List<>
|
+--> Order Service :8082 --> temporary Order List<>
Separate GitHub repositories
Separate open pull requests
```
Lab 1: branch lab1-order-boundaries

Lab 2: branch lab2-jpa-h2  

Lab 3: branch lab3-openfeign-config

Lab 4: branch lab4-sql-fiddle-lab

## SQL and Normalisation Lab
Final db<>fiddle session: https://dbfiddle.uk/R4AouMQ7  
The fiddle contains the completed SQL queries and the written answers as SQL comments.

## Docker Lab

1. Why must Maven package run before docker build with the Dockerfile used here?  
   Maven package compiles the code and generates the JAR file required by the Dockerfile to build the image.
  

2. What is the difference between an image and a running container?  
   An image is a template containing the application and its dependencies. A container is a running instance of that image.


3. What does 8082:8082 mean? Does EXPOSE 8082 alone make the application accessible from Windows?  
   8082:8082 maps Windows port 8082 to container port 8082.

   No. EXPOSE 8082 only documents the container's listening port. Port mapping is required for external access.


4. Why might a Feign request to localhost:8081 fail when Order is running in its own container?  
   localhost refers to the Order container itself, not the Catalog container. Use the Docker Compose service name instead, e.g. http://catalog:8081.


5. Why did the Catalog Product survive after docker compose down and up -d? What would happen with an in-memory H2 database?  
   The product survived because its data was stored in a persistent Docker volume. An in-memory H2 database would lose its data when the application stops.

Docker Images

![Docker Images](./screenshots/docker-images.png)

Running Containers

![Docker Containers](./screenshots/docker-containers.png)