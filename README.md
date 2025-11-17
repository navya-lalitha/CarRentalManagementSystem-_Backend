# Car Rental Management System – Backend
Kubernetes deployment with 2 replicas, Docker containerization, and NodePort service.

## Run Locally
mvn clean install
java -jar target/*.jar

## Docker
docker build -t your-dockerhub-username/crms-backend:latest .
docker push your-dockerhub-username/crms-backend:latest

## Kubernetes
kubectl apply -f k8s/
http://<node-ip>:30080
