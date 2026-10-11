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

Se administran dos planos complementarios. El **desarrollo** se mide semanalmente mediante PHU y valor equivalentes ponderados por el avance verificable; la **entrega a producción** solo contabiliza HU aceptadas y liberadas al cierre del sprint. Los equivalentes de desarrollo muestran trabajo construido, pero no descuentan el burndown ni sustituyen los PHU y el valor efectivamente entregados.

## Cuadro de mando

| Métrica | Definición | Momento de medición | Resultado al corte |
| --- | --- | --- | --- |
| Velocidad de desarrollo semanal | Incremento semanal de PHU equivalentes, calculados como `PHU × avance verificable` | Cada cierre semanal | 5 PHU equivalentes en la semana 1 |
| Avance de desarrollo acumulado | PHU equivalentes desarrollados / PHU comprometidos | Cada cierre semanal | 5 de 27 PHU equivalentes; 18,5 % |
| Velocidad de entrega a producción | PHU de HU aceptadas y liberadas en la versión del sprint | Cierre del sprint | 0 PHU; Sprint 1 continúa abierto |
| Predictibilidad de entrega | PHU liberados / PHU comprometidos | Cierre del sprint | `N/D` hasta el 18 de octubre |
| Throughput | Número de HU aceptadas | Cierre del sprint | 0 HU |
| Tiempo de ciclo | Días desde `En curso` hasta `Aceptada` | Por HU aceptada | `N/D` |
| Sprint burndown | PHU pendientes dentro del sprint | Diario | 27 PHU pendientes |
| Release burndown | PHU pendientes del alcance aprobado de la release | Cierre de cada sprint | `N/D`; alcance del MVP por ratificar |
| Valor desarrollado acumulado | Suma de `valor HU × avance verificable` | Cada cierre semanal | 6,5 puntos; 20,3 % de los 32 planificados en Sprint 1 |
| Valor entregado a producción | Valor de HU aceptadas y liberadas | Cierre del sprint | 0 de 100 puntos |
| Cobertura backend | Sentencias y ramas ejecutadas por pruebas | Cada ejecución de CI | 96 % combinado, incluidas ramas; PR #8, 328 pruebas |
| Cobertura frontend | Sentencias y ramas ejecutadas por pruebas | Cada ejecución de CI | 98,07 % sentencias y 92,67 % ramas; PR #7, 167 pruebas |

## Velocity chart

La velocidad se observa desde dos perspectivas:

- **velocidad de desarrollo:** progreso construido durante cada semana, expresado en PHU equivalentes;
- **velocidad de entrega:** PHU aceptados y liberados a producción con la versión del sprint.

```text
PHU equivalentes acumulados = suma(PHU de la HU × avance verificable de la HU)
Velocidad de desarrollo semanal = PHU equivalentes del corte - PHU equivalentes del corte anterior
Velocidad de entrega del sprint = suma(PHU de las HU aceptadas y liberadas)
```

### Cálculo de desarrollo de la semana 1

| HU | PHU | Avance verificable | PHU equivalentes desarrollados |
| --- | ---: | ---: | ---: |
| HU001 | 5 | 80 % | 4,0 |
| HU003 | 2 | 50 % | 1,0 |
| **Total** | **7** | — | **5,0** |

Los otros 20 PHU comprometidos en el Sprint 1 permanecen en backlog y aportan cero al corte.

```mermaid
xychart-beta
    title "Sprint 1: velocidad acumulada por corte semanal"
    x-axis ["Inicio", "Semana 1"]
    y-axis "PHU equivalentes" 0 --> 6
    line [0, 5]
    line [0, 0]
```

En la gráfica, la primera línea representa el desarrollo acumulado y la segunda la entrega acumulada a producción. Al terminar la semana 1 se han desarrollado **5 PHU equivalentes**; todavía se han liberado **0 PHU** porque la versión `v0.1.0` se entrega al cierre del sprint.

| Corte | Velocidad de desarrollo semanal | Desarrollo acumulado | Entrega acumulada a producción |
| --- | ---: | ---: | ---: |
| Inicio del Sprint 1 | 0 PHU-eq | 0 PHU-eq | 0 PHU |
| Fin de la semana 1 | 5 PHU-eq | 5 PHU-eq | 0 PHU |
| Fin de la semana 2 / Sprint 1 | `N/D` | `N/D` | `N/D` hasta aceptar y liberar `v0.1.0` |

### Carga planificada, no velocidad

```mermaid
xychart-beta
    title "PHU planificados por sprint"
    x-axis ["Sprint 1", "Sprint 2", "Sprint 3"]
    y-axis "PHU planificados" 0 --> 40
    bar [27, 20, 34]
```

Cada semana se agrega un punto a la curva de desarrollo. Al cerrar el sprint se registra además el punto de entrega productiva; los PHU equivalentes no se confunden con PHU aceptados.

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

Los PHU expresan esfuerzo relativo; los puntos de valor expresan aporte al negocio. También se separan el **valor desarrollado** durante la semana y el **valor entregado a producción** con la versión del sprint.

```text
Valor desarrollado acumulado = suma(valor de la HU × avance verificable de la HU)
Valor desarrollado semanal = valor desarrollado del corte - valor desarrollado del corte anterior
Valor entregado a producción = suma(valor de las HU aceptadas y liberadas)
```

### Cálculo de valor de la semana 1

| HU | Valor | Avance verificable | Valor desarrollado |
| --- | ---: | ---: | ---: |
| HU001 | 5 | 80 % | 4,0 |
| HU003 | 5 | 50 % | 2,5 |
| **Total** | **10** | — | **6,5** |

```mermaid
xychart-beta
    title "Sprint 1: valor acumulado por corte semanal"
    x-axis ["Inicio", "Semana 1"]
    y-axis "Puntos de valor" 0 --> 10
    line [0, 6.5]
    line [0, 0]
```

La primera línea representa el valor desarrollado acumulado y la segunda el valor entregado a producción. Al corte se han desarrollado **6,5 puntos**, equivalentes al **20,3 %** de los 32 puntos planificados para el Sprint 1; la entrega productiva permanece en **0 puntos** hasta liberar la versión del sprint.

| Corte | Valor desarrollado semanal | Desarrollo acumulado | Valor acumulado en producción |
| --- | ---: | ---: | ---: |
| Inicio del Sprint 1 | 0 | 0 | 0 |
| Fin de la semana 1 | 6,5 | 6,5 | 0 |
| Fin de la semana 2 / Sprint 1 | `N/D` | `N/D` | `N/D` hasta aceptar y liberar `v0.1.0` |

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
Eficiencia de desarrollo = valor desarrollado / PHU equivalentes desarrollados
Avance de valor del sprint = valor desarrollado / valor planificado del sprint
Avance productivo de la release = valor liberado acumulado / valor total de la release
```

El valor proporcional se usa exclusivamente para observar el desarrollo semanal; no equivale a valor de negocio realizado ni autoriza facturación, aceptación o release. HU003 reúne el inicio de sesión web y móvil como una sola historia de 5 puntos de valor; no se duplica por canal.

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

El campo `Avance verificable (%)` alimenta los equivalentes de desarrollo sin alterar las métricas de entrega a producción:

| Estado | Avance verificable |
| --- | ---: |
| Backlog | 0 % |
| Preparada | 10 % |
| En curso | 50 % |
| En revisión | 80 % |
| Aceptada | 100 % |

Al corte, HU001 está `En revisión` con 80 % y HU003 está `En curso` con 50 %. Estos porcentajes se ponderan con sus PHU y valor para construir las curvas semanales, pero los resultados se rotulan siempre como **equivalentes desarrollados**, no como entrega productiva.

## Métricas que no se usarán como velocidad

- cantidad de commits;
- líneas de código agregadas;
- horas conectadas;
- número de archivos modificados;
- puntos terminados por persona;
- porcentaje de avance verificable aislado, sin ponderación por PHU y sin comparar cortes;
- cobertura aislada como sustituto de valor.

Estas cifras pueden ayudar a investigar un problema, pero no representan por sí mismas productividad ni valor entregado.

## Regla de actualización

En cada corte semanal se actualizan PHU equivalentes, velocidad de desarrollo y valor desarrollado. Al cierre de cada sprint se registran por separado PHU y valor aceptados/liberados, predictibilidad y throughput. Las proyecciones permanecen separadas y rotuladas para que nunca se confundan con resultados obtenidos.
