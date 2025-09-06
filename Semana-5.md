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
# Vista de Despliegue

## Modelos de la Vista

### **Modelo de Componentes**
Representa la **organización estructural** y responsabilidades principales de los componentes, enfocándose en las decisiones arquitectónicas aplicadas para cumplir con los ASRs.

[Ver Modelo de Componentes](http://www.plantuml.com/plantuml/svg/dLhDajis4hxpAH1Viiif9RPJMvjAEQfmA7bMLJEIBChZpSOf5KJsKB0XW0R06O-Z7FQI1qYUOAlsieUSNFi4yoRx95i0I12aACquFanP-6bytVZGw6xmEwcmKEMMeWkU0UKntnQS0LCWWy_K1hQ0y8qSS85P3e5yIrY11TwYDKxVveANB8ivvG8fWPaii02cl55R_Fu2fCGv9EG3eAyUF_OwiuAW9t_nM-G6P_o6i1nTOIeX-2o3Ay80BSRnCfgUdO-ziMaDD56t5920L66MKnyZ9GpKRG682xNXGT_aPyzIIe2f0IwAuH3z5224q6b7jtEIRzGfBS7qFkTCsVPJYjEtmS_zSd511ZbMS8Dl3mgUMQj-WjGjIGMN8Av92iVndWa0zac0R-JWFidV0wNyvbEaPbZXDPRtW8rlyITXJOb8Iw86Qm7uBOY3mkU4lVqKkV1UWM2Otck8Lnl0we3au7FqhVw7ucWUeT4OpHVZP3nTHl7axhUfxGiKpq5jGA2VWWAdRt4Ew56C2umoG7C14fZ2ARdxo1uXB55HjIZ2sOhYMpDFh-wmen-YWf8KfuGpz0hMw08oafH5GMz_H1sMOubkO8sBueY82tvDw3r2jdnDADHop1_258Whd09wD8bA1KnL0cCp5umsn0fQuL9jzcPf8wGamzdiwaeVO3k3sn_DGbO1DCZu3HliItJGt8Wz2OmhG4Ap3_4hto1XMDlXxgErPGK-34t_0d2gq9ElqGbQtXQGf88K2fqWykHh1kyjArx5qHbw-iKJ54Ne1CsYKctGqoyUcpvWcLdy49IsMTjeBku-wdtf0pJ5Ybm3Ulp5Nv-Y4pH-Nt3JMPbnS4M4r2WZUSlIH761Ay_ZuFpSnzreFa5dqNByAlh-0SpLewDNYTapN923L7sLMC7MFsfkjRsFdPxVT2ScPWJXPYsVNbf4npTg6QNQhEHrshV-c6AfI8pJ3VIkBx225ILRea3qy_iCf3wFqNnYEQeLtkPRTVmWL6Fxg7zkLbjYYQKTrM1e41YxE5QtrgpLRNerxUmqNntNtoVVS77DbU9RJSPc6yAmsgvwesDWIc1AFk2CLqpiR2owVcgRIxNvKl_vW4xG0Yj0HbN2yWSmy68IBsR9U74vYIUpv04aFB_xc9FK_7SAEKy9DzPSbv8maB95IlF7IHZnBM6MNHDshHskg2OJyvEBsrN6jvYmQleHUiu5pyfKSTbFpS9sEtOUbtGDa7411sH9xQ49Y9OmzvyUoZfiLhSQYoDITzebfYGpxFMmsBbkxMjCzzVsj7IawrtDLy6DF2wxxJHxRH26DNBjEzkch1Yh_ur68yrBABWaUe-r-zJRZH9UYhHcgVxdYnjDekcNoSjfj7JTBS_-yt62NMfwMIDAJ44-c5XsuW4c64dtSIfUNFHFJyNs8OIy998SX72jEn_CHCyAn88_IC85K4D1aDNjLqrBnRPtV09vIRPw9Ay0s_4Me18wMDk3w0pOa70VLMMc9lZm43ZrNU_HzTeathTT61f3LVIjzF2e6xzO98VfUZRNdRD2aItvq9o2HQcm_4EadKD6iifjS961UBWxj3FxEMD5FO1vZLVk5zIuwGF2Pk9T2LBXZ0kKH6VHeMEKunKNwUOuX-U2fo2vRnHYLIa4J-yZPVU6QR2tkT8AZZaN6M7c76ZuzS79yIhLNVjudMcRGBWFeMSsD_0G86STxumS1j1cUFy6XM5Z3BGai2su3cgfxwE9L8AiImKPCa4REZ7aTmCE785FOVSvpudKSPenAwr-FTmpk_dzh6e47Y9dTL0rEUjZsYzAy5B1YXVgFaWUt_ebcQqbB7-mnsuRYJHA7NJSZV_XpEXK1RTxEXmuA6Ec1EJrj0mekOOzKhh_jApi67e0fiFGXCHxg7mBkM7teMYpVbze6FPxPO_nPvpd5D1iCLXoJYKwGHVdhZEYEHT4RRb4VuDItFskbUD_pAb735FYTXGpJ6y_YVOwS1BgK70gJE-363PX2YZ9WQK4-v4xMPFzYIsvRb_wHdRseXTF69vMwG4oA2mCyBRZEPPAfpOdw8Apd8zEqUmychlkH0d0MrswZ6e37jgCtYndCds-YCR9Sl4oNhvSH2QJkZ_LcR0hWK4gKQQg5DZbtaItryrm9EE9nBkIAB2pHqIGd6GO5LnOVrhTQbjJmzKsAzxc_OJGU9CNIMyg3LhKQbtA8nFHwFn5x-IClZiuRTg_7kEAN97KLilkPTrfANrToJxQzWrCyNDCTHfGEoGFe3zoMg7GRkyvPhnKrTRezjMLQTb7vbPtbDx7az5tZIFoLk_gxGRjBTdd4Lpr4OGaKfbJg7-FS6qQNSljCA0kxw97UaCMe-GrctEfSW79Y_FNx4yN9LLa4FtZpxQCQRlaAbiZlpJS8wu-P96YMBvc2p15C6ckMKjN9tq1EU7Chh3LqnuWlbC1UirYMafT6bb0HkGUSA5RLwc9EnuWEVdgDOle5gV0iBt3q6pz1XINBT1t7olKygkLj1MvVkaUx-VvAIzP2a8RcbDjZvWpU6yIezxJKEHhE-FuCQZmBlKx3aurQJ6rX5MsIHsRDk9fkVKEKLRzxZz3sevrG4UooiaRwnvRep9bPSagt5w_WGF8j7aQqrHhSCOAplig5HurwsEpfxXZbpjzNJLzehZqiAMOjzSk8cyhuJQiaU33xZkx-ixAHPKUex5znR0wrqyQXrrtR1zJqAbzJ36L_htt5LqTi8shgh7NA-lQdurRBd1X-DZpfABFAIxa2XVaE2ShP1MmQWjjsu6WqKObPy0fJqrfiYcvvi3tL-ler5YyiqgDrmsefVNjncojTSLhec-93DsYs9IDCfisDvtgzlXz6XN6wMbtZiuvpj0ffbWJe_USRm1JjLcb6qZV7hnf_pvO7AYtPqs2PO9QFudg28afBxDNMAMRNabRKC8FVmxErWbJly-YFCzz0BsxVS6PBjS1Jp0jhN69DKBlyAN0EhNQypjQMJXqruFnX1T6e_h2x-hNSbMvJbLIcoT9boBrAzFQCSUiZWez--8xA0zwXSlrTd5MEFoSoE7gHAN9U1ujej5iWIudoSlel0f5UvuX1pziI9O1-z4ATOy-GVFyqndIgSEZeDFG6TuNocgWyMmwZfUpnJX1-dKrdaJduqHtFAVb6uuAGLXA2ao_gH_Bq63OUfiO3D55awqGBeFwJN4mh9uzl5T4rrQzl-ZVzUjIq-HNzPlMfhpLjBKB8S7dDjuUP89S0qDOf9igB8V0A-4CXbumtQdQjFgyC78mzEfPNksc1QpTtgvK19-tOq9dsWuoxmhjmURTZ44dTniCtSsg5sjVPgcu-rqdfpBmadKzexv176cZwKo_iS-cumH5YnSl9yjnlBpxRJg9emJDPmkqlFjdl3I_B9q3anagNkYyiB5T6DwR5OLXKESj9peD2NGn3isnqdSTEj79J12LYW-aleLOZlJD18A2b87B1eFEKrkpIs7OhLE6OT0aeDNIWVvM1tI4Oae8UhtjtR-qhO9k33ysehfBkvpOtxamD3Nb0HhBL11jWKhPnIX1JMoFwW0vy296a2YA9oEh-XKcb5-3EBYgstEtP1NPXs7G2l-H7-S7CMUof0fBcu0lxlwpbneSjh7FmZ2qXKJlHgXKzJ83cn0qsdg5oXEKW3HQFr3XRW0LXdEiXDwxJWZMsksDKiNxu3acT725xHE-Nar0MXOWxEO78trYwfUfCOKSCmKU45Tkc4qljRCqXsGqFjUlM6UBw2AgZWI5N4-g36QG1xjlKHZ6N2jURVAW-bZCPX_kWx4mHD_kWbqOZYcOP20CTs4u0asama0p3UPhcJ3SMS5ZdNO1LwJWibzU-yEJNVEH2iZQj--UwU_Hld4VQWsZ3oLzzgLk71e9hQ-nTjurKCsqNs8DfrXWzWRxCziLhLtxol3NDHzS3Iz1PD1QsOzjTdM4AlKXhcRRZwg6qHOBGYdt9pUvuEuKIv0k7_SNrXzF3ME2cJzpBuBVTJXMYz2VI0qNNBQKtW_QFUGslN0OpATGmwKWkGTTx-oosT8w2wjsz7-__8gIkuywADxPwtfUtobe0SRpxQQG2wx7_lk_pWNlx2KvifUa-PAb6VVBR-WIX7P_TDVoV_7YvSWRzckT7-tSHQCFpH942eBBUYImp1w68FWEM5PkwVy1)
[Ver Diagrama de Componentes](![ModeloComponentes](http://www.plantuml.com/plantuml/svg/dLhDajis4hxpAH1Viiif9RPJMvjAEQfmA7bMLJEIBChZpSOf5KJsKB0XW0R06O-Z7FQI1qYUOAlsieUSNFi4yoRx95i0I12aACquFanP-6bytVZGw6xmEwcmKEMMeWkU0UKntnQS0LCWWy_K1hQ0y8qSS85P3e5yIrY11TwYDKxVveANB8ivvG8fWPaii02cl55R_Fu2fCGv9EG3eAyUF_OwiuAW9t_nM-G6P_o6i1nTOIeX-2o3Ay80BSRnCfgUdO-ziMaDD56t5920L66MKnyZ9GpKRG682xNXGT_aPyzIIe2f0IwAuH3z5224q6b7jtEIRzGfBS7qFkTCsVPJYjEtmS_zSd511ZbMS8Dl3mgUMQj-WjGjIGMN8Av92iVndWa0zac0R-JWFidV0wNyvbEaPbZXDPRtW8rlyITXJOb8Iw86Qm7uBOY3mkU4lVqKkV1UWM2Otck8Lnl0we3au7FqhVw7ucWUeT4OpHVZP3nTHl7axhUfxGiKpq5jGA2VWWAdRt4Ew56C2umoG7C14fZ2ARdxo1uXB55HjIZ2sOhYMpDFh-wmen-YWf8KfuGpz0hMw08oafH5GMz_H1sMOubkO8sBueY82tvDw3r2jdnDADHop1_258Whd09wD8bA1KnL0cCp5umsn0fQuL9jzcPf8wGamzdiwaeVO3k3sn_DGbO1DCZu3HliItJGt8Wz2OmhG4Ap3_4hto1XMDlXxgErPGK-34t_0d2gq9ElqGbQtXQGf88K2fqWykHh1kyjArx5qHbw-iKJ54Ne1CsYKctGqoyUcpvWcLdy49IsMTjeBku-wdtf0pJ5Ybm3Ulp5Nv-Y4pH-Nt3JMPbnS4M4r2WZUSlIH761Ay_ZuFpSnzreFa5dqNByAlh-0SpLewDNYTapN923L7sLMC7MFsfkjRsFdPxVT2ScPWJXPYsVNbf4npTg6QNQhEHrshV-c6AfI8pJ3VIkBx225ILRea3qy_iCf3wFqNnYEQeLtkPRTVmWL6Fxg7zkLbjYYQKTrM1e41YxE5QtrgpLRNerxUmqNntNtoVVS77DbU9RJSPc6yAmsgvwesDWIc1AFk2CLqpiR2owVcgRIxNvKl_vW4xG0Yj0HbN2yWSmy68IBsR9U74vYIUpv04aFB_xc9FK_7SAEKy9DzPSbv8maB95IlF7IHZnBM6MNHDshHskg2OJyvEBsrN6jvYmQleHUiu5pyfKSTbFpS9sEtOUbtGDa7411sH9xQ49Y9OmzvyUoZfiLhSQYoDITzebfYGpxFMmsBbkxMjCzzVsj7IawrtDLy6DF2wxxJHxRH26DNBjEzkch1Yh_ur68yrBABWaUe-r-zJRZH9UYhHcgVxdYnjDekcNoSjfj7JTBS_-yt62NMfwMIDAJ44-c5XsuW4c64dtSIfUNFHFJyNs8OIy998SX72jEn_CHCyAn88_IC85K4D1aDNjLqrBnRPtV09vIRPw9Ay0s_4Me18wMDk3w0pOa70VLMMc9lZm43ZrNU_HzTeathTT61f3LVIjzF2e6xzO98VfUZRNdRD2aItvq9o2HQcm_4EadKD6iifjS961UBWxj3FxEMD5FO1vZLVk5zIuwGF2Pk9T2LBXZ0kKH6VHeMEKunKNwUOuX-U2fo2vRnHYLIa4J-yZPVU6QR2tkT8AZZaN6M7c76ZuzS79yIhLNVjudMcRGBWFeMSsD_0G86STxumS1j1cUFy6XM5Z3BGai2su3cgfxwE9L8AiImKPCa4REZ7aTmCE785FOVSvpudKSPenAwr-FTmpk_dzh6e47Y9dTL0rEUjZsYzAy5B1YXVgFaWUt_ebcQqbB7-mnsuRYJHA7NJSZV_XpEXK1RTxEXmuA6Ec1EJrj0mekOOzKhh_jApi67e0fiFGXCHxg7mBkM7teMYpVbze6FPxPO_nPvpd5D1iCLXoJYKwGHVdhZEYEHT4RRb4VuDItFskbUD_pAb735FYTXGpJ6y_YVOwS1BgK70gJE-363PX2YZ9WQK4-v4xMPFzYIsvRb_wHdRseXTF69vMwG4oA2mCyBRZEPPAfpOdw8Apd8zEqUmychlkH0d0MrswZ6e37jgCtYndCds-YCR9Sl4oNhvSH2QJkZ_LcR0hWK4gKQQg5DZbtaItryrm9EE9nBkIAB2pHqIGd6GO5LnOVrhTQbjJmzKsAzxc_OJGU9CNIMyg3LhKQbtA8nFHwFn5x-IClZiuRTg_7kEAN97KLilkPTrfANrToJxQzWrCyNDCTHfGEoGFe3zoMg7GRkyvPhnKrTRezjMLQTb7vbPtbDx7az5tZIFoLk_gxGRjBTdd4Lpr4OGaKfbJg7-FS6qQNSljCA0kxw97UaCMe-GrctEfSW79Y_FNx4yN9LLa4FtZpxQCQRlaAbiZlpJS8wu-P96YMBvc2p15C6ckMKjN9tq1EU7Chh3LqnuWlbC1UirYMafT6bb0HkGUSA5RLwc9EnuWEVdgDOle5gV0iBt3q6pz1XINBT1t7olKygkLj1MvVkaUx-VvAIzP2a8RcbDjZvWpU6yIezxJKEHhE-FuCQZmBlKx3aurQJ6rX5MsIHsRDk9fkVKEKLRzxZz3sevrG4UooiaRwnvRep9bPSagt5w_WGF8j7aQqrHhSCOAplig5HurwsEpfxXZbpjzNJLzehZqiAMOjzSk8cyhuJQiaU33xZkx-ixAHPKUex5znR0wrqyQXrrtR1zJqAbzJ36L_htt5LqTi8shgh7NA-lQdurRBd1X-DZpfABFAIxa2XVaE2ShP1MmQWjjsu6WqKObPy0fJqrfiYcvvi3tL-ler5YyiqgDrmsefVNjncojTSLhec-93DsYs9IDCfisDvtgzlXz6XN6wMbtZiuvpj0ffbWJe_USRm1JjLcb6qZV7hnf_pvO7AYtPqs2PO9QFudg28afBxDNMAMRNabRKC8FVmxErWbJly-YFCzz0BsxVS6PBjS1Jp0jhN69DKBlyAN0EhNQypjQMJXqruFnX1T6e_h2x-hNSbMvJbLIcoT9boBrAzFQCSUiZWez--8xA0zwXSlrTd5MEFoSoE7gHAN9U1ujej5iWIudoSlel0f5UvuX1pziI9O1-z4ATOy-GVFyqndIgSEZeDFG6TuNocgWyMmwZfUpnJX1-dKrdaJduqHtFAVb6uuAGLXA2ao_gH_Bq63OUfiO3D55awqGBeFwJN4mh9uzl5T4rrQzl-ZVzUjIq-HNzPlMfhpLjBKB8S7dDjuUP89S0qDOf9igB8V0A-4CXbumtQdQjFgyC78mzEfPNksc1QpTtgvK19-tOq9dsWuoxmhjmURTZ44dTniCtSsg5sjVPgcu-rqdfpBmadKzexv176cZwKo_iS-cumH5YnSl9yjnlBpxRJg9emJDPmkqlFjdl3I_B9q3anagNkYyiB5T6DwR5OLXKESj9peD2NGn3isnqdSTEj79J12LYW-aleLOZlJD18A2b87B1eFEKrkpIs7OhLE6OT0aeDNIWVvM1tI4Oae8UhtjtR-qhO9k33ysehfBkvpOtxamD3Nb0HhBL11jWKhPnIX1JMoFwW0vy296a2YA9oEh-XKcb5-3EBYgstEtP1NPXs7G2l-H7-S7CMUof0fBcu0lxlwpbneSjh7FmZ2qXKJlHgXKzJ83cn0qsdg5oXEKW3HQFr3XRW0LXdEiXDwxJWZMsksDKiNxu3acT725xHE-Nar0MXOWxEO78trYwfUfCOKSCmKU45Tkc4qljRCqXsGqFjUlM6UBw2AgZWI5N4-g36QG1xjlKHZ6N2jURVAW-bZCPX_kWx4mHD_kWbqOZYcOP20CTs4u0asama0p3UPhcJ3SMS5ZdNO1LwJWibzU-yEJNVEH2iZQj--UwU_Hld4VQWsZ3oLzzgLk71e9hQ-nTjurKCsqNs8DfrXWzWRxCziLhLtxol3NDHzS3Iz1PD1QsOzjTdM4AlKXhcRRZwg6qHOBGYdt9pUvuEuKIv0k7_SNrXzF3ME2cJzpBuBVTJXMYz2VI0qNNBQKtW_QFUGslN0OpATGmwKWkGTTx-oosT8w2wjsz7-__8gIkuywADxPwtfUtobe0SRpxQQG2wx7_lk_pWNlx2KvifUa-PAb6VVBR-WIX7P_TDVoV_7YvSWRzckT7-tSHQCFpH942eBBUYImp1w68FWEM5PkwVy1)

***

### **Modelo de Nodos**
Documenta la **distribución física/virtual** de componentes y las estrategias de alta disponibilidad Multi-AZ implementadas en AWS.

[Ver Modelo de Nodos](http://www.plantuml.com/plantuml/svg/dLhDajiuahxhAJ2Es6YFNFHFUtjckyAj61Qbhj6kIf95sPxjs0X5YioYC4K1R02KIzxgfvZRtkO1-kH7g1VRJO2KI8bKoUj3XKKclln1_Y69lsW3okJhbDt865Cvbh7KdJ-O5QwHmMVjIGKYmOw-uo831MksXEWkKJ8NSI1JgPXH87G62eMfKAtX_WQrXWH3_WNPszUlAo_ZZBCtFrIVw1N4yZCN2Rk5L6Fd3p7USe5iDWZc_lXwDAZGfboWsMR8f38hsUbynm8fRdcIAuZuurV1OcIe3IgKXcTIimyt8qPBcI3bw7MCEaiv9dbLCI5ZVFTEOSAbwFNOVtSOO-pgGDiHJrRcAitHllrP2kEUNwKGtRaLKiMetDC-g3jB_DiH7zW0Js79KswstXSfy3JBQuKepkRfg8-PHdATvGOz-jNAR-9s_5nU1VaninWCB44_mSrg5spXVEKiSODk4AsUuFMVcARoyrcChcKQer0oRk2qjexDHNAQsvIBk_EKGimiSODIiV0mJjgPV5eXcBEu12iPoHHCqrP5AKTXl1WtF3gnLR114QCwYzqqLrbAl2hCG1b-2v4XHnG6k41rsYz2WvYsHjjlZT2bsxKY-ocFy1j1VyqnRqUyuTfiPrAt8NQ-Op_HFpQUz2SXwmzOC1eEnlE1UzoXJM3F-bndKdF3DrApmEu8FcF7cmEQkKSBzqWNKfNIicT-blAeI8QVSCbc296nK1MpWsQVSRc0B3kn-kRnwuQd3e2DmV0DDk2ivPAdk8EoVuGqo1Hj8fEtDKxTxg5yuTJlTkqxn-ZDlx4NRBxDC8mKpvnxJvLC56hDDsZN-0NQvFQM2e9tovKsB3GA32PR-mf5RCLe4-f0xBfSXUPMPwX9vyp0Nh_yy_Vi1HlSPzA-zFLMHA6H2X9aBrZuViGBrjVJaBrWmUC_rrI4Xi9Wei1mAUfILlnaDhWUFlvZpFnF8PlEXkDWEFL7DMUXDpDChAYvzX2qyTxGrkpg5sYMARu6jLsuPuMRs3yberycOv_yiJyCfvFny6eu6lRzFlCBNivcnEyNAO0gftLImQbknH3lMGFnRgffe1byMRo1WljEWZqqgJ88GlOpg0GCiY3DgNepttbQhMA1PhUER14viaKL-S2HfqDs3GO_mvPQ1EUn3UuB6Ky-BtOF5z26bviL2r5Hq9q6pCtg3Bofad4UcRCWCqTx1kg4Sl1Pc3PRdu4u51iKHghjMQYyf3u3EVIlVJPHqGer1IvLgHF86X9e1Ftjb6lD-Y6RIcqIXU7x4Pkwc23ummQ5pEm8zQ88dLRVgY2--U7bFHk8X0kieXu0eYLezuNaIkOYGci1WH6b1pQLCctoXMJfQCyrmI05RNX03HAROSnrrGgrlWaqKqJmfFuEviylxtVXIkU7O_qTsf7o9yKDtuUlmd5O5VAevQAgKpvxKbWN4bCb8oeW8c7lgPmJRbdNTz5W7vmH2H-oc79L4z0-04w3ZQNXjpoobO3DPSQZ0o1H8LWO8cZ5wYF4R8I6Dg99fZZzzSZwlvrT3gw-kHmidoW7osyl1rVdbODbgnUCPCAruP4-Ausb9NKbuopRWa7c1jaaCtpDl-3f9AQ8zWpCkOBeZdpr765DGNoEh9X9PSu5LYNr6SZ1xEOip4Yj6z6-9Ok71aIyV3ABQqTsJXOl4DaCRHFuT2PV_dzpRuL3S-vLZk29t5l0iF7JUNVvRNctOjpJUVSfyzho7iXrXaAxDDUKcsnPTwcopRLy0UdMXkw0Sgjkn86Iw0YiDT-5Wzd7OJ2SXBRZdepzqI0yodLa6Z-pnhOwZ2J4x0fIe1BSd9GWhQQXlHv_HKZDYWKhZExOGCIPvABfOBQoT8k8w1fWmd34vgZMN5Y9cbebdIxCdk9G_ufYbHvvPey9aBRebF55Kb0swJQZP3tYQswJoxuVEimebAnJ8Yi62SSzDWfJsleZK64nihNBtfG4JHBXhpbgmsnwRivkbc1XSx9gDrBubjtagU6Uir1Brj5l5xeu_ZNPfo-ZV8t2KE3ICL_Mcz0THbpGwQQDDs1un7ojqMWMzCUD261VjwiJf3AFFu69Lg_-virWsxpVSgbHROhotQZH3Hf5CHd8DCMeUPFMZcOHbJHDbk7QABxC3SQCoXuNIGFIlOBjWWfTez-CPCBy956Oj7XBAfC5x0WAurIEtFjKCFZRV30RJyBQUVjQoYH5PpesJS7SIhK-F6ydKLO_QzVMta2cRRpL0__Gxcl8z08otcZoQvIHZ2lLkq7JfAHPw4tKQUvMJYCeHz6oVfe23PtywR3fR69Valnx4pihE7RS3U3dg29KKXzQqAouYXSPg9tBkSLJ9JU8iLIeMN_eZr-57yR-lDc01kuNskcc6uteaeeRyyojuu7YqDHMmNsPOFP9jE8pmMGy2EQJsS3EzFg3S3eQ3gu_3EW5c_hpsMIygoVqcSBDz9ZNOuCumLT1VzmvcEHvNiyMZqlsxA_p-JHyDH-5xCtBj_ybthsBk8foRhobGhWZ4PzrYDGkgUJcOkchxsbDAY7sbhPMSP7GaivtjPplzTWDZvJKkzs9f61-RgId8qYvI3fLS69sF80fMIQpQK1SeRBSYla4ml88uHPuAZTEoSvtXo9wFJP5fRasA28ELcGwAvDd1LBWFPS2TUTOK69-TCI_hFM1KoKD3SgjnNT7SI-JijJcMFeQRDaKNL81WhZiqmXF8SHLkxH8M3-1NvODNqqospY2vkJqRIBLkyaJE0M9iM5e3MxRBA-l-0O5yrMquWOZaoji4VduB7vPbCx-Vn0Vj7XQvYewQSNZthAEGxsYbm6TSqjHNMNsVoaDRKFrQ9FRjYZSYcYbf92vhW8GhxK5XYzUrHdhUzDePJi8Ri5qzYvqtaTaCHEEhD-omJsf1ouK0nVrxCf5VPlTog9H9Wus6uJpbgpHl8MrjBc32IV-rBckKTi3oq_s7G8T_WCbjVQ2t53jQ65IRoeksRDzByBy18MnXfU2sgEJZd84P3kPqatYVKVX6TTH53AN0tedhEldMcIjz7FaA6zByCWkTLNhC7IQXMr3ib6HG-f5KXJPR5l8wGgCFvxC_M1eouYjCC4mTB_ysViFm_aWc3_-OpmC_5sLiLyuZCpe-qPz_D_fTliOSKrbxtBtxU3nVmIvBNbQ6KZTRgVRdO9HZrz5jtl9_8Y-TtZb0RcFMIgtrA5skjr_pxMRKTbgIjGXNvD5h4V839rJGzgn7-1lFaul6Dvd8AmOp8MOAcIX-FHkFauxtQuVpYphSEQzVls6FJ-OC_tuuyiVV_YNFtPstquwzIyxHnjQL_vWn7IeC7Kgg5BKUZ_7q8tALkiaqrom1F_liF_uLNHYP5pSAg31TawP4ovO1bilG-Nb6WzLVCkU3mYd3AOZrLAyjPeT9hPZnMXIqhQLDq3cyC8KDbZBbqtA_LoaFJfeoVNZFmsF97ltfzVweaDtGFBClG33lq0iBvWV3Fii0GN2FJdUnXV5__x4djih6x4jtyqABwKnScq_qntMbcETm_VqXIqSXuSAjzUn9etxg26IMGfhQihaHQ7Du-z0-ud2qEdXWlL7xzrzagWORRXMagOTxJf_pvwFmFKhxNvRQPIEbQoqRKSXMkdefYv7Dofep-XfUKQdsS16NdGWD-x8xVI8I558QG_XWb75edn-eDZtEyN-bJqFCSdL4xjOAvmDuNWu9ZjKqRxoVEfus0lsIN63tdobP9wi6bKjZStUlLbhkrqToh9vQcXeh33AgHVN5qoZTcMtB1ey1dsixlCAe6uDpx8ErnKyE00UgLOlyUm5kyhJknL2t9nXYpwOHUhnTnkKQ1i6UT69gOieZpQOOW9qtg341BSO6L0iakee-Vp0dkyQ45fOz1z7IXPb1TBbmVwr3SSE5Qsy9FzxmQhpiEOCMyu6d6HS64mvzGbuqQ4fM6N6TL5CpTY-VJWHZHNTAgUvZuFnhjgEwA1vFVDloe_XAIQqYAnW0xRpy1FhTWD9dtkApiqhRj7HGSJUfEjssKyFdOTkTv0YbKpPxJwGxJHTR2YKV22GLAfkzy513ggNrmwGziVbXxA4-v_2XtUKaIztbzDw_fSyVVUA7lRieePFCG_s6qwzi5Pnx1sotaTKCLQHwkVj1vAD1OzVwQ4ibhiRORqn9S-_GtNnmTJChRu2ZQmFHkegUxhbrGiuY1hpohoyO4rFYdNkUbVFNuFYQIgh2m_ds6xn3INllwDw_1qA2Bg6rPj9NPDwVmdBBIiFxyKQUmMhDrSygR4ykBRpKBdUKqu2IdsBUrMz4Mn0n1NUJTxWAuCqnwYuH6LiyK0T2meQbR2-ZEvGLOswkqzb7OJvD8DfsfzUxy4DS8ytPtTxge2WdrM8OY3_4CWKIWENQtVtfAo9sHYNAHTxTL74BiOwdR-WYFDr-hy0)

***
### **Modelo de Conectores**
Especifica los **protocolos de comunicación** e interfaces de integración usando notación UML estándar, mostrando únicamente las conexiones esenciales.

[Ver Modelo de Conectores](http://www.plantuml.com/plantuml/svg/bLZDRkCs4BxhAQQz131WR8kYbo8rLb5KrstyivPtjqLH66Df8hEHIIr99Pkj-mXzb3tj8-J52bAo_kMakSGSpimt70s77_bQQPGwEoGm5n4bmXESGYqaAUShlQS30JweiP38OtBK7UCfIZp03iExM8gCHvv8X0GjaQiK9N5TqphWnpafXJ45x1F1TzzyKvkCKWRVVb-Ng3r6ue7n66unKUHy5T4jumHhtzkuY-cDNzDD62Vzc188gVV2SIx04_oMnPd4a3rzuH0HaD8aIMYM2WLlvpTWJ26iLbYvOroJlCMGBY_tMgTRIKfF9l2t0m1mrLhi3Olt-Yh9oCx-9BZEvLS9XdUvXP0HoLnwZVBEAl_JZnVBDDmgBGaFZCVdGQUIYByODTSUW3ta7sRx8QEC1b6N-OT_AMAXFW0PeSOTAjgcGYJd5-ezuilNQPK7C4CCzxHDfT0YF0FwEoM9U7WHubGa4N4feY58kYUkYoyw2BXY_Evb2oHAhV8GsaTDacEonPGDehtV4-eNmNbxaoVKWn_nWNPAX7TqPdlWFV68v8lmLfbC4mDMGml58HMSkBwyL2JlMJXSdsx2GXhSYl_qEurHqmC-dg_0G1Cb_zVpJeexaeEEvqpfnxLGGpwT2_ZH_86tdA-M2t-nyGDOhMSBRxPoR_mWdtLAGFZ3InXnJV2UTdz2FLseu85ssz3EzrdCdxxSiwHZT10xbb2FdRkQmJHFd36gSeWAC6NRGb0t2QnZ9amlTZDDNBCmxyuTMCpqVbj8XboiA6AHK1rRMqtF6S-usPKecUZOCpibv6EVZwNya97I60a9WJjrEzOAOzmA6Uv9QObQoA48RaJyz5cP57Hy929cPaOzjuerfK9gwkP0sWd6upuFnHaCLxOwZMrPf-QB5mT1BglRNQ4YWtgDMYXO2QLZIS6Rcmvwca-fRRHhb9hflR2cYFK5736rjTsvKsL2n0d17DEkMMpdjWTCLL-E55pFtCMhuEt2tNHiDNuyPKVLjzh2zpRBjH_0pvlDwjNQ3pR5FYkx7dmzE_4Ye_CrD5a2Ah33KF1SoMcOkglPcfI-pP8UG_FBjEwcYSTac35z9GdlIFQOXRd2TfThz2udNg-yCokPhbUUyTpX7oRDHZQmdE2akYeErI4dvR0yVdl3lFPXxYy2znT__VIlUoRWEN65Vv5aQ13R_ALMoKE1krDtMMvK9lY06xkZQpxwOxvo0z_yltOto-1Cr6OJsGraqDeC21L4kw5ulJVhu1erkc58QiWy_23Lyy5whlUpVoP8krCDGeSk6GWh6qegASK4doF7EA_KFXSgrte-KF-TlpYVJzysQvkE5j521Rba85Hh6OXCXep7v-nLeTCRfF_RnbylpeTeAPcm44rsPY1Eae4efoGI4MB2Fc5Or6ZNIKpYcLo-zw-2fVUhVwwNRHWTKh4cj5kuJknozf0FXu1-coqNlVJ4tCKAaZ6UG8qtE1KZWN4a7lXuqcwS3VenfDGSbbfr5k9Sr85D7EKHuTJqIjko3Pz-m5WQ5cZSrgb9DLqODib7PxhBBUnDzP3n4nNAstH4W8aM88b7x60MBvo6wogULczk3YkrBd97KaRPqwcx8XWdT6iyTncFSm6dvlpq6G7LqsSUIi6nlOO2hzkeEvAERa5FciDgkQsctHp2E4jx0-z8AeTTJkPSm8gaOaeJ3nd28vWEFR34HbiVpdn3hJueDLeDlZaijUeCp5IOPLuHKrgoNSOYuTIhk5fakxNt15eckDF2MyQrlLHHkuvLhvPp0ROvmwaxztsOelhQBRwL_ePMsSXRHaF5rRGgdRMIMv7Dl34BPTwKeE1iK90sfrD0HHMsgLjhN6Zr71DTKQqfD0w4ngXmM6VEJkUwyFzGhMwRJkUd2KZ2fA-Eh4tVeT8ZgxHF5z5XfUQ5jNv2lVCNNdv6NVitvc8mNRlp4y5CA2OUWHOfcA_i77-4qSWJ9cvpx9A2SV4YQdfpzIew6i7HEOv6VlMsE1eTHwCDInkQLcXlzwFHqJas2FonkcYugvawNfhNr1_ALyM9-obBBbyPuSIQjidrqHuP9G-lszidlyaxaX7LFRHOxl5q8tnZngS0yiUxoG8byh-mRjxYdSVhOWmh8P8wl7c9ctWCUTswJGYFUNSwNHyA-_m5Rk8UKB8a4NK7JPvsB5g57HR6ve5iiXQg4NMJDXtzObZFkNqNcsmaYnk0DIfqV4-xmFu6GvJ6cXtejEBYdMjoW_V8emgRU9INb-Ey9XvbX-G_)

***
## Decisiones Arquitectónicas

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
- **gRPC**: Comunicación interna de alto rendimiento con Protocol Buffers
- **Event-Driven**: SQS/SNS para arquitectura dirigida por eventos
- **WebSockets**: Comunicación tiempo real para actualizaciones de inventario

### **4. Estrategias de Resiliencia**
- **SAGA Pattern**: Transacciones distribuidas con compensación automática
- **Circuit Breaker**: Tolerancia a fallos en APIs externas (Google Maps, DIAN/SUNAT)
- **Connection Pooling**: PgBouncer para optimización de recursos de BD
- **Cache Distribuido**: Redis Cache-Aside + Write-Through para latencia <1s

### **5. Observabilidad Cross-Cutting**
- **Monitoreo**: AWS CloudWatch para métricas de infraestructura
- **Trazado**: AWS X-Ray para análisis distribuido de latencia
- **Logs**: CloudWatch Logs para agregación centralizada
- **Health Checks**: ALB + ECS para monitoreo de salud

## Cumplimiento de ASRs por Vista

| ASR | Componentes | Nodos | Conectores | Implementación |
|-----|-------------|-------|------------|----------------|
| **ASR-001** (Disponibilidad ≥99.95%) | SAGA + Event Bus | Multi-AZ + Auto-failover | Message Queues + Circuit Breaker | Redundancia + Compensación |
| **ASR-002** (Latencia <1s/<3s) | Cache Redis + API Gateway | ElastiCache Cluster | gRPC + HTTP/2 + Cache | Protocolos optimizados |
| **ASR-003** (Escalabilidad 100→400) | Microservicios DDD | ECS Fargate Auto-scaling | Connection Pool + Load Balance | Escalabilidad horizontal |
| **ASR-004** (Seguridad MFA) | OAuth 2.0 + JWT | TLS 1.3 + VPC + WAF | HTTPS + Token validation | Seguridad end-to-end |
| **ASR-005** (Integración Externa) | Circuit Breaker | External API nodes | Circuit Breaker + Retry | Tolerancia a fallos |
| **ASR-006** (Confidencialidad) | Event Sourcing | RDS Encryption + Security Groups | TLS + Audit logs | Encriptación + Auditabilidad |

## Stack Tecnológico 

### **Frontend**
- **Web**: React 18 + TypeScript + i18next (4 países)
- **Móvil**: React Native 0.72 + Expo + AsyncStorage offline-first

### **Backend**
- **API**: FastAPI + SQLAlchemy + Pydantic + Uvicorn
- **Base de Datos**: PostgreSQL 15 + PgBouncer connection pool
- **Cache**: Redis 7.x en modo cluster
- **Mensajería**: AWS SQS + SNS para eventos

### **Cloud Infrastructure**
- **Compute**: AWS ECS Fargate serverless containers
- **Database**: AWS RDS PostgreSQL Multi-AZ
- **Cache**: AWS ElastiCache Redis Multi-AZ
- **API Gateway**: AWS API Gateway v2 con rate limiting
- **Load Balancer**: AWS Application Load Balancer
- **Storage**: AWS S3 para documentos y assets

### **Observabilidad**
- **Métricas**: AWS CloudWatch + custom metrics
- **Logs**: CloudWatch Logs centralizados
- **Testing**: pytest + httpx + Jest + Cypress + OWASP ZAP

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

### **Estereotipos UML Estándar**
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
