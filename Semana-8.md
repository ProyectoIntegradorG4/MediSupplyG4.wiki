# Semana 8 - Cierre del Proyecto y Entrega Final

## 1. Documento de arquitectura
#### **1.1. Vista Funcional**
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

[Ver Modelo de Estados](http://www.plantuml.com/plantuml/svg/ZLZFRnkt4hxlNp5eKHHOGusR5oUnuHhTh5Qf05bMBAM7lZm8r2wj4EQI6vBhDYa2j9S2lRQtzfJUYhwSUdjN_IVvInw6NEvFsQWF1dOuGtwS-RuXgI-r8SgKEGUg3Sca7XKqOvaSqHigp4ZBKgLCR0DzpKH15CbXGzBhhPAbo6B9fGAZYD05KLIObfSsn53uFW00UDAB-7ZoU78yYToOL1bLbVrX_EZeqTZQ9rAOodh_y_j7zu-jDL9AVbkP7nmV7Huz2jws5XNoZZKdat_5u-6QaqaIHO_wQpu-UlZWy47mDWWCCvp2kSmebv1HI5oQ80Z-7Vu7HgCpc0gMCiA3mEsv-gnmEDj7NnFECY8o2KkgsUvlyH4G3RKLZLAq0yR4I0sND9K5uxYW3R3Mbj56s7yUpBufUpRhrvy9Ji1MNAwrTLhVsA2Cs1biOXNRlZGWhmRpdK0OZfDukfpkVfs7uGb4fQ72i9Iak5NOxDvfbf8N8WmJN0DTIbqInUIQUDTCulXKvAKX6qxHnx0SIPaNS03J1Hn0ndGXDJFiHc9fVAPnFmigCaQ5eSr6797NgQ8aau7TWXJ0cRYsY5Ux7-FLD8vm9GiBbXNPNuXOvZapm3mQM4XjjeekdyrycPi5RodqLE2akCbkhHjxE-wIQgfk74ECJAzjJ6EqjZkgtPjqZztwzoPi5Hq_rpQ_WcqulNCMNBqNoOGkhrXg4s9Z-oiDubWzvrevtqms6xo5S2qW0zB5KkYI6mA6qRoGe2ZX7SgrLamhtpsaAvJCoXJ5Tm0f4GP5GF6ZPkCUWCEyzi0zuV9LIIKKLBESQTCLWyjXdOO1fcfapJ8u0FfTmHH9KTnlWw2XeLM1aYdLbaLrefsGqN-TohpWrA2gkt4n4Id5Fd1dNGSIYY_E5yby6SKjuSjyzyvOjJjHDHhAA2OKrx5jeHPIWxcZf8MYsDNHlh1Ajf9ehCxOZeWqsmeRC9FRtNkDC6nGFJ2JMsRDGodjdRXlj9x3sGOzft1nrInx0WPou7veJQntHcuJmm3JW6mNwbM9L7NTTnazZJfigy1PHZ3RGZCoe1mpDE-m7ZyKnVwWYMyGNM1xyz8_6VXMAcPo2R8mB6Tl7CWEFbMQ9Wi3O3Vq9KjBBb6UKbYfAeHM6cBrqB09Svo86zQXDHKtJFfjoxxx7XrS4SvRvVa78d09dx4DLLK9I2EBLXVo0l0OE-nF1ApKxftGp3ZY9sA55orcPCyj4KRHBQcSggyXltlnpMSrMWMs6CdfbcHadL5jcF1Htcr0OEe6iBLUCPNVGU3MqWD-h1H9hvdOmjF5yjP6NcxirKAADKbDIJXxiuyegSHh7dAemsFieFOAj_PCsWknISVmcB7xSvNDYIXxw8Q9kFDYKs-cJMXaigU5Au-TiqjalqpTqziHjpAvYli7F8whcL-8Itf3bRssmW6GCcD6gjrxqX3Oe_k-dqkSE5ckel45JARpQ1Q6tLPKNT7y7kIUAlfqIx6-Oi8bEweneC_dXuUVu3FaZMrCRpsi9WKTPU6sgB2QjvffVNSE4roYTgg_XiBgnxU-tN7XGvjAf9LB_r2sXqNjFf1ObNb6refYEr9tYAoDOW-7_VgzxjGfJWVbhGT5Bl4wtbCOIJ68wdsdH2iTWsU3hogaDVTQW9hzDpaRQaiHnhs3x1vQ6idnASob8Hgl8nbDcRP0WQXN9JCqDRk_1Kk9Tlemia3C_g7HGGpHvRFdqrKIhtQ_pgTnr7z58DKHtO8OPSzXogbD2yda2Gv--E4FgC4p-zggto9I0oaAAhAH5ForzrrPZZUkblWsAxWxxnK9mnGjoep9zdprHKnxnmuD_CdLfODDx_bYbfmdyvLh3JNsc6J4lVwP8z8N5L6RfPnZytXoxeuTXCC154GPPfWKzjc5pbDXw5RX3jtt9JLKkFap-oRMTBlxdu12yjrxOqlbQhMHniZSTU-cMuRX-UxdrUKqZfQmkeo-YPvCPzDnD6vLm2Se9OKfyTAcVMwznunO30IeJXL39_GuFJhCwrmsC6qY-nYRQllTeTjNHB-4vLVHwFxHG-ynhjvWJPMFZpyxFggnT5kVxz7mkcc0mQVm1Vv1V37_Efd7qujvieJdvpDd3ZZTKf5L-GgmyVVSHZ2UHayle_C8nWcuzhqCmo08muJJt6Nh-Vdi90o33x_zvJfXzSC8k4R1xzbU7Npux-z-eFR8AAyQV_3XfrzWrMBG26AIRvZzeSMTqi4f_jvqyffoBhyzEqtnvvcJ3IVfzTdfviprbjDxcxFJUtRexFGU-f_1228X3N5j2CpkpzJ9Ei2jkmm4mPTKP6NE_my0)

***
## **1.2 Vista de Despliegue

### **Modelo de Componentes**
Representa la **organización estructural** y responsabilidades principales de los componentes.

[Ver Modelo de Componentes](https://www.plantuml.com/plantuml/svg/dLhDajis4hxpAH1Viiif9RPJMvjAEQfmA7bMLJEIBChZpSOf5KJsKB0XW0R06O-Z7FQI1qYUOAlsieUSNFi4yoRx95i0I12aACquFanP-6bytVZGw6xmEwcmKEMMeWkU0UKntnQS0LCWWy_K1hQ0y8qSS85P3e5yIrY11TwYDKxVveANB8ivvG8fWPaii02cl55R_Fu2fCGv9EG3eAyUF_OwiuAW9t_nM-G6P_o6i1nTOIeX-2o3Ay80BSRnCfgUdO-ziMaDD56t5920L66MKnyZ9GpKRG682xNXGT_aPyzIIe2f0IwAuH3z5224q6b7jtEIRzGfBS7qFkTCsVPJYjEtmS_zSd511ZbMS8Dl3mgUMQj-WjGjIGMN8Av92iVndWa0zac0R-JWFidV0wNyvbEaPbZXDPRtW8rlyITXJOb8Iw86Qm7uBOY3mkU4lVqKkV1UWM2Otck8Lnl0we3au7FqhVw7ucWUeT4OpHVZP3nTHl7axhUfxGiKpq5jGA2VWWAdRt4Ew56C2umoG7C14fZ2ARdxo1uXB55HjIZ2sOhYMpDFh-wmen-YWf8KfuGpz0hMw08oafH5GMz_H1sMOubkO8sBueY82tvDw3r2jdnDADHop1_258Whd09wD8bA1KnL0cCp5umsn0fQuL9jzcPf8wGamzdiwaeVO3k3sn_DGbO1DCZu3HliItJGt8Wz2OmhG4Ap3_4hto1XMDlXxgErPGK-34t_0d2gq9ElqGbQtXQGf88K2fqWykHh1kyjArx5qHbw-iKJ54Ne1CsYKctGqoyUcpvWcLdy49IsMTjeBku-wdtf0pJ5Ybm3Ulp5Nv-Y4pH-Nt3JMPbnS4M4r2WZUSlIH761Ay_ZuFpSnzreFa5dqNByAlh-0SpLewDNYTapN923L7sLMC7MFsfkjRsFdPxVT2ScPWJXPYsVNbf4npTg6QNQhEHrshV-c6AfI8pJ3VIkBx225ILRea3qy_iCf3wFqNnYEQeLtkPRTVmWL6Fxg7zkLbjYYQKTrM1e41YxE5QtrgpLRNerxUmqNntNtoVVS77DbU9RJSPc6yAmsgvwesDWIc1AFk2CLqpiR2owVcgRIxNvKl_vW4xG0Yj0HbN2yWSmy68IBsR9U74vYIUpv04aFB_xc9FK_7SAEKy9DzPSbv8maB95IlF7IHZnBM6MNHDshHskg2OJyvEBsrN6jvYmQleHUiu5pyfKSTbFpS9sEtOUbtGDa7411sH9xQ49Y9OmzvyUoZfiLhSQYoDITzebfYGpxFMmsBbkxMjCzzVsj7IawrtDLy6DF2wxxJHxRH26DNBjEzkch1Yh_ur68yrBABWaUe-r-zJRZH9UYhHcgVxdYnjDekcNoSjfj7JTBS_-yt62NMfwMIDAJ44-c5XsuW4c64dtSIfUNFHFJyNs8OIy998SX72jEn_CHCyAn88_IC85K4D1aDNjLqrBnRPtV09vIRPw9Ay0s_4Me18wMDk3w0pOa70VLMMc9lZm43ZrNU_HzTeathTT61f3LVIjzF2e6xzO98VfUZRNdRD2aItvq9o2HQcm_4EadKD6iifjS961UBWxj3FxEMD5FO1vZLVk5zIuwGF2Pk9T2LBXZ0kKH6VHeMEKunKNwUOuX-U2fo2vRnHYLIa4J-yZPVU6QR2tkT8AZZaN6M7c76ZuzS79yIhLNVjudMcRGBWFeMSsD_0G86STxumS1j1cUFy6XM5Z3BGai2su3cgfxwE9L8AiImKPCa4REZ7aTmCE785FOVSvpudKSPenAwr-FTmpk_dzh6e47Y9dTL0rEUjZsYzAy5B1YXVgFaWUt_ebcQqbB7-mnsuRYJHA7NJSZV_XpEXK1RTxEXmuA6Ec1EJrj0mekOOzKhh_jApi67e0fiFGXCHxg7mBkM7teMYpVbze6FPxPO_nPvpd5D1iCLXoJYKwGHVdhZEYEHT4RRb4VuDItFskbUD_pAb735FYTXGpJ6y_YVOwS1BgK70gJE-363PX2YZ9WQK4-v4xMPFzYIsvRb_wHdRseXTF69vMwG4oA2mCyBRZEPPAfpOdw8Apd8zEqUmychlkH0d0MrswZ6e37jgCtYndCds-YCR9Sl4oNhvSH2QJkZ_LcR0hWK4gKQQg5DZbtaItryrm9EE9nBkIAB2pHqIGd6GO5LnOVrhTQbjJmzKsAzxc_OJGU9CNIMyg3LhKQbtA8nFHwFn5x-IClZiuRTg_7kEAN97KLilkPTrfANrToJxQzWrCyNDCTHfGEoGFe3zoMg7GRkyvPhnKrTRezjMLQTb7vbPtbDx7az5tZIFoLk_gxGRjBTdd4Lpr4OGaKfbJg7-FS6qQNSljCA0kxw97UaCMe-GrctEfSW79Y_FNx4yN9LLa4FtZpxQCQRlaAbiZlpJS8wu-P96YMBvc2p15C6ckMKjN9tq1EU7Chh3LqnuWlbC1UirYMafT6bb0HkGUSA5RLwc9EnuWEVdgDOle5gV0iBt3q6pz1XINBT1t7olKygkLj1MvVkaUx-VvAIzP2a8RcbDjZvWpU6yIezxJKEHhE-FuCQZmBlKx3aurQJ6rX5MsIHsRDk9fkVKEKLRzxZz3sevrG4UooiaRwnvRep9bPSagt5w_WGF8j7aQqrHhSCOAplig5HurwsEpfxXZbpjzNJLzehZqiAMOjzSk8cyhuJQiaU33xZkx-ixAHPKUex5znR0wrqyQXrrtR1zJqAbzJ36L_htt5LqTi8shgh7NA-lQdurRBd1X-DZpfABFAIxa2XVaE2ShP1MmQWjjsu6WqKObPy0fJqrfiYcvvi3tL-ler5YyiqgDrmsefVNjncojTSLhec-93DsYs9IDCfisDvtgzlXz6XN6wMbtZiuvpj0ffbWJe_USRm1JjLcb6qZV7hnf_pvO7AYtPqs2PO9QFudg28afBxDNMAMRNabRKC8FVmxErWbJly-YFCzz0BsxVS6PBjS1Jp0jhN69DKBlyAN0EhNQypjQMJXqruFnX1T6e_h2x-hNSbMvJbLIcoT9boBrAzFQCSUiZWez--8xA0zwXSlrTd5MEFoSoE7gHAN9U1ujej5iWIudoSlel0f5UvuX1pziI9O1-z4ATOy-GVFyqndIgSEZeDFG6TuNocgWyMmwZfUpnJX1-dKrdaJduqHtFAVb6uuAGLXA2ao_gH_Bq63OUfiO3D55awqGBeFwJN4mh9uzl5T4rrQzl-ZVzUjIq-HNzPlMfhpLjBKB8S7dDjuUP89S0qDOf9igB8V0A-4CXbumtQdQjFgyC78mzEfPNksc1QpTtgvK19-tOq9dsWuoxmhjmURTZ44dTniCtSsg5sjVPgcu-rqdfpBmadKzexv176cZwKo_iS-cumH5YnSl9yjnlBpxRJg9emJDPmkqlFjdl3I_B9q3anagNkYyiB5T6DwR5OLXKESj9peD2NGn3isnqdSTEj79J12LYW-aleLOZlJD18A2b87B1eFEKrkpIs7OhLE6OT0aeDNIWVvM1tI4Oae8UhtjtR-qhO9k33ysehfBkvpOtxamD3Nb0HhBL11jWKhPnIX1JMoFwW0vy296a2YA9oEh-XKcb5-3EBYgstEtP1NPXs7G2l-H7-S7CMUof0fBcu0lxlwpbneSjh7FmZ2qXKJlHgXKzJ83cn0qsdg5oXEKW3HQFr3XRW0LXdEiXDwxJWZMsksDKiNxu3acT725xHE-Nar0MXOWxEO78trYwfUfCOKSCmKU45Tkc4qljRCqXsGqFjUlM6UBw2AgZWI5N4-g36QG1xjlKHZ6N2jURVAW-bZCPX_kWx4mHD_kWbqOZYcOP20CTs4u0asama0p3UPhcJ3SMS5ZdNO1LwJWibzU-yEJNVEH2iZQj--UwU_Hld4VQWsZ3oLzzgLk71e9hQ-nTjurKCsqNs8DfrXWzWRxCziLhLtxol3NDHzS3Iz1PD1QsOzjTdM4AlKXhcRRZwg6qHOBGYdt9pUvuEuKIv0k7_SNrXzF3ME2cJzpBuBVTJXMYz2VI0qNNBQKtW_QFUGslN0OpATGmwKWkGTTx-oosT8w2wjsz7-__8gIkuywADxPwtfUtobe0SRpxQQG2wx7_lk_pWNlx2KvifUa-PAb6VVBR-WIX7P_TDVoV_7YvSWRzckT7-tSHQCFpH942eBBUYImp1w68FWEM5PkwVy1)
***

### **Modelo de Nodos**
Documenta la **distribución física/virtual** de componentes y las estrategias de alta disponibilidad Multi-AZ ha implementar en AWS.

[Ver Modelo de Nodos](http://www.plantuml.com/plantuml/svg/dLfTSjj64dx7AJggsh935MHBYfsDokiA138AQ_bdWhQoUM4rWHOuqH03pmneqLkksZla1BllUSeHT9CzoTOC00eW0OdUFBYYGS_NFzD_qyCVbKQfinM7eOY8Yv68X7A-qKjQ4U0dvGg9IKoEkcL9YX9NiC3mDfOYIo9VS251IqnKYf8INQ5QuTsGbCAO0lQPuEpboyh7A6Lm-ggwefOOYKyiYU46kIBdcuXkM48mxVapRtGrw5LeEKj8Rr828VLIECupy4Lom-9COiX4GWeC7T2QQPIWn49IAXGBsVsV2KG4fDd7Z3IgghWiyJagTSqYlOJJchI9Y4XH2cVLHOd9hLayhovECBp5c2OOHKQLqpgAfXdTQO-pE5bHee7JZTuXk1Go8ZbRil0s8QNWT4UxKWEbIPBGB1KAtWy7kSA9EJhpEIALSaPnHZjQl7aZAMOYUViM_ka005pkdEM0nKjzoJEoNtyIYSxNBpc6j_aEAs6-saLvQuc_xF71DJAE2yQPthYVHKAFixoIHCd1F7FgVQQXMAMP9jVyrSfldFlpeRmAydrc4MfSe7g2czNEt-3XobdY1jqmN3x1wn_4kVXq4AChmIDAf8WQEArisB8aVfpRX2MtXob5b5hY1gMYnAKeRcTolIJK1t7nbo8K77NJKOMSKQBTYDOiVEIeS4r9HF8WTfDCfjpmgZ13gTaDXjeuOgAH9IGVzuj04_7MQFlI25swNIkonrb8NmdwCQEi7N78bDvCXMf3T9x1tyn_C1ftnm5qU-0F-htHh9SlE-OGuAZBbCd2cgs50j-U21t1_k6WWdnfdY-fGgfIMZZoKix28XbUqmAcXA6sK1Mpeu9Fj9XZcZwoUtZ_vvhn7016gDcQ6d1MOi4uRQ7iFoPPWpI72EAcngdJsPKlc7YTZlsMCphzAnp3R9DI44gMvkuzaIAMf1HRaztZ5MZZcnjJxjmR9fM6G4lK56_i9qeYAqQRK3jYr-KgDBSwOqswt0pmykJxCpY6tbqgx4TFRP8mq49YJ70CmRi1ArXVJG8u1l_-tojJXFg9fbYYPYAfIrdnasdlgd__-mYywm0cq_x8xq-yGSrPp9SfnLRKJBc4IhkdvcYszGiLf9AjK6xc-LhX9lQVaj6luv5d_B7R3oRZKV-oF-XtlIvu1Q_SPeRVho91KpcjaoRCrAq8emVMQ7WtrJHKW9_dfrXmtqhm06rKwVa1_8GoHatWyynKR_1oJwjLB5HmavFDmvniNaNUSUH97wvGqoVSc1OXzzW6zyMKnP_csyKvjk5bUWa1IHDqZmDcUda0taIAA0lrGP1fJdi0wjZau8CmRRO-0B6Vh2dHGcuEGcKbzG78WNVbmLY6Ir8cS4sLUWHPOOoDe5yUSwrfDu29K3gM5BmRm2IF2GE_sw0OC-U4Qbw4JgjlLH1FNvtSGI-9MK9Lr1r0iWJjlX1VYYm9oLeWeT2a1vW8mPjy8Lxaj8UQeCTHQUQR1Wcc535LjKAjRq85qX0ygNyEy_t9tJPSpUreN_ySRK_vHyKDtWKlWb5G5NAlvJ9LfrnxKjWy92PIXAQ0936yC-NSu9PrVHiDTk60I7YVHYPNDG4z1C3ZO2EXsGqBRIM0cKXPk0EKL0ZcsX2qOdK98nYGDWVH95F4F-vP_yl1vU3ogyl1ueboiFZwSd1vM3bOj7h1GCHCQHQgWz8OBwah6MVH5WmYqmJZLBCL-qoF9p5fQ0_0d4aCRusl7YAiBeWFaPLI8VMXmBAaFW3PdmuFmWpbgX7jQx9ue3695azcSPMJ7PB52qIOacq2dyxaY_ytzrOuDETUcHCyaNiB61WzdNSNNvTtAyPzFEy-PLvRtdsnIYbHUPfhoasshEUfiisrl0JvnePkp-HMrOY39T4UM6k-2thJ3ts_FmvinpqUUODUi9VhZ6cyr1hRwZ0G6C4bSZGbk3af8Q-ceGSzVYRaUWd-ai9Rw2LHAbZIT35RMhfvQEWQO89W03EIAvPOYPfQ9SNd-e5YL_-AOfKUUMgl2SXRT4hPF2uectIRccGzO2jcayj3FxIRKKooveQi62JizzYKwDBM7z0K5YrQk-nrIT0a4NtCI6cmwRavkrc2kSt9ijr8mJaCCwwPcrke9UkeyxaghdzDzkcACBDJpQaTjfe6OJzirVayAkXKqy5hr2m4JodI2lpkg141xUTsTNmkikWQTRXyyOixnKtpUOk58hakodUZHaFIqiIaBpYdiFcGLZdDF2nfcYp3b9PiaMcAm9GzbiGDI7SIDtDJw1hzPY1YyE9OKjpYBLp4SzmI5CQfNBaVKa7lbrblEXe7jVlsbH0nfznqCE6eRuHSmVEX26-_tRrsns5QltBN88QOAXjsPVnNKFPFOOMfccFA6W_WYaGeecejhqBLr8zBqhbQXqvp2tCGaCm9Ms0c7Cr0ogZNYf1Q6gFKmoda5igPitn6FoCPaXIgnSXwoMGqJr5kdJF7c4Yn9eg490NTlZTw4RmVURD7RQpnRgvolLMZdVCibC-5PjPJKJ9irz005edf8VbMVCqVZth-R3pjsLbWjnTC1ltUrVkU-G0JRpOTZxPro3nlvBD0SDz2BuhfXTyTEJiJGDTzQulE1HpzF9jDWXUpGG2d9-T7ZbcrNolfkw1wSNPauAibm7qBGnPAeSgJSAhx3Cx--AL4YwSJ_-X9-iKElVDiXwEHOK9ICQKf2Haw-nmDxjvD_QBQpXqv-tnhkyhMvSAK2OosJPdJmgv-Axuecx295DgCrTlurHkwXctEixobSRkIhIa1JuPBfYdKcQGMKVRllHT5cUh-lKsE_PwjkiUSWQrltg-b8QpZxjcupOJ19WchEu-SkhqQJM47flLTphDoF5gyK_RkDCa4LPjQPNOi_HwclM1sr6AuMfnlTmHZRs8vZnyANeHH2qQzAbx0qKCnRRFztXPRTBUMBqR6BVmgJOMny_bZXznCkyqwtcWyy_o-pIqsxVZz8F_Bcxvxtv_r_DdzxwE-xsrJZnsNeuBHgTFfbDFcqbCw7SSBpIJSBQzENKgvs9ZUnGdOoXoh7Gg8bFBpH0x33nF72wRkovUdy7ndUF333oS_lFhBjyvs83uwXPEJdI5sHQWpfzEf30ew7SVK3vBSl0jlBw3AyJ8jN1KYD_Nj65BSk2b9DrDKY78EptlcUtdqLH7EZ0XxHrEHujoOfXjKpJ94G-K67DTKYwUVa76n9WblNhzKS0oUt-zkpN4C-V-zhd0_jmROYS8Ay--SJYTuPruNWb7GwJZjgQHB2aEHSboPkY7W6Bg3Ts0kQ7i2d5K4-Cu8i9TmAXAySZgTIW7fT1nx3-3bFU0OJ4VlcFkl-JEaH4lax3D6ec1yjcNyNONnAyEuKaigB5-RSz-zLNSwbWUvdcAHUN-vbaoJErjAaSLBPu1vCO4tfoi5YfHDBri9dbU-g-hnlpPYr79PhOf_w8sAW3A_CSYZXbDizY-4rcALFpOvdSuUiGl3SRSt69jGjC-2dOvZ5Al-S24YiByskUXqd3VcLoKNsvyVl0Luyy8ilQtsHUxsJSYx3gfRx0y2QdkQXdCksBbUFIuBcFoPlmQnqqcvLbZmx_yqowBAtZpPrxRkNfzSk4H5q4KjLB4nVwolCwoEIrom1rvGc_Vp6ktUvCA5eHb3_4Ro_WyiXIjUjEjSTjvRNQYyp9RDMDDPULAJQHZt3cpxZBrZleUcqRK9YnBJk1Oxjy_KZOQpU_9BDbnsYotRT-ZQbd94OdXmBAsWZ0OJrDBMsVugvMGoDnRkzjz__MURqYx0uneXghk5eV2P33EcuL8ItfAyW9dW9D56qWroBfGbisa90f59SxUx02-BpFtt_Wy4uqESDEPm3n5yKOvJYxQR5m5gOpCFCSVvaP8eM_7_0G00)

***
### **Modelo de Conectores**
Especifica los **protocolos de comunicación** e interfaces de integración.

[Ver Modelo de Conectores](http://www.plantuml.com/plantuml/svg/bLXTSkCs4dxdAJfvcLqdhiaacIIhSboXQSPHOaaSKOcJsjfIGM2RGaG1702onqcbQY-mbzZtUSeHV9CzoHO0KWB_PCSl5XjVTt_TR3IQ-4Pf8lLkMy14P5Y8I72aMaXKmGTwZLi4SgzEXIGynq1j62-995jO4Rh9fTZnB1A5aA0buQea4hdsK5loRe9AaHnJzXl2gzUVU8jPoLeIjIQPk6SyXrjIA0m-oF2MSOHv72t2wTLrx64Bnb4_b0X2whK8WXSG2NxByfqab0cE2WmEy8vf8a69bSHIA4RPuvySCWJKxEqEDL4-NSQZWYXrmpAzXgzyQbnagB24JrzxGadunWW_zv5KR4l1aUjKFnG84gacF2_yv36kKTuIYWv2cQIDzOJG3San8Lbcal7ADnzAAUuNQqOt79M2L-sbRmNNBjcVj99I1wuqIXIQbKB1ZvDhboTwUEqzFC_ErbgNIubAdv_3xm40m4Mh0gvPljONnGxjgg7Xv1S5eHkd8MI6qaalYTnOy1_z_d9PqgNI4icMyVouqok9o9_jrQ47t6vTjIxVxd27WrvdRZSyrsC57t2P4KrMHE6o5A8u7cZqG9uVfmKF-AI4hd5PIg45FUBq5omASVyiZrUYo91BaGsvn3lakdgZWmuJnZVF2n2njE0XR-yqIawA9IdPeBURDHBzB7VHskI9wC6NU8yh9UW6ZsmFSeSyG_aiVybEbeLnrjTNpiuKoZj6X-ipB1Z5mQtuHx_Hd6Yy9m_7Ap3LYCLVjRoIOeDoqF24AVqm5sh8Pl02lZP_4CqcoMmQJnTn2ibyF8t6INWTfsxLDZjI4eWAXbnZi2S0_wn4S8EhVu6VFgBW7bTBQjVxD2QFVzwnegEq5IjMOArNUxvo6VJjXCcu5XiZXnmJ1QHaoqgmDv5QBqmeY8Hin52lc1OUxZHopQXhwXrsPAVNoqeoP2B1Z6L2TNHj4JwbFEPcCnF9H4UVsIKX7_fipEJR7IfDCY4X3Q_2ZhOYELaAITUej2HQo9x4J34Nb8aXRjSYVtolJ78wrWkHCxEYdeflZgMG6hlPaNQ1yNnleUOtvhUI6DOxgdUI-9Qh2GWkx3OmDlSRmfHITU8ucQztGHGQDfT42mM9K3gNcBwvxh0gtP9QPgj63Pic3tFCM5yW6LDBUmoO40xPZMtZ5AfJn4Ba1SA4b0h-DX5qy_UEpTn2bbjIghx4AhWSXzENwO_JS35aGfDtTMQLl--dSRIOpUCKlbiiafVpE5rKctxVWk73SJsv6io7q1nPY0BxI0LteA2X6YRZEIfzkojw5CqlSuuqLI8cwOxf2ubaWx97ZJh0SkKGlU7ayoGw4idLF8cCvSumPB9jP0FXf3KqgKxu8IFxn_qiq4lpCeP9F4t3x-Fvut_28uGdo1Nv5IKZncDxcFAgVOXuU1NEzjkV2JvWnlO9pqO_vuimZSt_ot0nIu-mDXlDRZBZhJsE4GNPQeXlz6QUNX9DGafH3QdJjr8zJJOAe-_Y8oJjRZOUEhERSM5bGqb5fPZW4y99xYgrpuHogAU9nZ_5q-FvZEqHODFHclg80YSPe6erKx6JbF7ycBwgCBqauvyNyNnwdA9hSzP5SrGqBch90Cih58MWf62_sK_DVYCvYYToUHDVfBFeX_XOBrimt9PYZiHkON_ATAEBUnnozFDuDXsQbImcJ49uDQf79ZWzhuSLinmSHYCuFJrlDz363DG7Q3vQH6lasNFuTBHtV7hU6e8i5K_H6jhtvFg7C-yFFesLvbZJMEfEB3wppqOGYUsEryCMZCrREZrGDEnUk4QU8P122v38CxOrQH51mx7rrshSpSS1HXs9nVLqxwx88VlcgdsCdu-WRjoFxmc4wl4zfr9mOeFhHj1juXr90rUDDit70w-3cURZ0FEEnEAwivqVuUiH92WLKnevPKDnDVfyVyfRlTpNiEkDKQo1xIpx_BuOWPlMRArxLUoSjhhxG3Lq6dXBhzeuXy6lez51-1o_785jpr3tPqks_ssqctmtrwqstbBeAv-cnj5qVZNgcMWjtKwPk0ItHhNMioFSFHIw8hV16vs_yUJMlJavw7nH_4LdFHEpoy4_Hk0E3p2d1xW3fgzk-awH7bcDhJzwXo2TJ-FzSVHJF8tSWMHk7Tr1L62EF8ELq5fiGPehXk3af0C-XSdiChwUsK5fVuAUd0J1oSd2NcHc28URwz79IN1cRgX7-ql9Su2pbqPqxdr3XCbO-K1xDUWXRLVV3zCLqjtcUQZw--wDcKyRzimLd0Uyh6P3I8GeAfoxOlD0hW_KWtk5CbTT7gRQXvPOXR1tMJwaAXSRO_MvLLEhRg8yz0skKlioRR6SQhP5azg4Q6clqcrslLFG9FX___ulfDL98KQ7h7viqsQNzoU96BMozB6BGLcO2PdnVEI-LG-ncpMlXaS7cdQftjWZgBx5eFeOWu_0n1kOod855WJV8Czss-B_)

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

[Ver Modelo de Datos](http://www.plantuml.com/plantuml/svg/nJpRSkEuiU_w2iGlaZrsOkzcJgLKNbTeYPveezleuknMAgM2oRQ4DGbe0T0pdj5ymddA5-m7dAUyxQj_x5G390NUvCdCvXm_p8X4ez5ez1q0_wmqbJg98p8I8KIYJxLGhT_f3SH0w3jr9YJbQsYf1yQtLDAOtD7WOIr5miEUY8GaMbAkjbG2rmvKJD-FG2cwXZdx0EJRytEdCTmoSl7QVQCsD1Jl65-JUnefQFqkX7l6WSpyti8Rlndw3cp4EEYdBH0XzKQqMcro8-G7AabWwE6mbe8WAD7mNWiI0g5Qihi4PxP74qHKAK_R5hWHNDlvN4SqU6Y46mI2cncTuy0zmU_PEf4qOC__uZWIA0qIX6PReSXoDBI40DSif24e10bf3I6NbtIzbh2c6iwa4FhgYdni4KB8TOdTGxRUwEie0TDQ9jlq4384QT_sgNp8WMt3OiE21mvAaMzRdwfa8AdwwV3mRoG0_-pnBNJDK8yqIk1CtFq4mGlp_H6YIBpxh14dLbxhPlO8N9yfBIGS7ctA-CFdpGvWQu1hHfD0mxCOTUhmOBqd-lciDC0rWmKqsC0Be_rj0rH_raYzZGX4H3LoiTKct-4VkVM6IvzChh_tUukvaMpplhMbmGDT0pcwfP6GLi8dTp-15kg8K4NC8g_i8gkKD4Cr6GaEJwH13F3l5Q6nIBZkaXdGo7aT95823vww1aT8VPx4UVFPsMGBg962WpexSx65OKVe3KZRx-au_Ty1YPD8istqrBcdWHRIZbm35mZ-258lHAUEbaA7J-PVym_m92Op4I4CGLLBOf1KCy4By_Rwey4uVxhrnts_FvdbBth3WJzU-BN8VQLfA5x2triCRYVvus1SUd4zdBnT-bv_KZl4b3BrmW2zoN0okXvu-OkfFrlc3tvlwRdp6Va_37hrO-rPUd2qgJFGdd7BUNy_nW_ZsW4MR2lw8aXYuFebjlNy_dBepCcRUzF9B5q8_9ijUxM3l04EyYNi8s_UMmu7u_qotFWZV-o-c2nczMow4J9-YKiBxtheB_Razxpft9tEzzxCk_OTeVWHNU_ry92SJQK8aq1_hRpr_NblCbuCniiccHkpHuXc3DJwfR6klUydZcJr1_idRxYO79ZCK6Xu2VdITvPZEflyC1XDLhV-kEVFN7tj3VfxiDxIcw6-ZhrqSCUezYUZmNWm8NsVUCk5FruCUbvlyFpFCVcHBETBRpQOpCjsjYzYnfa9QvOgePAbXZPH85UXY2dZ1JER0f762CCQJIyBaGecCx6T1s6NpBN4-EmZ2pyv011J5kqR4yv-Ji05s5AbtWaP_eMgJGRdD4iHTJEJwA8rIz9rx5a19LFTt0wvLba2rH1wkalwLCE2nU3EPHiUQ7q4gPZWNJ8K3e47d4cYDnWh1LH39vjaDi7ZBhaM8eBKjQVKRJ0ocQQW7GxlfjLkZuA5xYXAiJMVYGWwKaIGiwe6Cj3iaMfOAf2TQdC8ZG2EEbY9cOAyPz5URaeXuI5vsPgkpU9IaIUdZOluJa9D0zr2534KXqgJXWZk1Qzh2ZEpFWZJyBkklsl_krLtuE9Z4eB0Y4W5JS2IUlmXRAdKD4LVxIT2jXPJeJIDQfhl8TZGCGrOp2m2b5kdVMqSIzTnCEvIIBW734qO7OHCnBHs-Z5y4BoEwL-cInLPcWDgrLwMwYBLaa2Hde5nnKg1GZGByG3yIqIBRRqmbA1KJHlQJMyD66R-cqo0zricGJMqIhYNe3O5cekQ4ZCpAoGAzAM5k7908ggqXrhBz5FD41-rZiXtv9i_aer8fFfKNe2CwRlTsTbkLzBgBZcokdfKWHKVIwlM9KVAl01rrE2zfhD9VzbRJER49uFnhJzUeEywuBgoqC7whgrzgdDV6U2N-QyKyG47PbNmcaf9rI4_rcYTGb21PDicoq0rh8L47QnfLSbT3b3J7D4x8QaMajKPZwraF61R9eoCr9iN7W3Nrd_LsHUC6s-eZ6a02RgoxZwKB4ZocYajnPnofcazCPQDdWxgV3pyd32GC9KkgseSfE0XiwxMYv0cJZF3Ly7vo4Awr2mQWGBL9GEkOGsoQFu29fOvnPLCpwGMjHbaEVnmmzp_fsZ3OfjA5e097F37Feij-NeRQCmrrOdgAFDVtLIg7Hzfn72S6QoJo8I_gbCAPIe6lfV9hwEe_qR0KACVPGtzMisRqb12hVfPeUr5LB5x5ZHfIIQ-FHe2fpT6cgh2o_SfIhUShto6q5JuEk1OhaBP_JeBo78ypHokMacdyKw4iAutNm6rWLMVgQtWx0u3rAecPb0pK20VAIfTCz28SHOVXg3l6o0YeQ4fYhh5GAWXZD8GezhfH58lq0c6OgM2qoQ98QHXGsjobmhF3LF6Y5P8W3p3x9QopV-OnP26sp3N8dZe_9nGev8vrseJ50aHK7MWIybSM8BVfe1ebzw-t2dOGF3WO-Ha3CoBzcMl1oOi_E8GqlJwApnzaGveeMbqMCgjcgWzK6DOPprJ9ajbluG5o3YLG_OXjKbDiT-tv-T40VhDQlYNcuqq_giQwYuvoetaKRMF-5XdXBhaQ6zIbErM0vOEMbuzCsImWSOuqkyF-fCv-P6O6F9GyMCA8GlJ-D4KhskZHmFqakN416mjOVvsIFuccGOonqs2KcABY5Oix9BbSj0dbvVJlrwvgsfAHc9buRharflr_kBDEg_FZydbvR886qHeYC35TbE4U0GUGYZa0H1CNVFX_F5or6bp3DwYzcaxaPZGGFkqlPLYBMbCGz4-hWjmJ3zqIg5edxO3tC-IiNtOIX60ejmyGBobWNqF_95blpGorNQbF82eF8vAxepkT4dVxmr6th1pyStfDou4YxS9A2rKCmZw-GGjzm6O5qR9eZqxtzvasZvjJ_rn-xIzdFVRf-tH3-C2tNcolqhds2KB_uT5sQkiGA6sXjG16upy-S8RJHrOSMSydxNI5KnfIB2YkhvtwXSQstFFS3ruCnWl7BakxdqCDCITpCoTvlxqk4jkYoPQGYmUmO0p3V6W1YIWKO0X8YoGxsZ4-n2mkBXBuuQX7DxPNtMuK78w4gWIt6sk-W8DSQxHDK7cAuBq7b3IgXQNb2fZpm6GZ6yh9I8MC6q3cl72V-CKWHsmNATgmQmpM2Lvdf9By7c34gosGc9MHt-2FVJh8l3BQeUnqefYSP6wvkhY_Fou8kIF-zXfPMEilkTiUsJMP8NCprHi2pnagGqgM1N7aDIRZ2PbgKX3cj6O9NqvDfX1oDAuu4lCUpf5cdhj-M8s6Bzn4UIBiWf4l8t0sjVgWbl_dYBA7NojtcTXPVEerloKx5G5rTdPOZ7iaWjJ9qgdxGOALgCobx_NiIuvkkYEZKwbZju1tUrg5i3qk4YPTQ1MTElZZgQFVduuUVFyttFS-3XSBNe4z8TW_RrAjjk8DRZy3FQtyFePhWEI8Ua7mLTA10oNA5EaRrw_FYvaX_g5cC2wysoyJ8sS2b3xj1rY6ORT9ImKidtQPl5MIEIqBFfskoNJGCc-Ofu3d1_NbxdBVYejSZVO2hihamOK8XBn7QCOHO1CKEs3X5ggOtZFWgBA1o1rde5dIl_tVpJ6AsOh0nd2UFvJ9ShOd98r2MZavFQPDVos53mmYBSYKo5SXHX2Lgk-_oVEsYAPKStu6Zsd_LNrd3GCUndhJ3A5ZAnniDLwq44tEqiqzIqlcloiJ3Gze1EOaQ0RbGT3t0qBakYGgxNk9mzXQSNnR8IaAyQnQ6ZPNMwxPpoFqIeGgKt7kUHkAn_BXBUh897A1iQfJQUEtwAba55fYhijA-DwLm_nNjx-L2zlbZ2nYXbFJ7HRbJUdDh72GXH8PlXGx_U_DD2iYC0jKqpJdeX1ebtx3Kpfey5uG6O-8-LvEMyoLjGEjRT5wIJQfsqD0MS1hg62TPB6D6PvxoJb7-Y17Eah9ACgndMMmKAvmbmFSSyQuWMisEeaB8IGVoh6V7nTWhWeGXoMdomuLgjOA2rfY2ABwr0mrJ6cSvAgp9o6kA_o_Nmolgx4MsfbTZ0R46sbm4fVlfnrStx977-MkJL7O8t4To9XBMdLY08FBKZA8rCThpN9SueIaMLQfoIhf5M1LR21C8bW3E_JyT7k5ssp4qFvM1CXyyLavfEfD_Eo5vFbh3SOlod7JpwMNgmccg39d7zScVEFXO39mCsr16hEljISagmekOEwn4d4Sa39SokImzGsul7Una33peCdyHsUv2ijRDPSn52AWIn8I56gof8P6rskQtb9rW8X9TXjaxhP1JHH3OrdPmFS-IfLS5duVkNoQ-LEl0ItdtIfOKzqGrrWYr6JMS-EGLALqZLeqwuwEJMc931aIb-QbgiwQEzUW-niXMAfGfNXgmcT4KHEjseZz05HV4LK2lGVbhGcw-4Gy2MYKbGP-WZPd5q6d-8vSLgx6dNWnrsIlJx0tAaKUCgM2KvgJoXN57q6DApFYr8yXuejUo1EusPjn6CEArjiL12kCecfuRg3iPxlXwFlsXtL3AELVbNBy3rKdsgArQxomBZRue1r6k9hrzIc-NPHwDEKEnElDErkwkOiPzfnAyMJJTzAPpL6axu_dCmn_nxwlSLovf7UsrcblcxMszm4KUJCG1ZNWQAoYkthkiCPFQff9DRYwwGgIB4SbgbYVQwoJxpAG1hbpJbnqG2H5kMoiajZIIxTws6HAVIb5RTg35yunj4mfBENlSeZrae4ncAw1hvAPEHM4mesIzErMjqbwkV45BmhcVHMR9E8Ibl138HiBYA-f4nDFYjTXvpDfMQ7W59BWVI6r1GK7iwxnLAR-ZffanRLmMgnP08pW5BMkPQKPrF8qeEGsQmYffoQ8eTg7nzARifR5okpJ-PkS9HM8wydfw5pVJ4v3z2fGemfPCKzsJnAhQZEOMfA7I9cwFwo89qUs5u1JLT14cyZavrUJoP3tnl_1hAKBi4gur-fsLs95xUF1SUAVKZ3hpLJUqHVQAdiYeVkVd8ryJSmCZqpKLkBUiGRDwlzRcopyAIRqxWNWGb0yD0WFUzPB9HRxwyH7Wu1c5HU0cwxyjzqkJEcxNbJDYwbqQjPqimVUht1PEpFYJzUpFoiz9pvkj9HntsjEzMAep94kHRI9KUPE5PWtT8PeipgO4UjVLaw6zZPKS_hlaUjb9vFeWuVuq6KFC5HgqnJPJ9MPu-GBJE8qepUpTlAbBinHfSScMW8z_UBkmDDK0qd00xqQ9X14tXn7awOqYeVEQZ49FQOW_bTcCvkLt8dNNAKEeN62HMFD3WMnIvszdYq5qTlF5bayjZtZORExPCtUxiSBFpUulcVuq4lF-lGua83qM9Bn7rsBhTrSZAbMZx_Yv-ST8cNXVra9eGchqY_ts-Td7oVgAoAdW8YWKnfSmRStjEb9ZQaKGiu2MXynuIvi9UUdIPFUAt1tcemI5ed9zvyPiQSpyxEp_z8EdDO9yRUaj6DTzm27X8aE2LRufL69BnmWhX8lhiJzuei5iDQskVfYMEot_IWwhJ5k3saQ2_SqaIB-FaNf1Ttu8ZAY2iJ_Wtf36dAYCiBLQ7xJcWjOYIykl0lC7-orIncIhE034NmW0U76jP2In4Xj_5Ohhqro6ZBt0zEpRmYYk4DnETVE52pCCPOLoVpAltrBUduAg0HJMFGohmYk3VBuQXLSJgfHH293F1Gr2iJyzTEm4j2feLy_XzAifhdQKlYuIEbPHAuDw2ne7TgeHXMHCiJ-2_ICJUdGyE2UihtAs9LjaZsdAufcLAjGNBoYk3U1f0H3JQCGotrYxtqbsIg5GXkQ0K4A8jLcVGBqkaNmlvc5IWRek8CJFQrjsEenM3FxvXDOQjyzIgTH6YjX96x3zIeHUG8jxroVlVygmsaLOqku5q078i7S83n9HDTfF_DT4vUbSIdYVCVCldC9QU5b_BDrGPxBJvFUQ12xclICQVjials_djST5gXExMOfHDd9QQRum6UOY6Q7hDLSRROI96iDxMq5vSwtRV1R3XgPSfvYXOCQtyw_UX0u1ZTWsRezVbvNB14cSleJSRc4c7gCuQaF_3UpBnHjaCUmHexfGjbvAsr-uwSdFJmLZ9FPVmi_QA3kQiT0Z5VTZWv8T_jMhkJ4py2Sodfv6HtSjBFaaypxTt9oLZeZ0axYzelVTSWHLJT5zgL36I_tzzTuZSZklcN2wwy3qbq-GTyUMLmP5kCEz_yCFV70-rsCzyGkBe56OBRiNXrV7UBZpMzxUS3hhoOIXP5eZYqSzLpvzidAsZBqV0paRZ9nCxHQTHn5mLUtx_gCShTpeKZAplh5esBJ7kQU_jN2ydMHSBTukYkg8VkcFXzWgkPK7JV6TTpP2-wiy08zdv1BtR-UnhO6sj04YvsA3wWq2U5LEvQk_FV__vYrmCfY6XgFydQuoJO25K1kK2G9Jy0aKepRYGnhbs9msExEtkb3rKL0-hdNpaBnEvZa7VuX83f7PwT-J114v3MqQST7gqbMf0XUuGo15AoA4czFTExinS2KBVCXqRC9EwUVr4uJckN7X7UZPz_nPEX-0qGa6KWF4cUGuJs25q993qTlKFXfo58yOSR6gaoeko4yEu6Dmd9azd-he7PpKKax4vYgTKSH4wPXSSbZGqjgbHhXoUQ5rUxdk0_9LmBt6-beQKb417OA627DiqQgLRhpy3398x-5m00)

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

[Ver Modelo de Flujo de Control](http://www.plantuml.com/plantuml/svg/bLVDRXit4BxlKqnpQN88wZJeHGdGoB8I6B1ZGN83z3WcHwkfkEI6FqximW_J1yYf3r2WVh62v6grMgtaz6BOo_cVRxuPltCUhG-LWlSg_64cHdjhrCmQGGuh9krDyODVKKM0NznBOr6NLBWrwnejLd23ObrQ4xIS66KiU8lQrMX9-uvKXLyloJaiQS7t1AzFJZgFicPuzKltYrkXD5zObx14vRhk56loTpM1iNvbYk97c1Yzv39O5FpujmP9868Wv21g00hFjonHakkOoL_z7VnP002SzfAuu7BbJrMW_6gi99jVpj2ksuVtHlly-LIXM1SF0nuMiRoDcws93vP83yfFjToJdfCSb3qZmOwDFf35xwIK-RANmbLkuLC9r6Wz-yFMnue57Q_HGr5uzehWqaXI9lOcWSp5tngaGL4a11R5rk6pYOh0evy-aPOaZNtMn33wpGMqR80r2qOGbhPjhqcoD6-ou88K2S568zJMo22ySN070hNFO6ZafgucmKiM299jL6ciaVQMIcp44iXiXQsJXvru5sHlMN3AS9OaN1lo9rGi4IJwbBVQYJFzu2Ky__UVioHm-_YNYkg_lW2_8WtFjNcHX9AjENbZDG9Pcn0k2MwJ-HJscrRGULEdFqWvWkVkyLl7oCGI0jt6oMw2ZLys4IMH6Ld7piSgm3HAmi8RIns9iUCo1k8yIWEJ-NHyTfMVIKjURfCRpSADYkLjF69Zy3IuVXMlxEUG3LfOZ3-CsnBEIV0D7OvvT9xX49MWeIuxwvTvQUnwcy1Ktpv-Gn2cGYqDpCcHlKLxhgEJYB4thH9WYQmFgkO6smQpRH6olyCusNhgv_bKJ16DBYWV8Ujge_c6OmGoTakWM17CIRBRGzZ26x5kTHGDOwmBZwtdS-t2aaKdnQ7c9lAjQjAkZyXHwetTQQIaIE-g2xm9Qa4ATsRa46Ypw8xKH-FpBAC2eNh17XsAfjPHIAnZ8RbNz8nwuGCgliVzEX-fNMFx-oSiZz1Xw8o39-rPv28VWiyGBhVGgSakMKLh8NFg7bmQnGqbFOsMHk5SDnh_k_iNV4DsqmCxKBL3yFXklcj2pANPM1WgTv-BqhfY7OPBdgsxePx3tR3JJg6lZJGEb76jdLIfmsiWBYsBhVGIbKVjgOD4RJo1ZLTC--cQApB1Z-3r2JWgWvR6jO_ZnVpboSdF8xX0JpfowTlNszV8Pj7YmHBt676pBNSu-2bGDtkpLJwAxK4Femag4HI2DnuLEH160rTrRAJPBFpj23Ux2s5ozV7z-VootM13PDFuQrqTdT-1TRDrEoUK-I2A11ygqfyYPjpXVTDddMaAl9lvaIsb6qhCXqsV5xzZJrsOyl6RYsnpV1_tAzGo3QhIMFPLicPgpnNVTzV3vfP0i27kjBtRgzEDUV2OnINkpT4qgm7hYYIZntPwTj7QN0jrEXHIL5JL-3dG8DEtC9dDhoRJnVXZU-YaGTWPp9arfSKADnd0ClXWiMFtCXwWfAczd7hO6vwICd3-Lop2xPgfgkDrWAhjo8QhnQReZVd-lRdjoju2snwNJSAR2kmmLezOMjvu-ygrpZDnJ9A3w-kB4Ro2bR5Ox539Gr6CPaq7uisWA7cbh-oDmof3j4Z4NhmZBKEb_WC0)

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

[Ver Modelo de Estructuras de Datos](http://www.plantuml.com/plantuml/svg/bLVRRXit47tVhvZgfJ4YGtRJl2oCeBwbJP7KZkKsA09ZCIB7ArPSSajo5IkAlwgVq1yhIEvArCMRr0-6o9qPdhaT3d-o3erhAWdlD2UfBwqp3NEDGNk1JjliEpUbYW0_sKDjK9MKsPbGDHgiO89iLXhTA7wkfJRW32fReo7b4gaA7zwHjLZIM7mcU75qb7pajO3Zb-cEdIBNduGguHwbfIpx7iwrkXTbOv29V_zHm0cOFuyiU1LWkggr8kN89dPMkx3C003Eji2-5UNKZHsHF9CDHH5jE9du-GBDRFNXjLOkRfz9PBFiCJcdHZR3afuuvLGAHl_dWDLsUeRIZlhS-9Ear9zsZhYA2TllGUQ4azIctSSqIRrVnlHddNk36-B2mZcoAS6ubQH1YseTxC6Oh1LQ1S41d9mm_-FLgrRG_triB9d2Hhby6LQ2Fzx1uU4h-FZhXrkurJDIy1pUaKEE3k_MkhUtRtFu4QRQe8tRZ-7_Denhetd3N1-CEehao_P70gBLXWjoAAI5vp1scissSRmuWagenkbUA5S-8sE7ZlhGXBmLrelboxXOupblZEyg25RWELmRNHgoTXlGSGXC7vWtQaxAQRFemo8weOtOv4kf6JgXLGVhT8v2uaHI30yyXnkoPER4ju6z_9P0tUYcFqR62nIwTg8IdmEIVCdHqME-_AmLTR2keW1n21Pz-YvlJxSX_R1PH8z9hLzhwqf3u_TluTQxP_VK-JiKgljuSkAhT89sfz0RD4BR70GV0bKev12KhYQ6Xk18qhrMUWZ8d9ZhkvtAx1Gx3KwM6L4peTKGQaDCw24mT5Hg8x0GQTHhue9t1beSHK1X7N8z1ASToY4mG-Y85-ZkjlFlLNBei0JbPY8O-lF3olga5rpOMYinaRJfmPo8UvAE49ZcejHhNvXM3fdJVVLmsd3XlXPZ2gLgYms7uoBw6xuNJjHw2DoJMX6tXk14vQDHrNjTBoez5vK8rbkhQIYymKJ49q8vmP7ljsl9intPeit5RcAS9xrYYdOw17geXI5Re7iYG-X3KqXTjj0SJYJwIeh5aTgDFgDoP8JFnmw-9vgHa8VBeIVsXcnJaIf2o6mEzyIckEsLGzaAh6FKPIiDK2Wcb6IS_OQgG-OQNxznLGabghI3mgLI6tqlfA_0554ZdQYmyAuQx02MsBP5RUYU32acC4KNcMSgR635pj7FMk4GJEDmHKhScnHKrRe8bhz2BsyKfuUz_79jH8LciH8uEH7-vtw2AUePBNAOE4FqJF23VLpI9nEpqIEHj4Kgz6IQ3lfAQqnesBJVipLi6wHpA8LwvXlPpeavRPv59e4lNr9UF3YusnETmBmvD4hytL0BFUpj2yAgGQDSMZhhLamLDnbe5Per1QtwhJSgrsJkjQbGCVfAQ5gWaScBK8lTgHsxxqUQP37spGJ_MW7UPlC3-F3BvStb3il32HmVxQMYOkLePtErqJBKmJv6RCbkvSAA-pe4wnru1RzTVNXsiA-hnY_WGZFFHwvtGEs4pXes8nU2R5ySJi9gCz2L7tcRkfQBGzugsKDVc7TxPKI59VK96AgrwJNXNrHDdKhihvNEXyJFu4Ktmc_nz6W5VoJKN0j6ThHS49h7qRBIoaqVHmcUKNHarBQW7ItR6MEnLynJhHtX71qQko7G-ZjQkaLDZtqdjdwFkcjc5CUwKLyCNWj9jukQkWpwYOBKLWhVjExcS7tn6i9j09-4cqAr-xJeXlutmQySFj3a6dGtIoQ2lrioS1eTRiMENnuz7BzCs-8cEXyFHiNXye6HXD3YBhrQpgBlEPpx6uci9Gx93S6Rgaw7rE_XXcIWMR90oXdo8rttSilIvrUOXjTpAkGm-0EbyA6ruDC6xIFC3hBqlHJqDaZQgxvlo0Z_vcx3vACtoBOUDq4rcTkyefyaB8GdJPp6x23RV8O4hLt-yyg_rn5kOA7sp2pnoMkkHnMlyJCfCb6dgVmLscgbg7QrVWbNks0e0HNAXHLsa6LRN17qTdhFgr-P4bLuSdWpMD8WMzNdqrhdiMJ1XJBEifz8yQQI_m40)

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

[Ver Estrategia de Replicacion](http://www.plantuml.com/plantuml/svg/hLTjRzis4FwkNt4pC6p3e2M1rnKLYgAEasu5aZQmYWreqWzdwI8JeKYDfD9gGtzLVqB_s42zcP8fEoccBvPrFFAvkuVFaI-rGMNAdCEvDWeDPGnNL72MOCAa2Bup6ye9yACEfKAHKQ3lc2XGOGvhJEuo9KkHBYMN2en2eGjK98mpAiTFbwGrPXIpVmZcnyUECIqOd3nnl-WDfl8Z4ndS8jSK13_0KefRbfKA4_RrYu2K8B7haGRh0aAcKZip29aI_1i009oE45wmR6EM5Oh6AbLAgh6SeRexvINLXbTIcERpASVaBlZip9x8l922XDctH6o8U3_TDwsJei4rwhsH_Aw8_A5iBRjh18OPJawzRKQTcaCG59ZSOKOmMzmZuxXcd9aAtaj1i9YrYEeqpnRlmnFiFjcdnprRdSLmfLYEgfh1y-U5r2PJfF_cBruuu-rpVOdQa4NU-7uOMbU4wT5VYXc2jmKfD4mAFHgpA8tCqR2apbHPEFRF_Ll_iYtYR4KfqovEugYDJSM69e4khHNUo7GCzG3ALyYul2S5vo8j91FceIZFbuDStgBAq7ZmjMDWKHJmMcY38g4nY0k9APmYjxPq3E2p9SYUyf_kbdyzNVxOe4ZN1ylV3fkgVro9PAEaaANkU6gJEyc0BikFeq0xyq4AM3PsWtqKMEW7mQsdyH7bC15YIgH83r6X7_L_aM6ffDRXYZAh4Sqk6vAXDPKw9DGcF9dcHUUzdnPNTeU4J8JlM6uLAh55hVnbfnHYWONUI3CEyMcOOWMA38bX7VPdEfwxrRDOzNmNuo0fqzL-zkoNPztpFPoLgjrKes5_aj9C2jlzpWMk-Q6In7E8ZLJsFMxKlEgIxaJIYK8yRw88Y-R389hhtEw2iYXu5QOoANCIHeU5aWw4wzV24ESiizE-OwIOo1ph1Rkbf4eumPNaB64ksQxFHQAgmgO6qC2ATAjzJLXZo0r1jeZNzVz9m8rvZBQJazsMSBqe-ah1XSnSKt_Qg8sl6E_2y2CzMsrHfcewfMe77TDDCzabzf1LLlxSHEQaCX99LITHAlhW8OR3HBX2OqW9xM56bw4HqOl6OnXCEqq4JGyCMz5sa5tAb29mrDgnTPeSmLQdd_zsF4gyPjhOq29BPzcHov_ukWT_2_3MPmUuAznUv9SeIkH7VG1JsC_lIPWI-JxqxRPz57wN5Gz5RwiHmHj2opFaeM6vqx0SmOc6YkD7xMoRHo5V98RTKzZyk8hXT1zBZOjJn_W78JSRM6uekTCH76tg_-ucBes4E47kW-_kXavDfYMoxoAjLDYGV9gpEeiZE4F6Ay2-yUZTndDTdoaYU2D1e0qQcjdWHstG42UjVtAhD8_0qVwVePVImPHj1ulWAQHOxPMbXgiFYQOPkGq2rdGh5K5A1PTLtGRymXd1K2gR5KPHDPnLZP8fNtzquveV7moiayrEDITZU_SsWbzX8qirgClLsmXEda3EH6a63Mg0LE-8s_QSOKWRMwLS2hFXbKEu-gfAdvWKfEsbIdMNggzVH32y3uNXYz4HEOAP8vqtWmqMZAyfZVlmt1h1p1M1dHcyotSdiQWxtpK9k16j8HYS7cgtyS5entMmRZ2yk_GBzr-Y_e1o8vPI24fQmAEZxYCzVQboFUlsSIFg2zkHFOnFhRYJvDQpES0BNjaOlOtKY_XrNd2gTzKiyFIm2RG3Br_lgFtSKesTfgIxTXmaREGPUCJH6raZY_qfV1QCHSY7iLKVo_nPuDdSFg9sLgWl2BCWU4aYBNF-7m00)

---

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
- **Frontend Web**: [Descripción de componentes a probar]
- **Aplicación Móvil**: [Descripción de componentes a probar]
- **Backend**: [Descripción de componentes a probar]
- **APIs**: [Descripción de componentes a probar]
- **Base de Datos**: [Descripción de componentes a probar]

#### **Alcance de las Pruebas**
- **Pruebas Unitarias**: [Descripción del alcance]
- **Pruebas de Integración**: [Descripción del alcance]
- **Pruebas de Sistema**: [Descripción del alcance]
- **Pruebas de Aceptación**: [Descripción del alcance]
- **Pruebas de Regresión**: [Descripción del alcance]

#### **Tipos de Pruebas**
- **Pruebas Manuales**: [Descripción de tipos de pruebas manuales]
- **Pruebas Automáticas**: [Descripción de tipos de pruebas automáticas]
- **Pruebas de Rendimiento**: [Descripción de tipos de pruebas de rendimiento]
- **Pruebas de Usabilidad**: [Descripción de tipos de pruebas de usabilidad]
- **Pruebas de Seguridad**: [Descripción de tipos de pruebas de seguridad]
- **Pruebas de Internacionalización**: [Descripción de tipos de pruebas de internacionalización]

#### **Frameworks y Herramientas**
- **Framework de Pruebas**: [Descripción del framework]
- **Framework Web**: [Descripción del framework]
- **Framework Móvil**: [Descripción del framework]
- **Ambiente Cloud**: [Descripción del ambiente]
- **Herramientas de Test**: [Lista de herramientas]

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
- **HU-W1**: [Descripción de la historia de usuario final]
- **HU-W2**: [Descripción de la historia de usuario final]
- **HU-W3**: [Descripción de la historia de usuario final]
- **HU-W4**: [Descripción de la historia de usuario final]
- **HU-W5**: [Descripción de la historia de usuario final]

#### **Historias de Usuario Móvil**
- **HU-M1**: [Descripción de la historia de usuario final]
- **HU-M2**: [Descripción de la historia de usuario final]
- **HU-M3**: [Descripción de la historia de usuario final]
- **HU-M4**: [Descripción de la historia de usuario final]
- **HU-M5**: [Descripción de la historia de usuario final]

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
- [ ] [Tarea del plan de trabajo final]
- [ ] [Tarea del plan de trabajo final]
- [ ] [Tarea del plan de trabajo final]
- [ ] [Tarea del plan de trabajo final]
- [ ] [Tarea del plan de trabajo final]

## **6. Showcase final (5 puntos)**
- [ ] [Evidencia del showcase final]
- [ ] [Evidencia del showcase final]
- [ ] [Evidencia del showcase final]
- [ ] [Evidencia del showcase final]
- [ ] [Evidencia del showcase final]
