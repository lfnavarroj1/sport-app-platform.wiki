# Entrega semana 2

> Estado: **Cerrada documentalmente**. Fecha de corte: 18 de octubre de 2026, hora de Bogotá.

## 1. Identificación de la entrega

| Campo | Valor |
| --- | --- |
| Grupo | Grupo 17 |
| Estudiante y único integrante | Luis Felipe Navarro Julio |
| Periodo | 12 al 18 de octubre de 2026 |
| Sprint que se cierra | Sprint 1 |
| Sprint que se detalla | Sprint 2 |
| Objetivo | Presentar el incremento aceptado, las métricas de cierre y el backlog refinado del Sprint 2 |
| Tablero | [SportApp Platform](https://github.com/users/lfnavarroj1/projects/4) |

## 2. Regla de aceptación y resultado ejecutivo

El responsable del producto ratificó que una HU incluida de forma completa en las releases publicadas de sus componentes se considera funcional y aceptada. Bajo esta regla, Backend v0.2.0 y Frontend web v0.2.0 aceptan cinco HU del Sprint 1 y dos HU de Sprint 2 adelantadas. Una historia multicanal o móvil no se acepta con una release exclusivamente backend/web.

| Resultado | Valor |
| --- | ---: |
| HU aceptadas de Sprint 1 | 5 de 10 |
| PHU aceptados de Sprint 1 | 17 de 27 |
| Valor aceptado de Sprint 1 | 19 de 32 |
| Predictibilidad del Sprint 1 | 62,96 % |
| HU de Sprint 2 aceptadas anticipadamente | 2: HU005 y HU024 |
| PHU aceptados en todo el backlog | 21 de 107 |
| Valor aceptado en todo el backlog | 25 de 107 |

## 3. Trazabilidad de la rúbrica

| Criterio | Puntaje máximo | Estado al corte |
| --- | ---: | --- |
| Commits / pull requests | 10 | Verificado en los cuatro repositorios |
| Flujo de trabajo y versionamiento | 5 | Backend y web publicaron `v0.2.0`; móvil y plataforma aún sin release |
| Ejecución de pruebas | 10 | CI de release backend/web y CI móvil/plataforma en verde |
| Peer review | Opcional | No demostrado; proyecto individual |
| Revisión automática de código | Opcional | Verificada mediante CI, análisis estático, seguridad y cobertura |
| Burndown chart | 5 | Calculado con PHU aceptados |
| Velocity chart | 5 | 17 PHU aceptados en Sprint 1 |
| Value chart | 5 | 19 puntos aceptados en Sprint 1 |
| Release burndown chart | 5 | 86 PHU pendientes de 107 |
| Code coverage chart | 5 | Backend y web con evidencia; móvil sin porcentaje consolidado |
| Retrospectiva | 5 | Registrada con acciones concretas |
| HU detalladas de Sprint 2 | 20 | Nueve HU enlazadas a sus paquetes |
| Tablero del proyecto | 10 | Sincronizado: 43 HU, 55 elementos y siete HU aceptadas |
| Video con funcionalidad | 15 | Pendiente de publicar |

> La rúbrica declara 30 puntos para el cierre del sprint, aunque los cinco gráficos enumerados suman 25. Se conserva la diferencia para validación docente.

## 4. Evidencias de avance DevOps — 25 puntos

### 4.1 Commits y pull requests — 10 puntos

| Repositorio | Evidencia principal del periodo | Resultado |
| --- | --- | --- |
| Backend | PR de HU010 #9, HU011 #12/#26, HU020 #19, HU021 #14, HU024 #28, cierre HU001 #24 y [release PR #34](https://github.com/lfnavarroj1/sport-app-backend/pull/34) | Integrados; [Backend v0.2.0](https://github.com/lfnavarroj1/sport-app-backend/releases/tag/v0.2.0) publicada |
| Frontend web | PR HU005 #13/#18, HU010 #14/#19, HU011 #20, HU001 #16/#17/#24, HU004 #15, HU024 #21 y [release PR #28](https://github.com/lfnavarroj1/sport-app-frontend/pull/28) | Integrados; [Frontend web v0.2.0](https://github.com/lfnavarroj1/sport-app-frontend/releases/tag/v0.2.0) publicada |
| Aplicación móvil | PR HU003 #3, HU032 #8/#14, HU035 #9, HU004 #13 y [HU034 #15](https://github.com/lfnavarroj1/sport-app-movil/pull/15) | Integrados en `develop`; sin release móvil |
| Plataforma | [PR #45](https://github.com/lfnavarroj1/sport-app-platform/pull/45), [#46](https://github.com/lfnavarroj1/sport-app-platform/pull/46) y [#47](https://github.com/lfnavarroj1/sport-app-platform/pull/47) | Integrados en `main`; sin release de plataforma |

#### Evidencia visual por repositorio

![Figura 1. Ejecuciones de integración continua y preparación del release de la aplicación móvil](assets/entregas/semana-02/fig1.png)

*Figura 1. Aplicación móvil: ejecuciones de `ci-mobile` y `release-mobile`, incluidas las integraciones de HU032, HU034 y el versionamiento del APK mediante el PR #16.*

![Figura 2. Ejecuciones de integración continua y release del backend](assets/entregas/semana-02/fig2.png)

*Figura 2. Backend: validaciones exitosas de integración y del release `v0.2.0`, incluida la promoción a `main` mediante el PR #34.*

![Figura 3. Ejecuciones de integración continua y release del frontend web](assets/entregas/semana-02/fig3.png)

*Figura 3. Frontend web: publicación de `v0.2.0` mediante el PR #28. La evidencia también muestra una ejecución fallida de `v0.1.2` y sus ejecuciones posteriores exitosas, comprobando que la canalización detecta errores antes de aceptar una versión.*

### 4.2 Flujo de trabajo y estrategia de versionamiento — 5 puntos

Se demostró el recorrido `feature/*` → `develop` → PR de release a `main` → tag SemVer en backend y frontend. Las releases `v0.1.0`, `v0.1.1` y `v0.2.0` se publicaron el 18 de octubre, hora de Bogotá. La validación de `v0.2.0` terminó en verde en ambos componentes:

- [Backend release-validation 39188313140](https://github.com/lfnavarroj1/sport-app-backend/actions/runs/39188313140): calidad, secretos, cuatro suites, cobertura, ocho imágenes y evidencia.
- [Frontend release-web 39188316135](https://github.com/lfnavarroj1/sport-app-frontend/actions/runs/39188316135): checks, cobertura, Playwright, contenedor y evidencia.

La release coordinada de plataforma y la release móvil siguen pendientes. Por eso las historias exclusivamente móviles o multicanal no se cierran todavía.

![Figura 4. Flujo de trabajo y estrategia de versionamiento por repositorio](assets/entregas/semana-02/flujo-trabajo-versionamiento-repositorios.svg)

*Figura 4. Flujo aplicado hasta la semana 2. Backend y frontend web completaron la promoción `develop` → `main` y publicaron `v0.2.0`; móvil dispone de CI y flujo de release, pero aún debe publicar su artefacto versionado; plataforma integra actualmente por PR a `main` y conserva pendiente la release coordinada de la solución.*

### 4.3 Ejecución de pruebas — 10 puntos

Esta entrega no ejecutó pruebas desde el repositorio documental; consolida resultados registrados por CI y por los paquetes de HU.

| Componente | Evidencia | Resultado |
| --- | --- | --- |
| Backend | Release `v0.2.0`, ejecución 39188313140 | Todos los jobs en verde; último conteo documentado: 1125 pruebas y 96 % combinado |
| Frontend web | Release `v0.2.0`, ejecución 39188316135 | Checks, Jasmine, cobertura, Playwright y contenedor en verde; último conteo: 802 pruebas, 97,97 % sentencias y 93,06 % ramas |
| Móvil | [CI 39125697248](https://github.com/lfnavarroj1/sport-app-movil/actions/runs/39125697248) | Calidad, unidad/contrato, instrumentadas y APK en verde; porcentaje JaCoCo no consolidado en la documentación |
| Plataforma | [validate-platform 39142897156](https://github.com/lfnavarroj1/sport-app-platform/actions/runs/39142897156) | Validación en verde; no demuestra aplicación de producción |

### 4.4 Evidencias opcionales

- **Peer review:** no se reclama; el proyecto tiene un solo integrante y no hay aprobación independiente registrada.
- **Revisión automática:** backend usa Ruff, mypy, Bandit, pip-audit y Gitleaks; web usa formato, lint, tipos, auditoría, pruebas y cobertura; móvil usa lint, Gitleaks y pruebas; plataforma valida sus políticas e infraestructura.

## 5. Evidencias de cierre del sprint

### 5.1 Estado de las HU del Sprint 1

| HU | PHU | Valor | Estado al cierre | Motivo |
| --- | ---: | ---: | --- | --- |
| HU001 | 5 | 5 | **Aceptada** | Alcance web completo en releases y soporte de plataforma integrado |
| HU003 | 2 | 5 | Abierta | Sin release móvil y el BFF móvil aún debe rechazar actores no deportistas sin credenciales |
| HU010 | 5 | 5 | **Aceptada** | Backend, web y plataforma incluidos |
| HU011 | 2 | 2 | **Aceptada** | Historial y selección directa incluidos |
| HU020 | 2 | 3 | **Aceptada** | Disponibilidad incluida en backend y web |
| HU021 | 3 | 4 | **Aceptada** | Creación de evento incluida en backend y web |
| HU023 | 2 | 3 | Backlog | Sin implementación encontrada |
| HU032 | 2 | 3 | Abierta | Backend y móvil integrados, pero sin release móvil |
| HU034 | 2 | 1 | Abierta | Backend y móvil integrados, pero sin release móvil; HA014 completa pendiente |
| HU035 | 2 | 1 | Abierta | Backend y móvil integrados, HU024 resuelta, pero sin release móvil |
| **Total** | **27** | **32** | **17 PHU y 19 valor aceptados** | **10 PHU trasladados** |

### 5.2 Burndown chart — 5 puntos

El burndown usa trabajo restante según la definición de terminado: una HU descuenta todos sus PHU cuando queda aceptada.

| Corte | Esperado restante | Real restante | Desviación |
| --- | ---: | ---: | ---: |
| Inicio | 27 | 27 | 0 |
| Fin semana 1 | 13,5 | 27 | +13,5 |
| Fin semana 2 | 0 | 10 | +10 |

![Burndown de desarrollo del Sprint 1 al cierre de la semana 2](assets/entregas/semana-02/burndown-desarrollo-sprint1.svg)

*Figura. La curva azul conserva la trayectoria esperada `27 → 13,5 → 0`; la curva roja registra el saldo real `27 → 27 → 10`. El sprint cierra con 10 PHU de arrastre.*

Resultado: el sprint cierra con **10 PHU de arrastre**.

### 5.3 Velocity chart — 5 puntos

| Métrica | PHU |
| --- | ---: |
| Comprometidos | 27 |
| Aceptados | 17 |
| No aceptados | 10 |

### Desarrollo — compromiso del Sprint 1

![Velocity de desarrollo del Sprint 1 al cierre de la semana 2](assets/entregas/semana-02/velocity-desarrollo-sprint1.svg)

*Figura. La trayectoria real reconoce las HU al quedar aceptadas: 0 PHU al primer corte y 17 PHU al cierre, frente a 27 PHU comprometidos.*

### Producción — avance del proyecto

![Velocity de producción del proyecto al cierre de la semana 2](assets/entregas/semana-02/velocity-produccion-proyecto.svg)

*Figura. La producción acumulada alcanza 21 PHU: 17 del Sprint 1 y 4 aceptados anticipadamente del Sprint 2. La referencia al cierre del primer sprint era 27 PHU.*

La velocidad oficial del primer sprint es **17 PHU**. No hay un sprint anterior comparable.

### 5.4 Value chart — 5 puntos

| Métrica de Sprint 1 | Puntos de valor |
| --- | ---: |
| Planificados | 32 |
| Aceptados | 19 |
| Pendientes | 13 |

### Desarrollo — valor del Sprint 1

![Value chart de desarrollo del Sprint 1 al cierre de la semana 2](assets/entregas/semana-02/value-desarrollo-sprint1.svg)

*Figura. El Sprint 1 acepta 19 de los 32 puntos de valor comprometidos; quedan 13 puntos asociados a HU no aceptadas.*

### Producción — valor del proyecto

![Value chart de producción del proyecto al cierre de la semana 2](assets/entregas/semana-02/value-produccion-proyecto.svg)

*Figura. El valor aceptado acumulado llega a 25 puntos al incluir los 6 puntos anticipados de HU005 y HU024; la referencia al cierre del Sprint 1 era 32.*

HU005 y HU024 aportan otros **6 puntos aceptados de Sprint 2 de forma anticipada**; no se suman al valor ni a la velocidad del Sprint 1.

### 5.5 Release burndown chart — 5 puntos

El catálogo pasó de 100 a 107 PHU al incorporar HU041–HU043. Las siete HU aceptadas suman 21 PHU: 17 de Sprint 1 y 4 de Sprint 2 adelantadas.

| Hito | Alcance vigente | PHU aceptados acumulados | PHU restantes |
| --- | ---: | ---: | ---: |
| Línea base inicial | 100 | 0 | 100 |
| Cambio de alcance | 107 | 0 | 107 |
| Cierre Sprint 1 | 107 | 21 | 86 |
| Meta esperada tras Sprint 1 | 107 | 27 | 80 |

![Release burndown del proyecto al cierre de la semana 2](assets/entregas/semana-02/burndown-produccion-proyecto.svg)

*Figura. Con el alcance vigente de 107 PHU, el saldo real es 86 y el esperado era 80. El cambio desde la línea base de 100 PHU queda registrado en la tabla anterior y no se oculta en la serie.*

La release queda **6 PHU por encima** del saldo esperado, aunque adelantó 4 PHU asignados al Sprint 2.

### 5.6 Code coverage chart — 5 puntos

No se mezclan métricas incompatibles: backend publica una cobertura combinada; web separa sentencias y ramas; móvil todavía no tiene porcentaje consolidado en esta documentación.

![Cobertura de código al cierre de la semana 2](assets/entregas/semana-02/code-coverage-cierre.svg)

*Figura. Backend reporta 96 % combinado; web, 97,97 % de sentencias y 93,06 % de ramas. La cobertura móvil consolidada permanece `N/D` y no se representa como cero.*

## 6. Retrospectiva — 5 puntos

| Aspecto | Resultado |
| --- | --- |
| Qué salió bien | Se completó el flujo de release de backend y web; la CI de release quedó verde; cinco HU del sprint fueron aceptadas y dos de Sprint 2 se adelantaron |
| Qué no salió bien | El tablero no siguió el ritmo del código; no se publicó release móvil ni de plataforma; HU023 no inició; varias HU móviles quedaron integradas pero no liberadas |
| Qué aprendimos | Un PR integrado no basta para medir velocidad, pero una release completa ratificada por el responsable sí puede cerrar la HU; los estados deben actualizarse en el mismo flujo de release |
| Qué cambiaremos | Actualizar el Project en el mismo cierre de cada release, crear la release móvil y preparar la release coordinada de plataforma antes de iniciar más HU |
| Acción | Project sincronizado con las siete aceptaciones y HU041–HU043; siguiente acción: liberar móvil; responsable: Luis Felipe Navarro Julio |

## 7. Historias de usuario detalladas del Sprint 2 — 20 puntos

| HU | Título | Canal | PHU | Estado de entrada | Paquete |
| --- | --- | --- | ---: | --- | --- |
| HU005 | Registrar datos demográficos y fisiológicos | Web | 2 | **Aceptada anticipadamente** | [HU005](../../arquitectura/guias-desarrollo/tareas-hu/HU005-registrar-datos-demograficos-fisiologicos.md) |
| HU006 | Registrar hábitos deportivos | Web | 2 | Preparada | [HU006](../../arquitectura/guias-desarrollo/tareas-hu/HU006-registrar-habitos-deportivos.md) |
| HU014 | Crear plan de alimentación | Web | 3 | Preparada | [HU014](../../arquitectura/guias-desarrollo/tareas-hu/HU014-crear-plan-alimentacion.md) |
| HU015 | Crear servicio | Web | 3 | Backend liberado; web pendiente | [HU015](../../arquitectura/guias-desarrollo/tareas-hu/HU015-crear-servicio.md) |
| HU016 | Seleccionar o cambiar plan | Web | 2 | Preparada | [HU016](../../arquitectura/guias-desarrollo/tareas-hu/HU016-seleccionar-plan-afiliacion.md) |
| HU019 | Publicar servicios | Web | 2 | Backend liberado; web pendiente | [HU019](../../arquitectura/guias-desarrollo/tareas-hu/HU019-publicar-servicios.md) |
| HU024 | Publicar evento | Web | 2 | **Aceptada anticipadamente** | [HU024](../../arquitectura/guias-desarrollo/tareas-hu/HU024-publicar-eventos-deportivos.md) |
| HU028 | Sugerir planes de entrenamiento | Web y móvil | 2 | Preparada | [HU028](../../arquitectura/guias-desarrollo/tareas-hu/HU028-sugerir-planes-entrenamiento.md) |
| HU033 | Ver tablero de entrenamientos | Móvil | 2 | Preparada | [HU033](../../arquitectura/guias-desarrollo/tareas-hu/HU033-ver-tablero-entrenamientos.md) |
| **Total** | **9 HU** | — | **20** | **4 PHU ya aceptados; 16 por ejecutar** | — |

## 8. Tablero del proyecto — 10 puntos

El [Project 4](https://github.com/users/lfnavarroj1/projects/4) quedó sincronizado con **55 elementos y 43 HU**. Registra:

- `Aceptada`/`Done`, 100 % y fecha 2026-10-18: HU001, HU005, HU010, HU011, HU020, HU021 y HU024.
- abiertas de Sprint 1: HU003, HU023, HU032, HU034 y HU035.
- HU041 en `En curso`/50 %, con backend publicado y móvil pendiente.
- HU042 y HU043 en `Backlog`/0 %.

La descripción y la portada del Project también reflejan 43 HU, 107 PHU, 107 puntos de valor y las siete aceptaciones.

## 9. Video con evidencias y funcionalidad — 15 puntos

El video continúa pendiente de publicación. Debe demostrar registro, plan de entrenamiento, historial, disponibilidad, creación y publicación de eventos, además de las releases y los gráficos de cierre.

| Evidencia | Estado |
| --- | --- |
| Guion | Pendiente |
| Grabación funcional | Pendiente |
| Enlace público o con permisos para el evaluador | Pendiente |

## 10. Lista de verificación

- [x] PR y releases enlazados.
- [x] Resultados de CI y pruebas identificados.
- [x] Burndown, velocidad, valor, release burndown y cobertura actualizados.
- [x] Retrospectiva registrada.
- [x] Nueve HU del Sprint 2 enlazadas a sus paquetes detallados.
- [x] GitHub Project sincronizado con las siete HU aceptadas y HU041–HU043.
- [ ] Release móvil publicada.
- [ ] Release coordinada de plataforma publicada.
- [ ] Video funcional publicado.
- [ ] Diferencia de puntaje de la rúbrica confirmada con el docente.

> La entrega de la semana 1 y sus activos permanecen inmutables; solo se usaron como referencia de estructura y lectura de métricas.
