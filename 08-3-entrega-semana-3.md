# Entrega semana 3

> Estado: **En consolidación**. Fecha de corte documental: 25 de octubre de 2026, hora de Bogotá.

## Resumen

| Campo | Valor |
| --- | --- |
| Grupo | Grupo 17 |
| Estudiante y único integrante | Luis Felipe Navarro Julio |
| Periodo | 19 al 25 de octubre de 2026 |
| Sprint o fase | Sprint 2, primera semana; consolidación del cierre de Sprint 1 y Sprint 2 |
| Alcance seleccionado | Sprint 1: 10 HU, 27 PHU y 32 de valor · Sprint 2: 9 HU, 20 PHU y 29 de valor |
| Objetivo semanal | Consolidar la finalización de los dos primeros sprints y conservar evidencia verificable de integración, pruebas y avance |
| Repositorio integrador | [`sport-app-platform`](https://github.com/lfnavarroj1/sport-app-platform) |
| Tablero | [SportApp Platform — Project 4](https://github.com/users/lfnavarroj1/projects/4) |

| Resultado consolidado | Sprint 1 | Sprint 2 | Total |
| --- | ---: | ---: | ---: |
| HU seleccionadas | 10 | 9 | 19 |
| HU finalizadas en `develop` | 10 de 10 | 9 de 9 | 19 de 19 |
| Velocidad del sprint | 27 PHU | 20 PHU | 47 PHU |
| Valor entregado | 32 | 29 | 61 |
| HU incluidas en releases publicadas | 5 | 2 | 7 |
| PHU publicados | 17 | 4 | 21 |
| Valor publicado | 19 | 6 | 25 |

Los 19 elementos seleccionados tienen todos sus componentes aplicables integrados en `develop` y no existen pull requests abiertos en los cuatro repositorios. Con el criterio adoptado —una HU está finalizada al completar esa integración— se declara la **finalización de Sprint 1 y Sprint 2**. La última publicación disponible cubre siete HU; este dato se informa por separado y no reduce la velocidad ni el valor entregado.

La entrega se presenta en el mismo orden de la rúbrica. Los datos aún no consolidados permanecen como `N/D`; no se convierten en cero ni se infieren a partir de un commit aislado.

## Configuración del ambiente de trabajo DevOps — 55 puntos

### Parametrización de integración continua / despliegue continuo — 10 puntos

| Repositorio | Controles parametrizados | Evidencia disponible | Estado al corte |
| --- | --- | --- | --- |
| Backend | Calidad, pruebas unitarias, secretos, integración y cobertura, seguridad y construcción de ocho imágenes | [CI del PR backend #59](https://github.com/lfnavarroj1/sport-app-backend/actions/runs/40175174326) | Ejecución representativa completada; release posterior a `v0.2.0` pendiente |
| Frontend web | Formato, lint, tipos, pruebas unitarias, cobertura, seguridad, build, Playwright y contenedor | [CI del PR frontend #42](https://github.com/lfnavarroj1/sport-app-frontend/actions/runs/40174752446) | Ejecución representativa en verde; release posterior a `v0.2.0` pendiente |
| Aplicación móvil | Calidad, pruebas unitarias, pruebas instrumentadas, secretos y APK | [CI del PR móvil #19](https://github.com/lfnavarroj1/sport-app-movil/actions/runs/40175699948) | Ejecución representativa en verde; release móvil pendiente |
| Plataforma | Validación de Markdown, YAML, JSON, scripts y pruebas de Terraform por entorno y módulo | [validate-platform 40078925455](https://github.com/lfnavarroj1/sport-app-platform/actions/runs/40078925455) | Validación en verde; no equivale por sí sola a una nueva release coordinada |

La integración continua se ejecuta por repositorio y por pull request. El flujo de `develop` no se presenta como despliegue productivo automático. La publicación coordinada de una nueva versión de la solución continúa pendiente de consolidación.

![Integración continua del frontend web en verde](assets/entregas/semana-03/fig-1-integracion-continua-frontend.png)

*Figura 1. Workflow `ci-web` del frontend web para el PR #46 de release (`release: Frontend web v0.3.0`, [run 40250805430](https://github.com/lfnavarroj1/sport-app-frontend/actions/runs/40250805430)). Los seis jobs terminan en verde (`quality`, `unit-tests`, `security`, `container`, `build` y `e2e`), con una duración total de 5 min 7 s y 3 artefactos.*

![Integración continua del backend en verde](assets/entregas/semana-03/fig-2-integracion-continua-backend.png)

*Figura 2. Workflow `ci` del backend para el PR #67 de HU030 ([run 40223176660](https://github.com/lfnavarroj1/sport-app-backend/actions/runs/40223176660)). Terminan en verde `quality`, `unit`, `secrets`, `integration-coverage` y `security`, y los 8 jobs de la matriz construyen las imágenes de cada componente. Duración total: 15 min 20 s.*

### Sprint Backlog y asignación por integrante — 10 puntos

Todas las HU están asignadas a **Luis Felipe Navarro Julio (`lfnavarroj1`)**, único integrante del Grupo 17. La selección completa también quedó registrada en [Planeación y sprints](02-planeacion-y-sprints#historias-de-usuario-seleccionadas).

#### Historias seleccionadas — Sprint 1

| HU | Historia | Canal | PHU | Valor | Finalización | Publicación |
| --- | --- | --- | ---: | ---: | --- | --- |
| HU001 | Registrar usuario | Web | 5 | 5 | Finalizada | Publicada en `v0.2.0` |
| HU003 | Iniciar sesión | Web y móvil | 2 | 5 | Finalizada | Pendiente de release móvil |
| HU010 | Crear plan de entrenamiento | Web | 5 | 5 | Finalizada | Publicada en `v0.2.0` |
| HU011 | Ver historial de entrenamiento | Web | 2 | 2 | Finalizada | Publicada en `v0.2.0` |
| HU020 | Visualizar disponibilidad | Web | 2 | 3 | Finalizada | Publicada en `v0.2.0` |
| HU021 | Crear evento masivo | Web | 3 | 4 | Finalizada | Publicada en `v0.2.0` |
| HU023 | Consultar calendario de eventos | Web | 2 | 3 | Finalizada | Pendiente de nueva release backend/web |
| HU032 | Iniciar o finalizar entrenamiento | Móvil | 2 | 3 | Finalizada | Pendiente de release móvil |
| HU034 | Calcular FTP y VO₂max | Móvil | 2 | 1 | Finalizada | Pendiente de release móvil |
| HU035 | Ver calendario deportivo | Móvil | 2 | 1 | Finalizada | Pendiente de release móvil |
| **Total** | **10 HU** | — | **27** | **32** | **10 finalizadas** | **5 publicadas** |

#### Historias seleccionadas — Sprint 2

| HU | Historia | Canal | PHU | Valor | Finalización | Publicación |
| --- | --- | --- | ---: | ---: | --- | --- |
| HU005 | Registrar datos demográficos y fisiológicos | Web | 2 | 3 | Finalizada | Publicada anticipadamente en `v0.2.0` |
| HU006 | Registrar hábitos deportivos | Web | 2 | 3 | Finalizada | Pendiente de nueva release backend/web |
| HU014 | Crear plan de alimentación | Web | 3 | 4 | Finalizada | Pendiente de nueva release backend/web |
| HU015 | Crear servicio | Web | 3 | 4 | Finalizada | Pendiente de nueva release backend/web |
| HU016 | Seleccionar o cambiar plan de afiliación | Web | 2 | 4 | Finalizada | Pendiente de nueva release backend/web |
| HU019 | Publicar servicios | Web | 2 | 3 | Finalizada | Pendiente de nueva release backend/web |
| HU024 | Publicar evento | Web | 2 | 3 | Finalizada | Publicada anticipadamente en `v0.2.0` |
| HU028 | Sugerir planes de entrenamiento | Web y móvil | 2 | 3 | Finalizada | Pendiente de releases compatibles |
| HU033 | Ver tablero de entrenamientos | Móvil | 2 | 2 | Finalizada | Pendiente de release móvil |
| **Total** | **9 HU** | — | **20** | **29** | **9 finalizadas** | **2 publicadas** |

### Commits / pullrequest — 15 puntos

Los siguientes pull requests aportan evidencia del Sprint 2. Todos los PR enumerados están integrados en `develop`, salvo los de versiones anteriores que ya estaban contenidos en `v0.2.0`. Una vez integrados todos los componentes aplicables, la HU se considera finalizada; la release se registra en forma independiente.

| HU | Backend | Frontend web | Móvil | Resultado técnico disponible |
| --- | --- | --- | --- | --- |
| HU005 | Incluida en `v0.2.0` | Incluida en `v0.2.0` | No aplica | Finalizada y publicada anticipadamente |
| HU006 | [PR #37](https://github.com/lfnavarroj1/sport-app-backend/pull/37) | [PR #33](https://github.com/lfnavarroj1/sport-app-frontend/pull/33) | No aplica | Integrada en `develop` |
| HU014 | [PR #36](https://github.com/lfnavarroj1/sport-app-backend/pull/36) | [PR #31](https://github.com/lfnavarroj1/sport-app-frontend/pull/31) | No aplica | Integrada en `develop` |
| HU015 | [PR #13](https://github.com/lfnavarroj1/sport-app-backend/pull/13) | [PR #29](https://github.com/lfnavarroj1/sport-app-frontend/pull/29) | No aplica | Backend previo y web integrada |
| HU016 | [PR #38](https://github.com/lfnavarroj1/sport-app-backend/pull/38) | [PR #34](https://github.com/lfnavarroj1/sport-app-frontend/pull/34) | No aplica | Integrada en `develop` |
| HU019 | [PR #18](https://github.com/lfnavarroj1/sport-app-backend/pull/18) | [PR #30](https://github.com/lfnavarroj1/sport-app-frontend/pull/30) | No aplica | Backend previo y web integrada |
| HU024 | Incluida en `v0.2.0` | Incluida en `v0.2.0` | No aplica | Finalizada y publicada anticipadamente |
| HU028 | [PR #43](https://github.com/lfnavarroj1/sport-app-backend/pull/43) | [PR #39](https://github.com/lfnavarroj1/sport-app-frontend/pull/39) | [PR #17](https://github.com/lfnavarroj1/sport-app-movil/pull/17) | Integrada en los tres `develop` |
| HU033 | [PR #40](https://github.com/lfnavarroj1/sport-app-backend/pull/40) | No aplica | [PR #18](https://github.com/lfnavarroj1/sport-app-movil/pull/18) y [corrección #19](https://github.com/lfnavarroj1/sport-app-movil/pull/19) | Finalizada; release móvil pendiente |

### Flujo de trabajo y estrategia de versionamiento — 10 puntos

El trabajo de una HU mantiene el mismo recorrido en cada repositorio: rama `feature/HUxxx-*` o `fix/HUxxx-*`, CI, pull request e integración en `develop`. Cuando todos sus componentes aplicables están integrados, la HU se considera **finalizada**. La publicación es una operación posterior y se divide en tres releases separadas, cada una con su propio script, PR, aprobación, tag y cadencia: cloud (backend y frontend web), móvil y plataforma:

#### Flujo de trabajo y estrategia de versionamiento

![Flujo de trabajo y estrategia de versionamiento por repositorio](assets/entregas/semana-02/flujo-trabajo-versionamiento-repositorios.svg)

*Flujo por repositorio reutilizado de la entrega anterior: cada componente conserva sus ramas, CI, pull request hacia `develop`, promoción controlada a `main` y tag SemVer. La integración en `develop` determina la finalización de la HU; la publicación se registra posteriormente.*

| Recorrido de release | Componentes | Script lanzador en `sport-app-platform` | Artefacto y destino |
| --- | --- | --- | --- |
| Cloud | Backend y frontend web | `scripts/sportapp-release.ps1` | Imágenes OCI por digest; Cloud Build las publica y Cloud Deploy las promueve a GCP con aprobación humana |
| Móvil | Aplicación Android | `scripts/sportapp-release-movil.ps1` | APK firmado, `SHA256SUMS` y `artifact.txt` adjuntos a la GitHub Release; no pasa por Cloud Build ni Cloud Deploy |
| Plataforma | Versión del sistema de `sport-app-platform` por sprint | `scripts/sportapp-release-plataforma.ps1` | `release-manifest.yaml` en `released`, copia inmutable `releases/vX.Y.Z.yaml`, tag y GitHub Release de `sport-app-platform`; no construye ni despliega |
| Promoción cloud | Versiones backend/web ya publicadas | `scripts/sportapp-gcp.ps1 promote` | Despliegue de los mismos digests en GKE y Cloud Run; nunca aprueba automáticamente los rollouts |

#### Estrategia de release de SportApp

![Tres releases separadas: cloud, móvil y plataforma](assets/entregas/semana-03/estrategia-release-separada.svg)

*Diagrama operativo de releases. Son tres ejecuciones independientes: ninguna dispara a otra. La release cloud publica las imágenes de backend y frontend y es la única que llega a GCP, mediante `promote` y Cloud Deploy. La release móvil publica el APK firmado en su GitHub Release. La release de plataforma publica la versión del sistema de `sport-app-platform` con su propio GitFlow, sin construir ni desplegar.*

#### Lanzamiento de backend y frontend web

Desde la raíz de `sport-app-platform`, el operador valida el entorno, revisa qué cambios existen entre `develop` y `main` y ejecuta la release:

```powershell
.\scripts\sportapp-release.ps1 check
.\scripts\sportapp-release.ps1 status
.\scripts\sportapp-release.ps1 release
```

El comando `release` crea o reutiliza los PR `develop` → `main`, espera la CI, solicita aprobación humana, fusiona, crea los tags SemVer y las GitHub Releases, espera `release-validation`/`release-web` y observa los triggers `release-backend` y `release-frontend` de Cloud Build. Al terminar actualiza los submódulos y `release-manifest.yaml` únicamente con versiones que tengan imágenes publicadas. Para liberar un solo componente o controlar el incremento se usa, por ejemplo:

```powershell
.\scripts\sportapp-release.ps1 release -Repos backend -Bump patch
```

Crear las imágenes todavía no las despliega. La promoción de versiones exactas a GCP se inicia después y por separado:

```powershell
.\scripts\sportapp-gcp.ps1 promote -BackendVersion vX.Y.Z -FrontendVersion vA.B.C
```

Con ambas versiones, el script espera primero el promotor del backend y luego el del frontend, que se valida contra ese backend. Cloud Deploy detiene cada rollout hasta recibir aprobación humana; el script no aprueba despliegues.

#### Lanzamiento de la aplicación móvil

La release móvil no se incluye en el comando cloud. Se valida y publica con su propio script:

```powershell
.\scripts\sportapp-release-movil.ps1 check
.\scripts\sportapp-release-movil.ps1 status
.\scripts\sportapp-release-movil.ps1 release
```

El script gestiona el PR `develop` → `main`, las pruebas, la aprobación, el tag SemVer y el workflow `release-mobile`. Después compila desde el commit exacto del tag, firma el APK en la estación del operador, verifica `versionName`/`versionCode`, calcula SHA-256, adjunta los tres archivos de evidencia a la GitHub Release y actualiza la referencia móvil de la plataforma. La clave privada de firma no sale de la estación del operador. Aunque el APK consume el `bff-mobile` productivo, publicarlo no crea ni despliega recursos en GCP.

#### Lanzamiento de la plataforma

La release de plataforma tampoco se incluye en los comandos anteriores. Publica la versión de `sport-app-platform`, que es la versión del sistema SportApp en un sprint, con las HU aceptadas en la revisión:

```powershell
.\scripts\sportapp-release-plataforma.ps1 check
.\scripts\sportapp-release-plataforma.ps1 status
.\scripts\sportapp-release-plataforma.ps1 release -Stories HU001,HU010
```

El script sigue el GitFlow propio de la plataforma. Crea `release/vX.Y.Z` desde `develop` en un worktree temporal y escribe `release-manifest.yaml` en `released`, junto con su copia inmutable `releases/vX.Y.Z.yaml`, validados por esquema. Para eso lee las versiones de los componentes que ya están publicadas, sin ejecutar sus releases. Después abre el PR hacia `main`, pide aprobación, fusiona y crea el tag y la GitHub Release de la plataforma. Al final devuelve el manifiesto a `develop` en `draft`, con la versión siguiente abierta. No construye imágenes ni despliega.

Al corte de esta entrega, backend y frontend web conservan `v0.2.0` como última release publicada, la aplicación móvil aún no registra una release y la plataforma conserva su manifiesto candidato `0.1.0` en `draft`, sin versión de plataforma publicada. Por ello, estos comandos documentan el mecanismo implementado; no se afirma una ejecución productiva que todavía no cuenta con evidencia.

### Ejecución de pruebas — 10 puntos

| Componente | Ejecución verificable | Resultado observado |
| --- | --- | --- |
| Backend | [Run 40175174326](https://github.com/lfnavarroj1/sport-app-backend/actions/runs/40175174326) | Calidad, unidad, secretos, seguridad, integración/cobertura e imágenes completadas; el total consolidado de pruebas queda `N/D` en esta entrega |
| Frontend web | [Run 40174752446](https://github.com/lfnavarroj1/sport-app-frontend/actions/runs/40174752446) | 1.807 pruebas unitarias; 97,98 % de sentencias; 93,41 % de ramas; 198 recorridos Playwright locales aprobados |
| Aplicación móvil | [Run 40175699948](https://github.com/lfnavarroj1/sport-app-movil/actions/runs/40175699948) | Calidad, pruebas unitarias, cobertura generada, pruebas instrumentadas y build aprobados; porcentaje consolidado `N/D` |
| Plataforma | [Run 40078925455](https://github.com/lfnavarroj1/sport-app-platform/actions/runs/40078925455) | Validación de estructura y 52 pruebas Terraform aprobadas en los entornos y módulos mostrados |

Las pruebas Playwright del frontend se ejecutan sobre la aplicación local sin BFF real; por tanto, no se presentan como una prueba E2E integrada de toda la solución.

![Cobertura consolidada del backend](assets/entregas/semana-03/fig-3-cobertura-backend.png)

*Figura 3. Paso «Cobertura consolidada (umbral 80 %)» del job `integration-coverage` del backend ([run 40223176660](https://github.com/lfnavarroj1/sport-app-backend/actions/runs/40223176660/job/121258952779)). El reporte por archivo cierra con un total de **96 %** sobre 30.478 sentencias, por encima del umbral de 80 % que exige la CI.*

### Code coverage

Como en la entrega anterior, no se mezclan métricas incompatibles. El backend publica una cobertura combinada y la web separa sentencias y ramas.

| Componente | Ejecución | Métrica | Cobertura |
| --- | --- | --- | --- |
| Backend | [Run 40223176660](https://github.com/lfnavarroj1/sport-app-backend/actions/runs/40223176660/job/121258952779) (`integration-coverage`) | Combinada, 30.478 sentencias | 96 % (umbral 80 %) |
| Frontend web | [Run 40250805430](https://github.com/lfnavarroj1/sport-app-frontend/actions/runs/40250805430) (`unit-tests`, 1.900 pruebas) | Sentencias / ramas / funciones / líneas | 97,97 % / 93,16 % / 96,95 % / 98,05 % |

![Cobertura de código al cierre de la semana 3](assets/entregas/semana-03/code-coverage-semana-3.svg)

*Figura 4. Backend reporta 96 % combinado; la web, 97,97 % de sentencias y 93,16 % de ramas. Ambos superan el umbral de referencia de 80 %.*

### Peer review — opcional

No se reclama este criterio. El proyecto tiene un solo integrante y no existe una aprobación registrada por una persona distinta del autor. Una revisión automática o una corrección solicitada por una herramienta no sustituye el peer review humano.

### Revisión automática de código — opcional

| Repositorio | Controles automáticos observados |
| --- | --- |
| Backend | Ruff, mypy, Bandit, pip-audit, Gitleaks, pruebas y cobertura |
| Frontend web | Formato, lint, tipos, auditoría, pruebas, cobertura, Playwright y contenedor |
| Aplicación móvil | Lint, pruebas unitarias, pruebas instrumentadas, cobertura, secretos y APK |
| Plataforma | Validación de Markdown/YAML/JSON/scripts, `terraform validate` y `terraform test` |

Estos controles aportan evidencia adicional de calidad, pero no reemplazan la revisión humana.

## Evidencias de avance semanal — 15 puntos

Burndown, velocity y value se consolidan únicamente en figuras actualizadas: una para las cuatro semanas de Sprint 1 y Sprint 2 y otra para las siete semanas del proyecto completo. La semana 3 presenta dos perfiles por cada métrica:

- **Desarrollo:** evolución semanal del alcance seleccionado para Sprint 1 y Sprint 2.
- **Proyecto completo:** avance acumulado sobre el backlog vigente de 107 PHU y 107 puntos de valor.

Las series de desarrollo muestran las cuatro semanas de Sprint 1 y Sprint 2; las series de proyecto muestran las siete semanas de los tres sprints. La medición real termina en `Fin semana 3`: los cortes futuros permanecen visibles únicamente como plan. Una HU suma como finalizada cuando todos sus componentes aplicables están integrados en `develop`.

### Burndown chart — 5 puntos

#### Sprint 1 y Sprint 2 — cuatro semanas

| Corte | Saldo esperado | Saldo real |
| --- | ---: | ---: |
| Inicio | 47 | 47 |
| Fin semana 1 | 33,5 | 47 |
| Fin semana 2 | 20 | 26 |
| Fin semana 3 | 10 | **0** |
| Fin semana 4 | 0 | `N/D` |

![Burndown de desarrollo acumulado hasta la semana 3](assets/entregas/semana-03/burndown-desarrollo-semanas-1-3.svg)

*Figura S3-02. El área azul identifica Sprint 1 —semanas 1 y 2— y el área verde identifica Sprint 2 —semanas 3 y 4—. La curva real termina en semana 3 con las 47 PHU finalizadas y saldo cero; semana 4 se conserva como referencia planificada, sin inventar una medición futura.*

#### Proyecto completo — siete semanas

| Corte | Saldo esperado del backlog | Saldo real del backlog |
| --- | ---: | ---: |
| Inicio | 107 | 107 |
| Fin semana 1 | 107 | 107 |
| Fin semana 2 | 80 | 86 |
| Fin semana 3 | 80 | **60** |
| Fin semana 4 | 60 | `N/D` |
| Fin semana 5 | 60 | `N/D` |
| Fin semana 6 | 60 | `N/D` |
| Fin semana 7 | 26 | `N/D` |

![Burndown del proyecto completo hasta la semana 3](assets/entregas/semana-03/burndown-proyecto-semanas-1-3.svg)

*Figura S3-03. El proyecto completo muestra Sprint 1 en las semanas 1–2, Sprint 2 en las semanas 3–4 y Sprint 3 en las semanas 5–7. La curva real termina en semana 3 con 60 PHU pendientes; las semanas 4–7 muestran únicamente la trayectoria planificada.*

### Velocity chart — 5 puntos

#### Sprint 1 y Sprint 2 — cuatro semanas

| Corte | Avance esperado | Avance real finalizado |
| --- | ---: | ---: |
| Inicio | 0 | 0 |
| Fin semana 1 | 13,5 | 0 |
| Fin semana 2 | 27 | 21 |
| Fin semana 3 | 37 | **47** |
| Fin semana 4 | 47 | `N/D` |

![Velocity de desarrollo acumulada hasta la semana 3](assets/entregas/semana-03/velocity-desarrollo-semanas-1-3.svg)

*Figura S3-05. El área azul identifica Sprint 1 —semanas 1 y 2— y el área verde identifica Sprint 2 —semanas 3 y 4—. La curva real termina en semana 3 con 47 PHU finalizadas; semana 4 conserva únicamente el cierre planificado de 47 PHU.*

#### Proyecto completo — siete semanas

| Corte | Avance esperado por cierres de sprint | Avance real finalizado |
| --- | ---: | ---: |
| Inicio | 0 | 0 |
| Fin semana 1 | 0 | 0 |
| Fin semana 2 | 27 | 21 |
| Fin semana 3 | 27 | **47** |
| Fin semana 4 | 47 | `N/D` |
| Fin semana 5 | 47 | `N/D` |
| Fin semana 6 | 47 | `N/D` |
| Fin semana 7 | 81 | `N/D` |

![Velocity del proyecto completo hasta la semana 3](assets/entregas/semana-03/velocity-proyecto-semanas-1-3.svg)

*Figura S3-06. El proyecto completo muestra Sprint 1 en las semanas 1–2, Sprint 2 en las semanas 3–4 y Sprint 3 en las semanas 5–7. La curva real termina en semana 3 con 47 PHU finalizadas; las semanas 4–7 muestran solo la trayectoria planificada hasta 81 PHU, pues 26 PHU del backlog permanecen sin asignar a sprint.*

### Value chart — 5 puntos

#### Sprint 1 y Sprint 2 — cuatro semanas

| Corte | Valor esperado | Valor real finalizado |
| --- | ---: | ---: |
| Inicio | 0 | 0 |
| Fin semana 1 | 16 | 0 |
| Fin semana 2 | 32 | 25 |
| Fin semana 3 | 46,5 | **61** |
| Fin semana 4 | 61 | `N/D` |

![Value de desarrollo acumulado hasta la semana 3](assets/entregas/semana-03/value-desarrollo-semanas-1-3.svg)

*Figura S3-08. El área azul identifica Sprint 1 —semanas 1 y 2— y el área verde identifica Sprint 2 —semanas 3 y 4—. La curva real termina en semana 3 con 61 puntos finalizados; semana 4 conserva únicamente el cierre planificado de 61 puntos.*

#### Proyecto completo — siete semanas

| Corte | Valor esperado por cierres de sprint | Valor real finalizado |
| --- | ---: | ---: |
| Inicio | 0 | 0 |
| Fin semana 1 | 0 | 0 |
| Fin semana 2 | 32 | 25 |
| Fin semana 3 | 32 | **61** |
| Fin semana 4 | 61 | `N/D` |
| Fin semana 5 | 61 | `N/D` |
| Fin semana 6 | 61 | `N/D` |
| Fin semana 7 | 87 | `N/D` |

![Value del proyecto completo hasta la semana 3](assets/entregas/semana-03/value-proyecto-semanas-1-3.svg)

*Figura S3-09. El proyecto completo muestra Sprint 1 en las semanas 1–2, Sprint 2 en las semanas 3–4 y Sprint 3 en las semanas 5–7. La curva real termina en semana 3 con 61 puntos finalizados; las semanas 4–7 muestran solo la trayectoria planificada hasta 87 puntos, pues 20 puntos de valor del backlog permanecen sin asignar a sprint.*

## Tablero del Proyecto — 15 puntos

El [Project 4](https://github.com/users/lfnavarroj1/projects/4) contiene **55 elementos**, de los cuales **43 son historias de usuario**. Después de la sincronización verificada el 25 de octubre de 2026, las 43 HU se distribuyen así:

| Estado visible | HU |
| --- | ---: |
| Aceptada | 19 |
| En curso | 2 |
| Backlog | 22 |
| **Total** | **43** |

Las 19 historias seleccionadas de Sprint 1 y Sprint 2 tienen responsable, PHU, valor, sprint, versión objetivo y evidencia. Las diez HU de Sprint 1 y las nueve de Sprint 2 quedaron en `Aceptada`, con `Status: Done`, avance verificable de 100 % y fecha de aceptación del 25 de octubre para las doce historias que estaban desactualizadas. El resumen del Project también separa explícitamente la finalización por integración en `develop` de la publicación en releases. Las dos HU que continúan `En curso` —HU004 y HU041— no pertenecen al cierre de los dos primeros sprints.

## 9. Video con evidencias y funcionalidad — 15 puntos

El video continúa pendiente de publicación. Debe demostrar registro, plan de entrenamiento, historial, disponibilidad, creación y publicación de eventos, además de las releases y los gráficos de cierre.

| Evidencia | Estado |
| --- | --- |
| Youtube | https://youtu.be/wiLPBfuGLN0|
| Enlace del video VoiceThread | https://voicethread.com/myvoice/thread/34623510 |

## 10. Enlaces oficiales del proyecto

| Recurso | Enlace |
| --- | --- |
| Repositorio integrador y de infraestructura | [`sport-app-platform`](https://github.com/lfnavarroj1/sport-app-platform) |
| Repositorio backend | [`sport-app-backend`](https://github.com/lfnavarroj1/sport-app-backend) |
| Repositorio frontend web | [`sport-app-frontend`](https://github.com/lfnavarroj1/sport-app-frontend) |
| Repositorio móvil | [`sport-app-movil`](https://github.com/lfnavarroj1/sport-app-movil) |
| Tablero de actividades | [SportApp Platform — GitHub Project](https://github.com/users/lfnavarroj1/projects/4) |
| Wiki del proyecto | [SportApp Platform Wiki](https://github.com/lfnavarroj1/sport-app-platform/wiki) |
| Versión web de esta entrega | [Entrega de la semana 3](https://github.com/lfnavarroj1/sport-app-platform/wiki/08-3-entrega-semana-3) |

[Volver a Entregas semanales](08-entregas)