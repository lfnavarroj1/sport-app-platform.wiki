# Integración continua y releases

> **Actualización 2026-10-10:** desarrollo es local, en el Kubernetes kubeadm de Docker Desktop, y GCP se usa solo para producción. Un merge a `develop` no aprovisiona ni despliega infraestructura en GCP. Luis Felipe Navarro Julio, único integrante del Grupo 17, actualiza su ambiente mediante la raíz Terraform `environments/local`; las imágenes se publican en Artifact Registry únicamente como parte de una release.

## Principio

Backend, frontend web y móvil conservan versiones independientes. La versión de `sport-app-platform` representa una combinación compatible, probada y aceptada; no obliga a que todos los números de versión sean iguales.

```mermaid
flowchart LR
    HU[Push de una HU] --> CI[CI del componente]
    CI --> PR[PR a develop]
    PR --> DEV[Integración local]
    DEV --> C[Release del componente]
    C --> P[PR de plataforma]
    P --> ST[Integración local y validación de release]
    ST --> V[Versión de plataforma]
    V --> PROD[Promoción aprobada]
```

## ¿Qué ocurre con un push?

| Evento | Resultado | ¿Despliega? |
| --- | --- | --- |
| Push a una rama `feature/**`, `fix/**` o `chore/**` | calidad y pruebas rápidas | No |
| PR hacia `develop` | validación completa, imagen candidata sin publicar y plan local seguro | No |
| Merge a `develop` | código integrado; el responsable reconstruye y aplica su ambiente local cuando lo necesite | No despliega GCP |
| PR de release de un componente | valida y publica su versión | No libera todo SportApp |
| PR de release de plataforma | contratos, integración, E2E y composición en local; `staging` no existe | No despliega producción |
| Versión de plataforma aprobada | promueve exactamente los artefactos probados | Producción con aprobación |

Un push nunca realiza merge automático. `main` y `develop` deben estar protegidas.

## ¿Desde dónde se libera?

| Alcance | Repositorio responsable |
| --- | --- |
| Imágenes y versión backend | `sport-app-backend` |
| Artefacto y versión web | `sport-app-frontend` |
| APK/AAB y versión móvil | `sport-app-movil` |
| Release completa de SportApp | `sport-app-platform` |

La release completa comienza únicamente cuando cada componente modificado ya tiene un tag y un artefacto inmutable. La plataforma selecciona esas versiones, actualiza sus submódulos y crea un manifiesto con tags, commits y digests/checksums.

## Release completa

```mermaid
sequenceDiagram
    participant B as Backend
    participant F as Frontend
    participant P as Plataforma
    participant S as Integración local
    participant R as Producción

    B-->>P: versión + imágenes por digest
    F-->>P: versión + artefacto por digest/checksum
    P->>P: validar tags, commits, submódulos y contratos
    P->>S: probar manifiesto candidato
    S-->>P: E2E, smoke y versiones observadas
    P->>P: aprobar y etiquetar versión de plataforma
    P->>R: promover los mismos artefactos
```

> **Nota — digest y checksum:** un checksum es una huella digital del contenido, normalmente calculada con SHA-256. En una imagen OCI esa huella se expresa como un *digest* (`@sha256:...`). La versión o el tag identifica la release de forma legible, mientras que el digest/checksum permite comprobar que se promueven exactamente los mismos bytes que fueron validados y no un artefacto reconstruido o alterado.

La operación se lanzará desde **Actions** de `sport-app-platform` mediante el workflow `prepare-platform-release.yml`, cuando este sea implementado.

## Versiones visibles y verificables

El despliegue debe poder mostrar y comprobar:

- versión y commit del frontend desde `version.json`;
- versión, commit y contrato del backend desde `GET /version`;
- versión de plataforma inyectada como configuración;
- digest realmente desplegado de cada imagen;
- compatibilidad entre contrato esperado y ofrecido.

```text
Plataforma: v0.1.0
Frontend:   v0.1.0 · commit 89abcdef...
Backend:    v0.2.0 · commit 01234567...
Contrato:   v1.0.0 · compatible
```

Un smoke posterior compara estos valores con el manifiesto. Una diferencia bloquea la promoción o activa el rollback hacia una composición anterior.

## Estado actual

Al 10 de octubre de 2026 el esquema de producción está documentado, pero todavía no está activo en GitHub Actions:

- el backend ya demostró su CI remota; el workflow anterior de entrega a `development` debe retirarse o convertirse en workflow de release sin despliegue automático;
- desarrollo se aplica localmente con Terraform y Docker Desktop, no desde un runner hacia GCP;
- móvil aún no tiene andamiaje ni pipeline;
- plataforma todavía no tiene workflows ni manifiesto ejecutable;
- producción GCP, Artifact Registry y OIDC/WIF continúan pendientes de aplicación y evidencia.

El manual operativo completo está en [`docs/esquema-ci-y-release.md`](https://github.com/lfnavarroj1/sport-app-platform/blob/main/docs/esquema-ci-y-release.md).
