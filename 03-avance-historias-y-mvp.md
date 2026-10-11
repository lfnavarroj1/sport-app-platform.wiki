# Avance de historias y MVP

## Backlog por dominio

| Dominio | HU | PHU | Avance verificable al corte |
| --- | ---: | ---: | --- |
| Gestión de usuarios | 8 | 20 | HU001 y HU003 parciales: backend y BFF integrados en `develop` del backend (PR #1, #2 y #3, 2026-10-11); clientes, E2E de HU003 y aceptación pendientes |
| Gestión de afiliación | 2 | 7 | Sin HU aceptadas registradas |
| Servicios complementarios | 6 | 14 | Sin HU aceptadas registradas |
| Gestión de entrenamientos | 14 | 36 | Sin HU aceptadas registradas |
| Eventos masivos | 9 | 20 | Sin HU aceptadas registradas |
| Gestión de terceros | 1 | 3 | Sin HU aceptadas registradas |
| **Total** | **40** | **100** | **Ninguna HU tiene todavía evidencia vertical aceptada** |

El detalle operativo se administra en el proyecto [SportApp Platform](https://github.com/users/lfnavarroj1/projects/4); esta wiki publica únicamente el resumen verificable.

## Corte operativo del 11 de octubre de 2026

| Indicador | Resultado actual |
| --- | ---: |
| HU del backlog | 40 |
| HU en curso | 2 — HU001 y HU003 |
| HU aceptadas | 0 |
| PHU aceptados | 0 de 100 |
| Valor aceptado | 0 de 100 |
| Avance verificable de HU001 | 50 % |
| Avance verificable de HU003 | 50 % |
| PR técnicos en el tablero | 2 — uno en revisión y uno fusionado |
| HU con responsable | 40 de 40, asignadas a Luis Felipe Navarro Julio (`lfnavarroj1`) |
| Estado del Sprint 1 | `AT_RISK` — 27 PHU pendientes al corte |

```mermaid
pie showData
    title Estado actual de las historias
    "En curso" : 2
    "Backlog" : 38
```

El 50 % de HU001 y HU003 describe flujo técnico según el estado `En curso`; no equivale a historias parcialmente aceptadas. HU003 fue adelantada al Sprint 1 por su carácter habilitador. Por eso velocidad, throughput y valor entregado continúan en cero.

**Actualización al 11 de octubre:** los PR #1 (HU001), #2 (CORS para el cliente web) y #3 (HU003: inicio y renovación de sesión en `users-management`, `bff-web` y `bff-mobile`) quedaron integrados en `develop` con CI en verde. HU003 está sincronizada en SportApp Platform como `In Progress`/`En curso`, 50 %. ADR-025 añadió inicios y menús por actor; siguen pendientes la migración web desde `/inicio`, el cliente móvil, los E2E y la aceptación. Ninguna de las dos HU suma velocidad ni valor hasta su cierre completo.

Las 40 HU se crearon como issues nuevos y se incorporaron a SportApp Platform. La asignación HU–Sprint vigente al corte está en [Planeación y sprints](02-planeacion-y-sprints#historias-por-sprint): 33 HU están comprometidas y 7 siguen sin asignar. Los estados `Done` del Project 2 del equipo anterior no se copiaron ni se contabilizan como avance actual.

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
    W[Cliente Angular\nIntegrado en develop]
    B[BFF web\nIntegrado en develop]
    U[Usuarios\nIntegrado en develop]
    P[(PostgreSQL y outbox)\nIntegrado en develop]
    E[Pub/Sub emulado\nIntegrado en develop]

    W --> B --> U --> P --> E
```

El registro Angular y su recorrido integrado de cuenta están verificados, pero HU001 no suma velocidad ni valor hasta completar el aprovisionamiento `FREE` de ADR-024, el E2E ampliado y la aceptación del sprint. El estado detallado lo registra `tareas-hu/HU001-registrar-usuario.md`.

## Estado de HU003

```mermaid
flowchart LR
    W[Cliente Angular]
    M[Cliente Android\nNo iniciado]
    BW[BFF web 0.4.0\nRefresh en cookie HttpOnly\nIntegrado en develop]
    BM[BFF móvil\nIntegrado en develop]
    U[Usuarios\nJWT EdDSA y refresh rotativo\nIntegrado en develop]
    P[(PostgreSQL\nrefresh_token y\nlogin_failure_window)]

    W --> BW --> U --> P
    M --> BM --> U
```

El backend cubre los criterios 1 a 5 y la parte de servidor del 6. La web autentica, pero todavía usa `/inicio`; debe implementar los destinos de ADR-025 para deportista, organizador y profesional. Faltan además la integración final del refresh web, el cliente móvil, sus E2E, la aceptación y, para producción, que web y BFF compartan sitio (la cookie usa `SameSite=Strict`). Detalle en `tareas-hu/HU003-iniciar-sesion.md`.

## Avance del MVP

| Grupo de alcance | Situación | Próxima evidencia |
| --- | --- | --- |
| Registro y afiliación inicial | HU001 técnica avanzada; ADR-024 aceptado; consumidor y precarga completa de afiliación pendientes | Migración idempotente del catálogo, `readiness` verificada y registro `athlete` E2E con plan `FREE` y capacidades observables |
| Servicios de terceros | Diseñado | Dos servicios creados, publicados y consultables |
| Plan y calendario | Diseñado | Plan creado y visible en web y móvil |
| Sesión deportiva móvil | Diseñado | Inicio/fin idempotente desde móvil |
| Plan gratuito, intermedio y premium | Matriz ratificada en ADR-024; implementación pendiente | Precarga versionada, autorización backend y estados de interfaz probados |
| Backend y persistencia en nube | Arquitectura documentada | Inventario desplegado, migraciones y smoke |
| Atributos de calidad | Evidencia histórica parcial | Cinco tácticas medidas en ambiente representativo |

El estado oficial resumido se mantiene en [Decisiones, fuentes y alcance](10-decisiones-y-fuentes#alcance-mínimo) y se actualiza con evidencia del Project y de los repositorios.
