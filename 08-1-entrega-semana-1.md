# Entrega semana 1

> Estado: **En curso**. Fecha de corte: 11 de octubre de 2026.

## 1. Identificación de la entrega

| Campo | Valor |
| --- | --- |
| Grupo | Grupo 17 |
| Estudiante y único integrante | Luis Felipe Navarro Julio |
| Institución | Universidad de los Andes |
| Programa académico | Maestría en Ingeniería de Software |
| Modalidad | Desarrollo individual |
| Periodo | 5 al 11 de octubre de 2026 |
| Sprint o fase | Sprint 1, primera semana |
| Hito asociado | Versión `v0.1.0` en preparación |
| Objetivo semanal | Configurar la línea base DevOps, organizar el backlog e iniciar HU001 y HU003 |
| Repositorio integrador | [`sport-app-platform`](https://github.com/lfnavarroj1/sport-app-platform) |
| Tablero | [SportApp Platform](https://github.com/users/lfnavarroj1/projects/4) |

## 2. Resumen de la rúbrica

Esta página organiza la evidencia en el mismo orden de los criterios de revisión. El estado documental no constituye una calificación; los puntos los asigna el evaluador.

| Grupo evaluado | Puntos de la rúbrica | Estado al corte | Sección |
| --- | ---: | --- | --- |
| Configuración del ambiente de trabajo DevOps | 55 | Parcialmente demostrada: backend en CI; automatización de plataforma, web y móvil todavía incompleta | [Sección 3](#3-configuración-del-ambiente-de-trabajo-devops--55-puntos) |
| Evidencias de avance semanal | 15 | Gráficos disponibles; ninguna HU aceptada todavía | [Sección 4](#4-evidencias-de-avance-semanal--15-puntos) |
| Tablero del proyecto | 15 | Configurado y poblado en GitHub Projects | [Sección 5](#5-tablero-del-proyecto--15-puntos) |
| Video con evidencias | 15 | Pendiente de adjuntar | [Sección 6](#6-video-con-evidencias--15-puntos) |
| **Total** | **100** | **Entrega en curso** | — |

## 3. Configuración del ambiente de trabajo DevOps — 55 puntos

### 3.1 Parametrización de integración y despliegue continuo — 10 puntos

| Evidencia esperada | Resultado verificable | Estado | Referencias documentales y técnicas |
| --- | --- | --- | --- |
| CI activada por `push` y `pull_request` | El backend ejecuta calidad, pruebas, cobertura, seguridad y construcción de imágenes en GitHub Actions | Demostrado en backend | [Qué ocurre con un push](06-6-integracion-continua-y-releases#qué-ocurre-con-un-push) · [PR backend #1](https://github.com/lfnavarroj1/sport-app-backend/pull/1) |
| Política de despliegue | Un push o merge a `develop` no despliega GCP; desarrollo se ejecuta localmente | Documentada | [Eventos de integración y despliegue](06-6-integracion-continua-y-releases#qué-ocurre-con-un-push) · [Vista de despliegue](06-3-vista-de-despliegue#flujo-de-entrega-previsto) · [Arquitectura local](06-7-infraestructura-terraform#arquitectura-local) |
| Release por componente | Backend, frontend y móvil conservan versiones independientes | Documentada; automatización pendiente | [Flujo Git por repositorio](06-6-integracion-continua-y-releases#flujo-git-por-repositorio) · [Desde dónde se libera](06-6-integracion-continua-y-releases#desde-dónde-se-libera) · [Repositorios y versiones](06-arquitectura-de-la-solucion#repositorios-y-versiones) |
| Release integrada | `sport-app-platform` debe seleccionar tags, commits y digests compatibles | Diseño terminado; workflow pendiente | [Release completa](06-6-integracion-continua-y-releases#release-completa) · [Versiones visibles y verificables](06-6-integracion-continua-y-releases#versiones-visibles-y-verificables) · [Infraestructura Terraform: ubicación y alcance](06-7-infraestructura-terraform#ubicación-y-alcance) |
| Infraestructura como código | Terraform local y GCP validado en el PR de plataforma | Demostrada sin aplicar producción | [Flujo de validación Terraform](06-7-infraestructura-terraform#flujo-de-validación) · [Ambientes vigentes](06-7-infraestructura-terraform#ambientes-vigentes) · [PR plataforma #41](https://github.com/lfnavarroj1/sport-app-platform/pull/41) |

Referencias complementarias:

- [Integración continua y releases](06-6-integracion-continua-y-releases).
- [PR backend #1 y ejecución CI](https://github.com/lfnavarroj1/sport-app-backend/pull/1).
- [PR plataforma #41](https://github.com/lfnavarroj1/sport-app-platform/pull/41), Terraform fusionado el 10 de octubre.
- [Vista de infraestructura Terraform](06-7-infraestructura-terraform).

**Brecha declarada:** frontend web y móvil aún no tienen evidencia CI equivalente; la release coordinada y el despliegue de producción siguen pendientes.

#### Evidencias gráficas de integración y despliegue

Las capturas siguientes presentan el estado observado de los workflows durante la semana 1. La presencia histórica de `deliver-development.yml` no autoriza un despliegue a GCP: la política vigente exige desarrollo local, publicación solo durante una release y promoción de producción con aprobación.

![Workflows CI y deliver-development presentes en el backend](assets/entregas/semana-01/figura_1_flujos_trabajo_github_ci_deliber_development.png)

*Figura S1-01. Workflows `ci.yml` y `deliver-development.yml` presentes en la rama `develop` del backend. El segundo se conserva aquí como evidencia histórica del corte y debe retirarse o transformarse para no desplegar desarrollo en GCP.*

![Configuración inicial del workflow CI del backend](assets/entregas/semana-01/figura_2_ci.png)

*Figura S1-02. Configuración de `ci.yml`: ejecución ante pushes de ramas de trabajo y pull requests hacia `develop` o `main`, permisos de solo lectura y control de concurrencia.*

![Vista complementaria de la configuración CI del backend](assets/entregas/semana-01/figura_3_deliver.png)

*Figura S1-03. Captura almacenada como `figura_3_deliver.png`; su contenido muestra nuevamente el encabezado de `ci.yml` y sus disparadores, no la definición de un despliegue.*

![Ejecuciones de GitHub Actions del backend](assets/entregas/semana-01/figura_4_actions_corriendo.png)

*Figura S1-04. Historial de ejecuciones del backend con resultados satisfactorios sobre ramas `feature/*` y sobre `develop` después de fusionar pull requests.*

![Ejecución bloqueada de deliver-development](assets/entregas/semana-01/figura_5_deliver.png)

*Figura S1-05. Ejecución de `deliver-development`: el control `gate` finaliza correctamente, mientras los jobs de publicación y despliegue permanecen omitidos. La evidencia confirma que el merge no produjo un despliegue a GCP.*

![Pipeline CI exitoso del backend](assets/entregas/semana-01/figura_6_ci.png)

*Figura S1-06. Pipeline de CI del pull request backend con calidad, pruebas unitarias, secretos, integración y cobertura, seguridad y construcción de imágenes en estado satisfactorio.*

![Resultado de pruebas unitarias del backend](assets/entregas/semana-01/figura_7_Pruebas%20unitarias.png)

*Figura S1-07. Registro del job de pruebas unitarias del backend ejecutado con `uv run python scripts/task.py test unit`, con los casos mostrados en estado correcto.*

![Historial de pipelines del frontend](assets/entregas/semana-01/figura_9_ci_frontend.png)

*Figura S1-09. Historial de GitHub Actions del frontend con ejecuciones satisfactorias de `ci-web` para cambios y pull requests de HU001, HU003 y estilo visual.*

![Workflows CI y release del frontend](assets/entregas/semana-01/figura_10_pipelines_frontend.png)

*Figura S1-10. Workflows `ci-web.yml` y `release-web.yml` versionados en la rama `develop` del frontend.*

### 3.2 Sprint Backlog y asignación por integrante — 10 puntos

| Elemento | Resultado al corte | Evidencia |
| --- | ---: | --- |
| HU del Sprint 1 | 10 | [Planeación y sprints](02-planeacion-y-sprints#historias-por-sprint) |
| PHU comprometidos actuales | 27 | [Métricas y gráficos](04-metricas-y-graficos#sprint-burndown-chart) |
| HU en curso | 2: HU001 y HU003 | [Avance de historias](03-avance-historias-y-mvp#corte-operativo-del-11-de-octubre-de-2026) |
| HU aceptadas | 0 | SportApp Platform y revisión del sprint |
| Responsable de las HU | Luis Felipe Navarro Julio (`lfnavarroj1`) en las 40 HU | [SportApp Platform](https://github.com/users/lfnavarroj1/projects/4) |

Backlog vigente del Sprint 1:

| HU | Descripción resumida | PHU | Valor | Estado |
| --- | --- | ---: | ---: | --- |
| HU001 | Registrar usuario | 5 | 5 | En curso, 50 % verificable |
| HU003 | Iniciar sesión web y móvil | 2 | 5 | En curso, 50 % verificable |
| HU010 | Crear plan de entrenamiento | 5 | 5 | Backlog |
| HU011 | Ver historial de entrenamiento | 2 | 2 | Backlog |
| HU020 | Visualizar disponibilidad de servicios | 2 | 3 | Backlog |
| HU021 | Crear evento masivo | 3 | 4 | Backlog |
| HU023 | Consultar calendario de eventos | 2 | 3 | Backlog |
| HU032 | Iniciar o finalizar entrenamiento | 2 | 3 | Backlog |
| HU034 | Calcular FTP y VO₂max | 2 | 1 | Backlog |
| HU035 | Ver calendario deportivo | 2 | 1 | Backlog |
| **Total** | **10 HU** | **27** | **32** | — |

### 3.3 Commits y pull requests — 15 puntos

| Repositorio | PR | Alcance | Resultado al corte |
| --- | --- | --- | --- |
| Backend | [#1](https://github.com/lfnavarroj1/sport-app-backend/pull/1) | HU001: registro de usuario | CI aprobada e integrado en `develop` |
| Backend | [#2](https://github.com/lfnavarroj1/sport-app-backend/pull/2) | CORS para BFF web | CI aprobada e integrado en `develop` |
| Backend | [#3](https://github.com/lfnavarroj1/sport-app-backend/pull/3) | HU003: sesión y renovación en backend/BFF | CI aprobada e integrado en `develop` |
| Backend | [#6](https://github.com/lfnavarroj1/sport-app-backend/pull/6) | HU003: refresh token web en cookie `HttpOnly` (`bff-web` 0.4.0) | CI aprobada e integrado en `develop` |
| Plataforma | [#41](https://github.com/lfnavarroj1/sport-app-platform/pull/41) | Terraform local y GCP | Fusionado el 10 de octubre |

Los PR demuestran integración técnica, pero no convierten por sí solos una HU en aceptada. Los commits, la ejecución CI y la evidencia funcional deben conservar trazabilidad con su HU padre.

### 3.4 Flujo de trabajo y estrategia de versionamiento — 10 puntos

El flujo acordado usa GitFlow adaptado:

```mermaid
flowchart LR
    I[Issue o tarea de HU] --> F[feature/HUxxx-descripcion]
    F --> CI[Push y CI]
    CI --> PR[Pull request a develop]
    PR --> R[Revisión y checks]
    R --> D[Merge a develop]
    D --> RL[release/vX.Y.Z]
    RL --> M[PR a main]
    M --> T[Tag y artefacto inmutable]
    M --> H[hotfix si aplica]
```

Reglas demostrables:

- `main` representa versiones liberadas; `develop`, integración del siguiente incremento.
- Cada HU se implementa mediante tareas técnicas por repositorio sin duplicar sus PHU o valor.
- Las ramas usan `feature/HUxxx-*`, `fix/*`, `release/*` o `hotfix/*` según su propósito.
- Todo cambio hacia `develop` o `main` se integra mediante pull request y CI.
- Cada componente conserva su SemVer; la plataforma registra la combinación compatible.
- El tag se crea desde `main` después de aceptar la release, no desde una rama de trabajo.

Evidencia: [Integración continua y releases](06-6-integracion-continua-y-releases) y los PR de la sección anterior.

### 3.5 Ejecución de pruebas — 10 puntos

| Evidencia | Resultado |
| --- | --- |
| Última ejecución CI backend | [PR #6, ejecución 38156748958](https://github.com/lfnavarroj1/sport-app-backend/actions/runs/38156748958) |
| Pruebas aprobadas | 243 de 243 en `integration-coverage` |
| Cobertura de sentencias | 97,8 % |
| Umbral de cobertura | 80 % |
| Vulnerabilidades bloqueantes | 0 en la ejecución registrada |
| E2E vertical de HU001 | Pendiente; 0 de 1 recorrido crítico aceptado |
| Evidencia web y móvil | Pendiente |

La evidencia ampliada y el gráfico de cobertura están en [Calidad, pruebas y cobertura](05-calidad-pruebas-y-cobertura).

### 3.6 Peer review — opcional

El Grupo 17 tiene un solo integrante, Luis Felipe Navarro Julio; por ello no existe otro miembro interno que pueda realizar peer review. No se declara cumplimiento sin una aprobación de una persona distinta al autor. Si un docente o revisor externo participa, la evidencia válida será su revisión registrada en el PR, con comentarios resueltos y aprobación previa al merge. Al corte no se enlaza una evidencia independiente.

### 3.7 Revisión automática de código — opcional

El backend ejecuta automáticamente Ruff, mypy estricto, Bandit, `pip-audit`, Gitleaks, pruebas y cobertura. La ejecución del [PR #3](https://github.com/lfnavarroj1/sport-app-backend/actions/runs/38100735420) terminó sin hallazgos bloqueantes. Esta evidencia complementa, pero no reemplaza, la revisión humana.

> **Nota — controles citados:** **Gitleaks** busca secretos y credenciales expuestos en archivos e historial Git; **Bandit** busca patrones de código Python potencialmente inseguros mediante análisis estático; **pip-audit** identifica dependencias Python con vulnerabilidades conocidas. Un resultado limpio solo confirma que esas herramientas no encontraron hallazgos bajo sus reglas y fuentes disponibles.

## 4. Evidencias de avance semanal — 15 puntos

### 4.1 Burndown chart — 5 puntos

| Corte | Ideal pendiente | Real pendiente | Cambio de alcance | Lectura |
| --- | ---: | ---: | ---: | --- |
| 05/10 | 20 | 20 | 0 | Línea base |
| 09/10 | 12 | 25 | +5 | Se incorporó HU001 |
| 10/10 | 10 | 27 | +2 | Se adelantó HU003 |

La gráfica canónica está en [Sprint burndown chart](04-metricas-y-graficos#sprint-burndown-chart). El trabajo parcial no reduce PHU: una HU descuenta puntos únicamente cuando es aceptada.

### 4.2 Velocity chart — 5 puntos

| Indicador del Sprint 1 | Resultado al corte |
| --- | ---: |
| PHU comprometidos | 27 |
| PHU aceptados | 0 |
| Velocidad provisional | 0 PHU |
| Predictibilidad provisional | 0 % |

El Sprint 1 termina el 18 de octubre; por ello este valor es un corte semanal y no la velocidad definitiva. Consulte [Velocity chart](04-metricas-y-graficos#velocity-chart).

### 4.3 Value chart — 5 puntos

| Indicador | Resultado al corte |
| --- | ---: |
| Valor total del backlog | 100 puntos |
| Valor planificado en Sprint 1 | 32 puntos |
| Valor aceptado | 0 puntos |
| Avance de valor | 0 % |

HU001 y HU003 tienen avance técnico, pero sus diez puntos de valor permanecen pendientes hasta la aceptación completa. Consulte [Value chart](04-metricas-y-graficos#value-chart).

## 5. Tablero del proyecto — 15 puntos

El seguimiento operativo se realiza en [SportApp Platform](https://github.com/users/lfnavarroj1/projects/4).

| Evidencia del tablero | Estado |
| --- | --- |
| 40 HU cargadas | Disponible |
| Responsable | Luis Felipe Navarro Julio (`lfnavarroj1`) en las 40 HU |
| Sprint | 33 HU asignadas; 7 pendientes de planeación |
| PHU | 100 puntos distribuidos |
| Valor de negocio | 100 puntos distribuidos |
| Estado y avance verificable | HU001 y HU003 en curso al 50 %; las demás en backlog |
| Evidencia técnica | PR vinculados sin sumar PHU ni valor adicional |
| Estado del Sprint 1 | `AT_RISK`: 27 PHU pendientes y ninguna HU aceptada |

Campos mínimos que debe mostrar la grabación del tablero: `HU`, título, responsable, estado, sprint, PHU, valor, avance verificable, fechas, repositorios afectados y evidencia.

## 6. Video con evidencias — 15 puntos

| Elemento | Estado |
| --- | --- |
| Enlace del video | **Pendiente de adjuntar** |
| Fecha de grabación | Pendiente |
| Duración | Pendiente |
| Acceso verificado | Pendiente |

### Guion mínimo del video

1. Mostrar SportApp Platform y filtrar el Sprint 1.
2. Evidenciar responsable, PHU, valor y estado de HU001 y HU003.
3. Abrir los PR #1, #2 y #3 del backend y el PR #41 de plataforma.
4. Mostrar una ejecución CI y sus resultados de pruebas, cobertura y seguridad.
5. Explicar el flujo de ramas y la estrategia de versionamiento independiente.
6. Presentar burndown, velocity chart y value chart.
7. Ejecutar o mostrar el recorrido funcional disponible y declarar las brechas pendientes.
8. Cerrar con riesgos, siguientes pasos y estado real del Sprint 1.

No debe marcarse este criterio como entregado hasta comprobar que el enlace funciona para el evaluador.

## 7. Resultado funcional y métricas del corte

| Métrica | Resultado |
| --- | ---: |
| HU comprometidas en Sprint 1 | 10 |
| HU en curso | 2: HU001 y HU003 |
| HU aceptadas | 0 |
| PHU comprometidos vigentes | 27 |
| PHU aceptados | 0 |
| Valor aceptado | 0 de 100 |
| Pruebas backend de la última CI | 235 aprobadas |
| Cobertura backend | 97,8 % de sentencias |
| Versión objetivo | `v0.1.0`, todavía sin tag |

## 8. Riesgos, decisiones y pendientes de cierre

- HU001 aún no entrega valor aceptado: falta completar afiliación gratuita, E2E y aceptación.
- HU003 tiene backend y BFF integrados, pero faltan navegación web final, cliente móvil, E2E y aceptación.
- La cookie web de producción requiere que web y BFF compartan sitio.
- Frontend y móvil todavía no presentan evidencia CI equivalente al backend.
- El workflow de release integrada de plataforma sigue pendiente.
- El video debe grabarse, publicarse y verificarse antes de cerrar la entrega.

## 9. Lista de cierre

- [ ] Incorporar en cada criterio las imágenes seleccionadas por el responsable de la entrega.
- [ ] Verificar que ninguna captura exponga secretos, tokens o información personal innecesaria.
- [ ] Registrar el corte final del burndown del 11 de octubre.
- [ ] Confirmar que todos los enlaces de PR y CI sean accesibles.
- [ ] Grabar y publicar el video siguiendo el guion de la sección 6.
- [ ] Sustituir `Pendiente de adjuntar` por el enlace verificable del video.
- [ ] Registrar las HU aceptadas, si las hubiera, sin reconocer trabajo parcial.
- [ ] Marcar la entrega como **Cerrada** únicamente después de completar las evidencias.

[Volver a Entregas semanales](08-entregas)
