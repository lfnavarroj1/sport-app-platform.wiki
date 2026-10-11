# Métricas y gráficos de desarrollo

Esta página está preparada para publicarse en la wiki de `sport-app-platform`.

## Cuadro de mando

| Métrica | Definición | Frecuencia | Fuente | Estado actual |
| --- | --- | --- | --- | --- |
| Velocidad | PHU aceptados durante el sprint | Cierre de sprint | GitHub Projects y revisión | 0 PHU al corte; cierre pendiente |
| Predictibilidad | PHU aceptados / PHU comprometidos | Cierre de sprint | Registro de sprints | 0/27 al corte; cierre pendiente |
| Throughput | Número de HU aceptadas | Cierre de sprint | GitHub Projects | 0 al corte |
| Tiempo de ciclo | Días desde `En curso` hasta `Aceptada` | Por HU y sprint | GitHub Projects | `N/D` |
| Burndown | PHU comprometidos pendientes por día | Diario | Registro de burndown | 27 PHU pendientes al 10/10 |
| Release burndown | PHU pendientes del alcance de release | Cierre de sprint | Alcance MVP y sprints | `N/D` |
| Valor entregado | Suma del valor de negocio de HU aceptadas | Cierre de sprint | Product Owner y revisión | 0 de 100 al corte |
| Cobertura | Sentencias y ramas ejecutadas por pruebas | Ejecución de CI | Reportes de cobertura | Backend 96,9 % sentencias y 89,2 % ramas en CI |

## Velocity chart

El compromiso vigente sirve como referencia, no como velocidad real. La capacidad provisional es 28, 28 y 42 PHU; el alcance realmente asignado es 27, 20 y 34 PHU.

```mermaid
xychart-beta
    title "PHU comprometidos por sprint"
    x-axis ["Sprint 1", "Sprint 2", "Sprint 3"]
    y-axis "PHU" 0 --> 45
    bar [27, 20, 34]
```

Cuando cierre cada sprint, agregue al mismo gráfico una serie con los PHU aceptados. No grafique historias «prácticamente terminadas».

## Sprint burndown chart

El burndown usa el compromiso del sprint después de la planeación. Cada día registra el saldo de PHU de HU no aceptadas.

| Día | PHU ideales pendientes | PHU reales pendientes | Cambio de alcance | Motivo |
| ---: | ---: | ---: | ---: | --- |
| 0 — 05/10 | 20 | 20 | 0 | Línea base del Sprint 1 |
| 4 — 09/10 | 12 | 25 | +5 | HU001 se incorpora al Sprint 1 al existir trabajo y CI verificables |
| 5 — 10/10 | 10 | 27 | +2 | HU003 se adelanta desde Sprint 3; ninguna HU ha sido aceptada |

Fórmula de la línea ideal para un sprint de `D` días:

```text
Pendiente ideal del día d = compromiso inicial × (1 - d / D)
```

Si entra o sale alcance, registre el cambio en una columna separada. No modifique retroactivamente la línea base.

### Línea ideal del Sprint 1: 20 PHU

Este gráfico no representa ejecución real. Muestra la reducción lineal ideal durante diez días hábiles.

```mermaid
xychart-beta
    title "Sprint burndown ideal de referencia"
    x-axis ["D0", "D1", "D2", "D3", "D4", "D5", "D6", "D7", "D8", "D9", "D10"]
    y-axis "PHU pendientes" 0 --> 30
    line [20, 18, 16, 14, 12, 10, 8, 6, 4, 2, 0]
```

### Burndown real en puntos de control

```mermaid
xychart-beta
    title "Sprint 1: ideal frente a saldo real"
    x-axis ["05/10", "09/10", "10/10"]
    y-axis "PHU pendientes" 0 --> 30
    line [20, 12, 10]
    line [20, 25, 27]
```

La primera línea conserva la base ideal original de 20 PHU. La segunda muestra el saldo real y hace visibles las incorporaciones de HU001 (+5 PHU) y HU003 (+2 PHU); no se reduce por trabajo parcial.

## Release burndown chart

El release burndown requiere primero aprobar qué HU forman el MVP. No debe usar automáticamente las 40 HU si la release académica tiene un alcance menor.

| Corte | PHU del alcance | PHU aceptados acumulados | PHU pendientes | Cambio de alcance |
| --- | ---: | ---: | ---: | ---: |
| Línea base | `N/D` | 0 | `N/D` | 0 |
| Sprint 1 | `N/D` | `N/D` | `N/D` | `N/D` |
| Sprint 2 | `N/D` | `N/D` | `N/D` | `N/D` |
| Sprint 3 | `N/D` | `N/D` | `N/D` | `N/D` |

### Referencia contra el backlog completo

La siguiente gráfica reproduce el comportamiento esperado de un release burndown como el del ejemplo: el eje horizontal representa los sprints y el vertical los PHU pendientes al inicio de cada sprint. Usa los 100 PHU del backlog completo y descuenta los compromisos vigentes 27/20/34, suponiendo únicamente para esta referencia que todas esas HU son aceptadas en su sprint. El release real debe recalcularse con las HU del MVP ratificado y con los resultados efectivos.

```mermaid
xychart-beta
    title "Release burndown de referencia"
    x-axis ["Sprint 1", "Sprint 2", "Sprint 3", "Cierre"]
    y-axis "PHU pendientes" 0 --> 100
    line [100, 73, 53, 19]
```

El saldo final de 19 PHU coincide con HU002, HU007, HU008, HU012, HU013, HU030 y HU040, que todavía no están asignadas. La capacidad teórica no se descuenta en un burndown: solo se descuenta alcance aceptado.

## Value chart

El valor de negocio es distinto de los PHU. El backlog distribuye **100 puntos de valor** entre las 40 HU; así, el porcentaje de valor aceptado se obtiene directamente sobre una base de 100. La ponderación inicial usa valores de 1 a 5 por historia:

| Puntuación | Interpretación |
| ---: | --- |
| 1 | Valor complementario o de evolución posterior |
| 2 | Aporte funcional acotado |
| 3 | Valor relevante para un recorrido de usuario |
| 4 | Capacidad de alto impacto para el MVP |
| 5 | Capacidad esencial o habilitadora de recorridos principales |

La distribución completa está en el catálogo de historias. HU003 incluye el inicio de sesión web y móvil como una sola historia, con 5 puntos de valor; no se duplica por canal.

```mermaid
xychart-beta
    title "Puntos de valor por dominio"
    x-axis ["Usuarios", "Afiliación", "Servicios", "Entrenamientos", "Eventos", "Terceros"]
    y-axis "Valor" 0 --> 35
    bar [22, 7, 16, 31, 21, 3]
```

```mermaid
xychart-beta
    title "Puntos de valor por sprint inicial"
    x-axis ["Sprint 1", "Sprint 2", "Sprint 3", "Sin asignar"]
    y-axis "Valor" 0 --> 40
    bar [32, 29, 26, 13]
```

```text
Valor entregado del sprint = suma del valor de negocio de HU aceptadas
Eficiencia de valor = valor entregado / PHU aceptados
Avance de valor de la release = valor aceptado acumulado / 100
```

No asigne valor proporcional a trabajo parcial. Para evitar sesgo, la puntuación se fija antes del sprint y cualquier cambio queda registrado.

### Flujo para producir el gráfico de valor

```mermaid
flowchart LR
    V[Asignar y ratificar valor\nsobre un total de 100]
    P[Planear HU\npor sprint]
    A[Aceptar HU\nen la revisión]
    S[Sumar valor\nde HU aceptadas]
    G[Graficar valor\nplanificado y entregado]

    V --> P --> A --> S --> G
```

La línea de valor planificado puede construirse desde esta distribución. Al corte existe una medición real de **0 puntos aceptados**: HU001 sigue en curso y sus 5 puntos permanecen pendientes.

## Avance verificable del flujo

El campo `Avance verificable (%)` permite observar ejecución sin alterar velocidad ni valor. Su escala es: `Backlog=0`, `Preparada=10`, `En curso=50`, `En revisión=80` y `Aceptada=100`. HU001 está en 50 %; el PR backend #1 está en 80 % y el PR de Terraform #41 en 100 %.

## Métricas que no se usarán como velocidad

- cantidad de commits;
- líneas de código agregadas;
- horas conectadas;
- número de archivos modificados;
- puntos terminados por persona;
- cobertura aislada como sustituto de valor.

Estas cifras pueden ayudar a investigar un problema, pero incentivan comportamientos incorrectos si se convierten en objetivos de productividad.
