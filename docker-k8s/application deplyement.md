# Super Mario Application Deployment using Docker and Kubernetes

## Project Overview

This project demonstrates how to deploy the Super Mario application using Docker and Kubernetes.

## Prerequisites

* Docker Installed
* Kubernetes Cluster (Minikube, Kind, Killercoda, etc.)
* kubectl Installed

---

# Step 1: Create Dockerfile

Create a file named `Dockerfile`.

```dockerfile
FROM mukunddeo9325/super-mario:latest
```

Build the Docker image:

```bash
docker build -t mario-game .
```

Verify the image:

```bash
docker images
```

---

# Step 2: Run Docker Container

Run the container:

```bash
docker run -d --name mario-container -p 8080:8080 mario-game
```

Verify:

```bash
docker ps
```

Access the application:

```bash
http://localhost:8080
```

---

# Step 3: Create Kubernetes Pod

Create a file named `pod.yaml`.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mario-pod
  labels:
    app: mario
spec:
  containers:
  - name: mario-container
    image: mukunddeo9325/super-mario:latest
    ports:
    - containerPort: 8080
```

Deploy the Pod:

```bash
kubectl apply -f pod.yaml
```

Verify:

```bash
kubectl get pods
```

Describe Pod:

```bash
kubectl describe pod mario-pod
```

---

# Step 4: Create Kubernetes Service

Create a file named `service.yaml`.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mario-service
spec:
  selector:
    app: mario
  ports:
  - protocol: TCP
    port: 80
    targetPort: 8080
  type: NodePort
```

Deploy the Service:

```bash
kubectl apply -f service.yaml
```

Verify:

```bash
kubectl get svc
```

---

# Step 5: Create Kubernetes Deployment

Create a file named `deployment.yaml`.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mario-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: mario
  template:
    metadata:
      labels:
        app: mario
    spec:
      containers:
      - name: mario-container
        image: mukunddeo9325/super-mario:latest
        ports:
        - containerPort: 8080
```

Deploy the Deployment:

```bash
kubectl apply -f deployment.yaml
```

Verify:

```bash
kubectl get deployments
kubectl get pods
```

---

# Step 6: Verify Application Access

Check Service details:

```bash
kubectl get svc
```

Example Output:

```bash
NAME            TYPE       CLUSTER-IP      PORT(S)
mario-service   NodePort   10.96.10.10     80:30080/TCP
```

Access the application:

```bash
http://<Node-IP>:30080
```

For Minikube:

```bash
minikube service mario-service
```

---

# Useful Commands

```bash
kubectl get pods
kubectl get svc
kubectl get deployments
kubectl describe pod mario-pod
kubectl logs <pod-name>
kubectl delete -f pod.yaml
kubectl delete -f service.yaml
kubectl delete -f deployment.yaml
```

---

# Technologies Used

* Docker
* Kubernetes
* YAML
* kubectl
* Containerization

---

# Learning Outcomes

* Created a Docker image using Dockerfile
* Ran containers using Docker
* Created and managed Kubernetes Pods
* Exposed applications using Kubernetes Services
* Managed multiple replicas using Deployments
* Understood the complete Docker to Kubernetes deployment workflow

🚀 Happy Learning!
