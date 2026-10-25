# Resumen ejecutivo de SportApp

SportApp integra perfiles de deportistas, afiliación, planes de entrenamiento, servicios profesionales, eventos deportivos, sesiones móviles e integraciones externas. La solución usa clientes web y Android, BFF por canal, microservicios por dominio, PostgreSQL y mensajería Pub/Sub.

## Corte del 25 de octubre de 2026

| Dimensión | Estado verificado |
| --- | --- |
| Backlog | 43 HU, 107 PHU y 107 puntos de valor en el catálogo documental |
| Sprint 1 | 10 de 10 HU finalizadas; velocidad de 27 PHU y 32 puntos de valor entregados |
| Sprint 2 | 9 de 9 HU finalizadas; velocidad de 20 PHU y 29 puntos de valor entregados |
| Acumulado finalizado | 19 HU, 47 PHU y 61 puntos de valor |
| Publicación disponible | 7 HU, 21 PHU y 25 puntos de valor incluidos en releases publicadas |
| Backend | Trabajo de Sprint 1 y Sprint 2 integrado en `develop`; `v0.2.0` continúa como última release publicada |
| Frontend web | Trabajo de Sprint 1 y Sprint 2 integrado en `develop`; ejecución representativa con 1.807 pruebas, 97,98 % de sentencias y 93,41 % de ramas; `v0.2.0` continúa publicada |
| Móvil | Componentes aplicables integrados en `develop` y CI disponible; sin release publicada; cobertura consolidada `N/D` |
| Plataforma | Automatización de Cloud Build/Cloud Deploy y preparación de GCP integradas; sin release de plataforma ni despliegue productivo demostrado |

## Lectura del avance

Una HU se considera **finalizada** cuando todos sus componentes aplicables están integrados en `develop`. Bajo esta regla, las 10 HU seleccionadas de Sprint 1 y las 9 de Sprint 2 están finalizadas. La velocidad acumulada es de 47 PHU y el valor entregado suma 61 puntos.

La publicación se conserva como una dimensión independiente: cinco HU de Sprint 1 y dos de Sprint 2 aparecen en `v0.2.0`, para 21 PHU y 25 puntos de valor publicados. La ausencia de una release nueva no reabre una HU ya finalizada en `develop`.

## Situaciones que todavía limitan el MVP

- no existe una release móvil publicada;
- no existe una release de plataforma ni evidencia de producción en GCP;
- los tags `v0.2.0` de backend y web conservan metadatos internos `0.1.2`; deben alinearse en la siguiente release;
- la publicación coordinada de backend, web y móvil todavía no está disponible;
- el Project de GitHub conserva estados anteriores y requiere sincronización con las 19 HU finalizadas;
- el video y la evidencia navegable de la entrega de semana 3 todavía están por consolidar.

