Deploy a Standalone Node.js App on AKS
Overview

This lab deploys a Node.js web app to Azure Kubernetes Service (AKS), exposing it both internally (ClusterIP) and publicly (LoadBalancer).

Prerequisites

AKS cluster with kubectl configured

Azure Container Registry (ACR) or Docker Hub access

Node.js installed locally

Steps
1. Clone Repository
git clone https://github.com/saurabhd2106/sample-node-app-ci-lab-ih.git


2. Build and Push Docker Image
docker build -tshahad02/lab2:v1 .
docker push shahad02/lab2:v1


Replace <registry-name> with your ACR name.

3. Create Namespace
kubectl create ns node-lab2

4. Deploy Resources

Apply all YAML manifests:

kubectl apply -f k8s/ -n node-lab2


Manifests include:

namespace.yaml

configmap.yaml

deployment.yaml

service-clusterip.yaml

service-loadbalancer.yaml

5. Verify Deployment
kubectl get pods -n node-lab2
kubectl get svc -n node-lab2 -o wide
kubectl rollout status deployment/node-web -n node-lab2
kubectl get endpoints -n node-lab2
<img width="1089" height="465" alt="{821772C8-60C6-4116-B077-BFF0802D720E}" src="https://github.com/user-attachments/assets/31094eb7-055d-4d31-9b06-f83839ff43b6" />

6. Validate Access

External (public):

<img width="2550" height="1309" alt="{1101769D-7DF6-4091-B6B9-BEFDD65D7E78}" src="https://github.com/user-attachments/assets/8065d887-373d-4b9f-aa57-201d6b6b9b8e" />



Internal (from within cluster):

kubectl run test --rm -i --tty --image=busybox -n node-lab2 -- wget -qO- http://node-internal:3000/health

<img width="1515" height="259" alt="{286FCC65-A000-498F-914E-B2BFE90442D2}" src="https://github.com/user-attachments/assets/48884d74-383d-46c7-a6ef-0943dd172fe7" />

Both should return HTTP 200.

7. Scale Test
kubectl scale deployment node-web --replicas=5 -n node-lab2
kubectl get pods -n node-lab2
<img width="1130" height="192" alt="{2E62951E-4EBD-455F-9859-EB70AAAE1282}" src="https://github.com/user-attachments/assets/6b27eac6-17c4-4bab-b4b8-15387e6870a3" />


Confirm 5 pods are running.

8. Rollout Test

Update image version in deployment.yaml, then:

kubectl apply -f k8s/deployment.yaml -n node-lab2
kubectl rollout status deployment/node-web -n node-lab2

9. Cleanup
kubectl delete ns node-lab2

Notes

The app listens on port 3000 and exposes / and /health endpoints.

ClusterIP service (node-internal) is for internal-only access.

LoadBalancer service (node-public) provides external access on port 80.

Deployment uses 3 replicas by default, scalable to 5.
