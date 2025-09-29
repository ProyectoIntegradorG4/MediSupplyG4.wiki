# Semana 8 - Cierre del Proyecto y Entrega Final

## 1. Documento de arquitectura
#### **1.1. Vista Funcional**
>- **Modelo de Casos de Uso**: 
>Este modelo representa las interacciones principales entre los actores y el sistema MediSupply, mostrando las funcionalidades clave organizadas en módulos funcionales.
>   - **Actores por canal:** **Canal Móvil** (Gerentes de Cuenta y Clientes Institucionales) y **Canal Web** (Administradores de Compras, Ventas, Supervisores y Admin. Sistema), diferenciados por colores según su tipo de acceso.
>   - **Sistemas externos:** Proveedores, Sistema de Mapas y Sensores IoT, que proporcionan integraciones mediante APIs externas con patrones de resiliencia.
>   - **Casos de uso organizados:** Funcionalidades agrupadas por dominio (Autenticación, Gestión Comercial, Transacciones, Inventario, Operaciones) reflejando la arquitectura modular orientada a microservicios.
>   - **Escenarios críticos:** Incluye métricas de calidad específicas (99.95% disponibilidad, <3s latencia, 100 pedidos/min) como notas arquitectónicas.

[Ver Modelo de Casos de Uso](https://raw.githubusercontent.com/ProyectoIntegradorG4/MediSupplyG4/main/Arquitectura/vista-funcional/imagenes/casosdeuso.svg)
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

[Ver Modelo de Actividades](https://raw.githubusercontent.com/ProyectoIntegradorG4/MediSupplyG4/main/Arquitectura/vista-funcional/imagenes/ModelodeActividades.svg)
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

[Ver Modelo de Estados](https://raw.githubusercontent.com/ProyectoIntegradorG4/MediSupplyG4/main/Arquitectura/vista-funcional/imagenes/estados-pedido-event-sourcing.svg)
***
## **1.2 Vista de Despliegue**

### **Modelo de Componentes**
Representa la **organización estructural** y responsabilidades principales de los componentes.

[Ver Modelo de Componentes](https://raw.githubusercontent.com/ProyectoIntegradorG4/MediSupplyG4/main/Arquitectura/vista-despliegue/imagenes/ModeloComponentes.svg)
***

### **Modelo de Nodos**
Documenta la **distribución física/virtual** de componentes y las estrategias de alta disponibilidad Multi-AZ ha implementar en AWS.

[Ver Modelo de Nodos](https://raw.githubusercontent.com/ProyectoIntegradorG4/MediSupplyG4/main/Arquitectura/vista-despliegue/imagenes/ModeloNodos.svg)

***
### **Modelo de Conectores**
Especifica los **protocolos de comunicación** e interfaces de integración.

[Ver Modelo de Conectores](https://raw.githubusercontent.com/ProyectoIntegradorG4/MediSupplyG4/main/Arquitectura/vista-despliegue/imagenes/ModeloConectores.svg)

***
## Decisiones Arquitectónicas Vista de Despliegue

### **1. Arquitectura por Capas**
- **Presentación**: Aplicaciones cliente (Web React 18 + Móvil React Native 0.72)
- **API Gateway**: AWS API Gateway como punto de entrada único
- **Lógica de Negocio**: 5 microservicios organizados por dominios DDD
- **Infraestructura**: Servicios AWS Multi-AZ con persistencia PostgreSQL

### **2. Estrategia Multi-AZ Serverless**
- **Despliegue**: AWS ECS Fargate en 2 Zonas de Disponibilidad (us-east-1a/1b)
- **Base de Datos**: AWS RDS PostgreSQL Multi-AZ con failover automático
- **Cache**: ElastiCache Redis Cluster Multi-AZ
- **Mensajería**: AWS SQS/SNS distribuido entre AZs

### **3. Patrones de Comunicación**
- **HTTP/REST**: Protocolo principal cliente-servidor con JSON
- **Event-Driven**: SQS/SNS para arquitectura dirigida por eventos
- **WebSockets**: Comunicación tiempo real para actualizaciones de inventario

### **4. Estrategias de Resiliencia**
- **SAGA Pattern**: Transacciones distribuidas con compensación automática
- **Circuit Breaker**: Tolerancia a fallos en APIs externas Mocks (Google Maps, DIAN/SUNAT)
- **Connection Pooling**: PgBouncer para optimización de recursos de BD
- **Cache Distribuido**: Redis Cache-Aside + Write-Through para latencia <1s

### **5. Observabilidad Cross-Cutting**
- **Monitoreo**: AWS CloudWatch para métricas de infraestructura
- **Logs**: CloudWatch Logs para agregación centralizada
- **Health Checks**: ALB + ECS para monitoreo de salud

## Cumplimiento de ASRs 

| ASR | Componentes | Nodos | Conectores | Implementación |
|-----|-------------|-------|------------|----------------|
| **ASR-001** (Disponibilidad ≥99.95%) | SAGA + Event Bus | Multi-AZ + Auto-failover | Message Queues + Circuit Breaker | Redundancia + Compensación |
| **ASR-002** (Latencia <1s/<3s) | Cache Redis + API Gateway | ElastiCache Cluster | HTTP/2 + Cache | Protocolos optimizados |
| **ASR-003** (Escalabilidad 100→400) | Microservicios DDD | ECS Fargate Auto-scaling | Connection Pool + Load Balance | Escalabilidad horizontal |
| **ASR-004** (Seguridad MFA) | JWT | TLS 1.3 + VPC + WAF | HTTPS + Token validation | Seguridad end-to-end |
| **ASR-005** (Integración Externa) | Circuit Breaker | External API nodes | Circuit Breaker + Retry | Tolerancia a fallos |
| **ASR-006** (Confidencialidad) | Event Sourcing | RDS Encryption + Security Groups | TLS + Audit logs | Encriptación + Auditabilidad |

## Convenciones Visuales de los diagramas

### **Códigos de Color por Responsabilidad**
| Color | Responsabilidad | Ejemplos |
|-------|-----------------|----------|
| **Azul Claro** | Cliente/Interfaces | Aplicaciones, HTTP/REST, Regiones |
| **Verde Claro** | Lógica de Negocio | Microservicios, gRPC, Zonas AZ |
| **Naranja** | Gateway/Routing | API Gateway, Message Queues, Compute |
| **Amarillo** | Servicios AWS | Servicios gestionados, Cache |
| **Cian Claro** | Persistencia | Bases de datos, Database pools |
| **Rosa** | Mensajería/Eventos | Event streams, Messaging nodes |
| **Trigo** | Servicios Externos | APIs externas, External connectors |
| **Lavanda** | Tiempo Real | WebSockets, Client devices |

### **Estereotipos**
- **Componentes**: `<<client-app>>`, `<<microservice>>`, `<<api-gateway>>`, `<<aws-service>>`
- **Nodos**: `<<region>>`, `<<availability-zone>>`, `<<compute-node>>`, `<<database-node>>`
- **Conectores**: `<<http_rest>>`, `<<grpc_streaming>>`, `<<message_queue>>`, `<<websocket>>`
- **Artefactos**: `<<container>>`, `<<database>>`, `<<queue>>`

### **Patrones de Conexión**
- **Líneas sólidas**: Comunicación síncrona principal
- **Líneas con estereotipos**: Patrones específicos (circuit-breaker, saga-pattern, etc.)
- **Agrupación together**: Elementos relacionados lógicamente
- **Separadores hidden**: Control de layout sin conectores visibles

***

### **1.3. Vista de información**

#### Objetivos de la Vista
- **Latencia**: Acceso a datos <1s para consultas, <3s para operaciones complejas
- **Disponibilidad**: 99.95% durante horas comerciales
- **Escalabilidad**: Soporte para 100 usuarios concurrentes, 100 pedidos/minuto
- **Trazabilidad**: Auditoría completa de todas las transacciones
- **Integridad**: Consistencia de datos críticos del negocio

### Modelo de Datos

Diseño del esquema de base de datos PostgreSQL implementando patrones **Domain-Driven Design (DDD)**, **CQRS** y **Event Sourcing** para garantizar la integridad, trazabilidad y performance de los datos críticos del negocio.

### Componentes Principales
- **Dominio de Usuarios**: Gestión de perfiles, autenticación y sesiones
- **Dominio de Productos**: Catálogo, categorías y metadatos de productos
- **Dominio de Pedidos**: Gestión completa del ciclo de vida de pedidos
- **Dominio de Inventario**: Control de stock y movimientos
- **Value Objects**: Objetos de valor para Money, ContactInfo, Address
- **Read Models**: Vistas materializadas optimizadas para consultas

### Patrones Implementados
- **DDD**: Agregados claramente definidos con consistencia transaccional
- **CQRS**: Separación de comandos (write) y consultas (read)
- **Event Sourcing**: Trazabilidad completa mediante eventos inmutables
- **Repository Pattern**: Acceso a datos desacoplado de la lógica de negocio

### Beneficios ASR
- **ASR-006 (Trazabilidad)**: Auditoría completa via Event Sourcing
- **ASR-004 (Seguridad)**: Encriptación de datos sensibles
- **ASR-002 (Performance)**: Read Models optimizados para consultas frecuentes

[Ver Modelo de Datos](https://raw.githubusercontent.com/ProyectoIntegradorG4/MediSupplyG4/main/Arquitectura/vista-informacion/imagenes/ModeloDatos.svg)
***

- **Modelo de Flujos de Control**: 
Se documenta el flujo de información y control de decisiones para el proceso.

- **Patrón SAGA**: Orquestación de transacciones distribuidas
- **Event Sourcing**: Persistencia de eventos de dominio
- **CQRS**: Actualización de read models
- **Compensación**: Manejo automático de fallos

### Características Técnicas
- **Timeouts**: 30 segundos para transacciones SAGA
- **Compensación**: <5 segundos para rollback automático
- **Cache TTL**: 5 minutos para inventario, 1 hora para estados
- **Performance**: <1s consultas, <3s operaciones complejas

[Ver Modelo de Flujo de Control](https://raw.githubusercontent.com/ProyectoIntegradorG4/MediSupplyG4/main/Arquitectura/vista-informacion/imagenes/FlujoControlProcesamiento.svg)
*** 

- **Estructuras de Datos**: 
Arquitectura de almacenamiento optimizada para AWS, definiendo estructuras de **Redis Cache**, **PostgreSQL Tables** y **S3 Documents** con estrategias de indexación y organización para garantizar acceso sub-segundo a la información.

### Componentes de Cache (Redis)
- **SessionCache**: Tokens JWT y metadatos de sesión (TTL: 4h)
- **ProductCache**: Detalles de productos y stock (TTL: 30min)
- **OrderStateCache**: Estados actuales de pedidos (TTL: 1h)
- **InventoryCache**: Stock disponible y reservado (TTL: 5min)
- **RouteCache**: Rutas optimizadas por zona (TTL: 2h)

### Estructura PostgreSQL
- **MainTables**: Entidades principales del dominio
- **AuditTables**: Logs de eventos y movimientos
- **ReadModels**: Vistas materializadas para reportes
- **Indexes**: Optimización para consultas frecuentes y búsquedas

### Organización S3
- **DocumentBuckets**: 4 buckets por ambiente (documents, images, reports, backups)
- **DocumentStructure**: Jerarquía por fecha y tipo de contenido
- **FileTypes**: PDF, WebP optimizado, Excel, dumps comprimidos

### Optimizaciones
- **Indexación**: B-tree para rangos, GIN para texto completo
- **TTL Diferenciado**: Basado en frecuencia de acceso y criticidad
- **Organización S3**: Particionamiento por fecha para lifecycle policies

[Ver Modelo de Estructuras de Datos](https://raw.githubusercontent.com/ProyectoIntegradorG4/MediSupplyG4/main/Arquitectura/vista-informacion/imagenes/ModeloEstructurasDatos.svg)
***

- **Estrategia de Replicación**: 
Estrategia **Multi-AZ** para garantizar alta disponibilidad (99.95%) mediante replicación sincrónica de PostgreSQL, replicación asíncrona de Redis y replicación cross-region de S3, cumpliendo con los objetivos de **RTO: 4 horas** y **RPO: 15 minutos**.

### Distribución Multi-AZ
- **AZ-1a (Primary)**: RDS Master + Redis Master + ECS Primary
- **AZ-1b (Standby)**: RDS Standby + Redis Replica + ECS Secondary
- **Cross-Region**: Backups automatizados y disaster recovery

### Patrones de Replicación

#### Database Replication
- **Patrón**: Master-Standby
- **Modo**: Síncrono
- **Failover**: Automático <60s
- **Consistencia**: Fuerte

#### Cache Replication
- **Patrón**: Master-Replica
- **Modo**: Asíncrono
- **Failover**: Manual/Automático
- **Consistencia**: Eventual

#### Storage Replication
- **Patrón**: Cross-Region
- **Modo**: Asíncrono
- **Sincronización**: Tiempo real
- **Versionado**: Habilitado

### Estrategia de Backup
- **Automated**: RDS snapshots diarios, S3 versioning
- **Manual**: Snapshots pre-deployment, configuración
- **Retention**: 7 días automated, 30 días manual
- **DR Testing**: Mensual automatizado

[Ver Estrategia de Replicacion](https://raw.githubusercontent.com/ProyectoIntegradorG4/MediSupplyG4/main/Arquitectura/vista-informacion/imagenes/EstrategiaReplicacion.svg)
***

## Decisiones Arquitectónicas

### 1. Stack Tecnológico Simplificado
**Decisión**: Adoptar arquitectura AWS básica sin servicios complejos
- **PostgreSQL RDS Multi-AZ**: Base de datos relacional principal
- **Redis ElastiCache**: Caching layer con replica de lectura
- **S3**: Almacenamiento de documentos con cross-region replication
- **ECS Fargate**: Contenedores serverless con load balancing

**Justificación**: Reducir complejidad operacional y costos, mantener expertise interno

### 2. Patrones de Datos
**Decisión**: Implementar CQRS simplificado sin Event Store dedicado
- **Write Models**: Entidades DDD en PostgreSQL
- **Read Models**: Vistas materializadas para reporting
- **Event Logging**: Tablas de auditoría en lugar de Event Store

**Justificación**: Balance entre trazabilidad y simplicidad de implementación

### 3. Estrategia de Cache
**Decisión**: Cache-Aside pattern con TTL diferenciado
- **Cache crítico**: 5 minutos (inventario)
- **Cache frecuente**: 30 minutos (productos)
- **Cache sesión**: 4 horas (autenticación)

**Justificación**: Optimizar performance sin comprometer consistencia

### 4. Backup y DR
**Decisión**: Multi-nivel con automatización
- **RTO**: 4 horas (acceptable para negocio)
- **RPO**: 15 minutos (pérdida mínima de datos)
- **Testing**: Automatizado mensual

**Justificación**: Balance costo-beneficio para disponibilidad requerida

## Cumplimiento de ASRs

| ASR | Requisito | Implementación | 
|-----|-----------|---------------|
| **ASR-001** | Disponibilidad 99.95% | Multi-AZ + Automated Failover + Health Checks | 
| **ASR-002** | Latencia <1s/<3s | Redis Cache + Read Models + Indexes Optimizados |
| **ASR-003** | Escalabilidad 100 users | ECS Auto Scaling + Redis Sharding + Read Replicas |
| **ASR-004** | Seguridad MFA | Encrypted Storage + JWT Sessions + Audit Logs | 
| **ASR-005** | Integración Externa | Circuit Breaker + API Gateway + Error Handling | 
| **ASR-006** | Trazabilidad | Event Logging + Audit Tables + Immutable Records |

***

### **1.4. Patrones de Diseño**

### Patrón: Microservicios con API Gateway
- **Razonamiento:** Permite independencia de cada módulo (Inventario, Órdenes, Ruteo, etc.), escalabilidad y resiliencia. El API Gateway centraliza seguridad y enrutamiento.  
- **Relación con ASRs:**
  - Escalabilidad → despliegue independiente de cada servicio.  
  - Seguridad → autenticación/autorización centralizadas.  
  - Disponibilidad → resiliencia por aislamiento de fallas.  
- **Implementación:** API Gateway que expone endpoints hacia servicios en EKS, con balanceo de carga y políticas de seguridad perimetral. 

### Patrón: Backend for Frontend
- **Razonamiento:** Debido a que tenemos múltiples clientes diferentes tanto mobile como web, se usa el Gateway como transformador para cada uno de los clientes.  
- **Relación con ASRs:**
  - Disponibilidad → permite que un servicio aparte se encarge de orquestar y disponibilizar la data para los servicios cliente.  
- **Implementación:** Usando el mismo API Gateway se implementa la lógica para organizar la data para los clientes agnóstico a cada servicio.  

### Patrón: Event-Driven Architecture (EDA) / Event Bus
- **Razonamiento:** Los servicios publican y consumen eventos (p. ej. `OrdenConfirmada`, `InventarioReservado`), lo que reduce acoplamiento y facilita consistencia eventual.  
- **Relación con ASRs:**
  - Consistencia eventual en operaciones distribuidas.  
  - Escalabilidad en escenarios de alto volumen de órdenes.  
- **Implementación:** Kafka / SNS-SQS como bus de eventos, con patrón Outbox para confiabilidad en la publicación.  


### Patrón: CQS (Command Query Separation)
- **Razonamiento:** Separar comandos.  
- **Relación con ASRs:**
  - Seguridad → separación de operaciones a nivel más atómica para garantizar la integridad y el determinismo de las operaciones.  
- **Implementación:** Separación a nivel de 


### Patrón: Saga Pattern (Orquestación de transacciones distribuidas)
- **Razonamiento:** Los procesos como *crear pedido → reservar inventario → planificar ruta → notificar cliente* involucran múltiples servicios; las sagas aseguran compensación en caso de fallos.  
- **Relación con ASRs:**
  - Resiliencia ante fallas parciales.  
  - Consistencia distribuida.  
- **Implementación:** Orquestación con un coordinador de saga (p. ej. Temporal.io o implementación custom en el bus de eventos).  


### Patrón: Circuit Breaker
- **Razonamiento:** Protege al sistema cuando fallan servicios externos (ej. pasarelas de pago o servicios de mapas).  
- **Relación con ASRs:**
  - Disponibilidad y tolerancia a fallos.  
  - Evita cascadas de errores.  
- **Implementación:** Configuración en los microservicios vía librerías de resiliencia (p. ej. Resilience4j en Node/Java, AWS SDK retries).  

---

## **2. Documento de estrategia de pruebas final (20 puntos)**

### **2.1. Documento de estrategia de pruebas final que incluye componentes a probar, alcance de las pruebas, tipos de pruebas y frameworks (20 puntos)**

#### **Componentes a Probar**

- **Frontend Web**: validación de módulos principales desarrollados en React, incluyendo login y registro de usuarios, gestión de proveedores y productos (carga individual y masiva), registro de vendedores, consultas de inventario y generación de reportes. Se probarán flujos de navegación, formularios, validaciones de campos obligatorios, roles de acceso, accesibilidad básica (WCAG AA) e internacionalización (ES/EN).

- **Aplicación Móvil**: pruebas sobre la app en React Native que cubren login, registro de clientes institucionales, creación y consulta de pedidos, registro de visitas, carga de evidencias multimedia y navegación entre pantallas. Se validará la usabilidad (botones, menús, flujos de interacción), rendimiento en dispositivos físicos (navegación <2s) y accesibilidad.

- **Backend**: validación de los servicios construidos en FastAPI, que soportan la lógica de negocio de autenticación, autorización, pedidos, inventario y rutas. Se probarán controladores, servicios de dominio, manejo de eventos con patrones arquitectónicos (Event Sourcing, CQRS, SAGA, Circuit Breaker), así como la correcta aplicación de reglas de negocio.

- **APIs**: pruebas de integración y consumo de APIs internas y externas. Se validará la comunicación entre servicios web/móvil con el backend, la correcta exposición de endpoints REST, el cumplimiento de contratos de entrada/salida, manejo de errores, concurrencia (≥100 pedidos/min con picos de 400).

- **Base de Datos**: validación de la consistencia y persistencia de datos en las operaciones críticas: registro de clientes, proveedores y productos; almacenamiento de pedidos; inventario y rutas de entrega. Se probarán integridad referencial, auditoría de eventos (append-only en event sourcing), consultas de alto volumen con tiempos ≤2s y rollbacks en caso de fallos dentro de SAGA.


#### **Alcance de las Pruebas**

- **Pruebas Unitarias**: validan de manera aislada las funciones y componentes desarrollados en backend (FastAPI), frontend (React) y móvil (React Native). Su alcance incluye la verificación de la lógica de negocio básica (ej. login, validaciones de formularios, cálculos de inventario, creación de pedidos) y la cobertura progresiva de código en cada sprint. Estas pruebas se ejecutan en CI/CD como parte de los pipelines y aseguran que los módulos individuales funcionen correctamente antes de integrarse.

- **Pruebas de Integración**: verifican la correcta interacción entre módulos y servicios que dependen entre sí, como la relación login → registro → pedidos → rutas. Incluyen pruebas de APIs, validación de dependencias entre HU (ej. registro proveedores antes de carga de productos) y comunicación con componentes externos (mock de APIs, bases de datos). Su alcance está orientado a confirmar que los servicios funcionan en conjunto, respetando los patrones arquitectónicos definidos (CQRS, SAGA).

- **Pruebas de Sistema**: evalúan el sistema completo en un ambiente controlado, validando tanto flujos E2E (ej. creación de pedido desde el cliente hasta la generación de ruta logística) como los atributos de calidad definidos: latencia en consultas (≤2s), generación de rutas (≤5s), concurrencia en pedidos (≥100/min con picos de 400), disponibilidad y seguridad básica. El objetivo es asegurar que el sistema cumple con los requisitos funcionales y no funcionales definidos en el proyecto MediSupply.

- **Pruebas de Aceptación**: pruebas orientadas al usuario final (UAT), para validar que las HU implementadas satisfacen las necesidades del negocio. Su alcance incluye la demostración de funcionalidades completas por sprint  y la validación de criterios de aceptación en cada historia de usuario. 

- **Pruebas de Regresión**: se enfocan en verificar que nuevas funcionalidades incorporadas no afectan negativamente las ya implementadas. Su alcance cubre reejecución de pruebas unitarias, integración y E2E en todos los módulos (web, móvil y backend). Incluyen validación de seguridad (SAST/DAST), performance y compatibilidad. En la última semana del plan (Semana 8), se consolidan en una regresión total para garantizar que el sistema completo (26 HU) está operativo y libre de defectos críticos antes de la entrega final.

#### **Tipos de Pruebas**
- **Pruebas Manuales**: se enfocan en la validación exploratoria y de usabilidad de las funcionalidades desarrolladas. Incluyen la verificación de flujos de negocio críticos (ej. registro de clientes, creación de pedidos, consultas de inventario), pruebas de validación de formularios, navegación en la aplicación móvil y pruebas de aceptación

- **Pruebas Automáticas**: comprenden pruebas unitarias, de integración y de extremo a extremo (E2E), ejecutadas de manera continua en los pipelines CI/CD. Permiten validar la lógica de negocio en backend (FastAPI), frontend (React) y móvil (React Native), así como asegurar la no regresión de funcionalidades ya liberadas.

- **Pruebas de Rendimiento**: validan que el sistema cumpla con los tiempos de respuesta definidos en los requisitos de calidad: consultas ≤2s, generación de rutas ≤5s, navegación móvil <2s y procesamiento concurrente de ≥100 pedidos/min con picos de hasta 400. Incluyen pruebas de carga, estrés y concurrencia sobre APIs y flujos críticos.

- **Pruebas de Usabilidad**: evalúan la facilidad de uso e interacción del usuario con las aplicaciones web y móvil. Incluyen validación de diseño de interfaz, consistencia de menús y botones, accesibilidad básica (WCAG nivel AA) y experiencia de usuario en la navegación.

- **Pruebas de Seguridad**: verifican la protección de datos y la resistencia frente a vulnerabilidades comunes. Incluyen validación de autenticación, autorización basada en roles, pruebas estáticas y dinámicas (SAST/DAST), encriptación de credenciales, y pruebas de ataque comunes como SQL Injection, XSS y CSRF.

- **Pruebas de Internacionalización**: aseguran que el sistema pueda ser usado en diferentes idiomas y configuraciones regionales. Incluyen validación de traducciones en la aplicación web y móvil (ES/EN), soporte para formatos locales (fechas, monedas) y pruebas de compatibilidad cultural en la interfaz de usuario.

#### **Frameworks y Herramientas** 

- **Framework de Pruebas**: se utilizarán frameworks especializados para cada stack tecnológico con el fin de asegurar cobertura unitaria, integración y E2E. En backend se empleará pytest para pruebas unitarias y de integración sobre FastAPI. Se complementa con SonarQube para el análisis de calidad, métricas de cobertura y detección temprana de vulnerabilidades.

- **Framework Web**: para el frontend desarrollado en React, se usarán Jest y React Testing Library (RTL) en pruebas unitarias y de componentes. Las pruebas E2E en la aplicación web se realizarán con Cypress, validando flujos críticos como login, registro, carga de productos y consultas de inventario.

- **Framework Móvil**: la aplicación móvil en React Native se probará con Jest y React Native Testing Library para unitarias y de integración de pantallas. Para pruebas E2E en dispositivos físicos o emuladores se empleará Detox, garantizando validación de navegación, rendimiento y usabilidad.

- **Ambiente Cloud**: se utilizarán ambientes de desarrollo, QA y preproducción desplegados en Azure Cloud, con integración a pipelines CI/CD (GitHub Actions). Estos ambientes permiten automatizar la ejecución de pruebas en cada push y asegurar la trazabilidad de los resultados.

- **Herramientas de Test**: 

   * pytest (unitarias e integración backend).
   * Jest + RTL (unitarias web y móvil).
   * Cypress (E2E web).
   * Detox (E2E móvil).
   * Postman/Newman (pruebas de APIs).
   * JMeter/Gatling (pruebas de rendimiento, carga y estrés).
   * Browser DevTools (validación de performance en frontend).
   * SonarQube (análisis de calidad, cobertura y seguridad).

## **3. Documento de escenarios de calidad final (20 puntos)**

### **3.1. Documento de escenarios de calidad final que incluye al menos dos escenarios de calidad por cada requisito definido (20 puntos)**

#### **Requisito 1: [Descripción del requisito]**
- **Escenario 1**: [Descripción del escenario final]
- **Escenario 2**: [Descripción del escenario final]

#### **Requisito 2: [Descripción del requisito]**
- **Escenario 1**: [Descripción del escenario final]
- **Escenario 2**: [Descripción del escenario final]

#### **Requisito 3: [Descripción del requisito]**
- **Escenario 1**: [Descripción del escenario final]
- **Escenario 2**: [Descripción del escenario final]

#### **Requisito 4: [Descripción del requisito]**
- **Escenario 1**: [Descripción del escenario final]
- **Escenario 2**: [Descripción del escenario final]

#### **Requisito 5: [Descripción del requisito]**
- **Escenario 1**: [Descripción del escenario final]
- **Escenario 2**: [Descripción del escenario final]

## **4. Documento de historias de usuario final (20 puntos)**

### **4.1. Documento de historias de usuario final que incluye historias de usuario web y móvil, historias de arquitectura y priorización (20 puntos)**

#### **Historias de Usuario Web**
- [**HU-WEB-001-Registro-Proveedores**](https://github.com/ProyectoIntegradorG4/MediSupplyG4/wiki/HU-WEB-001-Registro-Proveedores)
- [**HU-WEB-002-Listado-Proveedores**](https://github.com/ProyectoIntegradorG4/MediSupplyG4/wiki/HU-WEB-002-Listado-Proveedores)
- [**HU-WEB-003-Carga-Productos-Individual**](https://github.com/ProyectoIntegradorG4/MediSupplyG4/wiki/HU-WEB-003-Carga-Productos-Individual)
- [**HU-WEB-004-Carga-Productos-Masiva**](https://github.com/ProyectoIntegradorG4/MediSupplyG4/wiki/HU-WEB-004-Carga-Productos-Masiva)
- [**HU-WEB-005-Lista-Productos**](https://github.com/ProyectoIntegradorG4/MediSupplyG4/wiki/HU-WEB-005-Lista-Productos)
- [**HU-WEB-006-Registro-Vendedores**](https://github.com/ProyectoIntegradorG4/MediSupplyG4/wiki/HU-WEB-006-Registro-Vendedores)
- [**HU-WEB-007-Listar-Vendedores**](https://github.com/ProyectoIntegradorG4/MediSupplyG4/wiki/HU-WEB-007-Listar-Vendedores)
- [**HU-WEB-008-Creacion-Planes-Venta**](https://github.com/ProyectoIntegradorG4/MediSupplyG4/wiki/HU-WEB-008-Creacion-Planes-Venta)
- [**HU-WEB-009-Listado-Planes-Venta**](https://github.com/ProyectoIntegradorG4/MediSupplyG4/wiki/HU-WEB-009-Listado-Planes-Venta)
- [**HU-WEB-010-Consulta-Reportes-Vendedores**](https://github.com/ProyectoIntegradorG4/MediSupplyG4/wiki/HU-WEB-010-Consulta-Reportes-Vendedores)
- [**HU-WEB-011-Consulta-Localizacion-Productos-Bodegas**](https://github.com/ProyectoIntegradorG4/MediSupplyG4/wiki/HU-WEB-011-Consulta-Localizacion-Productos-Bodegas)
- [**HU-WEB-012-Generacion-Rutas-Entrega**](https://github.com/ProyectoIntegradorG4/MediSupplyG4/wiki/HU-WEB-012-Generacion-Rutas-Entrega)
- [**HU-WEB-013-Login-Usuario-Web**](https://github.com/ProyectoIntegradorG4/MediSupplyG4/wiki/HU-WEB-013-Login-Usuario-Web)
- [**HU-WEB-014-Sistema-Autenticacion**](https://github.com/ProyectoIntegradorG4/MediSupplyG4/wiki/HU-WEB-014-Sistema-Autenticacion)
- [**HU-WEB-015-Sistema-Autorizacion**](https://github.com/ProyectoIntegradorG4/MediSupplyG4/wiki/HU-WEB-015-Sistema-Autorizacion)


#### **Historias de Usuario Móvil**

- [HU-MOV-001  - Ingreso App Movil](https://uniandes-team-4.atlassian.net/browse/ECS-57)
- [HU-MOV-002 - Consulta de clientes](https://uniandes-team-4.atlassian.net/browse/ECS-34)
- [HU-MOV-003 - Consulta de Ruta de Visita](https://uniandes-team-4.atlassian.net/browse/ECS-17)
- [HU-MOV-004 - Registro de visitas a clientes](https://uniandes-team-4.atlassian.net/browse/ECS-21)
- [HU-MOV-005 - Creación de Pedidos en Línea](https://uniandes-team-4.atlassian.net/browse/ECS-63)
- [HU-MOV-006 - Cargar Evidencia Foto/Video y Redactar Comentario](https://uniandes-team-4.atlassian.net/browse/ECS-58)
- [HU-MOV-007 - Registro de Cliente](https://uniandes-team-4.atlassian.net/browse/ECS-49)
- [HU-MOV-008 - Creación de Pedido](https://uniandes-team-4.atlassian.net/browse/ECS-59)
- [HU-MOV-009 - Consulta de Estados de Pedidos](https://uniandes-team-4.atlassian.net/browse/ECS-60)
- [HU-MOV-010 - Consulta de Entregas Programadas](https://uniandes-team-4.atlassian.net/browse/ECS-61)

#### **Historias de Arquitectura**
- **HU-A1**: [Descripción de la historia de arquitectura final]
- **HU-A2**: [Descripción de la historia de arquitectura final]
- **HU-A3**: [Descripción de la historia de arquitectura final]
- **HU-A4**: [Descripción de la historia de arquitectura final]
- **HU-A5**: [Descripción de la historia de arquitectura final]

#### **Priorización Final**
- **Prioridad ALTA (Must Have)**: [Lista de historias de prioridad alta]
- **Prioridad MEDIA (Should Have)**: [Lista de historias de prioridad media]
- **Prioridad BAJA (Could Have)**: [Lista de historias de prioridad baja]

## **5. Plan de trabajo y tablero (5 puntos)**

https://github.com/ProyectoIntegradorG4/MediSupplyG4/wiki/PlanDeTrabajoPorSprints

- [ ] [Tarea del plan de trabajo final]

## **6. Showcase final (5 puntos)**
- [ ] [Evidencia del showcase final]
- [ ] [Evidencia del showcase final]

