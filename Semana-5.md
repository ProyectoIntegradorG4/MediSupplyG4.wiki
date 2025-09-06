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
- **Modelo de Nodos**: [Descripción del modelo]

***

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
- **Color**: Azul Claro (LightBlue)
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
- **Color**: Naranja (Orange)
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
- **Color**: Verde Claro (LightGreen)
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
- **Color**: Amarillo (Yellow)
- **Descripción**: Servicios gestionados de AWS
- **Servicios Incluidos**:
  - AWS API Gateway
  - AWS ElastiCache
  - AWS SQS/SNS
  - AWS Application Load Balancer
  - AWS X-Ray
  - AWS CloudWatch
- **Tácticas Aplicadas**:
  - Escalabilidad: Auto-scaling serverless
  - Disponibilidad: Multi-AZ deployment
  - Observabilidad: Distributed tracing + metrics

### <<database>> - Bases de Datos
- **Color**: Cian Claro (LightCyan)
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
- **Color**: Rosa (Pink)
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
- **Color**: Trigo (Wheat)
- **Descripción**: APIs y servicios de terceros
- **Servicios Incluidos**:
  - Google Maps API
  - APIs de verificación tributaria (DIAN/SUNAT)
- **Tácticas Aplicadas**:
  - Integración: Circuit breaker para tolerancia a fallos
  - Performance: Cache de resultados frecuentes

## Convenciones de Conectores

### Colores por Táctica Arquitectónica

- **Púrpura (#purple)**: Seguridad (HTTPS/TLS 1.3, OAuth 2.0)
- **Naranja (#orange)**: Autenticación y Autorización
- **Verde (#green)**: Rendimiento (Conectores optimizados para latencia)
- **Azul (#blue)**: Disponibilidad (Event-driven, asíncrono)
- **Marrón (#brown)**: Consistencia (SAGA Pattern)
- **Cian (#cyan)**: Persistencia WRITE (CQRS)
- **Magenta (#magenta)**: Persistencia READ (CQRS)
- **Amarillo (#yellow)**: Cache (Rendimiento tiempo real)
- **Verde azulado (#teal)**: Almacenamiento de objetos
- **Rojo (#red)**: Tolerancia a fallos / Manejo de errores
- **Gris (#gray)**: Observabilidad (Health checks)
- **Violeta (#violet)**: Trazado distribuido
- **Azul marino (#navy)**: Métricas de rendimiento

### Grosor de Líneas (thickness)

- **thickness=2**: Conectores estándar
- **thickness=3**: Conectores críticos para rendimiento o alta disponibilidad


[Ver Diagrama de Componentes MediSupply](http://www.plantuml.com/plantuml/svg/dLhDRkGs4hxhAPYvP5T69pCJB3POP8t8whRJWFjdMZtZpMQ21biggncpIGr9sUC9SjXdo1FiSGyvpIFunHOa9OfIIsqxFXWMVufV5JyMguh-NYeiLBcdQCOpe3pc-u8pO0fay8NQmHuGlfCZBZ3B8P0tX1LOu3tQulGc5xnaMSmf5qW9p6I11J3bZThZZpEG4kUGa4-0lddvqklC2e9U_SrlaJkSyJl2SdIDgOJWYmok2GEqciJhQ7vnEV76fZNGHDrJG09IXLbEVOoKC53t1I0kr8u7VPE_-owb19WQuQ8uFKM_1WWXTDRHxPBaEtL6Ip2zvvmfstv6SNeJ_DOl5nTab6C5T_X-KF32MlKPKlSa5Lo2k2Kf7CTx8G3Oim3VoT5Zady4IldTSwHcME4jbe-0ZU_nix2cHAGbKQEj07m3Ob3uah2RvyY5Zme4m_HHGrpj0Ai1oS6Nw9_w1yNHCaBZ2Lgk9ibalexYwSFlSziNA9w3se50lmO5Jczm3kX5Z0kCCa1B0HAOmYbv-CnU82nHKRKemjc6udipJw_kiAEVeeAI5AU4CtG5MpI3Z2HbKT3xdr67vLYYEzZYeZWYOiPl2Nr4o9vl2OLQZlb5c09nZLD0BwPHgO2fIc1iveBHXbX16rogtS4iROIKP3XRN5_h0sndSFlHB6GLGAECtx7HeKG7pOquaC2u0YGq-n2_zWqIXhKT7ZvRMrRWmz3qhm2d2htw5fsWzNq1IIf8eT098g--PV3Hik8gZYxGwwzUeIX29sWHbMg7Nd_rqlG1oypYGr3QPcsZcJryrllI1sYE5Ra5zFAhlxz69sZoiU2cipBZw9e8gL56yfwbYU82Lvx7mVcjZxlHSeekelNaAlhn2SpLewEhnEmPBiWWLQyIAzZwHysjjlUnq_ExxiJ4Z23ShENJIule-4OjerIxZRnD-zQVK2mLYN6wWzxr1LQmeMHF58X-Vb-0rESnMaujHxN2-tolZX-4QcmVzI_DQciiiRIZ6WmD0cCNn-hMchMwJQ-cdPtcg-Fw--GRBcwvKdoloTXiGnXMsrLlT0nC2Kp99vpnYecTZKMthsrpgNPVwr-Vq0bQOGN8g4fO_WG6pgRnQf5CLk-cyNIHF864bm-VSvAQF-UGyvHmOyrjAGa3ALkaDB-SX37V4sRPDMMtsk6AQZ8ndrpSRpA-nuHLqu_GSobuLgQAotvg5hRRiVEuf5k0Z0iOa2MrXoOWMiBS7psKTTYiRZKMHwJkj7UOaiomryDYvxgrRp4zNDlJqf6kTpLV1JVokEosq-orGHZMoBNlR9koOgp-6O_7cfTGS4dq7cltgRSR9RmKQSrI_UEB6q-Z-TV9stcqTjqjp_xRSOAzq_IoHfIOWdmoiUp40IOOIOznAbxD-gUdOlyKGhuZaWn2kDMTJsQYPmLYmG-IS0NKK11aTVjLqrAnxnsVG5wIlHx9Ay1sl0MeX0xM3Y0w0pOaF4HLcQa9FZm4JdtNUtIzDeaFRHU6nb0LVIizFEh6RrR9C5qlbhfpKIYo9v-QKx0g5PP_YhHBo4XMkGqkCX1FTuTsPZzdhAWdCA_nols26ZSz86mXFfGW5SwuG4bq4GqTennlk4Xtnpcy53m5oNsZ4AjA8NZw62cxDqo3lSsLLd3CkSW8C-T0mwyFJeutgUuwnEjCsmJ2VGWzixc1Gu2STRmpCWoWpV3-3Gh3nXXeJM1VS1tKKjz74wa4sPOACcI2DdHYoEy631o1vx3xakT4wZZDc9LMNq_tp6v-FwiQWKFah0wg9cTzJFj52LugsF12FGR9urk_9BErXELFzjXj8v56gK77tVWVpenELN1xeCF0GPam9I2lfsL0oIqSaDBzqRAoO-W0J8UX2OaFKFaMSiCUGz5c_Q7GCEptoXxZBpZFAQ35QhJcd4fqWcQNhZEYEHT4xRb4Fq0f7lxGol4_vzGZXYbnEuePflVFehqEd8GQ2aw5wNqImwPC0IKvi9HWFt8dMt8uiINNxKlVoCvUzE89mxCgFK06XOK1tdQSOwbqQdE2PfpbV7o65fVHqdKdIW3Uwz9bL1jmQ3Dwivpf_7mLJPBrwcsyVhkAJ2RrUAepPTS2WrIYJ5KfiCkzYMwlc-58nXE93oLHO6UFYI0voJ0gkB3-jBhLzgQ6gsrMtEJzXD1uapT9RoeDMjHcMyeZ4z7uyatlv8n-69msxr-FSKMkIMghPO-oxgoKlgxa46tx1gRu75ET1jGEoGFeZvnNABJREyUCbwhQ6js-kJOjXyZSwexIXtWo-g5nHDxgNRtTe8Cb-po2gpw2a4GgSmhrznZNfj6rt0u3wl8kUg4tP3LEthCbboeNaBovVC_-CYkf8gFett-rPKpR9JVP5lcbuHvnzI6B5CNoFLk1AO99SyrQkZhfAyW9PtQ5lPxs1F6T2j1x5jDIwjB82Z8Y3u0BtRf9JTpn1Cd9D-zPHFSu1ORj7OOMsrz0STa2_V2vGYs_sKXRaUkNxl5-cP_nagKWjA4vrVQ8EOEF9Z7gFGr5lhKpZX-32kzQl-FWL9CMKqjOPPlKiMbZdfPxxn1brNV_6T9sh0CwabLEtbZts1gLAIjBLk7szXSOGARDqvYcMeCpLd3ULwdmg5aVcmF57RlSwUkgwHF5fOSjnRozTX5vMmctOOq47tRVsTLtLYwgz1XDx2k6rRb-qXXstR5zJ45dzZ75LFeFtbTqTS0sRgh6Ng-iQtysRfdXml2nvqb5drDSo0qko75ELiWgODKMshQ1eD569HV0AKzDQR8fkUR03rVhwDHOlBDAZTSDgANrxSPYgtN5Mw9lYGpTezYKZJARDZUTwlxuVHeLnkbfTuukESxG6QPO4wFtdEy0KxNRf3j8RmPlsd-DLWFrzgn9i4nGwoTH7I4nvMLsXLMwwvMq1oNyy6TmjawO-dqMvNdk0-ZTxHbdkbm7FC6qjCObrWYzmzS2wzJgmEzePM7ehWVZ2MT6e_h2x-hNSbMvJbLIcoT9boBrAzFQCSUiZWez--8xA0zwXSlrTd5MEFoSoE7gHAN9P1cjel5YXTvDaxVHPHMAzZn3ZdxQaIm3zhCLwXvzWkRvfpEaKuT7GQUXCxmlbDL0uyLy4gyNgqc2zEjgF8qk9udkEAVbBnmLWh2K59Z-etuiGwFJrjl4w1JDcco5S1dKRugZq-hPmtj5T6tL-ul-hb-NcYQ_gj-qDkMjfgrT20c-jF7sA1Fa5XZ28jrLOJa4NWbdTEe5qvsgJQlF2oD7fruzowlTj82rszkLYk3BTapeJDj1vbsXFTYycp7ev6wZKtUpwiNQbrag7lxGoQaCl6HTpwXl44VQQBxGR-oB-IH1qUhDs-bw4gyVVfzFuoX1oyKAhH_-4w_DbwLpO393nGkT5pQs2yD7iw8m3EgyvKId8O4kng4bLlgkGoSwcGcYKl6HrBSGov6-cK1Ga39msM3GUMfhTYaCktNAC0oQ1BHQEj3_gmCwGZ4b1BtU_k6_sbP1DuQV657TfLrExEzS69gQyWXDP2g8ja2bx6gSe2QsHtM077WH8qWKnTEnLVqQ4yflGGokwlRSBLb5zc4OjC9_vCVvGSoPBAd2qYRWguV_7QG6mpRsMHY6jf3etGYLgbvcO1E2HbklK7c24f16woSgt0sWmd29bT1xrmd1MhkzKwhu69nZGaVNs3xXwzK4f6K1mcv-CDOdfdwPcb38CLFW0VaUM5RkwVy1)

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
