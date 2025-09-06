# Semana 5 - Arquitectura Refinada y Experimentos Finales

## **1. Documento de arquitectura refinado y detallado **

### **1.1. Se incluye la vista funcional con los modelos de componentes, flujo de control y conectores con responsabilidades definidas (10 puntos)**

#### **Vista Funcional**
>- **Modelo de Casos de Uso**: 
>Este modelo representa las interacciones principales entre los actores y el sistema MediSupply, mostrando las funcionalidades clave organizadas en módulos funcionales.
>   - **Actores por canal:** **Canal Móvil** (Gerentes de Cuenta y Clientes Institucionales) y **Canal Web** (Administradores de Compras, Ventas, Supervisores y Admin. Sistema), diferenciados por colores según su tipo de acceso.
>   - **Sistemas externos:** Proveedores, Sistema de Mapas y Sensores IoT, que proporcionan integraciones mediante APIs externas con patrones de resiliencia.
>   - **Casos de uso organizados:** Funcionalidades agrupadas por dominio (Autenticación, Gestión Comercial, Transacciones, Inventario, Operaciones) reflejando la arquitectura modular orientada a microservicios.
>   - **Escenarios críticos:** Incluye métricas de calidad específicas (99.95% disponibilidad, <3s latencia, 100 pedidos/min) como notas arquitectónicas.


<img width="1183" height="2713" alt="casosdeuso" src="https://github.com/user-attachments/assets/b313d509-0ff3-4fb6-bd8d-1e071ee09b34" />


***

>- **Modelo de Actividades**: 
Se representan los flujos de trabajo del sistema MediSupply para la gestión distribuida de pedidos según las historias de usuario del MVP. El diagrama muestra la coordinación entre servicios para completar la creación de pedidos, consultas de inventario en tiempo real, y programación de entregas.

#### **Servicios**
- **Aplicación Móvil**: Interfaz de usuario para creación y seguimiento de pedidos
- **Gateway de API**: Punto de entrada con validación de seguridad y enrutamiento
- **Servicio de Pedidos**: Coordinador principal para gestión de estados de pedidos
- **Servicio de Inventario**: Consultas de stock en tiempo real (<2s) 
- **Servicio de Logística**: Programación y seguimiento de entregas 

#### **Flujo Principal de Trabajo**

1. **Creación del Pedido**: El usuario inicia la creación desde la aplicación móvil
2. **Validación de Entrada**: Gateway de API procesa la autenticación del usuario
3. **Coordinación Central**: Servicio de Pedidos coordina el proceso distribuido
4. **Consulta de Inventario**: Verificación de disponibilidad en tiempo real (<2s)
5. **Programación de Entrega**: Servicio de Logística programa la entrega 
6. **Confirmación Final**: Se actualiza el estado del pedido y se notifica al usuario

#### **Decisiones y Puntos de Control**

El proceso incluye puntos de decisión que determinan el flujo del pedido:
- **Validación de Datos**: Verificación de la información del pedido
- **Disponibilidad de Stock**: Confirmación de existencias antes de proceder
- **Programación de Entrega**: Verificación de disponibilidad para entrega

#### **Manejo de Errores**

Se implementa compensación automática para mantener la consistencia cuando ocurren fallos:
- **Stock no disponible**: Cancelación del pedido con notificación al usuario
- **Error en entrega**: Liberación automática del stock reservado y cancelación del pedido

#### **Características del Sistema**

- **Consulta en tiempo real**: Verificación instantánea de inventario disponible
- **Procesamiento distribuido**: Coordinación entre múltiples servicios del sistema
- **Control de transacciones**: Manejo consistente de operaciones de pedido
- **Notificaciones**: Actualización de estados y confirmaciones al usuario

### **Estados de Pedidos**

El sistema maneja los siguientes estados:
- **Pendiente**: Estado inicial al crear el pedido
- **Procesando**: Validación y preparación del pedido
- **Enviado**: Pedido en tránsito hacia el cliente
- **Entregado**: Pedido completado exitosamente

<img width="1257" height="2707" alt="actividad-saga-pedidos" src="https://github.com/user-attachments/assets/1921707a-1e39-4183-9d29-c35d245c9d5e" />

>- **Modelo de Estados**
>     
Se representa la máquina de estados del ciclo de vida implementando Event Sourcing para garantizar trazabilidad completa e inmutabilidad de datos. El diagrama muestra las decisiones arquitectónicas que implementan los requisitos de seguridad y confidencialidad del sistema.

### **Arquitectura de Event Sourcing**

El sistema implementa una arquitectura de eventos donde cada transición de estado genera un evento que se almacena permanentemente. Esta implementación garantiza:

- **Trazabilidad Completa**: Cada cambio de estado queda registrado de forma inmutable
- **Antirepudio**: Imposibilidad de negar transacciones realizadas
- **Auditoría Regulatoria**: Cumplimiento con normativas generales
- **Compensación Automática**: Reversión de operaciones mediante patrones SAGA

### **Estados Principales**

#### **Estado Inicial**
- **Validando Sesión**: Autenticación con registro de acceso
- **Datos Recopilados**: Información del pedido capturada con timestamp y trazabilidad

#### **Estado Pendiente**
- **Validando Inventario**: Consulta de disponibilidad en tiempo real con registro de consulta
- **Reservando Stock**: Bloqueo de inventario con identificador único y expiración

#### **Estado Procesando**
- **Preparando Pedido**: Orquestación SAGA con registro de todas las actividades
- **Asignando Logística**: Registro de decisiones

#### **Estado Enviado**
- **En Tránsito**: Tracking GPS en tiempo real con coordenadas
- **En Entrega**: Proceso de entrega con confirmación manual

#### **Estado Entregado**
- Estado final con confirmación completa y auditoría registrada

#### **Estado Cancelado**
- **Compensando**: Reversión automática de operaciones realizadas
- **Auditando**: Registro completo de motivos y acciones de cancelación

### **Decisiones Arquitectónicas**

#### **Event Sourcing Pattern**
- **Implementación**: Eventos append-only en PostgreSQL con partitioning
- **Trazabilidad**: 100% de las transiciones quedan registradas
- **Antirepudio**: Registro de usuario, fecha e Ip en eventos criticos

#### **Seguridad y Confidencialidad**
- **Autenticación**: Usuario/contraseña con registro de sesiones
- **Auditoría**: Trail completo con responsables identificados

### **Implementación Técnica**

#### **Almacenamiento de Eventos**
- **Base de Datos**: PostgreSQL con tablas por fecha
- **Estructura**: Eventos con timestamp, tipo, datos y hash de integridad
- **Índices**: Optimizados para consultas de auditoría y reconstrucción de estado

#### **Integración con SAGA**
- **Coordinación**: Eventos de compensación integrados con el patrón SAGA
- **Consistencia**: Garantía de estado consistente tras compensaciones

<img width="1868" height="2542" alt="estados-pedido-event-sourcing" src="https://github.com/user-attachments/assets/27b9fd04-1430-455d-a85a-92ab961db425" />


***

### **1.2. Se incluye la vista de despliegue con los modelos de componentes y asignación de componentes y conectores a nodos de ejecución (10 puntos)**

>- **Modelo de Componentes**: 
># Modelo de Componentes
Este diagrama de componentes representa la organización estructural, sus responsabilidades principales y las decisiones arquitectónicas aplicadas para cumplir con los atributos de calidad del sistema (ASRs).

## Decisiones de Arquitectura Representadas

### **Arquitectura por Capas**
**Decisión**: Separación clara de responsabilidades en 4 capas arquitectónicas
- **Presentación**: Aplicaciones cliente (Web/Móvil)
- **API Gateway**: Punto de entrada único y control de acceso
- **Lógica de Negocio**: Microservicios organizados por dominios DDD
- **Infraestructura**: Servicios AWS y persistencia de datos

**Justificación**: Facilita mantenimiento, escalabilidad independiente y separación de concerns.

### **Microservicios por Dominio**
**Decisión**: Organización en 5 dominios de negocio independientes
- **Inventario**: Productos y proveedores
- **Ventas**: CRM y gestión de visitas  
- **Pedidos**: Procesamiento y orquestación SAGA
- **Logística**: Optimización de rutas y seguimiento
- **Analítica**: Business Intelligence y reportes

**Justificación**: Permite desarrollo independiente, escalabilidad granular y ownership por equipos.

### **SAGA Pattern para Transacciones Distribuidas**
**Decisión**: Orquestador centralizado para manejar transacciones entre microservicios
- **Componente**: Orquestador SAGA
- **Función**: Coordina órdenes, inventario y logística
- **Recuperación**: Compensación automática en caso de fallos

**Justificación**: Garantiza consistencia eventual sin bloqueos distribuidos.

### **Arquitectura Dirigida por Eventos**
**Decisión**: Comunicación asíncrona entre servicios
- **Event Bus**: AWS SQS para desacoplamiento temporal
- **Fanout**: AWS SNS para notificaciones múltiples
- **Recuperación**: Dead Letter Queue (DLQ) para manejo de errores

**Justificación**: Mejora disponibilidad, escalabilidad y tolerancia a fallos.

### **Cache Distribuido**
**Decisión**: Redis para datos de acceso frecuente
- **Inventario**: Consultas tiempo real sub-segundo
- **Sesiones**: Autenticación y autorización
- **Rate Limiting**: Control de tasas por usuario

**Justificación**: Cumple ASR-002 de latencia <1s para consultas críticas.

### **Circuit Breaker para Integraciones**
**Decisión**: Tolerancia a fallos en servicios externos
- **Implementación**: FastAPI + httpx
- **Aplicación**: Google Maps API para optimización de rutas (Mock)
- **Comportamiento**: Fail-fast y degradación elegante

**Justificación**: Previene fallos en cascada y cumple ASR-005 de integración confiable.

### **Multi-AZ para Alta Disponibilidad**
**Decisión**: Despliegue distribuido para alta disponibilidad
- **PostgreSQL**: AWS RDS Multi-AZ con auto-failover
- **Redis**: ElastiCache Cluster Multi-AZ

**Justificación**: Cumple disponibilidad ≥99.95%.

## Conexiones Esenciales del Diagrama

El diagrama muestra únicamente los flujos críticos:
1. **Cliente → API Gateway → Microservicios**: Flujo principal de requests
2. **Microservicios → Event Bus → SAGA**: Coordinación distribuida  
3. **Servicios → Bases de Datos**: Persistencia específica por patrón
4. **Optimizador → Maps API (mock) **: Integración externa crítica

## Estereotipos Utilizados

| Estereotipo | Color | Propósito |
|-------------|-------|-----------|
| `<<client-app>>` | Azul claro | Aplicaciones frontend |
| `<<api-gateway>>` | Naranja | Punto de entrada API |
| `<<microservice>>` | Verde claro | Servicios de dominio |
| `<<aws-service>>` | Amarillo | Servicios cloud gestionados |
| `<<database>>` | Cian claro | Sistemas de persistencia |
| `<<circuit-breaker>>` | Rosa | Componentes de tolerancia |
| `<<external-service>>` | Trigo | APIs externas |

# Convenciones para Diagrama de Componentes 

## Estereotipos de Componentes

### <<client-app>> - Aplicaciones Cliente
- **Color**: Azul Claro 
- **Descripción**: Aplicaciones frontend que interactúan directamente con usuarios
- **Stack Tecnológico**:
  - **Web**: React 18 + TypeScript + i18next
  - **Móvil**: React Native 0.72 + Expo
- **Tácticas Aplicadas**:
  - Usabilidad: WCAG 2.1 AA compliance
  - Seguridad: OAuth 2.0 + SSO corporativo
  - Disponibilidad: Offline-first con AsyncStorage (móvil)
- **SLAs**:
  - 100% accesibilidad WCAG 2.1 AA
  - 100% funcionalidad offline (móvil)
  - 100% traducciones (4 países)

### <<api-gateway>> - Gateway de API
- **Color**: Naranja 
- **Descripción**: Punto central de entrada para todas las API
- **Stack Tecnológico**: AWS API Gateway v2 + Lambda Authorizers
- **Tácticas Aplicadas**:
  - Seguridad: Autenticación/Autorización centralizada
  - Performance: Request/Response transformation
  - Usabilidad: API Versioning + CORS
- **SLAs**:
  - <100ms autenticación
  - 99.95% disponibilidad
  - 1000 req/sec por endpoint

### <<microservice>> - Microservicios
- **Color**: Verde Claro 
- **Descripción**: Servicios de lógica de negocio independientes
- **Stack Tecnológico**: FastAPI + SQLAlchemy + Pydantic
- **Patrones Aplicados**:
  - DDD (Domain-Driven Design)
  - Repository Pattern
  - Event Sourcing
  - CQRS (Command Query Responsibility Segregation)
- **SLAs por Servicio**:
  - **Consultas**: <1s (99.95% de las veces)
  - **Operaciones**: <3s (99.95% de las veces)
  - **Validaciones**: 100% validación de reglas de negocio

### <<aws-service>> - Servicios AWS
- **Color**: Amarillo 
- **Descripción**: Servicios gestionados de AWS
- **Servicios Incluidos**:
  - AWS API Gateway
  - AWS ElastiCache
  - AWS SQS/SNS
  - AWS Application Load Balancer
  - AWS CloudWatch
- **Tácticas Aplicadas**:
  - Escalabilidad: Auto-scaling serverless
  - Disponibilidad: Multi-AZ deployment
  - Observabilidad: Distributed tracing + metrics

### <<database>> - Bases de Datos
- **Color**: Azul Claro 
- **Descripción**: Sistemas de persistencia de datos
- **Tecnologías**:
  - **PostgreSQL**: AWS RDS Multi-AZ (Escritura ACID)
  - **MongoDB**: Atlas Multi-Region (Lectura OLAP)
  - **Redis**: ElastiCache Cluster (Cache distribuido)
  - **S3**: Almacenamiento de objetos (Media)
- **SLAs**:
  - **PostgreSQL**: RTO <5min, RPO <1min
  - **MongoDB**: <100ms percentil 95 consultas
  - **Redis**: <500ms latencia, 99.9% disponibilidad

### <<circuit-breaker>> - Circuit Breakers
- **Color**: Rosa
- **Descripción**: Componentes de tolerancia a fallos
- **Stack Tecnológico**: FastAPI + httpx
- **Tácticas Aplicadas**:
  - Disponibilidad: Fail-fast pattern
  - Tolerancia a Fallos: Auto-recuperación
  - Degradación Elegante: Cache + respuestas fallback
- **SLAs**:
  - <3s timeout para fallos
  - Estado half-open cada 30s
  - 99.95% uptime objetivo

### <<external-service>> - Servicios Externos
- **Color**: Amarillo
- **Descripción**: APIs y servicios de terceros
- **Servicios Incluidos**:
  - Google Maps API
  - APIs de verificación tributaria (DIAN/SUNAT)
- **Tácticas Aplicadas**:
  - Integración: Circuit breaker para tolerancia a fallos
  - Performance: Cache de resultados frecuentes

[Ver Diagrama de Componentes](http://www.plantuml.com/plantuml/svg/dLhDRkGs4hxhAPYvP5T69pCJB3POP8t8whRJWFjdMZtZpMQ21biggncpIGr9sUC9SjXdo1FiSGyvpIFunHOa9OfIIsqxFXWMVufV5JyMguh-NYeiLBcdQCOpe3pc-u8pO0fay8NQmHuGlfCZBZ3B8P0tX1LOu3tQulGc5xnaMSmf5qW9p6I11J3bZThZZpEG4kUGa4-0lddvqklC2e9U_SrlaJkSyJl2SdIDgOJWYmok2GEqciJhQ7vnEV76fZNGHDrJG09IXLbEVOoKC53t1I0kr8u7VPE_-owb19WQuQ8uFKM_1WWXTDRHxPBaEtL6Ip2zvvmfstv6SNeJ_DOl5nTab6C5T_X-KF32MlKPKlSa5Lo2k2Kf7CTx8G3Oim3VoT5Zady4IldTSwHcME4jbe-0ZU_nix2cHAGbKQEj07m3Ob3uah2RvyY5Zme4m_HHGrpj0Ai1oS6Nw9_w1yNHCaBZ2Lgk9ibalexYwSFlSziNA9w3se50lmO5Jczm3kX5Z0kCCa1B0HAOmYbv-CnU82nHKRKemjc6udipJw_kiAEVeeAI5AU4CtG5MpI3Z2HbKT3xdr67vLYYEzZYeZWYOiPl2Nr4o9vl2OLQZlb5c09nZLD0BwPHgO2fIc1iveBHXbX16rogtS4iROIKP3XRN5_h0sndSFlHB6GLGAECtx7HeKG7pOquaC2u0YGq-n2_zWqIXhKT7ZvRMrRWmz3qhm2d2htw5fsWzNq1IIf8eT098g--PV3Hik8gZYxGwwzUeIX29sWHbMg7Nd_rqlG1oypYGr3QPcsZcJryrllI1sYE5Ra5zFAhlxz69sZoiU2cipBZw9e8gL56yfwbYU82Lvx7mVcjZxlHSeekelNaAlhn2SpLewEhnEmPBiWWLQyIAzZwHysjjlUnq_ExxiJ4Z23ShENJIule-4OjerIxZRnD-zQVK2mLYN6wWzxr1LQmeMHF58X-Vb-0rESnMaujHxN2-tolZX-4QcmVzI_DQciiiRIZ6WmD0cCNn-hMchMwJQ-cdPtcg-Fw--GRBcwvKdoloTXiGnXMsrLlT0nC2Kp99vpnYecTZKMthsrpgNPVwr-Vq0bQOGN8g4fO_WG6pgRnQf5CLk-cyNIHF864bm-VSvAQF-UGyvHmOyrjAGa3ALkaDB-SX37V4sRPDMMtsk6AQZ8ndrpSRpA-nuHLqu_GSobuLgQAotvg5hRRiVEuf5k0Z0iOa2MrXoOWMiBS7psKTTYiRZKMHwJkj7UOaiomryDYvxgrRp4zNDlJqf6kTpLV1JVokEosq-orGHZMoBNlR9koOgp-6O_7cfTGS4dq7cltgRSR9RmKQSrI_UEB6q-Z-TV9stcqTjqjp_xRSOAzq_IoHfIOWdmoiUp40IOOIOznAbxD-gUdOlyKGhuZaWn2kDMTJsQYPmLYmG-IS0NKK11aTVjLqrAnxnsVG5wIlHx9Ay1sl0MeX0xM3Y0w0pOaF4HLcQa9FZm4JdtNUtIzDeaFRHU6nb0LVIizFEh6RrR9C5qlbhfpKIYo9v-QKx0g5PP_YhHBo4XMkGqkCX1FTuTsPZzdhAWdCA_nols26ZSz86mXFfGW5SwuG4bq4GqTennlk4Xtnpcy53m5oNsZ4AjA8NZw62cxDqo3lSsLLd3CkSW8C-T0mwyFJeutgUuwnEjCsmJ2VGWzixc1Gu2STRmpCWoWpV3-3Gh3nXXeJM1VS1tKKjz74wa4sPOACcI2DdHYoEy631o1vx3xakT4wZZDc9LMNq_tp6v-FwiQWKFah0wg9cTzJFj52LugsF12FGR9urk_9BErXELFzjXj8v56gK77tVWVpenELN1xeCF0GPam9I2lfsL0oIqSaDBzqRAoO-W0J8UX2OaFKFaMSiCUGz5c_Q7GCEptoXxZBpZFAQ35QhJcd4fqWcQNhZEYEHT4xRb4Fq0f7lxGol4_vzGZXYbnEuePflVFehqEd8GQ2aw5wNqImwPC0IKvi9HWFt8dMt8uiINNxKlVoCvUzE89mxCgFK06XOK1tdQSOwbqQdE2PfpbV7o65fVHqdKdIW3Uwz9bL1jmQ3Dwivpf_7mLJPBrwcsyVhkAJ2RrUAepPTS2WrIYJ5KfiCkzYMwlc-58nXE93oLHO6UFYI0voJ0gkB3-jBhLzgQ6gsrMtEJzXD1uapT9RoeDMjHcMyeZ4z7uyatlv8n-69msxr-FSKMkIMghPO-oxgoKlgxa46tx1gRu75ET1jGEoGFeZvnNABJREyUCbwhQ6js-kJOjXyZSwexIXtWo-g5nHDxgNRtTe8Cb-po2gpw2a4GgSmhrznZNfj6rt0u3wl8kUg4tP3LEthCbboeNaBovVC_-CYkf8gFett-rPKpR9JVP5lcbuHvnzI6B5CNoFLk1AO99SyrQkZhfAyW9PtQ5lPxs1F6T2j1x5jDIwjB82Z8Y3u0BtRf9JTpn1Cd9D-zPHFSu1ORj7OOMsrz0STa2_V2vGYs_sKXRaUkNxl5-cP_nagKWjA4vrVQ8EOEF9Z7gFGr5lhKpZX-32kzQl-FWL9CMKqjOPPlKiMbZdfPxxn1brNV_6T9sh0CwabLEtbZts1gLAIjBLk7szXSOGARDqvYcMeCpLd3ULwdmg5aVcmF57RlSwUkgwHF5fOSjnRozTX5vMmctOOq47tRVsTLtLYwgz1XDx2k6rRb-qXXstR5zJ45dzZ75LFeFtbTqTS0sRgh6Ng-iQtysRfdXml2nvqb5drDSo0qko75ELiWgODKMshQ1eD569HV0AKzDQR8fkUR03rVhwDHOlBDAZTSDgANrxSPYgtN5Mw9lYGpTezYKZJARDZUTwlxuVHeLnkbfTuukESxG6QPO4wFtdEy0KxNRf3j8RmPlsd-DLWFrzgn9i4nGwoTH7I4nvMLsXLMwwvMq1oNyy6TmjawO-dqMvNdk0-ZTxHbdkbm7FC6qjCObrWYzmzS2wzJgmEzePM7ehWVZ2MT6e_h2x-hNSbMvJbLIcoT9boBrAzFQCSUiZWez--8xA0zwXSlrTd5MEFoSoE7gHAN9P1cjel5YXTvDaxVHPHMAzZn3ZdxQaIm3zhCLwXvzWkRvfpEaKuT7GQUXCxmlbDL0uyLy4gyNgqc2zEjgF8qk9udkEAVbBnmLWh2K59Z-etuiGwFJrjl4w1JDcco5S1dKRugZq-hPmtj5T6tL-ul-hb-NcYQ_gj-qDkMjfgrT20c-jF7sA1Fa5XZ28jrLOJa4NWbdTEe5qvsgJQlF2oD7fruzowlTj82rszkLYk3BTapeJDj1vbsXFTYycp7ev6wZKtUpwiNQbrag7lxGoQaCl6HTpwXl44VQQBxGR-oB-IH1qUhDs-bw4gyVVfzFuoX1oyKAhH_-4w_DbwLpO393nGkT5pQs2yD7iw8m3EgyvKId8O4kng4bLlgkGoSwcGcYKl6HrBSGov6-cK1Ga39msM3GUMfhTYaCktNAC0oQ1BHQEj3_gmCwGZ4b1BtU_k6_sbP1DuQV657TfLrExEzS69gQyWXDP2g8ja2bx6gSe2QsHtM077WH8qWKnTEnLVqQ4yflGGokwlRSBLb5zc4OjC9_vCVvGSoPBAd2qYRWguV_7QG6mpRsMHY6jf3etGYLgbvcO1E2HbklK7c24f16woSgt0sWmd29bT1xrmd1MhkzKwhu69nZGaVNs3xXwzK4f6K1mcv-CDOdfdwPcb38CLFW0VaUM5RkwVy1)

---
>- **Modelo de Nodos**: 
> Este modelo representa la distribución física/virtual de componentes y las estrategias de alta disponibilidad implementadas.
## Convenciones del Diagrama

### **Estereotipos de Nodos**
| Estereotipo | Representación | Color | Descripción |
|-------------|----------------|-------|-------------|
| `<<region>>` | Región AWS | Azul Claro | Región geográfica completa de AWS |
| `<<availability-zone>>` | Zona de Disponibilidad | Verde Claro | AZ individual dentro de una región |
| `<<compute-node>>` | Nodo de Cómputo | Naranja | Clusters ECS, ALB, API Gateway |
| `<<database-node>>` | Nodo de Base de Datos | Cian Claro | RDS, S3, almacenamiento persistente |
| `<<cache-node>>` | Nodo de Cache | Amarillo | ElastiCache Redis, cache distribuido |
| `<<messaging-node>>` | Nodo de Mensajería | Rosa | SQS, SNS, sistemas de colas |
| `<<cdn-edge>>` | Nodo Edge/CDN | Amarillo | CloudFront, servicios edge |
| `<<client-device>>` | Dispositivo Cliente | Lavanda | Dispositivos móviles y web |

### **Estereotipos de Artefactos**
| Estereotipo | Representación | Color | Descripción |
|-------------|----------------|-------|-------------|
| `<<container>>` | Contenedor Docker | Azul Acero | Servicios en contenedores ECS Fargate |
| `<<database>>` | Base de Datos | Azul Alice | Engines de BD y almacenamiento |
| `<<queue>>` | Cola de Mensajes | Rosa Neblina | Colas SQS, tópicos SNS |

### **Patrones de Conectividad**
| Patrón | Notación | Protocolo Típico | Propósito |
|--------|----------|------------------|-----------|
| `<<circuit-breaker>>` | Línea con patrón CB | HTTPS/REST | Tolerancia a fallos, fail-fast |
| `<<load-balancing>>` | Línea con patrón LB | HTTP/2 | Distribución de carga |
| `<<auto-scaling>>` | Línea con patrón AS | HTTP/gRPC | Escalabilidad automática |
| `<<failover>>` | Línea con patrón FO | Múltiple | Conmutación por error |
| `<<connection-pooling>>` | Línea con patrón CP | PostgreSQL | Pool de conexiones BD |
| `<<cache-aside>>` | Línea con patrón CA | Redis | Patrón cache lateral |
| `<<cache-replication>>` | Línea con patrón CR | Redis | Replicación de cache |
| `<<event-sourcing>>` | Línea con patrón ES | AWS SDK | Eventos persistentes |
| `<<saga-pattern>>` | Línea con patrón SAGA | AWS SDK | Transacciones distribuidas |
| `<<multi-az-failover>>` | Línea con patrón MAZ | Sync Repl. | Failover entre AZ |
| `<<retry-pattern>>` | Línea con patrón RT | HTTPS/SOAP | Reintentos automáticos |
| `<<monitoring>>` | Línea con patrón MON | CloudWatch | Observabilidad |
| `<<distributed-tracing>>` | Línea con patrón DT | X-Ray SDK | Trazado distribuido |
| `<<cross-region-replication>>` | Línea con patrón CRR | S3 SDK | Replicación entre regiones |
| `<<eventual-consistency>>` | Línea con patrón EC | S3 SDK | Consistencia eventual |

### **Convenciones de Agrupación**
- **Líneas discontinuas**: Delimitan zonas de disponibilidad
- **Líneas sólidas**: Delimitan regiones o dominios de responsabilidad
- **Agrupación `together`**: Elementos que deben mostrarse juntos
- **Separadores `[hidden]`**: Control de layout sin conectores visibles

### **Anotaciones de Decisiones**
- **Notas superiores**: Decisiones de región/zona
- **Notas laterales**: Patrones específicos por nodo
- **Notas inferiores**: Justificaciones técnicas
- **Formato**: `**Decisión**: Título` + `**Patrón**: Implementación` + `**Justificación**: Razón` + `**ASR**: Cumplimiento`

### **Nomenclatura**
- **Nodos**: Descriptivos en español, sin abreviaciones
- **Artefactos**: Tecnología específica + versión cuando sea relevante
- **Conectores**: Protocolo + patrón claramente identificado
- **ASRs**: Referencia directa (ASR-001, ASR-002, etc.)

## Decisiones Arquitectónicas

### 1. **Estrategia Multi-AZ (Active-Standby)**
- **Decisión**: Despliegue en 2 Zonas de Disponibilidad dentro de una región AWS
- **Patrón**: Active-Standby con failover automático
- **Justificación**: Balance entre disponibilidad y simplicidad operacional para MVP
- **ASR Cumplido**: ASR-001 (Disponibilidad ≥99.95%)

### 2. **Contenedores Serverless (AWS ECS Fargate)**
- **Decisión**: Uso de Fargate en lugar de EC2 tradicional
- **Patrón**: Serverless Container Orchestration
- **Justificación**: Auto-scaling automático, pay-per-use, sin gestión de servidores
- **ASR Cumplido**: ASR-003 (Escalabilidad 100→400 usuarios)

### 3. **Base de Datos Multi-AZ con Replicación Síncrona**
- **Decisión**: AWS RDS PostgreSQL Multi-AZ
- **Patrón**: Master-Slave con Synchronous Replication
- **Justificación**: Failover automático <60s, consistencia ACID, backup automatizado
- **ASR Cumplido**: ASR-001 (Disponibilidad) + ASR-006 (Confidencialidad)

### 4. **Cache Distribuido con Clustering**
- **Decisión**: AWS ElastiCache Redis en modo cluster
- **Patrón**: Cache-Aside + Write-Through
- **Justificación**: Latencia <1ms, sesiones distribuidas, alta disponibilidad
- **ASR Cumplido**: ASR-002 (Latencia <1s consultas)

### 5. **Arquitectura Dirigida por Eventos**
- **Decisión**: AWS SQS + SNS para mensajería
- **Patrón**: Event-Driven Architecture + SAGA Pattern
- **Justificación**: Desacoplamiento, garantía de entrega, compensación automática
- **ASR Cumplido**: ASR-001 (Disponibilidad) + ASR-002 (Latencia)

### 6. **API Gateway Centralizado**
- **Decisión**: AWS API Gateway como punto único de entrada
- **Patrón**: API Gateway Pattern + Rate Limiting
- **Justificación**: Autenticación centralizada, rate limiting nativo, caching HTTP
- **ASR Cumplido**: ASR-002 (Latencia) + ASR-004 (Seguridad)

### 7. **Integración Externa Resiliente**
- **Decisión**: Circuit Breaker para APIs externas (Google Maps, DIAN/SUNAT)
- **Patrón**: Circuit Breaker + Bulkhead + Retry
- **Justificación**: Prevención de fallos en cascada, degradación elegante
- **ASR Cumplido**: ASR-005 (Integración Externa)

## Distribución de Nodos

### **Zona de Disponibilidad A (us-east-1a)**
- **Cluster ECS Fargate A**: Servicios core (API Gateway, Auth, Products, Orders, Inventory, SAGA)
- **RDS PostgreSQL Primary**: Base de datos principal con escritura
- **ElastiCache Redis Primary**: Cache principal
- **SQS/SNS Primary**: Colas de procesamiento principal

### **Zona de Disponibilidad B (us-east-1b)**
- **Cluster ECS Fargate B**: Servicios auxiliares (Logistics, Routing, Tracking, Reporting, CRM)
- **RDS PostgreSQL Standby**: Réplica de solo lectura con failover automático
- **ElastiCache Redis Replica**: Réplica de cache con clustering
- **SQS/SNS Standby**: Colas de compensación y analítica

### **Servicios Regionales**
- **Application Load Balancer**: Distribución de tráfico y SSL termination
- **API Gateway Regional**: Rate limiting y autenticación
- **S3 Multi-Region**: Almacenamiento de documentos y activos estáticos
- **CloudWatch**: Observabilidad y monitoreo distribuido

## Patrones de Conectividad

| Conector | Patrón Implementado | Protocolo | Justificación |
|----------|-------------------|-----------|---------------|
| Cliente → ALB | Circuit Breaker | HTTPS/TLS 1.3 | Seguridad y resiliencia |
| ALB → API Gateway | Load Balancing | HTTP/2 | Performance y distribución |
| API Gateway → ECS | Auto-scaling | HTTP/gRPC | Escalabilidad dinámica |
| ECS → RDS | Connection Pooling | PostgreSQL | Optimización de conexiones |
| ECS → Redis | Cache-Aside | Redis Protocol | Latencia mínima |
| ECS → SQS/SNS | Event Sourcing | AWS SDK | Arquitectura de eventos |
| RDS Primary → Standby | Multi-AZ Failover | Sync Replication | Alta disponibilidad |
| ECS → Google Maps | Circuit Breaker | HTTPS REST | Tolerancia a fallos externos |

## Observabilidad Cross-Cutting

- **AWS CloudWatch**: Métricas de infraestructura y aplicación
- **AWS X-Ray**: Trazado distribuido para análisis de latencia
- **CloudWatch Logs**: Agregación centralizada de logs
- **Health Checks**: Monitoreo de salud a nivel de ALB y ECS

## Cumplimiento de ASRs

| ASR | Implementación en Despliegue |
|-----|----------------------------|
| ASR-001 (Disponibilidad ≥99.95%) | Multi-AZ + Auto-failover + Health Checks |
| ASR-002 (Latencia <1s/<3s) | Cache Redis + API Gateway + CDN |
| ASR-003 (Escalabilidad 100→400) | ECS Fargate Auto-scaling + ALB |
| ASR-004 (Seguridad MFA) | API Gateway + WAF + TLS 1.3 |
| ASR-005 (Integración Externa) | Circuit Breaker + Retry + Bulkhead |
| ASR-006 (Confidencialidad) | RDS Encryption + VPC + Security Groups |
***

[Ver Modelo de Nodos](http://www.plantuml.com/plantuml/svg/dLhTSjl65RxdKvnufcEN4cpBhfD6ute2WOp2bY9fWhRJJ6SuXy0Hk2Dm5zbTqA8xVehSzIuFa2i_WbwitLs00Wc0ekiBZGMS_SxFdd_e1wLHwdoLmfM8AHKZ4GlL-KOlQKM07vKd9FA4Ekg6yGmbhc21qKqYHSxZGAH2WfR8LOQIkAvGhV3sYfJ2X4BsYU3by-ULbt76uEnLzObQOYm-Cfx0DQQAEj_4TCqumRGVpFpHvR1VeKqP9xt928JKIz7fF8P0y6kMv18ZTlU5Gqn0IfCaeLac5Box6e8v2jmePrx7fBAKKP9N5UCYfjUl9ILCy3TluDyT082BFMs7B5dgYpGd-_P7mRLxVf5YTEDE21cJT4zxA6yiyUSQ7rmZIt71KgOttYV1wJ3BIqd4Z-RfgEjC8x7ASasU-QsLtzZT-B6y2l8winWrBb0zmCrg5spmUEKiSODk62qVuFLFIbFnyIX6boADYKiHDt1QMSTcF3dCRSBupN5A4MMMk46fc7iK9-rCFYm9zL5SWgM8H8gwwQgYb17NNanh5XsuAbmJZqaUnMwIoomrl2hCK6fsZP4sZiWrCaxoi5-4cYXjZRRFZT2bsxKY-ocBw2j1VyqfRqUyOaflfaAr8NOUmz_CFnYDU-CGUdq8XeF-QDPtZplc4k1HZwbCAARPMYW8x8tG8wXV3YfmZ-RkaIgaAgM5HtwMigX8XXze0LF2I5keYjbHmKTQp37B3fo-klkoPga3W15gjgO6d9LOi9IsKFO75vf0cai4SRt3gTlTbo-S-DskVUSOdVqLJc2soIYC9CkSUq-aI2GfnTPap_W5slZwsXG4xvf9fI7K4ZKb6_kAU6p5Q1DgJ-nTkGhDhSwu8vqp0pn_-jqBE87-RIRiIrzjU1Hg8J4XE87mxP0Lh2yd8Pn0SFVxoXIX0TUKIDHCy5qfAtuoxLyExduRWVyXXCbqC0e64t-uuopcpPGIAsgkF4AblJDpDTlwXGeooLOeDtFth70J-wDazCjuv1j_x0t2oNWqk1WC1ps_1tx1ozdCyFj5S3ILqpefPwPknHZViqR3kwcceGByD3_3WljMWdjeeqe_2E57b0bgWY3DJVK6ttdQJiL21TUER1uvidaLUS-H9mEuH4qVSMDQ1EUn3UwB6Ki-phSFvzY6b-ibX2HDq1q6pFNo2Bo9574UwQCWCqTx1EhOvE2ZC6ssFW9nmDV4jP2Rer1PINq4SkXV-Z2MqPAK2LnJfGuWAqom4VJp8TUQzaAO2AKJIU7R8KnSJ1Zu_GR5cDaHgdaHEgs-LK4yU_Nq5leyOPogg7k0P0dQVI6v43cFo5g0KsJI0qo4I9jy8LauscDDq4zHQHQO1Wcc53DLjS9EtuGAf25uK7y7yztJsssuclcXhhz3gob_KDpmRVWi78LL8MijbwawvRC7XNKXCP4YCWM49_3Mb7E3MzRrRJJO1qT4mhiiDhcg2UW-00w3ZOHcrooobG1c8cFH7X2l4Cor8MZ5wX76C2HjBg99fZZzjMRzpqUNWuklBWUB1yh1uklBmSLnvM3HwWL3aJ2bMQIEIcDfILt9E8ksO12v9XXdcgtO9pgSnAIXFG9p9Z6wCRvwZB2w83v6Lig4rCS2ovBw2EHWUdKKPYHNZMXVayL3ZJnUF9Z5bICx9eiNY30bsmG-dCaN_s_khN1ephtI4JoGUmiO63sSTnTVbtShnZsSTnyohotlWLXbn9LBSqsvoPPrbohRNCldc6viwFPDRbMDE5WIrS1QyrtOdxuV18DnQ3lkySWVziDQhZEcyJDhRAl3K60C5vYYAS7DIGdJQXgwr-CdmbGl8LXIT0Dz7cU2yQR1R6dfvf6XQu09mo7CIAuOjn8rjKegdUjxYdtzAufLUkIf7HCmRT4fO_Eae6pIRMgIzP2jc4qkz_tGVaOnoJerPCKYeTvZ4zUbhT-ZAInQj7RPwvAWIIBwDIUbmQRdvknc2UOs9yjs8uKluIfFDVESXLgoZdevLyNursIVdeZo5N5j0jUC-MAt2TrYn0MTQhfuZPf5u2j5Ma7G6pKYe7tThawGYZp-W3fQFllPc-Ac-Rx5Gf5S5-MxKQChqjB4P23IbABcIrevcdbKqZHPXYajsIBN58CfUumd3KYt4ZTpK-WQ_MOe4l2JH5BIuYsfIEQu9IYCKncvxrD1_-TPVpeQXplpzgKGIKhET319KLyBkTgVjvCesvsrTyvUOQPilEq6_hxTLvYfEMQiqUIN928HLwftWwP9IJDNwwZJtAqSHf2EekNy94MpTF8dWwRPnBuqyj-Rs5d1iMDk0JyZ6P4KQj-2UibaFCzGRbtE7Pv8iIQAXIG5lO4_UXQ-6_cpPWDgl9qhfvjgDA9BAcxDCxEEXv9XKrk5jsM2kK-Y5Py9ngD-C1jF-tQdr-k7a-6WV_ckRrx0n9zDnwDjFJ6VATnE3xmtq8yJUXRqHfszJPxdlR75unmU_JIRJS9dis48PqzV_ek_VXqn6ULCUmj9U6D4VDGnfFP89JSNHv-zC6TIWR6tiBMAySGSwJpUoVdU6xXYaHHgUpkHuE3dMdWgmfJnf5C5Dypg2vYIPJAT18OhLevRCHz0MDGGhf6bOksKx3pU5z5x0nEIYYbDF69eHJQpil6iG72wPOAJwjG5DSnh8_xvJXyuaKARHRcr-7OKzp8XIctgqk_0batHkIb069Tzci6JX77LBYqIxaxWvsN3joEPRHnHCUFqRIBjTfC7S0eIRSFG6josMLvFiZLny6MqP9eYdKjg4Ra-YvyNfRFt3yE7B9uIkOmEMh7UM-xYc5xHoz3CkQMehZBxlvI6jg5Qk-IsAmetF5fAmKMkgW26rye2uoUlweoxTzDePRi8Ri5qzYvqle_8OYSSMR-5_grH3rqe1YxguS95VPlTog9H9WwOziDPIzPeliATjBc52SV-nBckbfizou_lEmGp_0TIAEK5kJQreuN9RbDn3e_kUn7m4-BQ6bvmqnuTT9GQaEraIZU9xpiAJxkEef2vND0xOLq_ro9hfPypZlAo18_iKLUrzaEdMTWs91iLEQPU97YHpJQ5dAx0-AFnp0y6jepO2XCCGlURFttxRZ3h1xExtqQ3mDzM6Vk5GulCVD_ONVztkjqUHKoPidU-_NPmznzktDPuMXb8tMwdsvsWbdTVUBTx3dvaldTuvO3SeomL6zEXThhTl-VAxQXiDJNK8LiPYrYF41avfyQqOp_0NxsVd0BTPiYj6E12J1QocFZqhjvFEjsk7qujwt3gFNz-1a_szapVV__q-rT_-dDd--sai_jbftQXkyhlhPZs5JQT2icKbBhVOwX6PQjr4XJZaD3_XlsxBxmJ4p1-BT4ijdEJEV4KCjnu6KalLxIluajuqZSuPJ3LL4lfscgsdzZgYfbDITjLNg4nXnUckAQTVDcat8z5sZE3bbZT_QvP9E3rjy_LQSVy3KYUkHUesIUCnIdumQ072Khaxadz6a-A_tqBJ-oVRCIsV3Shl11QYvNzJBTVM-ewXs_D5xPm5Euht5x7cZJkaS98P2ckJ5CcJWjjxlv0Sv_4jPaUJg4tVEl-dYGgLXkkbJJRZdQTNy2J8Rf-fTrlAurINSbAsrOBqKf7Dt4vkb51EwEdvOnkTWDhSTh1NBkHs-aH6KKnDNU8fs0gbiddUugzs2hs5tWIKfBB1svnft0sXEF-ccnVHVlAyqt70oVmGJ9DtcmfHPui6rKjZGslprRANbV7PDayrMPfB2dAJI-kJa6HScMtB1eiHbLNzqa5KBM6Prc7TnNS6m1hgksMU3Y1YpozMHB6pHcsw8CXadT_sA0asp28qqvikeXojA6K4ZJpXabCU4sHHWcHaBNaymgUR1iGSx3eFsfA5cK5qyNU_RKjn_OLhRmq_dS2rNrOSuOjTmDECiOrfSpq2NJQCLkmoexhjDYQmNtxS20QAxhzG3pEL-b_0G00)

---

- **Modelo de Conectores**: [Descripción del modelo]

### **1.3. Se incluye la vista de información con los modelos de datos, flujos de control, estructuras de datos y estrategia de replicación (10 puntos)**
- **Modelo de Datos**: [Descripción del modelo]
- **Modelo de Flujos de Control**: [Descripción del modelo]
- **Estructuras de Datos**: [Descripción del modelo]
- **Estrategia de Replicación**: [Descripción del modelo]


### **1.4. Se incluyen los patrones de diseño detallado refinado de la semana anterior el razonamiento para la selección de dichos patrones y su relación con los ASRs del proyecto (10 puntos)**

#### **Patrón [Nombre del Patrón]**
- **Razonamiento Refinado**: [Explicación del razonamiento refinado]
- **Relación con ASRs**: [Relación con los ASRs del proyecto]
- **Implementación Refinada**: [Descripción de la implementación refinada]

#### **Patrón [Nombre del Patrón]**
- **Razonamiento Refinado**: [Explicación del razonamiento refinado]
- **Relación con ASRs**: [Relación con los ASRs del proyecto]
- **Implementación Refinada**: [Descripción de la implementación refinada]

#### **Patrón [Nombre del Patrón]**
- **Razonamiento Refinado**: [Explicación del razonamiento refinado]
- **Relación con ASRs**: [Relación con los ASRs del proyecto]
- **Implementación Refinada**: [Descripción de la implementación refinada]

## **2. Diseño final de los experimentos que permitan validar o refutar las hipótesis de diseño (30 puntos)**

### **2.1. Experimento 1: [Nombre del experimento] (Refinado)**
- **Propósito**: [Descripción del propósito]
- **Respuesta Esperada**: [Descripción de la respuesta esperada]
- **Interpretación de Resultados**: [Descripción de la interpretación]
- **Tecnologías**: [Lista de tecnologías]
- **Esfuerzo Asociado**: [Descripción del esfuerzo]

### **2.2. Experimento 2: [Nombre del experimento] (Refinado)**
- **Propósito**: [Descripción del propósito]
- **Respuesta Esperada**: [Descripción de la respuesta esperada]
- **Interpretación de Resultados**: [Descripción de la interpretación]
- **Tecnologías**: [Lista de tecnologías]
- **Esfuerzo Asociado**: [Descripción del esfuerzo]

### **2.3. Experimento 3: [Nombre del experimento] (Refinado)**
- **Propósito**: [Descripción del propósito]
- **Respuesta Esperada**: [Descripción de la respuesta esperada]
- **Interpretación de Resultados**: [Descripción de la interpretación]
- **Tecnologías**: [Lista de tecnologías]
- **Esfuerzo Asociado**: [Descripción del esfuerzo]

## **3. Refinamiento estrategia de pruebas (10 puntos)**

### **3.1. Documento de estrategia de pruebas refinado**
- **Pruebas de Carga con [Patrón]**: [Descripción de las pruebas]
- **Pruebas de Consistencia**: [Descripción de las pruebas]
- **Pruebas de Trazabilidad**: [Descripción de las pruebas]
- **Pruebas de Recuperación**: [Descripción de las pruebas]

## **4. Plan de trabajo y tablero (10 puntos)**
- [ ] [Tarea del plan de trabajo]
- [ ] [Tarea del plan de trabajo]
- [ ] [Tarea del plan de trabajo]
- [ ] [Tarea del plan de trabajo]
- [ ] [Tarea del plan de trabajo]

## **5. Showcase (10 puntos)**
- [ ] [Evidencia del showcase]
- [ ] [Evidencia del showcase]
- [ ] [Evidencia del showcase]
- [ ] [Evidencia del showcase]
- [ ] [Evidencia del showcase]
- [ ] [Evidencia del showcase]
