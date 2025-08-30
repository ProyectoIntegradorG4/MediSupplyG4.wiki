### **1.1. Se incluyen al menos dos escenarios de calidad por cada requisito definido (20 puntos)**

#### **Requisito 1: Tiempo de respuesta < 3 segundos para operaciones críticas**

### **ATRIBUTO DE CALIDAD: LATENCIA (PERFORMANCE)**

#### **Escenario LAT-01: Generación de Rutas de Entrega**
- **Título**: Cálculo de ruta óptima para vehículos con restricciones de cadena de frío
- **Fuente del Estímulo**: Usuario encargado de logística en MediSupply
- **Estímulo**: Solicitud de generación de rutas de entrega para vehículos considerando restricciones de tipo de producto (cadena de frío, seguridad, alto valor)
- **Artefacto**: Módulo de generación de rutas del sistema
- **Respuesta**: El sistema calcula y entrega la ruta óptima para los vehículos
- **Medida de la Respuesta**: En menos de 3 segundos el 99.95% de las veces
- **Ambiente**: En operación normal del sistema con hasta 20 camiones simultáneos

#### **Escenario LAT-02: Carga Masiva de Catálogos**
- **Título**: Procesamiento rápido de carga masiva de productos
- **Fuente del Estímulo**: Proveedor registrado en MediSupply
- **Estímulo**: Carga masiva de catálogo de productos médicos con fichas técnicas y certificados
- **Artefacto**: Módulo de gestión de productos y proveedores
- **Respuesta**: El sistema procesa y registra toda la información del catálogo
- **Medida de la Respuesta**: En menos de 3 segundos el 99.95% de las veces
- **Ambiente**: En operación normal del sistema durante horario comercial

#### **Escenario LAT-03: Localización de Productos en Bodega**
- **Título**: Localización instantánea de productos para preparación de pedidos
- **Fuente del Estímulo**: Encargado de bodega
- **Estímulo**: Consulta de ubicación exacta de un producto específico para preparar un pedido hospitalario
- **Artefacto**: Sistema de gestión de inventarios
- **Respuesta**: El sistema muestra la ubicación exacta del producto con sus condiciones
- **Medida de la Respuesta**: En menos de 1 segundo el 99.95% de las veces
- **Ambiente**: En operación normal durante preparación de pedidos críticos (< 24 horas)

#### **Escenario LAT-04: Consulta de Estado de Pedidos**
- **Título**: Consulta inmediata de estado de pedidos por clientes institucionales
- **Fuente del Estímulo**: Cliente institucional (hospital/clínica)
- **Estímulo**: Consulta del estado actual de un pedido de medicamentos desde aplicación móvil
- **Artefacto**: API de consulta de pedidos y aplicación móvil
- **Respuesta**: El sistema devuelve el estado actual del pedido (recibido, preparación, tránsito, entregado, devuelto)
- **Medida de la Respuesta**: En menos de 1 segundo el 99.95% de las veces
- **Ambiente**: En operación normal desde aplicación móvil con conectividad estándar

### **ATRIBUTO DE CALIDAD: DISPONIBILIDAD**

#### **Escenario DISP-01: Acceso Continuo desde Aplicación Móvil**
- **Título**: Acceso ininterrumpido durante horario comercial para gerentes de cuenta
- **Fuente del Estímulo**: Gerente de cuenta de MediSupply
- **Estímulo**: Intento de acceso al sistema desde dispositivo móvil durante horario comercial
- **Artefacto**: Sistema completo (aplicación móvil, backend, base de datos)
- **Respuesta**: El sistema permite el acceso y operación normal de todas las funcionalidades
- **Medida de la Respuesta**: Disponibilidad mínima mensual del 99.95%
- **Ambiente**: Durante horario comercial (7:00 AM - 7:00 PM) en cualquier país de operación

#### **Escenario DISP-02: Funcionalidad Crítica de Localización**
- **Título**: Operatividad continua de localización de productos en bodega
- **Fuente del Estímulo**: Usuario encargado de logística
- **Estímulo**: Solicitud de localización de productos para preparar despacho crítico
- **Artefacto**: Módulo de localización de productos en sistema web
- **Respuesta**: La funcionalidad de localización opera sin interrupciones
- **Medida de la Respuesta**: Disponibilidad superior o igual al 99.95% durante horario comercial
- **Ambiente**: Durante operación crítica de preparación de despachos con promesa de entrega < 24 horas

### **ATRIBUTO DE CALIDAD: ESCALABILIDAD**

#### **Escenario ESC-01: Carga Concurrente de Usuarios por País**
- **Título**: Soporte de usuarios concurrentes sin degradación del rendimiento
- **Fuente del Estímulo**: Múltiples usuarios (administradores de bodega, gerentes de cuenta, clientes)
- **Estímulo**: 100 usuarios acceden simultáneamente al sistema desde un mismo país
- **Artefacto**: Sistema completo (web y móvil)
- **Respuesta**: Todas las operaciones críticas funcionan normalmente sin degradación
- **Medida de la Respuesta**: Tiempos de respuesta menores a 3 segundos el 99.95% de las veces
- **Ambiente**: En condiciones normales de operación con 100 usuarios concurrentes por país

#### **Escenario ESC-02: Expansión Geográfica**
- **Título**: Escalabilidad automática ante expansión a nuevos países
- **Fuente del Estímulo**: Administrador del sistema
- **Estímulo**: Apertura de operaciones en un nuevo país con incorporación de nuevos usuarios
- **Artefacto**: Infraestructura de sistema completo
- **Respuesta**: El sistema escala automáticamente para soportar la carga adicional
- **Medida de la Respuesta**: Soporte de 100 usuarios concurrentes por país adicional manteniendo 99.95% disponibilidad
- **Ambiente**: Durante expansión geográfica con incorporación gradual de usuarios

#### **Escenario ESC-03: Picos de Carga en Campañas Sanitarias**
- **Título**: Procesamiento masivo de pedidos durante eventos sanitarios
- **Fuente del Estímulo**: Múltiples clientes institucionales y gerentes de cuenta
- **Estímulo**: Procesamiento simultáneo de múltiples pedidos durante campañas sanitarias o emergencias
- **Artefacto**: Módulo de procesamiento de pedidos
- **Respuesta**: El sistema procesa todos los pedidos de manera continua sin pérdidas
- **Medida de la Respuesta**: Capacidad de 400 pedidos por minuto durante 1 hora sostenida
- **Ambiente**: Durante picos de demanda en campañas sanitarias o eventos masivos

### **ATRIBUTO DE CALIDAD: USABILIDAD**

#### **Escenario USA-01: Accesibilidad para Usuarios con Discapacidad**
- **Título**: Navegación completa mediante teclado para usuarios con movilidad reducida
- **Fuente del Estímulo**: Usuario con movilidad reducida
- **Estímulo**: Navegación por la aplicación usando únicamente el teclado
- **Artefacto**: Interfaz de usuario de aplicación web
- **Respuesta**: Todos los elementos son accesibles por teclado con foco visible
- **Medida de la Respuesta**: 100% de funcionalidades accesibles cumpliendo estándares WCAG 2.1 AA
- **Ambiente**: En uso normal de la aplicación web

#### **Escenario USA-02: Soporte Multilenguaje**
- **Título**: Interfaz completamente traducida para operación internacional
- **Fuente del Estímulo**: Administrador de laboratorio
- **Estímulo**: Selección del idioma inglés en la interfaz del sistema
- **Artefacto**: Sistema de internacionalización de la aplicación web
- **Respuesta**: Todos los menús, botones, mensajes y contenido se muestran en inglés
- **Medida de la Respuesta**: 100% de pantallas traducidas correctamente el 100% de las veces
- **Ambiente**: Durante operación normal en cualquier país (Colombia, Perú, Ecuador, México)

### **ATRIBUTO DE CALIDAD: SEGURIDAD**

#### **Escenario SEG-01: Control de Acceso y Autenticación**
- **Título**: Autenticación robusta y control de roles para acceso a datos críticos
- **Fuente del Estímulo**: Usuario del sistema (web o móvil)
- **Estímulo**: Intento de inicio de sesión para cargar proveedores, consultar inventario o gestionar pedidos
- **Artefacto**: Módulo de autenticación y control de acceso
- **Respuesta**: El sistema requiere autenticación multifactor y valida roles antes de permitir acceso
- **Medida de la Respuesta**: 100% de intentos de acceso requieren autenticación válida y control de roles
- **Ambiente**: En cualquier momento durante operación del sistema

#### **Escenario SEG-02: Prevención de Creación de Cuentas No Autorizadas**
- **Título**: Validación y auditoría en creación de cuentas nuevas
- **Fuente del Estímulo**: Potencial atacante o usuario no autorizado
- **Estímulo**: Intento de creación de cuentas nuevas de vendedores/usuarios
- **Artefacto**: Módulo de gestión de usuarios
- **Respuesta**: El sistema requiere validación y registra todo intento en auditoría
- **Medida de la Respuesta**: 100% de intentos de creación requieren validación y son auditados
- **Ambiente**: En cualquier momento, especialmente bajo intentos de ataque

### **ATRIBUTO DE CALIDAD: INTEGRIDAD**

#### **Escenario INT-01: Protección de Datos Críticos**
- **Título**: Integridad garantizada en operaciones de escritura y actualización
- **Fuente del Estímulo**: Usuario autorizado del sistema
- **Estímulo**: Registro o modificación de pedidos, ubicaciones de producto o datos de clientes
- **Artefacto**: Base de datos y módulos de procesamiento de transacciones
- **Respuesta**: Cada operación es protegida por mecanismos de integridad y trazabilidad
- **Medida de la Respuesta**: 100% de operaciones críticas protegidas con checksums y logs auditables
- **Ambiente**: Durante operación normal y bajo condiciones de ataque

#### **Escenario INT-02: Trazabilidad y No Repudio**
- **Título**: Evidencia irrefutable de todas las acciones del sistema
- **Fuente del Estímulo**: Auditor o supervisor
- **Estímulo**: Revisión del historial de pedidos y registros del sistema
- **Artefacto**: Sistema de auditoría y logging
- **Respuesta**: Todas las acciones mantienen evidencia irrefutable con timestamp y usuario
- **Medida de la Respuesta**: 100% de operaciones críticas registradas con evidencia no repudiable
- **Ambiente**: Durante auditorías regulares y investigaciones de seguridad

### **ATRIBUTO DE CALIDAD: CONFIDENCIALIDAD**

#### **Escenario CONF-01: Aislamiento de Sesiones Concurrentes**
- **Título**: Prevención de acceso cruzado a datos durante alta concurrencia
- **Fuente del Estímulo**: Administrador del sistema
- **Estímulo**: Procesamiento de consultas o carga masiva de catálogos con múltiples sesiones activas
- **Artefacto**: Sistema de gestión de sesiones y base de datos
- **Respuesta**: El sistema garantiza aislamiento completo de cada sesión de usuario
- **Medida de la Respuesta**: 0% de filtraciones de datos entre sesiones durante carga concurrente
- **Ambiente**: Durante condiciones de alta concurrencia con múltiples usuarios activos

#### **Escenario CONF-02: Restricción de Acceso a Datos por Rol**
- **Título**: Acceso limitado a datos según perfil de usuario
- **Fuente del Estímulo**: Gerente de cuenta
- **Estímulo**: Consulta de reportes de ventas e inventario
- **Artefacto**: Módulo de reportes y control de acceso
- **Respuesta**: El sistema muestra únicamente datos asignados al usuario/institución
- **Medida de la Respuesta**: 100% de consultas filtradas correctamente según perfil de usuario
- **Ambiente**: Durante operación normal de consulta de reportes

#### **Escenario CONF-03: Cifrado de Información Crítica**
- **Título**: Protección mediante cifrado de datos sensibles en transmisión y almacenamiento
- **Fuente del Estímulo**: Encargado de bodega o representante comercial
- **Estímulo**: Consulta de ubicación o estado de productos y pedidos
- **Artefacto**: Sistema de comunicaciones y base de datos
- **Respuesta**: Todos los datos son transmitidos y almacenados con cifrado TLS/AES
- **Medida de la Respuesta**: 100% de datos críticos cifrados en tránsito y en reposo
- **Ambiente**: Durante toda operación del sistema, especialmente en redes no confiables