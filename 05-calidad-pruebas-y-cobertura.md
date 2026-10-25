# Calidad, pruebas y cobertura

## Evidencia consolidada al 25 de octubre de 2026

| Componente | Release o estado | Pruebas | Cobertura | Evidencia |
| --- | --- | ---: | ---: | --- |
| Backend | Sprint 1 y Sprint 2 integrados en `develop`; `v0.2.0` publicada | `N/D` consolidado | `N/D` consolidado | [Ejecución representativa 40175174326](https://github.com/lfnavarroj1/sport-app-backend/actions/runs/40175174326) |
| Frontend web | Sprint 1 y Sprint 2 integrados en `develop`; `v0.2.0` publicada | 1.807 unitarias y 198 recorridos Playwright locales | 97,98 % sentencias; 93,41 % ramas | [Ejecución 40174752446](https://github.com/lfnavarroj1/sport-app-frontend/actions/runs/40174752446) |
| Móvil | Componentes aplicables integrados en `develop`; sin release | `N/D` consolidado | `N/D` | [Ejecución representativa 40175699948](https://github.com/lfnavarroj1/sport-app-movil/actions/runs/40175699948) |
| Plataforma | Sin release; validación de estructura e infraestructura | 52 pruebas Terraform | No aplica | [Ejecución 40078925455](https://github.com/lfnavarroj1/sport-app-platform/actions/runs/40078925455) |

La validación backend incluyó calidad, pruebas unitarias, integración y cobertura, control de secretos, seguridad y construcción de ocho imágenes. La validación web incluyó formato, lint, tipos, pruebas unitarias, cobertura, seguridad, build, Playwright contra entorno local/simulado y contenedor. La ejecución móvil incluyó calidad, pruebas unitarias, cobertura generada, pruebas instrumentadas, secretos y APK.

El E2E web de la release no prueba por sí solo un despliegue productivo integrado; ese alcance permanece pendiente en la plataforma.

## Estrategia vigente

| Alcance | Herramientas | Propósito |
| --- | --- | --- |
| Backend | `unittest`, HTTPX/TestClient, PostgreSQL efímero, emulador Pub/Sub y validación OpenAPI | Dominio, API, persistencia, eventos y contratos |
| Web | Jasmine, TestBed y Playwright | Lógica, componentes y recorridos del navegador |
| Móvil | Pruebas unitarias y Espresso | Lógica, navegación, persistencia local e interfaz Android |
| Rendimiento | Locust y k6 | Smoke, carga, estrés y umbrales |

Postman no es una herramienta adoptada porque no existe una colección versionada ni ejecución Newman en CI.

## Lectura correcta

La cobertura demuestra qué código fue ejercitado, pero no sustituye la integración entre repositorios, la seguridad, el rendimiento ni la publicación. Para el seguimiento de los sprints, una HU se considera finalizada cuando todos sus componentes aplicables están integrados en `develop`; las releases se informan por separado.

