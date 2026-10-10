# Costos estimados de producción en GCP

## Propósito y vigencia

Esta página estima el costo mensual de ejecutar la arquitectura objetivo de SportApp en Google Cloud. Su objetivo es apoyar decisiones de capacidad y presupuesto; no sustituye una cotización ni la factura real.

**Fecha base de precios:** 10 de octubre de 2026.  
**Región:** `us-central1` (Iowa).  
**Moneda de facturación:** dólares estadounidenses, antes de impuestos.  
**Conversión de planeación:** COP 4.000 por USD; no representa una tasa de cambio contractual.

La topología física de Cloud SQL, la capacidad definitiva de GKE y el tráfico todavía están pendientes de pruebas. Por esa razón se presentan escenarios y supuestos explícitos.

## Resultado ejecutivo

| Escenario | Costo mensual estimado | Costo anual estimado | Aproximado mensual en COP |
| --- | ---: | ---: | ---: |
| Desarrollo local | USD 0 en GCP | USD 0 | COP 0 |
| Desarrollo GCP bajo demanda, destruido después de probar | USD 20–80 | Depende de las ventanas de uso | COP 80.000–320.000 |
| **Producción piloto optimizada** | **USD 700–950** | **USD 8.400–11.400** | **COP 2,8–3,8 millones** |
| Capacidad aplicada literalmente: 22 pods de 2 vCPU y 2 GiB | USD 2.300–2.800 | USD 27.600–33.600 | COP 9,2–11,2 millones |
| Una instancia Cloud SQL HA por cada uno de los cinco dominios | USD 3.200–3.800 | USD 38.400–45.600 | COP 12,8–15,2 millones |
| Una instancia Cloud SQL HA por cada uno de los ocho almacenes lógicos | USD 4.100–4.700 | USD 49.200–56.400 | COP 16,4–18,8 millones |

Para planeación se adopta provisionalmente **USD 820 mensuales como valor central** y **USD 1.000 mensuales como presupuesto máximo inicial de producción**. La autorización del despliegue deberá recalcular este valor con Terraform, la calculadora de GCP y las pruebas de carga vigentes.

## Escenario recomendado: producción piloto optimizada

Este escenario conserva la arquitectura GKE + Cloud Run + Cloud SQL, pero no extrapola a todos los servicios la capacidad observada solamente en el dominio de usuarios.

| Componente | Supuesto de cálculo | Estimación mensual |
| --- | --- | ---: |
| GKE regional Standard | Tres nodos `e2-standard-4`, uno por zona, discos de arranque y tarifa del clúster | USD 370–450 |
| Cloud SQL PostgreSQL | Una instancia regional HA consolidada, 2 vCPU, 8 GiB, 100 GiB SSD y aproximadamente 100 GiB de respaldo utilizado | USD 300–330 |
| Cloud Run | Web, BFF web y BFF móvil; baja demanda y entre cero y una instancia mínima según el SLO | USD 0–50 |
| Red y entrada | Un balanceador HTTPS, una regla principal, Cloud NAT con una IP y tráfico moderado | USD 25–60 |
| Pub/Sub, Artifact Registry y Secret Manager | Bajo volumen, imágenes depuradas y pocas versiones activas de secretos | USD 0–15 |
| Logging y Monitoring | Ingesta controlada, preferiblemente dentro de 50 GiB mensuales de logs | USD 0–25 |
| Margen de variación | Redondeo, funciones e incrementos pequeños de uso | incluido en el rango |
| **Total de planeación** | **Pago por uso, sin descuentos comprometidos** | **USD 700–950/mes** |

```mermaid
pie showData
    title Distribución del valor central mensual: USD 820
    "GKE" : 410
    "Cloud SQL" : 315
    "Cloud Run" : 25
    "Red y entrada" : 45
    "Mensajería, artefactos, secretos y observabilidad" : 25
```

El gráfico representa el valor central de planeación, no una factura observada. La tabla de supuestos es la fuente de la estimación.

## Cálculos principales

### GKE optimizado

Un clúster GKE cobra USD 0,10 por hora, es decir, aproximadamente USD 73 al mes usando 730 horas. En GKE Standard también se cobran las máquinas de Compute Engine. Tres nodos `e2-standard-4` en `us-central1`, más discos y administración del clúster, producen una base cercana a USD 380 mensuales; se reserva margen hasta USD 450 para ajustes de capacidad.

La capa gratuita mensual del clúster aplica a Autopilot o Standard zonal, no a la tarifa de un clúster Standard regional. Consulte los [precios oficiales de GKE](https://cloud.google.com/kubernetes-engine/pricing) y los [precios de máquinas de propósito general](https://cloud.google.com/products/compute/pricing/general-purpose).

### Cloud SQL consolidado

Como referencia, una instancia Cloud SQL Enterprise regional HA con 2 vCPU y 8 GiB cuesta aproximadamente USD 263 al mes en cómputo:

```text
(2 vCPU × USD 0,1074 + 8 GiB × USD 0,0182) × 730 horas
= USD 263,09/mes
```

Al agregar aproximadamente 100 GiB de almacenamiento SSD HA y 100 GiB de respaldo utilizado, el total se aproxima a **USD 305 mensuales**. Consulte los [precios oficiales de Cloud SQL](https://cloud.google.com/sql/pricing).

Esta cifra supone una instancia física consolidada con bases, propietarios, permisos y pools separados. No significa compartir esquemas o permitir escrituras entre dominios. La decisión final entre una, dos, cinco u ocho instancias físicas sigue pendiente.

### Capacidad literal documentada

El inventario actual contiene once Deployments lógicos en GKE:

- cinco APIs de dominio;
- tres publicadores de outbox;
- tres proyectores de lectura.

Si a todos se les asignaran dos pods de 2 vCPU y 2 GiB, existirían 22 pods con solicitudes totales de **44 vCPU y 44 GiB**. En GKE Autopilot de propósito general, antes de almacenamiento efímero, el cálculo aproximado sería:

```text
CPU:     44 × USD 0,0445 × 730 horas       = USD 1.429,34
Memoria: 44 × USD 0,0049225 × 730 horas    = USD   158,15
GKE Autopilot aproximado                   = USD 1.587,49/mes
```

Al sumar dos instancias físicas Cloud SQL HA, Cloud Run, red y observabilidad, la arquitectura se acerca a **USD 2.300–2.800 mensuales**. Esta no es la recomendación inicial: la capacidad de 2 vCPU y 2 GiB por pod fue observada directamente solo para usuarios y debe validarse por servicio.

### Sensibilidad a Cloud SQL

Cloud SQL es la mayor incertidumbre después de GKE. Tomando aproximadamente USD 305 por instancia HA de referencia:

| Topología física | Cloud SQL aproximado/mes | Efecto esperado en el total |
| --- | ---: | ---: |
| Una instancia consolidada | USD 305 | Escenario piloto de USD 700–950 |
| Dos instancias: escritura y lectura consolidadas | USD 610 | Aproximadamente USD 1.000–1.300 con GKE optimizado |
| Cinco instancias: una por dominio | USD 1.525 | Aproximadamente USD 3.200–3.800 con capacidad GKE literal |
| Ocho instancias: una por almacén lógico | USD 2.440 | Aproximadamente USD 4.100–4.700 con capacidad GKE literal |

Las réplicas de lectura, almacenamiento adicional, mayor retención de copias o máquinas más grandes aumentan estos valores.

## Servicios de costo variable

| Servicio | Referencia utilizada | Riesgo de incremento |
| --- | --- | --- |
| Cloud Run | Escala según CPU, memoria, solicitudes e instancias mínimas. Consulte [precios de Cloud Run](https://cloud.google.com/run/pricing). | Instancias mínimas, baja concurrencia o procesamiento prolongado. |
| Pub/Sub | Los primeros 10 GiB mensuales de throughput básico por cuenta de facturación no tienen costo; después se cobra por volumen. Consulte [precios de Pub/Sub](https://cloud.google.com/pubsub/pricing). | Muchos suscriptores, retención, reintentos, mensajes grandes o tráfico entre regiones. |
| API Gateway | Los primeros dos millones de llamadas mensuales por cuenta no tienen costo. Consulte [precios de API Gateway](https://cloud.google.com/api-gateway/pricing). | Más llamadas y transferencia hacia Internet. |
| Cloud Logging | Los primeros 50 GiB por proyecto al mes están incluidos; la ingesta adicional tiene costo. Consulte [precios de Cloud Logging](https://cloud.google.com/logging). | Logs de depuración en producción, payloads grandes o retención extendida. |
| Artifact Registry | Primeros 0,5 GiB por cuenta incluidos; el almacenamiento adicional se cobra por GiB. Consulte [precios de Artifact Registry](https://cloud.google.com/artifact-registry/pricing). | Conservar todas las imágenes, capas grandes y falta de limpieza. |
| Secret Manager | Incluye una cantidad pequeña de versiones y operaciones gratuitas. Consulte [precios de Secret Manager](https://cloud.google.com/secret-manager/pricing). | Versiones activas sin depuración o accesos de alta frecuencia. |
| Load Balancing | Hasta cinco reglas de reenvío en un proyecto parten de USD 0,025 por hora, más procesamiento y egreso. Consulte [precios de Load Balancing](https://cloud.google.com/load-balancing/pricing). | Tráfico público y múltiples balanceadores. |
| Cloud NAT | Cobra por VM asociada, IP, GiB procesado y egreso. Consulte [precios de red VPC](https://cloud.google.com/vpc/network-pricing). | Descargas frecuentes desde nodos privados o alto egreso. |

## Elementos no incluidos

La estimación no incluye:

- impuestos ni variación de la tasa de cambio;
- dominio, certificados de terceros o licencias externas;
- Google Cloud Armor, CDN o servicios de seguridad que todavía no están aprobados;
- tráfico elevado hacia Internet o entre regiones;
- réplicas de lectura, múltiples regiones o una segunda región de recuperación;
- Backup for GKE, soporte Premium o herramientas externas de observabilidad;
- pruebas de carga prolongadas y ambientes `development` o `staging` encendidos permanentemente;
- descuentos por compromiso, créditos promocionales o precios negociados.

## Presupuesto y controles obligatorios

Para el primer despliegue de producción se propone:

| Control | Valor inicial |
| --- | --- |
| Presupuesto mensual | USD 1.000 |
| Alerta informativa | 50 %: USD 500 |
| Alerta preventiva | 80 %: USD 800 |
| Alerta crítica | 90 %: USD 900 |
| Escalamiento y revisión inmediata | 100 %: USD 1.000 |
| Revisión | Semanal durante el piloto; mensual cuando el consumo sea estable |
| Reestimación | Antes de cada release que cambie capacidad, topología o retención |

Las alertas de presupuesto **no detienen automáticamente el gasto**. Deben complementarse con:

- límites máximos de réplicas en GKE y Cloud Run;
- solicitudes de CPU y memoria obtenidas mediante pruebas;
- políticas de retención y exclusión de logs;
- limpieza de imágenes y versiones de secretos;
- etiquetas de ambiente, servicio, propietario, sprint y centro de costo;
- exportación y revisión del costo real por servicio;
- destrucción de ambientes no productivos recreables después de conservar la evidencia necesaria.

Consulte [Presupuestos y alertas de facturación](https://cloud.google.com/billing/docs/how-to/budgets) y el [ciclo de encendido, suspensión y destrucción](06-7-infraestructura-terraform#encendido-apagado-y-costos).

## Cómo convertir la estimación en presupuesto aprobado

Antes del primer `terraform apply` de producción se debe:

1. fijar la modalidad y capacidad real de GKE;
2. decidir la cantidad de instancias físicas Cloud SQL;
3. definir almacenamiento, respaldos, RPO y RTO;
4. estimar solicitudes, mensajes, logs y egreso mensuales;
5. cargar esos valores en la [calculadora oficial de Google Cloud](https://cloud.google.com/products/calculator);
6. comparar el resultado con `terraform plan` y el presupuesto autorizado;
7. desplegar el piloto y comparar semanalmente estimado frente a costo real;
8. reemplazar en esta página las hipótesis por mediciones, sin borrar el historial de la estimación.

## Estado de la estimación

| Elemento | Estado al 10/10/2026 |
| --- | --- |
| Servicios incluidos | Identificados. |
| Precios públicos de referencia | Consultados. |
| Capacidad por servicio | Pendiente de pruebas. |
| Topología física de Cloud SQL | Pendiente de ADR. |
| Tráfico y egreso | Pendientes de medición. |
| Factura real de producción | No existe todavía. |
| Presupuesto recomendado | USD 1.000/mes para el piloto optimizado. |

[Volver a Arquitectura de la solución](06-arquitectura-de-la-solucion)
