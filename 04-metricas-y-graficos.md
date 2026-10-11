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

Se administran dos perfiles complementarios. El **desarrollo** se observa semanalmente mediante PHU y valor equivalentes ponderados por evidencia verificable. La **producción** solo contabiliza HU aceptadas y liberadas. Los equivalentes de desarrollo son un indicador interno de avance; no son velocidad Scrum, no prueban aceptación y no sustituyen el valor entregado.

## Cuadro de mando

| Métrica | Definición | Momento de medición | Resultado al corte |
| --- | --- | --- | --- |
| Avance técnico semanal | Incremento semanal de PHU equivalentes, calculados como `PHU × avance verificable` | Cada cierre semanal | 5 PHU equivalentes en la semana 1 |
| Burndown de desarrollo | PHU comprometidos menos PHU equivalentes desarrollados | Cada cierre semanal | 22 de 27 PHU equivalentes restantes |
| Velocidad oficial del sprint | PHU de HU que cumplen la definición de terminado | Cierre del sprint | 0 PHU; resultado provisional |
| Burndown de producción | PHU comprometidos menos PHU aceptados y liberados | Cada cierre semanal y cierre de sprint | 27 de 27 PHU restantes |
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

La velocidad se calcula con PHU de historias terminadas conforme a la definición de terminado. Durante un sprint abierto es un resultado **provisional**. Para mostrar actividad semanal sin inflar esa velocidad se publica aparte el avance técnico equivalente.

```text
PHU equivalentes desarrollados = suma(PHU de la HU × avance verificable de la HU)
Velocidad oficial del sprint = suma(PHU de las HU terminadas)
Velocidad liberada a producción = suma(PHU de las HU aceptadas y liberadas)
```

### Cálculo de desarrollo de la semana 1

| HU | PHU | Avance verificable | PHU equivalentes desarrollados |
| --- | ---: | ---: | ---: |
| HU001 | 5 | 80 % | 4,0 |
| HU003 | 2 | 50 % | 1,0 |
| **Total** | **7** | — | **5,0** |

Los otros 20 PHU comprometidos en el Sprint 1 permanecen en backlog y aportan cero al indicador interno.

### Perfil de desarrollo — indicador interno, no velocidad oficial

```mermaid
xychart-beta
    title "Sprint 1: PHU equivalentes desarrollados"
    x-axis ["Inicio", "Semana 1"]
    y-axis "PHU equivalentes acumulados" 0 --> 27
    line [0, 5]
```

### Perfil de producción — velocidad liberada

```mermaid
xychart-beta
    title "Sprint 1: PHU liberados a producción"
    x-axis ["Inicio", "Semana 1"]
    y-axis "PHU liberados acumulados" 0 --> 27
    line [0, 0]
```

Al terminar la semana 1 se observan **5 PHU equivalentes de desarrollo**, pero la velocidad oficial y la liberada permanecen en **0 PHU** porque ninguna HU cumple todavía la definición de terminado ni se ha publicado `v0.1.0`.

| Corte | Avance técnico semanal | Desarrollo equivalente acumulado | Velocidad liberada a producción |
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

Cada semana se agrega un punto al indicador interno de desarrollo. La velocidad oficial se consolida al cierre con elementos terminados; la curva productiva cambia cuando esos elementos son liberados.

## Sprint burndown chart

Un burndown muestra **trabajo restante** a través del tiempo. Para este corte se toma la planeación vigente y verificable del Project 4: diez HU que suman **27 PHU**. La cifra de 20 PHU pertenecía al Project 2 histórico y se retira de esta medición.

El Sprint 1 tiene diez jornadas hábiles. Al finalizar la primera semana han transcurrido cinco; por eso el saldo ideal lineal es `27 × (1 - 5/10) = 13,5 PHU`. Solo existen mediciones fiables para el inicio y el cierre semanal; no se inventan valores diarios intermedios.

| Corte verificable | Alcance vigente | Ideal restante | Desarrollo equivalente restante | Producción restante |
| --- | ---: | ---: | ---: | ---: |
| Inicio del Sprint 1 | 27 | 27 | 27 | 27 |
| Fin de la semana 1 | 27 | 13,5 | 22 | 27 |

| Perfil | Esperado al corte | Real al corte | Desviación `real - esperado` | Estado |
| --- | ---: | ---: | ---: | --- |
| Desarrollo | 13,5 PHU restantes | 22 PHU-eq restantes | +8,5 | **Atrasado**: queda más trabajo que el esperado |
| Producción | 27 PHU pendientes | 27 PHU pendientes | 0 | **En fecha**: la liberación está programada para el cierre del sprint |

```text
Burndown de desarrollo = 27 PHU - 5 PHU equivalentes = 22 PHU-eq restantes
Burndown de producción = 27 PHU - 0 PHU liberados = 27 PHU restantes
```

### Perfil de desarrollo — trabajo técnico equivalente restante

```mermaid
xychart-beta
    title "Sprint 1: burndown de desarrollo"
    x-axis ["Inicio", "Semana 1"]
    y-axis "PHU equivalentes restantes" 0 --> 27
    line [27, 13.5]
    line [27, 22]
```

**Lectura de curvas:** primera línea, saldo esperado; segunda línea, saldo real. En la semana 1 la curva real termina 8,5 PHU-eq por encima de la esperada, por lo que el desarrollo está **atrasado** frente al ritmo lineal.

### Perfil de producción — trabajo pendiente de liberar

```mermaid
xychart-beta
    title "Sprint 1: burndown de producción"
    x-axis ["Inicio", "Semana 1"]
    y-axis "PHU pendientes de liberar" 0 --> 27
    line [27, 27]
    line [27, 27]
```

**Lectura de curvas:** primera línea, saldo esperado; segunda línea, saldo real. Ambas coinciden porque la política programa una única liberación al final del sprint; al corte, producción está **en fecha**, no adelantada ni atrasada.

El primer perfil usa el avance verificable como aproximación interna mientras no exista un campo diario de trabajo restante por tarea. El segundo sigue el calendario real de entrega: permanece plano durante el sprint y debe bajar de 27 a 0 al liberar la versión `v0.1.0` al cierre. Ninguno de los dos modifica el alcance vigente de 27 PHU.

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

### Perfil de desarrollo — valor equivalente construido

```mermaid
xychart-beta
    title "Sprint 1: valor desarrollado"
    x-axis ["Inicio", "Semana 1"]
    y-axis "Puntos de valor acumulados" 0 --> 32
    line [0, 6.5]
```

### Perfil de producción — valor liberado

```mermaid
xychart-beta
    title "Sprint 1: valor liberado a producción"
    x-axis ["Inicio", "Semana 1"]
    y-axis "Puntos de valor liberados" 0 --> 32
    line [0, 0]
```

Al corte se observan **6,5 puntos equivalentes desarrollados**, equivalentes al **20,3 %** de los 32 puntos planificados para el Sprint 1; el valor productivo permanece en **0 puntos** hasta aceptar y liberar las HU.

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

En cada corte semanal se actualizan PHU equivalentes, burndown de desarrollo y valor desarrollado. Al cierre de cada sprint se registran por separado velocidad oficial, PHU y valor aceptados/liberados, predictibilidad y throughput. Las proyecciones permanecen separadas y rotuladas para que nunca se confundan con resultados obtenidos.

## Referencias metodológicas

- [Burndown and burnup guidance — Microsoft Learn](https://learn.microsoft.com/en-us/azure/devops/report/dashboards/burndown-guidance?view=azure-devops): el burndown se construye con trabajo restante y requiere una definición consistente del alcance.
- [Agile burndown chart tutorial — Atlassian](https://www.atlassian.com/agile/tutorials/burndown-charts): el eje vertical representa esfuerzo restante; un burnup es más apropiado cuando se desea destacar cambios de alcance.
- [Scrum Guide 2020](https://scrumguides.org/scrum-guide.html): solo el trabajo que satisface la definición de terminado forma parte del incremento.
- [Moving Beyond Velocity — Scrum.org](https://www.scrum.org/resources/blog/moving-beyond-velocity): la velocidad sirve para previsión y no debe confundirse con valor o productividad individual.
