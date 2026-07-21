# DevOps Monitoring Lab

Production-style monitoring infrastructure built with **Ansible**, **Docker**, **Prometheus**, **Grafana**, **Nginx**, and **HTTPS**.

## Overview

This project automates the deployment of a monitoring infrastructure using Ansible roles and playbooks.

### Technologies

- Ansible
- Docker
- Docker Compose
- Prometheus
- Grafana
- Node Exporter
- Nginx
- HTTPS (Self-Signed SSL)

---

# Architecture

![Architecture](docs/images/architecture.png)

---

# Infrastructure

| Server | Role |
|---------|------|
| devops | Ansible Control Node |
| monitoring | Prometheus + Grafana |
| proxy | Nginx Reverse Proxy + HTTPS |
| app01 | Node Exporter |
| app02 | Node Exporter |

---

# Repository Structure

```text
infra-lab
├── inventory
├── playbooks
├── roles
├── ansible.cfg
└── README.md
```

---

# Available Playbooks

- common.yml
- docker.yml
- compose.yml
- ssl.yml
- prometheus.yml
- grafana.yml
- nginx.yml
- node_exporter.yml
- site.yml

---

# Features

- Automated deployment using Ansible
- Docker-based services
- Prometheus monitoring
- Grafana dashboards
- Node Exporter metrics
- HTTPS via Nginx Reverse Proxy
- Modular Ansible roles
- Easy scalability

---

# Screenshots

## Architecture

![Architecture](docs/images/architecture.png)

## Landing Page

![Landing](docs/images/landing-page.png)

## Prometheus Targets

![Prometheus](docs/images/prometheus-targets.png)

## Grafana Dashboard

![Grafana](docs/images/grafana-dashboard.png)

## Docker Containers

![Docker](docs/images/docker-monitoring.png)

## Ansible Connectivity

![Ansible](docs/images/ansible-ping.png)

---

# Future Improvements

- Alertmanager
- Email notifications
- Telegram notifications
- Loki
- Promtail
- Blackbox Exporter
- cAdvisor
- CI/CD
- Kubernetes
- Helm
- ArgoCD
- Terraform

---

# Author

Shamil Urkaev

GitHub:
https://github.com/shamilurkaev
