# Arquitectura de la solución

## Vista para presentación

```mermaid
flowchart LR
    WEB[Aplicación web\nAngular]
    MOB[Aplicación móvil\nKotlin Android]
    BW[BFF web]
    BM[BFF móvil]

    subgraph CORE[Microservicios de dominio]
      U[Usuarios]
      A[Afiliación]
      S[Servicios]
      T[Entrenamientos]
      E[Eventos]
      X[Terceros]
    end

    DB[(PostgreSQL por dominio)]
    PS[Pub/Sub]
    EXT[Strava y terceros]

    WEB --> BW
    MOB --> BM
    BW --> CORE
    BM --> CORE
    CORE --> DB
    CORE <--> PS
    X <--> EXT
```

## Decisiones que explican el diseño

| Decisión | Razón para la presentación | Fuente detallada |
| --- | --- | --- |
| Microservicios por dominio | Separar responsabilidades y escalamiento | ADR-001 |
| BFF por canal | Adaptar API a web y móvil sin exponer servicios internos | ADR-006 |
| FastAPI | Stack backend vigente | ADR-013 |
| CQRS selectivo y outbox | Separar lectura/escritura y publicar eventos sin perder atomicidad | ADR-002 y ADR-015 |
| Kubernetes y GCP | Despliegue y escalamiento objetivo | ADR-005 |
| GitHub Actions | Integración y entrega propuestas | ADR-019 |
| Repositorio integrador | Combinar versiones independientes y reproducir una entrega completa | ADR-020 |

## Organización propuesta de repositorios

```mermaid
flowchart TB
    P[sport-app-platform\nversión de plataforma]
    R[Manifiesto de release\ntags commits y artefactos]
    B[sport-app-backend\nSemVer independiente]
    W[sport-app-frontend\nSemVer independiente]
    M[sport-app-movil\nSemVer + versionCode]

    P --> R
    P -. submódulo .-> B
    P -. submódulo .-> W
    P -. submódulo .-> M
    R --> B
    R --> W
    R --> M
```

El repositorio nuevo funciona como monorepo de integración: permite consultar y probar el sistema como conjunto, pero no absorbe el historial ni obliga a sincronizar los números de versión. La decisión está resumida en [Decisiones, fuentes y alcance](10-decisiones-y-fuentes#decisiones-vigentes).

## Estado de implementación

La arquitectura es más amplia que la implementación actual. El backend contiene los seis servicios, dos BFF, contratos, Dockerfile, manifiestos locales y workflows. Esto demuestra el andamiaje y el flujo backend de HU001, pero no demuestra todavía despliegue GCP, integración completa con clientes ni cumplimiento integral del MVP. La creación remota de `sport-app-platform` continúa pendiente aunque ADR-020 ya fue aceptada.

Para la síntesis de decisiones, alcance y fuentes consulte [Decisiones, fuentes y alcance](10-decisiones-y-fuentes).

