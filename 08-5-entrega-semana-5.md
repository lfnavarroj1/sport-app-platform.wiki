# Entrega semana 5 — entrega 1 de 3 del Sprint 3

> Estado: **Lista para revisión documental; video de semana 5 pendiente de publicación**. Fecha de corte: 8 de noviembre de 2026, hora de Bogotá.

## Resumen

| Campo | Valor |
| --- | --- |
| Grupo | Grupo 17 |
| Estudiante y único integrante | Luis Felipe Navarro Julio |
| Periodo | 2 al 8 de noviembre de 2026 |
| Sprint o fase | **Sprint 3 — entrega 1 de 3** |
| Objetivo | Presentar el primer corte de avance del Sprint 3 y su trazabilidad DevOps, contrastándolo con la línea base verificada al cierre de la semana 4 |
| Repositorio integrador | [`sport-app-platform`](https://github.com/lfnavarroj1/sport-app-platform) |
| Tablero | [SportApp Platform — Project 4](https://github.com/users/lfnavarroj1/projects/4) |

Esta entrega corresponde al **primer corte de tres entregas del Sprint 3**. No representa el cierre del sprint. La semana 4 se conserva inalterada y se usa como línea base documental por contener el último corte completo de historias, métricas, pruebas, releases y tablero. Sus cifras se identifican como “línea base de semana 4” y no se presentan como actividad nueva de la semana 5.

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
| Video con evidencias | 15 | 5 | Guion incluido; enlace pendiente |
| **Total obligatorio** | **100** |  | **Todos los criterios incluidos** |

## 1. Configuración del ambiente de trabajo DevOps — 55 puntos

### 1.1 Parametrización de integración continua / despliegue continuo — 10 puntos

Los repositorios mantienen canalizaciones independientes. La parametrización separa validación, pruebas, seguridad, construcción, publicación y despliegue para que cada componente conserve su propio ciclo.

| Repositorio | Integración continua | Entrega o despliegue continuo | Línea base verificable |
| --- | --- | --- | --- |
| Backend | Ruff, mypy, Bandit, pip-audit, Gitleaks, pruebas y cobertura | Ocho imágenes, SemVer y Google Cloud Deploy | [CI `v0.4.0`](https://github.com/lfnavarroj1/sport-app-backend/actions/runs/41303281036) |
| Frontend web | Formato, lint, tipos, auditoría, unidad, cobertura y Playwright | Contenedor, artefactos, tag y release | [CI `v0.3.0`](https://github.com/lfnavarroj1/sport-app-frontend/actions/runs/41298668329) |
| Aplicación móvil | Lint, secretos, unidad, instrumentación y JaCoCo | APK, artefactos, tag y release | [CI `v0.2.0`](https://github.com/lfnavarroj1/sport-app-movil/actions/runs/41322584154) |
| Plataforma | Markdown, YAML, JSON, scripts y Terraform | Release coordinada y validación de infraestructura | [CI `v0.1.0`](https://github.com/lfnavarroj1/sport-app-platform/actions/runs/41327462698) |

| Recorrido | Lanzador | Resultado verificado |
| --- | --- | --- |
| Cloud | `scripts/sportapp-release.ps1` | Backend `v0.4.0` y frontend web `v0.3.0` publicados |
| Móvil | `scripts/sportapp-release-movil.ps1` | Aplicación móvil `v0.2.0` publicada |
| Plataforma | `scripts/sportapp-release-plataforma.ps1` | SportApp `v0.1.0` publicada como versión coordinada |

![Flujo de trabajo y estrategia de versionamiento](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-04/flujo-trabajo-versionamiento-repositorios.svg)

*Figura 1. Parametrización DevOps usada como línea base para la entrega 1 de 3 del Sprint 3.*

![Estrategia de releases separadas](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-03/estrategia-release-separada.svg)

*Figura 2. Las releases cloud, móvil y de plataforma son independientes y trazables.*

### 1.2 Sprint Backlog y asignación por integrante — 10 puntos

El **Sprint 3** comprometió 14 historias, **34 PHU y 26 puntos de valor**. Al ser un proyecto de un único integrante, Luis Felipe Navarro Julio asume producto, desarrollo, pruebas, DevOps y documentación; el canal permite distinguir la asignación técnica.

| HU | Historia | Canal | PHU | Valor | Estado en línea base S4 | Responsable |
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
| HU031 | Integrar SportApp con Strava | Móvil | 3 | 3 | En desarrollo, pausada | Luis Felipe Navarro Julio |
| HU036 | Monitorear una práctica en tiempo real | Móvil | 3 | 1 | Backend finalizado; móvil pendiente | Luis Felipe Navarro Julio |
| HU037 | Conectar dispositivos de medición | Móvil | 5 | 1 | Finalizada | Luis Felipe Navarro Julio |
| HU038 | Notificar alimentos y bebidas | Móvil | 2 | 1 | Finalizada | Luis Felipe Navarro Julio |
| HU039 | Notificación múltiple de eventos | Móvil | 2 | 1 | Finalizada | Luis Felipe Navarro Julio |
| **Total Sprint 3** | **14 historias** |  | **34** | **26** | **12 finalizadas; 2 no finalizadas** | **Luis Felipe Navarro Julio** |

Una HU solo se considera finalizada cuando todos sus componentes aplicables están integrados en `develop` y existe evidencia de sus criterios de aceptación. Un PR abierto o un componente parcial no finalizan la HU.

### 1.3 Commits / pull request — 15 puntos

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

| Repositorio | Versión de línea base | Estado |
| --- | --- | --- |
| Backend | [`v0.4.0`](https://github.com/lfnavarroj1/sport-app-backend/releases/tag/v0.4.0) | Publicada |
| Frontend web | [`v0.3.0`](https://github.com/lfnavarroj1/sport-app-frontend/releases/tag/v0.3.0) | Publicada |
| Aplicación móvil | [`v0.2.0`](https://github.com/lfnavarroj1/sport-app-movil/releases/tag/v0.2.0) | Publicada |
| Plataforma | [`v0.1.0`](https://github.com/lfnavarroj1/sport-app-platform/releases/tag/v0.1.0) | Publicada |

### 1.5 Ejecución de pruebas — 10 puntos

| Componente | Ejecución | Pruebas y controles | Resultado de línea base |
| --- | --- | --- | --- |
| Backend | [CI `v0.4.0`](https://github.com/lfnavarroj1/sport-app-backend/actions/runs/41303281036) | 1.936 unitarias; 2.673 ejecuciones en integración/cobertura | Exitosa; ocho imágenes |
| Web | [CI `v0.3.0`](https://github.com/lfnavarroj1/sport-app-frontend/actions/runs/41298668329) | 2.090 unitarias y 249 E2E | Exitosa; 98 % sentencias, 93,22 % ramas, 96,96 % funciones y 98,06 % líneas |
| Móvil | [CI `v0.2.0`](https://github.com/lfnavarroj1/sport-app-movil/actions/runs/41322584154) | Unitarias, JaCoCo e instrumentadas | Exitosa; APK publicado |
| Plataforma | [CI `v0.1.0`](https://github.com/lfnavarroj1/sport-app-platform/actions/runs/41327462698) | 43 pruebas de scripts/políticas y 56 Terraform | 99 aprobadas; 0 fallidas |

![Pruebas de backend](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-04/soporte-pruebas-01-backend.svg)

![Pruebas de frontend web](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-04/soporte-pruebas-02-frontend.svg)

![Pruebas de aplicación móvil](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-04/soporte-pruebas-03-movil.svg)

![Pruebas de plataforma](https://raw.githubusercontent.com/wiki/lfnavarroj1/sport-app-platform/assets/entregas/semana-04/soporte-pruebas-04-plataforma.svg)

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

Las gráficas de semana 5 se ajustan al alcance específico del **Sprint 3** y a sus tres entregas. El punto inicial corresponde al estado consolidado recibido desde la semana 4; el punto de la entrega 1 de 3 conserva las mismas cifras porque no se atribuye avance adicional sin evidencia nueva verificada.

### 2.1 Burndown chart — 5 puntos

| Corte del Sprint 3 | Saldo esperado | Saldo verificado |
| --- | ---: | ---: |
| Inicio / línea base recibida | 34 | 6 |
| Entrega 1 de 3 — semana 5 | 23 | **6** |
| Entrega 2 de 3 — semana 6 | 11 | Pendiente de corte |
| Cierre — semana 7 | 0 | Pendiente de corte |

![Burndown del Sprint 3 — entrega 1 de 3](assets/entregas/semana-05/burndown-sprint-3-entrega-1.svg)

*Figura 3. En la entrega 1 de 3 permanecen seis PHU, correspondientes a HU031 y HU036. La línea esperada distribuye los 34 PHU del Sprint 3 entre sus tres entregas.*

#### Proyecto completo — corte semana 5

| Corte | Saldo esperado del proyecto | Saldo real del proyecto |
| --- | ---: | ---: |
| Inicio | 107 | 107 |
| Fin semana 1 | 107 | 107 |
| Fin semana 2 | 80 | 86 |
| Fin semana 3 | 80 | 60 |
| Fin semana 4 | 60 | 6 |
| Fin semana 5 | 60 | **6** |

![Burndown del proyecto completo hasta semana 5](assets/entregas/semana-05/burndown-proyecto-semanas-1-5.svg)

*Figura 4. El proyecto completo conserva seis PHU pendientes en el primer corte del Sprint 3.*

### 2.2 Velocity chart — 5 puntos

| Corte del Sprint 3 | Avance esperado acumulado | Avance verificado |
| --- | ---: | ---: |
| Inicio del Sprint 3 | 0 | 28 |
| Entrega 1 de 3 — semana 5 | 11 | **28** |
| Entrega 2 de 3 — semana 6 | 23 | Pendiente de corte |
| Cierre — semana 7 | 34 | Pendiente de corte |

![Velocity del Sprint 3 — entrega 1 de 3](assets/entregas/semana-05/velocity-sprint-3-entrega-1.svg)

*Figura 5. El primer corte verifica 28 de 34 PHU finalizados en el Sprint 3; no se proyectan como finalizados los seis PHU restantes.*

#### Proyecto completo — corte semana 5

| Corte | Avance esperado acumulado | Avance real acumulado |
| --- | ---: | ---: |
| Inicio | 0 | 0 |
| Fin semana 1 | 0 | 0 |
| Fin semana 2 | 27 | 21 |
| Fin semana 3 | 27 | 47 |
| Fin semana 4 | 47 | 101 |
| Fin semana 5 | 47 | **101** |

![Velocity del proyecto completo hasta semana 5](assets/entregas/semana-05/velocity-proyecto-semanas-1-5.svg)

*Figura 6. El proyecto completo mantiene 101 de 107 PHU finalizados al corte de semana 5.*

### 2.3 Value chart — 5 puntos

| Corte del Sprint 3 | Valor esperado acumulado | Valor verificado |
| --- | ---: | ---: |
| Inicio del Sprint 3 | 0 | 22 |
| Entrega 1 de 3 — semana 5 | 9 | **22** |
| Entrega 2 de 3 — semana 6 | 17 | Pendiente de corte |
| Cierre — semana 7 | 26 | Pendiente de corte |

![Valor del Sprint 3 — entrega 1 de 3](assets/entregas/semana-05/value-sprint-3-entrega-1.svg)

*Figura 7. El primer corte verifica 22 de 26 puntos de valor del Sprint 3; los cuatro restantes pertenecen a HU031 y HU036.*

#### Proyecto completo — corte semana 5

| Corte | Valor esperado acumulado | Valor real acumulado |
| --- | ---: | ---: |
| Inicio | 0 | 0 |
| Fin semana 1 | 0 | 0 |
| Fin semana 2 | 32 | 25 |
| Fin semana 3 | 32 | 61 |
| Fin semana 4 | 61 | 103 |
| Fin semana 5 | 61 | **103** |

![Valor del proyecto completo hasta semana 5](assets/entregas/semana-05/value-proyecto-semanas-1-5.svg)

*Figura 8. El proyecto completo mantiene 103 de 107 puntos de valor entregados al corte de semana 5.*

## 3. Estado del arte: seguimiento de entrenamientos con la API de Strava

### 3.1 Resultado de investigación de la entrega 1 de 3

El avance técnico principal de esta entrega fue el **estado del arte y la definición documental de la integración con Strava para importar y dar seguimiento a entrenamientos**. Este trabajo reduce la incertidumbre de HU031 y establece las decisiones necesarias para implementación, pruebas y despliegue. No se presenta como funcionalidad terminada: la conexión real con Strava, el flujo E2E móvil y la operación con datos de atletas continúan pendientes.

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

### 3.2 Alcance funcional propuesto

| Nivel | Objetivo | Datos principales | Estado en esta entrega |
| --- | --- | --- | --- |
| MVP — importación manual | Vincular la cuenta, solicitar una sincronización y mostrar entrenamientos importados | Identificador, deporte, nombre, fecha, duración, tiempo en movimiento, distancia, desnivel y zona horaria | Diseño documentado; implementación pendiente |
| Actualización dirigida por eventos | Detectar creación, actualización, eliminación de actividades y revocación de acceso | Evento webhook con tipo de objeto, tipo de cambio, identificador y propietario | Evolución documentada; fuera del MVP inicial |
| Seguimiento detallado | Consultar detalle y streams disponibles para enriquecer análisis del entrenamiento | Tiempo, distancia, ubicación, frecuencia cardiaca, cadencia, potencia, velocidad, altitud y temperatura, cuando estén disponibles y autorizados | Investigación documentada; requiere validación de alcance, privacidad y límites |

#### Patrón Adaptador como eje del alcance funcional

La integración se implementará mediante el **patrón Adaptador**. Strava es un proveedor externo cuyo modelo, autenticación, límites, errores y contratos pueden cambiar sin seguir el ciclo de SportApp. Por esta razón, los casos de uso del dominio no consumirán directamente la API V3 ni conocerán sus DTO, tokens o códigos HTTP. El dominio dependerá de un puerto propio y estable; `StravaAdapter` traducirá entre ese puerto y la API oficial.

![Arquitectura de integración entre SportApp y Strava](<assets/entregas/semana-05/SportApp Strava Integration Architecture.png>)

*Figura 9. Arquitectura de integración de entrenamientos externos. La figura presenta los contextos de SportApp, la frontera anticorrupción, el proveedor externo y el recorrido completo de una sincronización. Strava entrega datos externos; SportApp los adapta, construye su evento interno y lo publica para que Gestión de Entrenamientos actualice el historial.*

##### Lectura de la arquitectura paso a paso

La numeración de la figura permite seguir una sincronización en diez pasos sin confundir la respuesta de Strava con la creación del evento interno:

1. La aplicación móvil solicita al BFF la sincronización de los entrenamientos.
2. El BFF invoca el caso de uso `SynchronizeExternalTrainings`, sin conocer la API externa ni sus contratos.
3. El caso de uso solicita `import_activities()` mediante el puerto `ExternalTrainingProvider`. Este contrato es propiedad de SportApp; `StravaAdapter` lo implementa y el caso de uso depende de la interfaz, no del proveedor concreto.
4. `StravaAdapter` traduce la solicitud y consulta la API V3 mediante OAuth 2.0. Aquí se concentran endpoints, scopes, paginación, tokens, límites y errores del proveedor.
5. La API V3 devuelve las actividades originales a `StravaAdapter`. **Strava no genera eventos internos de SportApp.**
6. `StravaAdapter` transforma la respuesta externa en `ImportedActivity` y otros resultados comprendidos por SportApp, y los retorna al caso de uso.
7. El caso de uso coordina el procesamiento y solicita al `Mapper` la construcción del evento interno.
8. El `Mapper` construye `actividad.importada.v1` y lo registra en el `Outbox`. El Mapper realiza la transformación; el Outbox conserva el evento de forma confiable y permite reintentos.
9. Un `Publicador` independiente recupera el evento pendiente del Outbox y lo envía a Pub/Sub.
10. Pub/Sub entrega `actividad.importada.v1` a `training_management`, que procesa el mensaje idempotentemente y actualiza el historial y las vistas de entrenamiento asociadas con HU011 y HU033.

El recorrido muestra dos separaciones esenciales. Primero, el **patrón Adaptador** protege al dominio: el caso de uso conoce el puerto, mientras que solo `StravaAdapter` conoce a Strava. Segundo, el **flujo de publicación confiable** conserva responsabilidades distintas: el Mapper construye el evento, el Outbox lo almacena y el Publicador lo envía. De esta manera, una indisponibilidad temporal de Pub/Sub no obliga a repetir la consulta a Strava ni causa la pérdida silenciosa del entrenamiento importado.

| Elemento | Responsabilidad | No debe conocer |
| --- | --- | --- |
| Funcionalidades de SportApp | Vincular, consultar estado, sincronizar, desvincular e importar entrenamientos | URLs de Strava, DTO externos, access tokens, refresh tokens o encabezados de rate limit |
| Puerto `ExternalTrainingProvider` | Definir operaciones y resultados neutrales para cualquier proveedor deportivo | Detalles de OAuth o modelos exclusivos de Strava |
| `StravaAdapter` | Ejecutar OAuth, renovar tokens, consultar actividades/streams, interpretar webhooks, paginar y aplicar límites | Reglas de presentación móvil o persistencia del historial de Entrenamientos |
| Traductor o mapper | Convertir `SummaryActivity`, `DetailedActivity` y streams al modelo normalizado de SportApp | Entidades de UI o respuestas directas del BFF |
| Outbox | Persistir `actividad.importada.v1` en la misma transacción del cambio y permitir su publicación/reintento confiable | DTO de Strava, tokens o reglas de transformación del Mapper |
| Simulador/Fake del puerto | Reproducir éxito, rechazo, paginación, `429`, timeout, duplicados y respuestas parciales | Credenciales o acceso real a Strava |
| Consumidor de Entrenamientos | Recibir `actividad.importada.v1` y actualizar HU011/HU033 idempotentemente | API, tokens o DTO de Strava |

El puerto debe expresar resultados del negocio, por ejemplo `Linked`, `ConsentDenied`, `InsufficientScope`, `RateLimited`, `ProviderUnavailable` y `ImportedActivity`, en lugar de propagar respuestas HTTP crudas. El adaptador convierte `401`, `403`, `404`, `429`, `5xx`, timeout y respuestas parciales en esos resultados controlados.

Este diseño permite:

- sustituir Strava por un simulador en pruebas y CI;
- incorporar otro proveedor sin modificar los casos de uso ni el historial;
- contener cambios de endpoints, scopes, DTO, paginación o límites dentro del adaptador;
- impedir que tokens o datos específicos del proveedor atraviesen las fronteras del dominio;
- probar por contrato que cualquier adaptador produce el mismo modelo normalizado;
- aplicar circuit breaker, reintentos, observabilidad y rate limiting sin contaminar la lógica funcional.

La regla arquitectónica es explícita: **ningún componente de `training_management`, HU011, HU033 o la aplicación móvil llama directamente a Strava**. Todas las interacciones externas pasan por `third_party_management` y su `StravaAdapter`; el intercambio con Entrenamientos se realiza mediante el evento normalizado `actividad.importada.v1`.

##### Participantes del patrón en SportApp

El patrón Adaptador contiene cuatro participantes reconocibles:

| Participante del patrón | Elemento en SportApp | Explicación |
| --- | --- | --- |
| Cliente | Casos de uso de `third_party_management` | Solicita vincular, sincronizar o desvincular sin conocer cómo funciona Strava |
| Target u objetivo | Puerto `ExternalTrainingProvider` | Contrato que SportApp entiende y controla |
| Adaptee o adaptado | API V3 de Strava | Servicio externo con su propio OAuth, DTO, endpoints, límites y errores |
| Adapter | `StravaAdapter` | Implementa el puerto de SportApp utilizando la API de Strava y traduce ambos modelos |

El término “adaptar” significa traducir en las dos direcciones:

- **SportApp → Strava:** convierte `SyncRequest` en llamadas autenticadas, parámetros `after/page/per_page`, selección de streams y encabezados requeridos.
- **Strava → SportApp:** convierte actividades, streams, scopes, expiraciones y errores HTTP en objetos y resultados propios del dominio.

##### Contrato estable del puerto

El siguiente pseudocódigo ilustra el límite que debe ver la aplicación. No es un contrato OpenAPI definitivo, sino una representación de la responsabilidad arquitectónica:

```python
class ExternalTrainingProvider(Protocol):
    async def create_authorization(self, user_id: UUID) -> AuthorizationRequest: ...
    async def exchange_authorization(self, callback: OAuthCallback) -> LinkedAccount: ...
    async def connection_status(self, user_id: UUID) -> ConnectionStatus: ...
    async def import_activities(self, request: ImportRequest) -> ImportResult: ...
    async def disconnect(self, user_id: UUID) -> DisconnectResult: ...
```

El caso de uso recibe este puerto por inyección de dependencias. Por ello puede ejecutarse con `StravaAdapter` en producción y con `FakeTrainingProvider` en pruebas:

```python
class SynchronizeExternalTrainings:
    def __init__(self, provider: ExternalTrainingProvider, publisher: ActivityPublisher):
        self.provider = provider
        self.publisher = publisher

    async def execute(self, request: ImportRequest) -> ImportSummary:
        result = await self.provider.import_activities(request)
        for activity in result.activities:
            await self.publisher.publish(activity)
        return result.summary
```

La implementación específica contiene el conocimiento externo:

```python
class StravaAdapter(ExternalTrainingProvider):
    # conoce OAuth, /athlete/activities, /activities/{id}/streams,
    # paginación, scopes, refresh tokens, rate limits y errores de Strava
    ...
```

##### Ejemplo completo de una sincronización

1. El atleta pulsa **Sincronizar ahora**.
2. El BFF solicita al caso de uso una sincronización; no llama a Strava.
3. El caso de uso invoca `ExternalTrainingProvider.import_activities()`.
4. La inyección de dependencias selecciona `StravaAdapter`.
5. El adaptador carga y descifra los tokens, los renueva si corresponde y consulta `/athlete/activities`.
6. El adaptador pagina, valida scopes y transforma cada respuesta externa a `ImportedActivity`.
7. El caso de uso recibe objetos SportApp, sin DTO ni tokens de Strava.
8. El outbox publica `actividad.importada.v1`.
9. `training_management` consume el evento y actualiza el historial HU011 y el tablero HU033.
10. La aplicación móvil consulta el estado y muestra el resultado al atleta propietario.

Si Strava responde `429`, el adaptador no filtra ese código hacia el dominio: devuelve `RateLimited(retry_after, usage)`. Si ocurre timeout, devuelve `ProviderUnavailable`. Si falta `activity:read`, devuelve `InsufficientScope`. De este modo, la aplicación toma decisiones funcionales sin quedar acoplada a detalles HTTP.

##### Por qué se evita una integración directa

| Integración directa | Integración con Adaptador |
| --- | --- |
| Los casos de uso importan DTO de Strava | Los casos de uso usan modelos SportApp |
| Tokens y códigos HTTP atraviesan varias capas | Tokens y HTTP quedan confinados en `StravaAdapter` |
| Las pruebas necesitan red o mocks de bajo nivel | Las pruebas sustituyen el puerto por un fake |
| Un cambio de endpoint afecta móvil, BFF y dominio | El cambio se contiene en el adaptador |
| Agregar otro proveedor obliga a reescribir casos de uso | Se implementa otro adaptador para el mismo puerto |
| Es fácil publicar accidentalmente datos específicos del proveedor | El mapper produce un evento mínimo y normalizado |

##### Diferencia frente a otros patrones

- El **BFF** adapta la experiencia para el cliente móvil, pero no sustituye al adaptador del proveedor.
- La **fachada** simplificaría varias operaciones, mientras que el Adaptador hace compatibles dos contratos distintos.
- El **repositorio** abstrae persistencia; `StravaAdapter` abstrae un sistema externo.
- El **outbox** garantiza publicación confiable; no traduce la API de Strava.
- El **circuit breaker** protege ante fallas; se aplica dentro o alrededor del adaptador, pero no reemplaza su función.

##### Criterios verificables del Adaptador

1. Los casos de uso dependen del puerto y no de `StravaAdapter` concreto.
2. Ningún DTO de Strava aparece en contratos del BFF, eventos o entidades de Entrenamientos.
3. Los tokens solo son leídos y descifrados dentro de `third_party_management`.
4. Existe un fake que permite probar OAuth, sincronización, límites y errores sin red.
5. Las pruebas de contrato ejecutan los mismos escenarios contra el fake y el adaptador real/simulado.
6. Los errores externos se convierten en un catálogo cerrado de resultados SportApp.
7. El mapper valida unidades, fechas, opcionalidad, privacidad y versión antes de publicar.
8. El adaptador es reemplazable sin modificar HU011, HU033 ni la aplicación móvil.

La API de Strava no debe usarse como sustituto de la sesión activa de SportApp. Una actividad importada representa un entrenamiento externo finalizado o actualizado; no crea una sesión `ACTIVE` de HU032. El historial de HU011 y el tablero de HU033 son los consumidores naturales de la información normalizada.

### 3.3 Registro de la aplicación y ambientes

1. Crear una aplicación Strava para el ambiente local/controlado y otra para GCP si la política operativa exige separación.
2. Registrar el `Authorization Callback Domain` y las URI de retorno autorizadas.
3. Guardar `client_id` como configuración y `client_secret` exclusivamente en secretos del backend.
4. Definir `STRAVA_CLIENT_ID`, `STRAVA_CLIENT_SECRET`, `STRAVA_REDIRECT_URI`, `STRAVA_TOKEN_KEY`, `STRAVA_CONSENT_VERSION` y `STRAVA_BASE_URL`.
5. Documentar capacidad de atletas y proceso de revisión: una aplicación nueva inicia con capacidad de **un atleta**; el panel permite elevarla inicialmente a 10 y superar 10 requiere revisión de Strava.
6. Usar simulador para pruebas automatizadas. Las credenciales y datos reales no deben formar parte del repositorio ni de fixtures compartidos.

### 3.4 OAuth 2.0, consentimiento y ciclo de tokens

El flujo seleccionado es **Authorization Code**. En Android, la aplicación abre `https://www.strava.com/oauth/mobile/authorize` mediante un Intent y conserva un fallback al flujo web cuando la aplicación de Strava no esté disponible. Puede usarse el navegador seguro del sistema, pero nunca un WebView propio que capture credenciales.

1. SportApp crea un `state` aleatorio, asociado al usuario, con expiración de diez minutos y consumo único.
2. El BFF devuelve la URL de autorización con `client_id`, `redirect_uri`, `response_type=code`, `scope` y `state`.
3. El atleta acepta o rechaza los permisos. SportApp valida los scopes realmente concedidos, porque el usuario puede desmarcar permisos.
4. El callback valida `state`, intercambia el código de un solo uso mediante `POST /oauth/token` y almacena los tokens cifrados.
5. El access token dura seis horas. Antes de consumir la API se verifica `expires_at`; cuando resta una hora —3.600 segundos— o menos se solicita renovación. La respuesta puede rotar el refresh token, por lo que se persiste de forma atómica el valor más reciente. Este criterio sustituye el umbral interno anterior de cinco minutos para alinearlo con la documentación oficial.
6. La desvinculación ejecuta `POST /oauth/deauthorize`, elimina tokens y bloquea nuevas sincronizaciones, conservando las actividades ya importadas según la política informada al usuario.

Los scopes mínimos del MVP son `read,activity:read`. Si se requiere acceder a actividades configuradas como privadas para el atleta, se debe evaluar y justificar `activity:read_all`; no se solicita por defecto. `activity:write` queda fuera de alcance porque SportApp no modificará actividades de Strava.

### 3.5 Endpoints internos de SportApp

| Operación | Contrato propuesto | Propósito |
| --- | --- | --- |
| Iniciar autorización | `POST /v1/me/integrations/strava/authorization` | Crear `state` y devolver URL de autorización |
| Procesar callback | `GET /v1/integrations/strava/callback` en BFF y `POST` interno en Terceros | Validar retorno, intercambiar código y guardar conexión |
| Consultar estado | `GET /v1/me/integrations/strava` | Mostrar vínculo, scopes y última sincronización |
| Solicitar sincronización | `POST /v1/me/integrations/strava/syncs` con `Idempotency-Key` | Crear una importación asíncrona |
| Desvincular | `DELETE /v1/me/integrations/strava` | Revocar acceso y eliminar tokens |
| Consultar resultado | Estado de última corrida dentro del recurso de integración | Informar `QUEUED`, `RUNNING`, `SUCCEEDED`, `FAILED` o `RATE_LIMITED` |

Las operaciones rápidas deben responder en menos de dos segundos p95. La descarga, paginación, transformación y publicación de actividades se ejecutan de forma asíncrona.

### 3.6 Consumo de actividades y seguimiento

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

### 3.7 Normalización hacia el dominio de entrenamientos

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

### 3.8 Persistencia, mensajería e idempotencia

La documentación define las entidades `external_account`, `oauth_state`, `sync_run`, `imported_activity`, `idempotency_key` y `outbox_event`. Los tokens se cifran con AES-256-GCM mediante una clave exclusiva del servicio de terceros.

El tópico `sportapp.terceros.v1` publica `actividad.importada.v1` con `ordering_key = user_id`. La suscripción de Entrenamientos usa DLQ, reintentos y `processed_event` para impedir duplicados. Una corrida repetida con el mismo hash no genera un nuevo evento; una versión modificada reemplaza la proyección anterior.

### 3.9 Límites, rendimiento y resiliencia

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

### 3.10 Privacidad, seguridad y cumplimiento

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

### 3.11 Estrategia de pruebas y evidencia requerida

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

### 3.12 Hoja de ruta posterior al estado del arte

| Fase | Resultado esperado | Estado |
| --- | --- | --- |
| 1. Plataforma | Aplicación registrada, secretos, base `terceros`, tópico, suscripción y simulador | Pendiente |
| 2. Backend Terceros | OAuth, almacenamiento cifrado, sincronización manual, normalización y outbox | Pendiente |
| 3. Entrenamientos | Consumidor idempotente y proyección `source = STRAVA` en HU011/HU033 | Pendiente |
| 4. Móvil | Consentimiento, Custom Tabs, estado, sincronización y desvinculación | Pendiente |
| 5. Validación | EXP-002, pruebas de resiliencia y E2E real controlado | Pendiente |
| 6. Evolución | Webhooks y streams detallados según necesidad y autorización | Fuera del MVP; documentado |

## 4. Tablero del proyecto — 15 puntos

El tablero oficial es [SportApp Platform — Project 4](https://github.com/users/lfnavarroj1/projects/4). La línea base verificada conserva 43 historias, 107 PHU y 107 puntos de valor.

| Estado general | Historias | PHU | Valor |
| --- | ---: | ---: | ---: |
| Aceptada / Done | 41 | 101 | 103 |
| En curso / In Progress | 1 | 3 | 1 |
| Bloqueada / Todo | 1 | 3 | 3 |
| **Total** | **43** | **107** | **107** |

### 4.1 Foco de la entrega 1 de 3: Sprint 3

| Estado | Historias | PHU | Valor | Detalle |
| --- | ---: | ---: | ---: | --- |
| Aceptada / Done | 12 | 28 | 22 | HU004, HU009, HU017, HU018, HU022, HU025, HU026, HU027, HU029, HU037, HU038 y HU039 |
| En curso / In Progress | 1 | 3 | 1 | HU036: backend implementado; móvil pendiente |
| Bloqueada / Todo | 1 | 3 | 3 | HU031: Strava pausada por dependencias externas |
| **Total Sprint 3** | **14** | **34** | **26** | **12 finalizadas y 2 no finalizadas** |

`Status` controla la columna operativa (`Todo`, `In Progress`, `Done`) y `Estado` expresa la situación verificable (`Backlog`, `En curso`, `Aceptada`, `Bloqueada`). Los PR son evidencia y no duplican PHU ni valor.

## 5. Video con evidencias — 15 puntos

El video de semana 5 debe demostrar la **entrega 1 de 3 del Sprint 3** en este orden:

1. Objetivo, 14 historias, 34 PHU y 26 puntos de valor.
2. Sprint Backlog, asignación y estados de HU031 y HU036.
3. Parametrización CI/CD de los cuatro repositorios.
4. Commits, PR y controles automáticos representativos.
5. Flujo de ramas, SemVer, releases y despliegue.
6. Pruebas, cobertura y artefactos.
7. Burndown, velocity y value, identificando la línea base S4.
8. Tablero general y vista del Sprint 3.
9. Demostración funcional y pendientes reales.
10. Estado del arte de Strava: arquitectura, OAuth, sincronización, actividades, streams, webhooks, seguridad y hoja de ruta.

| Evidencia | Estado | Uso |
| --- | --- | --- |
| Video de semana 5 | Pendiente de publicación | Evidencia calificable de esta entrega |
| [YouTube de semana 4](https://youtu.be/QOjlLvfx8jw) | Disponible | Línea base; no sustituye el video S5 |
| [VoiceThread de semana 4](https://voicethread.com/myvoice/thread/34648898) | Disponible | Línea base; no sustituye el video S5 |

## 6. Validación de coherencia — entrega 1 de 3 del Sprint 3

- La rúbrica suma **100 puntos**: DevOps 55, avance semanal 15, tablero 15 y video 15.
- Los opcionales no se suman ni compensan faltantes.
- Backlog, métricas y tablero usan la misma base: 14 historias, 34 PHU y 26 puntos.
- Doce historias finalizadas aportan 28 PHU y 22 puntos; HU031 y HU036 explican los seis PHU y cuatro puntos restantes.
- CI, pruebas, releases y métricas heredadas están rotuladas como línea base de semana 4.
- La semana 4 permanece inalterada; esta página adapta su contenido a la rúbrica de semana 5 y al primer corte de tres entregas del Sprint 3.

## 7. Enlaces oficiales

| Recurso | Enlace |
| --- | --- |
| Plataforma | [`sport-app-platform`](https://github.com/lfnavarroj1/sport-app-platform) |
| Backend | [`sport-app-backend`](https://github.com/lfnavarroj1/sport-app-backend) |
| Frontend web | [`sport-app-frontend`](https://github.com/lfnavarroj1/sport-app-frontend) |
| Aplicación móvil | [`sport-app-movil`](https://github.com/lfnavarroj1/sport-app-movil) |
| Tablero | [SportApp Platform — Project 4](https://github.com/users/lfnavarroj1/projects/4) |
| Línea base inalterada | [Entrega de la semana 4](08-4-entrega-semana-4) |
| Esta entrega | [Entrega de la semana 5](https://github.com/lfnavarroj1/sport-app-platform/wiki/08-5-entrega-semana-5) |

[Volver a Entregas semanales](08-entregas)
