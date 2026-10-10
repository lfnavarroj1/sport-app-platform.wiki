# Vista funcional

## Objetivo

La vista funcional muestra los componentes que ejecutan las capacidades de SportApp, sus límites de responsabilidad y sus interacciones síncronas y asíncronas.

## Componentes funcionales

```mermaid
flowchart TB
    subgraph CLIENTES[Canales]
      WEB[Web Angular] --> BFW[BFF web]
      MOB[Móvil Android] --> BFM[BFF móvil]
    end

    EDGE[API Gateway e Ingress]

    subgraph DOMINIOS[Servicios de negocio]
      U["Usuarios<br/>comandos y consultas"]
      A[Afiliación]
      S[Servicios complementarios]
      T["Entrenamientos<br/>comandos y consultas"]
      E["Eventos<br/>comandos y consultas"]
      X["Terceros<br/>adaptador Strava"]
    end

    subgraph ASYNC[Integración asíncrona]
      OUT[Publicadores outbox]
      PS["Pub/Sub<br/>tópicos por dominio"]
      PRJ[Proyectores de lectura]
    end

    subgraph DATA[Persistencia PostgreSQL]
      W[(Modelos de escritura)]
      R[(Modelos de lectura)]
      D[("Bases únicas<br/>afiliación y servicios")]
    end

    STR[API Strava]
    SENSOR[Dispositivos y sensores]

    BFW --> EDGE
    BFM --> EDGE
    EDGE --> U
    EDGE --> A
    EDGE --> S
    EDGE --> T
    EDGE --> E
    EDGE --> X
    U --> W
    T --> W
    E --> W
    A --> D
    S --> D
    W --> OUT --> PS --> PRJ --> R
    PS <--> A
    PS <--> S
    X <--> PS
    X <--> STR
    SENSOR --> MOB
```

## Responsabilidades por dominio

| Dominio | Responsabilidad | HU principales | Persistencia |
| --- | --- | --- | --- |
| Usuarios | Identidad, autenticación, perfiles y hábitos. | HU001–HU006, HU008–HU009 | Escritura y lectura separadas. |
| Afiliación | Planes, suscripción y estado de cuenta. | HU007, HU016 | Base única. |
| Servicios | Catálogo, proveedores, disponibilidad y contratación. | HU015, HU017, HU019, HU020, HU029, HU040 | Base única. |
| Entrenamientos | Planes, alimentación, sesiones, sensores, indicadores e historial. | HU010–HU014, HU026, HU028, HU030, HU032–HU034, HU036–HU038 | Escritura y lectura separadas. |
| Eventos | Creación, publicación, tarifas, inscritos, calendario y alertas. | HU018, HU021–HU025, HU027, HU035, HU039 | Escritura y lectura separadas. |
| Terceros | OAuth, adaptación y sincronización con Strava. | HU031 | Modelo pendiente de completar. |

## Flujo de registro con CQRS

```mermaid
sequenceDiagram
    actor U as Usuario
    participant W as Web
    participant B as BFF web
    participant C as Usuarios comandos
    participant DB as PostgreSQL escritura
    participant O as Publicador outbox
    participant P as Pub/Sub
    participant R as Proyector usuarios
    participant Q as PostgreSQL lectura

    U->>W: Completar registro
    W->>B: Enviar datos
    B->>C: Registrar usuario
    C->>DB: Guardar usuario y evento en una transacción
    C-->>B: Registro aceptado
    B-->>W: Confirmación
    O->>DB: Reclamar evento pendiente
    O->>P: Publicar usuario.registrado.v1
    P->>R: Entregar evento
    R->>Q: Actualizar proyección idempotente
```

## Límites obligatorios

- ningún cliente accede directamente a bases de datos o pods internos;
- ningún dominio escribe en la base de otro;
- la lógica específica del canal permanece en su BFF;
- los contratos externos se aíslan mediante adaptadores;
- un evento se confirma después de persistir el agregado y la outbox atómicamente;
- la proyección de lectura debe ser idempotente y observable.

[Volver a Arquitectura de la solución](06-arquitectura-de-la-solucion)

