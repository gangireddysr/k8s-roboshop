# RoboShop Microservices Deployment on AWS EKS

![AWS](https://img.shields.io/badge/AWS-EKS-FF9900?logo=amazonwebservices&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Workstation-FCC624?logo=linux&logoColor=black)

## Project Overview

RoboShop is a microservices-based e-commerce application deployed on Amazon Elastic Kubernetes Service (EKS). This hands-on DevOps project demonstrates container orchestration, service discovery, application configuration, health checks, rolling updates and Kubernetes troubleshooting.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| AWS EKS | Managed Kubernetes control plane |
| Amazon EC2 | Workstation and worker nodes |
| eksctl | EKS cluster management |
| kubectl | Kubernetes resource management |
| Docker / Docker Hub | Container images and registry |
| Git / GitHub | Version control |
| YAML | Declarative Kubernetes manifests |
| Nginx | Frontend and reverse proxy |
| MongoDB, MySQL, Redis | Application data and caching |
| RabbitMQ | Messaging |

## Architecture

```mermaid
flowchart TD
    Browser[User Browser] --> LB[AWS Load Balancer]
    LB --> FE[Frontend Service / Nginx]
    subgraph EKS[Amazon EKS - roboshop namespace]
        FE --> CAT[Catalogue]
        FE --> USR[Users]
        FE --> CART[Cart]
        FE --> SHIP[Shipping]
        FE --> PAY[Payment]
        CAT --> MONGO[(MongoDB)]
        USR --> MONGO
        USR --> REDIS[(Redis)]
        CART --> REDIS
        CART --> CAT
        SHIP --> MYSQL[(MySQL)]
        SHIP --> CART
        PAY --> CART
        PAY --> USR
        PAY --> MQ[RabbitMQ]
    end
```

Logical application architecture; actual routes and dependencies should be validated against the deployed application configuration.

## Microservices

| Component | Role | Typical port |
| --- | --- | --- |
| MongoDB | Catalogue and user data | 27017 |
| Redis | Session and cart data | 6379 |
| MySQL | Shipping data | 3306 |
| RabbitMQ | Messaging | 5672 |
| Catalogue | Product catalogue | 8080 |
| Users | Registration and authentication | 8080 |
| Cart | Shopping cart | 8080 |
| Shipping | Shipping calculation | 8080 |
| Payment | Payment processing | 8080 |
| Frontend | Web interface | 80 |
| Debug | Internal connectivity testing | N/A |

## Repository Structure

```text
k8s-roboshop/
├── mongodb/manifest.yaml
├── redis/manifest.yaml
├── mysql/manifest.yaml
├── rabbitmq/manifest.yaml
├── catalogue/manifest.yaml
├── users/manifest.yaml
├── cart/manifest.yaml
├── shipping/manifest.yaml
├── payment/manifest.yaml
├── frontend/manifest.yaml
├── debug/
└── README.md
```

The layout above assumes one manifest per application component; adjust paths if your checkout differs.

## Prerequisites

- AWS account and an existing EKS cluster with ready worker nodes
- AWS CLI, eksctl, kubectl and Git installed on the workstation
- IAM permissions for EKS access and Kubernetes resource management
- Docker installed for optional image troubleshooting
- Access to the required container images

## Deployment Instructions

### 1. Clone the repository

```bash
git clone https://github.com/gangireddysr/k8s-roboshop.git
cd k8s-roboshop
```

### 2. Connect to the existing EKS cluster

```bash
aws sts get-caller-identity
aws eks update-kubeconfig --region us-east-1 --name roboshop-dev
kubectl get nodes
```

### 3. Create the namespace

```bash
kubectl create namespace roboshop --dry-run=client -o yaml | kubectl apply -f -
```

### 4. Deploy the database and messaging components

```bash
kubectl apply -f mongodb/manifest.yaml
kubectl apply -f redis/manifest.yaml
kubectl apply -f mysql/manifest.yaml
kubectl apply -f rabbitmq/manifest.yaml

for app in mongodb redis mysql rabbitmq; do
  kubectl rollout status deployment/$app -n roboshop --timeout=180s || break
done
```

Resolve any failed rollout before proceeding. Verify required database initialization data and application credentials.

### 5. Deploy the backend microservices

```bash
kubectl apply -f catalogue/manifest.yaml
kubectl apply -f users/manifest.yaml
kubectl apply -f cart/manifest.yaml
kubectl apply -f shipping/manifest.yaml
kubectl apply -f payment/manifest.yaml
```

### 6. Deploy the frontend

```bash
kubectl apply -f frontend/manifest.yaml
kubectl rollout status deployment/frontend -n roboshop --timeout=180s
```

### 7. Verify Kubernetes resources

```bash
kubectl get pods -n roboshop
kubectl get deployments -n roboshop
kubectl get svc -n roboshop
kubectl get configmaps -n roboshop
kubectl get pods -n roboshop -o wide
```

## Access the Application

The Frontend Service uses the `LoadBalancer` type to expose the web application.

```bash
kubectl get svc frontend -n roboshop
kubectl get svc frontend -n roboshop -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```

After the load balancer is provisioned, open `http://<load-balancer-hostname>` in a browser, provided the load balancer is internet-facing and reachable.

## Kubernetes Concepts Implemented

- Deployments and ReplicaSets for application lifecycle management
- ClusterIP Services for internal communication
- LoadBalancer Service for frontend access
- ConfigMaps for application configuration
- Labels and selectors for service discovery
- HTTP and TCP readiness and liveness probes
- Rolling updates for Pod template changes
- Namespace-based resource organization
- Debug Pod for internal network troubleshooting

## Troubleshooting and Resolutions

| Issue encountered | Root cause | Resolution |
| --- | --- | --- |
| MongoDB ImagePullBackOff | Private Docker Hub repository | Made the lab image publicly accessible |
| MongoDB connection refused | Service selector did not match Pod labels | Corrected the Service selector |
| Catalogue Running but not ready | Misspelled named probe port | Corrected `livenes-port` to `liveness-port` |
| Redis ImagePullBackOff | Invalid image tag | Changed `redis:v7.0` to `redis:7.0` |
| Frontend CreateContainerConfigError | Missing frontend ConfigMap referenced by Deployment | Corrected frontend configuration |

Useful troubleshooting commands:

```bash
kubectl describe pod <pod-name> -n roboshop
kubectl logs deployment/<component> -n roboshop
kubectl get events -n roboshop --sort-by=.metadata.creationTimestamp
kubectl get pods -n roboshop --show-labels
kubectl get endpointslices -n roboshop
kubectl rollout status deployment/<component> -n roboshop
```

## Connectivity and Functional Testing

With the debug Pod running:

```bash
kubectl exec -n roboshop debug -- curl -i http://catalogue:8080/health
kubectl exec -n roboshop debug -- curl -i http://frontend/
kubectl exec -n roboshop deployment/redis -- redis-cli -h redis ping
kubectl exec -n roboshop deployment/rabbitmq -- rabbitmq-diagnostics -q ping
```

### Application validation checklist

- [ ] Frontend accessible through AWS Load Balancer
- [ ] Product catalogue displays correctly
- [ ] User registration and login work
- [ ] Add and update cart items
- [ ] MySQL city master data is populated
- [ ] Shipping calculation works
- [ ] Test payment and order flow work

## Deployment Status

All ten application Pods were observed in `1/1 Running` state with zero container restarts at the latest deployment checkpoint. The debug Pod was also running. End-to-end functionality and load balancer access remain to be verified. MySQL city data was previously found empty and requires revalidation.

## Security and Production Improvements

This repository represents a learning environment, not a production-ready deployment. Potential enhancements include:

- Kubernetes Secrets or an external secrets manager for credentials
- Least-privilege IAM and Kubernetes RBAC
- Persistent storage and database backups
- Resource requests and limits, autoscaling and multiple replicas
- TLS, ingress and network policies
- Helm, Terraform and automated CI/CD
- Prometheus and Grafana monitoring
- Image scanning and immutable image tags or digests

Never commit AWS credentials, database passwords or tokens to GitHub.

## Cleanup and Cost Management

AWS EKS, EC2 worker nodes and load balancers can incur ongoing charges. When the lab is no longer required, delete its resources deliberately.

**Warning:** The following commands delete resources and can cause data loss. Back up required data and verify the target cluster before running them.

```bash
kubectl config current-context
kubectl delete svc frontend -n roboshop
# Verify the associated AWS load balancer has been removed.
kubectl delete namespace roboshop
# Only if the entire cluster is dedicated to this lab:
eksctl delete cluster --name roboshop-dev --region us-east-1 --wait
```

Check AWS for remaining load balancers, volumes and other billable resources. Stop or terminate the separate workstation when no longer needed.

## Author

**Sridhar Reddy** — AWS DevOps Engineer

GitHub: [gangireddysr](https://github.com/gangireddysr)
