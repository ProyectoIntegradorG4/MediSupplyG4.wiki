# Semana 7 - Prototipo Final y Experimentación

## **1. Versión final del prototipo**

[Prototipo](https://www.figma.com/design/XyYELf0pRZBwut9XyN2GDQ/Dise%C3%B1o-Base?node-id=125-10605&t=BWT7FJZxbHdbFIgC-1)

### **1.1. Versión web que incluye navegación a la funcionalidad definida y condiciones de usabilidad**

#### **Funcionalidades Completadas**
- **Login**: Login básico a la Web.
- **Sistema de métricas y reportes**: Se añade la vista de gráficas y generación de reportes para descargar.
- **Generación de rutas de entrega**: Consulta de módulo de entregas y generación de rutas de entrega.
- **Gestión de Vendedores**: Consulta de reportes e informes de los vendedores.
- **Gestión de Inventario**: Consulta y localización de productos en bodegas.
- **Gestión de Vendedores**: Registro de vendedores y creación de planes de venta.

#### **Condiciones de Usabilidad Implementadas**
- **Accesibilidad (WCAG 2.1 AA)**: Contraste Dark / Light
- **Localización]**: No aplica para el experimento.
- **Internacionalización]**: No aplica para el experimento.

### **1.2. Versión móvil que incluye navegación sobre la funcionalidad definida y condiciones de usabilidad**

[Prototipo](https://www.figma.com/design/XyYELf0pRZBwut9XyN2GDQ/Dise%C3%B1o-Base?node-id=0-1&t=BWT7FJZxbHdbFIgC-1)

#### **Funcionalidades Completadas**
- **Gestión de clientes**: Consulta de clientes por parte de los vendedores
- **Gestión de Rutas y visitas**: Consulta de ruta de visita por fecha
- **Registro de visitas**: Registro de la visita de un cliente
- **Gestión de videos**: Procesamiento de video y generación de recomendación
- **Creación de pedidos**: Creación de un pedido en línea con consulta de inventario en tiempo real
- **Registro de cliente**: Registro de cliente institucional
- **Creción de pedidos**: Creación de pedidos por parte de clientes institucionales
- **Gestión de pedidos**: Consulta de los estados de los pedidos
- **Gestión de entregas**: Consulta de las entregas programadas


#### **Condiciones de Usabilidad Implementadas**
- **Accesibilidad (WCAG 2.1 AA)**: Contraste Dark / Light
- **Localización]**: No aplica para el experimento.
- **Internacionalización]**: No aplica para el experimento.

## **2. Resultados finales de experimentación (20 puntos)**

### **2.1. Evidencias de la experimentación (10 puntos)**

[Video demo experimento carga masiva](https://voicethread.com/myvoice/thread/31669970)

#### **Experimento 1:  Validación de Carga Masiva de Productos Médicos**

- **Estado**: Finalizado

- **Repositorios:**
[BackEnd](https://github.com/ProyectoIntegradorG4/backend)

- **Colección de postman para probar el experimento:** [Colección Postman](https://app.getpostman.com/join-team?invite_code=2728f21e13b34202b10d82f8f13f453896e881a0a658f1a775566e450ff05109&target_code=7504702449a1c4cf0765f9edeb4ef59f)

- **Resultados Finales**: [Descripción de resultados finales]

- **Evidencias**: Proceso 50 K registros en Local con Docker

| Microservico | Tiempo | Imagen de evidencia                                               | 
|--------------|--------|-------------------------------------------------------------------|
| De carga     | 9.53 s|<img width="1065" height="653" alt="250 K Registros - carga" src="https://github.com/user-attachments/assets/7a94514b-0fe5-4680-8b37-5497b7b7733f" />|
| De validación| 14.88 s|<img width="1068" height="665" alt="50 K  validacion" src="https://github.com/user-attachments/assets/2aed86e5-197f-43da-bad7-445b8144961b" />|
| De insercción| 7.95 s|<img width="1065" height="548" alt="50 k inser" src="https://github.com/user-attachments/assets/821ce410-5cc9-46f5-8887-f9162db450f1" />|


#### **Experimento 2: [Nombre del experimento]**
- **Resultados Finales**: [Descripción de resultados finales]
- **Evidencias**: [Lista de evidencias]


### **2.2. Análisis de resultados indicando si se cumplieron o no las hipótesis de diseño (10 puntos)**

## **Informe del Experimento 1 : Carga Masiva de Productos Médicos – MediSupply**

### **Resultados con carga en local de 50 K - implementada en Docker** 

**Hipótesis de diseño:**  

Si implementamos un pipeline basado en microservicios Python, con orquestación serverless (Lambdas) y paridad local con Docker, y conectividad a Aurora PostgreSQL para staging y consolidación, entonces podremos procesar cargas masivas de productos médicos (≥ 50,000 filas) cumpliendo los objetivos de disponibilidad, latencia, escalabilidad y trazabilidad, con errores ≤ 0.1% y DLQ=0.  

**Tácticas Aplicadas**

- Uso de funciones safe_float y safe_int para normalización de datos.

- Validación de campos críticos: sku, name, category, import_id, unit_price, expiration_date, cold_chain_required.

- Captura de errores en tabla products_stg_errors para filas inválidas sin detener el flujo.

- Idempotencia mediante import_id para evitar inserciones duplicadas.

- Procesamiento parcial: solo los registros validados se insertan en la tabla final products y se marcan como processed en products_stg.


**Cumplimiento:**  

- La hipótesis se cumple parcialmente para el volumen de prueba de 50,000 registros.  
- El sistema ingirió, validó e insertó correctamente los registros con tiempos aceptables:  
  - **Carga en microservicio de ingesta:** 50,000 filas en 9.53 s → ~5,250 filas/s  
  - **Validación:** 50,000 filas en 14.88 s → ~3,360 filas/s  
  - **Inserción en tabla final:** 33,268 registros en 7.95 s → ~4,180 filas/s  
- Se mantiene la idempotencia y la trazabilidad por `import_id` y `SHA256`.


**Resultados del Experimento**

| Microservicio | Registros procesados | Tiempo (s) | Observaciones |
|---------------|-------------------|------------|---------------|
| Cargue        | 50,000            | 9.53       | CSV cargado correctamente, validación preliminar de campos completada |
| Validator     | 50,000            | 14.88      | 33,268 válidos, 16,732 inválidos. Errores registrados en tabla `products_stg_errors` |
| Inserción     | 33,268            | 7.95       | Inserción en tabla `products` exitosa. Registros validados marcados como procesados en `products_stg` |

**Gráfica de Distribución de Productos Validados vs Inválidos:**

Productos Validados: ██████████████████████████████ 33,268

Productos Inválidos: ██████████████ 16,732


**Análisis de Resultados**

- Tiempos de procesamiento: Todos los microservicios superan la meta mínima de 12,500 filas/min (~208 filas/s) para volúmenes de prueba de 50k, con latencia baja por fila.

- Errores: ~33% de registros inválidos principalmente por requerimiento de cadena de frío y fechas de expiración; correctamente aislados y trazados.

- Escalabilidad: Con 50k registros, el sistema muestra capacidad de paralelismo y manejo de carga; proyectable a 250k registros con ajuste de concurrencia y lotes en Aurora.

- Disponibilidad: Servicio estable sin interrupciones durante las pruebas.

- Trazabilidad: Cada fila tiene import_id único; errores y resultados validados pueden ser auditados.


### Explicación de arquitectura

1. API Gateway está en la subred pública, expone los endpoints /upload-csv, /validate y /upsert.

2. Cada Lambda está en la subred privada, conectada a Aurora PostgreSQL para procesar la información de products_stg y products.

3. NAT Gateway permite que las Lambdas privadas salgan a internet si necesitan descargar dependencias externas o conectarse a servicios AWS.

4. CloudWatch Logs recibe los logs de las tres Lambdas para trazabilidad y métricas de observabilidad.

5. Aurora PostgreSQL almacena:

   * La tabla staging (products_stg)

   * La tabla de errores (products_stg_errors)

   * La tabla final (products)


# Informe del Experimento 2: Optimización de Rendimiento del Backend - MediSupply

## Cumplimiento

**OBJETIVO CUMPLIDO**

El sistema ha sido optimizado para procesar **10 peticiones concurrentes de registro de usuarios** con un tiempo de respuesta promedio de **366.75ms**, cumpliendo ampliamente con la restricción de latencia de **< 1 segundo**. Se logró una **mejora del 87.8%** en el tiempo de respuesta comparado con la implementación inicial.

### Métricas de Cumplimiento
- **Tiempo de respuesta promedio**: 366.75ms (objetivo: <1000ms) 
- **Tasa de éxito**: 100% (10/10 peticiones exitosas) 
- **Tiempo de respuesta mínimo**: 184.69ms 
- **Tiempo de respuesta máximo**: 538.23ms 
- **Throughput**: 1.5 req/s con validaciones completas 

## Hipótesis de Diseño

### Hipótesis Principal
*"La implementación de un sistema de cache distribuido con Redis, pool de conexiones optimizado, y procesamiento asíncrono de validaciones paralelas reducirá significativamente la latencia del servicio de registro de usuarios bajo carga concurrente."*

### Impacto del Diseño

#### 1. **Cache Distribuido con Redis**
- **Impacto esperado**: Reducir llamadas repetidas al NIT Validation Service
- **Resultado**: Cache hit rate del 70%+ en validaciones de NIT
- **Beneficio**: Reducción de 200-400ms en validaciones repetidas

#### 2. **Pool de Conexiones Optimizado**
- **Impacto esperado**: Eliminar cuellos de botella en acceso a base de datos
- **Resultado**: Manejo eficiente de 20 conexiones concurrentes + 40 overflow
- **Beneficio**: Eliminación de timeouts de conexión bajo carga

#### 3. **Procesamiento Asíncrono y Validaciones Paralelas**
- **Impacto esperado**: Reducir tiempo total de validación ejecutando NIT y email en paralelo
- **Resultado**: Validaciones simultáneas vs. secuenciales
- **Beneficio**: Reducción de 40-60% en tiempo de validación

#### 4. **Auditoría No Bloqueante**
- **Impacto esperado**: Eliminar latencia del logging de auditoría
- **Resultado**: Fire-and-forget async logging
- **Beneficio**: Eliminación completa de latencia de auditoría

## Resultado

**🎯 ESTADO: EXITOSO - OBJETIVO LOGRADO**

### Arquitectura Optimizada Implementada

```mermaid
graph TB
    Client[Cliente Frontend] --> LB[API Gateway<br/>Nginx]
    
    LB --> US[User Service<br/>Optimizado]
    LB --> NS[NIT Validation<br/>Service]
    LB --> AS[Audit Service<br/>Optimizado]
    
    subgraph "Capa de Cache"
        RC[Redis Cache<br/>256MB LRU]
    end
    
    subgraph "Base de Datos Optimizada"
        PG[(PostgreSQL 16<br/>Pool: 20+40 overflow<br/>shared_buffers: 256MB)]
    end
    
    subgraph "User Service Optimizations"
        UP[Pool HTTP<br/>reutilizable]
        UV[Validaciones<br/>Paralelas]
        UH[Hashing Async<br/>bcrypt rounds=10]
        UA[Auditoría<br/>Fire-and-forget]
    end
    
    US --> UP
    US --> UV
    US --> UH
    US --> UA
    
    US -.->|Cache Hit/Miss| RC
    NS -.->|Cache NITs| RC
    
    US --> PG
    NS --> PG
    AS --> PG
    
    UV -.->|Async HTTP| NS
    UA -.->|Async HTTP| AS
    
    classDef optimized fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef cache fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef database fill:#e8f5e8,stroke:#1b5e20,stroke-width:2px
    
    class US,AS optimized
    class RC cache
    class PG database
```

### Comparación de Rendimiento

| Métrica | Antes de Optimización | Después de Optimización | Mejora |
|---------|----------------------|-------------------------|--------|
| **Tiempo Promedio** | ~3000ms | 366.75ms | **87.8% ** |
| **Tiempo Mínimo** | >1000ms | 184.69ms | **81.5% ** |
| **Tiempo Máximo** | >5000ms | 538.23ms | **89.2% ** |
| **Tasa de Éxito** | 60-80% | 100% | **25-40% ** |
| **Peticiones Concurrentes** | 5-7 | 10+ | **43-100% ** |

### Optimizaciones Implementadas

#### 1. **Base de Datos PostgreSQL**
```yaml
Configuración de Rendimiento:
- max_connections: 200
- shared_buffers: 256MB
- effective_cache_size: 1GB
- pool_size: 20 conexiones
- max_overflow: 40 conexiones
- pool_timeout: 30s
- pool_recycle: 1800s
```

#### 2. **Cache Redis**
```yaml
Configuración de Cache:
- maxmemory: 256MB
- maxmemory-policy: allkeys-lru
- TTL NITs válidos: 3600s (1 hora)
- TTL NITs inválidos: 300s (5 minutos)
- tcp-keepalive: 60s
```

#### 3. **User Service - Optimizaciones**
```python
Mejoras Implementadas:
- Cliente HTTP reutilizable con pool de conexiones
- Validaciones paralelas (NIT + email concurrentes)
- Hashing bcrypt optimizado (rounds=10)
- Auditoría asíncrona (fire-and-forget)
- Cache Redis para validaciones de NIT
- Pool de conexiones SQLAlchemy optimizado
```

#### 4. **Configuración de Contenedores**
```yaml
Recursos Optimizados:
User Service:
  - CPU limit: 1.0 cores
  - Memory limit: 512MB
  - CPU reservation: 0.5 cores
  - Memory reservation: 256MB

PostgreSQL:
  - CPU limit: 2.0 cores
  - Memory limit: 1GB
  - CPU reservation: 1.0 cores
  - Memory reservation: 512MB

Redis:
  - CPU limit: 0.5 cores
  - Memory limit: 256MB
```

### Flujo de Procesamiento Optimizado

```mermaid
sequenceDiagram
    participant C as Cliente
    participant US as User Service
    participant RC as Redis Cache
    participant NS as NIT Service
    participant PG as PostgreSQL
    participant AS as Audit Service

    C->>US: POST /register (datos usuario)
    
    Note over US: 1. Validación local contraseña (5-10ms)
    
    par Validaciones Paralelas
        US->>RC: GET nit_validation:901234567
        alt Cache Hit
            RC-->>US: {exists: true, id: 1}
        else Cache Miss
            US->>NS: GET /validate/901234567
            NS-->>US: {valid: true, id: 1}
            US->>RC: SETEX nit_validation:901234567 3600
        end
    and
        US->>PG: SELECT email duplicado
        PG-->>US: email_exists: false
    end
    
    Note over US: 2. Hash contraseña async (50-80ms)
    
    US->>PG: INSERT usuario
    PG-->>US: usuario_creado
    
    Note over US: 3. Generar JWT (1-5ms)
    
    par Respuesta + Auditoría
        US-->>C: 200 OK {userId, token}
    and
        US->>AS: POST /audit/register (async)
        Note over AS: Auditoría procesada sin bloquear respuesta
    end
```

### Parámetros Críticos para Cumplir Restricción de Latencia

#### 1. **Pool de Conexiones PostgreSQL**
```python
# Configuración crítica para <1s latencia
engine = create_engine(
    DATABASE_URL,
    pool_size=20,              # Mínimo recomendado: 15
    max_overflow=40,           # Mínimo recomendado: 30
    pool_timeout=30,           # Máximo recomendado: 30s
    pool_recycle=1800,         # Recomendado: 1800s
    pool_pre_ping=True
)
```

#### 2. **Configuración Redis Cache**
```redis
# Parámetros críticos para latencia
maxmemory 256mb              # Mínimo: 128MB
maxmemory-policy allkeys-lru # Política de evicción
tcp-keepalive 60             # Mantener conexiones vivas
timeout 300                  # Timeout cliente
```

#### 3. **Timeouts HTTP Optimizados**
```python
# Configuración cliente HTTP
httpx.AsyncClient(
    timeout=httpx.Timeout(5.0),    # Máximo: 5s
    limits=httpx.Limits(
        max_keepalive_connections=20,  # Mínimo: 15
        max_connections=50,            # Mínimo: 40
        keepalive_expiry=30           # Mínimo: 30s
    )
)
```

#### 4. **Configuración bcrypt Optimizada**
```python
# Balance seguridad vs rendimiento
bcrypt.gensalt(rounds=10)  # Máximo recomendado: 12 para <1s
```

### Validación de Resultados - JMeter

#### Configuración de Prueba JMeter
```
Thread Group:
- Usuarios: 10 usuarios concurrentes
- Ramp-up: 1 segundo
- Peticiones por usuario: 10

HTTP Request:
- URL: http://localhost:8001/register
- Método: POST
- Content-Type: application/json
```

#### Resultados JMeter 
- **Tiempo promedio**: ~400ms
- **Percentil 90**: <600ms
- **Percentil 95**: <800ms
- **Percentil 99**: <1000ms
- **Error rate**: 0%

<img width="1546" height="755" alt="image" src="https://github.com/user-attachments/assets/44ddeb2f-9cd8-44c6-a393-8b0ce99cf4f0" />



### Monitoreo y Observabilidad

#### Métricas Clave a Monitorear
```yaml
Aplicación:
- Response time p50, p90, p95, p99
- Request rate (req/s)
- Error rate (%)
- CPU y memoria por contenedor

Base de Datos:
- Conexiones activas/máximas
- Query execution time
- Cache hit ratio

Redis:
- Memory usage
- Hit/miss ratio
- Evicted keys
- Connected clients

Sistema:
- CPU utilization
- Memory usage
- Disk I/O
- Network latency
```

## Conclusiones

### Éxitos Alcanzados
1. **Cumplimiento de SLA**: Latencia <1s con 87.8% de mejora
2. **Escalabilidad**: Manejo de 10+ peticiones concurrentes
3. **Reliability**: 100% de tasa de éxito
4. **Efficiency**: Optimización de recursos y throughput

### Lecciones Aprendidas
1. **Cache Redis**: Impacto crítico en validaciones externas
2. **Async Processing**: Fundamental para operaciones no bloqueantes
3. **Database Pooling**: Clave para manejo de concurrencia
4. **Monitoreo**: Esencial para validación de optimizaciones

---

## **3. Documento de arquitectura ajustado (20 puntos)**

### **3.1. Modelos de arquitectura y diseño ajustados conforme a los resultados de experimentación**

- **Ajuste 1**: Se realiza ajuste a modelo de datos para incluir componentes de Auditoria, instituciones y cambios al elemento usuarios en el modelo de datos de la vista de información.
[Ver Modelo de Datos](http://www.plantuml.com/plantuml/svg/nJpRSjiuik_w2gnVx3ZshZEpsTfIPL9BIqnMixAaqSKxKwTEgM2oBM5C0Xe0zCI9yWdxj5ym7t2UzcrUysEd6Y0fa0HfRp9xJXvcBA9nwtit6lYBqbJgB4t8bOWX4KEgXUhzJcyX1K9_LkT2Khw1dhfZV4SbJSaDZUusKcGy7eX4IA8bvMf79N3jGANqtHKeHJUmOE-1V7rnuJJ6EqPUl7I_g2sDnS-CRyWjJHJqVXV3BUD0vk5W6KpUZaC7Dc4SzCCEY91wAtgzO_96oFTKaiYiXyD62eAWHCCxBKWCX6h9RZBSsM6OAA5A1Tgsm1l1jTtFPKAZkrQuKIIusT45JZmG_9PjCaaZzkbV76S2fK62q6md55bTZUr2W6iMqnWKWiJKiv1Nh-Xc8s53DPnB8VJhr-H3Zn12Bcle7hFDLbyc6PZM-h9D3o5ZaFRhaCgx4jWsBBSikkEW5Fcwzx6v35ogVkYU_gq4u4-Utq9xfhgdIGRdukP7Y1xPxm-G9EBd9yqujVpgszazS7skj93GFTkCyRkdxGvWPu0ziqcWyNcACjKzsU21FXsL1jWpMKIZBJmosz-tGFMJPXfiHIGIgX6BlMFo3VuZry5u5PBfvRVXOBamd6s-ztOqkgCR84VND17ISlZqvaVGGXqHgeWXyjeIMULBCwicLuB30sbX0_ptdD1KP5ptoHneudoECYc1HmzzCqPCGvwbPVFv-NG7A962Wpe_TqUBunEXjo1jluTd-VyTa3HBDDib3oUtDD92sfazS97Wzo3rKfpurbBfyD7yr_m7U9QIkKWGXg2ePIb8gfdWbNq7mwlHfFnr7Kw6uN0wBpyCngDmiWozWuTAqrWyDlvWERgUbZz7azg7o_7qkrKO3AVUAMQKgKSc64p7qwlBKL1-c8NpLVaZ7Am2TpzNuVUZWN-k0qexPviv4nqGjreC3tDyF_5Ei6GxCHHHbWBNZw5j40vNOsTFmIAOJUSv8V3VV3NmJl8MECZ7HhyA5eFLU3GvaE5DU1LEt0_JvToFfZT2fezXQHbSZiFbOVc3OBPmj_DjC0ykGuSfVa3JUpdkuhEP574MwI_bjs6u64mdoz5arSPp4tOFoPo1sZmsrsNmxTJXhE7ey2iOBwSTcnaB3OyDlWeTSipcq-z7LzFrTJWPX7DNNWUZuG5ii0hcAA-J89_SKQh1R4J2wt2o98lbV3LOhkPXNQqQ4BHSLftI7LiRGrRLfIi5SWuRfhHTDlRoMpoh8eF28I8n97PyKT6LfkloOGTzij2IyOtJnaLw8o5J6PLCUDep1H9IoX9VNwOzNqMc8v7wvg8HRiVJe5aAIjDqroT3gc79Kd2xPJ7JB2xwaGyPPpzbyF49LkAU9Yoc6kRmKmPAdpphaqiX4iZDj0LAnCOW3Lll1OkTffqK4IZbKgC-XiE0bdp1R6I6MsYPHJgJq6KMpyz3bSDHykrYEcaIpeClQRU35ksmi7oFlnabcfsgT7W2-hN0BI766eFTIf6QnX_LOI7F-atiUQZvA0ayQEdsJNvhANYS8qCSpS-F1SXajEpOgKzBxFVdv_kzXmFxv0XAFZio_Pj0UMyVylhaAEUv8rVb3QTNeybeIeOX2LRBSB8S3OB1wDC_9-G7ibgiWlbekgZhmA586MScabjPV5jbY2XUnoAbZ5UquOWhpNHcKHae4J4QKqKQmKrD5rQGRaWquXes8Ca75dzia7xD3jDuQBoZJFLBRybbOuYsT2qjoeHVVKMQtOiceJjyM-n1DUHRBxHEJJV5y3IuR6UOYQPmmk5d_ByZRYLiGuPouf3MOBOBuRaaZHobxSEw1zEHa1B46XA8j1ISHQ9TxoDTbFfPoFYlL6tRH3Edkwi-HT8lN7TNsnhNeU_utK_XW4W2rH07sajyY_osrdkGoZ3SM3n9UT1CRv7j8rI2nTuTQZPrIRJ527gMWo83p9hTQWn3bM8RFXS9d4YHG8ag3sJEWAYBEZcq1Q3GT0u31yg8kC_IVX4xpq3UikJ0rF-6zjYPhksyt63sf_0vtK6IiDXdR3GaS2kuhoakmfjHdAUXl3RSYOFwpR387Oz9Y5fqNiGo__WnxAZKD1_U8y4nsuYPK9hwpANHc1CQiPJP0L0kdFQD2R3wJg1LySVW5Z14PtGKCv7I5XVclU1UvV9PijhWfGMWr1vuoPUngRlc0mFZifK2XSCinHtmps4jjWlYM89IBVvAiF4xZzr8W7Sx9a6rj4gubQ2sbJLN9ILbPbUuAD2lBCHhrzccIWUe5PX-y4pnGUk4V4E--YFPYaogZtK2j7W3wBg83wNDwfEZ77EAK0iar57kDbcGtDcfgeK-ERB2teGL7sfaxvCZPJw0QlE9PlFfS3LOJXSa9AC9XeRe4NKuH4KCRZsYdVtbSueAmC-ppld07URPol0bbPAgBllRgjvYK95akpRLGZLiX4GXzhIgxAO4y3Gdz4P8geNVKzz9nYEsOoB8tIwFVk8HS6qDh4z1OGBc3PKfZI13Mzi_v6Ggec1zlWNbJBU43HQDWOvQOZW64cRIHPN7WWiUivpV4rmJfuNcR8nvpsAwqYov0WNAv_di94HChCeLDrAc9aVdJSNM_ICtN_J_v0xPqMQIHSONC7ySqi4rNyDwGWjDTQPEbFcVRoljJieSDbbY71FrQ00wAFZN4TH_m-FmoCUJ7UWdIjwCnXAyucUPTf1GnMvPr2Ob1ViEQ0oSlZ7Sr6HUViZrzUk9loSmJGEl8uuXA_Bkbsb0LexJZk6cbdGQRqGC6x_wYgZrp8PCxGHdD-X1DoMnW9g30dbFKUZQWQuOPsat17tN0f483Mrks3LwKYr-c8OKnGuJ1a6aC_JbQYStsoo5cCOjhTbDpZnlc39AjB44A5Er_LhQzZ-cCQJ1DYoqYEvEVige4SaIQzvuGq82L7LqyORRt-M0g9U-UxnJj8NeBaJNwsavneCS6B_oitrGq-jlyF1PCg25faatbrinKGUWLh_GMgQ2b-fs2K_oqfmFsVjS9xKvZrzVN105Q3UR_cEfDdB_hwce--IeL997pJxYWqy9zSdHGQNadgO7B9-qJZqpPRI5LZyo78w6qmNvWHWViYkbDeEOnRd_Q4w1lTwZ0NfCSs84jv6m-6vC_YwP1hB0iuTQP8m3hJ4dl5gDXkJLgzdVNhjKDMSlOctX-kGwc0_-6inFNbuy8wzUhQgmKOAA2DpHtbGXxe7740lP0OAnRpbTE5bTdHnpTDwIuxFZJ6941CTdnpifDfAcD1R7ptmEZkc7HYaMnsV74HQ6oDJ-i2S2b9iVaEvePBy3lsV5NngHQhjI7a5IdqTbDqPs-cGO3aPNmVZanLTdNxaGBDrXibMeTX2qynbgxWwOHsOfl3sxty5qTdnsF0idnsV7gyNm-Epuwlj9PTrbjc2Txx5Fbk7toqOw51HAQqmTiD5Lk5W6LpFtTEB6M3whfHiZvIx1ccf_xzmkjBQNbk5oz7OqMJfyNIqY66b8JmerTrRQqsTzSbrLqH9ISGy6d6b8HnwGY2OHkeYmHBoZ4Xz2nD9gkOFhXdBusVxb6mivvqG2LOAxpKrRe24j9ThZP3udkDuE8MrASKse2lHqW1HuMokHi8Xfwz1Cbk5RvpJL0IjboWjcZS4wA-EKaeClMeHWlHCIephw8noWNrQ17nSxz9NM5BEVr5LNBoukdZMO_FxWEwsjZpKCdFg1Gfki4Vc5YEs0nopNGHMjuYWIlyfe4vO6D-GHZI7fuxx176AM-mMVezxpBTBSQY-Myz7ahJj0IPHr9D9T0bQ_DWbkxNi-K6dWlN9Vk9NjirhrKzDJZQ7EpvVBSP-yC8ccVDkkes0bgZ3v1ndhawCN_OcHgTpGEw3xlOS0fiUB75aTkQBh44k3GhJpu-dRJ_zOu75QTxRe7j0UWhNtAjlj4jPYyWlOtyBg5sDrS8QaxmLVczHRSX2ahrw-V5O_dkdq2QmvB-OhnCZ901sV7SUOXc4t6Ok5F3uxPkbEICIqhDfsUthRif93ohq4k7ZcpvFNxLIU9M_H5VROA7SeH2BI6qRHYm2PeTX76RMhJk4TYweY7u7KPGHU2Fr__NUhlsBF6H43lFnJPShed9esYMZYnFQ5DlowvZmmI7UY426aGWenyuhl_ucnjeFCgMPyWvRJ_jMqd3IE1mNgJ325YFGOs6O-gDFCpZDDGukBDZihCqqxP08Z4ZIZijF5tR8eIxfChJK_fGjB6uPdAoHTCuv9GulkUjijuwMFre38TJhkfJHRvLp6lLr7cLJMCSvrEdNi5gsvZ4fJFAvP6zExlaiF_FPdFx_PXObrodXclDiclpcvYRMfIv3CuC5lzp_NqMomm3LJJDE1I46YNliDLEcz6R63PvuGyZmUDnajQgSwwA9y4yTdnneYpYAaeO9DbliqXhmtalBtj2D6-WBEQBAnJpDOA9UP_H2thCLVm8ojpkAA2_ddgi_7DpM85rM8Rlufd6ErJWMMpSJ8iaY7YgfECPoJL1NgDCPp5Qn_kcpuMsfjZa1R1jf9WPc-afo-FJ-cZf-aRirT4iFn9ucmchIfH8775YJ7aScEUrNoWY97597M6IaoQKrW5MqXpXAOmBjyVjJxLTti-515oULq7f9PC0-A3zFLV32QlAtxJwRcoKgYSPfCYTtQb5LM7AQYDWfesbbywGYvCtGDapXAXv2NMgI4yJPgKy7PucZOVV0ilS6I-1fXY-Rg23KVo8B45BcgpfcfaMLVosEyPkfvxB69RtSHpLHBu_dv24--QXbS5hzRk_XQknklmHqsNMiuBBebBx13hyaMXPf1cbow0MqhUK_ArPYKm9Wf_SgqlFP11xSQvCbEA9OBL1s-6T0PHkHqfxP2Tx3YSw9oeFymfxLf3sS1dyCgLP6Xzr3isKNm6Lwuebvg-C2ny3J_t87ScHHO4ie49zwhFWr1dmED_N5HFavNikK0n4tjKeiqOft4EYy_XdXTS8m7wyw8VhntUz_U4zLYHClzoelm0zIGQehPhlh4UDhYW9sq-DUkgitZxIhJvo5tmLvvsDtMpI5dtd4dnOCDtsgr6bVJOJYUBZ3-7eTOiH-GmNVpHdxTqDjSgLJat40Oqu6iiaxjPrznne1gceYD-3AkYl9HkdcgcfzhbhSM8AtyvbHSj43aIRaYxTAQailFUbXY4drvngtfmrVAE5gcTCworwN7sl30M4etmDUPJDniGaLdQRfHwvjC_PIPX7SZajw9NPPGQJEOaP3jISJ7XAdDPkLqAD5SQtOMK6kfBBsjt5rXTTyrfjhKbt6Rj4DrPeib4nW1rABEZQIys48H7iJCHXKfvTGaETJniwxWfdvqiJRdPEu1HuqQPJuvTvtzoUJIGQSAHymX6-R9nb5gJNK9uqbrY9IX-IkSTDfnl0AQhgCitIKcEhsSJiTXCFaDU2admRh0NwtPfSIZnyU2OyO-fl6Nggd3G9-fgIp5O_SykHdu6nYPrqnuSr7tU7LrVJYDRMUU_70Qpo8m08ZkMhZd7Kk5SlFz7kRX4849vINWiIl_JSbT8Es0cxfogStUZ9BcuJWOZAQJS472oN8U5gddmjPrt2PfARdiaoDR6KKce-LHrm1EnIIwW4LHwr6lzGgAQzhxvCXSF1Boq_zGdATIatb8okVYsu2e9srmtRdSD63T71yEMIJiZdg7_7aniNFqNoQeZthvUZuAttYCHqds04Uz-feQcx7AvGZfDuSaJpsu0MPzvJMC6RSD2n6gnnXjK2sb2XqzMdRG1bxTX-DFzUgr4GtdoTPZcByhsp4tbLoxP-uecG-j6whMNZYgpnAx-7daNEgSJ9U5u0n3eqeMzbSm_surMeQ3vQT_JaQ3iYYZnuK6eiMEYDiMqUcTdiwebf_-nKzF-oGqQH3od0pjgSsrBJTaWlTEJx_DL746a8FRvlA92blTR2VeENUOQ08AZzzGE7kdfy5YZfs3nVpyukAFv6G1cypOXsVaUVxrJ-GaAENiMGzuJ70hrGtbN5VTGL04N6GkXCQT38VUjIF6cTAcVDy-DK8ZkzWUS1BHz8QPIwo5XY0FUEF5NdWnWtJjX5oz2HhBJk1MstKtj5ED2YQg7afs3zpSv7rE3jZmRcOfwNkQUxcao7VsOYWBWzsTgFhA_qHEp7iZiK667SITih4JYUzBu5OgLUZLJRYdkS_9SZdsBdoHLwsJmy4PLMSznkyTrgAP5kcdNn3pXerKWURwHhuY9sEQa_JL2zLOzutGMgHM6Eeo-GWRJNUQfKnf5f6nYEwm-Ao5gxGK2M8RIxlj4mwCzinZBRche8XY-1p4fryuK4COO_2RcocauMjo4gg89WM5MpdBqNWUZY8BaSa82-kUcxZHku43rKi-Ekj9B60pLpRTvsWmANnceHXcrP_0LXqKiTgqkkm5tL0oerg3vEGvmVCn85SqsZ8ERN9Go76DftgHu6QjW01rjgel_GKv6LP2ntOHgDk8wWvC17ymCQYFmDQ0cS82gqRyoYbBq908mtVlgH6Bn65k-_xFpQTVRJ2cFBA0zqbmBXv11-9hrhEw_hUp1NbUOvz_JmEPuz_yZQ8oR8R6Sb-I4rEnMRnu5Bv3ehVg_bhLOWtffiGaK2n6rMEEkywNMocopTQxzYgfyxC_pAWalK8upr23OVvOvoz0HOxvw5H3BoykqeecAgpvO3enBphavdnCXgFWxJouAgei4jXWfvnGXjzw-s_8wUa0duZXEO-VvyzhcOTpOY3ccQtJK_BDlhS_FGqJC3VZJa_tfwV38e5Xjhq_FPq8NI1XRuSEQuzCvGCrpnRtDGKv70xth_01htxvZDJhu7sMlFe3VdnjnYYEgVUvbp4rbz_TRkP1fzVN86DmErRlok-lyQUdjttBwNMGKicIH5IdTjxTs8VsbsMqrTNuYOEu0UdUaMcKSNS8V4lfzO1HxdQkb3tjhLaq9ZBlQHvHUhsKR5DTk9jWtrVbq9qJ7ujwFHUA7ZeZFQ_igqCiCenz8EYBVVYEHlRQ992CYpso3oYqIJ6L-zx-ulU_Vx4VW1H4jBMV5krf5cs5Qe2yG90Lxu38kHaT8OOFZnmMYANVUtkl54KLOvrFl-85xFs7gEpm4G7pUs1xyqfK6v3MoSSzbcSJBSYOtKCT0bUoh76zhGlVsqibA5lcrJUpYPjFloYSfxVFoyptaq-_OdKnFiW6iWw4jn5AYDYMOTP0yWhxFJ8_ZK6AFxoXYQeFL5IPxz_WGJDvC2KK7fZzGYJ2daRNMaqnUuuiBBarEhGgKhqzLiKlN-y7Wl-OSItmp9x6TYsHIC1w0NlKQLP9zNf_0HvdQVA_)


- **Ajuste 2**: Se realiza ajuste a modelo de datos para incluir componentes de Auditoria, instituciones y cambios al elemento usuarios en el modelo de estructura datos de la vista de información.

[Ver Modelo De Estructuras De Datos](http://www.plantuml.com/plantuml/svg/bLZRSjiu4dtNL_Jg9N55Mibnl3NBSgL6bfMDTdrHT9bKTih5Wi2sX349S01GjYFxg-OJziUs090KAD7CZ1zS8jdTE7swqTt0pqeJgRCaXYiHOIn6IikCwamITK6qKAs_wJKc2EH1TOKaV8KjTSzuIYH9O4de_KgAZ4T34Gi9MXAkKYAHQqyg8OzNg1HPuOnzHpZfzxsFKShW-DH_ezOa4W-Ch-2En0fRhJSm5FoEhJ99AFlV7nmY16hMGmL61QX8Ki6HQrIUdV8jR5i00ETxO2_PQgrd6Z4-ZpDq8a96ADtd2oBlom-V1DVkzNbCw7thnLid9VIUhF2LLGOne_XN5YXV-sjmeR79ZMyOn-BXO8aR5x1w3rgQwHZpi1jElT2RHnV-Lk5UUueHKp0aT8qmooMndQFQaTsUeL9CS2lOXhCpQdvy_9WBchzVCuKoL4uksDed5htSGhVx4NxzzzSvpCKzSdW7LwX9H3IvtUdEvvS1V82ra4Ivro_s_pwCYHHHHdKJZDI91DlyXmSYruOBr8J52jx1J0jwlu_Zf0y9uvaMZL1kJ4HcccXiGcFZ5YeZ5cpTmmxFC9DcLu6r0kzW8iLAebBxW8ujCKrWndo3N0lvr8I55K8LRe9jB2ZHJF02rc13M4oMCJfwu1rCKQ7SOBGFxFJF43KLMJD7qWY48jKiOTyjac0R4OqlmVQxu5Z0kd42686rQC8tcW_s8Rsl9j6Bb-k3oHX66qVuwvc-K2Ydk69AIujbC1aRt2HbNJJALUpEtlmfnG1ioakhYjB3DSNVCrGwW2qNoL9YfZ8YcUXO1Km8Ypl0cNxnL6uoJKM20QYCKbJg-OwmsFi-e9OciDhmRDJX6OHULnQUimIL9aaQm7Xs0p_zetyCY_dGjvD5J8yl0bWinXUm-T0Kny5aRBtro3ix-qq9tbLqZGcf4cEv2g1T8QNjBIt_EYkYOANjq-8R9JalxHfYV3czOwRzll_-jDl_P_Vum_puDEYV1E-F_rknQJXYaV4bOr5tyw5TbrmJeVHAukpB9SpDtb4rgJNcIZETKIOuge4Ib968A4EZAOTBelOs1cSwWF7r72RJyTLW-Wt-C_hc0NEyXMndDO1V1jFXvy7qxVlJqoEulfd3zUBoqjD92LCxgUD-lrRg3kcQv56J8e3v-6eqcm-k9d0n-ZHONCvXk9XEHzVpiFoo5uID2E3yvkPoDBWkTURJnQWfmQu8umLthr6IPuaAW4Km6qt7WyiEE28gldU02YbHX1WZrL9mHaMLdCNr-CjYr86KAFKWP1IkYLhlsJ3PCxwUTq2AkFnqsZygNNgJu_63GE8t7QWok2Em0uwTWfpRWyRbV2kSwa24YagM6iiTI2LIiqSeqRWIaf6G-KKvnOX5XO4IMjG1a-oHw80MciGTe1A9nYWa-dQ_FHYL00eiLZbRCahC-lP9cPuGHaobWhDbZ5KFDeYHcU4S12eYjX8xNwZWcb0j6ikCsMu_IWDRNOGAAmwx1-Ul_HvgbeeEH6Rc2Tsh3fHRlzRrC14RbZ1hFRVgKs4CUY8c45opY4JrTXKgkzV3F1Q7WT5c9hAfrm5yJ9b45HBzIeHi9GfZiSgXQRACYSaebno-NUSpuHebC_4umFTAhqOIsTcnWNk9AakGXvOo5RXKt_TAapWNs75KHCido2OJYL5gzIUoZb2TcVnrJmdZB16tUnDeAiKTYqq6-eYoMBE4XCPLIGg0Av9lYrJY7Khab14VdHjCrapPeQbmzBlWf0CoqwISMI9Zac6IYj1Q_a636FC87sixn4IoXCYdKk3iZ9cV-tESrqR2z1wV0bXgYVYMCtrqUrWiAp8iEgehEaqoBcmD4jx-yOLUZUTHKmxEa4YwRgPW1rjPwG1MZByrErvja6eXt-OzuVdPBw17jUouJX50njdl6URO3zj7hQvjqRNaLwFau9IY1vtxTKtNiND22LDraIdBYnFp4tzNI7p5QlqipUyAQ5aj6aCrGNadP48unH_4AmVg-b1eTrAnQj6Rwf5wgULs_PByLWBUxqL7yFNpQ3eww55m1iVzsa8QUfEWirc-oElhKLqzpqjrwK9PkGi4kpVm4Qvllhuzggi9inEu4DHKq-OpII5qdj5xr9PaTT9TsgSgqOavpsTf6Zzrern9TSrkkQsLOGbPOPE0n5J8HXFckYXBVOdwN2byg1mVr4ctk9_OwpAz4dwFyOrW55Ll-uH4llIsYU1w_TBpyFIS8xsyBgZUDf-Gdch5JADGFR8XcaXL4SZzxMtrKuelJIlcVlUA9jbpPzPU4mUVM8pch5X4qCn31qVASUvk09EBJs1x6JmmlORayDwakD4OMxy2-8hB2OZYeEm9cbCj39p3kTZnQV_n-BHVEQXQvzt2X4SmUgGOWztYsc-Cvyxt08Qcdw9I687Ntw8iIVqJ-1kOOanSFGFaMg8PI8jhgPP_jsIF-hk300JG_eN4p52hxCaGyXicrMxvbq5Mhz8vZEgN32Kp5uevJOQzTcllviQgUbEdKJHpa09xN-DcITLkLUzOhDPX_JFAYzJ1jLKeNxDLSwrWJTIV2Qj-Nu_dW8_c1CqfjbyrLQLjQCkf0euFZZY9LCYetJeunzSHS2bM2gItI4b3wnN4XmYA9lbtSuoQZZwDfgFhuMW6bVvcFhPRdgAninj3ZPr_8KVf6CqICnxbdFgG3xK-sx6DKH83uIH-Kio0twkaLk-WCXdr6xaYtDus6JDaXUrMkNjVrngw3GtQRl9MwsVaKPR4_mS0 )

## **4. Versión inicial del plan de trabajo Proyecto Final 2 (20 puntos)**

### **4.1. Versión inicial del plan de trabajo para los sprints 1, 2 y 3 de Proyecto Final 2 (10 puntos)**

# Planificación de Sprints – Proyecto MediSupply

# Resumen de Planificación de Sprints – Proyecto MediSupply

El proyecto MediSupply se ha planificado en **3 sprints**, considerando:

- **Equipo de 4 personas** con **48 horas semanales por persona**.
- **Capacidad total por sprint**:
  - Sprint 1: 2 semanas → 96 horas
  - Sprint 2: 2 semanas → 96 horas
  - Sprint 3: 3 semanas → 144 horas
- **Total de HU:** 112 puntos de historia
- **Criterios de priorización:** funcionalidad crítica primero, luego cumplimiento de requisitos de calidad según documento.
- **Dependencias:** Cada HU respeta el orden de precondiciones entre historias para garantizar que la funcionalidad esté disponible de forma incremental.

## Sprint 1 (2 semanas – 96 h capacidad total del equipo)

| HU         | Nombre | Descripción | PHU | Horas | Prioridad | Dependencias |
|------------|--------|-------------|-----|-------|-----------|--------------|
| HU-MOV-001 | Ingreso App Móvil | Como Usuario de la app móvil, quiero loguearme para acceder a la información | 5 | 15 | Alta | Ninguna |
| HU-WEB-013 | Login App Web | Como Usuario de la app Web quiero loguearme | 5 | 15 | Alta | Ninguna |
| HU-MOV-007 | Registro Cliente | Como Cliente Institucional quiero registrarme en la app móvil | 8 | 24 | Alta | HU-MOV-001 |
| HU-WEB-001 | Registro Proveedores | Como Administrador de Compras quiero registrar proveedores | 5 | 15 | Media | HU-WEB-013 |
| HU-WEB-003 | Carga Producto Individual | Como Administrador de Compras quiero cargar productos individualmente | 5 | 15 | Alta | HU-WEB-001|
| HU-WEB-004 | Carga de productos masivos | Como Administrador de comparas quiero cargar producto médicos de manera masiva | 8 | 24| Alta| HU-WEB-003|
| HU-WEB-006 | Registro Vendedores | Como Administrador de Ventas quiero registrar vendedores | 3 | 12 | Alta | HU-WEB-013 |

**Total horas Sprint 1:** 120 h

**Nota**: este sprint muestra más de la capacidad del equipo, pero algunas HU ya se adelantaron en los experimentos, solo sería reinarlas. 

---

## Sprint 2 (2 semanas – 96 h capacidad total del equipo)

| HU         | Nombre | Descripción | PHU | Horas | Prioridad | Dependencias |
|------------|--------|-------------|-----|-------|-----------|--------------|
| HU-MOV-002 | Consulta Clientes | Como Gerente de Cuenta quiero consultar clientes asignados | 5 | 15 | Media | HU-MOV-001, HU-MOV-007 |
| HU-MOV-004 | Registro Visita Cliente | Como Gerente de Cuenta quiero registrar visitas | 3 | 9 | Media | HU-MOV-002 |
| HU-MOV-005 | Creación Pedidos en Línea | Como Gerente de Cuenta quiero crear pedidos en línea | 5 | 15 | Media | HU-MOV-004 |
| HU-MOV-008 | Creación de Pedido | Como Cliente Institucional quiero crear pedidos | 5 | 15 | Media | HU-MOV-007 |
| HU-WEB-011 | Consulta Productos en Bodegas | Como Supervisor de Inventario quiero consultar productos en bodegas | 5 | 15 | Alta | HU-WEB-003 |
| HU-WEB-004 | Carga Productos Masiva | Como Administrador de Compras quiero cargar productos masivamente | 8 | 24 | Alta | HU-WEB-003 |
| HU-WEB-008 | Creación Planes de Venta | Como Administrador de Ventas quiero crear planes de venta | 5 | 7 | Baja | HU-WEB-006 |

**Total horas Sprint 2:** 96 h

---

## Sprint 3 (3 semanas – 144 h capacidad total del equipo)

| HU         | Nombre | Descripción | PHU | Horas | Prioridad | Dependencias |
|------------|--------|-------------|-----|-------|-----------|--------------|
| HU-WEB-012 | Generación Rutas Entrega | Como Supervisor de Logística quiero generar rutas óptimas | 8 | 24 | Media | HU-MOV-005, HU-WEB-011 |
| HU-MOV-003 | Consulta Ruta Visitas | Como Gerente de Cuenta quiero consultar ruta de visitas por fecha | 8 | 24 | Baja | HU-MOV-002, HU-WEB-012 |
| HU-MOV-006 | Cargar Evidencia Foto/Video | Como Gerente de Cuenta quiero cargar evidencia y comentario | 8 | 24 | Baja | HU-MOV-004 |
| HU-MOV-009 | Consulta Estado Pedidos | Como Cliente Institucional quiero consultar estado de pedidos | 3 | 9 | Baja | HU-MOV-008 |
| HU-MOV-010 | Consulta Entregas Programadas | Como Cliente Institucional quiero consultar entregas | 3 | 9 | Baja | HU-MOV-008 |
| HU-WEB-010 | Consulta Reportes Vendedores | Como Supervisor de Ventas quiero consultar reportes | 5 | 15 | Baja | HU-WEB-008 |
| HU-WEB-014 | Sistema Autenticación | Como Administrador quiero un sistema de autenticación | 5 | 15 | Alta | HU-WEB-013 |
| HU-WEB-015 | Sistema Autorización | Como Administrador quiero un sistema de autorización | 5 | 15 | Alta | HU-WEB-014 |
| HU-WEB-002 | Listado Proveedores | Como Administrador de Compras quiero consultar proveedores | 3 | 9 | Baja | HU-WEB-001 |
| HU-WEB-005 | Lista de Productos | Como Administrador de Compras quiero consultar listado de productos | 3 | 9 | Baja | HU-WEB-003 |
| HU-WEB-007 | Listar Vendedores | Como Administrador de Ventas quiero consultar vendedores | 3 | 9 | Baja | HU-WEB-006 |

**Total horas Sprint 3:** 144 h

**Notas generales:**

- Las dependencias entre HU se respetan estrictamente para asegurar que cada funcionalidad requerida por el proyecto esté disponible de manera incremental.
- Se priorizó la funcionalidad crítica y cumplimiento de los requisitos de calidad, asegurando que las funcionalidades esenciales estén implementadas en los primeros sprints.
- Cada sprint maximiza la capacidad del equipo, respetando las horas disponibles por persona y por sprint.
- **Compromiso de entrega:** 112 PUH en total, respetando capacidad de desarrollo real; cualquier tiempo adicional disponible se podrá usar para abordar más historias si se considera viable.

### **4.2. Versión inicial del detalle de historias de usuario refinadas para el Sprint 1 del Proyecto II (10 puntos)**


# Sprint 1 – Detalle de Historias de Usuario (Versión inicial)

**Duración:** 2 semanas  
**Capacidad del equipo:** 96 h  
**Objetivo:** Funcionalidad básica de acceso, registro de usuarios y carga inicial de datos críticos.

---

## HU-MOV-001 – Ingreso App Móvil
**Como:** Usuario de la app móvil  
**Quiero:** Loguearme  
**Para:** Tener acceso a la información  

**Detalles:**
- PHU: 5  
- Horas: 15  
- Prioridad: Alta  
- Dependencias: Ninguna  
- **Criterios de Aceptación:**  
  1. Usuario puede ingresar con credenciales válidas.  
  2. Mensaje de error para credenciales incorrectas.  
  3. Acceso al dashboard tras login.  
  4. Tiempo de respuesta < 3s.  
  5. Soporta hasta 100 usuarios concurrentes.

---

## HU-WEB-013 – Login App Web
**Como:** Usuario de la app web  
**Quiero:** Loguearme  
**Para:** Acceder a funcionalidades administrativas  

**Detalles:**
- PHU: 5  
- Horas: 15  
- Prioridad: Alta  
- Dependencias: Ninguna  
- **Criterios de Aceptación:**  
  1. Validación de usuario y contraseña.  
  2. Mensaje de error para credenciales inválidas.  
  3. Acceso a página principal.  
  4. Control de acceso por roles.

---

## HU-MOV-007 – Registro Cliente
**Como:** Cliente institucional  
**Quiero:** Registrarme en la app móvil  
**Para:** Acceder a servicios de autogestión y pedidos  

**Detalles:**
- PHU: 8  
- Horas: 24  
- Prioridad: Alta  
- Dependencias: HU-MOV-001  
- **Criterios de Aceptación:**  
  1. Registro de nombre, NIT, dirección y contacto.  
  2. Validación automática de NIT.  
  3. Confirmación de registro exitoso.  
  4. Información disponible para futuras consultas.

---

## HU-WEB-001 – Registro Proveedores
**Como:** Administrador de Compras  
**Quiero:** Registrar proveedores  
**Para:** Mantener portafolio actualizado para adquisiciones  

**Detalles:**
- PHU: 5  
- Horas: 15  
- Prioridad: Media  
- Dependencias: HU-WEB-013  
- **Criterios de Aceptación:**  
  1. Registro de nombre, NIT, país y contacto.  
  2. Validación de campos obligatorios.  
  3. Confirmación de registro exitoso.  
  4. Proveedor disponible en listado.

---

## HU-WEB-003 – Carga Producto Individual
**Como:** Administrador de Compras  
**Quiero:** Cargar productos individualmente  
**Para:** Mantener catálogo actualizado de productos  

**Detalles:**
- PHU: 5  
- Horas: 15  
- Prioridad: Alta  
- Dependencias: HU-WEB-001  
- **Criterios de Aceptación:**  
  1. Registro de nombre, código, categoría, unidad, precio y condiciones de almacenamiento.  
  2. Validación de campos obligatorios y SKU único.  
  3. Confirmación visual de carga.  
  4. Producto disponible en inventario.

---

## HU-WEB-004 – Carga Productos Masiva
**Como:** Administrador de Compras  
**Quiero:** Cargar productos médicos de manera masiva  
**Para:** Mantener un catálogo actualizado de productos disponibles  

**Detalles:**
- PHU: 8  
- Horas: 24  
- Prioridad: Alta  
- Dependencias: HU-WEB-003  
- **Criterios de Aceptación:**  
  1. Posibilidad de cargar múltiples productos desde archivo CSV/Excel.  
  2. Validación de cada registro antes de su inclusión.  
  3. Confirmación de carga exitosa con reporte de errores si existen.  
  4. Productos disponibles en inventario inmediatamente después de la carga.  
  5. Tiempo de carga optimizado (< 3 segundos por lote inicial de prueba).

---

## HU-WEB-006 – Registro Vendedores
**Como:** Administrador de Ventas  
**Quiero:** Registrar vendedores  
**Para:** Gestionar la fuerza comercial  

**Detalles:**
- PHU: 3  
- Horas: 12  
- Prioridad: Alta  
- Dependencias: HU-WEB-013  
- **Criterios de Aceptación:**  
  1. Registro de nombre, correo, teléfono y región.  
  2. Validación de campos obligatorios.  
  3. Confirmación de registro.  
  4. Vendedor disponible para asignación y consultas.



## **5. Plan de trabajo y tablero (10 puntos)**

[Tablero de Actividades](https://uniandes-team-4.atlassian.net/jira/core/projects/PIDA/board?filter=&groupBy=status)<br>
[Tablero de HU](https://uniandes-team-4.atlassian.net/jira/software/projects/ECS/boards/1)

## **6. Showcase (10 puntos)**
- [ ] [Evidencia del showcase]
- [ ] [Evidencia del showcase]
- [ ] [Evidencia del showcase]
- [ ] [Evidencia del showcase]
- [ ] [Evidencia del showcase]
- [ ] [Evidencia del showcase]
