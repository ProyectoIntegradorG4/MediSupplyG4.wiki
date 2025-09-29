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

[Estrategia de pruebas Final.pdf](https://github.com/user-attachments/files/22586438/Estrategia.de.pruebas.Final.pdf)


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

#### **Atributo de Calidad: Latencia**

**Escenario 1: Generación de rutas de entrega**
- **Título del Escenario**: Cálculo óptimo de rutas de entrega con restricciones de productos
- **Fuente del Estímulo**: Usuario de MediSupply
- **Estímulo**: Solicitud de generación de rutas de entrega para vehículos con productos de cadena de frío
- **Artefacto**: Módulo de planificación de rutas del sistema
- **Respuesta**: El sistema calcula la ruta óptima automáticamente considerando restricciones de tipo de producto
- **Medida de la Respuesta**: En menos de 3 segundos el 99.95% de las veces
- **Ambiente**: En operación normal del sistema

**Escenario 2: Carga masiva de catálogos**
- **Título del Escenario**: Procesamiento rápido de carga de productos médicos
- **Fuente del Estímulo**: Usuario de MediSupply
- **Estímulo**: Carga de catálogo de productos (individual y masiva)
- **Artefacto**: Módulo de gestión de productos del sistema
- **Respuesta**: El sistema procesa y registra la información de productos en el inventario
- **Medida de la Respuesta**: En menos de 3 segundos el 99.95% de las veces
- **Ambiente**: En operación normal del sistema

**Escenario 3: Localización de productos en bodega**
- **Título del Escenario**: Búsqueda instantánea de ubicación de productos
- **Fuente del Estímulo**: Encargado de bodega
- **Estímulo**: Orden de preparación de pedido de un hospital
- **Artefacto**: Sistema de gestión de inventarios y localización
- **Respuesta**: El sistema muestra la ubicación exacta del producto para agilizar la preparación
- **Medida de la Respuesta**: Con una respuesta del sistema en menos de 1 segundo el 99.95% de las veces
- **Ambiente**: Durante la preparación de pedidos para cumplir entrega en menos de 24 horas

**Escenario 4: Registro de clientes institucionales**
- **Título del Escenario**: Validación automática y registro instantáneo de instituciones
- **Fuente del Estímulo**: Cliente institucional registrándose por primera vez
- **Estímulo**: Ingreso de datos básicos con número de identificación tributaria
- **Artefacto**: Módulo de registro de clientes institucionales con validación automática
- **Respuesta**: El sistema valida automáticamente el número de identificación tributaria y crea la cuenta activa inmediatamente
- **Medida de la Respuesta**: Con un tiempo menor a 1 segundo y el 99.95% de las veces
- **Ambiente**: Durante el proceso de auto-registro de nuevos clientes institucionales

**Escenario 5: Consulta de estado de pedidos**
- **Título del Escenario**: Consulta instantánea de estado de pedidos críticos
- **Fuente del Estímulo**: Cliente institucional
- **Estímulo**: Consulta del estado de un pedido de medicamentos desde aplicación móvil
- **Artefacto**: Sistema de gestión de pedidos y seguimiento
- **Respuesta**: El sistema muestra de inmediato el estado del pedido (recibido, en preparación, en tránsito, entregado o devuelto)
- **Medida de la Respuesta**: Con tiempo de respuesta menor a 1 segundo y el 99.95% de las veces
- **Ambiente**: Durante la planificación de cirugías y tratamientos que dependen de la llegada oportuna de insumos

#### **Atributo de Calidad: Disponibilidad**

**Escenario 1: Acceso durante horarios comerciales**
- **Título del Escenario**: Acceso continuo al sistema durante jornada laboral
- **Fuente del Estímulo**: Gerente de cuenta
- **Estímulo**: Ingreso al sistema en horario comercial desde dispositivo móvil
- **Artefacto**: Sistema completo de MediSupply
- **Respuesta**: El sistema permite ingresar sin interrupciones ni fallos para crear pedidos
- **Medida de la Respuesta**: Con una disponibilidad mínima mensual del 99.95%
- **Ambiente**: Durante horarios comerciales y jornada laboral

**Escenario 2: Funcionalidad de localización crítica**
- **Título del Escenario**: Operatividad continua de localización de productos
- **Fuente del Estímulo**: Usuario encargado de logística
- **Estímulo**: Necesidad de localizar un producto en bodega para preparar despacho
- **Artefacto**: Módulo de localización de productos en bodega de la aplicación web
- **Respuesta**: La funcionalidad de localización está operativa sin interrupción
- **Medida de la Respuesta**: En una disponibilidad superior o igual al 99.95% dentro del horario comercial
- **Ambiente**: Durante horario comercial con sistema desplegado en alta disponibilidad

#### **Atributo de Calidad: Escalabilidad**

**Escenario 1: Carga concurrente normal**
- **Título del Escenario**: Mantenimiento de operaciones bajo carga concurrente
- **Fuente del Estímulo**: Administrador de bodega
- **Estímulo**: 100 usuarios acceden de forma simultánea al sistema
- **Artefacto**: Sistema completo de MediSupply
- **Respuesta**: Todas las operaciones críticas funcionan normalmente
- **Medida de la Respuesta**: Manteniendo tiempos de respuesta menores a 3 segundos el 99.95% de las veces
- **Ambiente**: Sistema en condiciones normales de operación

**Escenario 2: Escalamiento geográfico**
- **Título del Escenario**: Escalamiento por expansión a nuevos países
- **Fuente del Estímulo**: Administrador del sistema
- **Estímulo**: Apertura de operaciones en un nuevo país con aumento de usuarios
- **Artefacto**: Sistema completo de MediSupply
- **Respuesta**: El sistema sigue respondiendo rápido sin afectar la experiencia de usuario
- **Medida de la Respuesta**: Soportando 100 usuarios concurrentes por país y con una disponibilidad del 99.95%
- **Ambiente**: Durante expansión geográfica y crecimiento de base de usuarios

**Escenario 3: Procesamiento masivo de pedidos**
- **Título del Escenario**: Procesamiento continuo durante campañas sanitarias
- **Fuente del Estímulo**: Múltiples hospitales y gerentes de cuenta
- **Estímulo**: Registro de múltiples pedidos simultáneos durante campañas sanitarias
- **Artefacto**: Módulo de procesamiento de pedidos
- **Respuesta**: El sistema procesa todos los pedidos de manera continua con confirmación inmediata
- **Medida de la Respuesta**: Con capacidad de procesar 100 pedidos por minuto de forma sostenida, sin pérdida de pedidos ni retrasos de confirmación el 99.95% de las veces
- **Ambiente**: Durante campañas sanitarias con demanda aumentada y 150 gerentes de cuenta generando órdenes concurrentemente

#### **Atributo de Calidad: Usabilidad**

**Escenario 1: Accesibilidad para usuarios con movilidad reducida**
- **Título del Escenario**: Navegación accesible mediante teclado
- **Fuente del Estímulo**: Usuario con movilidad reducida
- **Estímulo**: Navegación de la aplicación usando solo el teclado para acceder a formularios
- **Artefacto**: Interfaz de usuario de la aplicación web
- **Respuesta**: El foco es visible permitiendo completar tareas sin depender del mouse
- **Medida de la Respuesta**: Aplicando los estándares de accesibilidad WCAG 2.1 AA en el 100% de los casos
- **Ambiente**: Durante operación normal del sistema por usuarios con necesidades especiales

**Escenario 2: Soporte multilenguaje**
- **Título del Escenario**: Interfaz completamente traducida por idioma seleccionado
- **Fuente del Estímulo**: Administrador de laboratorio
- **Estímulo**: Ingreso al sistema y selección del idioma inglés
- **Artefacto**: Interfaz de usuario de la aplicación web
- **Respuesta**: Todos los menús, botones y mensajes se muestran en inglés
- **Medida de la Respuesta**: Mostrando traducciones completas en el 100% de las pantallas el 100% de las veces
- **Ambiente**: Durante operación normal con personal que maneja idioma inglés

#### **Atributo de Calidad: Seguridad**

**Escenario 1: Control de acceso y autenticación**
- **Título del Escenario**: Autenticación segura y validación de roles
- **Fuente del Estímulo**: Usuario del sistema web y/o móvil
- **Estímulo**: Inicio de sesión para cargar proveedores, consultar inventario o gestionar pedidos
- **Artefacto**: Módulo de autenticación y autorización del sistema
- **Respuesta**: Se requiere autenticación y validación por rol antes de permitir visualizar o modificar información
- **Medida de la Respuesta**: Prevención del 100% de accesos no autorizados o con privilegios indebidos
- **Ambiente**: Durante acceso a datos confidenciales y operaciones críticas

**Escenario 2: Creación controlada de cuentas**
- **Título del Escenario**: Validación y auditoría en creación de cuentas
- **Fuente del Estímulo**: Administrador de sistema
- **Estímulo**: Intento de creación de cuentas nuevas de vendedores/usuarios
- **Artefacto**: Módulo de gestión de usuarios y auditoría
- **Respuesta**: Todo intento de creación de cuentas requiere validación y registro en auditoría
- **Medida de la Respuesta**: Garantizando que solo usuarios verificados operen con privilegios correctos el 100% de las veces
- **Ambiente**: Durante creación de cuentas ante posibles intentos de creación de cuentas falsas o privilegiadas

#### **Atributo de Calidad: Integridad**

**Escenario 1: Protección de datos en operaciones críticas**
- **Título del Escenario**: Mecanismos de integridad en escritura y actualización
- **Fuente del Estímulo**: Usuario autorizado
- **Estímulo**: Registro o modificación de pedidos, ubicaciones de producto o datos de clientes
- **Artefacto**: Sistema de gestión de datos y trazabilidad
- **Respuesta**: Cada operación es protegida por mecanismos de integridad
- **Medida de la Respuesta**: Garantizando que ningún dato sea cambiado de forma inadvertida, maliciosa o sin trazabilidad el 100% de las veces
- **Ambiente**: Durante operaciones críticas con riesgo de errores o ataques que alteren información crítica

**Escenario 2: Trazabilidad y evidencia antirepudio**
- **Título del Escenario**: Evidencia irrefutable de acciones del sistema
- **Fuente del Estímulo**: Auditor o supervisor
- **Estímulo**: Revisión del historial de pedidos y registros
- **Artefacto**: Sistema de auditoría y trazabilidad
- **Respuesta**: Las acciones sobre el sistema son irrefutables, manteniendo evidencias (timestamp, usuario)
- **Medida de la Respuesta**: Evitando el repudio y asegurando la integridad y trazabilidad de todas las operaciones el 100% de las veces
- **Ambiente**: Durante auditorías ante posibles intentos de negar acciones previas o manipular evidencias

#### **Atributo de Calidad: Confidencialidad**

**Escenario 1: Aislamiento de sesiones en alta concurrencia**
- **Título del Escenario**: Protección de datos en procesamiento concurrente
- **Fuente del Estímulo**: Administrador
- **Estímulo**: Procesamiento de consultas o carga masiva de catálogos, productos y clientes
- **Artefacto**: Sistema de gestión de sesiones y acceso a datos
- **Respuesta**: El sistema garantiza el aislamiento de cada sesión
- **Medida de la Respuesta**: Evitando la exposición de información privada y obtención de privilegios no autorizados el 100% de las veces
- **Ambiente**: En condiciones de alta concurrencia con riesgo de acceso cruzado a datos

**Escenario 2: Restricción de acceso a datos por usuario**
- **Título del Escenario**: Control de acceso a información por rol/institución
- **Fuente del Estímulo**: Gerente de cuenta
- **Estímulo**: Consulta de reportes de ventas e inventario
- **Artefacto**: Módulo de reportes y control de acceso
- **Respuesta**: El sistema muestra solamente los datos asignados al usuario/institución
- **Medida de la Respuesta**: Protegiendo la confidencialidad de información comercial y médica, evitando acceso a datos de otras instituciones el 100% de las veces
- **Ambiente**: Durante operación normal con múltiples instituciones en el sistema

**Escenario 3: Cifrado de información crítica**
- **Título del Escenario**: Protección mediante cifrado de datos sensibles
- **Fuente del Estímulo**: Encargado de bodega o representante comercial
- **Estímulo**: Consulta de ubicación o estado de productos y pedidos
- **Artefacto**: Sistema de comunicación y almacenamiento de datos
- **Respuesta**: Todos los datos son transmitidos y almacenados cifrados (TLS)
- **Medida de la Respuesta**: Evitando la exposición o fuga de información privada por interceptación o acceso no autorizado el 100% de las veces
- **Ambiente**: Durante transmisión y almacenamiento de información que revela inventarios, clientes y patrones de compra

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

## **5. Presentación de prototipos (30 puntos)**
 
### [Prototipo Web] (https://www.figma.com/design/XyYELf0pRZBwut9XyN2GDQ/Dise%C3%B1o-Base?node-id=125-10605&t=Y8UpF8MPL6KvPhgG-0)

### [Prototipo Mobile](https://www.figma.com/design/XyYELf0pRZBwut9XyN2GDQ/Dise%C3%B1o-Base?t=5DbiiEnrxhNSkQfc-0)

## *6. Documento lecciones aprendidas (5 puntos)**

https://uniandes-miso.slack.com/files/U04LG2WFCBA/F09HR1PFGVA/quick_retrospective_grupo_4_proyecto_final_i.pdf?origin_team=T016SMWPSQ5&origin_channel=C099DMY7J1X

## **7. Plan de trabajo y tablero (5 puntos)**

[Tablero de trabajo](https://github.com/ProyectoIntegradorG4/MediSupplyG4/wiki/PlanDeTrabajoPorSprints)

[Tablero de HU](https://uniandes-team-4.atlassian.net/jira/software/projects/ECS/boards/1)

## **7. Showcase final (5 puntos)**
- [ ] [Evidencia del showcase final]
- [ ] [Evidencia del showcase final]

