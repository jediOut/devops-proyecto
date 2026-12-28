# Proyecto DevOps

[![CI Pipeline](https://github.com/jediOut/devops-proyecto/actions/workflows/ci.yml/badge.svg)](https://github.com/jediOut/devops-proyecto/actions/workflows/ci.yml)

Repositorio de prácticas y ejercicios realizados durante mi formación en DevOps. El proyecto reúne automatización de CI/CD, contenerización, despliegues en Kubernetes e infraestructura como código en Azure.

## Tecnologías y herramientas

- **Cloud:** Microsoft Azure
- **CI/CD:** GitHub Actions y Azure Pipelines
- **Contenedores:** Docker y Docker Compose
- **Orquestación:** Kubernetes (AKS) y Helm
- **Infraestructura como código:** Terraform
- **Pruebas y calidad:** pytest y flake8
- **Seguridad:** Trivy
- **Monitoreo:** prácticas con Prometheus y Grafana

## ¿Qué incluye?

### Integración continua (CI)

El workflow de GitHub Actions automatiza varias verificaciones al realizar cambios en el repositorio:

- Instalación de dependencias con Python 3.11.
- Revisión de estilo con flake8.
- Ejecución de pruebas con pytest.
- Construcción de la imagen Docker.
- Análisis de vulnerabilidades de la imagen con Trivy.
- Publicación de resultados de seguridad como artefacto SARIF.
- En el flujo configurado para la rama principal, autenticación y publicación de la imagen en Azure Container Registry (ACR).

También se incluye un pipeline de Azure Pipelines para ejecutar revisiones de estilo y pruebas.

### Infraestructura como código

La configuración de Terraform permite definir recursos de Azure, entre ellos:

- Resource Group.
- Azure Container Registry (ACR).
- Azure Kubernetes Service (AKS).
- Asignación de permisos para que AKS pueda obtener imágenes del registro.

El workflow de Terraform ejecuta inicialización, formato, validación y plan. La aplicación de cambios está configurada para ejecuciones en la rama principal.

### Contenedores y Kubernetes

- Dockerfile con etapas de construcción y ejecución.
- Docker Compose para levantar los servicios de práctica.
- Manifiestos de Kubernetes para los recursos de la aplicación.
- Chart de Helm para gestionar la instalación y configuración.

### Despliegue (CD)

El workflow de CD utiliza Helm para desplegar en los namespaces `staging` y `production de un clúster AKS.

El repositorio también contiene un workflow manual de rollback de carácter demostrativo: actualmente muestra el flujo mediante mensajes y no ejecuta una reversión real en Kubernetes.

### Prácticas de SRE y monitoreo

Se incluyen documentos de práctica sobre SLIs, SLOs, presupuestos de error y análisis postmortem. También trabajé conceptos de monitoreo con Prometheus y Grafana durante la formación.

## Estructura del repositorio

```text
.
├── .github/workflows/   # Workflows de CI, CD, Terraform y rollback
├── helm/                # Chart de Helm
├── infra/               # Manifiestos de Kubernetes
├── sre/                 # Documentación de SRE y postmortem
├── scripts/             # Scripts de apoyo
├── tests/               # Pruebas automatizadas
├── terraform/           # Infraestructura como código
├── Dockerfile
├── docker-compose.yml
├── azure-pipelines.yml
└── requirements.txt
```

## Ejecutar las pruebas localmente

Requisitos: Python 3.11 o superior.

```bash
pip install -r requirements.txt
flake8 .
pytest tests/ -v
```

Antes de iniciar Docker Compose, crea tu archivo local `.env` a partir de `.env.example` y asigna una contraseña propia a `POSTGRES_PASSWORD`. El archivo `.env` está excluido de Git para evitar publicar credenciales.

Después ejecuta:

```bash
docker compose up --build
```

## Objetivo

Este repositorio forma parte de mi aprendizaje práctico en DevOps. Mi objetivo es seguir fortaleciendo mis conocimientos en Azure, automatización de procesos, contenedores, Kubernetes, Terraform y cultura DevOps.

---

**Autor:** [jediOut](https://github.com/jediOut)
