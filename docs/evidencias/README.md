# Evidencias EFT DOY0101 — Observabilidad, Seguridad y Despliegue

Capturas tomadas automáticamente con **Playwright (Chromium)** el **2026-12-15** contra el servicio desplegado en **Amazon ECS Fargate** y contra los runs de **GitHub Actions**.

- **Servicio en vivo:** http://3.95.235.56:9004
- **Repo:** https://github.com/IgnacioDuocUC/DEVOPS_EFT_DOY0101
- **Pipeline completo en verde:** https://github.com/IgnacioDuocUC/DEVOPS_EFT_DOY0101/actions/runs/49437898084
- **Cluster / Servicio:** `doy0101-cluster` / `ms-vehiculos-svc` (región `us-east-1`, Fargate, task definition `ms-vehiculos:4`)
- **Cuenta AWS:** `205239892126` (AWS Academy Learner Lab)
- **Rol usado:** `arn:aws:sts::205239892126:assumed-role/voclabs/user5009632=Ignacio_Olmos`

## 1. Evidencia de la aplicación en vivo (`app-*.png`)

| Archivo | Qué evidencia | IE asociado |
|---|---|---|
| `app-api-root.png` | API respondiendo en la IP pública (`{"mensaje":"Api-vehiculos, Version 1.0"}`) | IE10 / IE12 |
| `app-swagger.png` | Swagger UI con los endpoints CRUD de vehículos, apuntando al host público `3.95.235.56:9004` | IE10 |
| `app-health.png` | `/actuator/health` con `status: UP` (db MySQL, diskSpace, ping, readiness) | IE11 / IE12 |
| `app-prometheus.png` | `/actuator/prometheus` con métricas JVM, executor y pool HikariCP | IE11 / IE12 |

## 2. Evidencia del pipeline (`github-*.png`)

| Archivo | Qué evidencia | IE asociado |
|---|---|---|
| `github-pipeline-verde.png` | Pipeline CI/CD completo en verde (`main`, run #8): tests/JaCoCo, auditoría, Snyk, Docker/Trivy/E2E y despliegue | IE3 / IE12 |
| `github-deploy-job.png` | Detalle del job de despliegue del run verde (steps: build, push a ECR, ECS + métricas CloudWatch) | IE3 / IE12 |
| `github-actions-run.png` | Run **Deploy AWS ECS (manual)** en verde (deploy rápido sin esperar scans) | IE3 / IE12 |
| `github-workflows.png` | Historial de workflows del repo (pipeline CI/CD y deploy manual) | IE3 |

## Notas para la defensa

1. El despliegue se hace por **GitHub Actions** (workflow `deploy-aws.yml`), que:
   - valida credenciales con `aws sts get-caller-identity`,
   - crea/asegura repositorio ECR, clúster ECS, Security Group (puerto 9004) y task definition,
   - publica la imagen y actualiza el servicio ECS Fargate,
   - publica métricas en CloudWatch (`DOY0101/CICD`) y crea el dashboard `doy0101-ms-vehiculos`,
   - escribe en el Summary del run la IP pública y las URLs de verificación.
2. Las credenciales de AWS Academy son temporales (~20 min). Por eso existe un workflow **manual y liviano** que despliega sin esperar tests/scan; el pipeline completo (`ci-cd.yml`) se usa para calidad y seguridad.
3. La consola de AWS del Learner Lab no permite las lecturas que necesita (ECS/CloudWatch/ECR) por una política de la organización de AWS Academy, por eso no hay capturas de consola: la verificación se hizo por API durante el despliegue y el servicio desplegado responde HTTP 200 en todos sus endpoints.
