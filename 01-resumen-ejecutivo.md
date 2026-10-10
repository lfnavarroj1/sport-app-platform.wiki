# Resumen ejecutivo de SportApp

## Problema y propuesta

SportApp busca integrar en una sola solución el perfil del deportista, planes de entrenamiento y alimentación, servicios profesionales, eventos deportivos, seguimiento de sesiones e integraciones externas. La solución contempla aplicaciones web y móvil, BFF por canal, microservicios por dominio, persistencia PostgreSQL y mensajería Pub/Sub.

El alcance académico exige un prototipo demostrable, backend y persistencia en la nube y evidencia de tácticas para atributos de calidad. La [síntesis de alcance y decisiones](10-decisiones-y-fuentes#alcance-mínimo) es la fuente de la wiki para decidir qué se presenta como cumplido.

## Estado al 2026-10-10

| Dimensión | Estado resumido | Evidencia o limitación |
| --- | --- | --- |
| Backlog | 40 HU y 100 PHU consolidados | Catálogo refinado HU001–HU040 |
| Planeación | Sprint 1: 05–18 oct.; Sprint 2: 19 oct.–1 nov.; Sprint 3: 2–22 nov.; evaluación: 23–29 nov. | Sprint 1: 10 HU y 27 PHU; 7 HU y 19 PHU permanecen sin asignar |
| Tablero | 40 HU con responsable y 100 puntos de valor; 2 PR incorporados como evidencia | 1 HU en curso, 39 en backlog y ninguna aceptada |
| Backend | Andamiaje y HU001 backend/BFF web versionados en `feature/HU001-registrar-usuario`, con CI remota en verde en el PR #1 | Sin integrar en `develop` ni desplegar |
| Frontend web | Andamiaje Angular presente en el repositorio local | Retorno documental, contrato integrado y HU aceptadas pendientes |
| Aplicación móvil | Repositorio inicial | Andamiaje y HU pendientes |
| Calidad backend | 157 pruebas, 96,9 % de sentencias y 89,2 % de ramas | Evidencia de CI del 2026-10-09 (PR #1) |
| Incrementos verticales | Ninguno registrado como aceptado | HU001 permanece abierta por cliente web y E2E |
| Infraestructura | Terraform local y base de producción fusionados en el PR #41 | Producción GCP validada sin aplicar; despliegue y evidencia pendientes |

## Lectura del avance

El proyecto ya redujo riesgo técnico en el backend: fijó stack, estructura, contratos, comandos reproducibles, pruebas, imagen OCI y Kubernetes local. El siguiente resultado que cambia el estado del producto es cerrar un incremento vertical: cliente Angular → BFF web → usuarios → persistencia/evento, con CI remota y demo de HU001.

La presentación no debe confundir andamiaje con valor funcional. El andamiaje habilita el desarrollo; una HU aceptada demuestra valor entregado.

## Distribución del backlog por canal

```mermaid
pie showData
    title Distribución de PHU por canal
    "Solo web" : 62
    "Solo móvil" : 36
    "Web y móvil - HU003" : 2
```

Esta distribución describe alcance estimado, no avance ejecutado. HU003 es multicanal, pero sus 2 PHU se contabilizan una sola vez.

## Indicadores para el siguiente corte

| Indicador | Situación actual | Siguiente evidencia esperada |
| --- | --- | --- |
| Velocidad real | 0 PHU aceptados al corte | Primer cierre de sprint |
| Burndown | 27 PHU pendientes al 10/10 | Registro diario y aceptación de HU |
| Valor entregado | 0 de 100 | Primera HU aceptada |
| Cobertura web | `N/D` | Reporte `npm run test:ci` registrado en CI |
| CI remota | Backend en verde en el PR #1 (13 checks) | Checks marcados como obligatorios y PR con prueba fallida bloqueado |
| MVP | Diseñado; no demostrado | Primer recorrido E2E aceptado |
