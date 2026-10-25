# Arquitectura de la solución

## Propósito

Esta sección presenta la arquitectura general de SportApp para interesados técnicos y no técnicos. Resume la documentación detallada de `arquitectura/` sin trasladar a la Wiki las instrucciones operativas destinadas al desarrollo con agentes.

Las vistas describen principalmente la **arquitectura objetivo**. Un elemento dibujado no se considera implementado hasta que exista código, prueba, despliegue o evidencia operativa enlazada.

## Mapa de vistas

| Vista | Pregunta que responde | Contenido |
| --- | --- | --- |
| [Contexto y alcance](06-1-contexto-y-alcance) | ¿Quién usa SportApp y con qué sistemas se relaciona? | Actores, problema, capacidades, límites y diagrama de contexto. |
| [Vista funcional](06-2-vista-funcional) | ¿Cómo se distribuyen las responsabilidades? | Clientes, BFF, dominios, mensajería, persistencia y flujos principales. |
| [Vista de despliegue](06-3-vista-de-despliegue) | ¿Dónde se ejecutan los componentes? | Entorno local, topología objetivo en GCP, comunicaciones y capacidad. |
| [Vista de datos e información](06-4-vista-de-informacion) | ¿Quién es dueño de cada dato, cómo se relaciona y cómo se protege? | Entidades, propiedad por dominio, referencias lógicas, PostgreSQL, CQRS, eventos, seguridad y ciclo de vida. |
| [Stack tecnológico](06-5-stack-tecnologico) | ¿Con qué tecnologías se construye y opera? | Web, móvil, backend, datos, nube, CI/CD, pruebas y estados de adopción. |
| [Integración continua y releases](06-6-integracion-continua-y-releases) | ¿Qué ocurre con un push y cómo se publican los componentes? | GitFlow y pipelines por repositorio; release cloud coordinada de backend/web hacia GCP y release móvil independiente como APK firmado, ambas lanzadas desde scripts de plataforma. |
| [Infraestructura Terraform](06-7-infraestructura-terraform) | ¿Dónde vive la infraestructura, cómo se clona y cómo se controla su costo? | Propiedad, raíces por ambiente, topologías, encendido, suspensión y destrucción segura. |
| [Costos estimados de producción en GCP](06-8-costos-estimados-gcp) | ¿Cuánto cuesta operar la arquitectura objetivo? | Escenarios, supuestos, desglose por servicio, sensibilidad de capacidad y presupuesto recomendado. |
| [Planes y capacidades](06-9-planes-y-capacidades) | ¿Qué incluye cada plan y cómo se habilitan sus funciones? | Gratuito, Intermedio y Premium; herencia, capacidades, precarga y autorización. |
| [Inicio y navegación por tipo de usuario](06-10-navegacion-por-tipo-de-usuario) | ¿A qué pantalla entra cada actor y qué opciones puede ver? | Deportista, organizador y profesional; rutas iniciales, menús, canales y guardas. |

## Arquitectura general

```mermaid
flowchart LR
    ACT["Deportistas, organizadores,<br/>proveedores y administradores"]
    WEB["Aplicación web<br/>Angular"]
    MOB["Aplicación móvil<br/>Kotlin Android"]
    BFW[BFF web]
    BFM[BFF móvil]
    EDGE[API Gateway e Ingress]

    subgraph CORE[Microservicios por dominio]
      U[Usuarios]
      A[Afiliación]
      S[Servicios]
      T[Entrenamientos]
      E[Eventos]
      X[Terceros]
    end

    PS[Pub/Sub]
    DB[("PostgreSQL<br/>por dominio")]
    EXT[Strava y dispositivos]

    ACT --> WEB
    ACT --> MOB
    WEB --> BFW --> EDGE
    MOB --> BFM --> EDGE
    EDGE --> CORE
    CORE --> DB
    CORE <--> PS
    X <--> EXT
    MOB <--> EXT
```

## Principios estructurales

1. Los microservicios se separan por dominio de negocio, no por pantalla.
2. Web y móvil consumen un BFF propio y no acceden directamente a servicios internos ni bases de datos.
3. Cada dominio es dueño de sus datos y no escribe en almacenes ajenos.
4. Las operaciones síncronas usan API versionadas; la colaboración asíncrona usa eventos versionados en Pub/Sub.
5. CQRS se aplica selectivamente a usuarios, entrenamientos y eventos.
6. Los cambios de escritura y sus eventos se confirman mediante outbox transaccional.
7. Strava y futuros terceros se aíslan detrás de adaptadores.
8. Backend, web, móvil y plataforma conservan versiones independientes; la plataforma fija una composición reproducible por sprint.

## Flujo de trabajo de los repositorios

Backend, frontend web, móvil y plataforma aplican el mismo GitFlow, pero cada repositorio conserva sus propias ramas, commits, pull requests, CI y versión. Una rama de plataforma nunca contiene ni publica el código interno de otro componente.

```mermaid
flowchart TB
    subgraph NORMAL[Flujo normal]
      direction LR
      D["1. develop actualizado"] --> F["2. feature/HUxxx-descripcion"]
      F --> CI["3. push y CI"]
      CI --> PD["4. PR hacia develop"]
      PD --> RL["5. release/vX.Y.Z"]
      RL --> PM["6. PR hacia main"]
      PM --> TAG["7. tag vX.Y.Z"]
      RL -. correcciones .-> D
    end

    subgraph URGENTE[Flujo de hotfix]
      direction LR
      INC["Incidente en main o tag"] --> HF["1. hotfix/vX.Y.Z-descripcion"]
      HF --> HPR["2. PR hacia main"]
      HPR --> HT["3. nuevo tag PATCH"]
      HT --> RET["4. retorno a develop y release activa"]
    end
```

`main` contiene versiones liberadas; `develop` integra el siguiente sprint; `feature/*` implementa una HU; `release/*` queda disponible para estabilizaciones excepcionales; y `hotfix/*` corrige urgentemente una versión publicada. El flujo automatizado vigente abre el PR de release directamente de `develop` a `main`, con CI y aprobación. Después del tag, backend y frontend continúan hacia Cloud Build y Cloud Deploy, mientras el móvil continúa hacia el APK firmado. El detalle y los comandos están en [Integración continua y releases](06-6-integracion-continua-y-releases).

## Estado verificable

| Área | Estado al 25/10/2026 |
| --- | --- |
| Backend | Componentes aplicables de las HU seleccionadas de Sprint 1 y Sprint 2 integrados en `develop`; `v0.2.0` continúa como última release publicada. La ejecución 40175174326 completó calidad, pruebas, seguridad e imágenes. |
| Persistencia local | PostgreSQL, migraciones Alembic, outbox y proyecciones verificadas para el alcance publicado. |
| Contenedores y Kubernetes local | Imágenes OCI, manifiestos y composición local disponibles; la release integrada de plataforma continúa pendiente. |
| Web | Componentes aplicables de las HU seleccionadas de Sprint 1 y Sprint 2 integrados en `develop`; `v0.2.0` continúa publicada. La ejecución 40174752446 aprobó 1.807 pruebas unitarias, 198 recorridos Playwright y la cobertura registrada. |
| Móvil | Componentes aplicables de las HU seleccionadas de Sprint 1 y Sprint 2 integrados en `develop` con CI; no existe una release móvil publicada. |
| Plataforma | La ejecución 40078925455 aprobó la validación de estructura y 52 pruebas Terraform; no existe release de plataforma. |
| Terraform y GCP | Raíces `production`, `production-workloads` y `delivery`, Cloud Build, Cloud Deploy y scripts de operador implementados; despliegue productivo y promoción todavía sin evidencia. |

## Repositorios y versiones

```mermaid
flowchart TB
    P["sport-app-platform<br/>versión del sprint"]
    R["Manifiesto de composición<br/>tags, commits y artefactos"]
    B["sport-app-backend<br/>SemVer independiente"]
    W["sport-app-frontend<br/>SemVer independiente"]
    M["sport-app-movil<br/>SemVer y versionCode"]

    P --> R
    P -. submódulo .-> B
    P -. submódulo .-> W
    P -. submódulo .-> M
    R --> B
    R --> W
    R --> M
```

> **Nota — SemVer:** significa *Semantic Versioning* o **versionado semántico**. Una versión se expresa como `MAYOR.MENOR.PARCHE`; por ejemplo, `v2.3.1`. `MAYOR` aumenta cuando existen cambios incompatibles, `MENOR` cuando se agregan funcionalidades compatibles y `PARCHE` cuando se publican correcciones compatibles. En SportApp cada repositorio conserva su propia versión, por lo que backend, frontend y móvil no tienen que compartir el mismo número. En Android, `versionCode` es adicionalmente un entero interno que siempre debe aumentar con cada publicación.

La síntesis de decisiones, fuentes y alcance se mantiene en [Decisiones, fuentes y alcance](10-decisiones-y-fuentes).

