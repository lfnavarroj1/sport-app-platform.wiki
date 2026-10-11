# Métricas y gráficos de desarrollo

Esta página presenta el avance verificable de SportApp. El corte corresponde al **11 de octubre de 2026** y usa como fuente el proyecto [SportApp Platform](https://github.com/users/lfnavarroj1/projects/4).

## Convenciones de lectura

Para evitar que una proyección se interprete como resultado real, todos los datos se clasifican así:

| Tipo de dato | Significado |
| --- | --- |
| **Real** | Resultado observado en el Project o en CI al corte indicado |
| **Planificado** | Alcance asignado a un sprint, todavía no entregado |
| **Proyectado** | Escenario hipotético; no representa avance conseguido |
| **N/D** | Aún no existe una medición válida |

Una HU solo suma velocidad, throughput y valor cuando está **aceptada**. El avance parcial y los pull requests no descuentan PHU ni valor.

## Cuadro de mando

| Métrica | Definición | Momento de medición | Resultado al corte |
| --- | --- | --- | --- |
| Velocidad | PHU de HU aceptadas en un sprint cerrado | Cierre del sprint | `N/D`; Sprint 1 continúa abierto |
| PHU aceptados al corte | PHU de HU aceptadas hasta la fecha | Cada corte | 0 de 27 PHU del Sprint 1 |
| Predictibilidad | PHU aceptados / PHU comprometidos | Cierre del sprint | `N/D`; indicador provisional: 0/27 |
| Throughput | Número de HU aceptadas | Cierre del sprint | 0 HU |
| Tiempo de ciclo | Días desde `En curso` hasta `Aceptada` | Por HU aceptada | `N/D` |
| Sprint burndown | PHU pendientes dentro del sprint | Diario | 27 PHU pendientes |
| Release burndown | PHU pendientes del alcance aprobado de la release | Cierre de cada sprint | `N/D`; alcance del MVP por ratificar |
| Valor entregado | Valor de negocio de HU aceptadas | Cada corte | 0 de 100 puntos |
| Cobertura backend | Sentencias y ramas ejecutadas por pruebas | Cada ejecución de CI | 96 % combinado, incluidas ramas; PR #8, 328 pruebas |
| Cobertura frontend | Sentencias y ramas ejecutadas por pruebas | Cada ejecución de CI | 98,07 % sentencias y 92,67 % ramas; PR #7, 167 pruebas |

## Velocity chart

La velocidad solo se calcula al cerrar un sprint. Por tanto, los 27, 20 y 34 PHU asignados son **compromiso planificado**, no velocidad.

### Resultado real al corte del Sprint 1

```mermaid
xychart-beta
    title "Sprint 1 al 11/10: compromiso frente a aceptación"
    x-axis ["Comprometidos", "Aceptados"]
    y-axis "PHU" 0 --> 30
    bar [27, 0]
```

| Sprint | Estado | PHU comprometidos | Velocidad real |
| --- | --- | ---: | ---: |
| Sprint 1 | En curso | 27 | `N/D` hasta el cierre |
| Sprint 2 | Planificado | 20 | `N/D` |
| Sprint 3 | Planificado | 34 | `N/D` |

### Carga planificada, no velocidad

```mermaid
xychart-beta
    title "PHU planificados por sprint"
    x-axis ["Sprint 1", "Sprint 2", "Sprint 3"]
    y-axis "PHU planificados" 0 --> 40
    bar [27, 20, 34]
```

Al cerrar cada sprint se reemplazará `N/D` por los PHU efectivamente aceptados y se construirá el gráfico histórico de velocidad. No se contabilizan historias «casi terminadas».

## Sprint burndown chart

El Sprint 1 va del 5 al 18 de octubre y contiene **diez jornadas hábiles**. La línea ideal avanza únicamente en días hábiles; el sábado 10 y el domingo 11 no consumen una jornada ideal. Los cambios de alcance sí se registran el día en que ocurren.

### Línea ideal original

La línea base original fue de 20 PHU. Cada jornada hábil reduce idealmente 2 PHU y llega a cero al cierre.

```mermaid
xychart-beta
    title "Sprint 1: línea ideal original de 20 PHU"
    x-axis ["05", "06", "07", "08", "09", "12", "13", "14", "15", "16", "18"]
    y-axis "PHU pendientes" 0 --> 20
    line [20, 18, 16, 14, 12, 10, 8, 6, 4, 2, 0]
```

```text
Pendiente ideal del control d = compromiso inicial × (1 - d / 10)
```

### Saldo real observado

```mermaid
xychart-beta
    title "Sprint 1: PHU pendientes en cortes observados"
    x-axis ["05/10", "09/10", "10/10", "11/10"]
    y-axis "PHU pendientes" 0 --> 30
    bar [20, 25, 27, 27]
```

| Fecha de corte | Línea ideal original | PHU reales pendientes | Cambio de alcance acumulado | Explicación |
| --- | ---: | ---: | ---: | --- |
| 05/10 | 20 | 20 | 0 | Línea base original |
| 09/10 | 12 | 25 | +5 | HU001 se incorpora al Sprint 1 |
| 10/10 | 12 | 27 | +7 | HU003 se adelanta al Sprint 1; es sábado y la línea ideal no avanza |
| 11/10 | 12 | 27 | +7 | Ninguna HU ha sido aceptada; es domingo y la línea ideal no avanza |

El crecimiento de 20 a 27 PHU no significa retroceso de ejecución: muestra un **aumento de alcance**. La línea base original se conserva y el cambio se registra por separado para mantener trazabilidad.

## Release burndown chart

El release burndown oficial permanece en `N/D` hasta ratificar las HU exactas del MVP. Mientras tanto se muestran dos vistas separadas sobre el backlog completo de 100 PHU.

### Estado real al corte

```mermaid
xychart-beta
    title "Backlog completo: saldo real al 11/10"
    x-axis ["Línea base", "Corte 11/10"]
    y-axis "PHU pendientes" 0 --> 100
    line [100, 100]
```

No se ha descontado ningún PHU porque todavía no hay HU aceptadas.

### Escenario proyectado

Este escenario supone, solo para planeación, que se acepta el 100 % del alcance asignado en cada sprint. **No es avance real ni pronóstico garantizado.**

```mermaid
xychart-beta
    title "Proyección si se acepta todo el alcance asignado"
    x-axis ["Inicio", "Fin Sprint 1", "Fin Sprint 2", "Fin Sprint 3"]
    y-axis "PHU pendientes" 0 --> 100
    line [100, 73, 53, 19]
```

| Corte proyectado | PHU aceptados en el sprint | PHU pendientes |
| --- | ---: | ---: |
| Inicio | 0 | 100 |
| Fin Sprint 1 | 27 | 73 |
| Fin Sprint 2 | 20 | 53 |
| Fin Sprint 3 | 34 | 19 |

Los 19 PHU finales pertenecen a HU002, HU007, HU008, HU012, HU013, HU030 y HU040, todavía sin sprint. Cuando se ratifique el MVP, esta proyección se sustituirá por su alcance y por resultados efectivos.

## Value chart

Los PHU expresan esfuerzo relativo; los puntos de valor expresan aporte al negocio. Las 40 HU distribuyen **100 puntos de valor**, por lo que el valor aceptado también puede leerse directamente como porcentaje.

### Valor real del Sprint 1

```mermaid
xychart-beta
    title "Sprint 1 al 11/10: valor planificado frente a aceptado"
    x-axis ["Planificado", "Aceptado"]
    y-axis "Puntos de valor" 0 --> 35
    bar [32, 0]
```

HU001 y HU003 tienen avance técnico, pero sus diez puntos de valor permanecen pendientes hasta la aceptación completa.

### Valor planificado por sprint

```mermaid
xychart-beta
    title "Distribución planificada de los 100 puntos de valor"
    x-axis ["Sprint 1", "Sprint 2", "Sprint 3", "Sin asignar"]
    y-axis "Puntos de valor" 0 --> 35
    bar [32, 29, 26, 13]
```

### Distribución por dominio

```mermaid
pie showData
    title Valor de negocio por dominio
    "Usuarios" : 22
    "Afiliación" : 7
    "Servicios" : 16
    "Entrenamientos" : 31
    "Eventos" : 21
    "Terceros" : 3
```

```text
Valor entregado del sprint = suma del valor de las HU aceptadas
Eficiencia de valor = valor entregado / PHU aceptados
Avance de valor de la release = valor aceptado acumulado / valor total de la release
```

No se asigna valor proporcional al trabajo parcial. HU003 reúne el inicio de sesión web y móvil como una sola historia de 5 puntos de valor; no se duplica por canal.

## Code coverage chart

La cobertura no mide velocidad ni valor, pero sí aporta evidencia de calidad técnica. La ejecución backend del PR #8 reporta 96 % combinado sobre 3.005 sentencias y 290 ramas; la ejecución frontend del PR #7 reporta 98,07 % de sentencias y 92,67 % de ramas. El umbral mínimo vigente del backend es 80 %; el umbral web continúa pendiente de ratificación.

```mermaid
xychart-beta
    title "Cobertura CI vigente frente al umbral backend"
    x-axis ["Backend PR #8", "Frontend PR #7", "Umbral backend"]
    y-axis "Porcentaje" 0 --> 100
    bar [96, 98.07, 80]
```

El backend reporta cobertura combinada de sentencias y ramas; el frontend reporta por separado 98,07 % de sentencias y 92,67 % de ramas. El detalle de pruebas, ejecución y limitaciones se mantiene en [Calidad, pruebas y cobertura](05-calidad-pruebas-y-cobertura).

## Avance verificable del flujo

El campo `Avance verificable (%)` permite observar ejecución sin alterar las métricas de entrega:

| Estado | Avance verificable |
| --- | ---: |
| Backlog | 0 % |
| Preparada | 10 % |
| En curso | 50 % |
| En revisión | 80 % |
| Aceptada | 100 % |

Al corte, HU001 está `En revisión` con 80 % y HU003 está `En curso` con 50 %. Estos porcentajes son indicadores de flujo y no se convierten en PHU o valor parcial.

## Métricas que no se usarán como velocidad

- cantidad de commits;
- líneas de código agregadas;
- horas conectadas;
- número de archivos modificados;
- puntos terminados por persona;
- porcentaje de avance verificable;
- cobertura aislada como sustituto de valor.

Estas cifras pueden ayudar a investigar un problema, pero no representan por sí mismas productividad ni valor entregado.

## Regla de actualización

En cada corte semanal se actualizan los saldos reales. Al cierre de cada sprint se registran velocidad, predictibilidad, throughput y valor aceptado. Las proyecciones permanecen separadas y rotuladas para que nunca se confundan con resultados obtenidos.
