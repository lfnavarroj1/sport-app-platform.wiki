# Métricas y gráficos de desarrollo

Esta página está preparada para publicarse en la wiki de `sport-app-platform`.

## Cuadro de mando

| Métrica | Definición | Frecuencia | Fuente | Estado actual |
| --- | --- | --- | --- | --- |
| Velocidad | PHU aceptados durante el sprint | Cierre de sprint | GitHub Projects y revisión | `N/D` |
| Predictibilidad | PHU aceptados / PHU comprometidos | Cierre de sprint | Registro de sprints | `N/D` |
| Throughput | Número de HU aceptadas | Cierre de sprint | GitHub Projects | `N/D` |
| Tiempo de ciclo | Días desde `En curso` hasta `Aceptada` | Por HU y sprint | GitHub Projects | `N/D` |
| Burndown | PHU comprometidos pendientes por día | Diario | Registro de burndown | `N/D` |
| Release burndown | PHU pendientes del alcance de release | Cierre de sprint | Alcance MVP y sprints | `N/D` |
| Valor entregado | Suma del valor de negocio de HU aceptadas | Cierre de sprint | Product Owner y revisión | `N/D` |
| Cobertura | Sentencias y ramas ejecutadas por pruebas | Ejecución de CI | Reportes de cobertura | Backend 96 % local |

## Velocity chart

La capacidad planificada sirve como referencia, no como velocidad real.

```mermaid
xychart-beta
    title "Capacidad histórica planificada"
    x-axis ["Sprint 1", "Sprint 2", "Sprint 3"]
    y-axis "PHU" 0 --> 45
    bar [28, 28, 42]
```

Cuando cierre cada sprint, agregue al mismo gráfico una serie con los PHU aceptados. No grafique historias «prácticamente terminadas».

## Sprint burndown chart

El burndown usa el compromiso del sprint después de la planeación. Cada día registra el saldo de PHU de HU no aceptadas.

| Día | PHU ideales pendientes | PHU reales pendientes | Cambio de alcance | Motivo |
| ---: | ---: | ---: | ---: | --- |
| 0 | `N/D` | `N/D` | 0 | Registrar al iniciar el Sprint 1 |

Fórmula de la línea ideal para un sprint de `D` días:

```text
Pendiente ideal del día d = compromiso inicial × (1 - d / D)
```

Si entra o sale alcance, registre el cambio en una columna separada. No modifique retroactivamente la línea base.

### Línea ideal de referencia para un sprint de 28 PHU

Este gráfico no representa ejecución real. Muestra la reducción lineal ideal durante diez días hábiles.

```mermaid
xychart-beta
    title "Sprint burndown ideal de referencia"
    x-axis ["D0", "D1", "D2", "D3", "D4", "D5", "D6", "D7", "D8", "D9", "D10"]
    y-axis "PHU pendientes" 0 --> 30
    line [28, 25.2, 22.4, 19.6, 16.8, 14, 11.2, 8.4, 5.6, 2.8, 0]
```

Cuando existan mediciones, el gráfico debe mostrar la línea ideal y una segunda línea con los PHU reales pendientes.

## Release burndown chart

El release burndown requiere primero aprobar qué HU forman el MVP. No debe usar automáticamente las 40 HU si la release académica tiene un alcance menor.

| Corte | PHU del alcance | PHU aceptados acumulados | PHU pendientes | Cambio de alcance |
| --- | ---: | ---: | ---: | ---: |
| Línea base | `N/D` | 0 | `N/D` | 0 |
| Sprint 1 | `N/D` | `N/D` | `N/D` | `N/D` |
| Sprint 2 | `N/D` | `N/D` | `N/D` | `N/D` |
| Sprint 3 | `N/D` | `N/D` | `N/D` | `N/D` |

### Referencia contra el backlog completo

La siguiente gráfica reproduce el comportamiento esperado de un release burndown como el del ejemplo: el eje horizontal representa los sprints y el vertical los PHU pendientes al inicio de cada sprint. Usa los 100 PHU del backlog completo y descuenta la capacidad histórica 28/28/42. Es una referencia de planeación; el release real debe recalcularse con las HU del MVP ratificado.

```mermaid
xychart-beta
    title "Release burndown de referencia"
    x-axis ["Sprint 1", "Sprint 2", "Sprint 3", "Cierre"]
    y-axis "PHU pendientes" 0 --> 100
    line [100, 72, 44, 2]
```

El saldo final de 2 PHU muestra que la capacidad histórica de 98 PHU no cubre automáticamente un backlog de 100 PHU.

## Value chart

El valor de negocio es distinto de los PHU. Antes de planear, el Product Owner asigna a cada HU una puntuación de 1 a 10:

| Puntuación | Interpretación |
| ---: | --- |
| 1–3 | Valor complementario o habilitador con impacto indirecto |
| 4–6 | Valor relevante para un recorrido o requisito del MVP |
| 7–8 | Valor alto y visible para usuarios o evaluadores |
| 9–10 | Capacidad imprescindible para aceptar la release |

```text
Valor entregado del sprint = suma del valor de negocio de HU aceptadas
Eficiencia de valor = valor entregado / PHU aceptados
```

No asigne valor proporcional a trabajo parcial. Para evitar sesgo, la puntuación se fija antes del sprint y cualquier cambio queda registrado.

### Flujo para producir el gráfico de valor

```mermaid
flowchart LR
    V[Asignar valor 1 a 10\nantes del sprint]
    P[Planear HU\npor sprint]
    A[Aceptar HU\nen la revisión]
    S[Sumar valor\nde HU aceptadas]
    G[Graficar valor\nplanificado y entregado]

    V --> P --> A --> S --> G
```

El `value chart` cuantitativo se incorpora cuando el responsable de producto asigne valor a las HU. Hasta entonces se mantiene como `N/D`; no se dibuja una serie de ceros.

## Métricas que no se usarán como velocidad

- cantidad de commits;
- líneas de código agregadas;
- horas conectadas;
- número de archivos modificados;
- puntos terminados por persona;
- cobertura aislada como sustituto de valor.

Estas cifras pueden ayudar a investigar un problema, pero incentivan comportamientos incorrectos si se convierten en objetivos de productividad.
