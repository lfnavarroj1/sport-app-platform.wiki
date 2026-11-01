# Entrega semana 4

> Estado: **Lista para revisión; video pendiente de publicación**. Fecha de corte documental: 1 de noviembre de 2026, hora de Bogotá.

## Resumen

| Campo | Valor |
| --- | --- |
| Grupo | Grupo 17 |
| Estudiante y único integrante | Luis Felipe Navarro Julio |
| Periodo | 26 de octubre al 1 de noviembre de 2026 |
| Sprint o fase | Cierre de Sprint 2 y consolidación del estado de Sprint 3 |
| Objetivo semanal | Consolidar el avance DevOps y las métricas de cierre de las semanas 1 a 4, junto con la retrospectiva y el detalle refinado de las historias del Sprint 3 |
| Repositorio integrador | [`sport-app-platform`](https://github.com/lfnavarroj1/sport-app-platform) |
| Tablero | [SportApp Platform — Project 4](https://github.com/users/lfnavarroj1/projects/4) |

## 1. Evidencias de avance DevOps — 25 puntos

### 1.1 Commits / pull request — 10 puntos

El periodo evaluado comprende del 26 de octubre al 1 de noviembre de 2026.

| HU o cambio | Repositorio | Rama | Pull request | Estado al corte | Evidencia de CI |
| --- | --- | --- | --- | --- | --- |
| Seguridad de dependencias | Backend | `fix/security-bump-dnspython-pyasn1` | [#70](https://github.com/lfnavarroj1/sport-app-backend/pull/70) | Fusionado en `develop` | Checks del PR aprobados |
| Release backend `v0.4.0` | Backend | `develop` → `main` | [#71](https://github.com/lfnavarroj1/sport-app-backend/pull/71) | Fusionado y publicado | [CI de release](https://github.com/lfnavarroj1/sport-app-backend/actions/runs/41303281036) |
| HU013 — historial de alimentación | Frontend web | `feature/HU013-ver-historial-alimentacion` | [#47](https://github.com/lfnavarroj1/sport-app-frontend/pull/47) | Fusionado en `develop` | Checks del PR aprobados |
| HU012 — historial de salud | Frontend web | `feature/HU012-ver-historial-molestias-lesiones` | [#49](https://github.com/lfnavarroj1/sport-app-frontend/pull/49) | Fusionado en `develop` | Checks del PR aprobados |
| HU030 — rutinas alimenticias | Frontend web | `feature/HU030-sugerir-rutinas-alimenticias` | [#50](https://github.com/lfnavarroj1/sport-app-frontend/pull/50) | Fusionado en `develop` | Checks del PR aprobados |
| Release web `v0.3.0` | Frontend web | `develop` → `main` | [#55](https://github.com/lfnavarroj1/sport-app-frontend/pull/55) | Fusionado y publicado | [CI de release](https://github.com/lfnavarroj1/sport-app-frontend/actions/runs/41298668329) |
| HU042 — reporte de salud | Aplicación móvil | `feature/HU042-reportar-molestia-lesion` | [#29](https://github.com/lfnavarroj1/sport-app-movil/pull/29) | Fusionado en `develop` | Checks del PR aprobados |
| HU043 — consumo de alimentos | Aplicación móvil | `feature/HU043-registrar-consumo-alimentos` | [#30](https://github.com/lfnavarroj1/sport-app-movil/pull/30) | Fusionado en `develop` | Checks del PR aprobados |
| HU037 — dispositivos de medición | Aplicación móvil | `feature/HU037-conectar-dispositivos-medicion` | [#34](https://github.com/lfnavarroj1/sport-app-movil/pull/34) | Fusionado en `develop` | Checks del PR aprobados |
| Release móvil `v0.2.0` | Aplicación móvil | `develop` → `main` | [#37](https://github.com/lfnavarroj1/sport-app-movil/pull/37) | Fusionado y publicado | [CI de release](https://github.com/lfnavarroj1/sport-app-movil/actions/runs/41322584154) |
| Release plataforma `v0.1.0` | Plataforma | `release/v0.1.0` → `main` | [#62](https://github.com/lfnavarroj1/sport-app-platform/pull/62) | Fusionado y publicado | [Validación](https://github.com/lfnavarroj1/sport-app-platform/actions/runs/41327462698) |
| Apertura de plataforma `v0.2.0` | Plataforma | `chore/abrir-v0.2.0` | [#63](https://github.com/lfnavarroj1/sport-app-platform/pull/63) | Fusionado en `develop` | Checks del PR aprobados |

#### Evidencia DevOps disponible

| Repositorio | Ejecución representativa de la semana 4 | Resultado |
| --- | --- | --- |
| Backend | [Run 41303281036](https://github.com/lfnavarroj1/sport-app-backend/actions/runs/41303281036) | Calidad, pruebas, seguridad, cobertura y ocho imágenes en verde |
| Frontend web | [Run 41298668329](https://github.com/lfnavarroj1/sport-app-frontend/actions/runs/41298668329) | Calidad, unidad, E2E, contenedor y build aprobados |
| Aplicación móvil | [Run 41322584154](https://github.com/lfnavarroj1/sport-app-movil/actions/runs/41322584154) | Calidad, unidad, instrumentación y APK aprobados |
| Plataforma | [Run 41327462698](https://github.com/lfnavarroj1/sport-app-platform/actions/runs/41327462698) | Validaciones y 99 pruebas aprobadas |

### 1.2 Flujo de trabajo y estrategia de versionamiento — 5 puntos

El flujo vigente continúa siendo independiente por repositorio:

1. Rama `feature/HUxxx-*` o `fix/HUxxx-*` desde `develop` actualizado.
2. Commits trazables y ejecución de CI.
3. Pull request hacia `develop`.
4. Integración después de aprobar los controles obligatorios.
5. Release posterior mediante PR de promoción, tag SemVer y artefactos verificables.

![Flujo de trabajo y estrategia de versionamiento por repositorio](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-04/flujo-trabajo-versionamiento-repositorios.svg)

*Figura 1. Flujo y estado de publicación al cierre de la semana 4. Backend alcanza `v0.4.0`, frontend web `v0.3.0`, móvil `v0.2.0` y la plataforma publica SportApp `v0.1.0` para el Sprint 1. Cada repositorio conserva su propio SemVer, CI, PR de release, tag y GitHub Release.*

| Recorrido de release | Componentes | Lanzador | Resultado verificado al corte |
| --- | --- | --- | --- |
| Cloud | Backend y frontend web | `scripts/sportapp-release.ps1` | Backend [`v0.4.0`](https://github.com/lfnavarroj1/sport-app-backend/releases/tag/v0.4.0) y frontend web [`v0.3.0`](https://github.com/lfnavarroj1/sport-app-frontend/releases/tag/v0.3.0) publicados |
| Móvil | Aplicación Android | `scripts/sportapp-release-movil.ps1` | Aplicación móvil [`v0.2.0`](https://github.com/lfnavarroj1/sport-app-movil/releases/tag/v0.2.0) publicada |
| Plataforma | Repositorio integrador | `scripts/sportapp-release-plataforma.ps1` | SportApp [`v0.1.0`](https://github.com/lfnavarroj1/sport-app-platform/releases/tag/v0.1.0), correspondiente al Sprint 1, publicada |

![Estrategia de releases separadas](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-03/estrategia-release-separada.svg)

*Figura 2. La release cloud, la release móvil y la release de plataforma son ejecuciones independientes y conservan su propia trazabilidad.*

#### Versiones publicadas durante la semana 4

| Repositorio | Release | Publicación, hora de Bogotá | Estado |
| --- | --- | --- | --- |
| Backend | [`v0.3.0`](https://github.com/lfnavarroj1/sport-app-backend/releases/tag/v0.3.0) | 1 de noviembre de 2026, 06:22 | Publicada |
| Backend | [`v0.4.0`](https://github.com/lfnavarroj1/sport-app-backend/releases/tag/v0.4.0) | 1 de noviembre de 2026, 07:00 | Publicada; versión más reciente |
| Frontend web | [`v0.3.0`](https://github.com/lfnavarroj1/sport-app-frontend/releases/tag/v0.3.0) | 1 de noviembre de 2026, 05:43 | Publicada; versión más reciente |
| Aplicación móvil | [`v0.1.0`](https://github.com/lfnavarroj1/sport-app-movil/releases/tag/v0.1.0) | 1 de noviembre de 2026, 09:10 | Publicada |
| Aplicación móvil | [`v0.2.0`](https://github.com/lfnavarroj1/sport-app-movil/releases/tag/v0.2.0) | 1 de noviembre de 2026, 10:42 | Publicada; versión más reciente |
| Plataforma | [`v0.1.0`](https://github.com/lfnavarroj1/sport-app-platform/releases/tag/v0.1.0) | 1 de noviembre de 2026, 11:40 | Publicada; versión más reciente |

#### Pantallazos de soporte de release e integración continua

![Promoción del backend hacia el clúster de producción](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-04/fugura_1%20promoviendo%20el%20cluster.png)

*Figura de soporte DevOps 1. Promoción aprobada de la release del backend desde el destino de migraciones hacia `production-gke` mediante Google Cloud Deploy. El pantallazo evidencia la versión `backend-gke-v0-4-0-1647cf0` y su implementación estable en el clúster.*

![Actualización de releases para el cierre de Sprint 2](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-04/fugura_2%20actualizaci%C3%B3n%20del%20release%20para%20el%20sprint%202.png)

*Figura de soporte DevOps 2. Actualización de las canalizaciones de entrega para el cierre de Sprint 2. Se observan las releases del backend `v0.4.0`, los BFF móvil y web, y el frontend web `v0.3.0`, con sus destinos de producción en Google Cloud Deploy.*

![Soporte de publicación de release e integración continua](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-04/figura%203_soporte%20de%20release%20y%20la%20integraci%C3%B3n%20conitnua.png)

*Figura de soporte DevOps 3. Historial de GitHub Actions del frontend web. La publicación `v0.3.0`, la validación sobre `main` y el pull request de release hacia `develop` aparecen finalizados correctamente, conservando la trazabilidad entre integración continua y release.*

![Detalle del workflow de release e integración continua](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-04/figura%204_soporte%20de%20release%20y%20la%20integraci%C3%B3n%20conitnua.png)

*Figura de soporte DevOps 4. Resumen del workflow `release-web` para `v0.3.0`. La ejecución finaliza con estado `Success` y muestra los trabajos `validate`, `checks`, `e2e`, `container` y `evidence`, además de cuatro artefactos publicados.*

Las releases son finales: ninguna figura como borrador o prerelease. La estrategia mantiene versionamiento SemVer independiente por repositorio. La release de plataforma identifica la versión coordinada de SportApp y no sustituye las versiones propias de backend, frontend web y móvil.

### 1.3 Ejecución de pruebas — 10 puntos

| Componente | Ejecución de la semana 4 | Pruebas ejecutadas | Resultado | Artefacto o reporte |
| --- | --- | ---: | --- | --- |
| Backend | [CI de la release `v0.4.0`](https://github.com/lfnavarroj1/sport-app-backend/actions/runs/41303281036) | 1.936 unitarias; 2.673 ejecuciones en el trabajo consolidado de integración y cobertura | Exitosa: calidad, seguridad, pruebas unitarias, integración/cobertura y construcción de 8 imágenes | [Validación de la release `v0.4.0`](https://github.com/lfnavarroj1/sport-app-backend/actions/runs/41304411413) |
| Frontend web | [CI de la release `v0.3.0`](https://github.com/lfnavarroj1/sport-app-frontend/actions/runs/41298668329) | 2.090 unitarias y 249 E2E con Playwright | Exitosa. Cobertura: 98 % sentencias, 93,22 % ramas, 96,96 % funciones y 98,06 % líneas | [Reporte de cobertura](https://github.com/lfnavarroj1/sport-app-frontend/actions/runs/41298668329/artifacts/13080561528) · [Reporte Playwright](https://github.com/lfnavarroj1/sport-app-frontend/actions/runs/41298668329/artifacts/13081005246) |
| Aplicación móvil | [CI de la release `v0.2.0`](https://github.com/lfnavarroj1/sport-app-movil/actions/runs/41322584154) | Pruebas unitarias con cobertura JaCoCo y pruebas instrumentadas en emulador | Exitosa: pruebas, secretos, calidad, instrumentación y compilación | [Pruebas unitarias](https://github.com/lfnavarroj1/sport-app-movil/actions/runs/41322584154/artifacts/13089564899) · [Pruebas instrumentadas](https://github.com/lfnavarroj1/sport-app-movil/actions/runs/41322584154/artifacts/13090072424) · [APK](https://github.com/lfnavarroj1/sport-app-movil/actions/runs/41322584154/artifacts/13089069802) |
| Plataforma | [Validación de la release `v0.1.0`](https://github.com/lfnavarroj1/sport-app-platform/actions/runs/41327462698) | 43 pruebas de scripts y políticas; 56 pruebas Terraform; total: 99 | Exitosa: 99 aprobadas, 0 fallidas, más validación de Markdown, YAML y JSON | [Ejecución completa](https://github.com/lfnavarroj1/sport-app-platform/actions/runs/41327462698) |

Las cifras corresponden a las ejecuciones asociadas con las releases publicadas para el cierre de la semana 4. En backend, el trabajo consolidado vuelve a ejecutar pruebas unitarias junto con las de integración para producir el reporte de cobertura; por ello sus 2.673 ejecuciones no se suman a las 1.936 del trabajo unitario como si fueran casos distintos. El pipeline móvil publica los reportes como artefactos, pero no expone en su resumen una cantidad consolidada de casos; se conserva la evidencia verificable sin inferir un total.

![Soporte de ejecución de pruebas del backend](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-04/soporte-pruebas-01-backend.svg)

*Figura de soporte de pruebas 1. Backend, release `v0.4.0`: el [run 41303281036](https://github.com/lfnavarroj1/sport-app-backend/actions/runs/41303281036) finaliza correctamente los controles de calidad, seguridad, pruebas unitarias, integración/cobertura y construcción de imágenes.*

![Soporte de ejecución de pruebas del frontend web](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-04/soporte-pruebas-02-frontend.svg)

*Figura de soporte de pruebas 2. Frontend web, release `v0.3.0`: el [run 41298668329](https://github.com/lfnavarroj1/sport-app-frontend/actions/runs/41298668329) aprueba 2.090 pruebas unitarias y 249 recorridos E2E, además de publicar los reportes de cobertura y Playwright.*

![Soporte de ejecución de pruebas de la aplicación móvil](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-04/soporte-pruebas-03-movil.svg)

*Figura de soporte de pruebas 3. Aplicación móvil, release `v0.2.0`: el [run 41322584154](https://github.com/lfnavarroj1/sport-app-movil/actions/runs/41322584154) aprueba pruebas unitarias, cobertura JaCoCo, pruebas instrumentadas en emulador y compilación del APK.*

![Soporte de ejecución de pruebas de plataforma](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-04/soporte-pruebas-04-plataforma.svg)

*Figura de soporte de pruebas 4. Plataforma, release `v0.1.0`: el [run 41327462698](https://github.com/lfnavarroj1/sport-app-platform/actions/runs/41327462698) aprueba 43 pruebas de scripts y políticas y 56 pruebas Terraform, para un total de 99 aprobadas y ninguna fallida.*

### 1.4 Peer review — opcional

No se reclama este criterio mientras no exista una aprobación registrada por una persona distinta del autor. El proyecto tiene un único integrante; una revisión automática no sustituye el peer review humano.

### 1.5 Revisión automática de código — opcional

| Repositorio | Controles automáticos configurados |
| --- | --- |
| Backend | Ruff, mypy, Bandit, pip-audit, Gitleaks, pruebas y cobertura |
| Frontend web | Formato, lint, tipos, auditoría, pruebas, cobertura, Playwright y contenedor |
| Aplicación móvil | Lint, pruebas unitarias e instrumentadas, cobertura, secretos y APK |
| Plataforma | Validación de Markdown, YAML, JSON y scripts; `terraform validate` y `terraform test` |

## 2. Evidencias de cierre del sprint — 30 puntos según la rúbrica

Las métricas distinguen entre el trabajo integrado en `develop` y el trabajo publicado en una release.

> **Nota de la rúbrica:** el encabezado asigna 30 puntos a esta sección, aunque los cinco criterios enumerados —burndown, velocity, value, release burndown y code coverage— suman 25 puntos. La entrega incluye los cinco criterios solicitados sin alterar la ponderación publicada.

### 2.1 Burndown chart — 5 puntos

#### Sprint 1 y Sprint 2 — cuatro semanas

| Corte | Saldo esperado | Saldo real |
| --- | ---: | ---: |
| Inicio | 47 | 47 |
| Fin semana 1 | 33,5 | 47 |
| Fin semana 2 | 20 | 26 |
| Fin semana 3 | 10 | 0 |
| Fin semana 4 | 0 | **0** |

![Burndown de desarrollo de Sprint 1 y Sprint 2](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-04/burndown-sprint-3.svg)

*Figura S4-02. El área azul identifica Sprint 1 —semanas 1 y 2— y el área verde identifica Sprint 2 —semanas 3 y 4—. La curva real llega al cierre de la semana 4 con las 47 PHU finalizadas y saldo cero.*

#### Proyecto completo — backlog vigente

| Corte | Saldo esperado del backlog | Saldo real del backlog |
| --- | ---: | ---: |
| Inicio | 107 | 107 |
| Fin semana 1 | 107 | 107 |
| Fin semana 2 | 80 | 86 |
| Fin semana 3 | 80 | 60 |
| Fin semana 4 | 60 | **6** |

![Burndown del proyecto completo hasta semana 4](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-04/burndown-proyecto-semanas-1-4.svg)

*Figura 4. El proyecto completo conserva una base de 107 PHU. El corte real termina con 101 PHU finalizados y seis pendientes, correspondientes exclusivamente a HU031 y HU036. La diferencia frente al avance planificado se explica por 26 PHU aceptados de historias sin sprint asignado.*

### 2.2 Velocity chart — 5 puntos

#### Sprint 1 y Sprint 2 — cierre de cuatro semanas

| Corte | Avance esperado | Avance real finalizado |
| --- | ---: | ---: |
| Inicio | 0 | 0 |
| Fin semana 1 | 13,5 | 0 |
| Fin semana 2 | 27 | 21 |
| Fin semana 3 | 37 | 47 |
| Fin semana 4 | 47 | **47** |

![Velocity de desarrollo acumulada hasta semana 4](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-04/velocity-desarrollo-semanas-1-4.svg)

*Figura S4-05. El área azul identifica Sprint 1 —semanas 1 y 2— y el área verde identifica Sprint 2 —semanas 3 y 4—. La curva real cierra la semana 4 con 47 PHU finalizadas, igualando el cierre planificado de ambos sprints.*

#### Proyecto completo

| Corte | Avance esperado acumulado | Avance real finalizado |
| --- | ---: | ---: |
| Inicio | 0 | 0 |
| Fin semana 1 | 0 | 0 |
| Fin semana 2 | 27 | 21 |
| Fin semana 3 | 27 | 47 |
| Fin semana 4 | 47 | **101** |

![Velocity del proyecto completo hasta semana 4](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-04/velocity-proyecto-semanas-1-4.svg)

*Figura 6. El proyecto completo registra 101 PHU finalizados: 75 PHU pertenecen a historias asignadas a los tres sprints y 26 PHU corresponden a nueve historias aceptadas sin sprint asignado.*

### 2.3 Value chart — 5 puntos

#### Sprint 1 y Sprint 2 — cierre de cuatro semanas

| Corte | Valor esperado | Valor real finalizado |
| --- | ---: | ---: |
| Inicio | 0 | 0 |
| Fin semana 1 | 16 | 0 |
| Fin semana 2 | 32 | 25 |
| Fin semana 3 | 46,5 | 61 |
| Fin semana 4 | 61 | **61** |

![Valor de desarrollo acumulado hasta semana 4](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-04/value-desarrollo-semanas-1-4.svg)

*Figura S4-08. El área azul identifica Sprint 1 —semanas 1 y 2— y el área verde identifica Sprint 2 —semanas 3 y 4—. La curva real cierra la semana 4 con 61 puntos de valor finalizados, igualando el cierre planificado de ambos sprints.*

#### Proyecto completo

| Corte | Valor esperado acumulado | Valor real entregado |
| --- | ---: | ---: |
| Inicio | 0 | 0 |
| Fin semana 1 | 0 | 0 |
| Fin semana 2 | 32 | 25 |
| Fin semana 3 | 32 | 61 |
| Fin semana 4 | 61 | **103** |

![Valor del proyecto completo hasta semana 4](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-04/value-proyecto-semanas-1-4.svg)

*Figura 8. El proyecto registra 103 de 107 puntos de valor entregados, equivalentes al 96,26 %. Los cuatro puntos pendientes corresponden exclusivamente a HU031 y HU036.*

### 2.4 Release burndown chart — 5 puntos

El cierre del alcance se presenta en la **Figura 4**, que conserva una única base verificable de 107 PHU y muestra el descenso del saldo real hasta seis PHU pendientes al finalizar la semana 4. Esta figura se utiliza también como release burndown del alcance global para evitar duplicar la métrica con una base de cálculo diferente.

### 2.5 Code coverage chart — 5 puntos

| Componente | Línea base semana 3 | Cierre semana 4 | Umbral |
| --- | ---: | ---: | ---: |
| Backend, cobertura combinada | 96 % | 96 % documentado | 80 % |
| Frontend web, sentencias | 97,97 % | **98,00 %** | 80 % |
| Frontend web, ramas | 93,16 % | **93,22 %** | 80 % |
| Frontend web, funciones | 96,95 % | **96,96 %** | 80 % |
| Frontend web, líneas | 98,05 % | **98,06 %** | 80 % |
| Aplicación móvil | 39,49 % de instrucciones; 46,74 % de ramas; 41,44 % de líneas | Reporte JaCoCo de la release `v0.2.0` | [Artefacto de pruebas unitarias](https://github.com/lfnavarroj1/sport-app-movil/actions/runs/41322584154/artifacts/13089564899) |

![Cobertura de código al corte de semana 4](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-04/code-coverage-semana-4.svg)

*Figura 10. Cobertura verificable al cierre: backend 96 % combinado; web 98,00 % de sentencias, 93,22 % de ramas, 96,96 % de funciones y 98,06 % de líneas; móvil 39,49 % de instrucciones, 46,74 % de ramas y 41,44 % de líneas. Los porcentajes móviles se calcularon directamente con los contadores del `report.xml` incluido en el artefacto JaCoCo de la release `v0.2.0`.*

## 3. Retrospectiva — 5 puntos

### Lo que funcionó bien

1. **Automatización de integración, pruebas y releases.** Los cuatro repositorios ejecutaron controles automáticos y publicaron versiones independientes con trazabilidad entre pull request, commit, tag, GitHub Release y artefactos. Esto permitió verificar el backend `v0.4.0`, el frontend web `v0.3.0`, la aplicación móvil `v0.2.0` y la plataforma `v0.1.0` sin mezclar sus ciclos de entrega.

2. **Validación temprana de la calidad en cada componente.** La ejecución continua detectó problemas antes de la publicación y dejó evidencia reproducible: 1.936 pruebas unitarias en backend, 2.090 pruebas unitarias y 249 E2E en web, pruebas unitarias e instrumentadas en móvil y 99 pruebas de plataforma aprobadas. Los artefactos de cobertura, Playwright, APK y validación facilitaron el cierre técnico.

### Lo que debe mejorar

1. **Consolidar la evidencia de publicación durante el sprint y no al final.** Aunque la integración y las pruebas quedaron automatizadas, la recopilación de pantallazos, artefactos y relaciones entre release y despliegue se concentró en el cierre. Esto generó diferencias entre las cifras de trabajo integrado, trabajo publicado y saldo del backlog.

2. **Ajustar la planificación de historias con dependencias y cierre multicanal.** HU031 y HU036 conservaron seis PHU y cuatro puntos de valor pendientes. Para evitar trasladar trabajo, las historias que involucren backend, web y móvil deben dividirse en entregables más pequeños, validar sus dependencias al inicio y reservar capacidad para integración funcional antes del cierre.

### Acciones concretas para el siguiente sprint

| Acción | Responsable | Fecha objetivo | Evidencia de cumplimiento |
| --- | --- | --- | --- |
| Mantener una matriz semanal que relacione HU, PR, ejecución de CI, artefacto, tag, release y despliegue por repositorio | Luis Felipe Navarro Julio | Desde el inicio del siguiente sprint | Matriz actualizada y enlaces verificables incorporados en cada corte semanal |
| Descomponer las historias multicanal, revisar dependencias antes de comprometerlas y ejecutar una validación integrada antes del cierre | Luis Felipe Navarro Julio | Antes del siguiente cierre de sprint | Historias divididas por componente, dependencias registradas y prueba funcional integrada aprobada |

## 4. Historias de usuario detalladas del Sprint 3 — 20 puntos

El Sprint 3 comprometió 14 historias refinadas, equivalentes a **34 PHU y 26 puntos de valor**. Al corte se encuentran finalizadas 12 historias —28 PHU y 22 puntos—; HU031 y HU036 conservan los seis PHU y cuatro puntos pendientes. La información de los paquetes refinados y el estado consolidado se incorporan directamente en esta página para que puedan consultarse desde la Wiki publicada.

| HU | Historia | Canal | PHU | Valor | Criterios de aceptación | Estado al corte | Evidencia |
| --- | --- | --- | ---: | ---: | --- | --- | --- |
| HU004 | Cerrar sesión | Web y móvil | 2 | 1 | Revocación idempotente, cierre local y reintento móvil seguro | Finalizada | [Detalle refinado](#hu004-detalle) |
| HU009 | Registrar hábitos alimenticios | Web | 2 | 2 | Perfil alimenticio validado, privado y actualizable | Finalizada | [Detalle refinado](#hu009-detalle) |
| HU017 | Asociar servicios médicos deportivos | Web | 2 | 3 | Asociación autorizada con servicio publicado y trazabilidad | Finalizada | [Detalle refinado](#hu017-detalle) |
| HU018 | Integrar servicios y eventos en calendario | Web | 3 | 3 | Calendario unificado, fuentes diferenciadas y zona horaria | Finalizada | [Detalle refinado](#hu018-detalle) |
| HU022 | Consultar inscritos | Web | 2 | 2 | Solo el organizador consulta inscritos de su evento | Finalizada | [Detalle refinado](#hu022-detalle) |
| HU025 | Asignar tarifa | Web | 2 | 2 | Tarifa COP validada, versionada y visible antes de publicar | Finalizada | [Detalle refinado](#hu025-detalle) |
| HU026 | Sugerir rutas | Web y móvil | 2 | 2 | Sugerencias explicables según perfil y contexto | Finalizada | [Detalle refinado](#hu026-detalle) |
| HU027 | Sugerir eventos | Móvil | 2 | 2 | Solo eventos publicados, relevantes y consultables | Finalizada | [Detalle refinado](#hu027-detalle) |
| HU029 | Sugerir servicios de acompañamiento | Móvil | 2 | 2 | Servicios publicados, compatibles y con explicación | Finalizada | [Detalle refinado](#hu029-detalle) |
| HU031 | Integrar SportApp con Strava | Móvil | 3 | 3 | OAuth seguro, sincronización idempotente y protección de tokens | En desarrollo, pausada | [Detalle y bloqueo](#hu031-detalle) |
| HU036 | Monitorear una práctica en tiempo real | Móvil | 3 | 1 | Métricas en vivo, tolerancia a desconexión y cierre consistente | Pendiente móvil | [Detalle refinado](#hu036-detalle) |
| HU037 | Conectar dispositivos de medición | Móvil | 5 | 1 | Vinculación explícita, permisos y lectura identificada | Finalizada | [Detalle refinado](#hu037-detalle) |
| HU038 | Notificar alimentos y bebidas | Móvil | 2 | 1 | Recordatorios configurables, no duplicados y oportunos | Finalizada | [Detalle refinado](#hu038-detalle) |
| HU039 | Notificación múltiple de eventos | Móvil | 2 | 1 | Envío masivo autorizado, idempotente y trazable | Finalizada | [Detalle refinado](#hu039-detalle) |
| **Total** | **14 historias** |  | **34** | **26** |  | **12 finalizadas; 2 pendientes** | **28 PHU y 22 puntos finalizados** |

### 4.1 Detalle refinado de las historias

<a id="hu004-detalle"></a>
#### HU004 — Cerrar sesión

- **Narrativa:** como usuario autenticado, quiero cerrar mi sesión para impedir que las credenciales renovables sigan permitiendo acceso.
- **Alcance:** cierre web y móvil, revocación de la familia de credenciales, eliminación local de la sesión y cola móvil cifrada para reintentar cuando no exista conectividad.
- **Criterios clave:** responde de forma idempotente sin revelar si el token existe; la web elimina la cookie incluso si el servicio no responde; el móvil conserva el cierre pendiente y no restaura una sesión cerrada.
- **Estado:** finalizada en backend, web y móvil.

<a id="hu009-detalle"></a>
#### HU009 — Registrar hábitos alimenticios

- **Narrativa:** como deportista, quiero registrar mis hábitos y restricciones alimenticias para que SportApp pueda personalizar recomendaciones y planes.
- **Alcance:** formulario web, consulta y actualización del perfil alimenticio, restricciones normalizadas y protección de información sensible.
- **Criterios clave:** valida datos y catálogos antes de persistir; una actualización reemplaza el estado anterior de forma consistente; solo el titular y los actores autorizados pueden consultar la información.
- **Estado:** finalizada en backend y web.

<a id="hu017-detalle"></a>
#### HU017 — Asociar servicios médicos deportivos

- **Narrativa:** como deportista con la capacidad correspondiente, quiero asociar servicios médicos deportivos para gestionar mi acompañamiento especializado.
- **Alcance:** búsqueda de servicios publicados, asociación del deportista, validación del plan y visualización web de las asociaciones vigentes.
- **Criterios clave:** solo permite servicios publicados de medicina deportiva; evita asociaciones duplicadas; registra actor, servicio y fecha sin exponer información de otros deportistas.
- **Estado:** finalizada en backend y web.

<a id="hu018-detalle"></a>
#### HU018 — Integrar servicios y eventos en calendario

- **Narrativa:** como deportista, quiero ver servicios y eventos en un calendario unificado para organizar mis actividades deportivas.
- **Alcance:** composición web de eventos publicados y servicios asociados, filtros por periodo y representación en la zona horaria del usuario.
- **Criterios clave:** diferencia visualmente cada fuente; no confunde una fuente no disponible con una lista vacía; evita duplicados y mantiene identificadores que permiten abrir el detalle original.
- **Estado:** finalizada en backend/BFF y web.

<a id="hu022-detalle"></a>
#### HU022 — Consultar inscritos

- **Narrativa:** como organizador, quiero consultar los usuarios inscritos en mis eventos para preparar su atención y logística.
- **Alcance:** listado web paginado de inscritos, datos mínimos de identificación y resolución de nombres mediante la proyección autorizada de usuarios.
- **Criterios clave:** solo el propietario del evento puede consultar; una página sin resultados devuelve una colección vacía; no se exponen datos sensibles ni inscritos de eventos ajenos.
- **Estado:** finalizada en backend y web.

<a id="hu025-detalle"></a>
#### HU025 — Asignar tarifa

- **Narrativa:** como organizador, quiero asignar una tarifa informativa al evento para comunicar el costo antes de publicarlo.
- **Alcance:** captura web de valor en COP, persistencia versionada y presentación de la tarifa en el detalle público del evento.
- **Criterios clave:** rechaza valores negativos o formatos inválidos; solo el organizador propietario puede modificarla; controla conflictos de versión y conserva la tarifa publicada de forma consistente.
- **Estado:** finalizada en backend y web.

<a id="hu026-detalle"></a>
#### HU026 — Sugerir rutas

- **Narrativa:** como deportista, quiero recibir rutas sugeridas acordes con mi perfil y práctica para elegir recorridos apropiados.
- **Alcance:** generación de sugerencias desde preferencias, deporte y contexto disponible, con consumo en web y móvil.
- **Criterios clave:** cada sugerencia identifica sus razones y datos básicos; no presenta rutas incompatibles con los filtros; ante ausencia de candidatos devuelve un estado vacío explícito sin inventar resultados.
- **Estado:** finalizada en backend, web y móvil.

<a id="hu027-detalle"></a>
#### HU027 — Sugerir eventos

- **Narrativa:** como deportista, quiero recibir sugerencias de eventos relevantes para descubrir actividades compatibles con mis intereses.
- **Alcance:** selección en backend de eventos publicados y presentación móvil ordenada con explicación de relevancia.
- **Criterios clave:** excluye borradores, eventos vencidos y no disponibles; no duplica eventos; permite consultar el detalle y diferencia falta de sugerencias de una falla de servicio.
- **Estado:** finalizada en backend y móvil.

<a id="hu029-detalle"></a>
#### HU029 — Sugerir servicios de acompañamiento

- **Narrativa:** como deportista, quiero recibir sugerencias de servicios de acompañamiento para encontrar apoyo compatible con mis necesidades.
- **Alcance:** recomendación de servicios publicados según perfil, capacidades y disponibilidad, consumida desde la aplicación móvil.
- **Criterios clave:** respeta restricciones del plan y categorías; presenta proveedor, modalidad, tarifa y motivo de sugerencia; no muestra servicios no publicados o incompatibles.
- **Estado:** finalizada en backend y móvil.

<a id="hu031-detalle"></a>
#### HU031 — Integrar SportApp con Strava

- **Narrativa:** como deportista, quiero vincular mi cuenta de Strava e importar actividades para consolidar mi historial deportivo.
- **Alcance:** OAuth con estado firmado, almacenamiento cifrado de tokens, sincronización manual idempotente, publicación de `actividad.importada.v1` y consumo móvil mediante Custom Tabs.
- **Criterios clave:** nunca expone tokens; impide sincronizaciones concurrentes; controla límites y fallos del proveedor; conserva actividades importadas al desvincular y evita duplicarlas.
- **Estado:** backend parcialmente desarrollado en una rama remota; integración pausada por dependencia de la aplicación y API externa de Strava; plataforma y móvil pendientes.

<a id="hu036-detalle"></a>
#### HU036 — Monitorear una práctica en tiempo real

- **Narrativa:** como deportista, quiero observar las métricas de una práctica mientras la realizo para controlar su evolución.
- **Alcance:** sesión activa y métricas temporales en backend, más pantalla móvil de monitoreo, actualización periódica y cierre de la práctica.
- **Criterios clave:** mantiene una sola práctica activa; presenta datos con unidad y momento de lectura; tolera interrupciones sin inventar mediciones y finaliza con un resumen consistente.
- **Estado:** backend finalizado; componente móvil pendiente, por lo que la historia no se registra como finalizada.

<a id="hu037-detalle"></a>
#### HU037 — Conectar dispositivos de medición

- **Narrativa:** como deportista, quiero conectar dispositivos de medición para incorporar datos identificados a mis prácticas.
- **Alcance:** catálogo de dispositivos compatibles, permisos, vinculación móvil, estado de conexión y envío de lecturas al backend.
- **Criterios clave:** exige consentimiento y permisos; identifica dispositivo, tipo, unidad y fecha de lectura; impide asociar dispositivos de otro usuario y permite desconectarlos de forma segura.
- **Estado:** finalizada en backend y móvil.

<a id="hu038-detalle"></a>
#### HU038 — Notificar alimentos y bebidas

- **Narrativa:** como deportista, quiero recibir recordatorios de alimentación e hidratación para seguir las recomendaciones durante mi actividad.
- **Alcance:** reglas de recordatorio en backend, preferencias del deportista y notificaciones móviles asociadas a la práctica.
- **Criterios clave:** respeta configuración y zona horaria; evita notificaciones duplicadas; no notifica fuera del contexto definido y permite desactivar los recordatorios.
- **Estado:** finalizada en backend y móvil.

<a id="hu039-detalle"></a>
#### HU039 — Notificación múltiple de eventos

- **Narrativa:** como organizador, quiero enviar una notificación a múltiples participantes para comunicar información relevante del evento.
- **Alcance:** selección autorizada de destinatarios, publicación asíncrona, procesamiento móvil y trazabilidad de entregas y fallos.
- **Criterios clave:** solo notifica sobre eventos propios y publicados; procesa cada destinatario de forma idempotente; no expone datos entre receptores y registra resultados parciales sin repetir envíos exitosos.
- **Estado:** finalizada en backend y móvil.

### Criterio de finalización

Una HU solo se registra como finalizada cuando todos sus componentes aplicables están integrados en las ramas `develop` correspondientes y la evidencia satisface sus criterios de aceptación. La publicación en una release se informa por separado.

## 5. Tablero del proyecto — 10 puntos

El tablero oficial es [SportApp Platform — Project 4](https://github.com/users/lfnavarroj1/projects/4). Se actualizó al corte del **1 de noviembre de 2026** con los estados verificados de las historias del Sprint 3. El tablero conserva 43 historias, 107 PHU y 107 puntos de valor.

### 5.1 Resumen general del tablero

| Estado visible | Historias | PHU | Valor |
| --- | ---: | ---: | ---: |
| Aceptada / Done | 41 | 101 | 103 |
| En curso / In Progress | 1 | 3 | 1 |
| Bloqueada / Todo | 1 | 3 | 3 |
| **Total** | **43** | **107** | **107** |

### 5.2 Resumen del Sprint 3

| Estado | Historias | PHU | Valor | Detalle |
| --- | ---: | ---: | ---: | --- |
| Aceptada / Done | 12 | 28 | 22 | HU004, HU009, HU017, HU018, HU022, HU025, HU026, HU027, HU029, HU037, HU038 y HU039 |
| En curso / In Progress | 1 | 3 | 1 | HU036: backend implementado y componente móvil pendiente |
| Bloqueada / Todo | 1 | 3 | 3 | HU031: integración con Strava pausada por dependencias externas y componentes pendientes |
| **Total Sprint 3** | **14** | **34** | **26** | **12 finalizadas y 2 no finalizadas** |

La actualización conserva dos dimensiones distintas: `Status` controla la columna operativa del tablero (`Todo`, `In Progress`, `Done`) y `Estado` expresa la situación verificable de la historia (`Backlog`, `En curso`, `Aceptada`, `Bloqueada`). Los PR y las actividades técnicas continúan como evidencias asociadas, pero no duplican PHU ni puntos de valor.

### 5.3 Trabajo que permanece pendiente

| Situación | Historias |
| --- | --- |
| En curso | HU036 — Monitorear una práctica en tiempo real |
| Bloqueada | HU031 — Integrar SportApp con Strava |
| Backlog | Ninguna historia |

Todas las demás historias se encuentran en `Done` y `Aceptada`, con avance verificable del 100 %. La reconciliación con `estado-implementacion-hu.md` trasladó HU002, HU007, HU008, HU012, HU013, HU030 y HU040 desde `Backlog/Todo` a `Aceptada/Done`; también normalizó los porcentajes residuales de las historias ya aceptadas. Solo HU031 y HU036 permanecen fuera de `Done`.

## 6. Video con evidencias y funcionalidad — 15 puntos

El video de la semana 4 debe demostrar, como mínimo:

1. Tablero del Sprint 3 y estados finales.
2. Pull requests y controles de CI representativos.
3. Ejecución de pruebas y cobertura.
4. Funcionalidad de las HU detalladas del Sprint 3.
5. Burndown, velocity, value, release burndown y code coverage.
6. Retrospectiva y acciones acordadas.

| Evidencia | Enlace | Estado |
| --- | --- | --- |
| YouTube | Por publicar | Pendiente |
| VoiceThread | Por publicar | Pendiente |

## 7. Enlaces oficiales del proyecto

| Recurso | Enlace |
| --- | --- |
| Repositorio integrador y de infraestructura | [`sport-app-platform`](https://github.com/lfnavarroj1/sport-app-platform) |
| Repositorio backend | [`sport-app-backend`](https://github.com/lfnavarroj1/sport-app-backend) |
| Repositorio frontend web | [`sport-app-frontend`](https://github.com/lfnavarroj1/sport-app-frontend) |
| Repositorio móvil | [`sport-app-movil`](https://github.com/lfnavarroj1/sport-app-movil) |
| Tablero de actividades | [SportApp Platform — GitHub Project](https://github.com/users/lfnavarroj1/projects/4) |
| Wiki del proyecto | [SportApp Platform Wiki](https://github.com/lfnavarroj1/sport-app-platform/wiki) |
| Versión web de esta entrega | [Entrega de la semana 4](https://github.com/lfnavarroj1/sport-app-platform/wiki/08-4-entrega-semana-4) |

[Volver a Entregas semanales](08-entregas)
