# `ms-vehiculos` — Microservicio con ciclo de vida DevOps completo (DOY0101)

Microservicio REST para la gestión de vehículos, implementado con **Java 21**, **Spring Boot 4.0.10**, **Spring Data JPA** y **MySQL 8.0**. Está instrumentado para la **Evaluación Parcial N°3** y para la **Evaluación Final Transversal (EFT — Ingeniería DevOps)**.

## Ramas de trabajo (Git Flow adaptado)

- `main`: entorno de producción protegido; despliega en **Amazon ECS Fargate** y publica `:latest` en GHCR.
- `develop`: integración continua; ejecuta pruebas, auditoría, seguridad y aceptación E2E, y publica `:develop` en GHCR.
- `feature/*`: funcionalidades nuevas que se integran a `develop` mediante Pull Request.
- `hotfix/*`: correcciones urgentes que salen de `main` y entran por Pull Request, exigiendo los 4 *status checks* obligatorios.

## Observabilidad y endpoints

- **API REST + Swagger:** `http://localhost:9004/swagger-ui.html`
- **Health probes (Actuator):** `http://localhost:9004/actuator/health` (incluye `/liveness` y `/readiness`)
- **Métricas para Prometheus (Micrometer):** `http://localhost:9004/actuator/prometheus`
- **Logs estructurados (ECS JSON):** se controla con `LOG_FORMAT=ecs` (valor por defecto)
- **Prometheus:** `http://localhost:9090` (reglas de alerta en [`observability/prometheus/alerts.yml`](observability/prometheus/alerts.yml))
- **Grafana:** `http://localhost:3000` (usuario y clave locales `admin` / `admin`, con dashboard ya cargado)

## Ejecución local, pruebas y auditoría

```bash
docker compose up -d --build
chmod +x scripts/acceptance-tests.sh && ./scripts/acceptance-tests.sh http://localhost:9004
docker compose down -v
```

Pruebas unitarias, cobertura con JaCoCo (`>=70%`) y auditoría normativa:

```bash
./mvnw clean verify
chmod +x scripts/compliance-audit.sh && ./scripts/compliance-audit.sh
```

## Orquestación en la nube e Istio

- **Amazon ECS Fargate + CloudWatch:** [`infra/ecs/task-definition.json`](infra/ecs/task-definition.json) y [`infra/ecs/deploy-ecs.sh`](infra/ecs/deploy-ecs.sh)
- **Kubernetes + Istio Service Mesh:** [`infra/k8s/`](infra/k8s/deployment.yaml) e [`infra/k8s/istio/`](infra/k8s/istio/virtualservice.yaml)

## Despliegue en AWS (ECS Fargate)

### Opción A: automático con GitHub Actions (push a `main`)

Configura en el repositorio, en `Settings > Secrets and variables > Actions`:

**Secrets**
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `AWS_SESSION_TOKEN` (necesario en AWS Academy / Learner Lab)
- `DB_PASSWORD` (opcional; si falta se usa el valor por defecto del script)
- `SONAR_TOKEN` / `SNYK_TOKEN` (para los jobs de calidad y seguridad)

**Variables**
- `AWS_REGION` (por ejemplo `us-east-1`)
- `ECR_REPOSITORY` (por ejemplo `ms-vehiculos`)
- `ECS_CLUSTER` (por ejemplo `doy0101-cluster`)
- `ECS_SERVICE` (por ejemplo `ms-vehiculos-svc`)

Después basta con un push a `main` o un merge por Pull Request. El job `deploy-cloud` compila la imagen, la sube a ECR, actualiza el servicio en ECS y publica las métricas y el dashboard en CloudWatch.

### Opción B: manual desde la terminal (AWS CLI)

Requisitos: AWS CLI autenticado, Docker y permisos sobre ECS, ECR, EC2, Logs y CloudWatch.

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

El script deja listo el log group, el clúster ECS con Container Insights, el security group en el puerto 9004, la task definition y el servicio Fargate; luego espera a que el servicio se estabilice, publica el dashboard en CloudWatch y finalmente entrega la IP pública (`http://<IP>:9004`).
