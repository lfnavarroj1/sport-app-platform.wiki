# Riesgos y próximos pasos

## Riesgos vigentes

> **Riesgo resuelto el 25 de octubre de 2026:** Project 4 fue sincronizado con las 19 HU finalizadas de Sprint 1 y Sprint 2. El tablero muestra 19 HU en `Aceptada`, dos en `En curso` y 22 en `Backlog`; Semana 1 y Semana 2 conservan sus cortes históricos sin modificaciones.

| Riesgo | Impacto | Acción recomendada |
| --- | --- | --- |
| Ausencia de release móvil | Las HU móviles están finalizadas en `develop`, pero aún no tienen un artefacto versionado publicado | Publicar una release móvil después de validar el alcance integrado |
| Regresión de acceso móvil por actor | La aplicación móvil debe seguir siendo exclusiva para deportistas | Mantener pruebas que rechacen organizadores y profesionales antes de emitir credenciales |
| Sin release de plataforma | No existe una composición completa e inmutable de SportApp | Publicar manifiesto, versiones y evidencias de integración |
| Producción GCP sin evidencia | La automatización existe, pero no puede demostrarse despliegue ni promoción productiva | Aplicar las raíces GCP, ejecutar una promoción aprobada y conservar sus evidencias |
| Versiones internas distintas del tag | Backend y web publicaron `v0.2.0`, pero sus archivos de versión indican `0.1.2` | Alinear tag, metadatos y endpoints de diagnóstico en la siguiente release |
| Cobertura móvil no consolidada | Falta un indicador comparable de calidad Android | Publicar reporte de cobertura en CI y asociarlo a la release |
| Video de la semana 3 pendiente | La entrega académica todavía no reúne en video las evidencias de la rúbrica | Grabar el recorrido en el orden de la entrega y enlazarlo en la página de semana 3 |

## Próximos pasos

1. Publicar una combinación compatible de backend, frontend web y móvil sin reabrir las HU ya finalizadas.
2. Consolidar una release de plataforma, completar su manifiesto y demostrar el ambiente integrado.
3. Aplicar la automatización existente en GCP, promover una composición aprobada y conservar la evidencia productiva.
4. Alinear los metadatos internos de backend y web con su próxima versión SemVer.
5. Consolidar y publicar el indicador de cobertura móvil.
6. Preparar el video de la semana 3 siguiendo el orden de la rúbrica.

