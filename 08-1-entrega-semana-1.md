# Entrega semana 1

> Estado: **En curso**. El corte se realizará el 11 de octubre de 2026.

## Identificación

| Campo | Valor |
| --- | --- |
| Periodo | 5 al 11 de octubre de 2026 |
| Sprint o fase | Sprint 1 |
| Hito asociado | Versión `v0.1.0` en preparación |
| Fecha de corte | 11 de octubre de 2026 |
| Objetivo semanal | Registrar la línea base e iniciar la ejecución del Sprint 1 |

## Resumen ejecutivo

Entrega en elaboración. Al 10 de octubre el tablero ya contiene responsables, valor, avance verificable y dos PR como evidencia. El resultado definitivo se registrará al cierre semanal del 11 de octubre.

## Alcance e historias de usuario

| Elemento | Resultado | Evidencia |
| --- | --- | --- |
| HU comprometidas en el Sprint 1 | 10 | [GitHub Project 4](https://github.com/users/lfnavarroj1/projects/4) |
| HU en curso | 1 — HU001 al 50 % | [HU001](https://github.com/lfnavarroj1/sport-app-platform/issues/1) |
| HU aceptadas | 0 | Ninguna cumple aún el incremento vertical |
| HU pendientes del Sprint 1 | 10 | GitHub Project |

## Métricas

| Métrica | Resultado | Observación |
| --- | ---: | --- |
| PHU comprometidos | 27 | 20 iniciales + 5 por HU001 + 2 por HU003 |
| PHU aceptados | 0 | HU001 conserva sus 5 PHU pendientes |
| Throughput | 0 | Ninguna HU aceptada |
| Valor entregado | 0 | Ninguna HU aceptada; 5 puntos de HU001 siguen pendientes |
| Cobertura y pruebas | Backend: 157 pruebas; 96,9 % sentencias; 89,2 % ramas | CI del PR #1 el 2026-10-09 |

## Calidad, demo y evidencias

- Ejecución de CI: backend, [PR #1](https://github.com/lfnavarroj1/sport-app-backend/pull/1) hacia `develop` con 13 checks en verde el 2026-10-09 ([ejecución](https://github.com/lfnavarroj1/sport-app-backend/actions/runs/38017064718)).
- Infraestructura como código: [PR #41](https://github.com/lfnavarroj1/sport-app-platform/pull/41) fusionado el 2026-10-10; Terraform validado y probado, todavía sin aplicación en GCP.
- Demo realizada: `N/D`.
- Artefactos o versiones: 8 imágenes del backend construidas en CI sin publicar; sin versión etiquetada.
- Defectos conocidos: `N/D`.

## Riesgos, decisiones y bloqueos

- HU001 aún no constituye valor aceptado porque faltan Angular y E2E.
- El incremento de alcance de 20 a 27 PHU se registra sin modificar la línea base histórica: HU001 aporta 5 PHU y HU003 aporta 2 PHU.
- El Project registra el Sprint 1 como `AT_RISK`: al corte siguen pendientes los 27 PHU comprometidos.

## Próximos pasos

1. Completar el corte de alcance y métricas de la semana.
2. Adjuntar evidencia verificable de las HU aceptadas.
3. Preparar la continuidad del Sprint 1 para la semana 2.
