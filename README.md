# MCHAV Analytics Infrastructure

> Infraestructura como código y automatización de despliegue para MCHAV Analytics.

![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?style=for-the-badge\&logo=terraform)
![AWS](https://img.shields.io/badge/AWS-Cloud-232F3E?style=for-the-badge\&logo=amazonaws)
![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?style=for-the-badge\&logo=docker)
![GitHub Actions](https://img.shields.io/badge/CI/CD-GitHub_Actions-2088FF?style=for-the-badge\&logo=githubactions)

---

## Descripción

Este repositorio contiene toda la infraestructura y configuración de despliegue de MCHAV Analytics.

Incluye:

* Orquestación con Docker
* Aprovisionamiento con Terraform
* Configuración de despliegue en AWS
* Automatización CI/CD
* Gestión de entornos y networking

---

## Componentes

* Docker Compose
* Terraform AWS
* Pipelines CI/CD
* PostgreSQL Deployment
* Frontend Deployment
* Backend Deployment
* Variables de entorno seguras

---

## Arquitectura Cloud

```txt
Usuarios
   ↓
Frontend (React)
   ↓
Backend API (FastAPI)
   ↓
PostgreSQL
   ↓
Jira Cloud API
```

---

## Stack Tecnológico

| Tecnología     | Propósito                   |
| -------------- | --------------------------- |
| Terraform      | Infraestructura como código |
| AWS            | Cloud                       |
| Docker         | Contenedores                |
| Docker Compose | Orquestación                |
| GitHub Actions | CI/CD                       |

---

## Estructura

```bash
infrastructure/
├── terraform/
├── docker/
├── nginx/
├── scripts/
├── environments/
└── github-actions/
```

---

## Inicialización Terraform

```bash
terraform init
terraform plan
terraform apply
```

---

## Docker

```bash
docker-compose up --build
```

---

## Seguridad

* Variables de entorno
* AWS IAM
* Gestión de secretos
* HTTPS Ready
* Contenedores aislados

---

## Despliegue

Infraestructura desplegada sobre:

* AWS EC2
* AWS RDS
* AWS S3
* Docker Containers

---

## CI/CD

Automatización mediante GitHub Actions:

* Build
* Testing
* Deployment
* Validación automática

---

## Equipo

Infraestructura desarrollada para Grupo ASD SAS bajo metodología Scrum.
