# Manual de usuario de SportApp

SportApp permite organizar entrenamientos, registrar prácticas y alimentación, consultar servicios y participar en eventos deportivos. Este manual explica cómo utilizar la aplicación web y la aplicación Android según el tipo de cuenta.

**Versión del manual:** 1.0. **Fecha:** 29 de noviembre de 2026. **Alcance funcional:** historias HU001 a HU043, con corte de implementación documental del 21 de noviembre de 2026. Las opciones disponibles en cada ambiente dependen de la versión desplegada y de los permisos de la cuenta.

## Contenido

- [Acceso y primeros pasos](#acceso-y-primeros-pasos)
- [Recorrido de un deportista desde cero](#recorrido-de-un-deportista-desde-cero)
- [Cuenta y perfil](#cuenta-y-perfil)
- [Deportista en la aplicación web](#deportista-en-la-aplicación-web)
- [Deportista en la aplicación móvil](#deportista-en-la-aplicación-móvil)
- [Organizador de eventos](#organizador-de-eventos)
- [Profesional de servicios](#profesional-de-servicios)
- [Conectividad y sincronización](#conectividad-y-sincronización)
- [Solución de problemas](#solución-de-problemas)
- [Glosario](#glosario)

## Acceso y primeros pasos

### Elegir el canal según el tipo de cuenta

| Tipo de cuenta | Aplicación web | Aplicación Android |
| --- | --- | --- |
| Deportista | Registro, perfil, afiliación, planes, historiales, servicios y calendario | Registro de prácticas, tablero, indicadores, sugerencias, dispositivos, notificaciones e inscripciones |
| Organizador | Creación y publicación de eventos, tarifas, inscritos, rutas y calendario | Sin acceso para este tipo de cuenta |
| Profesional de servicios | Servicios, disponibilidad, planes, plantillas e historiales autorizados | Sin acceso para este tipo de cuenta |

Para entrar a la web, utilice la dirección del ambiente que le entregue el responsable del proyecto. Para Android, utilice el instalador y las instrucciones de distribución que le proporcione ese responsable. La cuenta se crea desde la web antes de ingresar en el móvil.

Necesita conexión para registrarse, iniciar sesión y confirmar operaciones como inscripciones y reservas. La conexión de sensores requiere Bluetooth y un monitor compatible con el servicio estándar de frecuencia cardiaca BLE. Strava requiere una cuenta externa y que la integración esté habilitada en el ambiente.

### Crear una cuenta

1. Abra el formulario de registro en la web.
2. Escriba su nombre, correo y contraseña.
3. Seleccione el tipo de cuenta que corresponde a su actividad: deportista, organizador o profesional de servicios.
4. Lea y acepte las políticas obligatorias.
5. Envíe el formulario y espere la confirmación de creación.

Si un campo no cumple las condiciones, corrija el valor señalado antes de reenviar. Si el correo ya está registrado, utilice la cuenta existente.

El deportista recibe automáticamente el plan Gratuito. Si aparece una activación en curso, espere y vuelva a consultar el estado; no necesita registrar otra cuenta. Organizadores y profesionales utilizan los permisos de su rol y no reciben una afiliación de deportista.

### Iniciar y cerrar sesión

1. Abra el acceso de SportApp e ingrese el correo y la contraseña de su cuenta.
2. Confirme el acceso. La web abre el inicio correspondiente a su rol; el móvil abre el inicio del deportista.
3. Seleccione una opción del menú para comenzar.
4. Al terminar, utilice **Cerrar sesión**. La aplicación vuelve a la pantalla pública o de acceso y elimina el acceso local a la sesión.

Si la sesión vence, vuelva a identificarse. Un organizador o profesional debe ingresar por la web aunque sus credenciales sean válidas. La recuperación de contraseña no forma parte del alcance descrito en este manual.

## Recorrido de un deportista desde cero

Este recorrido conecta el registro en la web, la preparación del perfil, el acompañamiento profesional y la primera práctica en Android. Puede seguirlo en orden y después consultar los procedimientos específicos del resto del manual.

### Crear su usuario e ingresar por primera vez

1. Abra SportApp en el navegador y entre al formulario de registro.
2. En nombre, escriba el nombre con el que desea identificar su cuenta.
3. En correo, escriba una dirección propia que utilizará para iniciar sesión.
4. En contraseña, escriba una clave que cumpla las condiciones indicadas por el formulario.
5. Seleccione **Deportista** como tipo de cuenta.
6. Lea las políticas, marque las aceptaciones obligatorias y envíe el registro.
7. Espere la confirmación: su usuario queda registrado. No cree otra cuenta si la activación del plan Gratuito sigue en curso.
8. Abra el inicio de sesión e ingrese con ese mismo correo y contraseña.

**Resultado esperado:** accede al inicio del deportista y, al finalizar la activación, dispone de las funciones del plan Gratuito.

### Preparar el perfil para recibir acompañamiento

1. Abra **Mi perfil** en la web y complete los datos demográficos solicitados, incluida su ubicación.
2. Entre a los datos fisiológicos, lea el consentimiento y registre los valores en las unidades que indica el formulario.
3. Abra los hábitos deportivos y seleccione sus deportes, objetivos y hábitos de práctica entre las opciones disponibles.
4. Abra los hábitos alimenticios y registre patrón alimentario, restricciones, alergias y comidas diarias. Complete la hidratación si corresponde.
5. Guarde cada sección y compruebe la confirmación antes de pasar a la siguiente.
6. Si trabajará con un profesional, utilice la gestión de autorizaciones de la web para concederle el acceso correspondiente.

**Resultado esperado:** su perfil y hábitos quedan registrados para las funciones de personalización. El profesional autorizado puede consultar los historiales permitidos; la autorización no le entrega acceso irrestricto a todo el perfil ni a todos los datos de salud.

### Registrar su primer entrenamiento desde Android

1. Abra la aplicación SportApp en el teléfono.
2. Inicie sesión con la cuenta de deportista que creó en la web.
3. Abra **Registrar entrenamiento** y seleccione el deporte que practicará.
4. Si tiene un plan propio asignado y desea asociarlo, selecciónelo; también puede registrar una práctica sin plan.
5. Inicie la sesión y compruebe que aparece el cronómetro.
6. Realice su práctica y, al terminar, utilice la acción de finalizar.
7. Revise la confirmación y el estado de sincronización. Si no tiene red, recupere la conexión y compruebe que el registro se sincroniza.
8. Abra **Tablero de entrenamiento**, seleccione el periodo que contiene la práctica y consulte sus totales cuando el registro esté disponible.

**Resultado esperado:** la sesión finalizada queda registrada y, después de sincronizarse, puede incorporarse al tablero y al historial.

### Registrar cómo se sintió y qué consumió

1. Si necesita registrar una molestia, incapacidad o lesión, abra **Mi salud** en el móvil.
2. Seleccione el tipo, zona corporal, severidad y fecha. Asocie la sesión si corresponde.
3. Lea y acepte el consentimiento requerido, guarde y revise el estado de sincronización.
4. Abra **Mi alimentación** para registrar un consumo.
5. Seleccione la comida y los alimentos o bebidas del catálogo; indique cantidad y unidad permitida para cada elemento.
6. Guarde y confirme la sincronización.

**Resultado esperado:** los reportes y consumos quedan disponibles en sus historiales después de sincronizarse. El profesional con autorización vigente puede consultar la información que su acceso permita. Registrar una molestia no modifica automáticamente un plan de entrenamiento.

### Consultar el trabajo de su profesional

1. Ingrese a SportApp desde la web y consulte sus planes de entrenamiento asignados.
2. Revise objetivos, periodo y sesiones del plan que el profesional haya creado para usted.
3. Abra **Mi alimentación** para consultar los planes de alimentación que le hayan asignado.
4. En el móvil, consulte **Calendario deportivo** para ubicar las sesiones planificadas de sus planes.
5. Mantenga sus hábitos actualizados y registre las nuevas prácticas, consumos o molestias que necesite compartir mediante los historiales autorizados.

**Resultado esperado:** puede consultar lo planificado y registrar su actividad para el seguimiento. El profesional decide el contenido y los ajustes de su acompañamiento; SportApp no diagnostica ni adapta automáticamente una rutina por un reporte de salud.

## Cuenta y perfil

### Modificar datos personales

1. En la web, abra **Mi perfil**.
2. Entre en la sección de datos personales y modifique el nombre o correo.
3. Guarde y compruebe la confirmación.

El cambio de correo conserva la sesión actual; utilice el nuevo correo en el siguiente inicio. Esta operación no cambia la contraseña ni el tipo de cuenta. Si otro cambio se guardó mientras editaba, recargue la información y vuelva a aplicar su modificación.

### Completar el perfil del deportista

Desde **Mi perfil** en la web, complete las secciones disponibles y guarde cada una:

| Sección | Qué debe hacer | Para qué se utiliza |
| --- | --- | --- |
| Datos demográficos | Complete los campos solicitados, incluida la información de ubicación disponible | Contexto del perfil y sugerencias por ciudad |
| Datos fisiológicos | Registre los valores solicitados con las unidades del formulario y acepte el consentimiento requerido | Personalización del perfil deportivo |
| Hábitos deportivos | Seleccione deportes, objetivos y los demás hábitos del formulario; actualícelos cuando cambie su rutina | Sugerencias de rutas, eventos y entrenamiento |
| Hábitos alimenticios | Seleccione patrón, restricciones, alergias y comidas diarias; complete la hidratación si corresponde | Compatibilidad de rutinas y validación de planes de alimentación |

Los datos sujetos a consentimiento requieren aceptar su versión vigente. Utilice las opciones de los catálogos del formulario. Las restricciones alimenticias registradas pueden impedir guardar un plan incompatible; manténgalas actualizadas.

## Deportista en la aplicación web

### Consultar y cambiar el plan

1. Abra **Mi plan** y revise la afiliación actual.
2. Compare las capacidades de las ofertas disponibles.
3. Si el catálogo permite el cambio, seleccione el plan y la periodicidad ofrecidos.
4. Revise las condiciones y confirme. Espere la confirmación y la actualización del menú.

| Plan | Capacidades principales |
| --- | --- |
| Gratuito | Sugerencias, Strava, registro de entrenamiento, tablero, FTP y VO₂max y calendario deportivo |
| Intermedio | Capacidades del Gratuito más dispositivos de medición, monitoreo y recordatorios durante la sesión |
| Premium | Capacidades del Intermedio más acceso a servicios médicos deportivos y reserva de sesiones virtuales |

Consulte los precios y las ofertas vigentes en la propia aplicación. SportApp no procesa pagos: elegir una oferta o consultar un compromiso no constituye un cobro ni un comprobante de pago. El cambio depende de que la oferta esté vigente y seleccionable. Volver al plan Gratuito retira el acceso a las capacidades de los niveles superiores.

En **Mi perfil**, consulte **Estado de cuenta** para revisar plan, periodo, compromisos informativos y movimientos. La cuenta muestra un estado no aplicable cuando el tipo de usuario no tiene afiliación.

### Consultar planes e historiales

1. Abra la sección de planes de entrenamiento para revisar los planes asignados.
2. Para el seguimiento de prácticas terminadas, abra el historial de entrenamiento y filtre por periodo o deporte.
3. Abra **Mi salud** para consultar los reportes registrados desde el móvil.
4. Abra **Mi alimentación** para consultar consumos y planes de alimentación.
5. Utilice los filtros y la paginación de cada sección para consultar más registros.

El profesional necesita una autorización vigente del deportista para trabajar sobre sus planes e historiales. Utilice la gestión de autorizaciones disponible en la web para conceder o revocar el acceso al profesional correspondiente. Una sugerencia de entrenamiento no crea por sí sola un plan asignado.

### Consultar servicios y asociar atención médica deportiva

1. Abra **Servicios** y filtre por categoría, modalidad y fechas.
2. Revise profesional, descripción, tarifa e intervalos disponibles. Las horas se presentan en la zona del navegador.
3. Con Premium, acceda a los servicios médicos deportivos y confirme la asociación del servicio elegido.
4. Consulte sus asociaciones y desactive una cuando ya no la necesite.

La consulta de disponibilidad no reserva un horario. Asociar un servicio médico deportivo no contrata ni paga una consulta y no comparte automáticamente los datos de salud.

### Consultar el calendario integrado

Abra el calendario, seleccione el periodo y cambie entre mes y lista. Utilice los filtros por fuente para distinguir eventos publicados, sesiones planificadas, servicios asociados e inscripciones, según la información disponible. El rango de consulta puede abarcar hasta 92 días.

Si se informa que una fuente está incompleta, conserve esa advertencia al interpretar la agenda y actualice después. Una fuente no disponible no significa que sus actividades hayan desaparecido.

## Deportista en la aplicación móvil

### Registrar un entrenamiento

1. Abra **Registrar entrenamiento**.
2. Seleccione el deporte y, si corresponde, un plan propio.
3. Inicie la práctica y compruebe el cronómetro.
4. Cuando termine, finalice la sesión.
5. Revise el estado de sincronización hasta confirmar el envío.

Solo puede mantener una sesión activa. El inicio y la finalización admiten registro local sin red; confirme después su sincronización. Pausar y reanudar no forman parte de esta función.

### Revisar el tablero y los indicadores

En **Tablero de entrenamiento**, elija 7, 30 o 90 días, o un periodo personalizado de hasta 366 días. Revise los totales, las agrupaciones por semana y deporte, la fuente de las actividades y los últimos indicadores disponibles.

Para solicitar una estimación en **FTP y VO₂max**:

1. Elija un método del catálogo disponible.
2. Introduzca el resultado de la prueba con la unidad indicada: potencia media para el método FTP de 20 minutos o distancia para el método Cooper de 12 minutos.
3. Envíe la solicitud y consulte el resultado con su unidad, método y fecha.
4. Si está sin conexión, espere la sincronización: el móvil conserva la solicitud, pero el cálculo se confirma en el servidor.

FTP y VO₂max se presentan como estimaciones y no constituyen un diagnóstico ni una certificación de aptitud.

### Consultar sugerencias

| Opción | Qué revisar | Acción posterior |
| --- | --- | --- |
| Rutas sugeridas | Deporte, distancia, dificultad, ciudad, autor y motivo | Abrir el punto de inicio en la aplicación de mapas del teléfono |
| Eventos sugeridos | Fecha, ciudad, tarifa informativa, cupo declarado y motivo | Abrir el detalle para solicitar la inscripción |
| Entrenamientos sugeridos | Autor, nivel, duración, sesiones por semana y motivo | Revisar la plantilla y gestionar la autorización del profesional en la web |
| Acompañamiento y logística | Proveedor, categoría, modalidad, próximo intervalo y tarifa | Revisar el detalle informativo del servicio |
| Rutinas de alimentación | Autor, comidas, vigencia y restricciones verificadas | Consultar la rutina y sus advertencias |

Complete deportes, objetivos, ciudad y hábitos alimenticios en la web para mejorar la personalización. Si aparece información de contexto faltante, la lista no debe interpretarse como personalizada. Una sugerencia no asigna un plan, no inscribe, no contrata ni reserva. La ruta no garantiza seguridad física y las rutinas alimenticias no reemplazan una valoración médica.

### Calendario e inscripción en eventos

1. Abra **Calendario deportivo**, seleccione el periodo y consulte eventos publicados y sesiones de sus planes asignados.
2. Abra el detalle de un evento desde el calendario o desde las sugerencias.
3. Revise fecha, zona horaria, ubicación, condiciones y tarifa informativa.
4. Con conexión, confirme la inscripción y espere el resultado.
5. Consulte **Mis inscripciones** para comprobar el registro.

La inscripción depende del cupo real y de que el evento aún no haya comenzado. Una tarifa visible no confirma un pago. La cancelación de inscripciones, los reembolsos y la lista de espera no están incluidos en este flujo. El calendario móvil reúne eventos publicados y sesiones planificadas; no interprete cada evento visible como una inscripción propia.

### Vincular Strava

1. Abra **Strava** y lea el consentimiento de integración.
2. Inicie la vinculación. La app abre la autorización oficial de Strava en el navegador.
3. Autorice allí el acceso y regrese a SportApp.
4. Compruebe que la cuenta está vinculada y seleccione **Sincronizar ahora**.
5. Revise el estado de la importación y consulte las actividades en el historial y tablero.

La sincronización es manual y requiere conexión. La contraseña de Strava se introduce en su propio sitio. Si cancela la autorización, vuelva a iniciar el proceso cuando desee vincular la cuenta. **Desvincular** detiene futuras sincronizaciones y conserva las actividades ya importadas. La integración importa actividades hacia SportApp; no publica entrenamientos en Strava.

### Conectar un monitor y consultar la frecuencia cardiaca

Estas funciones requieren Intermedio o Premium, una sesión de entrenamiento activa y un monitor BLE compatible.

1. Active Bluetooth y abra **Dispositivos de medición**.
2. Conceda los permisos solicitados, revise qué datos se capturan y seleccione el monitor encontrado.
3. Confirme la vinculación y compruebe el estado de conexión y la batería cuando estén disponibles.
4. Abra **Monitoreo en tiempo real** y revise frecuencia cardiaca, antigüedad de la lectura y conexión.
5. Revise el umbral configurable y utilice **Detener la práctica** cuando corresponda finalizarla.

La función admite frecuencia cardiaca; no presupone compatibilidad con cualquier reloj o sensor. Si faltan datos durante más de 30 segundos, se informa ausencia de datos y el último valor no debe interpretarse como una medición actual. Las alertas no son diagnósticos médicos. Puede revocar la vinculación desde la gestión del dispositivo.

### Configurar recordatorios durante la sesión

Con Intermedio o Premium, abra **Recordatorios durante sesión** y configure hidratación entre 10 y 60 minutos y alimentación entre 30 y 120 minutos. Los valores iniciales son 15 y 45 minutos, respectivamente. Los recordatorios alimenticios aplican cuando la sesión supera 60 minutos.

Descargue previamente la configuración con conexión y permita las notificaciones del dispositivo para recibir los avisos del sistema. Durante una sesión activa, los recordatorios también pueden aparecer como mensajes dentro de la app. No representan cantidades nutricionales personalizadas.

### Registrar salud y alimentación

En **Mi salud**, seleccione el tipo de reporte, la zona corporal, la severidad y la fecha; asocie una sesión si corresponde. Acepte el consentimiento vigente, guarde y compruebe la sincronización. El reporte no constituye un diagnóstico.

En **Mi alimentación**, seleccione la comida, los alimentos o bebidas del catálogo, las cantidades y las unidades permitidas. Guarde y compruebe la sincronización. Para usar el catálogo sin red, debe haberlo consultado previamente. El registro no calcula calorías ni nutrientes.

### Notificaciones de eventos

Abra la bandeja para consultar coincidencias con eventos publicados y recordatorios de eventos en los que se inscribió. Seleccione una notificación para abrir el detalle y márquela como leída cuando corresponda. En preferencias, ajuste coincidencias, recordatorios y avisos push.

Los avisos del sistema dependen de permisos y de la configuración del ambiente; la bandeja puede consultarse aunque el envío push no esté habilitado. El recordatorio de evento se genera para las 24 horas previas, según las preferencias vigentes.

### Reservar una sesión virtual

1. Con Premium, abra **Sesiones virtuales**.
2. Elija un servicio de entrenamiento virtual o híbrido y un intervalo con disponibilidad, con al menos una hora de antelación.
3. Compare la hora del dispositivo con la zona del profesional.
4. Con conexión, confirme y compruebe la reserva en **Mis sesiones**.
5. Si necesita cancelar, hágalo con al menos 24 horas de antelación.

La reserva depende del cupo confirmado al guardar. No incluye pago ni videollamada integrada; la confirmación no proporciona un enlace de reunión en este alcance. No existe reprogramación directa: debe cancelar dentro de la ventana permitida y crear otra reserva.

## Organizador de eventos

### Crear y publicar un evento

1. Ingrese por la web con una cuenta de organizador y abra **Crear evento**.
2. Complete nombre, descripción, ubicación, disciplina, fecha futura, zona horaria, duración y capacidad.
3. Guarde y compruebe que el resultado sea un borrador.
4. Revise los datos y los requisitos de publicación; consulte el calendario de eventos y sus coincidencias cuando lo necesite.
5. Publique el evento y espere la confirmación antes de considerarlo visible para los deportistas.

Crear un borrador no publica el evento. Solo el propietario puede publicar sus eventos; los borradores no aparecen en el catálogo público.

### Gestionar tarifas e inscritos

Desde los eventos propios, seleccione un evento futuro y asigne o retire una tarifa. Ingrese el valor en pesos colombianos con hasta dos decimales; cero representa una tarifa gratuita. Confirme y revise el detalle actualizado.

El cambio no modifica la tarifa informativa que quedó asociada a inscripciones anteriores. SportApp no cobra, marca pagos ni tramita reembolsos.

Para consultar participantes, abra **Consultar inscritos**, seleccione un evento propio y recorra la lista paginada. Si aún no tiene inscritos, verá una lista vacía. La edición, cancelación y despublicación de eventos no forman parte del ciclo descrito aquí.

### Publicar rutas y consultar la agenda

En la sección de rutas de la web, registre nombre, deporte, distancia, dificultad, ciudad, país y punto de inicio; agregue puntos opcionales si corresponde. Publique y revise las rutas propias. Puede retirar una ruta de las sugerencias desde su gestión.

Abra el calendario del organizador para consultar sus eventos por periodo. Revise zona horaria, fuente y estado; los borradores son visibles para su propietario. La aplicación móvil muestra las sugerencias al deportista y no ofrece acceso al organizador.

## Profesional de servicios

### Crear un servicio y publicarlo

1. Ingrese por la web con una cuenta profesional y abra **Crear servicio**.
2. Complete nombre, descripción, categoría, modalidad, tarifa en COP y unidad de cobro.
3. Agregue los intervalos de disponibilidad correspondientes y guarde el borrador.
4. Abra **Publicar servicios**, revise los requisitos faltantes y confirme la publicación.
5. Consulte los servicios propios y la agenda disponible.

La publicación requiere tarifa válida y al menos un intervalo futuro. Crear o publicar no equivale a contratar ni cobrar. Para admitir las reservas de sesiones virtuales, el servicio debe ser de entrenamiento, virtual o híbrido y tener intervalos elegibles.

### Crear un plan de entrenamiento

1. Compruebe que el deportista le haya concedido autorización vigente.
2. Abra la creación de planes y busque al deportista correspondiente.
3. Complete objetivos, periodo, sesiones e intensidad.
4. Revise la coherencia de fechas y confirme la asignación.
5. Consulte el plan resultante y el historial autorizado para hacer seguimiento.

Si no aparece el deportista o se rechaza el acceso, revise la autorización antes de continuar. No puede asignar planes a deportistas sin una relación autorizada.

### Crear un plan de alimentación

1. Abra la sección de planes de alimentación e indique el correo del deportista autorizado.
2. Complete objetivos, periodo y comidas con alimentos del catálogo.
3. Corrija los elementos bloqueados por alergias o restricciones.
4. Revise las advertencias si faltan hábitos registrados y confirme el plan cuando corresponda.

El deportista consulta el resultado en **Mi alimentación**. El profesional es responsable del contenido; SportApp no calcula nutrientes ni prescribe tratamientos.

### Publicar plantillas y consultar historiales

En las plantillas de entrenamiento, complete título, objetivos, deporte, objetivo deportivo, nivel, semanas y sesiones semanales. En las plantillas de alimentación, registre título, objetivo, patrón, alérgenos, días y comidas del catálogo. Publique para que puedan aparecer como sugerencias y retire las propias cuando dejen de estar vigentes. La publicación de una plantilla no asigna un plan a un deportista.

En el historial de entrenamiento, seleccione un deportista de la lista autorizada y aplique los filtros. En los historiales de salud o alimentación, utilice el selector por correo cuando corresponda. La autorización debe permanecer vigente; el acceso profesional no implica consultar todos los datos privados del perfil. Revise el calendario integrado para planificar disponibilidad, eventos y las citas que exponga la agenda.

## Conectividad y sincronización

| Situación o estado | Qué significa | Qué debe hacer |
| --- | --- | --- |
| Local o pendiente de sincronización | La operación está guardada en el teléfono y aún requiere confirmación remota | Recupere la conexión y revise el resultado de sincronización |
| Sincronizado | El servidor confirmó la operación | Compruebe el registro en su sección correspondiente |
| Error de sincronización | La operación no pudo confirmarse | Lea la causa, corrija si corresponde y utilice el reintento disponible |
| Información antigua o `STALE` | La consulta muestra una copia de una sincronización anterior | Revise la fecha de actualización y actualice con conexión |
| Sin datos en caché | El dispositivo no conserva información previa de esa consulta | Conéctese para cargarla por primera vez |
| Fuente incompleta | Parte de un calendario no pudo consultarse | Actualice después y no interprete la lista como agenda completa |

El registro de prácticas, reportes de salud, consumos y solicitudes de indicadores admite trabajo local según los datos previamente descargados. Una consulta guardada puede leerse sin red con su antigüedad visible. Inscribirse en un evento, reservar o cancelar una sesión virtual y operar la integración Strava requiere conexión; no considere confirmada una operación mientras la app no lo indique.

Después de guardar, algunas listas pueden tardar en reflejar el cambio. Conserve la confirmación y actualice la consulta antes de repetir la operación. Antes de cerrar sesión, revise el estado de sus registros pendientes.

## Solución de problemas

| Problema | Acción |
| --- | --- |
| No puede iniciar sesión | Verifique correo, contraseña, conexión y canal autorizado. Si hay demasiados intentos, espere el tiempo indicado antes de repetir |
| Falta una opción del menú | Revise rol, canal, estado de activación y capacidades del plan; consulte Mi plan en la web |
| Aparece activación de afiliación en curso | Actualice el estado más tarde; conserve su cuenta existente |
| El formulario rechaza un campo | Corrija el formato, unidad, rango o consentimiento señalado y vuelva a guardar |
| La información cambió mientras editaba | Recargue los datos vigentes y aplique de nuevo su modificación |
| No aparecen actividades recientes | Revise filtros, periodo, última sincronización y posibles fuentes incompletas |
| El evento ya no admite inscripciones | Compruebe si comenzó, si se agotó el cupo o si ya está inscrito; revise Mis inscripciones |
| No puede reservar o cancelar una sesión | Revise plan, conexión, cupo y antelación mínima de reserva o cancelación |
| El sensor no aparece o deja de enviar datos | Compruebe Bluetooth, permisos, compatibilidad BLE, batería, vinculación y sesión activa |
| Strava no termina la importación | Consulte el estado; si hay una importación en curso, espere. Ante un límite temporal, reintente más tarde |
| El profesional no puede abrir un historial | Compruebe la autorización vigente del deportista y el correo seleccionado |
| Persiste un error del servicio | Conserve el mensaje y la referencia del error, si aparece, e informe al responsable del proyecto indicando pantalla, hora y pasos realizados |

Al solicitar soporte, omita contraseñas, tokens y datos de salud que no sean necesarios para describir el problema.

## Glosario

| Término | Significado |
| --- | --- |
| Capacidad | Permiso funcional habilitado para la cuenta y su afiliación |
| Borrador | Evento o servicio guardado que aún no está publicado |
| Publicado | Elemento visible para consultas de usuarios autorizados |
| Plantilla | Propuesta reutilizable de entrenamiento o alimentación; no equivale a un plan asignado |
| Caché | Copia local de información consultada previamente |
| Sincronización | Envío o actualización de datos entre el teléfono y SportApp |
| BLE | Bluetooth de bajo consumo utilizado por los monitores compatibles |
| FTP | Estimación de potencia de umbral funcional, expresada en vatios |
| VO₂max | Estimación de consumo máximo de oxígeno, expresada en mL/kg/min |
| COP | Pesos colombianos |

## Referencias de mantenimiento

Para consultar el alcance por canal y las reglas de acceso, utilice [Inicio y navegación por tipo de usuario](06-10-navegacion-por-tipo-de-usuario) y [Planes y capacidades](06-9-planes-y-capacidades). El avance de las historias se presenta en [Avance de historias y MVP](03-avance-historias-y-mvp), con la fecha de corte indicada en esa página.

Ante diferencias con páginas históricas de planeación de esta Wiki, utilice las indicaciones de este manual y las páginas de navegación y capacidades para los procedimientos de uso. Este manual no fija una URL de producción, credenciales de demostración ni un canal de distribución del instalador.
