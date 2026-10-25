# Métricas y gráficos de desarrollo

> Corte verificado: **25 de octubre de 2026**. La velocidad y el valor se reconocen cuando todos los componentes aplicables de una HU están integrados en `develop`. La publicación en releases se conserva como una métrica separada.

## Cuadro de mando

| Métrica | Resultado |
| --- | ---: |
| Backlog total | 43 HU · 107 PHU · 107 puntos de valor |
| Selección acumulada de Sprint 1 y Sprint 2 | 19 HU · 47 PHU · 61 puntos de valor |
| HU finalizadas en Sprint 1 y Sprint 2 | 19 de 19 |
| PHU finalizados | 47 de 47 |
| Valor entregado | 61 de 61 |
| HU incluidas en releases publicadas | 7 |
| PHU publicados | 21 |
| Valor publicado | 25 |
| Saldo de publicación frente al backlog total | 86 PHU de 107 |
| Pull requests abiertos en los cuatro repositorios | 0 |

## Cierre por sprint

| Sprint | Compromiso | Finalización en `develop` | Velocidad | Valor entregado | Publicación disponible |
| --- | --- | --- | --- | --- | --- |
| Sprint 1 | 10 HU · 27 PHU | 10 HU · 27 PHU | **27 PHU** | **32 de 32** | 5 HU · 17 PHU · 19 de valor |
| Sprint 2 | 9 HU · 20 PHU | 9 HU · 20 PHU | **20 PHU** | **29 de 29** | 2 HU · 4 PHU · 6 de valor |

Los dos sprints están finalizados. La diferencia de publicación no representa desarrollo pendiente: corresponde a código ya integrado que todavía no aparece en una release publicada —especialmente en móvil—.

## Burndown chart

### Referencia histórica del Sprint 1 — entrega semana 2

Este gráfico se conserva sin cambios, aunque represente el corte histórico del 18 de octubre.

![Burndown histórico de desarrollo del Sprint 1](assets/entregas/semana-02/burndown-desarrollo-sprint1.svg)

### Sprint 1 y Sprint 2 — cuatro semanas

![Burndown de desarrollo acumulado hasta la semana 3](assets/entregas/semana-03/burndown-desarrollo-semanas-1-3.svg)

### Proyecto completo — siete semanas

![Burndown del proyecto completo hasta la semana 3](assets/entregas/semana-03/burndown-proyecto-semanas-1-3.svg)

El primer gráfico sombrea Sprint 1 en las semanas 1–2 y Sprint 2 en las semanas 3–4. El segundo sombrea los tres sprints a lo largo de las siete semanas, con Sprint 3 en las semanas 5–7. La medición real termina en semana 3: el saldo del alcance seleccionado es cero y, sobre el backlog completo de 107 PHU, permanecen 60 PHU no finalizadas.

## Velocity chart

### Sprint 1 y Sprint 2 — cuatro semanas

![Velocity de desarrollo acumulada hasta la semana 3](assets/entregas/semana-03/velocity-desarrollo-semanas-1-3.svg)

### Proyecto completo — siete semanas

![Velocity del proyecto completo hasta la semana 3](assets/entregas/semana-03/velocity-proyecto-semanas-1-3.svg)

El primer gráfico actualizado sombrea Sprint 1 en las semanas 1–2 y Sprint 2 en las semanas 3–4. El segundo conserva las siete semanas y sombrea también Sprint 3 en las semanas 5–7. La medición real termina en semana 3 con **47 PHU finalizadas**; el perfil planificado llega a 81 PHU al cierre de Sprint 3 y deja 26 PHU sin asignar. De las 47 PHU finalizadas, 21 ya aparecen en releases publicadas, dato que no limita la velocidad.

## Value chart

### Sprint 1 y Sprint 2 — cuatro semanas

![Value de desarrollo acumulado hasta la semana 3](assets/entregas/semana-03/value-desarrollo-semanas-1-3.svg)

### Proyecto completo — siete semanas

![Value del proyecto completo hasta la semana 3](assets/entregas/semana-03/value-proyecto-semanas-1-3.svg)

El primer gráfico actualizado sombrea Sprint 1 en las semanas 1–2 y Sprint 2 en las semanas 3–4. El segundo conserva las siete semanas y sombrea Sprint 3 en las semanas 5–7. La medición real termina en semana 3 con **61 puntos finalizados**; el perfil planificado llega a 87 puntos al cierre de Sprint 3 y deja 20 puntos sin asignar. De los 61 puntos finalizados, 25 aparecen en releases publicadas: 19 de Sprint 1 y 6 de Sprint 2.

## Seguimiento de publicación

El catálogo conserva 107 PHU. Las siete HU incluidas en las releases disponibles suman 21 PHU; por tanto, 86 PHU del backlog total todavía no aparecen en una release publicada. Este indicador mide publicación, no finalización del sprint.

| Hito | Alcance total | PHU publicados | PHU pendientes de publicación |
| --- | ---: | ---: | ---: |
| Línea base vigente | 107 | 0 | 107 |
| Publicación disponible `v0.2.0` | 107 | 21 | 86 |
| Finalización de Sprint 1 y Sprint 2 | 107 | 21 | 86 |

![Release burndown histórico del proyecto](assets/entregas/semana-02/burndown-produccion-proyecto.svg)

## Code coverage chart

![Cobertura consolidada de las releases publicadas](assets/entregas/semana-02/code-coverage-cierre.svg)

La figura de cobertura de semana 2 se conserva como referencia histórica. La ejecución representativa de semana 3 registra 97,98 % de sentencias y 93,41 % de ramas en frontend; el porcentaje móvil consolidado permanece `N/D` y no se representa como cero.
