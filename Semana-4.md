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

[Ver Modelo de Casos de Uso](http://www.plantuml.com/plantuml/svg/dLdDZkF64RxtKvJ7C7OjG8djn8SDDWjJLA_0G58h9AM9lGW6FMIDjhCKc-XkpcHip3KFaEIKoo8v1l1faIUOD_4J-162Rlw8-gF6gyFCYFogwwUhlwhg-KORhaovoI3XMkeKIot99-OjRX3udHvAnVCr4lrEv0LNV0C5JzxnDKRcFaDGc1YUhxCku9edxzPAbddgoqmgC8hdkk0ASqC-IV56v0ZZ8AH-7B0v65c0aN0jZP4RI8LTKSYSa6VWi_dhOB8CFJzu_CSSnXHyDcKXZM31GeY31RFFF3zcOKSzJunKy0C101ZjclBovKPUYmnVlOAfMByrewp42YTLYceVC-RgNGjvBNFJ2pZGTOVNZQA9GimFDLK8kyeMqD5pxFM15fvkHDxe-HQpJDuTAcf0hDhCFJr7tXwemRyQL3dFjXxn-qCz7LHbTWtgA3i6UI3T_LDAtjNxrnlmdYYTTgpV2YDCXX09RN33OOQfYCgYoEvX2Buz7P0YBBM4GYhmUS6rJTFVsmz4GHJJcHS1_LDCmpcBu7cqND0mOE7d5OJK9mSk3h0NjRzLxbuibBn5JAL2VG5SG_iTkfPt9HgJKuIPjSk9kRzEYs2khGO8PEpWWOntmG-4F7EkqOKNUcCMmeuNuAGYklWIVd3OEXA-D_UcC6EhO0e-coscD6Rmt0l3OEGreJ1oZUOjDkUqNTCTPXfLqhIDY_raU6CiKoYRVXsYQDxNRatG4WtQIFWbveOxA-kdrHFOPjI-j9y99ntasWXJ9aBcF7Chr6_iYttv1_Tppv75DF0ztpASywNQ43OAflJAMon-WLyjnSA5LnhCZKYujGjcybPatGZPJwanuHhXOYhNeiLm3Kl_QiecmVngnaR79K9S2ssKR5njn48w2Q8uPAtKG_lNCICdgAtzuCiDgaJmx8oXlinrcHck6hswKUnF0pgFQNHEBYmDRuN2PUn5lGvo1IkXHKTc5KH1LwhVmTZMCvxOFK1TEMTjFkMUGgvWWQb8PQjmGSV1c4MdzsBhN93VsfnLGZR2mNn5vx4N1koqV8JhKcniE2NGt2XSRxsDw6GPp6nesJdbZQXbeBNY6vvkbw7pEAGJBxfQX6ponD0jb4nGyzgmMPaPiS5KyDFHusfjxRWLAUQ9uF1Q6ldhbKYn3GTT1MCwzmDlpuQ79_FNLyVuwvAEkkmrylx0dafUbtJq4SJbsM9bJqsXwY2x9_K3g0lTSQcLJP6EKFNzb4nK5gXkXPQgA-YUFbbmBotTc-sp9onW-KbRBjlAju_wdQrhtTRRflYr1VyfhEmsYMlx--C9sHup9LAUmZtuCZTAdkQvNVAE8jQUnuYTb91AV5y9X2FFRpbkvFc_a8rJtDco4pOswFq6n59Mo5QKZcs2dvLDoyJ8hkHuwSSiwZdYCEDQtFAM-RrmubtDl2XOUHzTTYxn-gIZdLA0URhhwOhEnqzmz4Z1cj38pZHd2jSYuxPmf5YTlZPCKszEJrQkGYg3-eYr8LsmiAkhFqoiGCNhqdNVFOIdgxFDwluoT4bFb25M6B5fCxXRfjaY3cR1T-ui7YNkceodthTi6TjHC8f3BvZ74Qne60U-DwtPs3MWmpTlHPfY_kVXAyVevB2Jx49sg9fqsh8kg6Q6hIqXdJfxwm7KznPUL1j1di6UGXY-WlqcaEoseSCtdpO3ZTMtqw6TGxOfTWvOzKFdK4q7T0xNRLn8joK-ehXf6_jXtHNxaNjzJp-us-Jq8tVxcBCHsBORdJstpSBkVjiZiLE_wvNSZDhO6B6pc2xjFW5R4-qvv0w_acxBq6VcQKY7CiyW3oZo3BvcHTBjJaxOU0RI4YNPRrRwrkk7xN4WsMjZ-XRkHUsm8zbfSePlFgskCngtR2z0dXtUFv3jhK6hWTyVIQipk3gbgik4GyIEgVOAuH3IFOijcSvPx4NWXNzS1Z7rOpOF_2sRvjAWkncKDvsXcGm6dRk5mO0iDRyMcUk_4YMr7XOPDpTIRSZhCgzcT_TItjna8aVoMoYuqAX1Nly5ZRYL1FCKhB9QPNqBAMzQyczKNjBHO42YY05k2eMQAy4pykB5hrvy_HcybSfbIDBq7YJ4TPbLPSyEE0a7XMjdqBxAgikKD_jSE1ZGoATpcrlWXq4S-EntWm6nusGY7Z_aK5GZ9M0EsUEFENBIp6qWjabh16uA2GfvHgRSL4FKozzeaDj6W8o5BcGkcbXMNlKPQhFuX86TDjTQUG-yxM8VF-Jaoo---0nktRxKRYXX1-Yra9eqpGPF4gnlsPJCK1ElJ8MHwl57TyDLlTPz1cvPUZ1OXCodaLSb8CoMqpYOqN7WkN2wvXFRyVB6ZfVscoIxi-gcdLN917CNEckzGhldUTf4SiyaDqhK5ksKcS70blh8zZ7WhRpvTzwuigVPGcmcxs8xUHFREOgRDhR6RgtY6R7N6Ur1u2dc77Iv4RcxpkdOr4wupF9MtSeiPqqdbU7QOgj3O3D_7pO4tujOP6_Tbn4R30WP33mxcg6khqHpdbatVdx_p_-1UmEpnm-t8eCXB7LfCr83BxBMXOrxItv-__u_DVuIhq-1x_0Qm6B_NMEhUN1O_NRzl6kD8SKCTCMNvAT__RT6KtUpAM7OJ90QgijEgU7vJ2RlFhV--3B7oYNho4z_-pk4cDK6k35qQFzFOjFG_gDaE8G8xRrr1RWLkkIPYqNYheTjFAkm4l8DvccvoVuF)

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

[Ver Modelo de Actividades](http://www.plantuml.com/plantuml/svg/jLZDRkD64hxpAGfP1B45E9OzwqoaqJgXIThXGg8qfEm0Ym235jcIEsvsCzrD1VPYWBti0BacXmLs5mWI8062P4xp27eJFy4-mgARFo8zucIoFpu9PFLNLLzzNLNqnr8XeVAKmeGdc798CDYn8ckIe0HBE828I8LJ11ESa2ZFCdfhoHl2CYHG2WiKtwm4prdYSCe5A86Op930J3Mia05Kj_1d2m3WxC6Xtvr_U3uujujtN2HObCy_S1wVF7RDytFELFdq-EZuv7XWFMyuo91GH17EkZnuZywFpztNFHmD7d_W7Z_qq7T__zW-ifvRbYAAujtK326oBsoO8QMmODOsX7ViZ98OnMJpYi5aysfDw3jbN8PiysleCn8J9C0Hk3ITuOGa_8bvpRZ28CZgMWsXrviJd6OSwEPbIXJkzORmg2-1C8N54jqLU5U8aWG9YB3KQ3jX-0rcyCTFvnh1GV7rvYUWF4PKPzg8_m8f_2MwDVdE_2hsOOXZiY028av9J5IUxF8nBcBKPzUOybXpfTqTzViWEJrC2Ml7Q-SACrNnjGlIrtcAF5DSQDYOY3WdYXiQO8aevRA0z9Z85VgL0CyGHIp6A2dHa5WX3HLgjK385uGze2F2OarYOkfVr4X-nlOSpaL2cC7HGjYlUQeh-y1YLpGpfCJc5TC1JCKNEPQg54D2f19aaPC45QWNc6611FXk9zZbfUzgfBb0TsX1DBy9P2RYge8h3Oi4U6lC53T8p_p0TtpRdJvf5yP5YilV9CgJVZ-Li3RdJHRc55d2tjNs6SHS21mhzD4-g6lCO4zkNkuRI-DUtmTHkeMP5xY-5yoz9xL1EmXFAfGOAVWipHLQK6miCPKOzXXl08SulaPtDVOMSUYbH94s9w7dV6B_gIR5c4ruoPqGN40ZfQsDL3mh_BE4BD-W8vzfPqWGNil6uKpcrEXNyVXc5-NbdGrnGgJE-NHmyYwWc62Xj2PxlGf3lnmTcNBCk5GhWQEduxeQ1XzS8ZFEo8BYZag4M6AnrfAhW-qgmndbN-JOrE54WcefeujdFxZoWhaT-jDdeHTvuLMBxJP-z3JIs1vJ0gyGh910J94xL5wE7TNkz1LCdxb-D9i6_jcu8QkXlU32a5zVBlttdxU1BN2iSaI9LbwXLd3imF76hNIxT6YVJSDvo_BvhjYw9qw7UXiIUqsxMo-_fk8nNsrUIjsyQnNF15y9b6f7HR5swNYQAPAIkp9WtRIDd6swueAeb0Ckpcf9xvXz4kBDTpJEAQybNIcZSfzqjXVEbaJe-2hJ1rUu7Ua5vcP2Li5g_yrcTZ6BO6_2uvjEwNd1FFGkx6UpS7eHsXFRjJj57XYH1roHfQacPrX2bilhjnDvvUdS7ezzztyhukrCIpFCP9bz-wwydb68rrZ8YhVHaGJ1ATKxuvlb_EPEsQXb4OmOmfWiYkcuerNjM5ACTLtGHdSO-sTUQBlJDrtC7UPFtZwVtyAwepSLkcDaTRKBPpgPUK7qVsWOhTlyNxICjrcWTdJCQN3kXvCwhtOvRQVUUxGqosswFVUws1fxymxKvXPb5iHYUU90wasZdMOtfpMNLVVft7Nhr0kOQiKtmw-Weh7FOPRe49QK8qNOge2YU6cGNC_n8t_pJG1s-FJIdtlEVFDDu3ls4Cgbi_X-YKYQKTDmz1xr6TCzz_wVVwstro8GTxkEmkHgDjIMzt_vtcpdrOqpNnNb0bBj008Z2gDZ2NkVN1vCfbS7_Vx9OR__uNvrlDJ3Da6zShA4OARm_OklPuB7M2AMyFiNNtjiJL3vowWnuGtSGOrPlZMWhIuFjo3nAYSfCI8mpRiwVzIlpxUQd0Pfz0j0kUBfvZizzBIUIPr-GTrayzKyz1qx0jS3nzQDs6qnDaOAivWWY4kgPD4PzmQ3zq_UtNzWn3FZM4-28OmUFJ2hLhX2f4Eu_-g7mU1zlHHUSw5ZWfYdMCG4qUA0Wp8K5xRwWwpGajGVPI2vL9WLTzEODaaectVTpXjfMzPxy0Vzfo_fbHSu_ZJm8hYSZ8l75iKhp19OSALuQlLwJRDUpx9wFO_YL1T43dizw_xlFnUVoOVwr06OoSFX5fQ4GO8fB6d-ERVkV_d7zcCS3i0khps7p4Y6M_T_Uw7bc93YnG7CSbtqH7-RniIaOVthssz_X9c-mfMHlH9vLfOwum84rXJBgX5O8pszXhUOKlxbwIZM_oyOBYYARqv7YrCzkn6C3XUdeqFpwdHqgErFDJ3ZgfhfQlDJp4YCf6Nf90k6BEjZp98yfVy6)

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
---
[Ver Diagrama de Componentes MediSupply](http://www.plantuml.com/plantuml/svg/dLhDRkGs4hxhAPYvP5T69pCJB3POP8t8whRJWFjdMZtZpMQ21biggncpIGr9sUC9SjXdo1FiSGyvpIFunHOa9OfIIsqxFXWMVufV5JyMguh-NYeiLBcdQCOpe3pc-u8pO0fay8NQmHuGlfCZBZ3B8P0tX1LOu3tQulGc5xnaMSmf5qW9p6I11J3bZThZZpEG4kUGa4-0lddvqklC2e9U_SrlaJkSyJl2SdIDgOJWYmok2GEqciJhQ7vnEV76fZNGHDrJG09IXLbEVOoKC53t1I0kr8u7VPE_-owb19WQuQ8uFKM_1WWXTDRHxPBaEtL6Ip2zvvmfstv6SNeJ_DOl5nTab6C5T_X-KF32MlKPKlSa5Lo2k2Kf7CTx8G3Oim3VoT5Zady4IldTSwHcME4jbe-0ZU_nix2cHAGbKQEj07m3Ob3uah2RvyY5Zme4m_HHGrpj0Ai1oS6Nw9_w1yNHCaBZ2Lgk9ibalexYwSFlSziNA9w3se50lmO5Jczm3kX5Z0kCCa1B0HAOmYbv-CnU82nHKRKemjc6udipJw_kiAEVeeAI5AU4CtG5MpI3Z2HbKT3xdr67vLYYEzZYeZWYOiPl2Nr4o9vl2OLQZlb5c09nZLD0BwPHgO2fIc1iveBHXbX16rogtS4iROIKP3XRN5_h0sndSFlHB6GLGAECtx7HeKG7pOquaC2u0YGq-n2_zWqIXhKT7ZvRMrRWmz3qhm2d2htw5fsWzNq1IIf8eT098g--PV3Hik8gZYxGwwzUeIX29sWHbMg7Nd_rqlG1oypYGr3QPcsZcJryrllI1sYE5Ra5zFAhlxz69sZoiU2cipBZw9e8gL56yfwbYU82Lvx7mVcjZxlHSeekelNaAlhn2SpLewEhnEmPBiWWLQyIAzZwHysjjlUnq_ExxiJ4Z23ShENJIule-4OjerIxZRnD-zQVK2mLYN6wWzxr1LQmeMHF58X-Vb-0rESnMaujHxN2-tolZX-4QcmVzI_DQciiiRIZ6WmD0cCNn-hMchMwJQ-cdPtcg-Fw--GRBcwvKdoloTXiGnXMsrLlT0nC2Kp99vpnYecTZKMthsrpgNPVwr-Vq0bQOGN8g4fO_WG6pgRnQf5CLk-cyNIHF864bm-VSvAQF-UGyvHmOyrjAGa3ALkaDB-SX37V4sRPDMMtsk6AQZ8ndrpSRpA-nuHLqu_GSobuLgQAotvg5hRRiVEuf5k0Z0iOa2MrXoOWMiBS7psKTTYiRZKMHwJkj7UOaiomryDYvxgrRp4zNDlJqf6kTpLV1JVokEosq-orGHZMoBNlR9koOgp-6O_7cfTGS4dq7cltgRSR9RmKQSrI_UEB6q-Z-TV9stcqTjqjp_xRSOAzq_IoHfIOWdmoiUp40IOOIOznAbxD-gUdOlyKGhuZaWn2kDMTJsQYPmLYmG-IS0NKK11aTVjLqrAnxnsVG5wIlHx9Ay1sl0MeX0xM3Y0w0pOaF4HLcQa9FZm4JdtNUtIzDeaFRHU6nb0LVIizFEh6RrR9C5qlbhfpKIYo9v-QKx0g5PP_YhHBo4XMkGqkCX1FTuTsPZzdhAWdCA_nols26ZSz86mXFfGW5SwuG4bq4GqTennlk4Xtnpcy53m5oNsZ4AjA8NZw62cxDqo3lSsLLd3CkSW8C-T0mwyFJeutgUuwnEjCsmJ2VGWzixc1Gu2STRmpCWoWpV3-3Gh3nXXeJM1VS1tKKjz74wa4sPOACcI2DdHYoEy631o1vx3xakT4wZZDc9LMNq_tp6v-FwiQWKFah0wg9cTzJFj52LugsF12FGR9urk_9BErXELFzjXj8v56gK77tVWVpenELN1xeCF0GPam9I2lfsL0oIqSaDBzqRAoO-W0J8UX2OaFKFaMSiCUGz5c_Q7GCEptoXxZBpZFAQ35QhJcd4fqWcQNhZEYEHT4xRb4Fq0f7lxGol4_vzGZXYbnEuePflVFehqEd8GQ2aw5wNqImwPC0IKvi9HWFt8dMt8uiINNxKlVoCvUzE89mxCgFK06XOK1tdQSOwbqQdE2PfpbV7o65fVHqdKdIW3Uwz9bL1jmQ3Dwivpf_7mLJPBrwcsyVhkAJ2RrUAepPTS2WrIYJ5KfiCkzYMwlc-58nXE93oLHO6UFYI0voJ0gkB3-jBhLzgQ6gsrMtEJzXD1uapT9RoeDMjHcMyeZ4z7uyatlv8n-69msxr-FSKMkIMghPO-oxgoKlgxa46tx1gRu75ET1jGEoGFeZvnNABJREyUCbwhQ6js-kJOjXyZSwexIXtWo-g5nHDxgNRtTe8Cb-po2gpw2a4GgSmhrznZNfj6rt0u3wl8kUg4tP3LEthCbboeNaBovVC_-CYkf8gFett-rPKpR9JVP5lcbuHvnzI6B5CNoFLk1AO99SyrQkZhfAyW9PtQ5lPxs1F6T2j1x5jDIwjB82Z8Y3u0BtRf9JTpn1Cd9D-zPHFSu1ORj7OOMsrz0STa2_V2vGYs_sKXRaUkNxl5-cP_nagKWjA4vrVQ8EOEF9Z7gFGr5lhKpZX-32kzQl-FWL9CMKqjOPPlKiMbZdfPxxn1brNV_6T9sh0CwabLEtbZts1gLAIjBLk7szXSOGARDqvYcMeCpLd3ULwdmg5aVcmF57RlSwUkgwHF5fOSjnRozTX5vMmctOOq47tRVsTLtLYwgz1XDx2k6rRb-qXXstR5zJ45dzZ75LFeFtbTqTS0sRgh6Ng-iQtysRfdXml2nvqb5drDSo0qko75ELiWgODKMshQ1eD569HV0AKzDQR8fkUR03rVhwDHOlBDAZTSDgANrxSPYgtN5Mw9lYGpTezYKZJARDZUTwlxuVHeLnkbfTuukESxG6QPO4wFtdEy0KxNRf3j8RmPlsd-DLWFrzgn9i4nGwoTH7I4nvMLsXLMwwvMq1oNyy6TmjawO-dqMvNdk0-ZTxHbdkbm7FC6qjCObrWYzmzS2wzJgmEzePM7ehWVZ2MT6e_h2x-hNSbMvJbLIcoT9boBrAzFQCSUiZWez--8xA0zwXSlrTd5MEFoSoE7gHAN9P1cjel5YXTvDaxVHPHMAzZn3ZdxQaIm3zhCLwXvzWkRvfpEaKuT7GQUXCxmlbDL0uyLy4gyNgqc2zEjgF8qk9udkEAVbBnmLWh2K59Z-etuiGwFJrjl4w1JDcco5S1dKRugZq-hPmtj5T6tL-ul-hb-NcYQ_gj-qDkMjfgrT20c-jF7sA1Fa5XZ28jrLOJa4NWbdTEe5qvsgJQlF2oD7fruzowlTj82rszkLYk3BTapeJDj1vbsXFTYycp7ev6wZKtUpwiNQbrag7lxGoQaCl6HTpwXl44VQQBxGR-oB-IH1qUhDs-bw4gyVVfzFuoX1oyKAhH_-4w_DbwLpO393nGkT5pQs2yD7iw8m3EgyvKId8O4kng4bLlgkGoSwcGcYKl6HrBSGov6-cK1Ga39msM3GUMfhTYaCktNAC0oQ1BHQEj3_gmCwGZ4b1BtU_k6_sbP1DuQV657TfLrExEzS69gQyWXDP2g8ja2bx6gSe2QsHtM077WH8qWKnTEnLVqQ4yflGGokwlRSBLb5zc4OjC9_vCVvGSoPBAd2qYRWguV_7QG6mpRsMHY6jf3etGYLgbvcO1E2HbklK7c24f16woSgt0sWmd29bT1xrmd1MhkzKwhu69nZGaVNs3xXwzK4f6K1mcv-CDOdfdwPcb38CLFW0VaUM5RkwVy1)

---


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


