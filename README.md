# 🚀 Kubernetes Prompt Portfolio

| NAME                 | PROMPT                                                                 | DESCRIPTION                                      | EXAMPLE                                                                 |
|----------------------|------------------------------------------------------------------------|--------------------------------------------------|-------------------------------------------------------------------------|
| app.yaml             | "Generate a basic deployment for a Go web app with port 8080"          | Simple app deployment                            | [app.yaml](yaml/app.yaml)                                              |
| app-livenessProbe    | "Add liveness probe to check /health endpoint every 10s"               | Health check for container                       | [app-livenessProbe.yaml](yaml/app-livenessProbe.yaml)                  |
| app-readinessProbe   | "Add readiness probe for /ready endpoint with initial delay 5s"        | Readiness check for traffic                      | [app-readinessProbe.yaml](yaml/app-readinessProbe.yaml)                |
| app-volumeMounts     | "Mount config volume to /etc/config in container"                      | Volume mount example                             | [app-volumeMounts.yaml](yaml/app-volumeMounts.yaml)                    |
| app-cronjob          | "Create a CronJob that runs every day at midnight to clean logs"       | Scheduled job                                    | [app-cronjob.yaml](yaml/app-cronjob.yaml)                              |
| app-job              | "Create a Job to process uploaded files using batch/v1"                | One-time job                                     | [app-job.yaml](yaml/app-job.yaml)                                      |
| app-multicontainer   | "Create a Pod with nginx and debian sharing emptyDir volume"           | Multi-container pod                              | [app-multicontainer.yaml](yaml/app-multicontainer.yaml)                |
| app-resources        | "Set CPU and memory limits for container: 500m CPU, 256Mi memory"      | Resource management                              | [app-resources.yaml](yaml/app-resources.yaml)                          |
| app-secret-env       | "Inject secret values into environment variables from Kubernetes Secret" | Secure environment variables                     | [app-secret-env.yaml](yaml/app-secret-env.yaml)                        |

# 🐳 Kubernetes YAML Examples for Go App

This repository contains a collection of Kubernetes YAML manifests showcasing various deployment strategies and configurations for a simple Go-based application. Each file demonstrates a specific concept or feature in Kubernetes.

---

## 📂 Files Overview

| File | Description |
|------|-------------|
| [`app.yaml`](yaml/app.yaml) | Basic Deployment for a Go app |
| [`app-livenessProbe.yaml`](yaml/app-livenessProbe.yaml) | Deployment with `livenessProbe` checking `/health` |
| [`app-readinessProbe.yaml`](yaml/app-readinessProbe.yaml) | Deployment with `readinessProbe` checking `/ready` |
| [`app-volumeMounts.yaml`](yaml/app-volumeMounts.yaml) | Deployment with mounted volume from a ConfigMap |
| [`app-cronjob.yaml`](yaml/app-cronjob.yaml) | CronJob that runs daily at midnight |
| [`app-job.yaml`](yaml/app-job.yaml) | One-time Job for batch processing |
| [`app-multicontainer.yaml`](yaml/app-multicontainer.yaml) | Pod with two containers sharing a volume |
| [`app-resources.yaml`](yaml/app-resources.yaml) | Deployment with resource requests and limits |
| [`app-secret-env.yaml`](yaml/app-secret-env.yaml) | Deployment using a Secret as environment variable |

---

## 💬 Prompts Used

Each YAML file was generated using a specific prompt. Below are the prompts used:

- **Basic Deployment**  
  `Generate a Kubernetes Deployment for a Go app listening on port 8080`

- **Liveness Probe**  
  `Add a livenessProbe to the Deployment that checks /health`

- **Readiness Probe**  
  `Add a readinessProbe to the Deployment that checks /ready`

- **Volume Mounts**  
  `Mount a ConfigMap volume to /app/config in the container`

- **CronJob**  
  `Create a CronJob that runs daily at midnight and echoes a message`

- **Job**  
  `Create a one-time Job that prints a message`

- **Multi-container Pod**  
  `Create a Pod with two containers sharing an emptyDir volume`

- **Resources**  
  `Add resource requests and limits to the container`

- **Secret Environment Variable**  
  `Use a Kubernetes Secret to inject DB_PASSWORD into the container`

---

## 🚀 Usage

To apply any of these manifests:

```bash
kubectl apply -f yaml/<filename>.yaml