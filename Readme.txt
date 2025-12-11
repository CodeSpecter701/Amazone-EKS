Amazon EKS (Elastic Kubernetes Service)

A hands-on repository for learning, deploying, and managing Kubernetes clusters on AWS using Amazon EKS.
It provides practical examples, scripts, and workflows for container orchestration, scaling, and CI/CD integration on cloud-native environments.

🚀 Overview

Amazon EKS simplifies running Kubernetes on AWS without the need to manage your own Kubernetes control plane.
This repository covers:

Provisioning EKS clusters using AWS CLI and Terraform

Deploying containerized applications

Configuring networking, load balancers, and service discovery

Managing secrets and IAM roles for pods

Scaling applications with Horizontal Pod Autoscaler (HPA)

Monitoring and logging cluster and application metrics

Integrating with CI/CD pipelines for automated deployments

📁 Repository Structure

(Adjust based on your actual folder structure)

/eks-clusters            # Cluster provisioning scripts (AWS CLI, Terraform)
/app-deployments         # Sample Kubernetes manifests and Helm charts
/networking              # VPC, security groups, and service networking
/ci-cd                   # GitHub Actions, Jenkins pipelines for EKS
/monitoring-logging       # Prometheus, Grafana, CloudWatch setups
/scripts                 # Automation scripts for cluster management
/docs                    # Tutorials, guides, and references

🔍 Key Features
✔️ Cluster Provisioning

AWS CLI, eksctl, and Terraform examples

Multi-node group setup

Configurable regions and instance types

✔️ Application Deployment

Kubernetes manifests (Deployments, Services, ConfigMaps, Secrets)

Helm charts for templated deployment

Blue/Green and rolling updates

✔️ Networking & Security

VPC and subnets configuration

IAM roles for service accounts

Load balancers and ingress controllers

✔️ Scaling & Monitoring

Horizontal Pod Autoscaler (HPA)

Cluster autoscaling

Metrics collection with CloudWatch, Prometheus, Grafana

✔️ CI/CD Integration

Automated deployments with GitHub Actions and Jenkins

Infrastructure as Code for reproducible clusters

🛠️ Tech Stack

Amazon EKS / Kubernetes

AWS CLI, eksctl, Terraform

Helm

Docker & containerized applications

Prometheus, Grafana, CloudWatch

CI/CD pipelines (GitHub Actions, Jenkins)

📘 Use Cases

Deploy scalable containerized apps on AWS

Learn production-ready Kubernetes on EKS

Automate cluster and app management

Integrate monitoring, logging, and CI/CD

Explore cloud-native infrastructure best practices

🤝 Contributions

Contributions are welcome!
Open an issue or submit a pull request to add workflows, scripts, or tutorials.

📄 License

This project is released under the MIT License.