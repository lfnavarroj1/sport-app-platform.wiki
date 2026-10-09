# Riesgos y próximos pasos

## Riesgos principales para la entrega

| Riesgo | Impacto en la presentación | Respuesta inmediata |
| --- | --- | --- |
| Sprints sin fechas ni compromiso registrados | No se pueden calcular burndown, velocidad ni predictibilidad | Configurar campos y sprints en GitHub Projects |
| Andamiajes sin commit ni PR | No existe evidencia reproducible de integración | Crear ramas, PR y ejecutar checks remotos |
| HU001 sin cliente Angular | No existe un incremento vertical aceptable | Implementar formulario, contrato y E2E |
| Aplicación móvil sin andamiaje | Bloquea HU026–HU040 y varios requisitos MVP | Completar stack, comandos y CI móvil |
| Alcance de release sin ratificar | El release burndown no tiene denominador estable | Seleccionar HU exactas del MVP |
| Valor de negocio sin puntuar | No se puede mostrar valor entregado | Product Owner puntúa HU 1–10 antes del sprint |
| GCP y WIF pendientes | No se puede demostrar nube ni promoción | Ratificar proyecto, identidades, registro y destino |
| CI remota no evidenciada | Cobertura y artefactos siguen siendo locales | Ejecutar PR con checks obligatorios y conservar URL |

## Próximos pasos recomendados

1. Definir fechas, objetivo y HU del Sprint 1 en GitHub Projects.
2. Asignar valor de negocio a las HU candidatas del MVP.
3. Versionar e integrar el andamiaje backend y web mediante PR.
4. Cerrar HU001 como incremento web vertical con E2E.
5. Iniciar el registro diario de burndown.
6. Establecer el alcance exacto de la release académica.
7. Completar el andamiaje móvil.
8. Ratificar la plataforma GCP y ejecutar un despliegue de desarrollo.

## Decisiones requeridas del equipo

- fechas reales de los tres sprints;
- HU incluidas en la primera release;
- responsable que acepta funcionalmente las HU;
- puntuación de valor de negocio;
- umbral de cobertura web;
- estrategia de ramas y protecciones;
- destino GCP de cada tipo de carga.

Esta lista contiene los riesgos que cambian el mensaje de avance o la capacidad de demostrar el proyecto. Las decisiones que los originan se resumen en [Decisiones, fuentes y alcance](10-decisiones-y-fuentes).

