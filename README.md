# Terraform EKS Flask API

End-to-end infrastructure-as-code project that provisions an **AWS EKS Kubernetes cluster from scratch with Terraform** and deploys a containerized Flask REST API onto it behind an AWS Classic Load Balancer.

The goal was to practice the full cloud-native deployment workflow — VPC design, EKS provisioning, container build/push, Kubernetes deployment, and load-balancer exposure — entirely from code.

## Architecture

![System Diagram](system-diagram.png)

Terraform provisions:

- **Networking** — custom VPC (`10.0.0.0/16`) spanning two availability zones (`us-east-1a`, `us-east-1b`)
- **Public subnets** with an Internet Gateway for inbound traffic to the load balancer
- **Private subnets** with a NAT Gateway for outbound traffic from EKS worker nodes
- **Routing** — separate route tables for public and private subnets
- **IAM** — EKS cluster role with `AmazonEKSClusterPolicy` and `AmazonEKSVPCResourceController` attached
- **EKS cluster** — Kubernetes 1.27 via the official `terraform-aws-modules/eks/aws` v19.16 module
- **Managed node group** — auto-scaling 1–3 `t2.small` worker nodes

The Kubernetes layer (`app-deployment.yaml` + `app-service.yaml`):

- A `Deployment` with 2 replicas of a Flask "Hello World" REST API (Docker image runs `uwsgi` with 200 worker processes)
- A `LoadBalancer` `Service` that provisions an AWS Classic Load Balancer pointing at the pods on port 3000

## Tech stack

Terraform · AWS (EKS, VPC, IAM, ELB, EC2, NAT/IGW) · Kubernetes · Docker · Python · Flask · uWSGI

## Prerequisites

- AWS account and AWS CLI configured (`aws configure`)
- Terraform ≥ 1.0
- `kubectl`
- Docker (to build and push the API image)
- An EC2 key pair named `ssh_key_2` in `us-east-1` (or edit `key_name` in `main.tf`)

## 1 — Build and push the application image

```bash
docker build -t py-api-docker -f Dockerfile .
docker tag py-api-docker <your-dockerhub-user>/hello-world-api:latest
docker push <your-dockerhub-user>/hello-world-api:latest
```

Then update `app-deployment.yaml` so the `image:` field points at your image.

## 2 — Provision the infrastructure

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

EKS cluster creation takes ~15 minutes.

## 3 — Connect kubectl to the new cluster

```bash
aws eks --region us-east-1 update-kubeconfig --name my-cluster
```

> kubeconfig fix: if you hit `error: exec plugin: invalid apiVersion "client.authentication.k8s.io/v1alpha1"`, open `~/.kube/config` and change the `apiVersion` under the `my-cluster` user from `v1alpha1` to `v1beta1`.

Verify the connection:

```bash
kubectl get svc
# NAME         TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
# kubernetes   ClusterIP   172.20.0.1   <none>        443/TCP   ...
```

## 4 — Deploy the API

```bash
kubectl apply -f app-deployment.yaml
kubectl apply -f app-service.yaml
```

Get the public Load Balancer DNS once it's provisioned (takes ~2 min):

```bash
kubectl get svc hello-world-rest-api-service
```

Hit the API:

```bash
curl http://<EXTERNAL-IP>/
# {"message": "Hello World!"}

curl "http://<EXTERNAL-IP>/?name=Daney"
# {"message": "Hello Daney!"}
```

## Teardown

```bash
kubectl delete -f app-service.yaml -f app-deployment.yaml
terraform destroy
```

The `terraform destroy` step is important — leaving an idle EKS cluster running costs roughly $73/month for the control plane alone, before node-group EC2 charges.

## Project layout

```
terraform-eks-flask-api/
├── main.tf                  # All Terraform: VPC, subnets, IGW, NAT, IAM, EKS, node group
├── app.py                   # Flask REST API
├── wsgi.py                  # uWSGI entrypoint
├── Dockerfile               # Python 3.10 + uwsgi
├── app-deployment.yaml      # Kubernetes Deployment (2 replicas)
├── app-service.yaml         # Kubernetes LoadBalancer Service
├── system-diagram.png       # Architecture diagram
├── .dockerignore
└── .gitignore
```

## Notes

- All AWS resources are tagged for easy identification in the console.
- The cluster endpoint is public for convenience; for a production setup, restrict it via `cluster_endpoint_public_access_cidrs` or run a private cluster.
- The node group uses `t2.small` to keep the demo cheap — bump the instance type for any real workload.
