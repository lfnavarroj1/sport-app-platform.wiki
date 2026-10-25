# Avance de historias y MVP

> Corte verificado: **25 de octubre de 2026**. Una HU se considera finalizada cuando todos sus componentes aplicables están integrados en `develop`; la publicación en releases se informa por separado.

## Resumen de Sprint 1 y Sprint 2

| Sprint | HU seleccionadas | HU finalizadas | PHU finalizados | Valor entregado | HU publicadas en release |
| --- | ---: | ---: | ---: | ---: | ---: |
| Sprint 1 | 10 | 10 | 27 de 27 | 32 de 32 | 5 |
| Sprint 2 | 9 | 9 | 20 de 20 | 29 de 29 | 2 |
| **Total** | **19** | **19** | **47 de 47** | **61 de 61** | **7** |

Las 19 HU seleccionadas de los dos primeros sprints tienen sus componentes aplicables integrados en `develop`. No existen pull requests abiertos en backend, frontend web, móvil ni plataforma. Por la regla de cierre adoptada, este resultado constituye la **finalización de Sprint 1 y Sprint 2** y sí se reconoce en la velocidad y el valor entregado.

## Historias incluidas en releases publicadas

| HU | Sprint | Resultado funcional | PHU | Valor | Evidencia de cierre |
| --- | --- | --- | ---: | ---: | --- |
| HU001 | Sprint 1 | Registrar usuario | 5 | 5 | Backend y web en `v0.2.0`; soporte de plataforma integrado |
| HU010 | Sprint 1 | Crear plan de entrenamiento | 5 | 5 | Backend y web en `v0.2.0`; soporte de plataforma integrado |
| HU011 | Sprint 1 | Ver historial de entrenamiento | 2 | 2 | Backend y web en `v0.2.0` |
| HU020 | Sprint 1 | Visualizar disponibilidad | 2 | 3 | Backend y web en `v0.2.0` |
| HU021 | Sprint 1 | Crear evento masivo | 3 | 4 | Backend y web en `v0.2.0` |
| HU005 | Sprint 2 | Registrar datos demográficos y fisiológicos | 2 | 3 | Incluida anticipadamente en backend y web `v0.2.0` |
| HU024 | Sprint 2 | Publicar evento | 2 | 3 | Incluida anticipadamente en backend y web `v0.2.0` |
| **Total** | — | **7 HU** | **21** | **25** | — |

## Historias finalizadas pendientes de publicación

### Sprint 1

| HU | Historia | Finalización verificada | Publicación pendiente |
| --- | --- | --- | --- |
| HU003 | Iniciar sesión | Backend, web y móvil integrados en `develop` | Publicar release móvil y registrar la combinación entregada |
| HU023 | Consultar calendario de eventos | Backend y web integrados en `develop` | Publicar nueva release backend/web |
| HU032 | Iniciar o finalizar entrenamiento | Backend y móvil integrados en `develop` | Publicar release móvil |
| HU034 | Calcular FTP y VO₂max | Backend y móvil integrados en `develop` | Publicar release móvil y conservar la evidencia funcional requerida |
| HU035 | Ver calendario deportivo | Backend y móvil integrados en `develop` | Publicar release móvil |

### Sprint 2

| HU | Historia | Finalización verificada | Publicación pendiente |
| --- | --- | --- | --- |
| HU006 | Registrar hábitos deportivos | Backend y web integrados en `develop` | Publicar nueva release backend/web |
| HU014 | Crear plan de alimentación | Backend y web integrados en `develop` | Publicar nueva release backend/web |
| HU015 | Crear servicio | Backend y web integrados en `develop` | Publicar nueva release backend/web |
| HU016 | Seleccionar o cambiar plan de afiliación | Backend y web integrados en `develop` | Publicar nueva release backend/web |
| HU019 | Publicar servicios | Backend y web integrados en `develop` | Publicar nueva release backend/web |
| HU028 | Sugerir planes de entrenamiento | Backend, web y móvil integrados en `develop` | Publicar releases compatibles de los tres componentes |
| HU033 | Ver tablero de entrenamientos | Backend y móvil integrados en `develop` | Publicar release móvil |

La selección completa con PHU, valor y canal está en [Planeación y sprints](02-planeacion-y-sprints#historias-de-usuario-seleccionadas).

## Estado del MVP

| Capacidad | Estado al corte |
| --- | --- |
| Registro, políticas y plan inicial | Finalizada y publicada mediante HU001 |
| Perfil demográfico y fisiológico | Finalizada y publicada mediante HU005 |
| Hábitos deportivos | Finalizada mediante HU006; pendiente de publicación |
| Plan e historial de entrenamiento | Finalizados mediante HU010 y HU011 |
| Sesiones, métricas y tablero móvil | Finalizados mediante HU032, HU034 y HU033; pendientes de publicación móvil |
| Servicios complementarios | Finalizados mediante HU020, HU015 y HU019; parte del alcance está pendiente de publicación |
| Eventos masivos | Finalizados mediante HU021, HU024 y HU023; parte del alcance está pendiente de publicación |
| Sugerencias de entrenamiento | Finalizadas mediante HU028 en backend, web y móvil; pendientes de publicación coordinada |
| Producción en GCP | No se atribuye a las HU sin evidencia de una nueva release coordinada |
| Release integrada de plataforma | Pendiente |

## Regla de lectura del avance

- **Finalizada:** todos los componentes aplicables están integrados en `develop`.
- **Sprint finalizado:** todas las HU seleccionadas del sprint están finalizadas.
- **Publicada:** la HU está incluida en las releases publicadas de sus componentes aplicables.
- Los PHU y el valor se reconocen al finalizar la HU; la publicación se conserva como una dimensión de trazabilidad independiente.
