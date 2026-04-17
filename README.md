HNG DevOps Internship – Stage 1 (Personal API)

Project Overview
This project is a simple RESTful API built using Java (Spring Boot) as part of the HNG DevOps Internship Stage 1 task.
It demonstrates API development, deployment on AWS EC2, Nginx reverse proxy configuration, and persistent service setup.

Tech Stack
Java 17
Spring Boot
Maven
Nginx
AWS EC2 (Ubuntu)

How to Run Locally
1. Clone the repository:
    git clone https://github.com/ejalonibudamilola/hng-stage1-api.git
    cd hng-stage1-api

2. Run the application:
   mvn spring-boot:run

3. Access:
   http://localhost:8082/
   API Endpoints
   GET / -> {"message": "API is running"}
   GET /health -> {"message": "healthy"}
   GET /me -> {"name": "Damilola Ejalonibu", "email": "ejalonibudamilola96@gmail.com", "github": "https://github.com/ejalonibudamilola"}
   
4. Live Deployment
   http://34.224.101.46/
   Deployment Details
   Application runs on port 8082 internally.
   Nginx serves as a reverse proxy on port 80.
   Systemd ensures the application runs persistently.
   Build Project
   mvn clean package
   Run JAR
   java -jar target/hng-stage1-api-0.0.1-SNAPSHOT.jar
   Author
   Damilola Ejalonibu
   GitHub: https://github.com/ejalonibudamilola
   Email: ejalonibudamilola96@gmail.com