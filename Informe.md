# DUOC UC — Escuela de Informática y Telecomunicaciones

**Asignatura:** AUY1102 — Ciclo de Vida del Software I · Sección 001V

# Informe Técnico Final Transversal

**Automatización DevSecOps del Ciclo de Vida del Software:** GitFlow, Semantic Versioning, Docker Multi-Stage, Análisis Estático, Pruebas Integrales y Despliegue Seguro Simulado

| Campo | Detalle Oficial Verificado |
|---|---|
| **Evaluación** | Evaluación Final Transversal (ET) |
| **Integrante 1** | Isidro Benítez — GitHub: [isidro-benitez](https://github.com/isidro-benitez) (isi.benitez@duocuc.cl) |
| **Integrante 2** | Rafael Heneche — GitHub: [raheneche](https://github.com/raheneche) (ra.heneche@duocuc.cl) |
| **Repositorio Oficial ET** | <https://github.com/CICLO-DE-VIDA-DEL-SOFTWARE-I-001V/AUY1102-Pipeline-Transversal> |
| **Docker Hub** | <https://hub.docker.com/r/isidrobenitez/auy1102-pipeline-transversal/tags> |
| **SonarCloud** | <https://sonarcloud.io/project/overview?id=CICLO-DE-VIDA-DEL-SOFTWARE-I-001V_AUY1102-Pipeline-Transversal> |
| **Snyk** | <https://app.snyk.io> (organización isidro-benitez, proyecto AUY1102-Pipeline-Transversal) |
| **Fecha** | Diciembre de 2026 |



---

## Tabla de contenidos

1. [Resumen Ejecutivo, Objetivos y Aspectos Éticos](#1-resumen-ejecutivo-objetivos-y-aspectos-éticos)
2. [Configuración de Plataformas y Políticas de Seguridad](#3-configuración-de-plataformas-y-políticas-de-seguridad)
3. [Parte 1 — GitFlow y Semantic Versioning](#4-parte-1--estrategia-gitflow-colaborativa-y-semantic-versioning)
4. [Parte 2 — Docker Multi-Stage y CI](#5-parte-2--contenerización-docker-multi-stage-y-ci-en-github-actions)
5. [Parte 3 — Análisis Estático y Seguridad DevSecOps](#6-parte-3--análisis-estático-seguridad-devsecops-e-interrupción-crítica)
6. [Parte 4 — Pirámide de 5 Pruebas y Despliegue Simulado](#7-parte-4--pirámide-de-5-pruebas-y-despliegue-continuo-simulado)

---

## 1. Resumen Ejecutivo, Objetivos y Aspectos Éticos

El presente informe documenta el diseño, implementación y verificación integral de la Evaluación Final Transversal (ET) de la asignatura Ciclo de Vida del Software I (AUY1102), desarrollada colaborativamente por Isidro Benítez y Rafael Heneche sobre el repositorio `CICLO-DE-VIDA-DEL-SOFTWARE-I-001V/AUY1102-Pipeline-Transversal` (fork limpio de la base de Evaluación Parcial 3 `AUY1102-Pipeline-EV3` para preservar los artefactos previos intactos).

El objetivo central consistió en consolidar un flujo profesional DevSecOps de principio a fin: control de versiones basado en GitFlow y Semantic Versioning (v1.0.0 → v1.1.0 → v1.1.1), contenerización endurecida con Docker Multi-Stage, automatización en GitHub Actions con cinco tipos de pruebas (unitarias, integradas, regresión, estrés y aceptación), compuertas de calidad y seguridad (SonarCloud, Snyk, GitHub Advanced Security y Docker Scout) y despliegue continuo simulado hacia el GitHub Environment `production` con aprobación humana obligatoria.

- **Aporte al negocio ágil (IL1.1, IL1.3):** La automatización elimina intervenciones manuales repetitivas en compilación, empaquetado, pruebas y validación de vulnerabilidades, entregando retroalimentación rápida a ambos integrantes en cada push a `develop` y Pull Request hacia `main`.
- **Ética en automatización y seguridad (IL1.2 / IE1.2.1):** Ninguna credencial (`DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`, `SONAR_TOKEN`, `SNYK_TOKEN`) fue almacenada en el código ni en historial Git; todas residen en GitHub Organization Secrets e ingresan vía `env:`. Adicionalmente, GHAS Secret Protection + Push Protection bloquean preventivamente commits con tokens expuestos, las GitHub Actions están fijadas por commit SHA inmutable y el contenedor final corre bajo `USER node`.

---

## 2. Configuración de Plataformas y Políticas de Seguridad

### 2.1 GitHub: Colaboración, GHAS, Branch Protection y Environment `production`

- **Visibilidad y permisos (Access):** Repositorio público bajo la organización `CICLO-DE-VIDA-DEL-SOFTWARE-I-001V` con permisos Admin para Isidro Benítez (`isidro-benitez`) y Rafael Heneche (`raheneche`).

   <img width="711" height="888" alt="image" src="https://github.com/user-attachments/assets/2933832c-3774-4c59-ab01-c44a90abbbcc" />

  *Figura 1. Settings → Collaborators and teams: repositorio público y administración colaborativa.*

- **GitHub Advanced Security (GHAS):** Activados Dependency graph, Dependabot alerts, Dependabot security updates, CodeQL Default setup, Secret Protection y Push protection.

   <img width="843" height="1053" alt="image" src="https://github.com/user-attachments/assets/daae06f3-9784-4bcf-b4e5-f7684ca7a3ee" />

  *Figura 2. GHAS: Dependency graph, Dependabot alerts y security updates activos.*

    
<img width="889" height="1110" alt="image" src="https://github.com/user-attachments/assets/7a9f382b-9397-4006-9fd9-3b96930a2d84" />

  *Figura 3. GHAS: CodeQL, Secret Protection y Push protection habilitados.*

- **Environment `production` (Parte 4):** Creado en Settings → Environments con Required reviewers (`isidro-benitez` y `raheneche`) para bloquear todo despliegue simulado hasta contar con aprobación humana explícita.

   
<img width="886" height="1106" alt="image" src="https://github.com/user-attachments/assets/56a7fd37-8956-46af-b83a-3055c850f7f1" />

  *Figura 4. GitHub Environment `production` configurado con Required reviewers.*

- **Branch Protection Rule en `main` (Parte 4):** Regla clásica activa sobre `main` exigiendo Pull Request, Required approvals: 1, Dismiss stale pull request approvals, Require status checks to pass before merging y Require branches to be up to date.

   
<img width="901" height="1125" alt="image" src="https://github.com/user-attachments/assets/1a241d1c-4afe-42f0-b0a4-f756a5587e4c" />

  *Figura 5. Regla de protección activa sobre la rama `main`.*

   
<img width="925" height="1155" alt="image" src="https://github.com/user-attachments/assets/d3c55d89-b976-41a8-8ef4-f46a4d29b82c" />

  *Figura 6. Detalle de restricciones configuradas para `main`.*

### 2.2 SonarCloud, Docker Hub y Snyk

- **SonarCloud:** Se importó `CICLO-DE-VIDA-DEL-SOFTWARE-I-001V/AUY1102-Pipeline-Transversal` bajo la organización `ciclo-de-vida-del-software-i-001v`, desactivando Automatic Analysis para analizar desde GitHub Actions con `coverage/lcov.info`.

   
<img width="821" height="1025" alt="image" src="https://github.com/user-attachments/assets/0aad164b-4473-4848-9881-88296f705ab0" />

  *Figura 7. SonarCloud: Automatic Analysis desactivado para análisis basado en CI.*

   
<img width="820" height="1024" alt="image" src="https://github.com/user-attachments/assets/2147b595-592f-44d2-8ab9-f51e1c2f4379" />

  *Figura 8. Project Information confirmando projectKey y organization en SonarCloud.*

- **Docker Hub:** Se creó el repositorio público `isidrobenitez/auy1102-pipeline-transversal` en Docker Hub para recibir las imágenes verificadas por pruebas y escaneos.

   
<img width="901" height="1125" alt="image" src="https://github.com/user-attachments/assets/372af436-64f7-4ee3-bb68-9269e2d2d5dc" />

  *Figura 9. Repositorio público `isidrobenitez/auy1102-pipeline-transversal` en Docker Hub.*

- **Snyk:** Se autorizó la aplicación OAuth de Snyk sobre la organización, se importó `AUY1102-Pipeline-Transversal` y se confirmó la activación de Snyk Code (SAST).

   
<img width="852" height="1064" alt="image" src="https://github.com/user-attachments/assets/09f1311b-b016-4ae8-9933-9487140e0edd" />

  *Figura 10. Proyecto importado y monitoreado en Snyk (Dockerfile, npm, Code analysis).*

   
<img width="892" height="1114" alt="image" src="https://github.com/user-attachments/assets/95c8935b-a53d-416d-9ea0-dbc4b05309dd" />

  *Figura 11. Snyk Code (SAST) habilitado en la organización `isidro-benitez`.*

---

## 3. Parte 1 — Estrategia GitFlow Colaborativa y Semantic Versioning

Se implementó el flujo completo GitFlow documentando explícitamente el propósito de cada tipo de rama en `README.md` y `docs/BRANCHING_STRATEGY.md`, partiendo desde el tag anotado `v1.0.0` en `main` (commit `e577541`) y la creación de la rama `develop`:

| Rama / Tag | Autor / Responsable | Pull Request / Acción | Propósito Verificado |
|---|---|---|---|
| **`main` (tag v1.0.0)** | Isidro / Rafael | Rama protegida base (`e577541`) | Rama de producción estable; solo acepta PRs revisados y aprobados con checks en verde. |
| **`develop`** | Base de integración | Rama continua desde `main` | Integra features aprobadas y dispara CI + 5 suites + Docker Scout + push Docker Hub (`:develop`). |
| **`feature/acceptance-and-cd`** | Isidro Benítez | PR #1 → `develop` (`8465ce2`) | Servicio HTTP `/health` y `/api/validate` (`src/app.ts`, `src/server.ts`), 5 niveles de prueba y `deploy-production-sim`. |
| **`feature/gitflow-docs`** | Rafael Heneche | PR #2 → `develop` (`32fd722`) | Documentación de branching, pipeline, pruebas y guía de demo en vivo directamente en Git (`README.md` + `docs/`). |
| **`release/v1.1.0`** | Isidro Benítez (aprobó Rafael) | PR #3 → `main` (`c9a25e1`), tag v1.1.0 + back-merge | Bump MINOR a 1.1.0; bloqueo real por Branch Protection hasta aprobación de `raheneche`. |
| **`hotfix/v1.1.1`** | Rafael Heneche (aprobó Rafael) | PR #4 → `main` (`34b7ab3`), tag v1.1.1 + back-merge | Bump PATCH a 1.1.1 desde `main`: fix `always()` en `deploy-production-sim`, header `Cache-Control: no-store` y test REG-005. |
| **`docs/polish-runbook`** | Isidro Benítez | PR #5 → `develop` (`e0b6556`) | Depuración técnica de `README.md` y `docs/GUIA_DEMO_EN_VIVO.md` para dejar en el repositorio únicamente el runbook reproducible CI/CD. |

Adicionalmente, tras la estabilización productiva en v1.1.1 se cerró el PR #5 (`docs/polish-runbook` → `develop`, merge commit `e0b6556`), refinando `README.md` y `docs/GUIA_DEMO_EN_VIVO.md` para mantener en el repositorio únicamente la guía técnica de verificación CI/CD.

<img width="884" height="1104" alt="image" src="https://github.com/user-attachments/assets/89133616-26c5-40b4-a392-8d6cabc1338f" />

*Figura 12. PR #1 (`feature/acceptance-and-cd` → `develop`) de Isidro Benítez.*


<img width="878" height="1096" alt="image" src="https://github.com/user-attachments/assets/95d102dd-d296-490e-b650-3047f76caa11" />

*Figura 13. PR #2 (`feature/gitflow-docs` → `develop`) de Rafael Heneche.*


<img width="944" height="1179" alt="image" src="https://github.com/user-attachments/assets/ce5a9450-990e-4359-bd83-33a3e597fe33" />

*Figura 14. Esquema completo de ramas GitFlow en GitHub (`main`, `develop`, `feature/*`, `release/*`, `hotfix/*`).*


<img width="891" height="1113" alt="image" src="https://github.com/user-attachments/assets/37a7ff16-38f2-4c70-a31f-8764c99195dd" />

*Figura 15. Historial de tags Semantic Versioning en GitHub (v1.0.0 → v1.1.0 → v1.1.1).*

---

## 4. Parte 2 — Contenerización Docker Multi-Stage y CI en GitHub Actions

El archivo `Dockerfile` define dos etapas aisladas sobre `node:22-alpine`: una etapa `test` para compilar TypeScript y ejecutar las pruebas unitarias dentro del contenedor, y una etapa `production` endurecida (solo dependencias productivas con `--omit=dev`, eliminación de npm/npx/corepack en runtime, actualización Alpine `apk upgrade` y usuario no privilegiado `USER node` exponiendo puerto 3000).

```dockerfile
FROM node:22-alpine AS test
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm ci --ignore-scripts
COPY . .
RUN npm run build
CMD ["npm", "run", "test:unit"]

FROM node:22-alpine AS production
WORKDIR /usr/src/app
ENV NODE_ENV=production
ENV PORT=3000
COPY package*.json ./
RUN apk update && apk upgrade --no-cache && npm ci --omit=dev --ignore-scripts && npm cache clean --force && \
    rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx /usr/local/lib/node_modules/corepack /usr/local/bin/corepack
COPY --from=test /usr/src/app/dist ./dist
USER node
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

> **Defecto real detectado y corregido por el pipeline (auto-corrección temprana):**
> Al ejecutar por primera vez el smoke test del contenedor en `develop`, la imagen de producción (`--omit=dev`) falló al iniciar porque `tslib` estaba clasificado en `devDependencies` y Node.js debía escuchar explícitamente en `0.0.0.0` dentro del contenedor. El pipeline interrumpió la publicación en Docker Hub antes de liberar un artefacto roto; se corrigió moviendo `tslib` (`^2.9.1`) a `dependencies`, regenerando `package-lock.json` (commits `18e34de` y `010dc5f`) y verificando `npm audit --omit=dev` con 0 vulnerabilidades.


<img width="931" height="1163" alt="image" src="https://github.com/user-attachments/assets/cc6be3ca-8546-4098-b9f6-f1e944544f92" />

*Figura 16. Ejecución en push a `develop` (run 46332286502) 100% aprobada tras la corrección de runtime.*


<img width="895" height="1118" alt="image" src="https://github.com/user-attachments/assets/2516f10a-839d-4cee-b15f-f81dc17cf23b" />

*Figura 17. Smoke test en vivo contra el contenedor Docker (`/health` y `/api/validate`) antes de publicar.*

---

## 5. Parte 3 — Análisis Estático, Seguridad DevSecOps e Interrupción Crítica

Cada Pull Request hacia `main` activa en paralelo las compuertas obligatorias en `.github/workflows/ci-cd.yml`. Si cualquiera detecta un fallo crítico, GitHub Actions detiene automáticamente `docker-publish` y `deploy-production-sim` mediante `needs.*.result == 'success'`:

- **SonarCloud Static Analysis & Quality Gate:** Ejecuta `npm run test:coverage` y `sonarcloud-github-action` con `-Dsonar.qualitygate.wait=true`.
- **Snyk Security & SAST Analysis:** Ejecuta `snyk test --severity-threshold=high` (dependencias), `snyk code test --severity-threshold=high` (SAST) y `snyk monitor`.
- **GHAS Dependency Review:** Analiza diferencias de dependencias en PRs hacia `main` con `fail-on-severity: high` y comenta el resumen en el PR.
- **Docker Scout CVE Scan:** Analiza la imagen construida buscando CVEs críticos (`only-severities: critical`, `exit-code: true`), registrando 0C / 0H / 0M / 0L.
- **CodeQL, Dependabot y Secret Protection (GHAS):** Vigilancia continua del código fuente, alertas automáticas de dependencias y rechazo preventivo de secretos.

<img width="861" height="1075" alt="image" src="https://github.com/user-attachments/assets/01b97b3d-c6ec-4b7c-b2f9-51158df5f131" />

*Figura 18. PR #3 mostrando las 10 compuertas en verde y el bloqueo obligatorio "Review required".*

<img width="861" height="1075" alt="image" src="https://github.com/user-attachments/assets/db3d00a0-af75-4313-ba9c-ec12c621d993" />

*Figura 19. Grafo completo de GitHub Actions en PR #3 hacia `main`.*

<img width="848" height="1059" alt="image" src="https://github.com/user-attachments/assets/ac6a5ba8-79b6-40f0-86b0-7899b7f222d8" />

*Figura 20. Overview de SonarCloud para `CICLO-DE-VIDA-DEL-SOFTWARE-I-001V/AUY1102-Pipeline-Transversal`.*

---

## 6. Parte 4 — Pirámide de 5 Pruebas y Despliegue Continuo Simulado

Antes de publicar en Docker Hub o desplegar en producción simulada, el código pasa por cinco niveles complementarios de prueba (verificación local post-hotfix v1.1.1: **16/16 suites y 38/38 pruebas aprobadas, con 82.52% de cobertura de líneas**):

| Nivel de Prueba | Script / Ubicación | Alcance Verificado |
|---|---|---|
| **1. Unitarias** | `npm run test:unit` — `test/value-object`, `quality`, `unit` | Corren dentro del contenedor Docker (`--target test`): Value Objects, `escapeHtml`, consultas SQL seguras, CSRF, `CandidateName` y `resolveRoute`. |
| **2. Integradas** | `npm run test:integration` — `test/integration/server.integration.test.ts` | Levantan servidor HTTP real en puerto efímero validando `/health` y `/api/validate` con sanitización XSS conjunta. |
| **3. Regresión** | `npm run test:regression` — `test/regression/value-object.regression.test.ts` | Aseguran la permanencia de correcciones previas e incorporan REG-005 (cabeceras `X-Content-Type-Options: nosniff` y `Cache-Control: no-store`). |
| **4. Estrés** | `npm run test:stress` — `test/stress/health.stress.test.ts` | Envían 100 peticiones HTTP concurrentes a `/health` exigiendo 100% HTTP 200 bajo umbral de tiempo (< 5000 ms). |
| **5. Aceptación** | `npm run test:acceptance` + smoke contenedor | Criterios BDD previos a producción y verificación HTTP en vivo contra el contenedor Docker compilado. |

<img width="1006" height="1256" alt="image" src="https://github.com/user-attachments/assets/03633b7f-b3e5-42c5-a77f-968ffdc32a25" />

*Figura 21. Ejecución automatizada de integración, regresión, estrés y aceptación en GitHub Actions.*

### 6.1 Ciclo Real de Release v1.1.0, Hotfix v1.1.1 y Aprobación en Environment `production`

Tras el merge de `release/v1.1.0` (PR #3, aprobado por `raheneche`), se identificó en push a `main` que GitHub Actions omitía `deploy-production-sim` debido a que sus dependencias PR-only (`sonarcloud`, `snyk`, `dependency-review`) habían quedado en estado `skipped`. Mediante la rama `hotfix/v1.1.1` (autoría de Rafael Heneche, commit `6b50392`) se corrigió el condicional `if: always() && ...` en `deploy-production-sim`, se endurecieron las respuestas HTTP con `Cache-Control: no-store` y se promovió el PR #4 con aprobación de Rafael.

En la ejecución #10 sobre `main` (`46342581598`), el job *Deploy to Simulated Production Environment* se detuvo automáticamente en "Waiting for review", presentó el modal "Review pending deployments", recibió aprobación manual de `isidro-benitez`, descargó la imagen desde Docker Hub y verificó `GET /health` devolviendo:

```json
{"status":"ok","service":"auy1102-pipeline-transversal","version":"1.1.1","environment":"production"}
```

<img width="911" height="1138" alt="image" src="https://github.com/user-attachments/assets/2237371b-99a5-41cf-9825-2a854b8f7eed" />

*Figura 22. Aprobación real de `raheneche` en PR #3 habilitando el merge hacia `main`.*

<img width="1059" height="735" alt="image" src="https://github.com/user-attachments/assets/95a0ca7c-6db2-4261-8b48-eac863eefeec" />

*Figura 23. PR #3 mergeado en `main` (`c9a25e1`).*

<img width="1116" height="775" alt="image" src="https://github.com/user-attachments/assets/4c504b2a-2bed-4686-8771-0d4fd9bd502a" />

*Figura 24. Ejecución de `main` tras v1.1.0 que motivó el hotfix v1.1.1 para el gate de CD.*

<img width="929" height="1160" alt="image" src="https://github.com/user-attachments/assets/98c2f97d-665f-465c-b36c-52032b7b57a3" />

*Figura 25. PR #4 (`hotfix/v1.1.1` → `main`) con 11 checks verdes y Review required.*

<img width="1035" height="719" alt="image" src="https://github.com/user-attachments/assets/5664a6f0-c299-4e6d-bec8-fa126f23f038" />

*Figura 26. Grafo completo de Actions en PR #4.*

<img width="904" height="1129" alt="image" src="https://github.com/user-attachments/assets/482f17a3-12a9-4765-b3b8-9354e9a0296a" />

*Figura 27. PR #4 aprobado por `raheneche` y mergeado a `main` (`34b7ab3`).*

<img width="841" height="1050" alt="image" src="https://github.com/user-attachments/assets/c17d78ad-cd73-4f29-b242-5cdb0f0cad1f" />

*Figura 28. Run #10 en `main` detenido en "Waiting for review" sobre Environment `production`.*

<img width="960" height="1199" alt="image" src="https://github.com/user-attachments/assets/5f9a920b-4c3a-422b-a3ba-11d6a4340e4d" />

*Figura 29. Modal de revisión de despliegue manual en GitHub Actions.*

<img width="887" height="1108" alt="image" src="https://github.com/user-attachments/assets/0d014b19-95af-4387-87d6-2c6417c52c59" />

*Figura 30. Grafo completo en verde en push a `main` tras la aprobación humana.*

<img width="864" height="1079" alt="image" src="https://github.com/user-attachments/assets/c4e16193-0a7b-4e02-90a8-5dbb9672a83f" />

*Figura 31. Step Summary con auditoría de aprobación e imagen desplegada v1.1.1.*

<img width="944" height="1179" alt="image" src="https://github.com/user-attachments/assets/ea0d05f4-d224-4a8c-a915-65631cc076d4" />

*Figura 32. Logs del contenedor de producción simulada respondiendo `/health` (v1.1.1).*

<img width="854" height="1066" alt="image" src="https://github.com/user-attachments/assets/b89f9c6a-befa-4aab-8894-8468d8a60a5a" />

*Figura 33. Etiquetas v1.1.1, develop, latest y v1.1.0 publicadas en Docker Hub.*

---