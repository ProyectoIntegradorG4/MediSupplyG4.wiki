# Semana 4 - Modelos de Arquitectura y Patrones de Diseño

## **1. Hoja de trabajo con avance de los modelos de arquitectura, patrones detallados y experimento (70 puntos)**

### **1.1. Se incluyen los modelos de arquitectura (vista funcional, de despliegue y de información con sus respectivos modelos) (20 puntos)**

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

#### **Vista de Despliegue**
- **Modelo de Nodos**: [Descripción del modelo]
- **Modelo de Componentes**: [Descripción del modelo]
- **Modelo de Conectores**: [Descripción del modelo]

#### **Vista de Información**
- **Modelo de Datos**: [Descripción del modelo]
- **Modelo de Flujos de Control**: [Descripción del modelo]
- **Estructuras de Datos**: [Descripción del modelo]
- **Estrategia de Replicación**: [Descripción del modelo]

### **1.2. Se incluyen el diseño detallado de arquitectura con los patrones de diseño detallado. Se explica el razonamiento para la selección de dichos patrones y su relación con los ASRs del proyecto (30 puntos)**

### Patrón: Microservicios con API Gateway
- **Razonamiento:** Permite independencia de cada módulo (Inventario, Órdenes, Ruteo, etc.), escalabilidad y resiliencia. El API Gateway centraliza seguridad y enrutamiento.  
- **Relación con ASRs:**
  - Escalabilidad → despliegue independiente de cada servicio.  
  - Seguridad → autenticación/autorización centralizadas.  
  - Disponibilidad → resiliencia por aislamiento de fallas.  
- **Implementación:** AWS API Gateway expone endpoints hacia servicios en EKS, con balanceo de carga y políticas de seguridad perimetral.  

### Patrón: Event-Driven Architecture (EDA) / Event Bus
- **Razonamiento:** Los servicios publican y consumen eventos (p. ej. `OrdenConfirmada`, `InventarioReservado`), lo que reduce acoplamiento y facilita consistencia eventual.  
- **Relación con ASRs:**
  - Consistencia eventual en operaciones distribuidas.  
  - Escalabilidad en escenarios de alto volumen de órdenes.  
- **Implementación:** Kafka / SNS-SQS como bus de eventos, con patrón Outbox para confiabilidad en la publicación.  


### Patrón: CQRS (Command Query Responsibility Segregation)
- **Razonamiento:** Separar lectura y escritura en el dominio de pedidos e inventario permite optimizar consultas sin comprometer transacciones críticas.  
- **Relación con ASRs:**
  - Desempeño → consultas rápidas en vistas especializadas.  
  - Consistencia → comandos con transacciones atómicas, lecturas con consistencia eventual.  
- **Implementación:** PostgreSQL para escrituras críticas; MongoDB / vistas materializadas para consultas de reporting.  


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

### **1.3. Se proponen los experimentos de arquitectura, para validar o refutar las hipótesis de diseño. La propuesta incluye el propósito, respuesta esperada, tecnologías asociadas, interpretación de resultado y esfuerzo asociado (20 puntos)**

#### **Experimento 1: Validación de Diseño para Carga Masiva de Productos Médicos**
- [Experimento Carga Masiva de Productos Médicos](ExperimentoCargaMasivaProductos)

#### **Experimento 2: Experimento de Registro de Clientes Institucionales desde APP Móvil con Validación de Lista Blanca**
- [Experimento Registro Clientes](ExperimentoRegistroClientesInstitucionales)
- [Vista Arquitectura Registro Clientes](VistasArquitecturaRegistroClientes)

## **2. Refinamiento estrategia de pruebas (10 puntos)**

### **2.1. Documento de estrategia de pruebas refinado - si aplica (10 puntos)**
- **Pruebas de Carga**: [Descripción de las pruebas de carga]
- **Pruebas de Disponibilidad**: [Descripción de las pruebas de disponibilidad]
- **Pruebas de Escalabilidad**: [Descripción de las pruebas de escalabilidad]
- **Automatización**: [Descripción de la automatización]

## **3. Plan de trabajo y tablero (10 puntos)**
[Tablero de Actividades](https://uniandes-team-4.atlassian.net/jira/core/projects/PIDA/board?filter=&groupBy=status)<br>
[Tablero de HU](https://uniandes-team-4.atlassian.net/jira/software/projects/ECS/boards/1)


