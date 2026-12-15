# Evidencias EFT DOY0101 — Observabilidad, Seguridad y Despliegue

Capturas tomadas automáticamente con **Playwright (Chromium)** el **2026-12-15** contra el servicio desplegado en **Amazon ECS Fargate** y contra las APIs reales de AWS.

- **Servicio en vivo:** http://13.221.127.236:9004
- **Repo:** https://github.com/IgnacioDuocUC/DEVOPS_EFT_DOY0101
- **Pipeline completo en verde:** https://github.com/IgnacioDuocUC/DEVOPS_EFT_DOY0101/actions/runs/49437898084
- **Cluster / Servicio:** `doy0101-cluster` / `ms-vehiculos-svc` (región `us-east-1`, Fargate, task definition `ms-vehiculos:2`)
- **Cuenta AWS:** `205239892126` (AWS Academy Learner Lab)
- **Rol usado:** `arn:aws:sts::205239892126:assumed-role/voclabs/user5009632=Ignacio_Olmos`

## 1. Evidencia de la aplicación en vivo (`app-*.png`)

| Archivo | Qué evidencia | IE asociado |
|---|---|---|
| `app-api-root.png` | API respondiendo en la IP pública (`{"mensaje":"Api-vehiculos, Version 1.0"}`) | IE10 / IE12 |
| `app-swagger.png` | Swagger UI con los endpoints CRUD de vehículos, apuntando al host público `13.221.127.236:9004` | IE10 |
| `app-health.png` | `/actuator/health` con `status: UP` (db MySQL, diskSpace, ping, readiness) | IE11 / IE12 |
| `app-prometheus.png` | `/actuator/prometheus` con métricas JVM, executor y pool HikariCP | IE11 / IE12 |

## 2. Evidencia del pipeline (`github-*.png`)

| Archivo | Qué evidencia | IE asociado |
|---|---|---|
| `github-pipeline-verde.png` | Pipeline CI/CD completo en verde (`main`, run #8): tests/JaCoCo, auditoría, Snyk, Docker/Trivy/E2E y despliegue | IE3 / IE12 |
| `github-deploy-job.png` | Detalle del job de despliegue del run verde (steps: build, push a ECR, ECS + métricas CloudWatch) | IE3 / IE12 |
| `github-actions-run.png` | Run **Deploy AWS ECS (manual)** en verde (deploy rápido sin esperar scans) | IE3 / IE12 |
| `github-workflows.png` | Historial de workflows del repo (pipeline CI/CD y deploy manual) | IE3 |

## 3. Evidencia de AWS por API (`api-png/*.png` y `api/*.json`)

Las capturas de la **consola web** de AWS no son utilizables en este Learner Lab: la organización de AWS Academy aplica un *deny* explícito en la SCP `p-wsjgkeqc` sobre las lecturas que usa la consola (`ecs:ListClusters`, `cloudwatch:GetDashboard`, `logs:DescribeLogGroups`, `logs:DescribeLogStreams`, `ecr:DescribeImages`). Ver `aws-console-bloqueado-por-scp/` como prueba del bloqueo.

Las acciones que usa el **despliegue real** sí están permitidas, por lo que la evidencia se recolectó con llamadas firmadas SigV4 a las APIs de AWS y se renderizó como imágenes con el comando, cuenta, región y timestamp de cada consulta. Las respuestas crudas quedaron en `api/*.json` para verificación.

| Archivo | Qué evidencia | IE asociado |
|---|---|---|
| `api-png/evid-aws-identidad.png` | `sts get-caller-identity`: cuenta `205239892126` y rol `voclabs/user5009632=Ignacio_Olmos` | IE12 |
| `api-png/evid-ecs-cluster.png` | Clúster `doy0101-cluster` **ACTIVE**, 1 tarea en ejecución, 1 servicio activo | IE12 |
| `api-png/evid-ecs-service.png` | Servicio `ms-vehiculos-svc` **ACTIVE**, `desired=1 / running=1`, Fargate, rollout `COMPLETED` + últimos eventos | IE2 / IE12 |
| `api-png/evid-ecs-task.png` | Tarea Fargate **RUNNING / HEALTHY**, CPU/memoria, ENI e IP privada, contenedores | IE12 |
| `api-png/evid-ecr-imagenes.png` | Imágenes Docker publicadas por el pipeline (tag = SHA del commit) | IE12 |
| `api-png/evid-cloudwatch-logs.png` | 29 eventos reales del log group `/ecs/ms-vehiculos` (arranque de Spring Boot, Hikari, Tomcat) | IE1 / IE12 |
| `api-png/evid-cloudwatch-metricas.png` | Métrica `DOY0101/CICD · DeploymentDurationSeconds` publicada por el workflow (139 s y 230 s de los dos despliegues) | IE3 / IE12 |

## 4. Sobre las imágenes heredadas (`ie1-*` … `ie8-*`)

Esas imágenes venían del repositorio de referencia (`RottZen/DEVOPS_EV_02`) y correspondían a **otra cuenta y otro laboratorio**, por lo que fueron **eliminadas del repositorio** para no presentar evidencia ajena. Toda la evidencia de este despliegue es la de las secciones 1, 2 y 3.

## 5. `aws-console-bloqueado-por-scp/`

Capturas de la consola de AWS donde se ve el error literal de la política de AWS Academy (`is not authorized ... with an explicit deny in a service control policy: arn:aws:organizations::003485381260:policy/o-gr4bic3e5j/service_control_policy/p-wsjgkeqc`). Se guardan como justificación de por qué la evidencia de AWS se tomó por API y no por consola.

## Notas para la defensa

1. El despliegue se hace por **GitHub Actions** (workflow `deploy-aws.yml`), que:
   - valida credenciales con `aws sts get-caller-identity`,
   - crea/asegura repositorio ECR, clúster ECS, Security Group (puerto 9004) y task definition,
   - publica la imagen y actualiza el servicio ECS Fargate,
   - publica métricas en CloudWatch (`DOY0101/CICD`) y crea el dashboard `doy0101-ms-vehiculos`,
   - escribe en el Summary del run la IP pública y las URLs de verificación.
2. Las credenciales de AWS Academy son temporales (~20 min). Por eso existe un workflow **manual y liviano** que despliega sin esperar tests/scan; el pipeline completo (`ci-cd.yml`) se usa para calidad y seguridad.
3. El bloqueo de la consola es una restricción del laboratorio (SCP de la organización), no un problema del proyecto: el servicio está desplegado, saludable y responde HTTP 200.
