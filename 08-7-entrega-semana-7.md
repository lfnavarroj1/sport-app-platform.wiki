# Entrega semana 7 — entrega 3 de 3 del Sprint 3

> Estado: **Entrega de cierre del Sprint 3**. Fecha de corte: 22 de noviembre de 2026, hora de Bogotá.

## Resumen

| Campo | Valor |
| --- | --- |
| Grupo | Grupo 17 |
| Estudiante y único integrante | Luis Felipe Navarro Julio |
| Periodo | 16 al 22 de noviembre de 2026 |
| Sprint o fase | **Sprint 3 — entrega 3 de 3 (cierre)** |
| Objetivo | Cerrar el Sprint 3: completar HU031 (integración con Strava) con su cliente móvil y la plataforma, publicar backend `v0.5.0`, móvil `v0.3.0` y plataforma `v0.5.0`, y actualizar gráficas, tablero y evidencias |
| Repositorio integrador | [`sport-app-platform`](https://github.com/lfnavarroj1/sport-app-platform) |
| Tablero | [SportApp Platform — Project 4](https://github.com/users/lfnavarroj1/projects/4) |

Esta entrega corresponde a la **tercera y última entrega del Sprint 3** y representa su cierre. Entre el 16 y el 22 de noviembre de 2026 (hora de Bogotá) se integró y publicó:

- [#39](https://github.com/lfnavarroj1/sport-app-movil/pull/39) y [#40](https://github.com/lfnavarroj1/sport-app-movil/pull/40) (móvil): completan el cliente de **HU031** (Strava) y rotulan el botón «Conectar con Strava»;
- [#65](https://github.com/lfnavarroj1/sport-app-platform/pull/65) (plataforma): integra la base `terceros`, la mensajería, el despliegue y la guía de prueba de HU031;
- [#74](https://github.com/lfnavarroj1/sport-app-backend/pull/74), [#41](https://github.com/lfnavarroj1/sport-app-movil/pull/41) y [#76](https://github.com/lfnavarroj1/sport-app-platform/pull/76): publican las releases backend `v0.5.0`, móvil `v0.3.0` y plataforma `v0.5.0`;
- [#66](https://github.com/lfnavarroj1/sport-app-platform/pull/66): menú único `sportapp.ps1` para desplegar en local y GCP y lanzar releases.

Con **HU031 finalizada**, el Sprint 3 queda en **34 de 34 PHU y 26 de 26 puntos de valor**, y el proyecto completo en 107 de 107 PHU. Frontend web no registra PR nuevos en el periodo: conserva `v0.3.0`. Los pendientes que no cambian el conteo se declaran en 1.2.

## Matriz de cobertura de la rúbrica — 100 puntos

| Criterio | Puntos | Sección | Estado |
| --- | ---: | --- | --- |
| Parametrización de integración continua / despliegue continuo | 10 | 1.1 | Incluido |
| Sprint Backlog y asignación por integrante | 10 | 1.2 | Incluido |
| Commits / pull request | 15 | 1.3 | Incluido |
| Flujo de trabajo y estrategia de versionamiento | 10 | 1.4 | Incluido |
| Ejecución de pruebas | 10 | 1.5 | Incluido |
| Peer review | Opcional | 1.6 | No reclamado |
| Revisión automática de código | Opcional | 1.7 | Incluido |
| Burndown chart | 5 | 2.1 | Incluido |
| Velocity chart | 5 | 2.2 | Incluido |
| Value chart | 5 | 2.3 | Incluido |
| Tablero del proyecto | 15 | 4 | Incluido |
| Video con evidencias | 15 | 5 | Pendiente de enlazar al publicar |
| **Total obligatorio** | **100** |  | **Todos los criterios incluidos** |

## 1. Configuración del ambiente de trabajo DevOps — 55 puntos

### 1.1 Parametrización de integración continua / despliegue continuo — 10 puntos

Los repositorios mantienen canalizaciones independientes. La parametrización separa validación, pruebas, seguridad, construcción, publicación y despliegue para que cada componente conserve su propio ciclo.

| Repositorio | Integración continua | Entrega o despliegue continuo | Línea base verificable |
| --- | --- | --- | --- |
| Backend | Ruff, mypy, Bandit, pip-audit, Gitleaks, pruebas y cobertura | Ocho imágenes, SemVer y Google Cloud Deploy | [CI `v0.5.0`](https://github.com/lfnavarroj1/sport-app-backend/actions/runs/45080477421) |
| Frontend web | Formato, lint, tipos, auditoría, unidad, cobertura y Playwright | Contenedor, artefactos, tag y release | [CI `v0.3.0`](https://github.com/lfnavarroj1/sport-app-frontend/actions/runs/41298668329) |
| Aplicación móvil | Lint, secretos, unidad, instrumentación y JaCoCo | APK, artefactos, tag y release | [CI `v0.3.0`](https://github.com/lfnavarroj1/sport-app-movil/actions/runs/45087089348) |
| Plataforma | Markdown, YAML, JSON, scripts y Terraform | Release coordinada y validación de infraestructura | [CI `v0.5.0`](https://github.com/lfnavarroj1/sport-app-platform/actions/runs/45100715376) |

| Recorrido | Lanzador | Resultado verificado |
| --- | --- | --- |
| Cloud | `scripts/sportapp-release.ps1` (opción *Backend y frontend*) | Backend `v0.5.0` publicado; frontend web `v0.3.0` sin cambios |
| Móvil | `scripts/sportapp-release.ps1` (opción *Solo aplicación móvil*) | Aplicación móvil `v0.3.0` publicada |
| Plataforma | `scripts/sportapp-release.ps1` (opción *Plataforma*) | SportApp `v0.5.0` publicada como versión coordinada |
| Menú único | `scripts/sportapp.ps1` | Opción 2: releases en secuencia con una confirmación por etapa; delega en `sportapp-release.ps1` |

![Flujo de trabajo y estrategia de versionamiento](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-07/flujo-trabajo-versionamiento-repositorios-semana-7.svg?v=2)

*Figura 1. Flujo de trabajo y versionamiento al cierre del Sprint 3: backend `v0.5.0`, frontend web `v0.3.0`, móvil `v0.3.0` y plataforma `v0.5.0`. Las releases se publican con un solo script con menú, en el orden backend y frontend, móvil, revisión del sprint y plataforma.*

![Estrategia de releases de SportApp](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-07/estrategia-release-semana-7.svg?v=2)

*Figura 2. Orden de publicación de las releases al cerrar el Sprint 3: backend y frontend, móvil, PR de submódulos, revisión del sprint, plataforma y despliegue. Todas salen de `sportapp-release.ps1`; son independientes y trazables.*

### 1.2 Sprint Backlog y asignación por integrante — 10 puntos

El **Sprint 3** comprometió 14 historias, **34 PHU y 26 puntos de valor**. Al ser un proyecto de un único integrante, Luis Felipe Navarro Julio asume producto, desarrollo, pruebas, DevOps y documentación; el canal permite distinguir la asignación técnica.

| HU | Historia | Canal | PHU | Valor | Estado verificado al cierre de S7 | Responsable |
| --- | --- | --- | ---: | ---: | --- | --- |
| HU004 | Cerrar sesión | Web y móvil | 2 | 1 | Finalizada | Luis Felipe Navarro Julio |
| HU009 | Registrar hábitos alimenticios | Web | 2 | 2 | Finalizada | Luis Felipe Navarro Julio |
| HU017 | Asociar servicios médicos deportivos | Web | 2 | 3 | Finalizada | Luis Felipe Navarro Julio |
| HU018 | Integrar servicios y eventos en calendario | Web | 3 | 3 | Finalizada | Luis Felipe Navarro Julio |
| HU022 | Consultar inscritos | Web | 2 | 2 | Finalizada | Luis Felipe Navarro Julio |
| HU025 | Asignar tarifa | Web | 2 | 2 | Finalizada | Luis Felipe Navarro Julio |
| HU026 | Sugerir rutas | Web y móvil | 2 | 2 | Finalizada | Luis Felipe Navarro Julio |
| HU027 | Sugerir eventos | Móvil | 2 | 2 | Finalizada | Luis Felipe Navarro Julio |
| HU029 | Sugerir servicios de acompañamiento | Móvil | 2 | 2 | Finalizada | Luis Felipe Navarro Julio |
| HU031 | Integrar SportApp con Strava | Móvil | 3 | 3 | Finalizada: backend [#72](https://github.com/lfnavarroj1/sport-app-backend/pull/72) y móvil [#39](https://github.com/lfnavarroj1/sport-app-movil/pull/39), más el ajuste del botón [#40](https://github.com/lfnavarroj1/sport-app-movil/pull/40) | Luis Felipe Navarro Julio |
| HU036 | Monitorear una práctica en tiempo real | Móvil | 3 | 1 | Finalizada: backend [#54](https://github.com/lfnavarroj1/sport-app-backend/pull/54) y móvil [#38](https://github.com/lfnavarroj1/sport-app-movil/pull/38) | Luis Felipe Navarro Julio |
| HU037 | Conectar dispositivos de medición | Móvil | 5 | 1 | Finalizada | Luis Felipe Navarro Julio |
| HU038 | Notificar alimentos y bebidas | Móvil | 2 | 1 | Finalizada | Luis Felipe Navarro Julio |
| HU039 | Notificación múltiple de eventos | Móvil | 2 | 1 | Finalizada | Luis Felipe Navarro Julio |
| **Total Sprint 3** | **14 historias** |  | **34** | **26** | **14 finalizadas** | **Luis Felipe Navarro Julio** |

Una HU solo se considera finalizada cuando todos sus componentes aplicables están integrados en `develop` y existe evidencia de sus criterios de aceptación. Un PR abierto o un componente parcial no finalizan la HU. Al cierre de la semana 7 las 14 historias del Sprint 3 cumplen esta regla.

#### Cierre de las historias y evidencias complementarias

**HU031 — finalizada.** Cumple la regla de cierre: el backend [#72](https://github.com/lfnavarroj1/sport-app-backend/pull/72) (merge `e046220`, 15 de noviembre) y el cliente móvil [#39](https://github.com/lfnavarroj1/sport-app-movil/pull/39) (merge `ca49796`, 16 de noviembre, 40 archivos) están integrados en `develop`. El PR [#40](https://github.com/lfnavarroj1/sport-app-movil/pull/40), fusionado el 21 de noviembre, rotuló el botón como «Conectar con Strava». Con ella, el Sprint 3 cierra en **34 de 34 PHU y 26 de 26 puntos de valor**.

**HU036 — finalizada** desde la semana 6 (backend [#54](https://github.com/lfnavarroj1/sport-app-backend/pull/54) y móvil [#38](https://github.com/lfnavarroj1/sport-app-movil/pull/38)).

Las siguientes evidencias complementarias no cambian el conteo de PHU ni de valor, pero no se declaran cumplidas sin comprobación:

| Evidencia complementaria | Qué se requiere | Responsable |
| --- | --- | --- |
| E2E de HU036 contra el BFF real | Composición local `sportapp-local`, cuentas sintéticas INTERMEDIATE y FREE, y `Hu036IntegratedE2eTest` | Agente móvil, con el ambiente local activo |
| Prueba de HU036 con monitor BLE físico (R-20) | Sesión real con un monitor de frecuencia cardiaca y captura de la alerta de riesgo | Luis Felipe Navarro Julio |
| `T-HU031-PLAT` | Integrada en `develop` ([#65](https://github.com/lfnavarroj1/sport-app-platform/pull/65), 21 de noviembre): base `terceros`, mensajería, despliegue y guía de prueba. Falta validarla con la aplicación registrada en Strava y los secretos reales | Plataforma y Luis Felipe Navarro Julio |
| Registro de la aplicación OAuth en Strava y E2E real de HU031 | Vincular, sincronizar y ver la actividad con `source = STRAVA` en el historial | Luis Felipe Navarro Julio |
| Corrida real de EXP-002 y carga Locust HA012 | Ejecución sobre la plataforma de HU031 | Backend o responsable |
| Ratificación de las nueve decisiones de contrato del PR [#72](https://github.com/lfnavarroj1/sport-app-backend/pull/72) (ver 3.8.13) | Revisión del responsable | Luis Felipe Navarro Julio |

Hasta completar el registro en Strava y la plataforma, la integración se valida con el simulador y no con datos reales de atletas.

### 1.3 Commits / pull request — 15 puntos

#### Actividad de la semana 7

Durante el periodo del **16 al 22 de noviembre de 2026** se integraron los siguientes PR (fechas en hora de Bogotá). En backend el responsable revisa y fusiona manualmente cada PR; en móvil y plataforma el PR se integra con todos los checks en verde.

| Cambio | Repositorio | Rama | PR | Resultado verificado |
| --- | --- | --- | --- | --- |
| HU031 — integración con Strava (cliente) | Móvil | `feature/HU031-integrar-strava` | [#39](https://github.com/lfnavarroj1/sport-app-movil/pull/39) | Fusionado el 16 de nov. (`ca49796`); [CI en `develop`](https://github.com/lfnavarroj1/sport-app-movil/actions/runs/43865620259) en verde |
| HU031 — botón «Conectar con Strava» | Móvil | `feature/HU031-boton-conectar-strava` | [#40](https://github.com/lfnavarroj1/sport-app-movil/pull/40) | Fusionado el 21 de nov. (`8e0ce3b`); [CI del PR](https://github.com/lfnavarroj1/sport-app-movil/actions/runs/44910750248) en verde |
| HU031 — integración con Strava (plataforma) | Plataforma | `feature/HU031-plat-integracion-strava` | [#65](https://github.com/lfnavarroj1/sport-app-platform/pull/65) | Fusionado el 21 de nov. (`e494cef`) |
| Menú único de despliegue y releases | Plataforma | `chore/menu-unificado-platform` | [#66](https://github.com/lfnavarroj1/sport-app-platform/pull/66) | Fusionado el 21 de nov. (`0b20ebb`) |
| Release backend `v0.5.0` | Backend | `develop` → `main` | [#74](https://github.com/lfnavarroj1/sport-app-backend/pull/74) | Fusionado el 22 de nov. (`f8b919b`); [release-validation](https://github.com/lfnavarroj1/sport-app-backend/actions/runs/45080477421) en verde; publicada |
| Release móvil `v0.3.0` | Móvil | `develop` → `main` | [#41](https://github.com/lfnavarroj1/sport-app-movil/pull/41) | Fusionado el 22 de nov. (`b5b0590`); [release-mobile](https://github.com/lfnavarroj1/sport-app-movil/actions/runs/45087089348) en verde; publicada |
| Releases de plataforma `v0.2.0` a `v0.5.0` | Plataforma | `release/v0.2.0` … `release/v0.5.0` → `main` | [#67](https://github.com/lfnavarroj1/sport-app-platform/pull/67), [#69](https://github.com/lfnavarroj1/sport-app-platform/pull/69), [#71](https://github.com/lfnavarroj1/sport-app-platform/pull/71), [#76](https://github.com/lfnavarroj1/sport-app-platform/pull/76) | Fusionados el 22 de nov.; `v0.5.0` fija backend `v0.5.0`, frontend `v0.3.0` y móvil `v0.3.0` ([validate-platform](https://github.com/lfnavarroj1/sport-app-platform/actions/runs/45100715376) en verde) |
| Retorno a `develop` y apertura de ciclo | Plataforma | `chore/abrir-v0.3.0` … `chore/abrir-v0.6.0` | [#68](https://github.com/lfnavarroj1/sport-app-platform/pull/68), [#70](https://github.com/lfnavarroj1/sport-app-platform/pull/70), [#72](https://github.com/lfnavarroj1/sport-app-platform/pull/72), [#77](https://github.com/lfnavarroj1/sport-app-platform/pull/77) | Fusionados el 22 de nov. |
| Ajustes de despliegue y scripts | Plataforma | `fix/…`, `hotfix/…`, `chore/componentes-…` | [#73](https://github.com/lfnavarroj1/sport-app-platform/pull/73), [#74](https://github.com/lfnavarroj1/sport-app-platform/pull/74), [#75](https://github.com/lfnavarroj1/sport-app-platform/pull/75), [#78](https://github.com/lfnavarroj1/sport-app-platform/pull/78) | Fusionados el 22 de nov.: `THIRD_PARTY_MANAGEMENT_BASE_URL` en `bff-mobile`, secretos y asistente de Strava para GCP, componentes fijados y reinicio de Terceros |

Frontend web no registra PR en el periodo.

#### Línea base acumulada del Sprint 3

La tabla siguiente conserva los cambios integrados que forman la línea base técnica del Sprint 3. Se incluye como trazabilidad acumulada y no como actividad nueva de la semana 7.

| Cambio | Repositorio | Rama o recorrido | PR | Resultado verificado |
| --- | --- | --- | --- | --- |
| Seguridad de dependencias | Backend | `fix/security-bump-dnspython-pyasn1` | [#70](https://github.com/lfnavarroj1/sport-app-backend/pull/70) | Fusionado; checks aprobados |
| Release backend `v0.4.0` | Backend | `develop` → `main` | [#71](https://github.com/lfnavarroj1/sport-app-backend/pull/71) | Publicada |
| HU013 — historial de alimentación | Web | `feature/HU013-ver-historial-alimentacion` | [#47](https://github.com/lfnavarroj1/sport-app-frontend/pull/47) | Fusionado |
| HU012 — historial de salud | Web | `feature/HU012-ver-historial-molestias-lesiones` | [#49](https://github.com/lfnavarroj1/sport-app-frontend/pull/49) | Fusionado |
| HU030 — rutinas alimenticias | Web | `feature/HU030-sugerir-rutinas-alimenticias` | [#50](https://github.com/lfnavarroj1/sport-app-frontend/pull/50) | Fusionado |
| Release web `v0.3.0` | Web | `develop` → `main` | [#55](https://github.com/lfnavarroj1/sport-app-frontend/pull/55) | Publicada |
| HU042 — reporte de salud | Móvil | `feature/HU042-reportar-molestia-lesion` | [#29](https://github.com/lfnavarroj1/sport-app-movil/pull/29) | Fusionado |
| HU043 — consumo de alimentos | Móvil | `feature/HU043-registrar-consumo-alimentos` | [#30](https://github.com/lfnavarroj1/sport-app-movil/pull/30) | Fusionado |
| HU037 — dispositivos de medición | Móvil | `feature/HU037-conectar-dispositivos-medicion` | [#34](https://github.com/lfnavarroj1/sport-app-movil/pull/34) | Fusionado |
| Release móvil `v0.2.0` | Móvil | `develop` → `main` | [#37](https://github.com/lfnavarroj1/sport-app-movil/pull/37) | Publicada |
| Release plataforma `v0.1.0` | Plataforma | `release/v0.1.0` → `main` | [#62](https://github.com/lfnavarroj1/sport-app-platform/pull/62) | Publicada |
| Apertura plataforma `v0.2.0` | Plataforma | `chore/abrir-v0.2.0` | [#63](https://github.com/lfnavarroj1/sport-app-platform/pull/63) | Fusionado |

### 1.4 Flujo de trabajo y estrategia de versionamiento — 10 puntos

1. La tarea parte de una HU o cambio trazable del Sprint 3.
2. Se crea `feature/HUxxx-*`, `fix/HUxxx-*` o una rama de release desde `develop` actualizado.
3. Cada push ejecuta los controles automáticos.
4. El PR se dirige a `develop` y se integra solo con checks aprobados.
5. La promoción posterior usa PR hacia `main`, tag SemVer y GitHub Release.
6. La plataforma publica una versión coordinada sin sustituir las versiones propias de cada componente.

| Repositorio | Versión vigente al corte | Estado |
| --- | --- | --- |
| Backend | [`v0.5.0`](https://github.com/lfnavarroj1/sport-app-backend/releases/tag/v0.5.0) | Publicada |
| Frontend web | [`v0.3.0`](https://github.com/lfnavarroj1/sport-app-frontend/releases/tag/v0.3.0) | Publicada |
| Aplicación móvil | [`v0.3.0`](https://github.com/lfnavarroj1/sport-app-movil/releases/tag/v0.3.0) | Publicada |
| Plataforma | [`v0.5.0`](https://github.com/lfnavarroj1/sport-app-platform/releases/tag/v0.5.0) | Publicada: composición backend `v0.5.0`, frontend `v0.3.0` y móvil `v0.3.0`; HU031 aceptada |

### 1.5 Ejecución de pruebas — 10 puntos

| Componente | Ejecución | Pruebas y controles | Resultado al cierre |
| --- | --- | --- | --- |
| Backend | [CI `v0.5.0`](https://github.com/lfnavarroj1/sport-app-backend/actions/runs/45080477421) | Controles de calidad, seguridad, pruebas, cobertura e imágenes | Exitosa |
| Web | [CI `v0.3.0`](https://github.com/lfnavarroj1/sport-app-frontend/actions/runs/41298668329) | 2.090 unitarias y 249 E2E | Exitosa; 98 % sentencias, 93,22 % ramas, 96,96 % funciones y 98,06 % líneas |
| Móvil | [CI `v0.3.0`](https://github.com/lfnavarroj1/sport-app-movil/actions/runs/45087086477) | Unitarias, JaCoCo e instrumentadas | Exitosa; APK publicado |
| Plataforma | [CI `v0.5.0`](https://github.com/lfnavarroj1/sport-app-platform/actions/runs/45100715376) | Pruebas de scripts, políticas y Terraform | Exitosa |

### 1.6 Peer review — opcional

No se reclama: el proyecto tiene un único integrante y no existe una aprobación humana registrada por otra persona. La revisión automática no se presenta como peer review.

### 1.7 Revisión automática de código — opcional

| Repositorio | Controles automáticos |
| --- | --- |
| Backend | Ruff, mypy, Bandit, pip-audit, Gitleaks, pruebas y cobertura |
| Web | Formato, lint, tipos, auditoría, pruebas, cobertura, Playwright y contenedor |
| Móvil | Lint, pruebas unitarias e instrumentadas, cobertura, secretos y APK |
| Plataforma | Markdown, YAML, JSON, scripts, `terraform validate` y `terraform test` |

## 2. Evidencias de avance semanal — 15 puntos

Las gráficas conservan el alcance del **Sprint 3** y sus tres entregas. Los puntos de las entregas 1 y 2 de 3 conservan las cifras verificadas en las semanas 5 y 6. El punto de la entrega 3 de 3 refleja el **cierre del sprint con las 14 historias completas**: **HU031** se finaliza al integrarse todos sus componentes aplicables, con lo que suma sus 3 PHU y 3 puntos de valor. El Sprint 3 queda en 34 de 34 PHU y 26 de 26 puntos de valor, y el proyecto completo en 107 de 107 PHU y 107 de 107 puntos de valor.

### 2.1 Burndown chart — 5 puntos

| Corte del Sprint 3 | Saldo esperado | Saldo verificado |
| --- | ---: | ---: |
| Inicio / línea base recibida | 34 | 6 |
| Entrega 1 de 3 — semana 5 | 23 | 6 |
| Entrega 2 de 3 — semana 6 | 11 | 3 |
| Cierre — semana 7 | 0 | **0** |

![Burndown del Sprint 3 — entrega 3 de 3](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-07/burndown-sprint-3-entrega-3.svg)

*Figura 3. En el cierre del Sprint 3 no quedan PHU pendientes: HU031 se finalizó y el saldo verificado alcanza la línea esperada.*

#### Proyecto completo — corte semana 7

| Corte | Saldo esperado del proyecto | Saldo real del proyecto |
| --- | ---: | ---: |
| Inicio | 107 | 107 |
| Fin semana 1 | 107 | 107 |
| Fin semana 2 | 80 | 86 |
| Fin semana 3 | 80 | 60 |
| Fin semana 4 | 60 | 6 |
| Fin semana 5 | 60 | 6 |
| Fin semana 6 | 60 | 3 |
| Fin semana 7 | 26 | **0** |

![Burndown del proyecto completo hasta semana 7](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-07/burndown-proyecto-semanas-1-7.svg)

*Figura 4. El proyecto completo cierra con cero PHU pendientes en el corte de la semana 7.*

### 2.2 Velocity chart — 5 puntos

| Corte del Sprint 3 | Avance esperado acumulado | Avance verificado |
| --- | ---: | ---: |
| Inicio del Sprint 3 | 0 | 28 |
| Entrega 1 de 3 — semana 5 | 11 | 28 |
| Entrega 2 de 3 — semana 6 | 23 | 31 |
| Cierre — semana 7 | 34 | **34** |

![Velocity del Sprint 3 — entrega 3 de 3](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-07/velocity-sprint-3-entrega-3.svg)

*Figura 5. El cierre verifica 34 de 34 PHU finalizados en el Sprint 3, con los 3 PHU de HU031 incluidos.*

#### Proyecto completo — corte semana 7

| Corte | Avance esperado acumulado | Avance real acumulado |
| --- | ---: | ---: |
| Inicio | 0 | 0 |
| Fin semana 1 | 0 | 0 |
| Fin semana 2 | 27 | 21 |
| Fin semana 3 | 27 | 47 |
| Fin semana 4 | 47 | 101 |
| Fin semana 5 | 47 | 101 |
| Fin semana 6 | 47 | 104 |
| Fin semana 7 | 81 | **107** |

![Velocity del proyecto completo hasta semana 7](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-07/velocity-proyecto-semanas-1-7.svg)

*Figura 6. El proyecto completo alcanza 107 de 107 PHU finalizados al corte de la semana 7.*

### 2.3 Value chart — 5 puntos

| Corte del Sprint 3 | Valor esperado acumulado | Valor verificado |
| --- | ---: | ---: |
| Inicio del Sprint 3 | 0 | 22 |
| Entrega 1 de 3 — semana 5 | 9 | 22 |
| Entrega 2 de 3 — semana 6 | 17 | 23 |
| Cierre — semana 7 | 26 | **26** |

![Valor del Sprint 3 — entrega 3 de 3](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-07/value-sprint-3-entrega-3.svg)

*Figura 7. El cierre verifica 26 de 26 puntos de valor del Sprint 3; HU031 aporta los tres últimos.*

#### Proyecto completo — corte semana 7

| Corte | Valor esperado acumulado | Valor real acumulado |
| --- | ---: | ---: |
| Inicio | 0 | 0 |
| Fin semana 1 | 0 | 0 |
| Fin semana 2 | 32 | 25 |
| Fin semana 3 | 32 | 61 |
| Fin semana 4 | 61 | 103 |
| Fin semana 5 | 61 | 103 |
| Fin semana 6 | 61 | 104 |
| Fin semana 7 | 87 | **107** |

![Valor del proyecto completo hasta semana 7](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-07/value-proyecto-semanas-1-7.svg)

*Figura 8. El proyecto completo alcanza 107 de 107 puntos de valor entregados al corte de la semana 7.*

## 3. Integración de SportApp con la API de Strava

Esta sección convierte el estado del arte de la semana 5 en una guía operativa para ejecutar y documentar la integración. El objetivo funcional es que **cada deportista autenticado en la aplicación móvil de SportApp pueda seleccionar Integrar con Strava, autorizar su propia cuenta y sincronizar sus propias actividades**. SportApp registra una sola aplicación cliente ante Strava, pero esa aplicación debe admitir autorizaciones independientes para múltiples deportistas. La implementación completa de HU031 continúa sujeta a los contratos de SportApp y no se considera terminada por el solo hecho de obtener una respuesta de Strava.

### 3.1 Resultado esperado de esta fase

Al finalizar el procedimiento debe existir evidencia verificable de los siguientes resultados:

1. cuenta de Strava y suscripción habilitadas;
2. aplicación SportApp registrada en el panel de API como cliente OAuth compartido;
3. dominio de callback configurado para el ambiente de prueba;
4. `client_id` identificado y `client_secret` protegido;
5. autorización OAuth iniciada desde **Integrar con Strava** en la aplicación móvil y concedida con los scopes mínimos;
6. intercambio del código OAuth realizado desde un entorno seguro;
7. consulta autenticada del atleta ejecutada correctamente;
8. consulta de actividades ejecutada con paginación controlada;
9. renovación del access token comprendida y preparada;
10. pantallazos sanitizados y organizados como evidencia de la semana 7.

### 3.2 Requisitos y decisiones que no deben cambiarse

| Tema | Regla para esta integración |
| --- | --- |
| Proveedor | API V3 oficial de Strava sobre HTTPS |
| Patrón | Adaptador mediante el puerto propio `ExternalTrainingProvider`; los casos de uso no consumen DTO de Strava |
| Dominio responsable | `third_party_management` administra OAuth, tokens, sincronización y traducción del proveedor |
| Experiencia móvil | Cada deportista autenticado selecciona **Integrar con Strava**; Android abre el endpoint móvil mediante Intent o navegador del sistema y no usa WebView propio |
| Flujo OAuth | Authorization Code con `state`, código de un solo uso y validación de scopes concedidos |
| Scopes iniciales | `read,activity:read`; `activity:read_all` solo si se justifica el acceso a actividades “Only Me” |
| Sincronización | Manual y asíncrona para el MVP, con `Idempotency-Key` |
| Evento interno | `actividad.importada.v1` en `sportapp.terceros.v1`; Strava no produce directamente eventos SportApp |
| Persistencia | Tokens cifrados, refresh token más reciente y `expires_at`; ningún token en móvil, eventos o logs |
| Privacidad | Un atleta solo consulta sus propios datos importados; se respeta visibilidad, consentimiento y desvinculación |
| Capacidad | El modo inicial de un solo atleta es una restricción temporal de validación impuesta por Strava. Antes de habilitar la función a los usuarios de SportApp se amplía la capacidad desde el panel; para superar diez atletas conectados se solicita revisión de Strava |
| Evidencia | Ningún pantallazo puede mostrar secretos, tokens, códigos OAuth, correo, ubicación precisa u otros datos personales |

Las decisiones internas vinculantes se encuentran en [ADR-042 — Integración con Strava](../../arquitectura/decisiones/ADR-042-integracion-strava.md), [ADR-007 — Adaptador Strava](../../arquitectura/decisiones/ADR-007-adaptador-strava.md), [EXP-002 — Adaptador Strava](../../arquitectura/experimentos/EXP-002-adaptador-strava.md) y el [paquete HU031](../../arquitectura/guias-desarrollo/tareas-hu/HU031-integrar-strava.md).

### 3.3 Paso a paso oficial para registrar y probar la aplicación

El procedimiento comienza con una cuenta controlada porque Strava crea las aplicaciones nuevas en modo de un solo atleta. Esta prueba inicial **no representa el alcance final**. Una vez comprobado el flujo, se amplía la capacidad y el mismo `client_id` permite que cada deportista vincule su propia cuenta mediante una autorización OAuth independiente.

#### Paso 1. Preparar la cuenta de prueba

1. Ingresar en [Strava](https://www.strava.com/) con la cuenta que se usará para validar inicialmente el flujo multiusuario.
2. Confirmar que la cuenta tiene una suscripción activa; la [guía oficial de inicio](https://developers.strava.com/docs/getting-started/) la indica como requisito para crear una aplicación.
3. Verificar que la cuenta tenga al menos una actividad de prueba sin información sensible. Si se usará una actividad real, ocultar ubicaciones y datos personales en toda evidencia.

**Pantallazo S7-01:** cuenta autenticada o pantalla previa al registro, sin correo, identificadores personales ni información de pago.

#### Paso 2. Crear la aplicación en el panel de API

1. Abrir [My API Application](https://www.strava.com/settings/api).
2. Crear la aplicación con un nombre que identifique a SportApp sin sugerir que es un producto oficial de Strava.
3. Seleccionar la categoría que describa mejor el uso de seguimiento deportivo.
4. Registrar el sitio web o URL informativa del proyecto.
5. Configurar **Authorization Callback Domain**:
   - para la prueba local, usar `localhost`;
   - para producción, usar el dominio real controlado por SportApp;
   - no escribir el esquema `https://` ni una ruta cuando el campo solicite solamente el dominio.
6. Guardar la configuración y confirmar que aparece la página **My API Application**.
7. Tener presente que este registro crea **una aplicación OAuth de SportApp**, no una aplicación por deportista. Cada vinculación posterior produce tokens y scopes asociados al atleta que otorgó el consentimiento.

**Pantallazo S7-02:** formulario o confirmación del registro con nombre, categoría y dominio visibles; ocultar cualquier dato personal.

**Pantallazo S7-03:** panel de la aplicación mostrando el `client_id`, la capacidad y los límites, pero con `client_secret`, access token y refresh token completamente cubiertos.

#### Paso 3. Registrar la configuración de SportApp

Preparar estas variables sin confirmar valores reales en Git ni en la wiki:

```text
STRAVA_CLIENT_ID=<identificador-publico>
STRAVA_CLIENT_SECRET=<secreto-en-gestor-seguro>
STRAVA_REDIRECT_URI=<uri-de-retorno-autorizada>
STRAVA_TOKEN_KEY=<clave-de-cifrado-en-gestor-seguro>
STRAVA_CONSENT_VERSION=<version-del-consentimiento>
STRAVA_BASE_URL=https://www.strava.com/api/v3
```

El `client_id` puede tratarse como configuración. El `client_secret`, los access tokens, los refresh tokens y la clave de cifrado son secretos y deben permanecer fuera del repositorio, la aplicación móvil, los logs y los pantallazos.

**Pantallazo S7-04:** nombres de variables configuradas en el mecanismo elegido, con todos los valores sensibles ocultos.

#### Paso 4. Comprobar el token de prueba del panel

La guía oficial propone comenzar con `GET /athlete`. La llamada debe ejecutarse desde una terminal segura y el token no debe quedar en el historial compartido ni aparecer en la captura:

```bash
curl -X GET "https://www.strava.com/api/v3/athlete" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

El resultado esperado es `200 OK` con el resumen del atleta autenticado. Antes de capturar la evidencia, ocultar token, nombre, apellido, identificador, ciudad, fotografía y cualquier otro dato personal.

**Pantallazo S7-05:** solicitud y estado `200`, con el encabezado `Authorization` y los datos personales censurados.

#### Paso 5. Construir la solicitud de autorización OAuth

El recorrido real comienza cuando el deportista inicia sesión en SportApp y selecciona **Integrar con Strava**. La aplicación móvil solicita al BFF iniciar la autorización; el backend genera un `state` asociado al `user_id` de SportApp y devuelve la URL. Para Android, la [documentación oficial de autenticación](https://developers.strava.com/docs/authentication/) indica `https://www.strava.com/oauth/mobile/authorize`. Si la aplicación Strava no está instalada o no es compatible, el flujo continúa en el navegador del sistema.

```text
https://www.strava.com/oauth/authorize
  ?client_id=<CLIENT_ID>
  &redirect_uri=<REDIRECT_URI_CODIFICADA>
  &response_type=code
  &approval_prompt=force
  &scope=read,activity:read
  &state=<VALOR_ALEATORIO_DE_UN_SOLO_USO>
```

SportApp debe generar un `state` impredecible, asociarlo al usuario autenticado y al intento de vinculación, asignarle una expiración corta y consumirlo una sola vez. La URI de retorno debe pertenecer al dominio configurado en el panel. El `client_id` es común, pero cada deportista genera una autorización, scopes y tokens independientes.

**Pantallazo S7-06:** pantalla de consentimiento mostrando la aplicación y los permisos solicitados; ocultar nombre y fotografía del atleta.

#### Paso 6. Autorizar y validar el retorno

1. Revisar los permisos y autorizar la aplicación.
2. Confirmar que Strava redirige a la URI registrada.
3. Verificar que el retorno contiene `code`, `scope` y el mismo `state` enviado.
4. Rechazar el flujo si falta `state`, no coincide, está vencido o ya fue usado.
5. Verificar los scopes realmente concedidos; el atleta puede desmarcar permisos.
6. Si el retorno contiene `error=access_denied`, registrar el rechazo sin intentar intercambiar un código.
7. Asociar la conexión resultante exclusivamente al `user_id` que inició el flujo; otro usuario no puede consultar, reutilizar ni revocar esa vinculación.

El `code` es breve y de un solo uso. No debe publicarse ni permanecer visible en un pantallazo.

**Pantallazo S7-07:** retorno al callback con el resultado del flujo, pero con `code` y `state` completamente cubiertos.

#### Paso 7. Intercambiar el código por tokens

Ejecutar el intercambio exclusivamente desde backend o una terminal segura:

```bash
curl -X POST "https://www.strava.com/oauth/token" \
  -d client_id=<CLIENT_ID> \
  -d client_secret=<CLIENT_SECRET> \
  -d code=<AUTHORIZATION_CODE> \
  -d grant_type=authorization_code
```

La respuesta incluye `access_token`, `refresh_token`, `expires_at`, `expires_in`, atleta y scopes. Guardar los tokens cifrados, conservar los scopes concedidos y no copiar la respuesta completa a la evidencia.

**Pantallazo S7-08:** estado exitoso del intercambio y nombres de los campos recibidos, con valores de tokens, atleta y expiración censurados cuando permitan identificar la sesión.

#### Paso 8. Consultar el atleta y sus actividades

Primero repetir `GET /athlete` con el access token obtenido por OAuth. Después consultar la lista de actividades conforme a la [referencia oficial de la API](https://developers.strava.com/docs/reference/):

```bash
curl -X GET "https://www.strava.com/api/v3/athlete/activities?page=1&per_page=10" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

`GET /athlete/activities` requiere `activity:read`. Las actividades con visibilidad “Only Me” no aparecen salvo que exista justificación y el atleta haya concedido `activity:read_all`. Para la evidencia basta una página pequeña; no se debe publicar el cuerpo completo de una actividad real.

**Pantallazo S7-09:** respuesta `200` de `/athlete` sanitizada.

**Pantallazo S7-10:** respuesta `200` de `/athlete/activities` mostrando estructura y cantidad, con nombres, coordenadas, rutas, identificadores y demás datos personales ocultos.

#### Paso 9. Probar la renovación del access token

Los access tokens duran seis horas. Para renovar se usa siempre el refresh token más reciente:

```bash
curl -X POST "https://www.strava.com/oauth/token" \
  -d client_id=<CLIENT_ID> \
  -d client_secret=<CLIENT_SECRET> \
  -d grant_type=refresh_token \
  -d refresh_token=<REFRESH_TOKEN_MAS_RECIENTE>
```

Si al token le queda más de una hora, Strava puede devolver el access token vigente. Si expiró o le quedan 3.600 segundos o menos, devuelve uno nuevo. Cada respuesta puede traer un refresh token distinto; debe persistirse atómicamente y usarse en la siguiente renovación.

**Pantallazo S7-11:** renovación exitosa con todos los tokens y datos de sesión censurados.

#### Paso 10. Ampliar y validar la capacidad multiusuario

1. Completar la validación controlada en modo de un solo atleta.
2. Abrir el panel de la aplicación y usar la opción de ampliación para habilitar inicialmente hasta diez atletas conectados.
3. Validar con dos cuentas de prueba distintas que ambas autorizan el mismo `client_id` y que SportApp guarda conexiones separadas por `user_id`.
4. Confirmar que cada cuenta solo sincroniza y consulta sus propias actividades.
5. Antes de superar diez atletas conectados, enviar la aplicación a revisión de Strava con su descripción, política de privacidad, tratamiento de datos y flujo de desvinculación.
6. No habilitar la opción para más usuarios que la capacidad aprobada por Strava.

**Pantallazo S7-12:** capacidad ampliada o estado de la solicitud de ampliación, con secretos y datos personales ocultos.

#### Paso 11. Verificar desvinculación y revocación

La integración final debe permitir al atleta desvincular su cuenta, revocar el acceso en Strava, eliminar los tokens y bloquear nuevas sincronizaciones. La política debe explicar qué ocurre con las actividades ya importadas. Los webhooks se incorporarán en la fase de ambiente público para recibir revocaciones y cambios sin sondeo continuo.

**Pantallazo S7-13:** pantalla de aplicaciones autorizadas o confirmación de desvinculación, sin datos personales.

### 3.4 Recorrido que debe implementar SportApp después de la prueba manual

1. El deportista autenticado selecciona **Integrar con Strava** en la aplicación móvil.
2. El BFF pide a `third_party_management` crear un `state` vinculado al `user_id` y la URL de autorización.
3. Android abre Strava mediante Intent o navegador del sistema.
4. El callback valida `state`, código y scopes.
5. `third_party_management` intercambia el código, cifra los tokens y guarda la conexión en la partición del deportista.
6. El atleta solicita una sincronización con `Idempotency-Key`.
7. El worker invoca `ExternalTrainingProvider`; la inyección selecciona `StravaAdapter`.
8. El adaptador carga exclusivamente la conexión del usuario autenticado, renueva su token si corresponde y pagina `/athlete/activities`.
9. El adaptador transforma cada respuesta a modelos propios de SportApp.
10. El outbox registra `actividad.importada.v1` y el publicador lo envía a Pub/Sub.
11. `training_management` consume el evento idempotentemente y actualiza solo el historial y tablero del atleta propietario.
12. Android consulta el estado de la sincronización y muestra el resultado al atleta propietario.

### 3.5 Lista de evidencias para la entrega

| Código | Evidencia | Estado |
| --- | --- | --- |
| S7-01 | Cuenta de prueba preparada | Pendiente |
| S7-02 | Registro de la aplicación | Pendiente |
| S7-03 | Panel, capacidad y límites con secretos ocultos | Pendiente |
| S7-04 | Variables configuradas con valores ocultos | Pendiente |
| S7-05 | Primera llamada `GET /athlete` | Pendiente |
| S7-06 | Consentimiento OAuth | Pendiente |
| S7-07 | Callback validado | Pendiente |
| S7-08 | Intercambio de código | Pendiente |
| S7-09 | Atleta autenticado | Pendiente |
| S7-10 | Lista de actividades sanitizada | Pendiente |
| S7-11 | Renovación de token | Pendiente |
| S7-12 | Capacidad multiusuario ampliada o solicitada | Pendiente |
| S7-13 | Desvinculación o revocación | Pendiente |

Los archivos se almacenarán en `assets/entregas/semana-07/` con nombres estables, por ejemplo `S7-02-registro-aplicacion.png`. Después de cada ejecución se actualizará la columna **Estado** y se insertará la imagen correspondiente sin sustituir los soportes ya existentes.

### 3.6 Criterios de seguridad para los pantallazos

- Recortar o cubrir valores antes de guardar la imagen; no confiar solo en difuminado reversible.
- Ocultar `client_secret`, access token, refresh token, `code`, `state` y encabezados `Authorization`.
- Ocultar correo, nombre, identificador del atleta, fotografía, ciudad y datos de la suscripción.
- Ocultar coordenadas, mapas, nombres de actividades y horarios que permitan inferir ubicación o rutina.
- No subir archivos `.env`, respuestas JSON completas ni capturas del gestor de secretos con valores visibles.
- Conservar visibles el nombre del paso, endpoint, estado HTTP, scopes no sensibles y resultado general.

### 3.7 Fuentes oficiales consultadas

- [Getting Started with the Strava API](https://developers.strava.com/docs/getting-started/)
- [Authentication](https://developers.strava.com/docs/authentication/)
- [API Reference](https://developers.strava.com/docs/reference/)
- [Rate Limits](https://developers.strava.com/docs/rate-limits/)
- [Webhooks](https://developers.strava.com/docs/webhooks/)
- [Strava API Brand Guidelines](https://developers.strava.com/guidelines/)
- [Strava API Agreement](https://www.strava.com/legal/api)

### 3.8 Diseño técnico consolidado

#### 3.8.1 Resultado de investigación y estado al cierre del Sprint 3

La semana 7 cierra el Sprint 3 con la integración de Strava para importar y dar seguimiento a entrenamientos. El alcance funcional, el patrón Adaptador, OAuth 2.0, los límites de consumo, la privacidad y la estrategia de pruebas son la base de HU031. **El backend quedó integrado en `develop` el 15 de noviembre** ([#72](https://github.com/lfnavarroj1/sport-app-backend/pull/72)), el cliente móvil el 16 y 21 de noviembre ([#39](https://github.com/lfnavarroj1/sport-app-movil/pull/39) y [#40](https://github.com/lfnavarroj1/sport-app-movil/pull/40)) y la plataforma el 21 de noviembre ([#65](https://github.com/lfnavarroj1/sport-app-platform/pull/65)); las releases backend `v0.5.0`, móvil `v0.3.0` y plataforma `v0.5.0` están publicadas. HU031 está **finalizada**. Siguen pendientes, y no se presentan como cumplidos, el registro de la aplicación en Strava, la conexión real y el flujo E2E con datos de atletas: la integración se valida con el simulador (ver 3.8.13).

La investigación se contrastó con la [documentación oficial de autenticación](https://developers.strava.com/docs/authentication/), la [referencia de la API V3](https://developers.strava.com/docs/reference/), la [API de webhooks](https://developers.strava.com/docs/webhooks/), los [límites de consumo](https://developers.strava.com/docs/rate-limits/) y las [guías de marca](https://developers.strava.com/guidelines/). El diseño interno vinculante se conserva en [ADR-042 — Integración con Strava](../../arquitectura/decisiones/ADR-042-integracion-strava.md), [ADR-007 — Adaptador Strava](../../arquitectura/decisiones/ADR-007-adaptador-strava.md), [EXP-002 — Adaptador Strava](../../arquitectura/experimentos/EXP-002-adaptador-strava.md) y el [paquete HU031](../../arquitectura/guias-desarrollo/tareas-hu/HU031-integrar-strava.md).

#### Validación directa contra la API oficial

| Tema verificado | Regla oficial vigente | Ajuste para SportApp |
| --- | --- | --- |
| OAuth móvil | Android puede abrir `https://www.strava.com/oauth/mobile/authorize` mediante un Intent; si la app de Strava no está disponible, debe existir retorno al flujo web | Usar Intent/navegador del sistema y fallback web; no usar un WebView que capture credenciales |
| Duración del access token | El access token expira seis horas después de emitirse | Persistir `expires_at` y no asumir tokens permanentes |
| Renovación | Si queda más de una hora, Strava puede devolver el token vigente; con una hora o menos devuelve un token nuevo | Cambiar el umbral interno documentado de cinco minutos a **3.600 segundos o menos** y persistir siempre el refresh token más reciente |
| Actividades | `GET /athlete/activities` requiere `activity:read`; las actividades “Only Me” requieren `activity:read_all` | Mantener `activity:read` por defecto y solicitar `activity:read_all` solo con justificación y consentimiento |
| Streams | `GET /activities/{id}/streams` requiere `activity:read`; “Only Me” requiere `activity:read_all`; `keys` y `key_by_type=true` son obligatorios | Solicitar únicamente los streams necesarios y documentar ausencias/privacidad |
| Webhooks | Una suscripción por aplicación; los eventos deben confirmarse con `200 OK` en menos de dos segundos y pueden reintentarse hasta tres veces | Persistir/deduplicar el evento y procesarlo asíncronamente después de responder |
| Capacidad inicial | Una aplicación nueva inicia en “Single Player Mode”, con capacidad de un atleta | La prueba real inicial se limita al responsable del proyecto |
| Escalamiento inicial | Desde el panel se puede subir a 10 atletas; superar 10 requiere revisión del programa de desarrolladores | No prometer uso multiusuario amplio antes de la aprobación |
| Privacidad contractual | Los datos de un atleta solo pueden mostrarse a ese mismo atleta; no se deben compartir con otros usuarios sin consentimiento explícito | Aplicar autorización por propietario en historial, tablero, exportaciones y soporte |

#### 3.8.2 Alcance funcional propuesto

| Nivel | Objetivo | Datos principales | Estado en esta entrega |
| --- | --- | --- | --- |
| MVP — importación manual | Vincular la cuenta, solicitar una sincronización y mostrar entrenamientos importados | Identificador, deporte, nombre, fecha, duración, tiempo en movimiento, distancia, desnivel y zona horaria | Backend integrado con simulador; móvil en revisión (PR [#39](https://github.com/lfnavarroj1/sport-app-movil/pull/39)); conexión real pendiente de plataforma y del registro de la aplicación en Strava |
| Actualización dirigida por eventos | Detectar creación, actualización, eliminación de actividades y revocación de acceso | Evento webhook con tipo de objeto, tipo de cambio, identificador y propietario | Evolución documentada; fuera del MVP inicial |
| Seguimiento detallado | Consultar detalle y streams disponibles para enriquecer análisis del entrenamiento | Tiempo, distancia, ubicación, frecuencia cardiaca, cadencia, potencia, velocidad, altitud y temperatura, cuando estén disponibles y autorizados | Investigación documentada; requiere validación de alcance, privacidad y límites |

#### Patrón Adaptador como eje del alcance funcional

La integración con Strava se implementó con el **patrón Adaptador** y quedó integrada en `develop` mediante el [PR #72 del backend](https://github.com/lfnavarroj1/sport-app-backend/pull/72) (merge `e046220`). Strava es un proveedor externo cuyo modelo, autenticación, límites, errores y contratos pueden cambiar sin seguir el ciclo de SportApp. Por esta razón, la lógica de negocio no consume directamente la API V3 ni conoce sus JSON, tokens o códigos HTTP: depende de un **puerto propio y estable** y un **adaptador** traduce entre ese puerto y la API oficial.

Todas las referencias de código de esta sección apuntan al componente [`third_party_management`](https://github.com/lfnavarroj1/sport-app-backend/tree/e046220/services/third_party_management/src/third_party_management) del backend, en el commit `e046220`. En adelante, `ruta/…` es relativa a ese directorio.

![Arquitectura de integración entre SportApp y Strava](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-05/SportApp%20Strava%20Integration%20Architecture.png)

*Figura 9. Arquitectura de integración de entrenamientos externos. La figura presenta los contextos de SportApp, la frontera anticorrupción, el proveedor externo y el recorrido completo de una sincronización. Strava entrega datos externos; SportApp los adapta, construye su evento interno y lo publica para que Gestión de Entrenamientos actualice el historial.*

##### Dónde vive cada participante del patrón

| Participante del patrón | Elemento en el código | Ubicación | Qué hace |
| --- | --- | --- | --- |
| **Cliente** | `RunSync` (corrida de importación del worker) y los casos de uso de vinculación (`oauth.py`, `connections.py`) | [`application/imports.py`](https://github.com/lfnavarroj1/sport-app-backend/blob/e046220/services/third_party_management/src/third_party_management/application/imports.py) | Pide actividades, renueva tokens, vincula y desvincula sin saber cómo funciona Strava |
| **Target (puerto)** | `ActivityProviderGateway` (`typing.Protocol`) | [`application/ports.py` L82-L95](https://github.com/lfnavarroj1/sport-app-backend/blob/e046220/services/third_party_management/src/third_party_management/application/ports.py#L82-L95) | Contrato que SportApp define y controla |
| **Adaptee** | API V3 y OAuth de Strava, accedidos mediante un `httpx.Client` | Servicio externo | Tiene su propio JSON, endpoints, scopes, límites y errores |
| **Adapter** | `StravaHttpGateway` | [`infrastructure/strava/client.py` L151-L330](https://github.com/lfnavarroj1/sport-app-backend/blob/e046220/services/third_party_management/src/third_party_management/infrastructure/strava/client.py#L151-L330) | Implementa el puerto, habla HTTP con Strava y traduce en ambos sentidos |
| **Traductor** | `normalize_activity()` (`strava-activity.v1`) | [`infrastructure/strava/mapping.py` L138-L167](https://github.com/lfnavarroj1/sport-app-backend/blob/e046220/services/third_party_management/src/third_party_management/infrastructure/strava/mapping.py#L138-L167) | Único lugar que conoce el formato de una actividad de Strava |
| **Modelo neutral** | `NormalizedActivity`, `RejectedActivity`, `ActivityPage`, `ProviderTokens` | [`domain/activities.py` L54-L68](https://github.com/lfnavarroj1/sport-app-backend/blob/e046220/services/third_party_management/src/third_party_management/domain/activities.py#L54-L68) y [`application/ports.py` L43-L79](https://github.com/lfnavarroj1/sport-app-backend/blob/e046220/services/third_party_management/src/third_party_management/application/ports.py#L43-L79) | Es lo único que cruza el puerto hacia la aplicación |
| **Raíz de composición** | `build_strava_context()` y `build_run_sync()` | [`infrastructure/strava/configuration.py` L85-L101](https://github.com/lfnavarroj1/sport-app-backend/blob/e046220/services/third_party_management/src/third_party_management/infrastructure/strava/configuration.py#L85-L101) y [`workers/sync_worker.py` L54-L68](https://github.com/lfnavarroj1/sport-app-backend/blob/e046220/services/third_party_management/src/third_party_management/workers/sync_worker.py#L54-L68) | Único punto donde se elige el adaptador concreto |

> **Nota sobre nombres.** El diseño de las semanas 5 y 6 usaba los nombres ilustrativos `ExternalTrainingProvider` y `StravaAdapter`. En el código integrado se llaman **`ActivityProviderGateway`** y **`StravaHttpGateway`**; el rol arquitectónico es el mismo.

##### Paso 1 — El puerto: el contrato que SportApp controla

El puerto es un `Protocol` de Python con cinco operaciones. Ninguna firma menciona HTTP, URLs, cabeceras ni tipos de Strava:

```python
# application/ports.py
class ActivityProviderGateway(Protocol):
    """Puerto del adaptador del proveedor. Toda falla se informa como `ProviderFailure`."""

    def authorization_url(self, state: str) -> str: ...
    def exchange_code(self, code: str) -> ProviderGrant: ...
    def refresh(self, refresh_token: str) -> ProviderTokens: ...
    def deauthorize(self, access_token: str) -> None: ...
    def list_activities(
        self, access_token: str, *, after: datetime | None, page: int, per_page: int
    ) -> ActivityPage: ...
```

Las cinco operaciones cubren todo el ciclo de vida de la integración: iniciar la autorización OAuth, intercambiar el código, renovar el token, revocar el acceso y listar actividades. Dos decisiones de diseño hacen que el puerto sea realmente neutral:

- **Lo que entra al dominio es un modelo propio.** `list_activities` no devuelve el JSON de Strava, sino un `ActivityPage` que contiene `NormalizedActivity` (actividades ya traducidas) y `RejectedActivity` (registros que no se pudieron traducir, con solo su identificador y un `SkipReason`).
- **Lo que sale mal se informa con un catálogo cerrado.** El docstring del puerto lo establece: toda falla llega como `ProviderFailure`, cuyo `kind` es uno de siete valores neutrales y que nunca transporta cuerpos ni tokens:

```python
# application/errors.py
class ProviderFailureKind(StrEnum):
    RATE_LIMITED = "rate_limited"
    UNAVAILABLE = "unavailable"
    CIRCUIT_OPEN = "circuit_open"
    UNAUTHORIZED = "unauthorized"
    FORBIDDEN = "forbidden"
    REJECTED = "rejected"
    INVALID_RESPONSE = "invalid_response"
```

Los tokens en claro (`ProviderTokens`) existen solo en memoria dentro de este servicio y su `repr` los oculta (`field(repr=False)`), de modo que no se filtran a registros por accidente.

##### Paso 2 — El Cliente: usa el puerto sin conocer al proveedor

`RunSync`, que ejecuta cada corrida de importación en el worker `terceros-sync-worker`, recibe un `StravaContext`. Este agrupa el puerto con las demás dependencias, y su campo `gateway` está tipado con la **interfaz**, no con la clase concreta:

```python
# application/ports.py
@dataclass(frozen=True)
class StravaContext:
    gateway: ActivityProviderGateway   # ← el tipo es el puerto
    sealer: TokenSealer
    states: StateCodec
    consent_version: str
```

La obtención de actividades en `imports.py` solo invoca métodos del puerto; no hay ninguna referencia a HTTP ni a Strava:

```python
# application/imports.py — _list() (L256-L259)
def _list(self, tokens: ProviderTokens, after: datetime | None, page: int) -> ActivityPage:
    return self._strava.gateway.list_activities(
        tokens.access_token, after=after, page=page, per_page=PAGE_SIZE
    )
```

La política de negocio también se expresa solo con el vocabulario neutral. Por ejemplo, `_page()` (L232) decide qué hacer según `failure.kind`: ante `UNAUTHORIZED` renueva el token una sola vez y repite la página; ante `RATE_LIMITED` detiene la corrida. Después, un diccionario traduce cada `ProviderFailureKind` al `error_code` que ve el usuario:

```python
# application/imports.py L70-L77
ERROR_BY_FAILURE: dict[ProviderFailureKind, SyncErrorCode] = {
    ProviderFailureKind.RATE_LIMITED: SyncErrorCode.RATE_LIMITED,
    ProviderFailureKind.UNAVAILABLE: SyncErrorCode.PROVIDER_UNAVAILABLE,
    ProviderFailureKind.CIRCUIT_OPEN: SyncErrorCode.CIRCUIT_OPEN,
    ProviderFailureKind.UNAUTHORIZED: SyncErrorCode.TOKEN_EXPIRED,
    ProviderFailureKind.FORBIDDEN: SyncErrorCode.INSUFFICIENT_SCOPE,
    ProviderFailureKind.REJECTED: SyncErrorCode.PROVIDER_REJECTED,
    ProviderFailureKind.INVALID_RESPONSE: SyncErrorCode.INVALID_RESPONSE,
}
```

El mismo patrón aparece en la vinculación: `oauth.py` llama a `strava.gateway.authorization_url(state)` (L102) y `strava.gateway.exchange_code(callback.code)` (L158), y `connections.py` llama a `refresh` y `deauthorize` (L123-L124) al desvincular. Ninguno de esos módulos importa `httpx` ni `infrastructure`.

##### Paso 3 — El Adaptador: `StravaHttpGateway` traduce en las dos direcciones

La clase `StravaHttpGateway` implementa las cinco operaciones del puerto. Recibe por constructor todo lo que cambia entre ambientes —el cliente HTTP, las credenciales, el circuito, `sleep` y `jitter`—, lo que permite sustituirlos en pruebas sin tocar el código:

```python
# infrastructure/strava/client.py L151-L167
class StravaHttpGateway:
    def __init__(self, http: httpx.Client, credentials: StravaCredentials, *,
                 breaker: CircuitBreaker | None = None,
                 sleep: Sleep = time.sleep, jitter: Jitter = _jitter,
                 backoff_base_seconds: float = BACKOFF_BASE_SECONDS) -> None: ...
```

**SportApp → Strava (la solicitud).** `list_activities` convierte los parámetros neutrales del puerto en la solicitud concreta de la API V3: el `after` de tipo `datetime` pasa a un *epoch* entero, se añade la paginación y se construye la cabecera `Authorization: Bearer …`. Ni la aplicación ni el dominio conocen la ruta `/api/v3/athlete/activities`; solo existe aquí:

```python
# infrastructure/strava/client.py L228-L250
def list_activities(self, access_token, *, after, page, per_page) -> ActivityPage:
    params = {"per_page": per_page, "page": page}
    if after is not None:
        params["after"] = int(after.timestamp())          # datetime → epoch de Strava
    response = self._send("list_activities", SAFE_RETRIES,
        lambda: self._http.get(ACTIVITIES_PATH, params=params,
                               headers={"Authorization": f"Bearer {access_token}"}))
    self._raise_for_status("list_activities", response)   # HTTP → ProviderFailure
    document = response.json()                            # JSON ilegible → INVALID_RESPONSE
    return translate_page(document, quota_exhausted=quota_exhausted(response.headers))
```

De la misma forma, `authorization_url` arma la URL de consentimiento con los scopes de `REQUESTED_SCOPES`, y `exchange_code` y `refresh` hablan con `/oauth/token`.

**Strava → SportApp (la respuesta).** El adaptador convierte dos cosas distintas:

1. *Los errores HTTP* se transforman en el catálogo cerrado `ProviderFailureKind` mediante `_raise_for_status` y la tabla `_KIND_BY_STATUS`. Así, el código `429` nunca llega a la aplicación: llega `RATE_LIMITED` con el `Retry-After` ya interpretado.

```python
# infrastructure/strava/client.py L327-L330 y L306-L324 (resumen)
_KIND_BY_STATUS = {401: ProviderFailureKind.UNAUTHORIZED, 403: ProviderFailureKind.FORBIDDEN}
# 429 → RATE_LIMITED(retry_after);  otro 4xx → REJECTED;  5xx/timeout → UNAVAILABLE tras reintentos
```

2. *Las actividades* se traducen una por una con `translate_page`, que aísla los registros defectuosos: un registro intraducible se descarta como `RejectedActivity` **sin detener la página** (criterio de aceptación CA7).

```python
# infrastructure/strava/client.py L136-L148
def translate_page(records, *, quota_exhausted=False) -> ActivityPage:
    for record in records:
        try:
            activities.append(normalize_activity(record))      # JSON de Strava → NormalizedActivity
        except InvalidActivity as invalid:
            rejected.append(RejectedActivity(invalid.external_activity_id, invalid.reason))
    return ActivityPage(tuple(activities), tuple(rejected), quota_exhausted)
```

**La resiliencia vive dentro del adaptador.** Los reintentos, el backoff, el circuito abierto y los límites de tasa no aparecen en la aplicación; `_send` (L267-L288) los concentra:

| Mecanismo | Implementación en el adaptador | Constante o referencia |
| --- | --- | --- |
| Timeouts | Conexión 2 s y lectura 5 s | `STRAVA_TIMEOUT` (L47) |
| Reintentos | Hasta 2 ante `5xx`, timeout o error de conexión, con espera exponencial más *jitter*; solo en operaciones seguras (listar y renovar). El intercambio del `code` **no** se reintenta porque es de un solo uso | `SAFE_RETRIES = 2`, `_delay()` |
| Límite de tasa | `429` no se reintenta; se informa `RATE_LIMITED` con `Retry-After` y se registran `X-RateLimit-Usage/Limit`. Si una página deja agotada la cuota de alguna ventana, `ActivityPage.quota_exhausted` detiene la corrida | `quota_exhausted()` (L99-L111) |
| Circuito | Tras 5 fallos consecutivos queda abierto 60 s y no se llama al proveedor (`CIRCUIT_OPEN`) | `CircuitBreaker` ([`circuit.py`](https://github.com/lfnavarroj1/sport-app-backend/blob/e046220/services/third_party_management/src/third_party_management/infrastructure/strava/circuit.py)) |
| Privacidad en registros | Nunca se registran URLs con parámetros, cuerpos, tokens, `code` ni `client_secret` | Docstring del módulo y `test_logs_never_contain_tokens` |

##### Paso 4 — El Traductor: el único lugar que conoce una actividad de Strava

`normalize_activity()` aplica la versión `strava-activity.v1` del mapeo. Recibe el registro tal como lo entregó la API y devuelve un `NormalizedActivity`:

```python
# infrastructure/strava/mapping.py L138-L167 (resumen)
def normalize_activity(record: object) -> NormalizedActivity:
    external_id = _external_id(record)            # exige `id` entero positivo
    started_at  = _start(record, external_id)     # `start_date` → UTC al segundo
    elapsed     = record.get("elapsed_time")      # obligatorio y > 0
    distance    = record.get("distance")          # obligatorio y ≥ 0
    sport       = _sport(record, external_id)     # `sport_type`/`type` → enumeración propia
    activity_id = activity_id_for(external_id)    # UUID v5 determinista de "strava:<id>"
    external_version = f"{activity_id}:{elapsed}:{float(distance)!r}"
    return NormalizedActivity(
        activity_id=activity_id, external_activity_id=external_id, sport=sport,
        started_at=started_at, ended_at=started_at + timedelta(seconds=elapsed),
        time_zone=time_zone_from(record.get("timezone")),
        distance_meters=round_meters(distance), ...
        external_version=external_version, payload_hash=payload_hash_for(external_version))
```

Lo que SportApp gana con esta traducción:

| Campo de Strava (adaptado) | Campo de SportApp (neutral) | Regla |
| --- | --- | --- |
| `sport_type` (`Run`, `TrailRun`, `Ride`, `Swim`, `WeightTraining`…) | `sport` ∈ `running`, `cycling`, `swimming`, `strength`, `other` | Tabla `SPORT_BY_TYPE` (L46-L58); lo desconocido → `other` |
| `start_date` + `elapsed_time` | `started_at` y `ended_at` | UTC al segundo; `ended_at = started_at + elapsed_time` |
| `timezone` (`"(GMT-05:00) America/Bogota"`) | `time_zone` (IANA) | Se extrae la zona; si no se reconoce → `UTC` |
| `distance`, `total_elevation_gain` (decimales) | `distance_meters`, `elevation_gain_meters` (enteros) | Redondeo al metro con `ROUND_HALF_UP` |
| `id` | `activity_id` (UUID v5) y `external_activity_id` | Identificador determinista, base de la idempotencia |
| — | `external_version` y `payload_hash` (SHA-256) | Deduplicación (CA5): el mismo hash no publica; uno distinto publica la versión siguiente |

Si falta un dato obligatorio (`id`, `start_date`, `elapsed_time`, `distance` o el tipo), se lanza `InvalidActivity` con un `SkipReason`; `translate_page` lo convierte en `RejectedActivity`. Un campo opcional inutilizable (`moving_time`, `name`, `timezone`…) se trata como ausente.

##### Paso 5 — La inyección: dónde se elige el adaptador concreto

La aplicación nunca construye el adaptador. Lo hacen las raíces de composición, que son los únicos módulos que importan `StravaHttpGateway`:

```python
# infrastructure/strava/configuration.py L85-L101 (API)   y   workers/sync_worker.py L54-L68 (worker)
gateway = StravaHttpGateway(http, StravaCredentials(client_id=..., client_secret=..., redirect_uri=...),
                            breaker=breaker)
return StravaContext(gateway=gateway, sealer=AesGcmTokenSealer(key),
                     states=HmacStateCodec(derive_state_key(key)), consent_version=consent)
```

Gracias a esto, sustituir a Strava —por un simulador en pruebas o por otro proveedor en el futuro— solo exige construir otro objeto que cumpla el puerto en este punto. `RunSync`, el dominio y el evento `actividad.importada.v1` no cambian.

##### Paso 6 — Recorrido completo de una sincronización

1. La aplicación móvil pide al BFF sincronizar; el BFF encola una corrida en `third_party_management`. Ninguno de los dos llama a Strava.
2. El worker reclama la corrida (`FOR UPDATE SKIP LOCKED`) y ejecuta `RunSync`.
3. `RunSync._fetch` abre los tokens cifrados con `TokenSealer` (AES-256-GCM) y, si faltan menos de 5 minutos para su vencimiento, llama a `gateway.refresh()`.
4. Por cada página (hasta 3 de 50 actividades) invoca `gateway.list_activities(...)` (`imports.py` L257).
5. `StravaHttpGateway` arma la solicitud, aplica timeouts, reintentos y circuito, y llama a la API V3.
6. Strava responde con su JSON original; el adaptador traduce cada registro con `normalize_activity()` y devuelve un `ActivityPage`. **Strava no genera eventos internos de SportApp.**
7. `RunSync` recibe solo objetos neutrales; si el adaptador reportó falla, la mapea con `ERROR_BY_FAILURE`.
8. En una transacción final guarda `imported_activity` y el evento `actividad.importada.v1` en el *outbox* en el mismo `COMMIT`.
9. Un publicador independiente envía el evento a Pub/Sub y `training_management` lo consume de forma idempotente para actualizar el historial.

Si Strava responde `429`, el dominio no ve un código HTTP: recibe `ProviderFailure(RATE_LIMITED, retry_after)` y decide detener la corrida. Si hay timeout o `5xx` persistente, recibe `UNAVAILABLE`. Si falta el scope `activity:read`, recibe `FORBIDDEN`, que se traduce a `INSUFFICIENT_SCOPE`.

##### Cómo se verifica que el patrón se cumple

| Criterio del Adaptador | Evidencia en el repositorio |
| --- | --- |
| Los casos de uso dependen del puerto y no del adaptador | `StravaContext.gateway: ActivityProviderGateway`; `imports.py`, `oauth.py` y `connections.py` no importan `infrastructure` |
| Las capas apuntan hacia el dominio | [`tests/unit/test_architecture.py`](https://github.com/lfnavarroj1/sport-app-backend/blob/e046220/services/third_party_management/tests/unit/test_architecture.py) falla si `domain` o `application` importan frameworks, infraestructura u otros componentes |
| Ningún DTO de Strava cruza el puerto | `test_page_crosses_the_port_only_as_the_neutral_model` ([`test_strava_gateway.py` L140-L160](https://github.com/lfnavarroj1/sport-app-backend/blob/e046220/services/third_party_management/tests/unit/test_strava_gateway.py#L140-L160)) comprueba que el resultado contiene solo `NormalizedActivity` y rechazos, y que `ActivityPage` no expone los registros originales |
| Se puede probar sin red ni credenciales reales | [`testing/strava_simulator.py`](https://github.com/lfnavarroj1/sport-app-backend/blob/e046220/services/third_party_management/src/third_party_management/testing/strava_simulator.py) (`StravaSimulator`) emula la API por HTTP, con éxito, paginación, `429`, `5xx`, timeouts y respuestas ilegibles; la función `gateway()` de [`tests/unit/fakes.py`](https://github.com/lfnavarroj1/sport-app-backend/blob/e046220/services/third_party_management/tests/unit/fakes.py) lo conecta al adaptador real con `sleep` y `jitter` neutralizados |
| Errores externos → catálogo cerrado | `ProviderFailureKind` (7 valores) y `ERROR_BY_FAILURE`; pruebas de clasificación de errores, `429`, reintentos y circuito en `test_strava_gateway.py` |
| El mapeo valida unidades, fechas y opcionalidad | `test_normalization.py` sobre `mapping.py` |
| Los tokens no se filtran | `ProviderTokens` con `repr=False`, cifrado AES-256-GCM y `test_logs_never_contain_tokens` |

El resultado global de la verificación del PR sigue siendo el de la sección 3.8.13: 2.949 pruebas con 96 % de cobertura, y EXP-002 cumplido solo con el simulador.

> **Diferencia respecto del diseño inicial.** El diseño de la semana 5 proponía un `FakeTrainingProvider` que sustituyera al puerto directamente. La implementación optó por un simulador a **nivel HTTP** (`StravaSimulator`): las pruebas ejercitan el adaptador real —incluidos los reintentos, el circuito y la traducción—, en lugar de saltárselo. La sustitución a nivel del puerto sigue siendo posible, porque `ActivityProviderGateway` es un `Protocol`.

##### Por qué se evita una integración directa

| Integración directa | Integración con Adaptador (implementada) |
| --- | --- |
| Los casos de uso importarían el JSON de Strava | `RunSync` solo ve `NormalizedActivity` y `ActivityPage` |
| Tokens y códigos HTTP atravesarían varias capas | Tokens en claro y HTTP quedan confinados en `StravaHttpGateway`; hacia arriba solo sube `ProviderFailure` |
| Las pruebas necesitarían red o *mocks* de bajo nivel | El simulador reemplaza a Strava y el adaptador real se ejecuta completo |
| Un cambio de endpoint o de campo afectaría móvil, BFF y dominio | Se contiene en `client.py` y `mapping.py` (`strava-activity.v1`) |
| Agregar otro proveedor obligaría a reescribir casos de uso | Se escribe otro adaptador del mismo puerto y se elige en la raíz de composición |
| Sería fácil publicar datos específicos del proveedor | El evento `actividad.importada.v1` se construye desde el modelo neutral |

##### Diferencia frente a otros patrones

- El **BFF** adapta la experiencia para el cliente móvil, pero no sustituye al adaptador del proveedor.
- La **fachada** simplificaría varias operaciones, mientras que el Adaptador hace compatibles dos contratos distintos.
- El **repositorio** abstrae persistencia (`UnitOfWork` en el mismo `ports.py`); `StravaHttpGateway` abstrae un sistema externo.
- El **outbox** garantiza publicación confiable; no traduce la API de Strava.
- El **circuit breaker** protege ante fallas; aquí es una pieza que el adaptador usa internamente (`self._breaker`), no su reemplazo.

La API de Strava no debe usarse como sustituto de la sesión activa de SportApp. Una actividad importada representa un entrenamiento externo finalizado o actualizado; no crea una sesión `ACTIVE` de HU032. El historial de HU011 y el tablero de HU033 son los consumidores naturales de la información normalizada.

#### 3.8.3 Registro de la aplicación y ambientes

1. Crear una aplicación Strava para el ambiente local/controlado y otra para GCP si la política operativa exige separación.
2. Registrar el `Authorization Callback Domain` y las URI de retorno autorizadas.
3. Guardar `client_id` como configuración y `client_secret` exclusivamente en secretos del backend.
4. Definir `STRAVA_CLIENT_ID`, `STRAVA_CLIENT_SECRET`, `STRAVA_REDIRECT_URI`, `STRAVA_TOKEN_KEY`, `STRAVA_CONSENT_VERSION` y `STRAVA_BASE_URL`.
5. Documentar capacidad de atletas y proceso de revisión: una aplicación nueva inicia con capacidad de **un atleta**; el panel permite elevarla inicialmente a 10 y superar 10 requiere revisión de Strava.
6. Usar simulador para pruebas automatizadas. Las credenciales y datos reales no deben formar parte del repositorio ni de fixtures compartidos.

#### 3.8.4 OAuth 2.0, consentimiento y ciclo de tokens

El flujo seleccionado es **Authorization Code**. En Android, la aplicación abre `https://www.strava.com/oauth/mobile/authorize` mediante un Intent y conserva un fallback al flujo web cuando la aplicación de Strava no esté disponible. Puede usarse el navegador seguro del sistema, pero nunca un WebView propio que capture credenciales.

1. SportApp crea un `state` aleatorio, asociado al usuario, con expiración de diez minutos y consumo único.
2. El BFF devuelve la URL de autorización con `client_id`, `redirect_uri`, `response_type=code`, `scope` y `state`.
3. El atleta acepta o rechaza los permisos. SportApp valida los scopes realmente concedidos, porque el usuario puede desmarcar permisos.
4. El callback valida `state`, intercambia el código de un solo uso mediante `POST /oauth/token` y almacena los tokens cifrados.
5. El access token dura seis horas. Antes de consumir la API se verifica `expires_at`; cuando resta una hora —3.600 segundos— o menos se solicita renovación. La respuesta puede rotar el refresh token, por lo que se persiste de forma atómica el valor más reciente. Este criterio sustituye el umbral interno anterior de cinco minutos para alinearlo con la documentación oficial.
6. La desvinculación ejecuta `POST /oauth/deauthorize`, elimina tokens y bloquea nuevas sincronizaciones, conservando las actividades ya importadas según la política informada al usuario.

Los scopes mínimos del MVP son `read,activity:read`. Si se requiere acceder a actividades configuradas como privadas para el atleta, se debe evaluar y justificar `activity:read_all`; no se solicita por defecto. `activity:write` queda fuera de alcance porque SportApp no modificará actividades de Strava.

#### 3.8.5 Endpoints internos de SportApp

| Operación | Contrato propuesto | Propósito |
| --- | --- | --- |
| Iniciar autorización | `POST /v1/me/integrations/strava/authorization` | Crear `state` y devolver URL de autorización |
| Procesar callback | `GET /v1/integrations/strava/callback` en BFF y `POST` interno en Terceros | Validar retorno, intercambiar código y guardar conexión |
| Consultar estado | `GET /v1/me/integrations/strava` | Mostrar vínculo, scopes y última sincronización |
| Solicitar sincronización | `POST /v1/me/integrations/strava/syncs` con `Idempotency-Key` | Crear una importación asíncrona |
| Desvincular | `DELETE /v1/me/integrations/strava` | Revocar acceso y eliminar tokens |
| Consultar resultado | Estado de última corrida dentro del recurso de integración | Informar `QUEUED`, `RUNNING`, `SUCCEEDED`, `FAILED` o `RATE_LIMITED` |

Las operaciones rápidas deben responder en menos de dos segundos p95. La descarga, paginación, transformación y publicación de actividades se ejecutan de forma asíncrona.

#### 3.8.6 Consumo de actividades y seguimiento

#### Importación del MVP

El worker consulta `GET /api/v3/athlete/activities` con `after`, `page` y `per_page`. La sincronización toma como inicio la última actividad importada menos una ventana de seguridad, pagina resultados y deduplica por identificador externo y hash de contenido.

Para una actividad individual se puede consultar `GET /api/v3/activities/{id}` cuando el resumen no contenga los campos requeridos. El sistema debe respetar la visibilidad de la actividad y los scopes concedidos.

#### Streams y métricas detalladas

Cuando el alcance de seguimiento lo requiera, SportApp evaluará `GET /api/v3/activities/{id}/streams`, enviando la lista obligatoria `keys` y `key_by_type=true`. El endpoint requiere `activity:read`, o `activity:read_all` para actividades “Only Me”. Los streams pueden incluir, según deporte, dispositivo, privacidad y disponibilidad:

- `time` y `distance` para la evolución temporal y espacial;
- `latlng` para el recorrido, sujeto a privacidad y zonas ocultas;
- `altitude`, `velocity_smooth` y `grade_smooth`;
- `heartrate` y `cadence`;
- `watts` y `temp` cuando el dispositivo los reporte;
- `moving` para distinguir tiempo activo de pausas.

SportApp no debe inferir valores ausentes ni asumir que todos los deportes producen los mismos streams. La documentación del contrato debe marcar campos opcionales, unidades, fuente, precisión y momento de captura.

#### Webhooks como evolución

Los webhooks evitan sondeo continuo y notifican creación, actualización o eliminación de actividades, además de revocaciones. Cada aplicación admite una suscripción que cubre los datos autorizados de sus atletas conectados. La URL pública debe:

1. responder al `GET` de validación en menos de dos segundos;
2. verificar `hub.verify_token` y devolver `hub.challenge`;
3. responder `200 OK` a eventos `POST` en menos de dos segundos y procesarlos de forma asíncrona; Strava puede reintentar hasta completar tres intentos si no recibe la confirmación;
4. deduplicar eventos y luego consultar la actividad por ID;
5. tratar eliminación y revocación de acceso de manera idempotente.

El MVP mantiene sincronización manual porque los webhooks exigen una URL pública estable. Su incorporación se reserva para el ambiente GCP y para la segunda fase de la integración.

#### 3.8.7 Normalización hacia el dominio de entrenamientos

| Campo SportApp | Fuente Strava | Regla documental |
| --- | --- | --- |
| `activity_id` | `id` externo | UUID v5 determinista de `strava:<id>` |
| `source` | Constante de integración | `STRAVA` |
| `sport` | Tipo de deporte | Mapeo versionado a `running`, `cycling`, `swimming`, `strength` u `other` |
| `started_at` | `start_date` | UTC con sufijo `Z` |
| `time_zone` | `timezone` | Zona IANA normalizada cuando sea posible |
| `duration_seconds` | `elapsed_time` | Entero no negativo |
| `moving_seconds` | `moving_time` | Campo opcional diferenciado de duración total |
| `distance_meters` | `distance` | Metros, sin conversión implícita a kilómetros |
| `elevation_gain_meters` | `total_elevation_gain` | Opcional |
| `external_version` | ID, duración, distancia y hash | Permite detectar cambios y republicar una versión mayor |

El evento interno `actividad.importada.v1` transporta únicamente datos normalizados. Nunca incluye access token, refresh token ni el JSON completo del proveedor. `training_management` consume el evento de forma idempotente y actualiza `training_session_history` con `source = STRAVA`.

#### 3.8.8 Persistencia, mensajería e idempotencia

La documentación define las entidades `external_account`, `oauth_state`, `sync_run`, `imported_activity`, `idempotency_key` y `outbox_event`. Los tokens se cifran con AES-256-GCM mediante una clave exclusiva del servicio de terceros.

El tópico `sportapp.terceros.v1` publica `actividad.importada.v1` con `ordering_key = user_id`. La suscripción de Entrenamientos usa DLQ, reintentos y `processed_event` para impedir duplicados. Una corrida repetida con el mismo hash no genera un nuevo evento; una versión modificada reemplaza la proyección anterior.

#### 3.8.9 Límites, rendimiento y resiliencia

Strava aplica límites por aplicación en ventanas de 15 minutos y por día, además de límites específicos de lectura. Por defecto, la documentación oficial informa 200 solicitudes totales cada 15 minutos y 2.000 diarias; para endpoints de lectura/no carga, 100 cada 15 minutos y 1.000 diarias. Cada respuesta expone encabezados `X-RateLimit-*` y `X-ReadRateLimit-*`; un exceso devuelve `429`. Los valores efectivos del panel y los encabezados prevalecen sobre estas cifras de referencia.

El cliente debe:

- registrar consumo y umbrales sin incluir tokens ni datos sensibles;
- detener la corrida ante `429` y marcarla `RATE_LIMITED`;
- evitar polling frecuente y preferir webhooks cuando estén disponibles;
- limitar páginas y tamaño de backfill por corrida;
- renovar tokens antes de expirar;
- aplicar timeout, backoff con jitter y circuito ante fallas repetidas;
- diferenciar `401`, permisos insuficientes, actividad inexistente, `429`, `5xx` y timeout;
- conservar progreso idempotente para reanudar sin duplicar entrenamientos.

#### 3.8.10 Privacidad, seguridad y cumplimiento

1. Solicitar el mínimo scope y explicar para qué se usa cada permiso.
2. No exponer tokens al móvil, BFF de lectura, eventos, logs ni herramientas analíticas.
3. Cifrar tokens en reposo y secretos en Secret Manager/Kubernetes Secrets.
4. Respetar privacidad de actividades, rutas y zonas ocultas.
5. Definir retención, desvinculación y eliminación de datos importados.
6. Mostrar atribución y elementos de marca conforme a las guías de Strava.
7. Revisar el acuerdo de API antes de producción y documentar cualquier restricción de uso, visualización o análisis de datos.
8. Separar datos reales de ambientes de prueba y usar simuladores en CI.
9. Mostrar los datos Strava de un atleta únicamente a ese mismo atleta, salvo consentimiento explícito permitido por el acuerdo.
10. Evitar replicar o competir con la funcionalidad principal de Strava; SportApp usa la integración para consolidar su propio historial y análisis autorizado.
11. Revisar periódicamente el [API Agreement vigente desde el 1 de junio de 2026](https://www.strava.com/legal/api) y la política incorporada por referencia.

#### 3.8.11 Estrategia de pruebas y evidencia requerida

| Área | Casos mínimos |
| --- | --- |
| OAuth | Éxito, rechazo, scopes insuficientes, `state` vencido, inválido y repetido |
| Tokens | Access token vigente, expirado, refresh exitoso, rotación y revocación |
| Actividades | Paginación, backfill, tipos de deporte, zonas, unidades, actividad privada y datos parciales |
| Streams | Campos disponibles/ausentes, orden temporal, unidades, privacidad y tamaño de respuesta |
| Resiliencia | `401`, `403`, `404`, `429`, `5xx`, timeout, circuito y reanudación |
| Idempotencia | Sincronización repetida, actividad actualizada, evento duplicado y consumo repetido |
| Seguridad | Ausencia de tokens en respuestas, logs, eventos, trazas y artefactos |
| E2E | Vincular, sincronizar, consultar HU011/HU033, actualizar y desvincular |
| Rendimiento | p50, p95 y p99 de transformación/publicación; endpoints rápidos < 2 s p95 |

La evidencia final debe incluir OpenAPI, esquemas de eventos, migraciones, pruebas con simulador, ejecución de EXP-002, captura del portal de aplicación sin secretos y una corrida real controlada. La demostración E2E debe mostrar una actividad con `source = STRAVA` en historial y tablero.

#### 3.8.12 Hoja de ruta posterior al estado del arte

| Fase | Resultado esperado | Estado al cierre de la semana 7 |
| --- | --- | --- |
| 1. Plataforma | Aplicación registrada, secretos, base `terceros`, tópico, suscripción y simulador | Parcial: integración de plataforma fusionada ([#65](https://github.com/lfnavarroj1/sport-app-platform/pull/65)); falta registrar la aplicación en Strava y validar con secretos reales |
| 2. Backend Terceros | OAuth, almacenamiento cifrado, sincronización manual, normalización y outbox | **Integrada** ([#72](https://github.com/lfnavarroj1/sport-app-backend/pull/72)) |
| 3. Entrenamientos | Consumidor idempotente y proyección `source = STRAVA` en HU011/HU033 | **Integrada** ([#72](https://github.com/lfnavarroj1/sport-app-backend/pull/72)) |
| 4. Móvil | Consentimiento, Custom Tabs, estado, sincronización y desvinculación | **Integrada** ([#39](https://github.com/lfnavarroj1/sport-app-movil/pull/39) y [#40](https://github.com/lfnavarroj1/sport-app-movil/pull/40)); móvil `v0.3.0` publicada |
| 5. Validación | EXP-002, pruebas de resiliencia y E2E real controlado | Parcial: EXP-002 y resiliencia verificadas con simulador; EXP-002 real, carga Locust y E2E real dependen de la fase 1 |
| 6. Evolución | Webhooks y streams detallados según necesidad y autorización | Fuera del MVP; documentado |

#### 3.8.13 Implementación integrada del backend

El [PR #72 del backend](https://github.com/lfnavarroj1/sport-app-backend/pull/72) (merge `e046220`) implementa el diseño anterior en `third_party_management`, `training_management` y `bff-mobile`. Los nombres del código integrado difieren de los nombres ilustrativos de las secciones 3.8.2 y 3.8.3:

| Concepto del diseño | Elemento integrado |
| --- | --- |
| Puerto `ExternalTrainingProvider` | `ActivityProviderGateway` en `application/ports.py`. Entrega solo el modelo neutral `NormalizedActivity`, más `RejectedActivity` con su motivo |
| `StravaAdapter` | Cliente HTTPX en `infrastructure/strava/client.py`: timeouts de 2 s y 5 s, hasta 2 reintentos con backoff y jitter, `429` sin reintento respetando `X-RateLimit-Usage`, y circuito de 60 s tras 5 fallos |
| Traductor o mapper `strava-activity.v1` | `infrastructure/strava/mapping.py`. El dominio ya no interpreta `sport_type`, `start_date` ni otros campos de Strava |
| Simulador o fake del puerto | `testing/strava_simulator.py`, usado en las pruebas y en EXP-002 |
| Evento interno | `actividad.importada.v1` en `sportapp.terceros.v1`, con `ordering_key = user_id` y outbox en la misma transacción |
| Endpoints de 3.8.5 | Publicados en `bff-mobile` 0.22.0: 4 operaciones autenticadas y el callback público |

| Verificación | Resultado |
| --- | --- |
| CI del PR ([run 43763991974](https://github.com/lfnavarroj1/sport-app-backend/actions/runs/43763991974)) | quality, unit, secrets, security, las 8 imágenes e integration-coverage en verde: 2.949 pruebas, 96 % de cobertura |
| Criterios de aceptación | CA1–CA9 cubiertos con pruebas. CA10 (EXP-002) cumplido solo con simulador: p95 total de 1,37 s para 50 actividades |
| Versiones | `third-party-management` 0.2.0, `training-management` 0.21.0 y `bff-mobile` 0.22.0 |

**Diferencia abierta con la sección 3.8.4:** la renovación de tokens integrada sigue ADR-042 y renueva cuando faltan menos de cinco minutos. El umbral de 3.600 segundos que propone esta página no está implementado; requiere actualizar ADR-042 y abrir una tarea de backend.

**Por ratificar** (cuerpo del PR #72):
- `409 integration_not_linked`;
- el catálogo de `error_code`;
- `DELETE` → `204`;
- `DENIED` cuando falta `activity:read`;
- `ERROR` cuando la cuenta Strava pertenece a otro atleta;
- la subclave HKDF;
- el estado `EXPIRED`;
- el umbral de publicación de EXP-002;
- el conteo del circuito por intento.

**Riesgos declarados:**
- Una corrida con una excepción no prevista se vuelve a reclamar sin límite.
- Si se pierde el arrendamiento, se descartan los tokens renovados.
- `ERROR` por atleta de otro usuario no revoca la autorización recién concedida.
- Los scopes siguen en el dominio como política.

## 4. Tablero del proyecto — 15 puntos

El tablero oficial es [SportApp Platform — Project 4](https://github.com/users/lfnavarroj1/projects/4). Al cierre de la semana 7 conserva 43 historias, 107 PHU y 107 puntos de valor, todos en estado aceptado.

| Estado general | Historias | PHU | Valor |
| --- | ---: | ---: | ---: |
| Aceptada / Done | 43 | 107 | 107 |
| En curso / In Progress | 0 | 0 | 0 |
| **Total** | **43** | **107** | **107** |

### 4.1 Foco de la entrega 3 de 3: cierre del Sprint 3

| Estado | Historias | PHU | Valor | Detalle |
| --- | ---: | ---: | ---: | --- |
| Aceptada / Done | 14 | 34 | 26 | HU004, HU009, HU017, HU018, HU022, HU025, HU026, HU027, HU029, **HU031**, HU036, HU037, HU038 y HU039 |
| En curso / In Progress | 0 | 0 | 0 | — |
| **Total Sprint 3** | **14** | **34** | **26** | **14 finalizadas** |

Cambio de la semana 7 en el Project:
- **HU031:** pasó de `En curso`/`In Progress` (50 %) a `Aceptada`/`Done` al 100 %, con la evidencia del backend [#72](https://github.com/lfnavarroj1/sport-app-backend/pull/72) y del móvil [#39](https://github.com/lfnavarroj1/sport-app-movil/pull/39) y [#40](https://github.com/lfnavarroj1/sport-app-movil/pull/40).

`Status` controla la columna operativa (`Todo`, `In Progress`, `Done`) y `Estado` expresa la situación verificable (`Backlog`, `En curso`, `Aceptada`, `Bloqueada`). Los PR son evidencia y no duplican PHU ni valor.

## 5. Video con evidencias — 15 puntos

El video de la semana 7 presenta las evidencias de la **entrega 3 de 3 (cierre) del Sprint 3**:

| Evidencia | Enlace |
| --- | --- |
| YouTube — semana 7 | https://youtu.be/QpJCofwZURc |
| VoiceThread — semana 7 | https://voicethread.com/myvoice/thread/34797956 |

## 6. Enlaces oficiales

| Recurso | Enlace |
| --- | --- |
| Plataforma | [`sport-app-platform`](https://github.com/lfnavarroj1/sport-app-platform) |
| Backend | [`sport-app-backend`](https://github.com/lfnavarroj1/sport-app-backend) |
| Frontend web | [`sport-app-frontend`](https://github.com/lfnavarroj1/sport-app-frontend) |
| Aplicación móvil | [`sport-app-movil`](https://github.com/lfnavarroj1/sport-app-movil) |
| Descarga del APK móvil | [APK `sportapp-movil-v0.3.0-sistema-v0.2.0.apk`](https://github.com/lfnavarroj1/sport-app-movil/releases/download/v0.3.0/sportapp-movil-v0.3.0-sistema-v0.2.0.apk) · [release móvil v0.3.0](https://github.com/lfnavarroj1/sport-app-movil/releases/tag/v0.3.0) · [SHA256SUMS](https://github.com/lfnavarroj1/sport-app-movil/releases/download/v0.3.0/SHA256SUMS) |
| Web (aplicación desplegada) | [https://web-661510407464.us-central1.run.app/](https://web-661510407464.us-central1.run.app/) · [release del frontend v0.3.0](https://github.com/lfnavarroj1/sport-app-frontend/releases/tag/v0.3.0) |
| Tablero | [SportApp Platform — Project 4](https://github.com/users/lfnavarroj1/projects/4) |
| Esta entrega | [Entrega de la semana 7](https://github.com/lfnavarroj1/sport-app-platform/wiki/08-7-entrega-semana-7) |

[Volver a Entregas semanales](08-entregas)
