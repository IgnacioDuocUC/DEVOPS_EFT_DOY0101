# `ms-vehiculos` — Microservicio con Ciclo de Vida DevOps Completo (DOY0101)

Microservicio REST CRUD de vehículos desarrollado con **Java 21**, **Spring Boot 4.0.10**, **Spring Data JPA** y **MySQL 8.0**, instrumentado para **Evaluación Parcial N°3** y **Evaluación Final Transversal (EFT — Ingeniería DevOps)**.

## Estrategia de Ramificación (Git Flow Adaptado)

- `main`: rama protegida de producción (despliega a Amazon ECS Fargate y publica `:latest` en GHCR).
- `develop`: rama de integración continua (ejecuta pruebas, auditoría, seguridad, aceptación E2E y publica `:develop` en GHCR).
- `feature/*`: desarrollo de nuevas funcionalidades integradas hacia `develop` mediante Pull Request.
- `hotfix/*`: correcciones urgentes desde `main` integradas mediante Pull Request con los 4 *status checks* obligatorios.

## Stack de Observabilidad y Endpoints

- **API REST & Swagger**: `http://localhost:9004/swagger-ui.html`
- **Health Probes (Actuator)**: `http://localhost:9004/actuator/health` (`/liveness` y `/readiness`)
- **Métricas Prometheus (Micrometer)**: `http://localhost:9004/actuator/prometheus`
- **Logging Estructurado (ECS JSON)**: configurable mediante `LOG_FORMAT=ecs` (por defecto)
- **Prometheus**: `http://localhost:9090` (con reglas de alerta en [`observability/prometheus/alerts.yml`](observability/prometheus/alerts.yml))
- **Grafana**: `http://localhost:3000` (credenciales locales por defecto `admin` / `admin`, dashboard pre-cargado)

## Ejecución local, Pruebas y Auditoría

```bash
docker compose up -d --build
chmod +x scripts/acceptance-tests.sh && ./scripts/acceptance-tests.sh http://localhost:9004
docker compose down -v
```

Pruebas unitarias, cobertura JaCoCo (`>=70%`) y auditoría normativa:

```bash
./mvnw clean verify
chmod +x scripts/compliance-audit.sh && ./scripts/compliance-audit.sh
```

## Orquestación en la Nube e Istio

- **Amazon ECS Fargate + CloudWatch**: [`infra/ecs/task-definition.json`](infra/ecs/task-definition.json) y [`infra/ecs/deploy-ecs.sh`](infra/ecs/deploy-ecs.sh)
- **Kubernetes + Istio Service Mesh**: [`infra/k8s/`](infra/k8s/deployment.yaml) e [`infra/k8s/istio/`](infra/k8s/istio/virtualservice.yaml)

## Despliegue AWS (ECS Fargate) - listo para ejecutar

### Opción A: Automático con GitHub Actions (push a `main`)
Configura en el repo GitHub (`Settings > Secrets and variables > Actions`):

**Secrets**
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `AWS_SESSION_TOKEN` (requerido en AWS Academy/Learner Lab)
- `DB_PASSWORD` (opcional; si no se define usa el valor por defecto del script)
- `SONAR_TOKEN` / `SNYK_TOKEN` (para los jobs de calidad/seguridad)

**Variables**
- `AWS_REGION` (ej: `us-east-1`)
- `ECR_REPOSITORY` (ej: `ms-vehiculos`)
- `ECS_CLUSTER` (ej: `doy0101-cluster`)
- `ECS_SERVICE` (ej: `ms-vehiculos-svc`)

Luego haz push a `main` (o merge por PR). El job `deploy-cloud` construye la imagen, la publica en ECR, despliega en ECS y publica métricas/dashboard en CloudWatch.

### Opción B: Manual desde terminal (AWS CLI)
Prerequisitos: AWS CLI autenticado, Docker, permisos sobre ECS/ECR/EC2/Logs/CloudWatch.

```bash
export AWS_REGION=us-east-1
export ECR_REPOSITORY=ms-vehiculos
export ECS_CLUSTER=doy0101-cluster
export ECS_SERVICE=ms-vehiculos-svc
export DB_PASSWORD='VehiculosEcs2026!'   # cambia este valor

ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
aws ecr describe-repositories --repository-names "$ECR_REPOSITORY" --region "$AWS_REGION" >/dev/null 2>&1 ||   aws ecr create-repository --repository-name "$ECR_REPOSITORY" --region "$AWS_REGION"
ECR_REGISTRY="$ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com"
IMAGE_URI="$ECR_REGISTRY/$ECR_REPOSITORY:manual-$(date +%Y%m%d%H%M%S)"
aws ecr get-login-password --region "$AWS_REGION" | docker login --username AWS --password-stdin "$ECR_REGISTRY"
docker build -t "$IMAGE_URI" .
docker push "$IMAGE_URI"

chmod +x infra/ecs/deploy-ecs.sh
IMAGE_URI="$IMAGE_URI" ./infra/ecs/deploy-ecs.sh
```

El script crea/asegura: log group, cluster ECS (Container Insights), security group (puerto 9004), task definition, servicio Fargate, espera estabilidad y publica el dashboard CloudWatch. Al final muestra la IP pública (`http://<IP>:9004`).


## Documentación y Defensa

- **Evaluación Final Transversal (EFT):** [`docs/EFT_DOCUMENTACION.md`](docs/EFT_DOCUMENTACION.md)
- **Guía para Defensa Oral Individual (80%):** [`docs/GUIA_DEFENSA_EFT.md`](docs/GUIA_DEFENSA_EFT.md)
- **Evaluación Parcial N°3 (EP3):** [`docs/EP3_DOCUMENTACION.md`](docs/EP3_DOCUMENTACION.md)
