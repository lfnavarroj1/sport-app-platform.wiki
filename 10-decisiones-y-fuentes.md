# Decisiones, fuentes y alcance

## Fuentes de verdad

| Información | Fuente |
| --- | --- |
| Alcance, PHU, valor y dependencias | Catálogo y paquetes de `arquitectura/` |
| Estado de implementación | Código, PR, releases y corte documental central de repositorios del 20 de octubre de 2026 |
| Aceptación funcional | Release publicada que contenga todo el alcance requerido de la HU |
| Calidad | GitHub Actions y reportes identificados |
| Composición completa | Manifiesto y release de `sport-app-platform` |
| Planeación operativa | GitHub Projects, sincronizado con el catálogo y las releases al 20 de octubre de 2026 |
| Comunicación a interesados | Esta wiki |

## Regla de aceptación ratificada

Todo lo incluido completamente en una release publicada se considera aceptado y funcional. Para aplicar esta regla:

- la release debe cubrir todos los componentes y canales exigidos por la HU;
- una HU multicanal no se cierra con la release de un solo canal;
- un backend publicado no cierra una HU si su pantalla obligatoria sigue pendiente;
- código, pruebas o PR sin release prueban implementación, no aceptación final;
- si GitHub Projects contradice una release publicada, se actualiza el tablero y no se revierte la aceptación.

Con esta regla, al 20 de octubre de 2026 están aceptadas HU001, HU005, HU010, HU011, HU020, HU021 y HU024.

## Decisiones arquitectónicas vigentes

Se mantienen como vinculantes los ADR aceptados de `arquitectura/decisiones/`, incluidos microservicios por dominio, CQRS selectivo, PostgreSQL por servicio, Pub/Sub, BFF independiente por canal, outbox, desarrollo local en Kubernetes, producción en GCP, catálogo de planes precargado, navegación por actor, aplicación móvil offline first y ADR-047 para CI en GitHub sin identidad GCP y entrega mediante Cloud Build/Cloud Deploy.

Cuando dos documentos se contradicen, prevalecen, en este orden: decisión ratificada más reciente, ADR vigente, contrato versionado, paquete de asignación y guía de desarrollo. El grafo es un índice de solo lectura y no reemplaza las fuentes.

## Alcance mínimo del MVP

- registro y perfil del deportista;
- afiliación gratuita inicial y catálogo de planes precargado;
- autenticación web por actor y acceso móvil exclusivo para deportistas;
- experiencia móvil offline first;
- servicios profesionales y su disponibilidad;
- planes e historial de entrenamiento;
- creación, publicación, consulta e inscripción a eventos;
- sesiones deportivas móviles e indicadores;
- composición versionada y despliegue productivo demostrable;
- atributos de calidad medidos con evidencia.

