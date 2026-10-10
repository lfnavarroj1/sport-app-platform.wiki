# Vista de información

## Propiedad de datos

Cada microservicio es propietario de su esquema. Los identificadores de otros dominios son referencias lógicas y no autorizan consultas o escrituras directas sobre una base ajena.

| Dominio | Fuente de verdad | Lectura separada | Información principal |
| --- | --- | --- | --- |
| Usuarios | PostgreSQL de escritura | Sí | Identidad, perfiles, datos personales y fisiológicos. |
| Afiliación | PostgreSQL de afiliación | No | Suscripción, plan y servicios incluidos. |
| Servicios | PostgreSQL de servicios | No | Catálogo, proveedor, disponibilidad y contratación. |
| Entrenamientos | PostgreSQL de escritura | Sí | Planes, sesiones, alimentación, indicadores e historiales. |
| Eventos | PostgreSQL de escritura | Sí | Evento, inscripción, tarifa, calendario y estado. |
| Terceros | Modelo por definir | No confirmado | Tokens protegidos, relación externa y sincronización. |

## CQRS y movimiento de información

```mermaid
flowchart LR
    CMD[Comando] --> CS[Servicio de comandos]
    CS --> W[(Modelo de escritura)]
    CS --> EVT[Evento en outbox]
    EVT --> W
    W --> OP[Publicador outbox]
    OP --> PUB[Pub/Sub]
    PUB --> PRJ[Proyector idempotente]
    PRJ --> R[(Modelo de lectura)]
    Q[Consulta] --> QS[Servicio de consultas]
    QS --> R
```

El patrón se aplica por separado a usuarios, entrenamientos y eventos. Cada dominio conserva su propia outbox, publicador, tópico, suscripción, proyector, DLQ y modelo de lectura; no existe un sincronizador central.

## Reglas de consistencia e integridad

- el agregado y su evento se guardan en la misma transacción local;
- el publicador puede reintentar, por lo que el consumidor debe ser idempotente;
- el orden se conserva por agregado, no necesariamente entre todos los eventos;
- la lectura puede tener consistencia eventual y debe declarar un objetivo de frescura;
- las reconstrucciones de proyecciones requieren procedimiento, métricas y reconciliación;
- el estado de inscripción o pago es conceptual mientras no exista un dominio financiero ratificado.

## Clasificación y protección

Los perfiles, métricas fisiológicas, hábitos y datos de salud requieren cifrado, autorización por recurso, auditoría, retención y eliminación controlada. Las contraseñas se almacenan únicamente como hash Argon2id y los tokens externos deben mantenerse fuera del código, los logs y los eventos públicos.

## Contratos pendientes

- esquemas físicos, cardinalidades e índices finales por dominio;
- payload y compatibilidad de todos los eventos;
- SLA de frescura de las proyecciones;
- retención, anonimización y reconstrucción;
- modelo de pagos, conciliación y propietario financiero;
- almacenamiento y rotación de tokens de terceros.

[Volver a Arquitectura de la solución](06-arquitectura-de-la-solucion)

