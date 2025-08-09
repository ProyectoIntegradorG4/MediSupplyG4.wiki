# Entregas Semana 1

## Épicas y Features - MediSupply

# Componente Web

### Épica 1: Gestión de inventario y logística
Garantizar la disponibilidad y entrega a tiempo de los productos a los clientes, al igual que evitar perdida de algunos productos.
Número | Nombre Feature | Detalle| Responsable
-- | -- | -- | --
F1 | Localización de productos en bodegas|* Identificar un producto en las diferentes bodegas y sus respectivas condiciones.| lsochoa2023 
F2 | Control de productos en bodegas|* Registro de entradas y salidas de productos de bodegas| lsochoa2023 
F3 | Identificación de bodega para un determinado pedido|* Recomendación automática de bodegas óptimas para el cumplimiento de un pedido| lsochoa2023 
F4 | Generación Rutas de entrega.|* Generación de rutas optimas de entrega para los vehículos.| lsochoa2023 
F5 | Ubicación de camiones en tiempo real|* Actualizar la ubicación de cada camión de entrega en tiempo real.| lsochoa2023 
F6 | Generación de estado de pedidos|* Creación y/o visualizar preparación de pedido <br> * Creación y/o visualizar novedades de entrega o devoluciones | lsochoa2023 


### Épica 2: Gestión de compras y proveedores
Número | Nombre Feature | Detalle| Responsable
-- | -- | -- | --
F1 | Gestión y registro de producto médicos y dispositivos|* Registro individual y masivo de productos médicos y dispositivos por parte de proveedores <br> * Gestión de fichas técnicas, certificados sanitarios, condiciones de almacenamiento y tiempos de entrega por parte del proveedor.| lsochoa2023
F2 | Consulta de historial de compras.|* Poder visualizar los productos comprados a los diferentes proveedores y países.| lsochoa2023
F3 | Optimización de compras| * Generación de cantidad de productos a comprar de acuerdo al inventario, ventas proyectadas, estacionalidad y eventos sanitarios. |lsochoa2023
| F4 | Gestión y validación de documentos regulatorios | * Almacenamiento y seguimiento de certificados, autorizaciones y documentos normativos exigidos en cada país y producto. <br> * Alertas automáticas previas a la expiración. | waponteg |
| F5 | Comparación inteligente de proveedores | * Comparar proveedores por precio, condiciones técnicas, tiempo de entrega y cumplimiento histórico. <br> * Rankings y sugerencias automáticas para selección óptima. | waponteg |
| F6 | Carga y edición masiva de condiciones contractuales | * Herramienta para actualizar en bloque precios, condiciones comerciales, plazos y observaciones contractuales. <br> * Registro auditable de todas las modificaciones. | waponteg |
| F7 | Seguimiento de cumplimiento de pedidos a proveedores | * Registro y monitoreo de órdenes de compra emitidas a proveedores: fecha, productos, cantidades, condiciones y estado de cumplimiento.<br>* Alertas ante demoras, discrepancias o incumplimientos. | waponteg |

### Épica 3: Gestión de ventas y clientes
| Número | Nombre Feature | Detalle | Responsable |
| :-- | :-- | :-- | :-- |
| F1	| Registro y gestión de vendedores| 	* Registro individual de vendedores, con datos personales, credenciales, territorio asignado, usuario y rol.<br>* Asociación del vendedor a sus metas/planes de venta. <br>* Edición y baja de vendedores. <br>* Consulta de desempeño individual. <br>* Gestión de vacaciones, permisos y cambios de zona. <br>* Módulo de recuperación de credenciales y control de acceso seguro. | waponteg |	
| F2 | Gestión de planes y metas de venta | * Definición de metas de venta por producto, zona, cliente o periodo de tiempo.<br>* Asociación de objetivos a cada gestor o gerente de cuenta.<br>* Visualización en tiempo real del avance contra la meta y alertas proactivas en caso de desvíos. | waponteg |
| F3 | Registro y seguimiento de pedidos | * Creación de órdenes de venta, asociando cliente, productos, cantidades y condiciones pactadas.<br>* Consulta de historial de pedidos por cliente, incluyendo entregas, devoluciones y rechazos.<br>* Registro de devoluciones y comentarios con evidencia visual (fotos/documentos adjuntos). | waponteg |
| F4 | Consulta de reportes e informes de ventas | * Generación de reportes por producto, cliente, gerente de cuenta o región.<br>* Filtrado y exportación de información relevante.<br>* Panel ejecutivo con indicadores clave: ventas por período, cumplimiento de metas, identificación de clientes de alto potencial y productos más vendidos. | waponteg |
| F5 | Asignación y gestión de gerentes de cuenta | * Asignar uno o más gerentes de cuenta a cada cliente institucional.<br>* Visualizar cartera de clientes y distribución geográfica de cada gerente.<br>* Permitir la re-asignación rápida en caso de movimientos internos. | waponteg |
| F6 | Registro y caracterización de clientes institucionales | * Permitir registro individual de instituciones (hospitales, clínicas, laboratorios, etc.) con validación automática de NIT.<br>* Caracterización avanzada: tipo de institución, ubicación, especialidad, nivel de atención, gerente de cuenta asignado.<br>* Generación automática de perfil de cliente para uso en ventas y segmentación. | waponteg |

# Componente Móvil

### Épica 1: Gestión de Fuerza Comercial en Campo
Número | Nombre Feature | Detalle| Responsable
-- | -- | -- | --
F1 | Consulta de inventario | El gerente debe poder consultar el inventario actual | juanrodriguez-uniandes
F2 | Consulta de clientes | El gerente debe poder consultar un listado de los clientes | juanrodriguez-uniandes
F3 | Consulta de ruta | El gerente debe poder consultar, dada un fecha, la ruta de visitas sugerida que debe hacer | juanrodriguez-uniandes
F4 | Consulta de histórico de compras de cliente | El gerente debe poder consultar las compras que ha hecho un cliente, productos preferidos y devoluciones frecuentes | juanrodriguez-uniandes
F5 | Registro de visitas a clientes | El gerente debe poder registrar una visita a un cliente | juanrodriguez-uniandes
F6 | Registro de pedidos | El gerente debe poder registrar una venta que haya realizado | juanrodriguez-uniandes
F7 | Registro de observaciónes clínicas | El gerente debe poder registrar una observación clínica junto con evidencia visual | juanrodriguez-uniandes
F8 | Consulta de histórico de compras de cliente | El gerente debe poder consultar las compras que ha hecho un cliente, productos preferidos y devoluciones frecuentes | juanrodriguez-uniandes
F9 | Notificación de eventos sanitarios | El gerente debe ser notificado cuando haya eventos sanitarios próximos en la zona como campañas de vacunación, eventos masivos o alertas por brotes | juanrodriguez-uniandes

### Épica 2: Gestión de Clientes Institucionales
Número | Nombre Feature | Detalle| Responsable
-- | -- | -- | --
F1 | Creación de Pedidos | El cliente instituciónal debe poder crear un nuevo pedido basado en el inventario disponible actualmente | juanrodriguez-uniandes
F2 | Seguimiento de Pedidos | El cliente instituciónal debe poder consultar el estado de los pedidos que ha creado | juanrodriguez-uniandes
F3 | Seguimiento de Entregas | El cliente instituciónal debe poder consultar el estado actual y el histórico de la entrega que solicitó | juanrodriguez-uniandes
F4 | Sistema de sugerencias | El cliente instituciónal debe poder observar una lista de productos sugeridos relacionados con su ubicación, perfil clínico, temporada del año y pronóstico sanitario | juanrodriguez-uniandes

### Épica 3: Gestión de Autenticación Móvil
Número | Nombre Feature | Detalle| Responsable
-- | -- | -- | --
F1 | Autenticación de Usuarios | Los usuarios deben poder ingresar a la app con su usuario y contraseña y ésta debería mostrar lo que su rol defina | juanrodriguez-uniandes
F2 | Registro de Usuarios Institucionales | Los usuarios institucionales deben estar en capacidad de darse de alta en la aplicación | juanrodriguez-uniandes


## [Acta de Constitución del proyecto](https://uniandes.sharepoint.com/:b:/s/2025proyectointegradosg4_uniandes/ET6rsfq3HZhHu0gYR9h2wekBL-8pwg2NVwOf4XQLJQ2LJg?e=UiY6Po)
## [Tablero del proyecto](https://github.com/orgs/ProyectoIntegradorG4/projects/1)
## [Video con evidencias en Voicethread](https://voicethread.com/myvoice/thread/31295179/177015518)
