# Planes y capacidades de SportApp

## Propósito

SportApp ofrece tres niveles acumulativos para deportistas. El catálogo se precarga mediante una migración versionada antes de habilitar Gestión de afiliación; no existe una HU, pantalla ni API para administrar los planes en producción.

```mermaid
flowchart LR
    F["Gratuito<br/>Funciones esenciales"]
    I["Intermedio<br/>Gratuito + seguimiento en sesión"]
    P["Premium<br/>Intermedio + servicios profesionales"]
    F --> I --> P
```

## Comparación general

| Característica | Gratuito | Intermedio | Premium |
| --- | :---: | :---: | :---: |
| Código | `FREE` | `INTERMEDIATE` | `PREMIUM` |
| Asignación automática al registrarse | Sí, solo `athlete` | No | No |
| Precio | 0 | Pendiente de aprobación | Pendiente de aprobación |
| Periodicidad | `NONE` | Pendiente de aprobación | Pendiente de aprobación |
| Seleccionable actualmente | Sí | No, hasta completar datos comerciales | No, hasta completar datos comerciales |
| Capacidades del nivel anterior | No aplica | Todas las de Gratuito | Todas las de Intermedio |

## Plan Gratuito

Es el plan predeterminado de todo deportista nuevo. Se activa automáticamente después del evento de registro y permite:

- crear y sugerir planes de entrenamiento;
- sugerir rutas y eventos deportivos;
- sugerir acompañamiento, logística y rutinas de alimentación;
- conectar Strava;
- iniciar y finalizar un entrenamiento;
- consultar el tablero, FTP y VO₂max;
- consultar el calendario deportivo.

Durante la activación el canal muestra `PROVISIONING`; las capacidades solo se conceden al confirmar la suscripción `ACTIVE`.

## Plan Intermedio

Hereda todo el plan Gratuito y añade:

- monitoreo del entrenamiento en tiempo real;
- conexión de dispositivos de medición;
- recordatorios de alimentación e hidratación durante la sesión.

El cambio es explícito mediante HU016. El plan solo podrá publicarse cuando precio, moneda, periodicidad, vigencia, condiciones de cambio y cancelación estén aprobados y precargados.

## Plan Premium

Hereda todo el plan Intermedio y añade:

- acceso a servicios médicos y deportivos;
- programación de sesiones virtuales con profesionales.

El acceso al plan no garantiza la disponibilidad de un profesional o una agenda concreta; publicación, reserva y prestación mantienen las reglas del dominio Servicios.

## Matriz de capacidades

| Capacidad | Código | Gratuito | Intermedio | Premium | HU |
| --- | --- | :---: | :---: | :---: | --- |
| Crear planes de entrenamiento | `training.plan.manage` | Sí | Sí | Sí | HU010 |
| Sugerir rutas | `training.routes.suggest` | Sí | Sí | Sí | HU026 |
| Sugerir eventos | `events.suggest` | Sí | Sí | Sí | HU027 |
| Sugerir planes | `training.plans.suggest` | Sí | Sí | Sí | HU028 |
| Sugerir acompañamiento | `services.support.suggest` | Sí | Sí | Sí | HU029 |
| Sugerir alimentación | `nutrition.routines.suggest` | Sí | Sí | Sí | HU030 |
| Conectar Strava | `integrations.strava.connect` | Sí | Sí | Sí | HU031 |
| Registrar entrenamiento | `training.session.record` | Sí | Sí | Sí | HU032 |
| Consultar tablero | `training.dashboard.view` | Sí | Sí | Sí | HU033 |
| Consultar FTP/VO₂max | `training.metrics.ftp_vo2max` | Sí | Sí | Sí | HU034 |
| Consultar calendario | `calendar.sport.view` | Sí | Sí | Sí | HU023, HU035 |
| Monitorear en tiempo real | `training.realtime.monitor` | — | Sí | Sí | HU036 |
| Conectar dispositivos | `devices.measurement.connect` | — | Sí | Sí | HU037 |
| Recordatorios durante sesión | `nutrition.session.reminders` | — | Sí | Sí | HU038 |
| Servicios médicos/deportivos | `services.sports_medicine.access` | — | — | Sí | HU017 |
| Sesiones virtuales | `services.virtual_sessions.schedule` | — | — | Sí | HU040 |

HU039 pertenece al organizador y no es un beneficio de la suscripción del deportista.

## Presentación y autorización

- Los clientes consultan códigos de capacidad; no comparan nombres de plan.
- Cada capacidad vigente del deportista aparece como una opción navegable en el menú lateral izquierdo.
- Una función de un nivel superior se explica en **Comparar planes**, pero no aparece como opción operativa del menú.
- Una función ajena al rol o sensible se oculta.
- La autorización efectiva se repite en BFF y microservicio.
- La ausencia de capacidad produce `403 capability_required`.

## Menú lateral acumulativo

```mermaid
flowchart TB
    B["Opciones base<br/>Inicio · Mi perfil · Mi plan · Cerrar sesión"]
    F["FREE<br/>11 opciones funcionales"]
    I["INTERMEDIATE<br/>+ 3 opciones"]
    P["PREMIUM<br/>+ 2 opciones"]
    B --> F --> I --> P
```

| Nivel | Opciones funcionales visibles en el menú lateral |
| --- | --- |
| `FREE` | Planes de entrenamiento; Rutas sugeridas; Eventos sugeridos; Entrenamientos sugeridos; Acompañamiento y logística; Rutinas de alimentación; Strava; Registrar entrenamiento; Tablero de entrenamiento; FTP y VO₂max; Calendario deportivo. |
| `INTERMEDIATE` | Todas las opciones `FREE`, más Monitoreo en tiempo real, Dispositivos de medición y Recordatorios durante sesión. |
| `PREMIUM` | Todas las opciones `INTERMEDIATE`, más Servicios médicos y deportivos y Sesiones virtuales. |

El menú se reconstruye al iniciar sesión, al completar el aprovisionamiento y después de un cambio de plan. Si el usuario baja de nivel se retiran las opciones no autorizadas, se invalidan sus rutas abiertas y se navega a una pantalla permitida. El botón Atrás o una URL directa no evitan las guardas.

El BFF entrega rol, estado de suscripción, versión y códigos de capacidad. El cliente conserva un único registro de navegación con etiqueta, icono, orden, ruta y capacidad requerida; el backend no entrega rutas ni componentes ejecutables.

## Precarga y evolución

La migración incluye código, nombre, descripción, orden, estado, versión, vigencia, precio, moneda, periodicidad, textos, capacidades y límites. Es transaccional e idempotente y se ejecuta antes de habilitar las réplicas. La aplicación no queda lista si el catálogo está incompleto.

Cualquier cambio futuro se realiza mediante una migración revisada. Cuando cambia una condición aceptada se crea una nueva versión del plan; no se modifica silenciosamente una versión que ya tiene suscripciones.

## Trazabilidad

- ADR-024: plan gratuito automático y autorización por capacidades.
- HU001: registro y afiliación gratuita automática.
- HU016: selección o cambio explícito de plan.
- Documentación técnica detallada: `arquitectura/planes/`.
- Especificación del menú: `arquitectura/planes/05-menu-lateral-por-plan.md`.

