# Diseño de experimento


---


# Validación de Diseño para Carga Masiva de Productos Médicos

## Propósito del experimento

El objetivo principal es validar, en el contexto de MediSupply, que la arquitectura propuesta basada en microservicios Python, orquestación serverless y despliegue en AWS (con paridad local mediante Docker) es capaz de soportar de manera confiable y eficiente la carga masiva de productos médicos. El objetivo es demostrar que el sistema puede manejar volúmenes de datos propios de una cadena de suministro multinacional (más de 5,500 SKUs activos y crecimiento proyectado al doble en 5 años) con los atributos de calidad exigidos: disponibilidad ≥ 99.95%, latencia de consultas ≤ 2 segundos, seguridad regulatoria y trazabilidad end-to-end. Para ello se construirá un prototipo mínimo del flujo de ingestión y se medirán resultados de forma objetiva; con esa evidencia se decidirá mantener, ajustar o replantear el diseño.

Los puntos de sensibilidad clave son: la variabilidad y calidad de datos, la capacidad de Aurora y tamaño de lote (5K–50K filas) que impactan throughput y locks, la configuración de memoria y concurrencia de Lambdas (afecta duración y costos), la latencia de eventos S3→Step Functions y cuotas de servicios (API Gateway, Aurora connections), además de factores de seguridad/regulación (KMS, WAF, residencia de datos) y costos operativos. Estos elementos definen la estabilidad, eficiencia y sostenibilidad del diseño, y son los que se medirán y ajustarán en el experimento.

## Resultados esperados

  * **General**

    - Validar que la arquitectura soporta cargas masivas de productos médicos de MediSupply con resiliencia, seguridad y escalabilidad, en línea con los objetivos estratégicos (reducción de pérdidas, disponibilidad en tiempo real y crecimiento proyectado).

  * **Procesar 250K filas en ≤ 20 minutos (≥ 12.5K filas/min), error ≤ 0.1%, DLQ=0**

      - MediSupply hoy maneja 5.500+ SKUs y quiere crecer; la carga masiva debe escalar a volúmenes grandes sin re-trabajo manual.

      - Caso de estrés realista: fijamos  250K filas (150–300 MB en CSV) es alto, pero alcanzable para un MVP serio. Es varias veces el catálogo actual y simula escenarios de onboarding de nuevos proveedores/países.

      - Capacidad técnica: el pipeline S3 → Step Functions (Map) → Lambdas (validator/upserter) → Aurora permite paralelismo controlado. Con lotes de 10K filas y concurrencia 16–32, Aurora con COPY a staging + UPSERT paginado sostiene tasas de 10–30K filas/min en entornos similares, siempre que índices/locks estén bien diseñados. colocamos  ≥12.5K filas/min como meta conservadora para cumplir en ≤20 min.

      - Calidad: el ≤0.1% de error obliga a capturar/aislar filas malas (S3 errors/…csv + products_stg.errors) sin frenar el lote — esto reduce retrabajo y asegura trazabilidad.

      - DLQ=0 al cierre: indica que reintentos e idempotencia están correctos; si la DLQ crece, hay cuello de botella en validación o BD que exige tuning.

  * **Idempotencia por sha256_file + hash_key por fila; duplicados controlados con unique_key** en cargas reales hay reenvíos, duplicados o correcciones. Sin idempotencia, repites o pisas datos.

  * **Trazabilidad end-to-end con import_id y panel (CloudWatch)**

      - Motivo: sector salud = auditoría y cumplimiento. Necesitas demostrar qué entró, qué se rechazó y por qué.

      -  Métrica mínima útil: rows_processed, rows_error, duration_per_state, aurora_cpu, lambda_throttles, dlq_depth. Con eso sabemos si el  límite es datos, compute, DB o cuotas.
     


## Recursos requeridos

- **Tecnologías**: 

  * Lenguaje/Runtime: Python 3.12 (FastAPI, Pydantic, SQLAlchemy/psycopg, boto3).

  * Local (paridad): Docker Compose, PostgreSQL (Aurora‑like), MinIO (S3), LocalStack (SQS/SNS/Step Functions opcional), Redis (cache  opcional), OpenSearch (opcional).
 
  * AWS (experimento): S3 (landing raw/processed/errors), API Gateway (HTTP), AWS Lambda (Import API vía Mangum; validator/upserter), Step Functions (Map), Aurora PostgreSQL Serverless v2, SQS DLQ, Cognito (OIDC/PKCE), CloudWatch (Logs/Metrics/Alarms), X‑Ray/OTel, KMS, IAM, WAF (en CloudFront/API GW).

  * CI/CD: GitHub Actions con OIDC → ECR; despliegue en ECS Fargate (si se empaqueta API como contenedor) o serverless puro (Lambda).
 
  * Pruebas de performance: Apache JMeter (local y en CI/CD, headless con Docker), opcional Taurus o jmeter‑maven‑plugin.

  * Herramientas: Postman para APIs, k6 o JET para micro‑carga del presign, pytest para unit tests.

  * Framework: React

- **Hardware**: 
 
  * Máquinas de desarrollo con 16GB RAM mínimo

## Interpretación

### Éxito (pasa criterios):

* La arquitectura serverless por lotes (S3 + Step Functions + Lambdas + Aurora) es viable para el dominio y escalable: para 1M filas, se puede lograr con mayor maxConcurrency, memoria de Lambda y ACUs de Aurora, o partición por archivos (sharding temporal).

* Coste controlado y operación simple: no hay servidores a mantener; autoscaling por demanda.

### Parcial/ajustes (no pasa algún umbral):

* Rendimiento: subir memoria de Lambda (más CPU), ajustar chunk size (5–50K), habilitar COPY a products_stg y UPSERT en páginas, revisar ACU de Aurora y conexiones (max_connections, pool).

* Errores de datos: reforzar reglas Pydantic, catálogo risk_class y normalización; mejorar mapeo de headers; enriquecer reportes de errores.

* Estabilidad: revisar Map concurrency en Step Functions, retries con backoff y DLQ; verificar límites de API Gateway y tamaño de payloads (S3 multipart).

* Con dos o más iteraciones de tuning, se espera cumplir los umbrales sin cambiar el diseño base.

 ### Negativa/criterios y plan de acción no viable:

* Rendimiento insuficiente: throughput sostenido < 8K filas/min (tiempo total > 30 min para 250K), Aurora CPU > 85% por ≥ 5 min o locks/reintentos que impidan cerrar la corrida; timeouts en Step Functions/Lambda al procesar lotes razonables (5–25K).

* Calidad de datos: error rate > 1% o duplicados > 0.2% pese a validadores y unique_key; catálogos críticos (GMDN/risk_class) sin converger tras una iteración de mapping, impidiendo UPSERT confiable.

* Confiabilidad: DLQ > 0 al finalizar o fallas repetidas de idempotencia (sha256_file/hash_key) causando efectos duplicados o inconsistentes.

* Costo muy elevados

## Elementos de arquitectura involucrados

* **ASRs asociados**

  - Disponibilidad ≥ 99.95%; tolerancia a fallos; despliegues sin downtime.

  - Latencia: consultas críticas ≤ 1–2 s; carga masiva ≤ 20 min (250K filas).

  - Escalabilidad: picos (400 pedidos/min), crecimiento de SKUs/usuarios, autoescalado.

  - Integración: móvil, inventarios, logística, proveedores/reguladores, pagos.

  - Observabilidad: métricas, trazas y logs correlacionados; SLOs/alertas.


## Esfuerzo estimado

 La meta es terminar el experimento en ≤ 30 horas de reloj gracias a trabajo en paralelo del equipo de 4 personas:

   - Infra mínima (IaC) – S3, API GW+Lambda, Step Functions, Aurora Serverless v2, IAM/KMS, SG. 6h

   - Import API (FastAPI en Lambda/Mangum) – POST /imports (presign), GET /imports/{id} (status), persistencia imports. 5h

   - Validator Lambda – Pydantic schemas, mapping dinámico, escritura products_stg/S3 errores. 6h
   
   - Upserter Lambda – COPY a staging + UPSERT paginado a products; idempotencia hash_key. 5h

   - Orquestación Step Functions – definición Discover→Split→Validate(Map)→Upsert(Map)→Summarize, retries y DLQ. 3h

   - Observabilidad/Alarmas – métricas custom, dashboard CloudWatch, alarmas clave. 3h.

   - Pruebas y reporte – datasets 250K/100K, ejecución, consolidado de resultados y recomendaciones. 2h

Total: 30 horas (dependencias: cuenta AWS/roles listos, VPC por defecto o endpoints administrados; dataset de prueba disponible).

   * Opcional (no suma al calendario se corre en paralelo): paridad local con Docker (opcional, 4–6h en paralelo)
docker-compose.yml (PostgreSQL + MinIO + servicios), .env.local, Makefile, smoke test 50K filas y JMeter headless.



---


# Hipótesis de diseño

Si implementamos la carga masiva de productos médicos sobre una arquitectura serverless en AWS —S3 + AWS Lambda + Aurora PostgreSQL, expuesta vía API Gateway  con microservicios desarrollados en Python y Frontend en TypeScript Web con React. Y mantenemos paridad local opcional con Docker para pruebas rápidas, entonces el sistema podrá ingerir, validar y consolidar catálogos a escala multinacional cumpliendo los ASRs (disponibilidad, latencia, escalabilidad, integración y observabilidad) con costo bajo y operación simple, dentro de un esfuerzo máximo de 30 horas de calendario con 4 ingenieros.

# Punto de sensibilidad

### Principal:

**Capacidad de Aurora + tamaño de lote**: este es el factor que más determina el throughput y el riesgo de bloqueos durante COPY→staging y el UPSERT. Lotes demasiado grandes o una concurrencia superior a la capacidad real de Aurora disparan la CPU, aumentan los locks y llevan el tiempo total de importación por encima de los 20 minutos, aunque el resto esté bien.

### Secundarios

* **Variabilidad y calidad de datos**: cambios de formato/encoding, anchura de columnas y catálogos, además de filas sucias o duplicadas, elevan errores y reprocesos, generando colisiones en claves y tiempo extra en validación

* **Configuración de Lambdas y concurrencia del Map**: la memoria de Lambda define la CPU disponible y, junto con el MaxConcurrency del estado Map de Step Functions, impacta duración, reintentos y costo.

* **Idempotencia y duplicación**: los reintentos o reenvíos del mismo archivo pueden duplicar efectos si no hay control.

# Historia de arquitectura asociada

HU-WEB-004: Carga de Productos Masiva (OBLIGATORIA)
**Como** Administrador de Compras **Quiero** cargar productos médicos de manera masiva **Para** mantener un catálogo actualizado de productos disponibles para la venta

# Nivel de incertidumbre

**Alto**  - Dado el SLO exigente (≤20 min para 250K filas), la dependencia del dimensionamiento de Aurora y el tuning de lote/concurrencia (riesgo de locks), la variabilidad/calidad de datos y precondiciones operativas, sumado a la poca experticia de los 4 ingenieros en AWS serverless (Lambda, Step Functions, Aurora), FastAPI/Pydantic y pruebas de performance (JMeter), el riesgo de desvío inicial es significativo.


---


# Estilos de Arquitectura asociados al experimento
* **Microservicios**: genera descomposición por dominios, cada servicio con su propia BD y cliclo de vida. 

* **Serverless**: lógica en AWS Lambda orquestada por Step Functions, datos en S3/Aurora, entrada vía API Gateway.

* **Sagas orquestadas (con Step Functions)**: que permita coordinar pasos del proceso con retries/backoff, DLQ y compensaciones en caso que lo llegue a requerir.

* **Hexagonal**: permite que el dominio quede aislado de detalles de arquitectura.

* **Capas**: Separación entre presentación, lógica de negocio y persistencia.

* **Database-per-Service + Staging/UPSERT**: cada servicio con su BD; staging table + COPY para ingestión y UPSERT idempotente a tablas finales.

# Análisis (Atributos de calidad que favorece y desfavorece)

### Favorece

* ****Disponibilidad****: porque se tiene servicios administrados multi‑AZ, Sagas con retries/backoff y DLQ, idempotencia (archivo/fila), desacople por eventos.

* **Escalabilidad**: la aplicación garantiza que la carga masiva de catálogos no se detenga ni se degrade aunque aumente el volumen de productos o usuarios concurrentes. Esto se logra gracias al autoescalado en el procesamiento de archivos, la elasticidad en el almacenamiento y la capacidad de la base de datos para ajustarse a la demanda, manteniendo siempre tiempos de respuesta estables para el usuario..

* **Latencia**: porque COPY→staging + UPSERT paginado reducen I/O y Locks; para lectura se habilita CQRS/índices y opcional OpenSearch.

### Desfavores

* **Portabilidad** : porque Step Functions/Lambda/Aurora son específicos de AWS.

---


# Tácticas de Arquitectura asociadas al experimento

* **Disponibilidad**: reintentos automáticos con esperas crecientes, se envían los fallos definitivos a una cola aparte (DLQ) y usamos circuit breakers (patrón Circuit Breaker) para evitar que errores persistentes en la BD o servicios externos provoquen fallas en cascada.

* **Escalabilidad**: se modificas la concurrencia del flujo (Step Functions) y la memoria de las Lambdas (más CPU). Ajustamos la capacidad de Aurora (ACUs) en caso necesario.

* **Integración**: API Gateway como fachada (auth, rate-limit, WAF ) y los  eventos S3 disparan Step Functions.

* **Mantenibilidad**: dominio aislado.


---


# Listado de componentes (Microservicios) involucrados en el experimento

| Microservicio | Propósito y comportamiento esperado | Tecnología Asociada |
| ------------------------------ | --- | --- |
| API Gateway | Puerta de entrada a la Import API; autenticación, rate-limit, CORS y mapeo de rutas. | Amazon API Gateway (HTTP)      |
| Importación (API de cargas)    | Registrar una importación, generar pre-signed POST/PUT para subir el CSV a S3, devolver import_id, exponer /status y evitar reprocesos del mismo archivo. Debe validar tamaño/tipo, autenticar con Cognito y resistir picos sin bloquear.    | Python + FastAPI, API Gateway, S3. Local opcional: Docker, Postgres.  |
| Validador de Productos  | Leer el CSV por chunks, mapear encabezados, normalizar y validar reglas. Escribir válidas en staging y errores en errors/*.csv sin frenar el lote. Métricas por lote y tolerancia a fallos con reintentos. |  AWS Lambda (Python), Aurora (psycopg/SQLAlchemy), CloudWatch Metrics. Local opcional: Docker, MinIO, Postgres. |
| Orquestador de Importación    | Coordina Discover → Split → Validate(Map) → Upsert(Map) → Summarize con retries + backoff y DLQ; actualiza estado.    |AWS Step Functions y SQS (DLQ)|
| Web App (Portal Admin)   | Interfaz de usuario para subir CSV, seguimiento de importaciones por import_id, descarga de reportes de error, y gestión de estado (local y de servidor).  | React + TypeScript,  React Hook Form + Zod (formularios/validación), TanStack Query (estado de servidor), S3 + CloudFront para hosting.  |




---


# Listado de conectores involucrados en el experimento

| Conector | Comportamiento deseado en el experimento | Tecnología Asociada |
| --- | --- | --- |
| Web App → API de Importación   | Invocar POST /imports para obtener pre-signed URL    | HTTPS API Gateway → Lambda   |
| Web App → S3 (pre-signed POST/PUT   | Subida directa del CSV a S3 con multipart, reintentos por parte y validación de tipo/tamaño.    | Amazon S3 (pre-signed POST/PUT, Multipart Upload), SDK/browser   |
| API Gateway → Lambda (Import API)   | Entrega de la petición con mapeo proxy, baja latencia y escalado automático.    | API Gateway (HTTP) ↔ AWS Lambda   |
|S3 → Step Functions (inicio de pipeline) | Al crear el objeto en raw/…, disparar ejecución del flujo de importación.| S3 Event Notification → EventBridge/Step Functions StartExecution|
| Step Functions → Lambdas (Map)| Orquestar Validate/Upsert con MaxConcurrency, retries con backoff + jitter y manejo de errores.| AWS Step Functions ↔ AWS Lambda|
|Validator Lambda → S3 | Leer CSV/partes y escribir errores a errors/*.csv sin frenar el lote.|boto3 S3 GetObject/PutObject |
|CloudFront/WAF → API Gateway & S3 |Entregar la Web App estática con baja latencia y proteger la API (OWASP). |CloudFront, AWS WAF, S3 Static Hosting |


---



| Tecnología asociada con el experimento (Desarrollo, infraestructura, almacenamiento) | Justificación |
| --- | --- |
|  **Lenguajes de programación** - JavaScript/TypeScript, Python  | JavaScript para React (requerido), Python para microservicios (equipo familiarizado)    | 
|  **Plataforma de despliegue** - Docker + Local/AWS  |  Contenedores para microservicios, desarrollo local inicial y despliegue nube AWS   | 
|  **Bases de datos**  - Aurora PostgreSQL Serverless  y  PostgreSQL | Aurora PostgreSQL Serverless  elásticas y alto rendimiento para COPY→staging + UPSERT; minimiza locks y favorece latencia, escalabilidad y disponibilidad. • PostgreSQL (local) — paridad en Docker para probar sin cambiar código; reduce riesgo y acelera iteración (mantenibilidad)  | 
| **Herramientas de análisis** - Apache JMeter - CloudWatch Metrics/Logs + Dashboards - AWS X-Ray + OpenTelemetry | • Apache JMeter — gates de performance (p95/p99, throughput) en CI; asegura rendimiento y confiabilidad. • CloudWatch Metrics/Logs + Dashboards — monitoreo nativo y alarmas; eleva observabilidad y tiempos de reacción. • AWS X-Ray + OpenTelemetry — trazas end-to-end (API→StepFn→Lambdas→DB); facilita diagnóstico (observabilidad).    | 
| **Librerías**  - Pydantic - SQLAlchemy - psycopg/asyncpg  - React Hook Form + Zod — formularios/validación en UI - TanStack Query|  • Pydantic v2 — validación clara/rápid: protege calidad de datos. • SQLAlchemy: favorece mantenibilidad. • psycopg/asyncpg_ COPY eficiente y buen manejo de conexiones; reduce latencia de ingesta. • React Hook Form + Zod — formularios/validación en UI: cuida calidad de datos. • TanStack Query: caché y sincronización del server state; mejora latencia percibida y resiliencia en UI.   | 
| **Frameworks de desarrollo** - React, FastAPI  | FastAPI: acelera entrega y baja latencia. • React: web ligera y DX veloz; mejora latencia de UI y mantenibilidad.    | 



---

# Distribución de actividades por integrante<br/>

| Integrante | Tareas a realizar | Esfuerzo Estimado |
| --- | --- | --- |
| E1 – Backend/API (Python–FastAPI)  | Import API: POST /imports (pre-signed POST/PUT), GET /imports/{id}/status, persistencia mínima (imports), validación básica (Pydantic), idempotencia por sha256_file, OpenAPI, auth Cognito (flujo mínimo). Validator Lambda (básico): parse por chunks, normalización ligera, ruteo a products_stg y errors/*.csv. Pruebas unitarias mínimas.  |  9 horas |
| E2 – Backend/DB (SQL/UPSERT & perf)  | Esquema y migraciones: products, products_stg, índices/unique_key. Upserter Lambda: COPY → staging y UPSERT paginado (5K–10K) con hash_key por fila. Ajuste de plan/índices y smoke test con dataset. | 8 horas  |
| E3 – DevOps/Cloud (IaC, orquestación, seguridad)  | IaC mínima: S3 (raw/processed/errors), API Gateway + Lambda (Import API), Step Functions (Map) con Validate/Upsert y Retry+DLQ, Aurora Serverless v2 (ACUs base), IAM/KMS, wiring de variables/roles. Conectividad Lambda↔Aurora y prueba de ejecución de punta a punta. |  8 horas |
| E4 – QA/Observabilidad/Performance  | Observabilidad: dashboard CloudWatch ( rows_processed, rows_error, duration_per_state, aurora_cpu, throttles, dlq_depth ) y alarmas clave. JMeter: plan (presign → multipart → status), 1 corrida 250K y reporte con p95/p99/throughput + conclusiones. Verificación de DLQ=0 e idempotencia (replay controlado).| 5 horas  |

