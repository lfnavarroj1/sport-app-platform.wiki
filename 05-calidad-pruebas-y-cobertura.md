# Calidad pruebas y cobertura

Esta página está preparada para publicarse en la wiki de `sport-app-platform`.

## Evidencia disponible

| Repositorio | Pruebas | Cobertura | CI remota | Estado |
| --- | ---: | ---: | --- | --- |
| Backend | 157 | 96,9 % sentencias · 89,2 % ramas | [PR #1](https://github.com/lfnavarroj1/sport-app-backend/pull/1) en verde el 2026-10-09 | `VERIFICADO_EN_CI` |
| Frontend web | `N/D` | `N/D` | Sin evidencia | Andamiaje y comandos presentes; retorno pendiente |
| Móvil | `N/D` | `N/D` | Sin evidencia | Andamiaje pendiente |

## Code coverage chart

La barra representa la cobertura de sentencias del backend medida por CI el 2026-10-09 y la línea el umbral mínimo de 80 %. No se incluyen web ni móvil hasta contar con reportes reproducibles.

```mermaid
xychart-beta
    title "Cobertura backend verificada en CI"
    x-axis ["Backend"]
    y-axis "Cobertura (%)" 0 --> 100
    bar [96.9]
    line [80]
```

## Lectura correcta de cobertura

La cobertura ayuda a detectar código no ejercitado, pero no demuestra por sí sola:

- que los criterios de aceptación sean correctos;
- que las aserciones detecten regresiones;
- que exista integración real entre repositorios;
- que el sistema cumpla rendimiento, seguridad o disponibilidad;
- que una HU esté terminada.

Por eso cada corte debe presentar junto con cobertura:

- pruebas unitarias, integración, contrato, componente y E2E ejecutadas;
- tasa de éxito y fallos conocidos;
- ambiente y commit medidos;
- umbral configurado;
- evidencia de CI y artefactos;
- defectos abiertos por severidad.

## Indicadores de calidad por sprint

| Indicador | Fórmula o unidad | Sprint 1 | Sprint 2 | Sprint 3 |
| --- | --- | ---: | ---: | ---: |
| Pruebas ejecutadas | Conteo | 157 | `N/D` | `N/D` |
| Pruebas aprobadas | Porcentaje | 100 % (157/157) | `N/D` | `N/D` |
| Cobertura backend | Sentencias y ramas | 96,9 % · 89,2 % | `N/D` | `N/D` |
| Cobertura web | Sentencias y ramas | `N/D` | `N/D` | `N/D` |
| Defectos escapados | Conteo posterior a aceptación | `N/D` | `N/D` | `N/D` |
| Vulnerabilidades bloqueantes | Conteo | 0 en la ejecución registrada | `N/D` | `N/D` |
| E2E críticos aprobados | Aprobados / total | 0/1 recorrido vertical HU001 | `N/D` | `N/D` |

Los valores de sprint se llenan desde CI. La evidencia local previa al Sprint 1 permanece como línea base técnica y no se atribuye retroactivamente a una velocidad de sprint.

