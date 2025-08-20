# Entregas Semana 1

**Documento**: Épicas y Features - MediSupply  
**Versión**: 2.0  
**Fecha**: 14 Agosto 2025  
**Rúbrica**: Semana 1 - Ítem Épicas y Features  
**Revisado por**: JulioCesarForero

## Épicas y Features - MediSupply

# Componente Web

### Épica 1: Gestión de inventario y logística
Garantizar la disponibilidad y entrega a tiempo de los productos a los clientes, al igual que evitar perdida de algunos productos.

| ID | Feature | Descripción | Valor de Negocio | Complejidad | Mandatorio | Responsable | Revisado |
|---|---|---|---|---|---|---|---|
| F01 | Localización de productos en bodegas | Identificar un producto en las diferentes bodegas y sus respectivas condiciones | Alto | Alta | Sí | lsochoa2023 | JulioCesarForero |
| F04 | Control de productos en bodegas | Registro de entradas y salidas de productos de bodegas | Alto | Media | Sí | lsochoa2023 | JulioCesarForero |
| F05 | Identificación de bodega para un determinado pedido | Recomendación automática de bodegas óptimas para el cumplimiento de un pedido | Alto | Alta | No | lsochoa2023 | JulioCesarForero |
| F02 | Generación Rutas de entrega | Generación de rutas optimas de entrega para los vehículos | Alto | Alta | Sí | lsochoa2023 | JulioCesarForero |
| F03 | Ubicación de camiones en tiempo real | Actualizar la ubicación de cada camión de entrega en tiempo real | Alto | Alta | No | lsochoa2023 | JulioCesarForero |
| F06 | Generación de estado de pedidos | Creación y visualización de preparación de pedido, novedades de entrega o devoluciones | Alto | Media | No | lsochoa2023 | JulioCesarForero |
| F07 | Registro de devoluciones y rechazos con evidencia | Debe permitir registrar evidencia fotográfica de entregas, devoluciones y rechazos. | Alto | Media | No | lsochoa2023 | 


### Épica 2: Gestión de compras y proveedores

| ID | Feature | Descripción | Valor de Negocio | Complejidad | Mandatorio | Responsable | Revisado |
|---|---|---|---|---|---|---|---|
| F01 | Gestión y registro de producto médicos y dispositivos | Registro individual y masivo de productos médicos y dispositivos por parte de proveedores, gestión de fichas técnicas, certificados sanitarios, condiciones de almacenamiento y tiempos de entrega | Alto | Media | Sí | lsochoa2023 | JulioCesarForero |
| F07 | Consulta de historial de compras | Poder visualizar los productos comprados a los diferentes proveedores y países | Medio | Baja | No | lsochoa2023 | JulioCesarForero |
| F08 | Optimización de compras | Generación de cantidad de productos a comprar de acuerdo al inventario, ventas proyectadas, estacionalidad y eventos sanitarios | Alto | Alta | No | lsochoa2023 | JulioCesarForero |
| F04 | Gestión y validación de documentos regulatorios | Almacenamiento y seguimiento de certificados, autorizaciones y documentos normativos exigidos en cada país y producto, alertas automáticas previas a la expiración | Alto | Media | No | waponteg | JulioCesarForero |
| F05 | Comparación inteligente de proveedores | Comparar proveedores por precio, condiciones técnicas, tiempo de entrega y cumplimiento histórico, rankings y sugerencias automáticas para selección óptima | Alto | Media | No | waponteg | JulioCesarForero |
| F06 | Carga y edición masiva de condiciones contractuales | Herramienta para actualizar en bloque precios, condiciones comerciales, plazos y observaciones contractuales, registro auditable de todas las modificaciones | Medio | Media | No | waponteg | JulioCesarForero |
| F09 | Seguimiento de cumplimiento de pedidos a proveedores | Registro y monitoreo de órdenes de compra emitidas a proveedores: fecha, productos, cantidades, condiciones y estado de cumplimiento, alertas ante demoras, discrepancias o incumplimientos | Alto | Media | No | waponteg | JulioCesarForero |

### Épica 3: Gestión de ventas y clientes

| ID | Feature | Descripción | Valor de Negocio | Complejidad | Mandatorio | Responsable | Revisado |
|---|---|---|---|---|---|---|---|
| F01 | Registro y gestión de vendedores | Registro individual de vendedores, con datos personales, credenciales, territorio asignado, usuario y rol, asociación del vendedor a sus metas/planes de venta, edición y baja de vendedores, consulta de desempeño individual, gestión de vacaciones, permisos y cambios de zona, módulo de recuperación de credenciales y control de acceso seguro | Alto | Media | Sí | waponteg | JulioCesarForero |
| F02 | Gestión de planes y metas de venta | Definición de metas de venta por producto, zona, cliente o periodo de tiempo, asociación de objetivos a cada gestor o gerente de cuenta, visualización en tiempo real del avance contra la meta y alertas proactivas en caso de desvíos | Alto | Media | Sí | waponteg | JulioCesarForero |
| F03 | Registro y seguimiento de pedidos | Creación de órdenes de venta, asociando cliente, productos, cantidades y condiciones pactadas, consulta de historial de pedidos por cliente, incluyendo entregas, devoluciones y rechazos, registro de devoluciones y comentarios con evidencia visual | Alto | Media | Sí | waponteg | JulioCesarForero |
| F04 | Consulta de reportes e informes de ventas | Generación de reportes por producto, cliente, gerente de cuenta o región, filtrado y exportación de información relevante, panel ejecutivo con indicadores clave: ventas por período, cumplimiento de metas, identificación de clientes de alto potencial y productos más vendidos | Alto | Media | Sí | waponteg | JulioCesarForero |
| F05 | Asignación y gestión de gerentes de cuenta | Asignar uno o más gerentes de cuenta a cada cliente institucional, visualizar cartera de clientes y distribución geográfica de cada gerente, permitir la re-asignación rápida en caso de movimientos internos | Medio | Media | No | waponteg | JulioCesarForero |
| F06 | Registro y caracterización de clientes institucionales | Permitir registro individual de instituciones con validación automática de NIT, caracterización avanzada: tipo de institución, ubicación, especialidad, nivel de atención, gerente de cuenta asignado, generación automática de perfil de cliente para uso en ventas y segmentación | Alto | Media | No | waponteg | JulioCesarForero |
| F07 | Gestión de devoluciones y no conformidades | Los clientes institucionales deben poder reportar no conformidades | Alto | Media | No | lsochoa2023 | |

# Componente Móvil

### Épica 1: Gestión de Fuerza Comercial en Campo

| ID | Feature | Descripción | Valor de Negocio | Complejidad | Mandatorio | Responsable | Revisado |
|---|---|---|---|---|---|---|---|
| F01 | Consulta de inventario | El gerente debe poder consultar el inventario actual | Alto | Media | Sí | juanrodriguez-uniandes | JulioCesarForero |
| F02 | Consulta de clientes | El gerente debe poder consultar un listado de los clientes | Alto | Media | Sí | juanrodriguez-uniandes | JulioCesarForero |
| F03 | Consulta de ruta | El gerente debe poder consultar, dada un fecha, la ruta de visitas sugerida que debe hacer | Alto | Media | Sí | juanrodriguez-uniandes | JulioCesarForero |
| F04 | Consulta de histórico de compras de cliente | El gerente debe poder consultar las compras que ha hecho un cliente, productos preferidos y devoluciones frecuentes | Medio | Baja | No | juanrodriguez-uniandes | JulioCesarForero |
| F05 | Registro de visitas a clientes | El gerente debe poder registrar una visita a un cliente | Alto | Media | Sí | juanrodriguez-uniandes | JulioCesarForero |
| F06 | Registro de pedidos | El gerente debe poder registrar una venta que haya realizado | Alto | Media | Sí | juanrodriguez-uniandes | JulioCesarForero |
| F07 | Registro de observaciónes clínicas | El gerente debe poder registrar una observación clínica junto con evidencia visual | Medio | Media | No | juanrodriguez-uniandes | JulioCesarForero |
| F08 | Notificación de eventos sanitarios | El gerente debe ser notificado cuando haya eventos sanitarios próximos en la zona como campañas de vacunación, eventos masivos o alertas por brotes | Medio | Media | No | juanrodriguez-uniandes | JulioCesarForero |

### Épica 2: Gestión de Clientes Institucionales

| ID | Feature | Descripción | Valor de Negocio | Complejidad | Mandatorio | Responsable | Revisado |
|---|---|---|---|---|---|---|---|
| F01 | Creación de Pedidos | El cliente instituciónal debe poder crear un nuevo pedido basado en el inventario disponible actualmente | Alto | Media | Sí | juanrodriguez-uniandes | JulioCesarForero |
| F02 | Seguimiento de Pedidos | El cliente instituciónal debe poder consultar el estado de los pedidos que ha creado | Alto | Baja | Sí | juanrodriguez-uniandes | JulioCesarForero |
| F03 | Seguimiento de Entregas | El cliente instituciónal debe poder consultar el estado actual y el histórico de la entrega que solicitó | Alto | Baja | Sí | juanrodriguez-uniandes | JulioCesarForero |
| F04 | Sistema de sugerencias | El cliente instituciónal debe poder observar una lista de productos sugeridos relacionados con su ubicación, perfil clínico, temporada del año y pronóstico sanitario | Medio | Media | No | juanrodriguez-uniandes | JulioCesarForero |

### Épica 3: Gestión de Autenticación Móvil

| ID | Feature | Descripción | Valor de Negocio | Complejidad | Mandatorio | Responsable | Revisado |
|---|---|---|---|---|---|---|---|
| F01 | Autenticación de Usuarios | Los usuarios deben poder ingresar a la app con su usuario y contraseña y ésta debería mostrar lo que su rol defina | Alto | Media | Sí | juanrodriguez-uniandes | JulioCesarForero |
| F02 | Registro de Usuarios Institucionales | Los usuarios institucionales deben estar en capacidad de darse de alta en la aplicación | Alto | Media | Sí | juanrodriguez-uniandes | JulioCesarForero |

### Épica 4: Atributos de Calidad y Arquitectura

| ID | Feature | Descripción | Valor de Negocio | Complejidad | Mandatorio | Responsable | Revisado |
|---|---|---|---|---|---|---|---|
| F01 | Seguridad Integral | Implementación de autenticación multifactor y cifrado de datos sensibles | Alto | Alta | Sí | JulioCesarForero |  |
| F02 | Integración de Sistemas | APIs funcionales con sistemas regulatorios, bancarios y IoT | Alto | Alta | Sí | JulioCesarForero |  |
| F03 | Confidencialidad de Datos | Protección de información sensible y trazabilidad completa | Alto | Media | Sí | JulioCesarForero |  |
| F04 | Alta Disponibilidad | Arquitectura resiliente con 99.95% uptime mensual | Alto | Alta | Sí | JulioCesarForero |  |
| F05 | Escalabilidad Automática | Auto-scaling para picos de carga (100 usuarios/país, 400 transacciones/min) | Alto | Alta | Sí | JulioCesarForero |  |
| F06 | Optimización de Latencia | Respuestas < 2 segundos garantizadas para consultas críticas | Alto | Media | Sí | JulioCesarForero |  |

## Resumen de Features por Responsable

| Responsable | Número de Features | Épicas Asignadas | Features Mandatorias | Features Adicionales |
|-------------|-------------------|------------------|---------------------|---------------------|
| **lsochoa2023** | **10** | Épica 1: Gestión de inventario y logística <br> Épica 2: Gestión de compras y proveedores| 4 | 6 |
| **waponteg** | **7** | Épica 2: Gestión de compras y proveedores<br>Épica 3: Gestión de ventas y clientes | 4 | 3 |
| **juanrodriguez-uniandes** | **11** | Épica 1 Móvil: Fuerza Comercial<br>Épica 2 Móvil: Clientes Institucionales<br>Épica 3 Móvil: Autenticación | 8 | 3 |
| **JulioCesarForero** | **6** | Épica 4: Atributos de Calidad y Arquitectura | 6 | 0 |

## Total de Features Identificadas: 30

### Componente Web: 13 Features
- Épica 1: 6 features (Inventario y Logística) - 3 mandatorias, 3 adicionales
- Épica 2: 7 features (Compras y Proveedores) - 1 mandatoria, 6 adicionales
- Épica 3: 6 features (Ventas y Clientes) - 3 mandatorias, 3 adicionales

### Componente Móvil: 11 Features
- Épica 1: 8 features (Fuerza Comercial) - 5 mandatorias, 3 adicionales
- Épica 2: 4 features (Clientes Institucionales) - 3 mandatorias, 1 adicional
- Épica 3: 2 features (Autenticación) - 2 mandatorias, 0 adicionales

### Componente Arquitectura: 6 Features
- Épica 4: 6 features (Atributos de Calidad y Arquitectura) - 6 mandatorias, 0 adicionales

## Análisis de Funcionalidades Mandatorias vs Adicionales

### **Funcionalidades Mandatorias (Obligatorias): 21**
- **Componente Web**: 7 features
- **Componente Móvil**: 10 features  
- **Componente Arquitectura**: 6 features

### **Funcionalidades Adicionales (Backlog): 9**
- **Componente Web**: 6 features
- **Componente Móvil**: 1 feature
- **Componente Arquitectura**: 0 features

---

## Enlaces de Referencia

- [Acta de Constitución del proyecto](https://uniandes.sharepoint.com/:b:/s/2025proyectointegradosg4_uniandes/ET6rsfq3HZhHu0gYR9h2wekBL-8pwg2NVwOf4XQLJQ2LJg?e=UiY6Po)
- [Tablero JIRA - Proyecto Integrador de Actividades](https://uniandes-team-4.atlassian.net/jira/core/projects/PIDA/board?groupBy=status&atlOrigin=eyJpIjoiZDM2MDAyNjM1Y2VhNDRmNmEyOThiNWY1MDY1OGRiZjciLCJwIjoiaiJ9)

- [Tablero JIRA - Proyecto Integrador APP](https://uniandes-team-4.atlassian.net/jira/software/projects/ECS/boards/1?atlOrigin=eyJpIjoiNWY3YjViOGJkOTQ4NDYwZGI1OTgyNWI0MmZkZTk3ZDQiLCJwIjoiaiJ9)
- [Video con evidencias en Voicethread](https://voicethread.com/myvoice/thread/31295179/177015518)

---

*Documento controlado - Versión 2.0 - Proyecto MediSupply 2025*  
*Actualizado: 14 Agosto 2025 - JulioCesarForero*  
*Total Features: 30 (13 Web + 11 Móvil + 6 Arquitectura)*  
*Funcionalidades Mandatorias: 21 | Funcionalidades Adicionales: 9*
