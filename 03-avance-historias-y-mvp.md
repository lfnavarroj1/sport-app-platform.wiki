# Avance de historias y MVP

## Backlog por dominio

| Dominio | HU | PHU | Avance verificable al corte |
| --- | ---: | ---: | --- |
| Gestión de usuarios | 8 | 20 | HU001 parcial: backend y BFF web verificados en CI (PR #1 abierto); cliente y E2E pendientes |
| Gestión de afiliación | 2 | 7 | Sin HU aceptadas registradas |
| Servicios complementarios | 6 | 14 | Sin HU aceptadas registradas |
| Gestión de entrenamientos | 14 | 36 | Sin HU aceptadas registradas |
| Eventos masivos | 9 | 20 | Sin HU aceptadas registradas |
| Gestión de terceros | 1 | 3 | Sin HU aceptadas registradas |
| **Total** | **40** | **100** | **Ninguna HU tiene todavía evidencia vertical aceptada** |

El detalle operativo se administra en el [Project 4: SportApp Platform](https://github.com/users/lfnavarroj1/projects/4); esta wiki publica únicamente el resumen verificable.

## Corte operativo del 10 de octubre de 2026

| Indicador | Resultado actual |
| --- | ---: |
| HU del backlog | 40 |
| HU en curso | 1 — HU001 |
| HU aceptadas | 0 |
| PHU aceptados | 0 de 100 |
| Valor aceptado | 0 de 100 |
| Avance verificable de HU001 | 50 % |
| PR técnicos en el tablero | 2 — uno en revisión y uno fusionado |
| HU con responsable | 40 de 40 |
| Estado del Sprint 1 | `AT_RISK` — 27 PHU pendientes al corte |

```mermaid
pie showData
    title Estado actual de las historias
    "En curso" : 1
    "Backlog" : 39
```

El 50 % de HU001 describe avance técnico según el estado `En curso`; no equivale a media historia aceptada. HU003 fue adelantada al Sprint 1 por su carácter habilitador, pero permanece en `Backlog` con 0 %. Por eso velocidad, throughput y valor entregado continúan en cero.

Las 40 HU se crearon como issues nuevos y se incorporaron al Project 4. La asignación HU–Sprint histórica se conservó únicamente como punto de partida en [Planeación y sprints](02-planeacion-y-sprints#historias-por-sprint); los estados `Done` del Project 2 del equipo anterior no se copiaron ni se contabilizan como avance actual.

## Distribución del esfuerzo por dominio

```mermaid
xychart-beta
    title "PHU del backlog por dominio"
    x-axis ["Usuarios", "Afiliación", "Servicios", "Entrenamientos", "Eventos", "Terceros"]
    y-axis "PHU" 0 --> 40
    bar [20, 7, 14, 36, 20, 3]
```

Gestión de entrenamientos concentra 36 PHU y constituye el mayor bloque funcional del backlog.

## Estado de HU001

```mermaid
flowchart LR
    W[Cliente Angular\nPendiente]
    B[BFF web\nVerificado en CI]
    U[Usuarios\nVerificado en CI]
    P[(PostgreSQL y outbox)\nVerificado en CI]
    E[Pub/Sub emulado\nVerificado en CI]

    W --> B --> U --> P --> E
```

HU001 no suma velocidad ni valor entregado hasta completar el cliente Angular, el recorrido E2E, la integración y la aceptación del sprint. El avance parcial sí reduce riesgo y debe mostrarse en la explicación técnica.

## Avance del MVP

| Grupo de alcance | Situación | Próxima evidencia |
| --- | --- | --- |
| Registro y selección de plan | HU001 backend parcial; HU016 pendiente | Registro web E2E y selección de plan demostrable |
| Servicios de terceros | Diseñado | Dos servicios creados, publicados y consultables |
| Plan y calendario | Diseñado | Plan creado y visible en web y móvil |
| Sesión deportiva móvil | Diseñado | Inicio/fin idempotente desde móvil |
| Plan gratuito, intermedio y premium | Backlog trazado; selección pendiente | Capacidades elegidas y aceptadas por plan |
| Backend y persistencia en nube | Arquitectura documentada | Inventario desplegado, migraciones y smoke |
| Atributos de calidad | Evidencia histórica parcial | Cinco tácticas medidas en ambiente representativo |

El estado oficial resumido se mantiene en [Decisiones, fuentes y alcance](10-decisiones-y-fuentes#alcance-mínimo) y se actualiza con evidencia del Project y de los repositorios.
