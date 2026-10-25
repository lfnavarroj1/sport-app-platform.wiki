# Vista de despliegue

## Objetivo

Esta vista muestra dónde se ejecuta cada componente de SportApp en producción, tal como quedó implementado en `sport-app-platform` y aplicado en GCP en octubre de 2026. La infraestructura se divide en dos proyectos:

- un **proyecto de gestión**, que se conserva siempre;
- un **proyecto de producción**, cuyo plano costoso se enciende y apaga según la necesidad.

## Topología implementada en GCP

```mermaid
flowchart TB
    USERS[Usuarios web]
    MOBILE["Aplicación Android<br/>APK de producción"]
    EXT[Servicios de terceros]

    subgraph MGMT[Proyecto de gestión · se conserva]
      STATE[("Estado Terraform<br/>GCS versionado")]
      CB["Cloud Build<br/>release-backend · release-frontend<br/>promote-release"]
      EVI[("Evidencia de releases")]
      CD["Cloud Deploy<br/>aprobación humana obligatoria"]
    end

    subgraph PROD[Proyecto de producción · us-central1]
      AR["Artifact Registry<br/>sportapp-backend · sportapp-frontend"]

      subgraph RUN[Cloud Run · URL públicas provisionales]
        WEB[web]
        BFW[bff-web]
        BFM[bff-mobile]
      end

      subgraph VPC[VPC sportapp-prod-vpc]
        subgraph GKE[GKE regional · 3 zonas · namespace sportapp]
          ILB["Balanceadores internos<br/>IP fija por API"]
          APIS["APIs, 2 réplicas cada una<br/>usuarios · afiliación · servicios<br/>entrenamientos · eventos · terceros"]
          WORK["Publicadores outbox, proyectores<br/>y consumidor de alta gratuita"]
          JOBS["Jobs de migración<br/>uno por base y release"]
        end
        SQL[("Cloud SQL PostgreSQL 17<br/>regional HA · IP privada<br/>8 bases lógicas")]
        NAT[Cloud NAT]
      end

      PS["Pub/Sub<br/>tópico, proyector y DLQ por dominio"]
      SM[Secret Manager]
      OBS[Logging y Monitoring]
    end

    USERS --> WEB
    WEB --> BFW
    MOBILE --> BFM
    BFW -- egreso VPC directo --> ILB
    BFM -- egreso VPC directo --> ILB
    ILB --> APIS
    APIS --> SQL
    WORK --> SQL
    JOBS --> SQL
    WORK <--> PS
    SM -. secretos copiados por Terraform .-> GKE
    APIS -. salida a Internet .-> NAT -.-> EXT

    CB --> AR
    CB --> EVI
    EVI --> CD
    CD --> GKE
    CD --> RUN
    AR -. imágenes por digest .-> GKE
    AR -. imágenes por digest .-> RUN
```

| Elemento | Implementación |
| --- | --- |
| Web y BFF | Cloud Run: `web`, `bff-web` y `bff-mobile`. Los BFF entran a la VPC por egreso directo, solo para rangos privados. |
| Servicios core | GKE regional (`us-central1-a/b/c`), namespace `sportapp`. 15 Deployments: 6 APIs con 2 réplicas, publicadores outbox, proyectores CQRS y el consumidor de alta gratuita de Afiliación. |
| Acceso de los BFF a las APIs | Un Service `LoadBalancer` interno con IP fija por API (usuarios, afiliación, servicios, entrenamientos y eventos). No hay API Gateway ni Ingress público. |
| Datos | Una instancia Cloud SQL PostgreSQL 17 regional con alta disponibilidad, IP privada, PITR y 14 respaldos. Aloja 8 bases lógicas, una por modelo y dominio, cada dominio con su usuario (ADR-023). |
| Migraciones | Jobs de Kubernetes que crea Cloud Deploy en cada release, antes de actualizar los Deployments. |
| Mensajería | Pub/Sub: un tópico `sportapp.<dominio>.v1` por dominio CQRS con su suscripción de proyección y su DLQ; tópicos de integración de Afiliación y Servicios; suscripción filtrada de alta gratuita. |
| Imágenes | Artifact Registry con un repositorio por componente, tags inmutables y referencias por digest. |
| Secretos | Secret Manager (contraseñas por dominio y clave JWT). Terraform los copia como Secrets de Kubernetes; nunca se guardan en Git. |
| Identidades | Una cuenta de servicio por carga, mediante Workload Identity. Cuentas separadas para construir, promover, desplegar y aplicar Terraform. |
| Observabilidad | Cloud Logging y alertas de Cloud Monitoring sobre las suscripciones de proyección. |

## Diferencias con el diseño original

| Diseño original | Implementado | Motivo |
| --- | --- | --- |
| API Gateway e Ingress entre BFF y servicios | Balanceadores internos de GKE con IP fija, a los que los BFF llegan por la VPC | El tráfico BFF → API es interno; la capa de borde pública sigue pendiente. |
| Cloud Functions para integración y terceros | `third-party-management`, publicadores y consumidores como Deployments en GKE | Mismo modelo de despliegue, identidad y observabilidad para todas las cargas. |
| Dos Cloud SQL (escritura y lectura) | Una instancia regional HA con 8 bases lógicas | Costo (ADR-023 y [costos estimados](06-8-costos-estimados-gcp)); separar instancias no cambia bases ni usuarios. |
| Ambiente de staging | No existe | Desarrollo es local (Docker Desktop) y GCP aloja solo producción. |

## Correspondencia local y producción

| Capacidad | Desarrollo local | Producción en GCP |
| --- | --- | --- |
| Web y BFF | Pods en Kubernetes de Docker Desktop, namespace `sportapp-local` | Cloud Run |
| Servicios core | Deployments en Docker Desktop | Deployments en GKE, aplicados por Cloud Deploy |
| Base de datos | Un PostgreSQL con las mismas 8 bases y usuarios | Cloud SQL regional HA |
| Mensajería | Emulador de Pub/Sub con los mismos tópicos y suscripciones | Pub/Sub |
| Imágenes | Docker local, tags `dev-*` | Artifact Registry por digest |
| Configuración | Terraform `environments/local` | Terraform `production` y `production-workloads` |
| Secretos | Archivos locales no versionados | Secret Manager y Workload Identity |
| Observabilidad | Logs y pruebas locales | Cloud Logging y Monitoring |

## Capacidad configurada

| Parámetro | Valor en producción | Advertencia |
| --- | --- | --- |
| GKE | regional en 3 zonas, `e2-standard-4`, 3 a 9 nodos, canal `STABLE` | Sin prueba de pérdida de zona. |
| Réplicas | 2 por API; 1 por worker | Hipótesis por validar con carga. |
| Escalamiento de pods | sin HPA | Métricas y umbrales pendientes. |
| Cloud SQL | `db-custom-2-7680` (2 vCPU, 7,5 GB), disco de 20 GB autoexpandible hasta 200 GB | Presupuesto de conexiones por dominio pendiente de medir. |
| Cloud Run | 1 vCPU, 512 MiB, mínimo 1 y máximo 10 instancias, concurrencia 80 | Calibración pendiente. |
| Pub/Sub | retención de 7 días, reintentos de 10 a 600 s, DLQ tras 10 entregas (5 en Usuarios) | — |
| Carga de referencia | 1.000 solicitudes concurrentes (experimento histórico, latencia superior a 3 s) | No se ha repetido sobre esta topología. |

## Flujo de entrega

```mermaid
flowchart LR
    PR["Pull request<br/>develop → main"] --> CI["GitHub Actions<br/>calidad y pruebas, sin identidad GCP"]
    CI --> TAG[Tag vX.Y.Z en main]
    TAG --> CB["Cloud Build en GCP<br/>pruebas, imágenes por digest y evidencia"]
    CB --> AR[Artifact Registry]
    CB --> EV[Evidencia]
    EV --> PRM["promote-release<br/>lanzado por el operador"]
    PRM --> CD[Release de Cloud Deploy]
    CD --> AP{Aprobación humana}
    AP --> MIG["Jobs de migración<br/>hasta Complete"]
    MIG --> AP2{Aprobación}
    AP2 --> DEP["Deployments en GKE<br/>rollout y smoke"]
    AP --> CR["Cloud Run<br/>bff-web · bff-mobile · web"]
    TF["Terraform desde la estación<br/>del operador"] --> INFRA[Infraestructura y configuración]
```

- **GitHub** valida y crea los tags, pero nunca obtiene credenciales de GCP. Cloud Build lee el código mediante una conexión iniciada desde GCP.
- **Cada componente** construye una sola vez y publica por digest. El promotor solo acepta imágenes del registro propio que coincidan con la evidencia.
- **Cloud Deploy** exige aprobación en todos los targets. En el backend, las migraciones corren y terminan antes de actualizar los Deployments.
- **Terraform** lo aplica solo el operador, impersonando una cuenta exclusiva. Administra la infraestructura, mientras que Cloud Deploy administra imágenes, Deployments y Jobs; ningún campo tiene dos dueños.
- **La aplicación móvil** no participa en este despliegue. Se publica aparte, con su APK de producción firmado fuera de GitHub y apuntando a `bff-mobile`.

## Operación: plano fijo y plano operativo

| Plano | Recursos | Ciclo de vida |
| --- | --- | --- |
| Fijo | proyecto de gestión, estado, identidades, Cloud Build, Cloud Deploy, Artifact Registry, Secret Manager, red, Pub/Sub y observabilidad | Se crea una vez y se conserva. |
| Operativo | GKE, Cloud SQL y Cloud Run | `sportapp-gcp.ps1 up` lo crea y `down` lo destruye. `down` elimina los datos de Cloud SQL, conserva las imágenes y los secretos, y no se aplica si alcanzaría el plano fijo. |

Tras un `up`, la última release del backend se vuelve a promover: sus Jobs recrean los esquemas en la base nueva.

## Estado y pendientes

En octubre de 2026 se aplicaron en GCP el bootstrap y las raíces `production`, `production-workloads` y `delivery`. Cloud Build construyó las primeras releases de backend y frontend (`v0.2.0`), que se promovieron a Cloud Deploy. El primer ciclo destapó y corrigió varios problemas en la plataforma:

- permisos de las cuentas de entrega;
- namespace de los manifiestos de GKE;
- render de los BFF;
- dependencias de Artifact Registry.

El plano operativo puede estar apagado en un momento dado.

Pendientes:

- evidencia completa de un rollout (migraciones, Deployments y smoke) y de un rollback;
- capa de borde: dominio, TLS y protección perimetral de las URL de Cloud Run;
- HPA, PodDisruptionBudget y anti-affinity por zona;
- pruebas de carga y de pérdida de nodo o zona, y RTO/RPO medidos;
- restricción `GRANT`/`REVOKE` de cada usuario de Cloud SQL a sus bases;
- release de plataforma con el manifiesto completo (digests y evidencia).

Véase [Infraestructura Terraform](06-7-infraestructura-terraform).

[Volver a Arquitectura de la solución](06-arquitectura-de-la-solucion)
