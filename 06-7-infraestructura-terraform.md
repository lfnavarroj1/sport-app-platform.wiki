# Infraestructura Terraform

## Ubicación y alcance

Terraform se implementará exclusivamente en `sport-app-platform`. No estará dentro de backend o frontend porque administra recursos compartidos y debe desplegar una combinación compatible de todos los componentes.

La plataforma se clona como carpeta hermana de `backend`, `frontend`, `movil` y `documentacion`. Para Terraform se usa `git clone --no-recurse-submodules`: descarga solo la plataforma y deja los tres submódulos sin inicializar. `.gitmodules` usa `update = none` y deshabilita el *fetch* recursivo como protección adicional.

El comando `git submodule status` debe mostrar el prefijo `-` para backend, frontend y móvil. Solo integración/E2E puede habilitarlos expresamente con `git submodule update --init --checkout`. Un push de plataforma usa `git push --no-recurse-submodules` y no puede publicar cambios de los componentes; actualizar un puntero exige un PR de release y la actualización simultánea del manifiesto.

El procedimiento completo está en la [Guía de clonado seguro](https://github.com/lfnavarroj1/sport-app-platform/blob/main/docs/guia-clonado-seguro.md).

Antes de escribir o aplicar los módulos debe completarse la [Preparación local y de GCP para Terraform](https://github.com/lfnavarroj1/sport-app-platform/blob/main/docs/preparacion-terraform-local-gcp.md): herramientas, Kubernetes local, proyectos, facturación, APIs, ADC, WIF, estado remoto, variables y presupuestos.

| Componentes | Plataforma integradora |
| --- | --- |
| Código, dependencias y pruebas | Módulos y raíces Terraform |
| `Dockerfile` y construcción del artefacto | Ambientes y composición integrada |
| Migraciones y esquema del dominio | Red, IAM, servicios administrados y observabilidad |
| Versión independiente | Manifiesto con versiones y digests compatibles |

```mermaid
flowchart TB
    P["sport-app-platform<br/>Terraform centralizado"]
    B["Backend<br/>imagen y migraciones"]
    W["Frontend<br/>imagen o paquete"]
    M["Móvil<br/>APK o AAB"]
    L[Local]
    D[Development GCP]
    S[Staging GCP]
    R[Production GCP]

    B -. digest .-> P
    W -. digest o checksum .-> P
    M -. versión y checksum .-> P
    P --> L
    P --> D
    P --> S
    P --> R
```

## Estructura objetivo

```text
infra/terraform/
├── bootstrap/gcp-state/
├── modules/
│   ├── common/
│   ├── local/
│   └── gcp/
└── environments/
    ├── local/
    ├── development/
    ├── staging/
    └── production/
```

Cada ambiente es una raíz independiente, con estado, variables e identidad propios. No se utilizarán workspaces para representar ambientes.

## Arquitectura local

```mermaid
flowchart LR
    TF[Terraform local]
    subgraph K8S[Kubernetes local desechable]
      WEB[Frontend]
      BFF[BFF]
      API[Microservicios]
      DB[(PostgreSQL)]
      PS[Emulador Pub/Sub]
    end
    TF --> WEB
    TF --> BFF
    TF --> API
    TF --> DB
    TF --> PS
    WEB --> BFF --> API --> DB
    API <--> PS
```

El ambiente local permite probar composición, migraciones, contratos, outbox, eventos y recorridos E2E sin conectarse a GCP. Su estado es desechable y no se versiona. IAM, cuotas, alta disponibilidad y servicios administrados se validan en `development` GCP.

## Arquitectura GCP

```mermaid
flowchart TB
    GH[GitHub Actions<br/>OIDC/WIF] --> TF[Terraform del ambiente]
    TF <--> STATE[(Estado GCS separado<br/>proyecto de gestión)]
    subgraph GCP[Proyecto GCP del ambiente]
      NET[VPC]
      AR[Artifact Registry]
      RUN[Cloud Run]
      GKE[GKE]
      SQL[(Cloud SQL)]
      PS[Pub/Sub]
      SM[Secret Manager]
      OBS[Logging y Monitoring]
    end
    TF --> NET
    TF --> AR
    TF --> RUN
    TF --> GKE
    TF --> SQL
    TF --> PS
    TF --> SM
    TF --> OBS
    AR -. imágenes por digest .-> RUN
    AR -. imágenes por digest .-> GKE
```

| Ambiente | Estado | Control de aplicación |
| --- | --- | --- |
| Local | archivo desechable ignorado | desarrollador o CI seguro |
| Development | GCS exclusivo | aprobación técnica |
| Staging | GCS exclusivo | ambiente protegido |
| Production | GCS exclusivo y reforzado | aprobación independiente |

## Flujo de validación

```mermaid
flowchart LR
    PR[Pull request] --> V[fmt y validate]
    V --> T[pruebas y análisis]
    T --> P[plan]
    P --> R[revisión]
    R --> A[apply autorizado]
    A --> S[smoke y evidencia]
```

El backend GCS se crea primero mediante un bootstrap controlado. Terraform crea contenedores y referencias de secretos, no sus valores. La release utiliza las imágenes por digest y versiones consignadas en el manifiesto de plataforma.

## Encendido, apagado y costos

```mermaid
flowchart LR
    OFF[Sin ambiente] -->|env start| ON[Ambiente disponible]
    ON -->|env suspend| PAUSE[Menos cómputo<br/>costos residuales]
    PAUSE -->|env start| ON
    ON -->|destroy plan y aprobación| OFF
```

| Modo | Alcance | Advertencia |
| --- | --- | --- |
| `suspend` | mínimo `0` en Cloud Run, reducción de nodos y Cloud SQL detenido | pueden cobrarse almacenamiento, IP, balanceadores, control plane, imágenes y logs |
| `destroy` | eliminación revisada de recursos del ambiente | solo para ambientes recreables; el estado remoto se conserva aparte |
| deshabilitar facturación | freno de emergencia | puede detener y eliminar recursos; no se usa como interruptor diario |

`development` se crea bajo demanda y se destruye al terminar; `staging` después del ensayo y de conservar evidencia. Producción no admite destrucción programada. Cada ambiente tendrá presupuesto, alertas, cuotas, fecha de caducidad y política de limpieza. Una alerta de presupuesto no limita por sí sola el gasto.

La estimación económica, sus supuestos y el presupuesto inicial de producción se mantienen en [Costos estimados de producción en GCP](06-8-costos-estimados-gcp).

## Estado al 10/10/2026

- Decisión y arquitectura: aprobadas.
- Repositorio propietario: `sport-app-platform`.
- Módulos, raíces, bootstrap y workflows: pendientes de implementación.
- Automatización `start`, `suspend`, `destroy` y control de costos: definida; implementación pendiente.
- Preparación local/GCP: guía publicada; ejecución y evidencias pendientes.
- Despliegue remoto y evidencia GCP: pendientes.

La especificación operativa completa se encuentra en [Arquitectura Terraform de SportApp](https://github.com/lfnavarroj1/sport-app-platform/blob/main/docs/arquitectura-terraform.md).

[Volver a Arquitectura de la solución](06-arquitectura-de-la-solucion)
