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
| Cobertura y pruebas | Backend: 235 pruebas; 97,8 % sentencias | CI del PR #3 el 2026-10-11 (línea base del PR #1: 157 pruebas; 96,9 % sentencias; 89,2 % ramas) |

## Calidad, demo y evidencias

- Ejecución de CI: backend, [PR #1](https://github.com/lfnavarroj1/sport-app-backend/pull/1) (HU001, 13 checks, [ejecución](https://github.com/lfnavarroj1/sport-app-backend/actions/runs/38017064718)), [PR #2](https://github.com/lfnavarroj1/sport-app-backend/pull/2) (CORS, [ejecución](https://github.com/lfnavarroj1/sport-app-backend/actions/runs/38084452904)) y [PR #3](https://github.com/lfnavarroj1/sport-app-backend/pull/3) (HU003 backend/BFF, [ejecución](https://github.com/lfnavarroj1/sport-app-backend/actions/runs/38100735420)), todos en verde e integrados en `develop` el 2026-10-11.
- Backend sin integrar al corte: `bff-web` 0.4.0 (refresh token de HU003 en cookie `HttpOnly`, a pedido del frontend), verificado localmente con `ci-full` (251 pruebas, 97 %).
- Infraestructura como código: [PR #41](https://github.com/lfnavarroj1/sport-app-platform/pull/41) fusionado el 2026-10-10; Terraform validado y probado, todavía sin aplicación en GCP.
- Demo realizada: `N/D`.
- Artefactos o versiones: 8 imágenes del backend construidas en CI sin publicar; sin versión etiquetada.
- Defectos conocidos: `N/D`.

## Riesgos, decisiones y bloqueos

- HU001 aún no constituye valor aceptado: falta la revisión del sprint.
- HU003 tiene backend y BFF integrados y está sincronizada en el Project 4 como `In Progress`/`En curso`, 50 %. La web autentica con `/inicio` provisional; faltan los inicios y menús de ADR-025, la integración final del refresh, móvil, E2E y aceptación. Producción de la cookie web sigue bloqueada hasta que web y BFF compartan sitio.
- Decisiones aprobadas el 2026-10-10 y 2026-10-11 para HU003: JWT EdDSA con refresh rotativo, control de abuso por correo + IP, PyJWT y refresh web en cookie `HttpOnly` con `SameSite` configurable (`bff-web` 0.4.0, cambio incompatible pre-1.0).
- El incremento de alcance de 20 a 27 PHU se registra sin modificar la línea base histórica: HU001 aporta 5 PHU y HU003 aporta 2 PHU.
- El Project registra el Sprint 1 como `AT_RISK`: al corte siguen pendientes los 27 PHU comprometidos.

## Próximos pasos

1. Completar el corte de alcance y métricas de la semana.
2. Adjuntar evidencia verificable de las HU aceptadas.
3. Preparar la continuidad del Sprint 1 para la semana 2.
