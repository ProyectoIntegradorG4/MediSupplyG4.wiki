# Semana 5 - Arquitectura Refinada y Experimentos Finales

## 1. Documento de arquitectura refinado y detallado 

### **1.1. Se incluye la vista funcional con los modelos de componentes, flujo de control y conectores con responsabilidades definidas (10 puntos)**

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

[Ver Modelo de Estados](http://www.plantuml.com/plantuml/svg/ZLXDRnmt4htthoXa4GHeOTQArx8ZGH7Ixkbn1XYD9ffn3bal1fnkQao8JRP9jX8xCB1xs02v9hTiBiujI7pABTVv9_ebYoAR_JaIeeC0LhyYYrNl5SdvJ1kYJ9bpeDgGJEfHGJEMoH6zeSACj2nLoiGsqDTC54IH73OalTugMOeibbmgC8e8NH15XMcXj266mhS10C3JdiVV9fzCZYUH-oPLHbLbVnm_ENeojlQ95AQoFlpuuT73OskDb99VL-P7nqU7Hq-2jwr5XRndpSda7_5ukEPaaaJHa_wQdnmzVdJuA7WR18OPJk5SPfHBo2WaBaqG1FyC_mMZqHbC1KiPuK7WzbmDgpYSxOCl2MSP4Pc49TLizuVu08Y6sef6ATeEOsAaXakQoe9nND0wM6lBQ3tiFn_ClYbxDelhpmGdO2ikrzg2rZVMAIDs1fjOnROl3SYhmNmd48RZ99ukfxiVvs5u0b5fg30i9Ibk5JQxTvgbv8K8mmJNG4YfIwAON1CFpIH-dugyD6J3AM8Cov6KUG47C5t00MHC5r8pmsuabiPd6lUpe29ZL1ZQRCGHUPqgIZ8Ps2r80Po9QnlnQlUVU3MD8rp9XWNBYkmlH2ppd1bWFXfOI6ssYYw_cFaoDmlUKUYfm4bnazrQD_QstoNLLDquXXYPNbkVncXjzrIxD-aUkyNt9cmL7OThcr_1DfpUEmkktlDaGfTNBBK9iRxzbGP-h9vphHmsayq6xo1SAv01wM8fTCaD0SDeNaXGbF0EvLehfXLs3-aA9RCoHV4TG4g4GH5G7DHit1FWCA-zu9vo-Qga4WggMSwqwOh1vR1Emo2cwikQPN00z9k2APAYkDy6GKD3gm8bKwejY-f4Eo4ZVftAlE3KeAgxVZ4HASK-S6zT1nAAByuNoNmPnItXotptpbYrEr4r6iee9XJNiMsX5b8JSqT92qMngwDzOPLi9T5OdR7j4Mcs5TPX9hUxznh3i4xrXvdSCciUIcdln7sZHGvd6_ISmlbLi-nn6CY1-qzhOj4PkKiCWvW6PBjGhqgagkk-o-XPr65R5Pnb1BCjD2C3oZ53ymxhSQ0ezWTDV8Fe1hOtB_sJWM-bOYQN80l3SlR61Tc9JvMcoS8Wi1lwagKbboXFAQnK5OPM6cBrqB09Svo86zQXDHKtJFfjopvyZmwk2EUjylm54RY4pzY6gge4f955gmjv0VWOE-nF1ApKxftGp3ZY9sA55orcP0-M2AFebbIWQZJaTy-_6LPVAySM8pdTaeoiCweD4zxBmmO4fku3jjOhfl9x2DnQUi2FbIBfDHDRUBPOtjd8ouszMaYn9gaf2MTlzX4bbNZDGmvrU8mTr5xXrfv9UqDiqZ4yPkp-N6Lp8ifUTCD4t7kngJVJ9ZGosTF2bSVEsIMoNwRkwMsFEvbS-Vq57iVLp2_49RsXobvRuG18cJ4ZrUuzQGZie_ksdqkSE5ckel45JARpQ1Q6tLPKNT7y7kIUAlfqIx6-Oi8bEwfZGCp7XuSVuZFaZMrCRtrOJGewoi9jKM4rRpNJ6dSE4roY1jMZeR3w_gsnEowyQrE9j8Bq3sLxMDJmWSIgp3EoLXJRaRf7PEqezd3Ohz_hJftYTAAyyw389Lx7UmeZAJfHlU-KQALZy6pmLOMqvbuhe6R_JSw6sbA4SG-GtKDB8pa-WhaqHEDr9ACfqpPG8EfLoGnDpUuFmLAYdJwCB31c_z3eH0pHvHVFfwiaNkr-d4_ZgF-AGAfZTBS__nSMn2Xx5bDERMf89ayGSFllNw3U0BClhlez8ZMGeg0Y6qd1NtliolAyWLhosypW3Zqg4eOfMfGPa-tvwikOzi0E5VpfrQM4JV7vOfQS9_ELQmzrx379YFi5W3aoVLgHjLdA0Pi7b8CxXX0E1r0GPPXXKjYd5uAdmj2jmXswyIKrLBZvC_ikrdIx-rD08VdklR7bSlNQI6DaxZfuqp73y7pt_Ufo6aTBM5r6NqLFfxFfE1gtAk0Jb9B2b7Xnqpwt7Z4ZDWO2LAUA8GWHfqU7UPtB9aoRo7wCJRNzxX3sET4lOVbvD7fuzDWZnjKxhAdoyV7VZu_gMBhjp_TfUDqqmU0Z-1J_8BwOVvdCu-d5F5d2y_EPCmUSRgd8gdm5sFnxi16Cfz6po-WyWd42heKlmp08mZ3XD7VPUdu-Emd3uFQdtrmth7uS0TSi-0FRhuFRt__dFzI8ZFAg-GUtt_q0gnQ3HX2JVCFiZotkf0vEyJUdazUKS_drsMcAFz6SR3X9hyzEDsUklvm-s9oTFh2VpauV8FuCHX09QOXhHM1slwPEsW5ktMKW23wZ8Yjp_dy0)

***

### **1.2. Se incluye la vista de despliegue con los modelos de componentes y asignación de componentes y conectores a nodos de ejecución (10 puntos)**
# Vista de Despliegue

## Modelos de la Vista

### **Modelo de Componentes**
Representa la **organización estructural** y responsabilidades principales de los componentes.

[Ver Modelo de Componentes](https://www.plantuml.com/plantuml/svg/dLhDajis4hxpAH1Viiif9RPJMvjAEQfmA7bMLJEIBChZpSOf5KJsKB0XW0R06O-Z7FQI1qYUOAlsieUSNFi4yoRx95i0I12aACquFanP-6bytVZGw6xmEwcmKEMMeWkU0UKntnQS0LCWWy_K1hQ0y8qSS85P3e5yIrY11TwYDKxVveANB8ivvG8fWPaii02cl55R_Fu2fCGv9EG3eAyUF_OwiuAW9t_nM-G6P_o6i1nTOIeX-2o3Ay80BSRnCfgUdO-ziMaDD56t5920L66MKnyZ9GpKRG682xNXGT_aPyzIIe2f0IwAuH3z5224q6b7jtEIRzGfBS7qFkTCsVPJYjEtmS_zSd511ZbMS8Dl3mgUMQj-WjGjIGMN8Av92iVndWa0zac0R-JWFidV0wNyvbEaPbZXDPRtW8rlyITXJOb8Iw86Qm7uBOY3mkU4lVqKkV1UWM2Otck8Lnl0we3au7FqhVw7ucWUeT4OpHVZP3nTHl7axhUfxGiKpq5jGA2VWWAdRt4Ew56C2umoG7C14fZ2ARdxo1uXB55HjIZ2sOhYMpDFh-wmen-YWf8KfuGpz0hMw08oafH5GMz_H1sMOubkO8sBueY82tvDw3r2jdnDADHop1_258Whd09wD8bA1KnL0cCp5umsn0fQuL9jzcPf8wGamzdiwaeVO3k3sn_DGbO1DCZu3HliItJGt8Wz2OmhG4Ap3_4hto1XMDlXxgErPGK-34t_0d2gq9ElqGbQtXQGf88K2fqWykHh1kyjArx5qHbw-iKJ54Ne1CsYKctGqoyUcpvWcLdy49IsMTjeBku-wdtf0pJ5Ybm3Ulp5Nv-Y4pH-Nt3JMPbnS4M4r2WZUSlIH761Ay_ZuFpSnzreFa5dqNByAlh-0SpLewDNYTapN923L7sLMC7MFsfkjRsFdPxVT2ScPWJXPYsVNbf4npTg6QNQhEHrshV-c6AfI8pJ3VIkBx225ILRea3qy_iCf3wFqNnYEQeLtkPRTVmWL6Fxg7zkLbjYYQKTrM1e41YxE5QtrgpLRNerxUmqNntNtoVVS77DbU9RJSPc6yAmsgvwesDWIc1AFk2CLqpiR2owVcgRIxNvKl_vW4xG0Yj0HbN2yWSmy68IBsR9U74vYIUpv04aFB_xc9FK_7SAEKy9DzPSbv8maB95IlF7IHZnBM6MNHDshHskg2OJyvEBsrN6jvYmQleHUiu5pyfKSTbFpS9sEtOUbtGDa7411sH9xQ49Y9OmzvyUoZfiLhSQYoDITzebfYGpxFMmsBbkxMjCzzVsj7IawrtDLy6DF2wxxJHxRH26DNBjEzkch1Yh_ur68yrBABWaUe-r-zJRZH9UYhHcgVxdYnjDekcNoSjfj7JTBS_-yt62NMfwMIDAJ44-c5XsuW4c64dtSIfUNFHFJyNs8OIy998SX72jEn_CHCyAn88_IC85K4D1aDNjLqrBnRPtV09vIRPw9Ay0s_4Me18wMDk3w0pOa70VLMMc9lZm43ZrNU_HzTeathTT61f3LVIjzF2e6xzO98VfUZRNdRD2aItvq9o2HQcm_4EadKD6iifjS961UBWxj3FxEMD5FO1vZLVk5zIuwGF2Pk9T2LBXZ0kKH6VHeMEKunKNwUOuX-U2fo2vRnHYLIa4J-yZPVU6QR2tkT8AZZaN6M7c76ZuzS79yIhLNVjudMcRGBWFeMSsD_0G86STxumS1j1cUFy6XM5Z3BGai2su3cgfxwE9L8AiImKPCa4REZ7aTmCE785FOVSvpudKSPenAwr-FTmpk_dzh6e47Y9dTL0rEUjZsYzAy5B1YXVgFaWUt_ebcQqbB7-mnsuRYJHA7NJSZV_XpEXK1RTxEXmuA6Ec1EJrj0mekOOzKhh_jApi67e0fiFGXCHxg7mBkM7teMYpVbze6FPxPO_nPvpd5D1iCLXoJYKwGHVdhZEYEHT4RRb4VuDItFskbUD_pAb735FYTXGpJ6y_YVOwS1BgK70gJE-363PX2YZ9WQK4-v4xMPFzYIsvRb_wHdRseXTF69vMwG4oA2mCyBRZEPPAfpOdw8Apd8zEqUmychlkH0d0MrswZ6e37jgCtYndCds-YCR9Sl4oNhvSH2QJkZ_LcR0hWK4gKQQg5DZbtaItryrm9EE9nBkIAB2pHqIGd6GO5LnOVrhTQbjJmzKsAzxc_OJGU9CNIMyg3LhKQbtA8nFHwFn5x-IClZiuRTg_7kEAN97KLilkPTrfANrToJxQzWrCyNDCTHfGEoGFe3zoMg7GRkyvPhnKrTRezjMLQTb7vbPtbDx7az5tZIFoLk_gxGRjBTdd4Lpr4OGaKfbJg7-FS6qQNSljCA0kxw97UaCMe-GrctEfSW79Y_FNx4yN9LLa4FtZpxQCQRlaAbiZlpJS8wu-P96YMBvc2p15C6ckMKjN9tq1EU7Chh3LqnuWlbC1UirYMafT6bb0HkGUSA5RLwc9EnuWEVdgDOle5gV0iBt3q6pz1XINBT1t7olKygkLj1MvVkaUx-VvAIzP2a8RcbDjZvWpU6yIezxJKEHhE-FuCQZmBlKx3aurQJ6rX5MsIHsRDk9fkVKEKLRzxZz3sevrG4UooiaRwnvRep9bPSagt5w_WGF8j7aQqrHhSCOAplig5HurwsEpfxXZbpjzNJLzehZqiAMOjzSk8cyhuJQiaU33xZkx-ixAHPKUex5znR0wrqyQXrrtR1zJqAbzJ36L_htt5LqTi8shgh7NA-lQdurRBd1X-DZpfABFAIxa2XVaE2ShP1MmQWjjsu6WqKObPy0fJqrfiYcvvi3tL-ler5YyiqgDrmsefVNjncojTSLhec-93DsYs9IDCfisDvtgzlXz6XN6wMbtZiuvpj0ffbWJe_USRm1JjLcb6qZV7hnf_pvO7AYtPqs2PO9QFudg28afBxDNMAMRNabRKC8FVmxErWbJly-YFCzz0BsxVS6PBjS1Jp0jhN69DKBlyAN0EhNQypjQMJXqruFnX1T6e_h2x-hNSbMvJbLIcoT9boBrAzFQCSUiZWez--8xA0zwXSlrTd5MEFoSoE7gHAN9U1ujej5iWIudoSlel0f5UvuX1pziI9O1-z4ATOy-GVFyqndIgSEZeDFG6TuNocgWyMmwZfUpnJX1-dKrdaJduqHtFAVb6uuAGLXA2ao_gH_Bq63OUfiO3D55awqGBeFwJN4mh9uzl5T4rrQzl-ZVzUjIq-HNzPlMfhpLjBKB8S7dDjuUP89S0qDOf9igB8V0A-4CXbumtQdQjFgyC78mzEfPNksc1QpTtgvK19-tOq9dsWuoxmhjmURTZ44dTniCtSsg5sjVPgcu-rqdfpBmadKzexv176cZwKo_iS-cumH5YnSl9yjnlBpxRJg9emJDPmkqlFjdl3I_B9q3anagNkYyiB5T6DwR5OLXKESj9peD2NGn3isnqdSTEj79J12LYW-aleLOZlJD18A2b87B1eFEKrkpIs7OhLE6OT0aeDNIWVvM1tI4Oae8UhtjtR-qhO9k33ysehfBkvpOtxamD3Nb0HhBL11jWKhPnIX1JMoFwW0vy296a2YA9oEh-XKcb5-3EBYgstEtP1NPXs7G2l-H7-S7CMUof0fBcu0lxlwpbneSjh7FmZ2qXKJlHgXKzJ83cn0qsdg5oXEKW3HQFr3XRW0LXdEiXDwxJWZMsksDKiNxu3acT725xHE-Nar0MXOWxEO78trYwfUfCOKSCmKU45Tkc4qljRCqXsGqFjUlM6UBw2AgZWI5N4-g36QG1xjlKHZ6N2jURVAW-bZCPX_kWx4mHD_kWbqOZYcOP20CTs4u0asama0p3UPhcJ3SMS5ZdNO1LwJWibzU-yEJNVEH2iZQj--UwU_Hld4VQWsZ3oLzzgLk71e9hQ-nTjurKCsqNs8DfrXWzWRxCziLhLtxol3NDHzS3Iz1PD1QsOzjTdM4AlKXhcRRZwg6qHOBGYdt9pUvuEuKIv0k7_SNrXzF3ME2cJzpBuBVTJXMYz2VI0qNNBQKtW_QFUGslN0OpATGmwKWkGTTx-oosT8w2wjsz7-__8gIkuywADxPwtfUtobe0SRpxQQG2wx7_lk_pWNlx2KvifUa-PAb6VVBR-WIX7P_TDVoV_7YvSWRzckT7-tSHQCFpH942eBBUYImp1w68FWEM5PkwVy1)
***

### **Modelo de Nodos**
Documenta la **distribución física/virtual** de componentes y las estrategias de alta disponibilidad Multi-AZ ha implementar en AWS.

[Ver Modelo de Nodos](http://www.plantuml.com/plantuml/svg/dLhDajiuahxhAJ2Es6YFNFHFUtjckyAj61Qbhj6kIf95sPxjs0X5YioYC4K1R02KIzxgfvZRtkO1-kH7g1VRJO2KI8bKoUj3XKKclln1_Y69lsW3okJhbDt865Cvbh7KdJ-O5QwHmMVjIGKYmOw-uo831MksXEWkKJ8NSI1JgPXH87G62eMfKAtX_WQrXWH3_WNPszUlAo_ZZBCtFrIVw1N4yZCN2Rk5L6Fd3p7USe5iDWZc_lXwDAZGfboWsMR8f38hsUbynm8fRdcIAuZuurV1OcIe3IgKXcTIimyt8qPBcI3bw7MCEaiv9dbLCI5ZVFTEOSAbwFNOVtSOO-pgGDiHJrRcAitHllrP2kEUNwKGtRaLKiMetDC-g3jB_DiH7zW0Js79KswstXSfy3JBQuKepkRfg8-PHdATvGOz-jNAR-9s_5nU1VaninWCB44_mSrg5spXVEKiSODk4AsUuFMVcARoyrcChcKQer0oRk2qjexDHNAQsvIBk_EKGimiSODIiV0mJjgPV5eXcBEu12iPoHHCqrP5AKTXl1WtF3gnLR114QCwYzqqLrbAl2hCG1b-2v4XHnG6k41rsYz2WvYsHjjlZT2bsxKY-ocFy1j1VyqnRqUyuTfiPrAt8NQ-Op_HFpQUz2SXwmzOC1eEnlE1UzoXJM3F-bndKdF3DrApmEu8FcF7cmEQkKSBzqWNKfNIicT-blAeI8QVSCbc296nK1MpWsQVSRc0B3kn-kRnwuQd3e2DmV0DDk2ivPAdk8EoVuGqo1Hj8fEtDKxTxg5yuTJlTkqxn-ZDlx4NRBxDC8mKpvnxJvLC56hDDsZN-0NQvFQM2e9tovKsB3GA32PR-mf5RCLe4-f0xBfSXUPMPwX9vyp0Nh_yy_Vi1HlSPzA-zFLMHA6H2X9aBrZuViGBrjVJaBrWmUC_rrI4Xi9Wei1mAUfILlnaDhWUFlvZpFnF8PlEXkDWEFL7DMUXDpDChAYvzX2qyTxGrkpg5sYMARu6jLsuPuMRs3yberycOv_yiJyCfvFny6eu6lRzFlCBNivcnEyNAO0gftLImQbknH3lMGFnRgffe1byMRo1WljEWZqqgJ88GlOpg0GCiY3DgNepttbQhMA1PhUER14viaKL-S2HfqDs3GO_mvPQ1EUn3UuB6Ky-BtOF5z26bviL2r5Hq9q6pCtg3Bofad4UcRCWCqTx1kg4Sl1Pc3PRdu4u51iKHghjMQYyf3u3EVIlVJPHqGer1IvLgHF86X9e1Ftjb6lD-Y6RIcqIXU7x4Pkwc23ummQ5pEm8zQ88dLRVgY2--U7bFHk8X0kieXu0eYLezuNaIkOYGci1WH6b1pQLCctoXMJfQCyrmI05RNX03HAROSnrrGgrlWaqKqJmfFuEviylxtVXIkU7O_qTsf7o9yKDtuUlmd5O5VAevQAgKpvxKbWN4bCb8oeW8c7lgPmJRbdNTz5W7vmH2H-oc79L4z0-04w3ZQNXjpoobO3DPSQZ0o1H8LWO8cZ5wYF4R8I6Dg99fZZzzSZwlvrT3gw-kHmidoW7osyl1rVdbODbgnUCPCAruP4-Ausb9NKbuopRWa7c1jaaCtpDl-3f9AQ8zWpCkOBeZdpr765DGNoEh9X9PSu5LYNr6SZ1xEOip4Yj6z6-9Ok71aIyV3ABQqTsJXOl4DaCRHFuT2PV_dzpRuL3S-vLZk29t5l0iF7JUNVvRNctOjpJUVSfyzho7iXrXaAxDDUKcsnPTwcopRLy0UdMXkw0Sgjkn86Iw0YiDT-5Wzd7OJ2SXBRZdepzqI0yodLa6Z-pnhOwZ2J4x0fIe1BSd9GWhQQXlHv_HKZDYWKhZExOGCIPvABfOBQoT8k8w1fWmd34vgZMN5Y9cbebdIxCdk9G_ufYbHvvPey9aBRebF55Kb0swJQZP3tYQswJoxuVEimebAnJ8Yi62SSzDWfJsleZK64nihNBtfG4JHBXhpbgmsnwRivkbc1XSx9gDrBubjtagU6Uir1Brj5l5xeu_ZNPfo-ZV8t2KE3ICL_Mcz0THbpGwQQDDs1un7ojqMWMzCUD261VjwiJf3AFFu69Lg_-virWsxpVSgbHROhotQZH3Hf5CHd8DCMeUPFMZcOHbJHDbk7QABxC3SQCoXuNIGFIlOBjWWfTez-CPCBy956Oj7XBAfC5x0WAurIEtFjKCFZRV30RJyBQUVjQoYH5PpesJS7SIhK-F6ydKLO_QzVMta2cRRpL0__Gxcl8z08otcZoQvIHZ2lLkq7JfAHPw4tKQUvMJYCeHz6oVfe23PtywR3fR69Valnx4pihE7RS3U3dg29KKXzQqAouYXSPg9tBkSLJ9JU8iLIeMN_eZr-57yR-lDc01kuNskcc6uteaeeRyyojuu7YqDHMmNsPOFP9jE8pmMGy2EQJsS3EzFg3S3eQ3gu_3EW5c_hpsMIygoVqcSBDz9ZNOuCumLT1VzmvcEHvNiyMZqlsxA_p-JHyDH-5xCtBj_ybthsBk8foRhobGhWZ4PzrYDGkgUJcOkchxsbDAY7sbhPMSP7GaivtjPplzTWDZvJKkzs9f61-RgId8qYvI3fLS69sF80fMIQpQK1SeRBSYla4ml88uHPuAZTEoSvtXo9wFJP5fRasA28ELcGwAvDd1LBWFPS2TUTOK69-TCI_hFM1KoKD3SgjnNT7SI-JijJcMFeQRDaKNL81WhZiqmXF8SHLkxH8M3-1NvODNqqospY2vkJqRIBLkyaJE0M9iM5e3MxRBA-l-0O5yrMquWOZaoji4VduB7vPbCx-Vn0Vj7XQvYewQSNZthAEGxsYbm6TSqjHNMNsVoaDRKFrQ9FRjYZSYcYbf92vhW8GhxK5XYzUrHdhUzDePJi8Ri5qzYvqtaTaCHEEhD-omJsf1ouK0nVrxCf5VPlTog9H9Wus6uJpbgpHl8MrjBc32IV-rBckKTi3oq_s7G8T_WCbjVQ2t53jQ65IRoeksRDzByBy18MnXfU2sgEJZd84P3kPqatYVKVX6TTH53AN0tedhEldMcIjz7FaA6zByCWkTLNhC7IQXMr3ib6HG-f5KXJPR5l8wGgCFvxC_M1eouYjCC4mTB_ysViFm_aWc3_-OpmC_5sLiLyuZCpe-qPz_D_fTliOSKrbxtBtxU3nVmIvBNbQ6KZTRgVRdO9HZrz5jtl9_8Y-TtZb0RcFMIgtrA5skjr_pxMRKTbgIjGXNvD5h4V839rJGzgn7-1lFaul6Dvd8AmOp8MOAcIX-FHkFauxtQuVpYphSEQzVls6FJ-OC_tuuyiVV_YNFtPstquwzIyxHnjQL_vWn7IeC7Kgg5BKUZ_7q8tALkiaqrom1F_liF_uLNHYP5pSAg31TawP4ovO1bilG-Nb6WzLVCkU3mYd3AOZrLAyjPeT9hPZnMXIqhQLDq3cyC8KDbZBbqtA_LoaFJfeoVNZFmsF97ltfzVweaDtGFBClG33lq0iBvWV3Fii0GN2FJdUnXV5__x4djih6x4jtyqABwKnScq_qntMbcETm_VqXIqSXuSAjzUn9etxg26IMGfhQihaHQ7Du-z0-ud2qEdXWlL7xzrzagWORRXMagOTxJf_pvwFmFKhxNvRQPIEbQoqRKSXMkdefYv7Dofep-XfUKQdsS16NdGWD-x8xVI8I558QG_XWb75edn-eDZtEyN-bJqFCSdL4xjOAvmDuNWu9ZjKqRxoVEfus0lsIN63tdobP9wi6bKjZStUlLbhkrqToh9vQcXeh33AgHVN5qoZTcMtB1ey1dsixlCAe6uDpx8ErnKyE00UgLOlyUm5kyhJknL2t9nXYpwOHUhnTnkKQ1i6UT69gOieZpQOOW9qtg341BSO6L0iakee-Vp0dkyQ45fOz1z7IXPb1TBbmVwr3SSE5Qsy9FzxmQhpiEOCMyu6d6HS64mvzGbuqQ4fM6N6TL5CpTY-VJWHZHNTAgUvZuFnhjgEwA1vFVDloe_XAIQqYAnW0xRpy1FhTWD9dtkApiqhRj7HGSJUfEjssKyFdOTkTv0YbKpPxJwGxJHTR2YKV22GLAfkzy513ggNrmwGziVbXxA4-v_2XtUKaIztbzDw_fSyVVUA7lRieePFCG_s6qwzi5Pnx1sotaTKCLQHwkVj1vAD1OzVwQ4ibhiRORqn9S-_GtNnmTJChRu2ZQmFHkegUxhbrGiuY1hpohoyO4rFYdNkUbVFNuFYQIgh2m_ds6xn3INllwDw_1qA2Bg6rPj9NPDwVmdBBIiFxyKQUmMhDrSygR4ykBRpKBdUKqu2IdsBUrMz4Mn0n1NUJTxWAuCqnwYuH6LiyK0T2meQbR2-ZEvGLOswkqzb7OJvD8DfsfzUxy4DS8ytPtTxge2WdrM8OY3_4CWKIWENQtVtfAo9sHYNAHTxTL74BiOwdR-WYFDr-hy0)

***
### **Modelo de Conectores**
Especifica los **protocolos de comunicación** e interfaces de integración.

[Ver Modelo de Conectores](http://www.plantuml.com/plantuml/svg/bLZDRkCs4BxhAQQz131WR8kYbo8rLb5KrstyivPtjqLH66Df8hEHIIr99Pkj-mXzb3tj8-J52bAo_kMakSGSpimt70s77_bQQPGwEoGm5n4bmXESGYqaAUShlQS30JweiP38OtBK7UCfIZp03iExM8gCHvv8X0GjaQiK9N5TqphWnpafXJ45x1F1TzzyKvkCKWRVVb-Ng3r6ue7n66unKUHy5T4jumHhtzkuY-cDNzDD62Vzc188gVV2SIx04_oMnPd4a3rzuH0HaD8aIMYM2WLlvpTWJ26iLbYvOroJlCMGBY_tMgTRIKfF9l2t0m1mrLhi3Olt-Yh9oCx-9BZEvLS9XdUvXP0HoLnwZVBEAl_JZnVBDDmgBGaFZCVdGQUIYByODTSUW3ta7sRx8QEC1b6N-OT_AMAXFW0PeSOTAjgcGYJd5-ezuilNQPK7C4CCzxHDfT0YF0FwEoM9U7WHubGa4N4feY58kYUkYoyw2BXY_Evb2oHAhV8GsaTDacEonPGDehtV4-eNmNbxaoVKWn_nWNPAX7TqPdlWFV68v8lmLfbC4mDMGml58HMSkBwyL2JlMJXSdsx2GXhSYl_qEurHqmC-dg_0G1Cb_zVpJeexaeEEvqpfnxLGGpwT2_ZH_86tdA-M2t-nyGDOhMSBRxPoR_mWdtLAGFZ3InXnJV2UTdz2FLseu85ssz3EzrdCdxxSiwHZT10xbb2FdRkQmJHFd36gSeWAC6NRGb0t2QnZ9amlTZDDNBCmxyuTMCpqVbj8XboiA6AHK1rRMqtF6S-usPKecUZOCpibv6EVZwNya97I60a9WJjrEzOAOzmA6Uv9QObQoA48RaJyz5cP57Hy929cPaOzjuerfK9gwkP0sWd6upuFnHaCLxOwZMrPf-QB5mT1BglRNQ4YWtgDMYXO2QLZIS6Rcmvwca-fRRHhb9hflR2cYFK5736rjTsvKsL2n0d17DEkMMpdjWTCLL-E55pFtCMhuEt2tNHiDNuyPKVLjzh2zpRBjH_0pvlDwjNQ3pR5FYkx7dmzE_4Ye_CrD5a2Ah33KF1SoMcOkglPcfI-pP8UG_FBjEwcYSTac35z9GdlIFQOXRd2TfThz2udNg-yCokPhbUUyTpX7oRDHZQmdE2akYeErI4dvR0yVdl3lFPXxYy2znT__VIlUoRWEN65Vv5aQ13R_ALMoKE1krDtMMvK9lY06xkZQpxwOxvo0z_yltOto-1Cr6OJsGraqDeC21L4kw5ulJVhu1erkc58QiWy_23Lyy5whlUpVoP8krCDGeSk6GWh6qegASK4doF7EA_KFXSgrte-KF-TlpYVJzysQvkE5j521Rba85Hh6OXCXep7v-nLeTCRfF_RnbylpeTeAPcm44rsPY1Eae4efoGI4MB2Fc5Or6ZNIKpYcLo-zw-2fVUhVwwNRHWTKh4cj5kuJknozf0FXu1-coqNlVJ4tCKAaZ6UG8qtE1KZWN4a7lXuqcwS3VenfDGSbbfr5k9Sr85D7EKHuTJqIjko3Pz-m5WQ5cZSrgb9DLqODib7PxhBBUnDzP3n4nNAstH4W8aM88b7x60MBvo6wogULczk3YkrBd97KaRPqwcx8XWdT6iyTncFSm6dvlpq6G7LqsSUIi6nlOO2hzkeEvAERa5FciDgkQsctHp2E4jx0-z8AeTTJkPSm8gaOaeJ3nd28vWEFR34HbiVpdn3hJueDLeDlZaijUeCp5IOPLuHKrgoNSOYuTIhk5fakxNt15eckDF2MyQrlLHHkuvLhvPp0ROvmwaxztsOelhQBRwL_ePMsSXRHaF5rRGgdRMIMv7Dl34BPTwKeE1iK90sfrD0HHMsgLjhN6Zr71DTKQqfD0w4ngXmM6VEJkUwyFzGhMwRJkUd2KZ2fA-Eh4tVeT8ZgxHF5z5XfUQ5jNv2lVCNNdv6NVitvc8mNRlp4y5CA2OUWHOfcA_i77-4qSWJ9cvpx9A2SV4YQdfpzIew6i7HEOv6VlMsE1eTHwCDInkQLcXlzwFHqJas2FonkcYugvawNfhNr1_ALyM9-obBBbyPuSIQjidrqHuP9G-lszidlyaxaX7LFRHOxl5q8tnZngS0yiUxoG8byh-mRjxYdSVhOWmh8P8wl7c9ctWCUTswJGYFUNSwNHyA-_m5Rk8UKB8a4NK7JPvsB5g57HR6ve5iiXQg4NMJDXtzObZFkNqNcsmaYnk0DIfqV4-xmFu6GvJ6cXtejEBYdMjoW_V8emgRU9INb-Ey9XvbX-G_)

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

### **1.3. Se incluye la vista de información con los modelos de datos, flujos de control, estructuras de datos y estrategia de replicación (10 puntos)**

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

- **Modelo de Datos**: [Descripción del modelo]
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
