Kubernetes Backend Demo

This project serves as a practical demonstration of Kubernetes architecture basics and represents a small task that I have completed whilst 
learning DevOps technologies.

App is a basic Flask backend which is containerized and ran in a Kubernetes cluster together with the its manifests.

Project's goal is to show basic elements of a cloud-native app: Deployment, Service, Ingress, ConfigMap, Secret and Horizontal Pod Autoscaler

Project structure
.
├── backend/
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
└── k8s/
    ├── backend-deployment.yaml
    ├── backend-service.yaml
    ├── ingress.yaml
    ├── configmap.yaml
    ├── secret-example.yaml
    ├── namespace.yaml
    └── hpa.yaml

Description of components
Backend app

Simple Flask app with the following routes:

/back – test endpoint
/health – healthcheck for Kubernetes probes
/config – Returns basic config from the environment 
/secret – checks if Secret was loaded without showing the values.

App is built into a docker image using a simple Dockerfile.

Kubernetes manifests

Namespace
All objects are in k8dev namespace

Deployment
Runs the backend app in two replicas.
 Deploymenta also defines  liveness and readiness probe, as well as  resource requests and limits.

Service
ClusterIP service which exposes backend using port 5000.

Ingress
Enables outside access to the app using defined routes.

ConfigMap
Includes configured values such as APP_ENV and APP_PORT

Secret
Example of a Kubernetes secret which is loaded as an environment variable.

Horizontal Pod Autoscaler
Automatically scales Deployment based on CPU usage.
It has been set up as follows: minimum 2 replicas, maximum 5, and target CPU 50% of the request.

Start:

Run Minikube:

minikube start

Apply all resources:

If you are in the home directory of k8s:

kubectl apply -f .

Check status:

kubectl get pods -n k8dev
kubectl get svc -n k8dev
kubectl get ingress -n k8dev

What the project demonstrates:

Containerization of a simple app
Usage of  Deployment, Service and Ingress objects
Usage of  ConfigMap and Secret resources
Adjusting  resource limits/requests
Horizontal Pod Autoscaler based on CPU metrics
Basic healthcheck and readiness mechanism