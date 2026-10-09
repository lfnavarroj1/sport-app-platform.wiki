# Planeación y sprints

## Línea base histórica

La planeación académica calculó una capacidad disponible de 28 PHU para cada sprint de dos semanas y 42 PHU para un sprint de tres semanas. La capacidad total planificada es 98 PHU. La asignación histórica se conservó como referencia y fue cargada el 9 de octubre de 2026 en el [Project 4: SportApp Platform](https://github.com/users/lfnavarroj1/projects/4), creado desde cero para el ciclo vigente.

```mermaid
xychart-beta
    title "Capacidad planificada por sprint"
    x-axis ["Sprint 1", "Sprint 2", "Sprint 3"]
    y-axis "PHU" 0 --> 45
    bar [28, 28, 42]
```

| Sprint | Fechas históricas de referencia | Duración | Capacidad planificada | HU en Project 4 | PHU de HU |
| --- | --- | ---: | ---: | ---: | ---: |
| Sprint 1 | 1–14 abr. 2024 | 2 semanas | 28 | 8 | 20 |
| Sprint 2 | 15–28 abr. 2024 | 2 semanas | 28 | 10 | 25 |
| Sprint 3 | 29 abr.–19 may. 2024 | 3 semanas | 42 | 15 | 36 |
| Sin asignar | — | — | — | 7 | 19 |
| **Total** | **7 semanas** | — | **98** | **40** | **100** |

El catálogo consolidado suma 100 PHU. La Entrega 3 mencionó 104 PHU en su texto, pero la suma verificable de HU001–HU040 es 100. El Project 4 contiene las 40 HU nuevas: 33 HU y 81 PHU tienen un sprint inicial; HU002, HU007, HU008, HU012, HU013, HU030 y HU040, que suman 19 PHU, permanecen `Sin asignar`.

Las historias de arquitectura y la deuda técnica del Project 2 no se copiaron. Toda tarea técnica nueva debe crearse en el repositorio propietario y enlazarse con la HU vigente, sin mezclar sus puntos con los 100 PHU funcionales.

## Historias por sprint

| Sprint | Historias de usuario de la línea base histórica |
| --- | --- |
| Sprint 1 | HU010, HU011, HU020, HU021, HU023, HU032, HU034, HU035 |
| Sprint 2 | HU001, HU005, HU006, HU014, HU015, HU016, HU019, HU024, HU028, HU033 |
| Sprint 3 | HU003, HU004, HU009, HU017, HU018, HU022, HU025, HU026, HU027, HU029, HU031, HU036, HU037, HU038, HU039 |
| Sin asignar | HU002, HU007, HU008, HU012, HU013, HU030, HU040 |

```mermaid
xychart-beta
    title "PHU de HU en Project 4"
    x-axis ["Sprint 1", "Sprint 2", "Sprint 3", "Sin asignar"]
    y-axis "PHU" 0 --> 40
    bar [20, 25, 36, 19]
```

El Project 4 comenzó con HU001 `En curso` y las demás historias en `Backlog`. Ningún estado `Done` del tablero anterior fue copiado; el avance y la velocidad del ciclo vigente exigen evidencia vertical y aceptación nueva.

## Planeación operativa

Antes de iniciar cada sprint se deben registrar:

- objetivo del sprint;
- fechas de inicio y fin;
- HU comprometidas y sus PHU;
- valor de negocio de cada HU;
- dependencias y riesgos;
- capacidad disponible del equipo;
- criterios de aceptación y evidencia de demo.

El compromiso no debe superar la capacidad usando como justificación trabajo parcial de otros sprints. La velocidad real de los dos primeros sprints debe emplearse para ajustar el tercero.

## Criterio de velocidad

```text
Velocidad del sprint = suma de PHU de las HU aceptadas en la revisión
Predictibilidad = PHU aceptados / PHU comprometidos
```

Los PHU no se recalculan después del sprint para hacer coincidir el plan con el resultado. Una historia no aceptada conserva todos sus puntos pendientes y, si continúa, se vuelve a planear de forma visible.

## Fuente de seguimiento

El [Project 4](https://github.com/users/lfnavarroj1/projects/4) conserva los campos `HU`, `Sprint`, `Estado`, `PHU`, `Valor`, `Ciclo`, `Repositorios afectados`, `Versión objetivo`, `Versión entregada`, `Fecha de inicio`, `Fecha de aceptación` y `Evidencia`, además de los campos nativos de GitHub. Valor, fechas, responsables y evidencia se completan cuando exista una decisión o medición verificable; no se inventan para llenar el tablero.

