# Planeación y sprints

## Cronograma vigente

```mermaid
gantt
    title Cronograma de SportApp — 2026
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    section Desarrollo
    Sprint 1 :done, s1, 2026-10-05, 14d
    Sprint 2 :active, s2, 2026-10-19, 14d
    Sprint 3 :s3, 2026-11-02, 21d
    section Cierre
    Evaluación :eval, 2026-11-23, 7d
```

| Fase | Fechas | HU | PHU | Valor |
| --- | --- | ---: | ---: | ---: |
| Sprint 1 | 05–18 oct. | 10 | 27 | 32 |
| Sprint 2 | 19 oct.–1 nov. | 9 | 20 | 29 |
| Sprint 3 | 2–22 nov. | 14 | 34 | 26 |
| Sin asignar | — | 10 | 26 | 20 |
| **Backlog** | — | **43** | **107** | **107** |

## Historias de usuario seleccionadas

Las historias seleccionadas se muestran con nombre, canal, estimación y estado para que la planeación no dependa únicamente de una lista de códigos. El estado proviene del [registro central de implementación](../../arquitectura/historias/estado-implementacion-hu.md), con corte verificado del 25 de octubre de 2026. Para esta entrega, una HU se considera **finalizada cuando todos sus componentes aplicables están integrados en `develop`**; la publicación en una release se informa por separado.

### Sprint 1 — selección y cierre

| HU | Historia | Canal | PHU | Valor | Finalización | Publicación |
| --- | --- | --- | ---: | ---: | --- | --- |
| HU001 | Registrar usuario | Web | 5 | 5 | Finalizada | Publicada en `v0.2.0` |
| HU003 | Iniciar sesión | Web y móvil | 2 | 5 | Finalizada | Pendiente de release móvil |
| HU010 | Crear plan de entrenamiento | Web | 5 | 5 | Finalizada | Publicada en `v0.2.0` |
| HU011 | Ver historial de entrenamiento | Web | 2 | 2 | Finalizada | Publicada en `v0.2.0` |
| HU020 | Visualizar disponibilidad | Web | 2 | 3 | Finalizada | Publicada en `v0.2.0` |
| HU021 | Crear evento masivo | Web | 3 | 4 | Finalizada | Publicada en `v0.2.0` |
| HU023 | Consultar calendario de eventos | Web | 2 | 3 | Finalizada | Pendiente de nueva release backend/web |
| HU032 | Iniciar o finalizar entrenamiento | Móvil | 2 | 3 | Finalizada | Pendiente de release móvil |
| HU034 | Calcular FTP y VO₂max | Móvil | 2 | 1 | Finalizada | Pendiente de release móvil |
| HU035 | Ver calendario deportivo | Móvil | 2 | 1 | Finalizada | Pendiente de release móvil |
| **Total** | **10 HU** | — | **27** | **32** | **10 finalizadas** | **5 publicadas; 5 pendientes de publicación** |

### Sprint 2 — selección y cierre

| HU | Historia | Canal | PHU | Valor | Finalización | Publicación |
| --- | --- | --- | ---: | ---: | --- | --- |
| HU005 | Registrar datos demográficos y fisiológicos | Web | 2 | 3 | Finalizada | Publicada anticipadamente en `v0.2.0` |
| HU006 | Registrar hábitos deportivos | Web | 2 | 3 | Finalizada | Pendiente de nueva release backend/web |
| HU014 | Crear plan de alimentación | Web | 3 | 4 | Finalizada | Pendiente de nueva release backend/web |
| HU015 | Crear servicio | Web | 3 | 4 | Finalizada | Pendiente de nueva release backend/web |
| HU016 | Seleccionar o cambiar plan de afiliación | Web | 2 | 4 | Finalizada | Pendiente de nueva release backend/web |
| HU019 | Publicar servicios | Web | 2 | 3 | Finalizada | Pendiente de nueva release backend/web |
| HU024 | Publicar evento | Web | 2 | 3 | Finalizada | Publicada anticipadamente en `v0.2.0` |
| HU028 | Sugerir planes de entrenamiento | Web y móvil | 2 | 3 | Finalizada | Pendiente de releases web, backend y móvil |
| HU033 | Ver tablero de entrenamientos | Móvil | 2 | 2 | Finalizada | Pendiente de release móvil |
| **Total** | **9 HU** | — | **20** | **29** | **9 finalizadas** | **2 publicadas; 7 pendientes de publicación** |

### Otras asignaciones del backlog

| Grupo | Historias |
| --- | --- |
| Sprint 3 | HU004, HU009, HU017, HU018, HU022, HU025, HU026, HU027, HU029, HU031, HU036, HU037, HU038, HU039 |
| Sin asignar | HU002, HU007, HU008, HU012, HU013, HU030, HU040, HU041, HU042, HU043 |

## Cierre de Sprint 1 y Sprint 2 al 25 de octubre

| Sprint | HU seleccionadas | PHU | Valor | Finalización en `develop` | Publicación en release |
| --- | ---: | ---: | ---: | --- | --- |
| Sprint 1 | 10 | 27 | 32 | **10 de 10 HU; 27 de 27 PHU** | 5 HU, 17 PHU y 19 puntos de valor |
| Sprint 2 | 9 | 20 | 29 | **9 de 9 HU; 20 de 20 PHU** | 2 HU, 4 PHU y 6 puntos de valor |
| **Acumulado** | **19** | **47** | **61** | **19 de 19 HU finalizadas** | **7 HU, 21 PHU y 25 puntos de valor publicados** |

El código requerido por las 19 HU seleccionadas está integrado y no existen pull requests abiertos en los cuatro repositorios. Por tanto, Sprint 1 y Sprint 2 están **finalizados**. Las releases describen qué parte del trabajo ya fue publicada, pero no condicionan el cierre de las HU ni el cálculo de velocidad y valor de esta entrega.

## Criterios de seguimiento

```text
HU finalizada = todos sus componentes aplicables integrados en develop
Velocidad del sprint = PHU de las HU finalizadas
Predictibilidad = PHU finalizados / PHU comprometidos
Valor entregado = valor de las HU finalizadas
```

GitHub Project conserva 43 HU y 55 elementos. El 25 de octubre se sincronizaron las 19 historias seleccionadas de Sprint 1 y Sprint 2: las diez HU de Sprint 1 y las nueve de Sprint 2 quedaron en `Aceptada`, `Done` y 100 % de avance, con evidencia de integración. La distribución visible quedó en 19 HU aceptadas, dos en curso y 22 en backlog. La publicación continúa registrada en un campo separado y no condiciona la finalización.

