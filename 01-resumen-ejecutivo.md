# Resumen ejecutivo de SportApp

## Identificación

| Campo | Valor |
| --- | --- |
| Grupo | Grupo 17 |
| Estudiante y único integrante | Luis Felipe Navarro Julio |
| Institución | Universidad de los Andes |
| Programa académico | Maestría en Ingeniería de Software |
| Modalidad de desarrollo | Proyecto individual |

## Problema y propuesta

SportApp busca integrar en una sola solución el perfil del deportista, planes de entrenamiento y alimentación, servicios profesionales, eventos deportivos, seguimiento de sesiones e integraciones externas. La solución contempla aplicaciones web y móvil, BFF por canal, microservicios por dominio, persistencia PostgreSQL y mensajería Pub/Sub.

El alcance académico exige un prototipo demostrable, backend y persistencia en la nube y evidencia de tácticas para atributos de calidad. La [síntesis de alcance y decisiones](10-decisiones-y-fuentes#alcance-mínimo) es la fuente de la wiki para decidir qué se presenta como cumplido.

## Estado al 2026-10-11

| Dimensión | Estado resumido | Evidencia o limitación |
| --- | --- | --- |
| Backlog | 40 HU y 100 PHU consolidados | Catálogo refinado HU001–HU040 |
| Planeación | Sprint 1: 05–18 oct.; Sprint 2: 19 oct.–1 nov.; Sprint 3: 2–22 nov.; evaluación: 23–29 nov. | Sprint 1: 10 HU y 27 PHU; 7 HU y 19 PHU permanecen sin asignar |
| Tablero | 40 HU asignadas a Luis Felipe Navarro Julio y 100 puntos de valor; 2 PR incorporados como evidencia | 2 HU en curso, 38 en backlog y ninguna aceptada |
| Backend | Andamiaje, HU001 backend/BFF web, CORS para el cliente web y HU003 backend/BFF web y móvil integrados en `develop` (PR #1, #2 y #3, 2026-10-11, con CI en verde). `bff-web` 0.4.0 (refresh token en cookie `HttpOnly`) verificado localmente en rama sin commit | Sin desplegar; producción de la cookie bloqueada hasta que web y BFF compartan sitio |
| Frontend web | HU001 integrada y autenticación HU003 verificada localmente con `/inicio` provisional | Navegación por actor de ADR-025, refresh integrado, E2E final y aceptación pendientes |
| Aplicación móvil | Repositorio inicial | Andamiaje y HU pendientes |
| Calidad backend | 235 pruebas en el job `integration-coverage` y 97,8 % de sentencias | Evidencia de CI del PR #3 (2026-10-11); la línea base del PR #1 fue 157 pruebas, 96,9 % de sentencias y 89,2 % de ramas |
| Incrementos verticales | Ninguno registrado como aceptado | HU001 permanece abierta por afiliación `FREE`; HU003 por navegación según actor, móvil y E2E multicanal |
| Infraestructura | Terraform local y base de producción fusionados en el PR #41 | Producción GCP validada sin aplicar; despliegue y evidencia pendientes |

## Lectura del avance

El proyecto ya redujo riesgo técnico en backend y autenticación web: fijó stack, estructura, contratos, comandos reproducibles, pruebas, imagen OCI y Kubernetes local. Los siguientes resultados que cambian el estado del producto son cerrar la afiliación `FREE` de HU001 y completar HU003 con navegación por actor, cliente móvil y E2E multicanal.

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
| CI remota | Backend en verde en los PR #1 (13 checks), #2 y #3 (16 checks cada uno), integrados en `develop` | Checks marcados como obligatorios y PR con prueba fallida bloqueado |
| MVP | Diseñado; no demostrado | Primer recorrido E2E aceptado |
