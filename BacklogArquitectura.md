# Backlog de Arquitectura - MediSupply

**Proyecto**: MediSupply - Plataforma de Optimización de Cadena de Suministros Médicos  
**Versión**: 1.0  
**Fecha**: 15 Agosto 2025  
**Documento Base**: Architectural Significant Requirements (ASRs)  

---

## 1. Contexto del Proyecto

### 1.1 Problema de Negocio
<!-- **Referencia**: Enunciado-del-Proyecto-Final-MISW4501, líneas 169-215

#### Solicitud Textual del Cliente - Problemas Identificados:

**Líneas 169-172**: *"Falta de integración con inventarios reales y demanda proyectada, lo que conduce a sobreabastecimiento o desabastecimiento de productos clave. Descoordinación entre áreas de ventas y compras, generando compras tardías o mal dimensionadas."*

**Línea 171**: *"Pérdidas anuales cercanas a USD $650,000 asociadas a vencimientos de medicamentos, productos sin rotación o rupturas en la cadena de frío."*

**Líneas 173-174**: *"Información incompleta sobre proveedores, lo que dificulta la comparación entre fabricantes y limita las opciones de negociación regional."*

**Líneas 175-176**: *"En ocasiones, se duplican compras de productos que ya están disponibles en bodegas de otro país, debido a la falta de un portafolio global unificado."*

**Línea 185**: *"Solo un 35% de los comerciales tiene acceso actualizado al inventario en el momento de la visita, lo que genera promesas incumplidas y pérdida de confianza."*

**Línea 187**: *"En promedio, el 25% de los pedidos realizados deben ser reprogramados por falta de disponibilidad inmediata de productos."*

**Líneas 191-193**: *"El equipo no cuenta con una herramienta que integre alertas sanitarias, pronósticos epidemiológicos o eventos regionales que podrían modificar la demanda. Información valiosa capturada en campo (comentarios de médicos, patrones de uso, preferencias institucionales) no se sistematiza ni se retroalimenta al área de compras o logística."*

**Línea 207**: *"Pérdidas anuales de más de USD $400,000 por deterioro de productos sensibles a temperatura, asociados a fallas en la cadena de frío o tiempos excesivos de tránsito."*

**Líneas 209-211**: *"Las rutas de entrega se planifican de forma semiautomática, lo que conlleva ineficiencia en el uso de vehículos y entregas fuera de los tiempos comprometidos. En promedio, el 8% de las entregas en zonas rurales o de difícil acceso debe repetirse por errores en la planeación, documentación incompleta o indisponibilidad del cliente."*

**Líneas 213-214**: *"Las devoluciones por errores de surtido o condiciones no aceptables no se rastrean adecuadamente y muchas veces no se reintegran al sistema de inventario."*

#### Resumen de Ineficiencias Operativas: -->
MediSupply enfrenta múltiples ineficiencias operativas que impactan significativamente su rentabilidad:
- Pérdidas anuales de USD $650,000 por vencimientos de medicamentos
- Pérdidas adicionales de USD $400,000 por deterioro en cadena de frío  
- 25% de pedidos requieren reprogramación por falta de disponibilidad
- Solo 35% de comerciales tiene acceso actualizado al inventario
- 8% de entregas deben repetirse por errores de planeación
- Falta de trazabilidad en devoluciones y sistemas desintegrados

### 1.2 Visión Arquitectónica
<!-- **Referencia**: Enunciado líneas 319-325, Semana-2.md sección 4.1-4.9

#### Solicitud Textual del Cliente - Visión del Sistema:

**Líneas 319-321**: *"MediSupply desea desarrollar una nueva aplicación Web, que será el eje central de la plataforma tecnológica. Esta solución debe proporcionar soporte integral a los procesos de compras, inventarios, ventas y logística, con una arquitectura modular, integrada y altamente disponible."*

**Líneas 321-323**: *"El sistema web será utilizado principalmente por los equipos administrativos, operativos y directivos de MediSupply en sus oficinas centrales y centros de distribución, y deberá estar diseñado para operar bajo una política de alta disponibilidad (7x24x365), con acceso seguro desde múltiples países y zonas horarias."*

**Líneas 323-325**: *"La solución tecnológica de MediSupply debe ser diseñada para operar en un entorno altamente exigente en términos de disponibilidad, rendimiento, seguridad y capacidad de evolución. Dado que el sistema soporta la cadena de suministro de insumos médicos, cualquier interrupción, error o latencia puede tener consecuencias clínicas, regulatorias y financieras significativas."*

**Líneas 327-334**: *"Objetivos del aplicativo web: Unificar el registro y consulta de información clave sobre productos, proveedores, clientes y órdenes. Apoyar la toma de decisiones con base en datos en tiempo real e históricos. Permitir la ejecución eficiente de tareas operativas críticas (compra, asignación de pedidos, preparación de rutas, gestión de inventario). Servir como fuente de integración para los módulos móviles, el sistema logístico y herramientas de análisis."* -->

#### Síntesis de la Visión:
Sistema modular, integrado y altamente disponible que soporte procesos críticos de compras, inventarios, ventas y logística con operación 7x24x365 en 4 países de América Latina.

---

## 2. Architectural Significant Requirements (ASRs)

### 2.1 ASR-001: Disponibilidad Crítica
**Categoría**: Atributo de Calidad  
**Prioridad**: CRÍTICA  
<!-- **Referencia**: Enunciado líneas 500-501, 540-541

#### Solicitud Textual del Cliente
**Líneas 500-501**: *"7x24x365 para todos los módulos administrativos y de consulta."*

**Líneas 540-541**: *"Toda la solución (aplicativo web, API, base de datos y aplicación móvil) debe estar diseñada con una meta de disponibilidad ≥ 99.95% mensual."*

**Líneas 541-542**: *"Los módulos de consulta y creación de pedidos deben tener tolerancia a fallos y resiliencia a caídas parciales (por ejemplo, una bodega puede estar fuera de línea sin afectar todo el sistema)."*

**Líneas 544-545**: *"El sistema debe estar preparado para realizar mantenimientos sin afectar la operación (zero-downtime deployment)."*

**Líneas 546-547**: *"Los servicios críticos deben estar distribuidos en al menos dos zonas de disponibilidad por país/región."* -->

#### Descripción
El sistema debe mantener disponibilidad ≥99.95% mensual para módulos administrativos y de consulta, operando 7x24x365.

#### Criterios de Aceptación
- Disponibilidad mensual ≥99.95%
- Tolerancia a fallos con resiliencia a caídas parciales
- Zero-downtime deployment para mantenimientos
- Servicios distribuidos en al menos 2 zonas por país/región

#### Casos de Prueba Arquitectónica
```
GIVEN: Sistema en operación normal
WHEN: Falla un nodo de servicio crítico
THEN: Sistema continúa operando sin interrupción perceptible
AND: Tiempo de recuperación < 30 segundos
```

#### Tácticas Arquitectónicas
- **Redundancia**: Servicios distribuidos en múltiples zonas
- **Failover automático**: Load balancers con health checks
- **Circuit breaker**: Aislamiento de fallos en servicios
- **Graceful degradation**: Funcionalidad limitada vs fallo total

---

### 2.2 ASR-002: Baja Latencia
**Categoría**: Atributo de Calidad  
**Prioridad**: CRÍTICA  
<!-- **Referencia**: Enunciado líneas 355-365, 388-391

#### Solicitud Textual del Cliente
**Líneas 355-356**: *"Consulta de inventario en tiempo real: respuesta en ≤ 2 segundos desde la aplicación móvil o web."*

**Líneas 357-358**: *"Localización de un producto en bodega: respuesta en ≤ 1 segundo."*

**Líneas 359-360**: *"Generación de rutas logísticas para hasta 20 camiones: cálculo en ≤ 5 segundos."*

**Línea 365**: *"Consulta de estado de pedido por cliente institucional: respuesta en ≤ 1 segundo."*

**Líneas 388-389**: *"La aplicación Web deberá contar con un sistema de gestión de inventarios que permita localizar un producto en una bodega en menos de un segundo."*

**Líneas 390-391**: *"El algoritmo de recomendación debe entregar la solución óptima de cumplimiento de una orden de compra en menos de 2 segundos."*

**Líneas 373-374**: *"Un producto será localizado en la bodega en menos de un segundo"*

**Líneas 376-377**: *"La generación de las rutas de entrega de los camiones de forma óptima. Este cálculo se debe realizar en menos de 3 segundos."*

**Líneas 378-380**: *"La aplicación web le debe permitir al encargado de logística observar la ubicación de todos los camiones disponibles, los cuales se deben poder ver en tiempo real en un mapa. La actualización del mapa y cada uno de los camiones debe refrescarse en menos de 500 milisegundos."*

**Líneas 474-475**: *"A la fuerza de ventas, le debe permitir consultar la ruta de visitas programada para un día, indicando los tiempos de desplazamiento y si debe haber cambios en la ruta para optimizar su tiempo. Registro de visitas a clientes, y creación de pedidos en línea con consulta de la disponibilidad de productos en tiempo real. La aplicación debe calcular el tiempo de entrega y notificar en menos de 2 segundos al vendedor la fecha de entrega de los productos."*

**Líneas 502-504**: *"Respuestas de consulta inferiores a 2 segundos en tareas críticas (como localizar un producto o consultar un pedido)."* -->

#### Descripción
Respuestas críticas del sistema deben cumplir tiempos estrictos para operaciones en tiempo real.

#### Criterios de Aceptación
- Localización de productos en bodega: ≤1 segundo
- Consulta de inventario en tiempo real: ≤2 segundos
- Generación de rutas óptimas: ≤3 segundos
- Actualización de ubicación de camiones: ≤500 milisegundos
- Procesamiento de pedidos: ≤2 segundos
- Consulta de estado de pedido por parte del cliente: ≤1 segundos
- Registro y carga inicial de datos: ≤1 segundos

#### Casos de Prueba Arquitectónica
```
GIVEN: 100 usuarios concurrentes consultando inventario
WHEN: Se ejecuta búsqueda de producto por SKU
THEN: Respuesta del sistema ≤2 segundos en 95% de casos
AND: Respuesta del sistema ≤3 segundos en 99% de casos
```

#### Tácticas Arquitectónicas
- **Caching**: Redis para consultas frecuentes
- **Database indexing**: Índices optimizados en PostgreSQL
- **Data locality**: Sharding geográfico por país
- **Async processing**: Operaciones no críticas en background

---

### 2.3 ASR-003: Escalabilidad Elástica
**Categoría**: Atributo de Calidad  
**Prioridad**: ALTA  
<!-- **Referencia**: Enunciado líneas 505-507, 527-533

#### Solicitud Textual del Cliente
**Líneas 505-507**: *"Capacidad para atender hasta 100 usuarios concurrentes por país, con picos de 400 transacciones por minuto en campañas sanitarias."*

**Líneas 527-530**: *"La plataforma debe soportar el crecimiento proyectado de la compañía por los próximos 5 años: Incremento de hasta 100% en volumen de productos activos (de 5,500 a 11,000 referencias). Incremento de hasta 300% en volumen de transacciones por expansión regional."*

**Líneas 531-532**: *"Soporte para 100 usuarios concurrentes por país, con picos de 400 usuarios totales en eventos sanitarios."*

**Líneas 533-534**: *"El sistema debe ser capaz de añadir nodos de procesamiento en la nube de forma automática ante picos de carga (autoescalado horizontal)."*

**Líneas 535-536**: *"La base de datos debe permitir sharding geográfico para balancear la carga por país o centro de distribución."*

**Líneas 515-516**: *"El módulo de ventas deberá procesar 100 pedidos por minuto, pero podría subir a 400 pedidos por minuto hasta por periodos de una hora."*

**Líneas 360-363**: *"Procesamiento de pedidos simultáneos: Capacidad base: 100 pedidos/minuto. Escalamiento en campañas o emergencias: hasta 400 pedidos/minuto durante 1 hora"* -->

#### Descripción
Sistema debe escalar automáticamente para soportar carga variable por país y campañas sanitarias.

#### Criterios de Aceptación
- Capacidad base: 100 usuarios concurrentes por país
- Escalamiento en picos: hasta 400 transacciones/minuto durante 1 hora
- Auto-scaling horizontal automático
- Soporte para crecimiento 300% en volumen de transacciones (5 años)

#### Casos de Prueba Arquitectónica
```
GIVEN: Sistema operando con carga normal (100 usuarios/país)
WHEN: Se detecta pico de 400 transacciones/minuto
THEN: Sistema escala automáticamente en <2 minutos
AND: Performance se mantiene dentro de SLAs
AND: Sistema escala hacia abajo al normalizar carga
```

#### Tácticas Arquitectónicas
- **Horizontal scaling**: Kubernetes auto-scaling
- **Load balancing**: Distribution de carga inteligente
- **Resource pooling**: Pool de conexiones dinámico
- **Microservices**: Escalamiento independiente por servicio

---

### 2.4 ASR-004: Seguridad Multicapa
**Categoría**: Atributo de Calidad  
**Prioridad**: CRÍTICA  
<!-- **Referencia**: Enunciado líneas 509-510, 567-582

#### Solicitud Textual del Cliente
**Líneas 509-510**: *"Cifrado de datos sensibles, autenticación multifactor, trazabilidad de movimientos y validación de integridad de datos."*

**Líneas 567-568**: *"Autenticación multifactor para todos los usuarios administrativos y comerciales."*

**Líneas 568-569**: *"Encriptación de datos sensibles (productos de uso restringido, información institucional, trazabilidad de medicamentos)."*

**Líneas 570-575**: *"Protección contra ataques comunes: CSRF, XSS, SQL Injection, directory traversal"*

**Líneas 577-578**: *"Registro y auditoría de todas las operaciones sensibles, incluyendo: Pedidos, devoluciones, modificaciones de inventario, cambios regulatorios."*

**Líneas 580-581**: *"Alertas en menos de 2 segundos ante operaciones sospechosas (accesos desde ubicaciones no permitidas, duplicación de pedidos, acceso a productos restringidos sin permisos)."*

**Líneas 582-583**: *"Backups automatizados con pruebas regulares de recuperación (disaster recovery en menos de 6 horas)."*

**Líneas 461-462**: *"Seguridad reforzada para instituciones públicas o de alto riesgo (cifrado, control de acceso por perfil, trazabilidad)."* -->

#### Descripción
Protección integral de datos sensibles con cumplimiento regulatorio para sector farmacéutico.

#### Criterios de Aceptación
- Autenticación multifactor obligatoria
- Cifrado de datos sensibles (medicamentos controlados, info institucional)
- Trazabilidad completa de transacciones
- Protección contra CSRF, XSS, SQL Injection, Directory Traversal
- Alertas de operaciones sospechosas en <2 segundos

#### Casos de Prueba Arquitectónica
```
GIVEN: Usuario intenta acceso con credenciales válidas
WHEN: Se detecta acceso desde ubicación no autorizada
THEN: Sistema requiere factor adicional de autenticación
AND: Se genera alerta automática en <2 segundos
AND: Transacción se registra en auditoría
```

#### Tácticas Arquitectónicas
- **Defense in depth**: Múltiples capas de seguridad
- **Zero trust**: Verificación continua de identidad
- **Encryption**: Datos en tránsito y reposo
- **Audit logging**: Registro inmutable de transacciones

---

### 2.5 ASR-005: Integración Multi-Sistema
**Categoría**: Restricción Técnica  
**Prioridad**: ALTA  
<!-- **Referencia**: Enunciado líneas 507-508, 343-344

#### Solicitud Textual del Cliente
**Líneas 507-508**: *"Conectividad con el módulo móvil, sensores de monitoreo de temperatura (IoT), sistemas regulatorios y plataformas bancarias."*

**Líneas 343-344**: *"Integración con módulos de ventas e inventarios, para obtener información en tiempo real sobre demanda estimada, ventas históricas y eventos estacionales."*

**Líneas 112-114**: *"El proceso de compras incluye integración con sistemas regulatorios locales para verificar certificados sanitarios, autorizaciones de comercialización y fechas de vencimiento."*

**Líneas 398-400**: *"Es importante poder contar con una herramienta que permite la asociación de productos a condiciones tributarias y regulatorias específicas por país. Debe ser posible cargar la información de catálogos Externos en menos de 3 segundos."*

**Líneas 409-410**: *"El Módulo de Rutas debe permitir la planeación y visualización de rutas de entrega con asignación automática de pedidos a vehículos, incluyendo la consulta en tiempo real del estado de cada camión y visualización en mapa con actualización cada 500 milisegundos."* -->

#### Descripción
Conectividad robusta con sistemas externos críticos para operación multinacional.

#### Criterios de Aceptación
- APIs funcionales con sistemas regulatorios (FDA, EMA, INVIMA, DIGEMID, COFEPRIS)
- Integración con plataformas bancarias
- Conectividad con sensores IoT (GPS, temperatura)
- Servicios de mapas para optimización de rutas
- Tolerancia a fallos de sistemas externos

#### Casos de Prueba Arquitectónica
```
GIVEN: Sistema integrando con API regulatoria externa
WHEN: API externa no responde en 10 segundos
THEN: Sistema activa modo degradado
AND: Operación continúa con datos cached
AND: Se programa re-intento automático
```

#### Tácticas Arquitectónicas
- **API Gateway**: Punto único de integración
- **Circuit breaker**: Aislamiento de fallos externos
- **Retry patterns**: Reintentos con backoff exponencial
- **Data synchronization**: Sincronización eventual con sistemas externos

---

### 2.6 ASR-006: Confidencialidad Regulatoria
**Categoría**: Atributo de Calidad  
**Prioridad**: CRÍTICA  
<!-- **Referencia**: Enunciado líneas 112-113, 398-400

#### Solicitud Textual del Cliente
**Líneas 112-113**: *"La compañía trabaja con una red de más de 400 proveedores certificados, tanto nacionales como internacionales, los cuales deben cumplir con estrictas normativas sanitarias (FDA, EMA, INVIMA, DIGEMID, COFEPRIS, entre otras)."*

**Líneas 398-400**: *"Es importante poder contar con una herramienta que permite la asociación de productos a condiciones tributarias y regulatorias específicas por país. Debe ser posible cargar la información de catálogos Externos en menos de 3 segundos. La consulta del historial de compras por producto, proveedor y país se debe poder hacer en menos de dos segundos."*

**Líneas 561-562**: *"Se deben documentar interfaces de integración con módulos externos (sistemas regulatorios, bancos, dispositivos IoT) para facilitar evolución."*

**Líneas 568-569**: *"Encriptación de datos sensibles (productos de uso restringido, información institucional, trazabilidad de medicamentos)."*

**Líneas 461-462**: *"Seguridad reforzada para instituciones públicas o de alto riesgo (cifrado, control de acceso por perfil, trazabilidad)."*

**Línea 39**: *"MediSupply es una empresa multinacional, que tiene presencia en Colombia, Perú, Ecuador y México"* (Regulaciones por país) -->

#### Descripción
Protección de información sensible según normativas farmacéuticas multinacionales.

#### Criterios de Aceptación
- Clasificación de datos por nivel de sensibilidad
- Acceso basado en roles y país de operación
- Encriptación específica para medicamentos controlados
- Cumplimiento con normativas locales (FDA, INVIMA, etc.)
- Data residency por país cuando sea requerido

#### Casos de Prueba Arquitectónica
```
GIVEN: Usuario con rol "Vendedor Colombia"
WHEN: Intenta acceder a información de medicamentos controlados México
THEN: Sistema deniega acceso
AND: Se registra intento en auditoría
AND: Se mantiene trazabilidad de la decisión
```

#### Tácticas Arquitectónicas
- **Role-based access control**: Autorización granular
- **Data classification**: Etiquetado automático de sensibilidad
- **Geographic partitioning**: Datos por jurisdicción
- **Encryption at rest**: Protección de datos almacenados

---

## 3. Historias de Arquitectura

### 3.1 Historia Arch-001: Cache Distribuido para Inventario
<!-- **Referencia**: Semana-1.md Épica 1, Feature F01 -->

#### Narrativa
```
Como desarrollador del sistema de inventario
Quiero implementar un cache distribuido Redis
Para que las consultas de localización de productos respondan en ≤1 segundo
```

#### Criterios de Aceptación Técnicos
- Cache hit ratio >90% para consultas de inventario
- TTL configurable por tipo de dato (inventario: 30s, catálogo: 5min)
- Invalidación automática en updates de inventario
- Failover a base de datos principal si cache falla

#### Impacto en ASRs
- **ASR-002**: Contribuye directamente a latencia ultra-baja
- **ASR-003**: Reduce carga en base de datos principal

---

### 3.2 Historia Arch-002: Microservicios por Dominio
<!-- **Referencia**: Semana-2.md, modelo de componentes -->

#### Narrativa
```
Como arquitecto del sistema
Quiero descomponer la aplicación en microservicios por dominio de negocio
Para lograr escalabilidad independiente y tolerancia a fallos
```

#### Criterios de Aceptación Técnicos
- Servicios independientes: Catálogo, Inventario, Pedidos, Rutas, CRM
- Comunicación asíncrona entre servicios no críticos
- Service mesh para observabilidad y seguridad
- Database per service pattern

#### Impacto en ASRs
- **ASR-001**: Aislamiento de fallos entre servicios
- **ASR-003**: Escalamiento independiente por servicio
- **ASR-005**: Facilitación de integraciones externas

---

### 3.3 Historia Arch-003: Sharding Geográfico de Datos
<!-- **Referencia**: Enunciado líneas 540-542, Acta REST-T008 -->

#### Narrativa
```
Como administrador de base de datos
Quiero implementar sharding geográfico por país
Para cumplir con regulaciones de residencia de datos y optimizar latencia
```

#### Criterios de Aceptación Técnicos
- Partición de datos por país de operación
- Cross-shard queries para reportes consolidados
- Backup y recovery por shard independiente
- Balancing automático de cargas por región

#### Impacto en ASRs
- **ASR-002**: Reduce latencia por proximidad geográfica
- **ASR-006**: Cumple requisitos de residencia de datos
- **ASR-003**: Permite escalamiento por región

---

### 3.4 Historia Arch-004: Event Sourcing para Auditoría
<!-- **Referencia**: Enunciado líneas 577-581, Semana-1 Épica 4 -->

#### Narrativa
```
Como oficial de cumplimiento
Quiero que todas las transacciones críticas se registren como eventos inmutables
Para garantizar trazabilidad completa y cumplimiento regulatorio
```

#### Criterios de Aceptación Técnicos
- Event store inmutable para todas las transacciones
- Replay de eventos para reconstruir estado
- Timestamps precisos con sincronización NTP
- Retención de events por 7 años (cumplimiento regulatorio)

#### Impacto en ASRs
- **ASR-004**: Proporciona trazabilidad completa
- **ASR-006**: Soporta cumplimiento regulatorio
- **ASR-001**: Permite recovery point-in-time

---

### 3.5 Historia Arch-005: API Gateway con Rate Limiting
<!-- **Referencia**: Semana-2.md modelo de componentes, ASR-003 -->

#### Narrativa
```
Como administrador de infraestructura
Quiero implementar API Gateway con rate limiting inteligente
Para proteger servicios backend y gestionar carga de forma eficiente
```

#### Criterios de Aceptación Técnicos
- Rate limiting por usuario, IP y tipo de endpoint
- Throttling adaptativo basado en carga del sistema
- Circuit breaker para servicios downstream
- Métricas en tiempo real de uso de APIs

#### Impacto en ASRs
- **ASR-003**: Gestiona carga y protege escalabilidad
- **ASR-004**: Previene ataques de denegación de servicio
- **ASR-005**: Centraliza gestión de integraciones


---

*Documento controlado - Versión 1.0 - Proyecto MediSupply 2025*  
*Actualizado: 15 Agosto 2025 - Consultor de Arquitectura*  
*ASRs Definidos: 6 | Historias de Arquitectura: 5* 

