# Integración continua y releases

> **Actualización 2026-10-25:** desarrollo es local, en el Kubernetes kubeadm de Docker Desktop, y GCP se usa solo para producción. Un merge a `develop` no aprovisiona ni despliega infraestructura en GCP. Las releases de backend y frontend web se coordinan juntas porque producen imágenes que deben publicarse y desplegarse en GCP; la release móvil se ejecuta por separado porque entrega un APK y no pasa por Cloud Build ni Cloud Deploy.

## Principio

Backend, frontend web, móvil y plataforma conservan versiones SemVer independientes. Existen **tres releases separadas**; cada una se ejecuta con su propio script, PR, aprobación y tag, y ninguna dispara a otra:

1. **Release cloud:** backend y frontend web se coordinan con `sportapp-release.ps1`; sus tags disparan Cloud Build, sus imágenes se fijan por digest y se promueven con aprobación mediante `sportapp-gcp.ps1 promote`.
2. **Release móvil:** Android se publica con `sportapp-release-movil.ps1`; el script compila y firma el APK en la estación del operador, lo adjunta a su GitHub Release y registra su checksum. No crea imágenes ni ejecuta Cloud Build o Cloud Deploy.
3. **Release de plataforma:** `sportapp-release-plataforma.ps1` publica la versión del sistema de `sport-app-platform` en cada sprint, con su propio GitFlow (`release/vX.Y.Z` → `main`). Deja `release-manifest.yaml` como `released`, su copia `releases/vX.Y.Z.yaml` y la GitHub Release de la plataforma. No construye ni despliega.

![Tres releases separadas: cloud, móvil y plataforma](assets/entregas/semana-03/estrategia-release-separada.svg)

La aplicación móvil consume el `bff-mobile` productivo cuando el plano operativo está encendido, pero esa dependencia de ejecución no obliga a publicar el APK en la misma operación que backend y frontend web.

## Flujo Git por repositorio

El flujo Git se aplica de manera independiente en `sport-app-backend`, `sport-app-frontend`, `sport-app-movil` y `sport-app-platform`. Cada repositorio conserva su historial, ramas, pull requests, CI y versión. Compartir el identificador `HUxxx` permite relacionar el trabajo, pero no mezcla los repositorios ni autoriza a publicar cambios de uno desde otro. La diferencia aparece después de etiquetar: backend y web continúan hacia GCP; móvil continúa hacia el APK firmado.

### Responsabilidad de cada rama

| Rama | Nace desde | Se integra en | Responsabilidad |
| --- | --- | --- | --- |
| `main` | releases y hotfix aprobados | no aplica | conservar el estado estable, liberable y etiquetado; no recibe desarrollo directo |
| `develop` | `main` al iniciar el flujo | `release/*` | integrar el siguiente sprint y recibir features y retornos de release/hotfix |
| `feature/HUxxx-descripcion` | `develop` | `develop`, mediante PR | implementar la parte de una HU que pertenece a ese repositorio |
| `release/vX.Y.Z` | `develop` | `main` y retorno a `develop` | rama opcional para estabilizaciones excepcionales; el script vigente publica mediante PR directo `develop` → `main` |
| `hotfix/vX.Y.Z-descripcion` | `main` o el tag vigente | `main`, `develop` y una release activa | corregir urgentemente una versión liberada y evitar que el defecto reaparezca |

### Flujo normal de una HU y separación de la release

```mermaid
flowchart TB
    D["1. Actualizar develop"] --> F["2. Crear feature/HUxxx-descripcion"]
    F --> W["3. Implementar, probar y hacer push"]
    W --> CI["4. Ejecutar CI"]
    CI --> PRD["5. Abrir PR hacia develop"]
    PRD --> MD["6. Revisar y fusionar en develop"]
    MD --> DONE["7. HU finalizada en develop"]
    DONE --> R["8. PR de release develop → main y tag vX.Y.Z"]
    R --> CLOUD{"Tipo de artefacto"}
    CLOUD -->|Backend o web| OCI["Cloud Build: imagen por digest"]
    OCI --> GCP["Cloud Deploy: promoción aprobada a GCP"]
    CLOUD -->|Móvil| APK["APK firmado + SHA-256 en GitHub Release"]
    GCP --> P["9. Registrar versión en plataforma"]
    APK --> P
    P --> RET["10. Retornar correcciones a develop"]
```

1. Se selecciona la HU en GitHub Projects, se determinan los repositorios afectados y se actualiza `develop` en cada uno.
2. En cada repositorio afectado se crea una rama propia `feature/HUxxx-descripcion` desde `develop`.
3. Cada rama implementa y prueba únicamente la responsabilidad de su componente; los commits conservan trazabilidad con la misma HU.
4. El push ejecuta la CI correspondiente y nunca fusiona automáticamente.
5. Cada feature abre su propio PR hacia `develop`.
6. El PR se revisa y se fusiona únicamente cuando los checks y criterios aplicables están aprobados.
7. Al completar todos los componentes aplicables, la HU se considera finalizada en `develop`; este cierre no se confunde con una publicación.
8. Cuando se decide publicar, el script crea o reutiliza un PR `develop` → `main` y después del merge crea un tag independiente en cada repositorio afectado. Backend y web producen imágenes OCI en GCP; móvil produce un APK firmado fuera de GCP. Una rama `release/*` queda reservada para estabilizaciones excepcionales y no forma parte del camino automatizado vigente.
9. `sport-app-platform` actualiza los punteros de submódulos y `release-manifest.yaml` con esas versiones exactas. Para backend y frontend también registra los digests que se promoverán.
10. Toda corrección realizada durante la estabilización regresa mediante PR a `develop`.

### Flujo de hotfix

```mermaid
flowchart TB
    I["1. Confirmar incidente y versión afectada"] --> H["2. Crear hotfix desde main o tag"]
    H --> T["3. Corregir y probar regresión"]
    T --> PM["4. PR hacia main"]
    PM --> PT["5. Publicar nuevo tag PATCH"]
    PT --> UP["6. Actualizar release de plataforma si cambia la composición"]
    UP --> RD["7. Retornar a develop y release activa"]
```

Un hotfix no nace desde `develop`. La corrección mínima se publica primero desde `main`, incrementa `PATCH` y después se retorna a `develop` y a cualquier `release/*` activa. Así la urgencia no elimina CI, revisión, trazabilidad ni sincronización.

### Una HU distribuida entre repositorios

Por ejemplo, HU003 puede requerir tres ramas y tres PR independientes:

```text
sport-app-backend:  feature/HU003-iniciar-sesion
sport-app-frontend: feature/HU003-iniciar-sesion
sport-app-movil:    feature/HU003-iniciar-sesion
```

La HU sigue siendo una sola en el backlog. Sus tareas técnicas se distribuyen por componente y la historia se considera aceptada únicamente cuando el incremento vertical requerido está integrado y verificado. La plataforma no desarrolla el código de esos componentes: fija sus releases compatibles y conserva la evidencia conjunta.

## ¿Qué ocurre con un push?

| Evento | Resultado | ¿Despliega? |
| --- | --- | --- |
| Push a una rama `feature/**`, `fix/**` o `chore/**` | calidad y pruebas rápidas | No |
| PR hacia `develop` | validación completa, imagen candidata sin publicar y plan local seguro | No |
| Merge a `develop` | código integrado; el responsable reconstruye y aplica su ambiente local cuando lo necesite | No despliega GCP |
| PR `develop` → `main` de un componente | valida la versión candidata; todavía no publica artefactos | No |
| Tag de backend o frontend web | Cloud Build publica la imagen por digest en Artifact Registry | No despliega la imagen |
| Tag móvil + script del operador | valida, compila, firma y adjunta el APK y sus checksums | No usa GCP para publicar |
| `sportapp-gcp.ps1 promote` | crea releases de Cloud Deploy con las versiones exactas | Sí, únicamente después de las aprobaciones humanas |

Un push nunca realiza merge automático. `main` y `develop` deben estar protegidas.

## ¿Desde dónde se libera?

| Recorrido | Repositorio que versiona | Artefacto | Publicación y destino |
| --- | --- | --- | --- |
| Cloud — backend | `sport-app-backend` | ocho imágenes OCI por digest | Cloud Build → Artifact Registry → GKE/Cloud Run mediante Cloud Deploy |
| Cloud — frontend web | `sport-app-frontend` | imagen web por digest | Cloud Build → Artifact Registry → Cloud Run mediante Cloud Deploy |
| Móvil — Android | `sport-app-movil` | APK firmado, `SHA256SUMS` y `artifact.txt` | GitHub Release; no se despliega en GCP |
| Composición | `sport-app-platform` | manifiesto de versiones compatibles | registra submódulos, tags, commits, digests y checksums |

La composición se actualiza cuando un componente publica una versión, pero **la release móvil no condiciona el despliegue cloud**. Backend y frontend pueden promoverse a producción con sus versiones exactas aunque el móvil mantenga otra cadencia. Del mismo modo, un APK puede publicarse sin crear una nueva imagen web o backend, siempre que apunte a un contrato de `bff-mobile` compatible.

## Release cloud de backend y frontend web

```mermaid
sequenceDiagram
    participant B as Backend
    participant F as Frontend
    participant CB as Cloud Build
    participant P as Plataforma
    participant CD as Cloud Deploy
    participant R as GCP producción

    B->>CB: tag vX.Y.Z
    F->>CB: tag vA.B.C
    CB-->>P: imágenes + evidencia por digest
    P->>P: fijar submódulos, manifiesto y contratos
    P->>CD: promover versiones exactas
    CD->>CD: aprobación humana por rollout
    CD->>R: desplegar los mismos digests
```

> **Nota — digest y checksum:** un checksum es una huella digital del contenido, normalmente calculada con SHA-256. En una imagen OCI esa huella se expresa como un *digest* (`@sha256:...`). La versión o el tag identifica la release de forma legible, mientras que el digest/checksum permite comprobar que se promueven exactamente los mismos bytes que fueron validados y no un artefacto reconstruido o alterado.

GitHub Actions valida la release, pero no recibe identidad GCP. Los tags de backend y frontend disparan triggers internos de Cloud Build; la promoción posterior se inicia desde la estación del operador y Cloud Deploy exige aprobación humana.

## Release móvil independiente

```mermaid
sequenceDiagram
    participant O as Operador
    participant M as Repositorio móvil
    participant CI as release-mobile
    participant APK as Estación del operador
    participant P as Plataforma

    O->>M: PR develop → main y tag vX.Y.Z
    M->>CI: validar la release
    CI-->>O: validación completada
    O->>APK: compilar y firmar el commit exacto del tag
    APK-->>M: APK + SHA256SUMS + artifact.txt
    O->>P: fijar submódulo, versionCode y checksum
```

La clave de firma permanece fuera de los repositorios. El APK incorpora `versionName`, `versionCode`, versión del sistema y URL productiva de `bff-mobile`. Su publicación no activa Cloud Build, Cloud Deploy ni un despliegue de infraestructura.

## Cómo lanzar las releases mediante scripts

Los tres comandos se ejecutan desde la raíz de `sport-app-platform`. Primero se valida el estado; luego se publica el tipo de artefacto correspondiente. Los comandos `release` solicitan confirmación antes de fusionar el PR de release.

### Backend y frontend web

```powershell
.\scripts\sportapp-release.ps1 check
.\scripts\sportapp-release.ps1 status
.\scripts\sportapp-release.ps1 release
```

El último comando crea o reutiliza los PR `develop` → `main`, espera las pruebas, solicita aprobación, fusiona, crea las GitHub Releases y tags, espera los workflows de validación y los triggers `release-backend` y `release-frontend` de Cloud Build. Solo las versiones con imágenes publicadas se incorporan al manifiesto. También puede liberarse un único componente, por ejemplo:

```powershell
.\scripts\sportapp-release.ps1 release -Repos backend -Bump patch
```

La publicación de imágenes no las despliega. Cuando ya existen los digests, la promoción se lanza explícitamente:

```powershell
.\scripts\sportapp-gcp.ps1 promote -BackendVersion vX.Y.Z -FrontendVersion vA.B.C
```

El script espera primero el promotor del backend y luego el del frontend. Los rollouts permanecen detenidos hasta que se aprueban manualmente en Cloud Deploy; `promote` nunca los aprueba.

### Aplicación móvil

```powershell
.\scripts\sportapp-release-movil.ps1 check
.\scripts\sportapp-release-movil.ps1 status
.\scripts\sportapp-release-movil.ps1 release
```

El comando de release gestiona el PR y el tag móvil, espera `release-mobile`, compila desde el commit exacto del tag, firma el APK en la estación del operador, verifica firma y versión, adjunta el artefacto y sus evidencias a la GitHub Release y actualiza la referencia móvil de la plataforma. Si la release ya existe, puede reconstruirse únicamente el APK con:

```powershell
.\scripts\sportapp-release-movil.ps1 apk -MobileVersion vX.Y.Z
```

Los manuales autoritativos son [`scripts/sportapp-release.md`](https://github.com/lfnavarroj1/sport-app-platform/blob/main/scripts/sportapp-release.md), [`scripts/sportapp-release-movil.md`](https://github.com/lfnavarroj1/sport-app-platform/blob/main/scripts/sportapp-release-movil.md) y [`scripts/sportapp-gcp.md`](https://github.com/lfnavarroj1/sport-app-platform/blob/main/scripts/sportapp-gcp.md).

## Versiones visibles y verificables

El despliegue debe poder mostrar y comprobar:

- versión y commit del frontend desde `version.json`;
- versión, commit y contrato del backend desde `GET /version`;
- versión de plataforma inyectada como configuración;
- digest realmente desplegado de cada imagen;
- compatibilidad entre contrato esperado y ofrecido.
- versión móvil, `versionCode`, commit, checksum del APK y versión de sistema registrada en `artifact.txt`.

```text
Plataforma: v0.1.0
Frontend:   v0.1.0 · commit 89abcdef...
Backend:    v0.2.0 · commit 01234567...
Contrato:   v1.0.0 · compatible
```

Un smoke posterior compara estos valores con el manifiesto. Una diferencia bloquea la promoción o activa el rollback hacia una composición anterior.

## Estado actual al 25 de octubre de 2026

| Componente | Estado de release | Evidencia |
| --- | --- | --- |
| Backend | `v0.2.0` publicada y funcional | Validación 39188313140 en verde: pruebas, cobertura, secretos, calidad, seguridad, ocho imágenes y evidencia |
| Frontend web | `v0.2.0` publicada y funcional | Validación 39188316135 en verde: pruebas, cobertura, Playwright, smoke de contenedor y evidencia |
| Móvil | Sin release publicada | CI de las implementaciones en verde, pero todavía no existe APK/AAB liberado que cierre las HU móviles |
| Plataforma | Sin release publicada | Cloud Build, Cloud Deploy, raíces de entrega y scripts de operador integrados; el manifiesto sigue en `draft` y faltan evidencia productiva y composición liberada |

La finalización de una HU se determina cuando todos sus componentes aplicables están integrados en `develop`. La tabla anterior informa el estado de publicación por separado: una versión liberada aporta evidencia de distribución, pero no redefine el cierre de la historia.

GitHub Actions no accede a GCP: valida el código y construye artefactos de comprobación. La construcción y publicación por digest corresponde a **Cloud Build**, iniciado desde GCP mediante un trigger de tag SemVer y `cloudbuild.release.yaml`. La promoción a producción corresponde a `sport-app-platform` mediante **Cloud Deploy** y aprobación. Terraform continúa aplicándose manualmente.

La automatización del flujo está implementada en `sport-app-platform`: conexiones, cuentas, buckets, triggers y destinos están definidos por Terraform, y los manifiestos de Cloud Deploy están versionados. Todavía no existe evidencia versionada de que esas raíces se hayan aplicado, de un build real en GCP ni de una promoción productiva completa. Permanecen pendientes la ejecución verificable, el manifiesto liberado, la release de plataforma y la promoción.

El manual operativo completo está en [`docs/esquema-ci-y-release.md`](https://github.com/lfnavarroj1/sport-app-platform/blob/main/docs/esquema-ci-y-release.md).
