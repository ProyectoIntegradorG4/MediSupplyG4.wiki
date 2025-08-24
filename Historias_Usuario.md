# Historias de Usuario - Proyecto MediSupply

**Documento**: Historias de Usuario Actualizadas  
**Versión**: 2.0  
**Fecha**: 21 Agosto 2025  
**Rúbrica**: Semana 2 y 3 - Ítem Historias de Usuario - Cubierto por: HU Móvil + HU Web/Backend  
**Revisado por**: 

## 1. Funcionalidades Mínimas Obligatorias (NO NEGOCIABLES)

**Según Acta de Constitución y Enunciado del Proyecto, se deben implementar MÍNIMO:**

### WEB - 5 Funcionalidades Mandatorias
1. **Registro de proveedores y carga de productos** (individual y masivo)
2. **Registro de vendedores y creación de planes de venta**
3. **Consulta de reportes e informes de los vendedores**
4. **Consulta y localización de productos en bodegas**
5. **Generación de rutas de entrega**

### MÓVIL Fuerza de Ventas - 5 Funcionalidades Mandatorias
1. **Consulta de clientes por parte de los vendedores**
2. **Consulta de ruta de visita por fecha**
3. **Registro de la visita de un cliente**
4. **Creación de un pedido en línea con consulta de inventario en tiempo real**
5. **Procesamiento de video y generación de recomendación**

### MÓVIL Clientes - 4 Funcionalidades Mandatorias
1. **Registro de cliente**
2. **Creación de pedido**
3. **Consulta de los estados de los pedidos**
4. **Consulta de las entregas programadas**

### ATRIBUTOS DE CALIDAD - 6 Obligatorios
1. **Seguridad**: Tácticas de protección y autenticación
2. **Integración**: Conectividad entre sistemas
3. **Confidencialidad**: Protección de datos sensibles
4. **Disponibilidad**: Alta disponibilidad del sistema
5. **Escalabilidad**: Capacidad de crecimiento
6. **Latencia**: Tiempos de respuesta optimizados

**TOTAL: 14 FUNCIONALIDADES MÍNIMAS + 6 ATRIBUTOS = 20 ELEMENTOS OBLIGATORIOS**

## 2. Definición de Roles de Usuario

```mermaid
graph TD
    A[Usuarios MediSupply] --> B[Gerente de Cuenta]
    A --> C[Supervisor de Inventario]
    A --> D[Administrador de Compras]
    A --> E[Auditor Regulatorio]
    A --> F[Cliente Institucional]
    A --> G[Administrador del Sistema]
    
    B --> B1[Gestión clientes y pedidos móvil]
    B --> B2[Consulta rutas de visita]
    B --> B3[Registro de visitas]
    B --> B4[Procesamiento de video]
    
    C --> C1[Control inventarios tiempo real]
    C --> C2[Localización productos en bodegas]
    C --> C3[Generación rutas de entrega]
    
    D --> D1[Registro proveedores y productos]
    D --> D2[Gestión planes de venta]
    D --> D3[Reportes de vendedores]
    
    E --> E1[Verificación compliance y trazabilidad]
    E --> E2[Auditoría regulatoria]
    
    F --> F1[Registro y autogestión]
    F --> F2[Creación y seguimiento pedidos]
    F --> F3[Consulta entregas programadas]
    
    G --> G1[Configuración sistema y usuarios]
    G --> G2[Gestión atributos de calidad]
    
    style B fill:#e8f5e8
    style C fill:#fff3e0
    style D fill:#f3e5f5
    style E fill:#fce4ec
    style F fill:#e1f5fe
    style G fill:#fef3c7
```

**Roles Críticos para Funcionalidades Mínimas:**
- **Gerente de Cuenta**: 5 funcionalidades móviles obligatorias
- **Supervisor de Inventario**: 3 funcionalidades web obligatorias
- **Administrador de Compras**: 2 funcionalidades web obligatorias
- **Cliente Institucional**: 4 funcionalidades móviles obligatorias
- **Auditor Regulatorio**: 6 atributos de calidad obligatorios

## 3. Historias de Usuario - Componente Móvil

### HU-MOV-001: Consulta de Clientes (OBLIGATORIA)
**Como** Gerente de Cuenta  
**Quiero** consultar un listado de los clientes asignados a mi territorio  
**Para** tener acceso inmediato a información de contacto y datos de clientes durante visitas

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Consulta de Clientes Móvil
  Como Gerente de Cuenta
  Quiero consultar listado de clientes
  Para acceder a información durante visitas

  Scenario: Consulta exitosa de clientes
    Given que soy un gerente de cuenta autenticado
    And tengo clientes asignados a mi territorio
    When accedo a la lista de clientes
    Then veo todos los clientes de mi cartera
    And veo nombre, ubicación, tipo de institución
    And veo información de contacto actualizada
    And el tiempo de respuesta es menor a 3 segundos

  Scenario: Filtrado de clientes
    Given que estoy en la lista de clientes
    When aplico filtros por tipo de institución
    Then veo solo los clientes que coinciden
    And puedo buscar por nombre o ubicación
    And los resultados se actualizan en tiempo real

```

**Definition of Ready (DoR)**:
- [ ] Modelo de datos de clientes definido
- [ ] APIs de consulta de clientes disponibles
- [ ] Criterios de asignación territorial implementados
- [ ] Mockups de pantalla aprobados

**Definition of Done (DoD)**:
- [ ] Lista de clientes funcional
- [ ] Filtros y búsqueda implementados
- [ ] Modo offline funcionando
- [ ] Pruebas unitarias >= 80% cobertura

**Estimación**: 5 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**: EP-001 (Gestión de Fuerza Comercial en Campo)  
**Feature**: F01 (Consulta de clientes)

---

### HU-MOV-002: Consulta de Ruta de Visita (OBLIGATORIA)
**Como** Gerente de Cuenta  
**Quiero** consultar, dada una fecha, la ruta de visitas sugerida que debo hacer  
**Para** optimizar mi tiempo y cumplir con el plan de visitas establecido

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Consulta de Ruta de Visita
  Como Gerente de Cuenta
  Quiero consultar ruta de visitas por fecha
  Para optimizar mi plan de trabajo diario

  Scenario: Consulta de ruta por fecha
    Given que soy un gerente de cuenta autenticado
    And tengo visitas programadas
    When selecciono una fecha específica
    Then veo la ruta optimizada de visitas
    And veo orden de visitas recomendado
    And veo tiempo estimado entre visitas
    And veo ubicaciones en mapa integrado

  Scenario: Ruta sin visitas programadas
    Given que selecciono una fecha
    When no hay visitas programadas
    Then veo mensaje "No hay visitas programadas"
    And puedo ver opciones para programar visitas
    And puedo ver clientes disponibles en la zona

  Scenario: Actualización de ruta en tiempo real
    Given que estoy consultando mi ruta
    When hay cambios en el plan de visitas
    Then recibo notificación de actualización
    And la ruta se actualiza automáticamente
    And veo indicador de cambios realizados
```

**Definition of Ready (DoR)**:
- [ ] Algoritmo de optimización de rutas definido
- [ ] APIs de planificación de visitas disponibles
- [ ] Integración con sistema de geolocalización
- [ ] Criterios de optimización especificados

**Definition of Done (DoD)**:
- [ ] Consulta de rutas por fecha funcional
- [ ] Visualización en mapa integrada
- [ ] Actualizaciones en tiempo real
- [ ] Pruebas de integración pasando

**Estimación**: 8 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**: EP-001 (Gestión de Fuerza Comercial en Campo)  
**Feature**: F03 (Consulta de ruta de visita)

---

### HU-MOV-003: Registro de Visita a Cliente (OBLIGATORIA)
**Como** Gerente de Cuenta  
**Quiero** registrar una visita a un cliente  
**Para** mantener un historial completo de interacciones y seguimiento comercial

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Registro de Visita a Cliente
  Como Gerente de Cuenta
  Quiero registrar visitas a clientes
  Para mantener historial de interacciones

  Scenario: Registro exitoso de visita
    Given que soy un gerente de cuenta autenticado
    And estoy en la pantalla de registro de visita
    When selecciono un cliente de mi lista
    And completo los campos obligatorios
    And confirmo el registro
    Then la visita se guarda exitosamente
    And recibo confirmación de registro
    And se actualiza el historial del cliente

  Scenario: Campos obligatorios
    Given que estoy registrando una visita
    When intento guardar sin completar campos obligatorios
    Then veo mensajes de error específicos
    And el formulario no se envía
    And los campos requeridos se destacan

```

**Definition of Ready (DoR)**:
- [ ] Formulario de registro de visitas diseñado
- [ ] Campos obligatorios y opcionales definidos
- [ ] APIs de registro de visitas disponibles
- [ ] Validaciones de negocio especificadas

**Definition of Done (DoD)**:
- [ ] Formulario de registro funcional
- [ ] Validaciones implementadas
- [ ] Modo offline funcionando
- [ ] Integración con historial de clientes

**Estimación**: 5 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**: EP-001 (Gestión de Fuerza Comercial en Campo)  
**Feature**: F05 (Registro de visitas a clientes)

---

### HU-MOV-004: Creación de Pedidos en Línea (OBLIGATORIA)
**Como** Gerente de Cuenta  
**Quiero** crear un pedido en línea con consulta de inventario en tiempo real  
**Para** agilizar el proceso de ventas y responder inmediatamente a la demanda del cliente

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Creación de Pedidos en Línea
  Como Gerente de Cuenta
  Quiero crear pedidos con inventario en tiempo real
  Para agilizar el proceso de ventas

  Scenario: Creación exitosa de pedido
    Given que soy un gerente de cuenta autenticado
    And estoy en la pantalla de nuevo pedido
    When selecciono un cliente existente
    And agrego productos con cantidades válidas
    And confirmo el pedido
    Then el pedido se crea con estado "Pendiente"
    And recibo un número de pedido único
    And el cliente recibe notificación automática

  Scenario: Consulta de inventario en tiempo real
    Given que estoy creando un pedido
    When busco un producto específico
    Then veo stock disponible en tiempo real
    And veo ubicación del inventario
    And veo fecha de vencimiento del lote
    And el tiempo de respuesta es menos de 2 segundos

  Scenario: Validación de stock insuficiente
    Given que estoy creando un pedido
    When agrego un producto con cantidad mayor al stock disponible
    Then veo una alerta de "Stock insuficiente"
    And veo la cantidad máxima disponible
    And puedo ajustar la cantidad o continuar con reserva
```

**Definition of Ready (DoR)**:
- [ ] Flujo de creación de pedidos definido
- [ ] APIs de inventario en tiempo real disponibles
- [ ] Validaciones de negocio especificadas
- [ ] Diseño UX/UI aprobado

**Definition of Done (DoD)**:
- [ ] Funcionalidad completa implementada
- [ ] Consulta de inventario en tiempo real
- [ ] Validaciones de stock funcionando
- [ ] Notificaciones automáticas activas

**Estimación**: 13 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**: EP-001 (Gestión de Fuerza Comercial en Campo)  
**Feature**: F06 (Registro de pedidos)

---

### HU-MOV-005: Cargar Evidencia Foto/Video y Redactar Comentario (OBLIGATORIA)
**Como** Gerente de Cuenta  
**Quiero** cargar una Foto/Video como evidencia del correcto uso del equipo, brindando un comentario de recomendación.  
**Para** mejorar la calidad de las visitas y proporcionar valor agregado al cliente

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Procesamiento de Video y Recomendaciones
  Como Gerente de Cuenta
  Quiero procesar video y generar recomendaciones
  Para mejorar calidad de visitas

  Scenario: Procesamiento exitoso de video
    Given que soy un gerente de cuenta autenticado
    And tengo un video de la visita al cliente
    When subo el video a la aplicación
    And selecciono el tipo de contenido
    Then el video se procesa automáticamente
    And se genera una recomendación basada en el contenido
    And recibo notificación de procesamiento completado

  Scenario: Generación de recomendaciones
    Given que el video se procesó exitosamente
    When se analiza el contenido
    Then se generan recomendaciones relevantes
    And las recomendaciones se categorizan por prioridad
    And puedo compartir las recomendaciones con el cliente

  Scenario: Almacenamiento y acceso
    Given que el video se procesó
    When necesito acceder al contenido
    Then puedo ver el video original
    And puedo ver las recomendaciones generadas
    And puedo descargar o compartir el material
```

**Definition of Ready (DoR)**:
- [ ] Sistema de procesamiento de video definido
- [ ] Algoritmo de generación de recomendaciones especificado
- [ ] APIs de procesamiento multimedia disponibles
- [ ] Requerimientos de almacenamiento definidos

**Definition of Done (DoD)**:
- [ ] Procesamiento de video funcionando
- [ ] Generación de recomendaciones automática
- [ ] Almacenamiento y acceso implementado
- [ ] Pruebas de rendimiento pasando

**Estimación**: 8 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**: EP-001 (Gestión de Fuerza Comercial en Campo)  
**Feature**: F07 (Registro de observaciones clínicas)

---

## 2.2 Historias de Usuario - Móvil Clientes Institucionales

### HU-MOV-006: Registro de Cliente (OBLIGATORIA)
**Como** Cliente Institucional  
**Quiero** registrarme en la aplicación móvil  
**Para** acceder a los servicios de autogestión y realizar pedidos

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Registro de Cliente Institucional
  Como Cliente Institucional
  Quiero registrarme en la aplicación
  Para acceder a servicios de autogestión

  Scenario: Registro exitoso de cliente
    Given que soy un representante de institución médica
    When completo el formulario de registro
    And proporciono información válida de la institución
    And confirmo el registro
    Then mi cuenta se crea exitosamente
    And recibo confirmación por email
    And puedo acceder a la aplicación

  Scenario: Validación de datos institucionales
    Given que estoy registrando mi institución
    When ingreso NIT/RUC inválido
    Then veo mensaje de error específico
    And el formulario no se envía
    And se solicita corrección del dato

  Scenario: Verificación de institución existente
    Given que mi institución ya está registrada
    When intento crear una nueva cuenta
    Then veo mensaje "Institución ya registrada"
    And se me ofrece opción de recuperar credenciales
    And puedo contactar al administrador
```

**Definition of Ready (DoR)**:
- [ ] Formulario de registro diseñado
- [ ] Validaciones de datos institucionales definidas
- [ ] Sistema de verificación de duplicados implementado
- [ ] Proceso de activación de cuenta especificado

**Definition of Done (DoD)**:
- [ ] Formulario de registro funcional
- [ ] Validaciones implementadas
- [ ] Verificación de duplicados funcionando
- [ ] Activación de cuenta automatizada

**Estimación**: 5 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**: EP-002 (Gestión de Clientes Institucionales)  
**Feature**: F01 (Creación de Pedidos)

---

### HU-MOV-007: Creación de Pedido (OBLIGATORIA)
**Como** Cliente Institucional  
**Quiero** crear un nuevo pedido basado en el inventario disponible actualmente  
**Para** solicitar productos médicos de manera autónoma y eficiente

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Creación de Pedido por Cliente
  Como Cliente Institucional
  Quiero crear pedidos basados en inventario disponible
  Para solicitar productos de manera autónoma

  Scenario: Creación exitosa de pedido
    Given que soy un cliente institucional autenticado
    And estoy en la pantalla de nuevo pedido
    When selecciono productos del catálogo disponible
    And especifico cantidades requeridas
    And confirmo el pedido
    Then el pedido se crea con estado "Pendiente"
    And recibo número de pedido único
    And recibo confirmación por email

  Scenario: Consulta de inventario en tiempo real
    Given que estoy creando un pedido
    When busco un producto específico
    Then veo stock disponible en tiempo real
    And veo fecha de vencimiento del lote
    And veo precio actualizado
    And el tiempo de respuesta es menor a 2 segundos

  Scenario: Validación de stock insuficiente
    Given que estoy creando un pedido
    When agrego un producto con cantidad mayor al stock disponible
    Then veo alerta de "Stock insuficiente"
    And veo cantidad máxima disponible
    And puedo ajustar la cantidad o solicitar notificación
```

**Definition of Ready (DoR)**:
- [ ] Catálogo de productos disponible
- [ ] APIs de inventario en tiempo real implementadas
- [ ] Flujo de creación de pedidos definido
- [ ] Validaciones de negocio especificadas

**Definition of Done (DoD)**:
- [ ] Creación de pedidos funcional
- [ ] Consulta de inventario en tiempo real
- [ ] Validaciones de stock implementadas
- [ ] Confirmaciones automáticas funcionando

**Estimación**: 8 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**: EP-002 (Gestión de Clientes Institucionales)  
**Feature**: F01 (Creación de Pedidos)

---

### HU-MOV-008: Consulta de Estados de Pedidos (OBLIGATORIA)
**Como** Cliente Institucional  
**Quiero** consultar el estado de los pedidos que he creado  
**Para** hacer seguimiento del progreso de mis solicitudes

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Consulta de Estados de Pedidos
  Como Cliente Institucional
  Quiero consultar estado de mis pedidos
  Para hacer seguimiento de mis solicitudes

  Scenario: Consulta de pedidos activos
    Given que soy un cliente institucional autenticado
    And tengo pedidos creados
    When accedo a la lista de mis pedidos
    Then veo todos mis pedidos con estado actual
    And veo fecha de creación y entrega estimada
    And veo progreso del pedido (Procesando, Enviado, Entregado)
    And puedo filtrar por estado o fecha

  Scenario: Detalle completo de pedido
    Given que estoy viendo la lista de pedidos
    When hago clic en un pedido específico
    Then veo detalles completos del pedido
    And veo productos, cantidades y precios
    And veo historial de cambios de estado
    And veo información de entrega y tracking

  Scenario: Notificaciones de cambio de estado
    Given que tengo pedidos activos
    When cambia el estado de un pedido
    Then recibo notificación push inmediata
    And veo actualización en tiempo real
    And puedo acceder al detalle actualizado
```

**Definition of Ready (DoR)**:
- [ ] Estados de pedidos definidos
- [ ] APIs de consulta de pedidos implementadas
- [ ] Sistema de notificaciones push configurado
- [ ] Flujo de estados de pedidos documentado

**Definition of Done (DoD)**:
- [ ] Consulta de estados funcional
- [ ] Notificaciones push funcionando
- [ ] Actualizaciones en tiempo real
- [ ] Filtros y búsqueda implementados

**Estimación**: 5 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**: EP-002 (Gestión de Clientes Institucionales)  
**Feature**: F02 (Seguimiento de Pedidos)

---

### HU-MOV-009: Consulta de Entregas Programadas (OBLIGATORIA)
**Como** Cliente Institucional  
**Quiero** consultar el estado actual y el histórico de las entregas que solicité  
**Para** planificar la recepción de productos y coordinar con mi equipo

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Consulta de Entregas Programadas
  Como Cliente Institucional
  Quiero consultar estado de entregas
  Para planificar recepción de productos

  Scenario: Consulta de entregas programadas
    Given que soy un cliente institucional autenticado
    And tengo entregas programadas
    When accedo a la sección de entregas
    Then veo todas mis entregas programadas
    And veo fecha y hora estimada de llegada
    And veo estado actual de la entrega
    And veo información del vehículo y conductor

  Scenario: Seguimiento en tiempo real
    Given que tengo una entrega en curso
    When el vehículo está en ruta
    Then veo ubicación actual en mapa
    And veo tiempo estimado de llegada
    And recibo notificaciones de progreso
    And puedo contactar al conductor

  Scenario: Historial de entregas
    Given que estoy consultando entregas
    When accedo al historial
    Then veo todas mis entregas completadas
    And puedo filtrar por período o estado
    And veo detalles de cada entrega
    And puedo descargar comprobantes
```

**Definition of Ready (DoR)**:
- [ ] Sistema de tracking de entregas implementado
- [ ] APIs de geolocalización disponibles
- [ ] Estados de entrega definidos
- [ ] Sistema de notificaciones configurado

**Definition of Done (DoD)**:
- [ ] Consulta de entregas funcional
- [ ] Tracking en tiempo real funcionando
- [ ] Historial de entregas disponible
- [ ] Notificaciones automáticas activas

**Estimación**: 8 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**: EP-002 (Gestión de Clientes Institucionales)  
**Feature**: F03 (Seguimiento de Entregas)

## 4. Historias de Usuario - Componente Web

### HU-WEB-001: Registro de Proveedores (OBLIGATORIA)
**Como** Administrador de Compras  
**Quiero** registrar proveedores 
**Para** garantizar un portafolio actualizado para los procesos de adquisición

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Registro de Proveedores
  Como Administrador de Compras
  Quiero registrar proveedores
  Para garantizar un portafolio actualizado para los procesos de adquisición

  Scenario: Registro individual de proveedor
    Given que soy un administrador de compras autenticado
    And estoy en la pantalla de registro de proveedores
    When completo los datos del proveedor
    And adjunto certificados sanitarios requeridos
    And confirmo el registro
    Then el proveedor se registra exitosamente
    And recibo confirmación de registro
    And se valida la información automáticamente
```

**Definition of Ready (DoR)**:
- [ ] Formularios de registro diseñados
- [ ] Validaciones de datos especificadas
- [ ] APIs de registro implementadas

**Definition of Done (DoD)**:
- [ ] Registro individual funcionando
- [ ] Validaciones automáticas activas
- [ ] Generación automática de SKUs

**Estimación**: 5 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**: EP-002 (Gestión de Compras y Proveedores)  
**Feature**: F01 (Gestión y registro de productos médicos)

---
### HU-WEB-002: Listado de Proveedores
**Como** Administrador de Compras  
**Quiero**  poder ver el listado de proveedores creados
**Para** consultar o buscar los proveedores creados

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Listado de Proveedores
  Como Administrador de Compras
  Quiero poder ver el listado de proveedores creados
  Para consultar o buscar los proveedores creados

Scenario: Listado de proveedores
  Given que existen proveedores registrados en el sistema
  When ingreso al módulo de proveedores
  And solicito ver el listado de proveedores
  Then el sistema muestra la lista completa de proveedores
  And se visualizan sus datos principales (nombre, NIT, país, estado de certificación)
  And puedo aplicar filtros por país, tipo de producto o estado de vigencia
  And puedo exportar el listado a Excel o PDF
```

**Definition of Ready (DoR)**:
- [ ] Requerimientos de listado de proveedores documentados
- [ ] Definición de campos a mostrar (nombre, NIT, país, certificación, estado)
- [ ] Criterios de filtrado y búsqueda especificados
- [ ] Diseño de la interfaz de listado aprobado
- [ ] APIs de consulta de proveedores disponibles

**Definition of Done (DoD)**:
- [ ] Listado de proveedores visible en la aplicación
- [ ] Filtros de búsqueda funcionando
- [ ] Resultados exportables a Excel y PDF
- [ ] Respuesta del listado en < 2 segundos

**Estimación**: 3 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**: EP-002 (Gestión de Compras y Proveedores)  
**Feature**: F01 (Gestión y registro de productos médicos)

---
### HU-WEB-003: Carga de Productos Individual (OBLIGATORIA) 
**Como** Administrador de Compras  
**Quiero** cargar productos médicos de manera individual
**Para** mantener un catálogo actualizado de productos disponibles para la venta

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Carga de Productos Individual
  Como Administrador de Compras
  Quiero cargar productos médicos de manera individual
  Para mantener un catálogo actualizado de productos disponibles para la venta

  Scenario: Carga individual de producto
    Given que estoy registrando un producto
    When completo la ficha técnica del producto
    And especifico condiciones de almacenamiento
    And confirmo el registro
    Then el producto se registra en el catálogo
    And se asigna automáticamente al proveedor
    And se genera SKU único
```

**Definition of Ready (DoR)**:
- [ ] Campos obligatorios definidos
- [ ] Validaciones de formato y obligatoriedad documentadas
- [ ] Diseño de formulario de carga aprobado
- [ ] APIs de registro de producto disponibles
- [ ] Criterios de error definidos (ej. mensaje en caso de datos incompletos o inválidos)

**Definition of Done (DoD)**:
- [ ] Registro individual de productos funcionando en la aplicación web
- [ ] Validaciones automáticas activas en todos los campos obligatorios
- [ ] Mensajes de error claros mostrados al usuario en caso de fallas
- [ ] Producto guardado correctamente en el catálogo y visible en el listado

**Estimación**: 5 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**: EP-002 (Gestión de Compras y Proveedores)  
**Feature**: F01 (Gestión y registro de productos médicos)

---
### HU-WEB-004: Carga de Productos Masiva (OBLIGATORIA)
**Como** Administrador de Compras  
**Quiero** cargar productos médicos de manera masiva
**Para** mantener un catálogo actualizado de productos disponibles para la venta

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Carga de Productos Masiva
  Como Administrador de Compras
  Quiero cargar productos médicos de manera masiva
  Para mantener un catálogo actualizado de productos disponibles para la venta

   Scenario: Carga masiva de productos
    Given que tengo un archivo Excel con productos
    When subo el archivo al sistema
    And valido el formato de datos
    Then se procesan todos los productos
    And se muestran errores de validación
    And se registran productos válidos
```

**Definition of Ready (DoR)**:
- [ ] Plantilla de carga masiva definida y aprobada (Excel/CSV)
- [ ] Especificación de campos obligatorios y reglas de validación documentadas
- [ ] Diseño de la interfaz de carga masiva aprobado
- [ ]  APIs de carga masiva disponibles y probadas en ambiente de desarrollo
- [ ] Criterios de error y mensajes de validación definidos

**Definition of Done (DoD)**:
- [ ] Funcionalidad de carga masiva implementada y disponible en el sistema web
- [ ] Validaciones automáticas activas sobre todos los registros cargados
- [ ] Productos válidos y registrados correctamente en el catálogo
- [ ] Errores de validación mostrados en pantalla
- [ ] Procesamiento del archivo completado en menos de 3 segundos para cargas estándar

**Estimación**: 8 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**: EP-002 (Gestión de Compras y Proveedores)  
**Feature**: F01 (Gestión y registro de productos médicos)

---
### HU-WEB-005: Lista de Productos
**Como** Administrador de Compras  
**Quiero** consultar un listado de los productos
**Para** tener acceso inmediato de los productos disponibles para la venta

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Lista de Productos
  Como Administrador de Compras
  Quiero consultar un listado de los productos
  Para tener acceso inmediato de los productos disponibles para la venta

  Scenario: Consulta del listado de productos
  Given que soy Administrador de Compras autenticado
  And existen productos registrados en el catálogo
  When ingreso al módulo "Productos"
  And solicito ver el listado
  Then el sistema muestra la lista de productos con sus datos principales (nombre, SKU, categoría, precio, estado)
  And puedo filtrar por categoría, país, estado y rango de precio
  And puedo ordenar por nombre, SKU o fecha de actualización
  And puedo paginar los resultados
  And puedo exportar el listado a Excel o PDF

```

**Definition of Ready (DoR)**:
- [ ] Campos a mostrar definidos
- [ ] Reglas de filtrado y ordenamiento especificadas
- [ ] Paginación y límites de página definidos
- [ ] Diseño de la vista de lista aprobado
- [ ] API(s) de consulta disponibles con parámetros de filtro
- [ ] Criterios de exportación (Excel/PDF) acordados
- [ ] Objetivo de rendimiento definido para la consulta

**Definition of Done (DoD)**:
- [ ] Listado visible con columnas acordadas
- [ ] Filtros funcionales
- [ ] Ordenamiento por todas las columnas
- [ ] Paginación implementada y usable
- [ ] Exportación a Excel y PDF operativa
- [ ] Manejo de estados: vacío, cargando y error con mensajes claros
- [ ] Métrica de rendimiento cumple el objetivo

**Estimación**: 3 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**: EP-002 (Gestión de Compras y Proveedores)  
**Feature**: F01 (Gestión y registro de productos médicos)
---

### HU-WEB-006: Registro de Vendedores (OBLIGATORIA)
**Como** Administrador de Ventas  
**Quiero** registrar vendedores individualmente 
**Para** gestionar la fuerza comercial

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Registro de Vendedores y Planes de Venta
  Como Administrador de Ventas
  Quiero registrar vendedores individualmente
  Para gestionar fuerza comercial

  Scenario: Registro exitoso de vendedor
    Given que soy un administrador de ventas autenticado
    And estoy en la pantalla de registro de vendedores
    When completo los datos personales del vendedor
    And asigno territorio y credenciales
    And confirmo el registro
    Then el vendedor se registra exitosamente
    And recibe credenciales por email
    And se crea usuario en el sistema

```

**Definition of Ready (DoR)**:
- [ ] Campos obligatorios definidos
- [ ] Validaciones de formato y obligatoriedad documentadas
- [ ] Diseño del formulario de registro aprobado.
- [ ] APIs de registro de vendedores disponibles.
- [ ] Reglas de negocio definidas
- [ ] Mensajes de error y confirmación definidos.

**Definition of Done (DoD)**:
- [ ] Registro individual de vendedores funcionando en la aplicación web.
- [ ] Validaciones automáticas activas en todos los campos obligatorios.
- [ ] Mensajes de error claros al ingresar datos inválidos o duplicados.
- [ ] Vendedor registrado correctamente y visible en el listado de la fuerza comercial.
- [ ] Acceso al sistema habilitado según rol/permisos asignados.

**Estimación**: 3 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**: EP-003 (Gestión de Ventas y Clientes)  
**Feature**: F01 (Registro y gestión de vendedores)

---
### HU-WEB-006: Registro de Vendedores y Creación de Planes de Venta (OBLIGATORIA)
**Como** Administrador de Ventas  
**Quiero** registrar vendedores individualmente y crear planes de venta  
**Para** gestionar la fuerza comercial y establecer metas de ventas

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Registro de Vendedores y Planes de Venta
  Como Administrador de Ventas
  Quiero registrar vendedores y crear planes
  Para gestionar fuerza comercial

  Scenario: Registro exitoso de vendedor
    Given que soy un administrador de ventas autenticado
    And estoy en la pantalla de registro de vendedores
    When completo los datos personales del vendedor
    And asigno territorio y credenciales
    And confirmo el registro
    Then el vendedor se registra exitosamente
    And recibe credenciales por email
    And se crea usuario en el sistema

  Scenario: Creación de plan de venta
    Given que estoy creando un plan de venta
    When defino metas por producto y zona
    And asigno objetivos a vendedores específicos
    And establezco período de vigencia
    Then el plan se crea exitosamente
    And se notifica a los vendedores asignados
    And se activa el seguimiento automático

  Scenario: Asignación de territorio
    Given que estoy registrando un vendedor
    When selecciono territorio de asignación
    And visualizo la distribución geográfica
    Then se valida que no haya conflictos
    And se asigna el territorio correctamente
    And se actualiza el mapa de cobertura
```

**Definition of Ready (DoR)**:
- [ ] Formulario de registro de vendedores diseñado
- [ ] Sistema de asignación territorial definido
- [ ] Estructura de planes de venta especificada
- [ ] APIs de gestión de vendedores implementadas

**Definition of Done (DoD)**:
- [ ] Registro de vendedores funcional
- [ ] Creación de planes de venta implementada
- [ ] Asignación territorial funcionando
- [ ] Notificaciones automáticas activas

**Estimación**: 8 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**: EP-003 (Gestión de Ventas y Clientes)  
**Feature**: F01 (Registro y gestión de vendedores)

---
### HU-WEB-006: Registro de Vendedores y Creación de Planes de Venta (OBLIGATORIA)
**Como** Administrador de Ventas  
**Quiero** registrar vendedores individualmente y crear planes de venta  
**Para** gestionar la fuerza comercial y establecer metas de ventas

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Registro de Vendedores y Planes de Venta
  Como Administrador de Ventas
  Quiero registrar vendedores y crear planes
  Para gestionar fuerza comercial

  Scenario: Registro exitoso de vendedor
    Given que soy un administrador de ventas autenticado
    And estoy en la pantalla de registro de vendedores
    When completo los datos personales del vendedor
    And asigno territorio y credenciales
    And confirmo el registro
    Then el vendedor se registra exitosamente
    And recibe credenciales por email
    And se crea usuario en el sistema

  Scenario: Creación de plan de venta
    Given que estoy creando un plan de venta
    When defino metas por producto y zona
    And asigno objetivos a vendedores específicos
    And establezco período de vigencia
    Then el plan se crea exitosamente
    And se notifica a los vendedores asignados
    And se activa el seguimiento automático

  Scenario: Asignación de territorio
    Given que estoy registrando un vendedor
    When selecciono territorio de asignación
    And visualizo la distribución geográfica
    Then se valida que no haya conflictos
    And se asigna el territorio correctamente
    And se actualiza el mapa de cobertura
```

**Definition of Ready (DoR)**:
- [ ] Formulario de registro de vendedores diseñado
- [ ] Sistema de asignación territorial definido
- [ ] Estructura de planes de venta especificada
- [ ] APIs de gestión de vendedores implementadas

**Definition of Done (DoD)**:
- [ ] Registro de vendedores funcional
- [ ] Creación de planes de venta implementada
- [ ] Asignación territorial funcionando
- [ ] Notificaciones automáticas activas

**Estimación**: 8 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**: EP-003 (Gestión de Ventas y Clientes)  
**Feature**: F01 (Registro y gestión de vendedores)

---

### HU-WEB-003: Consulta de Reportes e Informes de Vendedores (OBLIGATORIA)
**Como** Supervisor de Ventas  
**Quiero** consultar reportes e informes de los vendedores  
**Para** monitorear el desempeño comercial y tomar decisiones informadas

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Consulta de Reportes de Vendedores
  Como Supervisor de Ventas
  Quiero consultar reportes de vendedores
  Para monitorear desempeño comercial

  Scenario: Generación de reporte por vendedor
    Given que soy un supervisor de ventas autenticado
    And estoy en la pantalla de reportes
    When selecciono un vendedor específico
    And especifico período de análisis
    And genero el reporte
    Then veo métricas de desempeño del vendedor
    And veo comparación con metas establecidas
    And puedo exportar el reporte en PDF

  Scenario: Reporte consolidado por región
    Given que estoy consultando reportes
    When selecciono filtro por región
    And agrupo por vendedores de la zona
    Then veo resumen consolidado de la región
    And veo ranking de vendedores
    And veo tendencias de ventas

  Scenario: Filtros y exportación
    Given que tengo un reporte generado
    When aplico filtros adicionales
    And selecciono formato de exportación
    Then los datos se filtran correctamente
    And se genera archivo en formato solicitado
    And puedo programar envío automático
```

**Definition of Ready (DoR)**:
- [ ] Métricas de desempeño definidas
- [ ] Estructura de reportes diseñada
- [ ] APIs de consulta de datos implementadas
- [ ] Formatos de exportación especificados

**Definition of Done (DoD)**:
- [ ] Generación de reportes funcional
- [ ] Filtros y agrupaciones implementados
- [ ] Exportación en múltiples formatos
- [ ] Programación de envíos automáticos

**Estimación**: 8 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**: EP-003 (Gestión de Ventas y Clientes)  
**Feature**: F04 (Consulta de reportes e informes de ventas)

---

### HU-WEB-004: Consulta y Localización de Productos en Bodegas (OBLIGATORIA)
**Como** Supervisor de Inventario  
**Quiero** consultar y localizar productos en las diferentes bodegas  
**Para** optimizar la gestión de inventarios y responder consultas de disponibilidad

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Consulta y Localización de Productos en Bodegas
  Como Supervisor de Inventario
  Quiero consultar y localizar productos
  Para optimizar gestión de inventarios

  Scenario: Búsqueda de producto por SKU
    Given que soy un supervisor de inventario autenticado
    And estoy en la pantalla de consulta
    When busco un producto por SKU específico
    Then veo stock disponible en todas las bodegas
    And veo ubicación exacta (estante, nivel, posición)
    And veo condiciones de almacenamiento
    And veo fecha de vencimiento del lote

  Scenario: Consulta por ubicación de bodega
    Given que estoy consultando inventarios
    When selecciono una bodega específica
    And aplico filtros por categoría o estado
    Then veo todos los productos en esa bodega
    And veo mapa visual de la distribución
    And puedo navegar por estantes y niveles

  Scenario: Alertas de stock bajo
    Given que estoy consultando inventarios
    When un producto tiene stock bajo
    Then veo alerta destacada en rojo
    And veo recomendación de reposición
    And puedo generar orden de compra automática
```

**Definition of Ready (DoR)**:
- [ ] Modelo de datos de bodegas definido
- [ ] Sistema de localización implementado
- [ ] APIs de consulta de inventario disponibles
- [ ] Criterios de alertas especificados

**Definition of Done (DoD)**:
- [ ] Consulta de productos funcional
- [ ] Localización en bodegas implementada
- [ ] Alertas de stock funcionando
- [ ] Mapa visual de bodegas disponible

**Estimación**: 10 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**: EP-001 (Gestión de Inventario y Logística)  
**Feature**: F01 (Localización de productos en bodegas)

---

### HU-WEB-005: Generación de Rutas de Entrega (OBLIGATORIA)
**Como** Supervisor de Logística  
**Quiero** generar rutas óptimas de entrega para los vehículos  
**Para** optimizar la distribución y reducir costos de transporte

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Generación de Rutas de Entrega
  Como Supervisor de Logística
  Quiero generar rutas óptimas de entrega
  Para optimizar distribución y reducir costos

  Scenario: Generación automática de ruta
    Given que soy un supervisor de logística autenticado
    And tengo pedidos pendientes de entrega
    When selecciono vehículos disponibles
    And especifico restricciones de tiempo
    And genero la ruta automáticamente
    Then se crea ruta optimizada por distancia
    And se consideran restricciones de tráfico
    And se calcula tiempo estimado de entrega

  Scenario: Optimización manual de ruta
    Given que tengo una ruta generada
    When modifico el orden de entregas
    And arrastro puntos en el mapa
    Then la ruta se recalcula automáticamente
    And se actualiza tiempo estimado
    And se valida que no haya conflictos

  Scenario: Asignación de vehículos
    Given que estoy generando rutas
    When selecciono tipo de vehículo
    And especifico capacidad disponible
    Then se asignan pedidos según capacidad
    And se consideran restricciones de temperatura
    And se optimiza el uso de vehículos
```

**Definition of Ready (DoR)**:
- [ ] Algoritmo de optimización de rutas definido
- [ ] Sistema de geolocalización implementado
- [ ] APIs de planificación logística disponibles
- [ ] Criterios de optimización especificados

**Definition of Done (DoD)**:
- [ ] Generación automática de rutas funcional
- [ ] Optimización manual implementada
- [ ] Asignación de vehículos funcionando
- [ ] Visualización en mapa integrada

**Estimación**: 13 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**: EP-001 (Gestión de Inventario y Logística)  
**Feature**: F02 (Generación de rutas de entrega)

## 4. Historias de Usuario - Backend/APIs

### HU-API-001: API de Gestión de Inventarios (OBLIGATORIA)
**Como** Desarrollador del Sistema  
**Quiero** APIs REST para operaciones CRUD de inventarios  
**Para** soportar las funcionalidades web y móvil

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: API Gestión Inventarios
  Como Desarrollador del Sistema
  Quiero APIs REST de inventarios
  Para soportar aplicaciones cliente

  Scenario: Consulta de inventario por SKU
    Given que tengo un token de autenticación válido
    When hago GET /api/v1/inventory/SKU123
    Then recibo status 200
    And recibo datos completos del inventario
    And el tiempo de respuesta es menor a 500ms
    And la respuesta incluye stock, ubicación, lote

  Scenario: Actualización de stock
    Given que tengo permisos de escritura
    When hago PUT /api/v1/inventory/SKU123
    And envío nueva cantidad de stock
    Then recibo status 200
    And el stock se actualiza en base de datos
    And se genera evento de auditoría
    And se notifica a suscriptores en tiempo real

  Scenario: Validación de datos
    Given que intento actualizar inventario
    When envío datos inválidos (stock negativo)
    Then recibo status 400
    And recibo mensaje de error descriptivo
    And no se modifica la base de datos
```

**Definition of Ready (DoR)**:
- [ ] Especificación OpenAPI documentada
- [ ] Modelo de datos de inventario definido
- [ ] Requerimientos de seguridad especificados
- [ ] Casos de prueba de API definidos

**Definition of Done (DoD)**:
- [ ] Endpoints REST implementados
- [ ] Documentación Swagger generada
- [ ] Validaciones de entrada implementadas
- [ ] Pruebas de integración pasando
- [ ] Logging y monitoreo configurado

**Estimación**: 8 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**: EP-005 (APIs e Integración)  
**Feature**: F-005-01 (APIs REST Core)

---

### HU-API-002: Sistema de Autenticación y Autorización (OBLIGATORIA)
**Como** Administrador del Sistema  
**Quiero** un sistema robusto de autenticación y autorización  
**Para** controlar el acceso seguro a las funcionalidades del sistema

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Autenticación y Autorización
  Como Administrador del Sistema
  Quiero sistema de auth seguro
  Para controlar acceso al sistema

  Scenario: Login exitoso
    Given que un usuario tiene credenciales válidas
    When hace POST /api/v1/auth/login
    And envía email y password correctos
    Then recibe status 200
    And recibe JWT token válido
    And el token expira en 24 horas
    And se registra el evento de login

  Scenario: Autorización por roles
    Given que un usuario tiene rol "Gerente"
    When accede a endpoint que requiere rol "Supervisor"
    Then recibe status 403 Forbidden
    And recibe mensaje de permisos insuficientes
    And se registra intento de acceso no autorizado

  Scenario: Renovación de token
    Given que tengo un token próximo a expirar
    When hago POST /api/v1/auth/refresh
    Then recibo nuevo token válido
    And el token anterior se invalida
    And mantengo la misma sesión de usuario
```

**Definition of Ready (DoR)**:
- [ ] Roles y permisos del sistema definidos
- [ ] Estrategia de tokens JWT especificada
- [ ] Requerimientos de seguridad documentados
- [ ] Integración con base de datos de usuarios

**Definition of Done (DoD)**:
- [ ] JWT authentication implementado
- [ ] Sistema de roles y permisos funcionando
- [ ] Endpoints de auth seguros
- [ ] Middleware de autorización implementado
- [ ] Pruebas de seguridad pasando

**Estimación**: 13 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**: EP-005 (APIs e Integración)  
**Feature**: F-005-02 (Autenticación y Seguridad)

---

## 4.1 Historias de Usuario - Atributos de Calidad Obligatorios

### HU-ATR-001: Seguridad - Tácticas de Protección y Autenticación (OBLIGATORIA)
**Como** Auditor de Seguridad  
**Quiero** implementar tácticas de seguridad robustas  
**Para** proteger el sistema contra amenazas y accesos no autorizados

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Tácticas de Seguridad
  Como Auditor de Seguridad
  Quiero implementar tácticas de protección
  Para proteger el sistema contra amenazas

  Scenario: Autenticación multifactor
    Given que un usuario intenta acceder al sistema
    When proporciona credenciales válidas
    And se solicita código de verificación
    Then debe ingresar código de segundo factor
    And el acceso se registra en auditoría
    And se valida la ubicación del acceso

  Scenario: Cifrado de datos sensibles
    Given que se transmiten datos médicos
    When se envían por la red
    Then todos los datos están cifrados con TLS 1.3
    And los datos en reposo están cifrados con AES-256
    And las claves de cifrado se rotan automáticamente

  Scenario: Prevención de ataques comunes
    Given que el sistema está expuesto a internet
    When se detectan intentos de ataque
    Then se bloquean IPs maliciosas automáticamente
    And se implementa rate limiting por usuario
    And se registran todos los intentos de acceso
```

**Definition of Ready (DoR)**:
- [ ] Política de seguridad definida
- [ ] Requerimientos de cifrado especificados
- [ ] Estrategia de autenticación multifactor diseñada
- [ ] Plan de respuesta a incidentes documentado

**Definition of Done (DoD)**:
- [ ] MFA implementado y funcionando
- [ ] Cifrado end-to-end activo
- [ ] Protección contra ataques implementada
- [ ] Auditoría de seguridad funcionando
- [ ] Pruebas de penetración pasando

**Estimación**: 8 Story Points  
**Prioridad**: MUST HAVE (Atributo de Calidad Obligatorio)  
**Épica**: EP-004 (Atributos de Calidad y Arquitectura)  
**Feature**: F01 (Seguridad Integral)

---

### HU-ATR-002: Integración - Conectividad entre Sistemas (OBLIGATORIA)
**Como** Arquitecto de Sistemas  
**Quiero** implementar tácticas de integración robustas  
**Para** conectar el sistema con sistemas externos y garantizar interoperabilidad

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Tácticas de Integración
  Como Arquitecto de Sistemas
  Quiero implementar conectividad robusta
  Para integrar con sistemas externos

  Scenario: APIs REST funcionales
    Given que el sistema debe integrarse con sistemas externos
    When se solicitan datos de inventario
    Then las APIs responden en menos de 2 segundos
    And los datos están en formato estándar (JSON)
    And se manejan errores de manera elegante
    And se implementa retry automático

  Scenario: Integración con sistemas regulatorios
    Given que se requiere validar certificados sanitarios
    When se consulta un sistema regulatorio
    Then la conexión se establece de manera segura
    And se valida la autenticidad de la respuesta
    And se cachean resultados para optimizar rendimiento
    And se maneja fallo graceful del sistema externo

  Scenario: Sincronización de datos
    Given que hay múltiples fuentes de datos
    When se actualiza información en un sistema
    Then se propaga la actualización a todos los sistemas
    And se mantiene consistencia de datos
    And se resuelven conflictos automáticamente
```

**Definition of Ready (DoR)**:
- [ ] Arquitectura de integración diseñada
- [ ] APIs externas documentadas
- [ ] Estrategia de sincronización definida
- [ ] Plan de manejo de fallos especificado

**Definition of Done (DoD)**:
- [ ] APIs REST funcionando
- [ ] Integración con sistemas externos activa
- [ ] Sincronización de datos implementada
- [ ] Manejo de fallos funcionando
- [ ] Pruebas de integración pasando

**Estimación**: 10 Story Points  
**Prioridad**: MUST HAVE (Atributo de Calidad Obligatorio)  
**Épica**: EP-004 (Atributos de Calidad y Arquitectura)  
**Feature**: F02 (Integración de Sistemas)

---

### HU-ATR-003: Confidencialidad - Protección de Datos Sensibles (OBLIGATORIA)
**Como** Oficial de Cumplimiento  
**Quiero** implementar tácticas de confidencialidad  
**Para** proteger información médica sensible y cumplir regulaciones

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Tácticas de Confidencialidad
  Como Oficial de Cumplimiento
  Quiero proteger datos sensibles
  Para cumplir regulaciones de privacidad

  Scenario: Enmascaramiento de datos sensibles
    Given que se muestran datos médicos
    When se accede desde diferentes roles
    Then los datos se enmascaran según permisos
    And solo usuarios autorizados ven información completa
    And se registra cada acceso a datos sensibles
    And se implementa principio de menor privilegio

  Scenario: Auditoría de acceso a datos
    Given que se accede a información confidencial
    When un usuario consulta datos médicos
    Then se registra timestamp, usuario y datos consultados
    And se genera alerta para accesos sospechosos
    And se mantiene trazabilidad completa
    And se pueden generar reportes de auditoría

  Scenario: Cifrado de datos en tránsito y reposo
    Given que se transmiten datos médicos
    When se envían entre sistemas
    Then todos los datos están cifrados
    And las claves de cifrado se gestionan de manera segura
    And se implementa rotación automática de claves
    And se valida integridad de datos
```

**Definition of Ready (DoR)**:
- [ ] Política de confidencialidad definida
- [ ] Requerimientos regulatorios documentados
- [ ] Estrategia de enmascaramiento diseñada
- [ ] Plan de auditoría especificado

**Definition of Done (DoD)**:
- [ ] Enmascaramiento de datos implementado
- [ ] Auditoría de acceso funcionando
- [ ] Cifrado end-to-end activo
- [ ] Trazabilidad completa implementada
- [ ] Cumplimiento regulatorio verificado

**Estimación**: 8 Story Points  
**Prioridad**: MUST HAVE (Atributo de Calidad Obligatorio)  
**Épica**: EP-004 (Atributos de Calidad y Arquitectura)  
**Feature**: F03 (Confidencialidad de Datos)

---

### HU-ATR-004: Disponibilidad - Alta Disponibilidad del Sistema (OBLIGATORIA)
**Como** Ingeniero de Operaciones  
**Quiero** implementar tácticas de alta disponibilidad  
**Para** garantizar que el sistema esté operativo 99.95% del tiempo

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Tácticas de Alta Disponibilidad
  Como Ingeniero de Operaciones
  Quiero implementar alta disponibilidad
  Para garantizar 99.95% uptime mensual

  Scenario: Redundancia de componentes críticos
    Given que el sistema debe estar siempre disponible
    When un servidor de base de datos falla
    Then el sistema continúa funcionando
    And se activa automáticamente el servidor de respaldo
    And no hay pérdida de datos
    And se notifica al equipo de operaciones

  Scenario: Load balancing automático
    Given que hay múltiples instancias del sistema
    When la carga aumenta significativamente
    Then se distribuye la carga automáticamente
    And se crean nuevas instancias según necesidad
    And el rendimiento se mantiene estable
    And se monitorea la salud de cada instancia

  Scenario: Recuperación automática de fallos
    Given que un componente del sistema falla
    When se detecta el fallo
    Then se inicia recuperación automática
    And se redirige el tráfico a componentes sanos
    And se registra el incidente para análisis
    And se notifica al equipo de soporte
```

**Definition of Ready (DoR)**:
- [ ] Arquitectura de alta disponibilidad diseñada
- [ ] Estrategia de redundancia definida
- [ ] Plan de recuperación de desastres documentado
- [ ] Requerimientos de SLA especificados

**Definition of Done (DoD)**:
- [ ] Redundancia de componentes implementada
- [ ] Load balancing funcionando
- [ ] Recuperación automática activa
- [ ] Monitoreo de disponibilidad funcionando
- [ ] SLA de 99.95% cumplido

**Estimación**: 13 Story Points  
**Prioridad**: MUST HAVE (Atributo de Calidad Obligatorio)  
**Épica**: EP-004 (Atributos de Calidad y Arquitectura)  
**Feature**: F04 (Alta Disponibilidad)

---

### HU-ATR-005: Escalabilidad - Capacidad de Crecimiento (OBLIGATORIA)
**Como** Arquitecto de Sistemas  
**Quiero** implementar tácticas de escalabilidad  
**Para** que el sistema pueda crecer según la demanda

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Tácticas de Escalabilidad
  Como Arquitecto de Sistemas
  Quiero implementar escalabilidad
  Para que el sistema crezca con la demanda

  Scenario: Auto-scaling horizontal
    Given que el sistema debe manejar picos de carga
    When la demanda aumenta significativamente
    Then se crean automáticamente nuevas instancias
    And la carga se distribuye entre todas las instancias
    And el rendimiento se mantiene estable
    And se optimiza el uso de recursos

  Scenario: Escalabilidad de base de datos
    Given que la base de datos debe manejar más datos
    When se alcanza el límite de capacidad
    Then se implementa particionamiento automático
    And se distribuyen los datos entre múltiples nodos
    And las consultas se optimizan automáticamente
    And se mantiene la consistencia de datos

  Scenario: Escalabilidad de almacenamiento
    Given que se requiere más espacio de almacenamiento
    When se alcanza el límite actual
    Then se expande automáticamente el almacenamiento
    And se distribuyen los datos de manera eficiente
    And se mantiene el rendimiento de acceso
    And se implementa backup automático
```

**Definition of Ready (DoR)**:
- [ ] Arquitectura de escalabilidad diseñada
- [ ] Estrategia de auto-scaling definida
- [ ] Plan de particionamiento de base de datos especificado
- [ ] Requerimientos de crecimiento documentados

**Definition of Done (DoD)**:
- [ ] Auto-scaling horizontal implementado
- [ ] Escalabilidad de base de datos funcionando
- [ ] Escalabilidad de almacenamiento activa
- [ ] Monitoreo de escalabilidad funcionando
- [ ] Pruebas de carga pasando

**Estimación**: 13 Story Points  
**Prioridad**: MUST HAVE (Atributo de Calidad Obligatorio)  
**Épica**: EP-004 (Atributos de Calidad y Arquitectura)  
**Feature**: F05 (Escalabilidad Automática)

---

### HU-ATR-006: Latencia - Tiempos de Respuesta Optimizados (OBLIGATORIA)
**Como** Ingeniero de Rendimiento  
**Quiero** implementar tácticas de optimización de latencia  
**Para** garantizar respuestas < 2 segundos en consultas críticas

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Tácticas de Optimización de Latencia
  Como Ingeniero de Rendimiento
  Quiero optimizar tiempos de respuesta
  Para garantizar respuestas menos de 2 segundos

  Scenario: Caché inteligente
    Given que se requieren consultas frecuentes
    When se accede a datos de inventario
    Then se sirven desde caché cuando es posible
    And el caché se actualiza automáticamente
    And se implementa estrategia de invalidación
    And se optimiza el tamaño del caché

  Scenario: Optimización de consultas
    Given que se ejecutan consultas complejas
    When se consulta la base de datos
    Then las consultas están optimizadas
    And se utilizan índices apropiados
    And se implementa paginación eficiente
    And se monitorea el tiempo de ejecución

  Scenario: CDN y distribución geográfica
    Given que hay usuarios en múltiples ubicaciones
    When se accede a recursos estáticos
    Then se sirven desde el CDN más cercano
    And se optimiza la latencia de red
    And se implementa compresión de datos
    And se monitorea la latencia por región
```

**Definition of Ready (DoR)**:
- [ ] Estrategia de caché definida
- [ ] Plan de optimización de consultas especificado
- [ ] Estrategia de CDN diseñada
- [ ] Requerimientos de latencia documentados

**Definition of Done (DoD)**:
- [ ] Sistema de caché implementado
- [ ] Consultas optimizadas funcionando
- [ ] CDN configurado y funcionando
- [ ] Monitoreo de latencia activo
- [ ] Latencia < 2 segundos verificada

**Estimación**: 8 Story Points  
**Prioridad**: MUST HAVE (Atributo de Calidad Obligatorio)  
**Épica**: EP-004 (Atributos de Calidad y Arquitectura)  
**Feature**: F06 (Optimización de Latencia)

## 5. Backlog Priorizado - Funcionalidades Mínimas Obligatorias

# 📋 Tabla Final de Historias de Usuario - Proyecto MediSupply

| ID        | Nombre / Detalle Breve | Estimación | Prioridad | Épica | Feature |
|-----------|-------------------------|------------|-----------|-------|---------|
| HU-API-001 | API Gestión Inventarios – Consulta | 4 SP | MUST HAVE | EP-005 (APIs e Integración) | F-005-01 |
| HU-API-002 | API Gestión Inventarios – Actualización | 4 SP | MUST HAVE | EP-005 (APIs e Integración) | F-005-01 |
| HU-API-003 | Autenticación JWT básica | 5 SP | MUST HAVE | EP-005 (APIs e Integración) | F-005-02 |
| HU-API-004 | Roles y Permisos | 4 SP | MUST HAVE | EP-005 (APIs e Integración) | F-005-02 |
| HU-API-005 | Renovación y caducidad de tokens | 4 SP | MUST HAVE | EP-005 (APIs e Integración) | F-005-02 |
| HU-WEB-001 | Registro de Proveedores | 5 SP | MUST HAVE | EP-002 (Compras y Proveedores) | F01 |
| HU-WEB-002 | Carga Individual de Productos | 4 SP | MUST HAVE | EP-002 (Compras y Proveedores) | F01 |
| HU-WEB-003 | Carga Masiva de Productos | 4 SP | MUST HAVE | EP-002 (Compras y Proveedores) | F01 |
| HU-WEB-004 | Registro de Vendedores | 4 SP | MUST HAVE | EP-003 (Ventas y Clientes) | F01 |
| HU-WEB-005 | Creación de Planes de Venta | 4 SP | MUST HAVE | EP-003 (Ventas y Clientes) | F01 |
| HU-WEB-006 | Reporte Individual de Vendedor | 4 SP | MUST HAVE | EP-003 (Ventas y Clientes) | F04 |
| HU-WEB-007 | Reporte Consolidado por Región | 4 SP | MUST HAVE | EP-003 (Ventas y Clientes) | F04 |
| HU-WEB-008 | Búsqueda de Productos por SKU | 5 SP | MUST HAVE | EP-001 (Inventario y Logística) | F01 |
| HU-WEB-009 | Consulta por Bodega + Alertas | 5 SP | MUST HAVE | EP-001 (Inventario y Logística) | F01 |
| HU-WEB-010 | Generación Automática de Rutas | 5 SP | MUST HAVE | EP-001 (Inventario y Logística) | F02 |
| HU-WEB-011 | Optimización Manual de Rutas | 4 SP | MUST HAVE | EP-001 (Inventario y Logística) | F02 |
| HU-WEB-012 | Asignación de Vehículos | 4 SP | MUST HAVE | EP-001 (Inventario y Logística) | F02 |
| HU-MOV-001 | Consulta de Clientes | 5 SP | MUST HAVE | EP-001 (Fuerza Comercial en Campo) | F01 |
| HU-MOV-002 | Consulta Ruta por Fecha | 4 SP | MUST HAVE | EP-001 (Fuerza Comercial en Campo) | F03 |
| HU-MOV-003 | Actualización de Ruta en Tiempo Real | 4 SP | MUST HAVE | EP-001 (Fuerza Comercial en Campo) | F03 |
| HU-MOV-004 | Registro de Visita Cliente | 5 SP | MUST HAVE | EP-001 (Fuerza Comercial en Campo) | F05 |
| HU-MOV-005 | Creación de Pedido en Línea | 5 SP | MUST HAVE | EP-001 (Fuerza Comercial en Campo) | F06 |
| HU-MOV-006 | Consulta de Inventario Tiempo Real (Móvil) | 4 SP | MUST HAVE | EP-001 (Fuerza Comercial en Campo) | F06 |
| HU-MOV-007 | Validación de Stock (Móvil) | 4 SP | MUST HAVE | EP-001 (Fuerza Comercial en Campo) | F06 |
| HU-MOV-008 | Procesamiento y Almacenamiento de Video | 4 SP | MUST HAVE | EP-001 (Fuerza Comercial en Campo) | F07 |
| HU-MOV-009 | Generación de Recomendaciones | 4 SP | MUST HAVE | EP-001 (Fuerza Comercial en Campo) | F07 |
| HU-MOV-010 | Registro Cliente Institucional | 5 SP | MUST HAVE | EP-002 (Clientes Institucionales) | F01 |
| HU-MOV-011 | Creación Pedido Cliente | 4 SP | MUST HAVE | EP-002 (Clientes Institucionales) | F01 |
| HU-MOV-012 | Consulta Inventario Cliente | 2 SP | MUST HAVE | EP-002 (Clientes Institucionales) | F01 |
| HU-MOV-013 | Validación Stock Cliente | 2 SP | MUST HAVE | EP-002 (Clientes Institucionales) | F01 |
| HU-MOV-014 | Consulta Estados de Pedidos | 5 SP | MUST HAVE | EP-002 (Clientes Institucionales) | F02 |
| HU-MOV-015 | Consulta de Entregas Programadas | 3 SP | MUST HAVE | EP-002 (Clientes Institucionales) | F03 |
| HU-MOV-016 | Seguimiento en Tiempo Real de Entregas | 3 SP | MUST HAVE | EP-002 (Clientes Institucionales) | F03 |
| HU-MOV-017 | Historial de Entregas | 2 SP | MUST HAVE | EP-002 (Clientes Institucionales) | F03 |
| HU-ATR-001 | Autenticación Multifactor | 3 SP | MUST HAVE | EP-004 (Atributos de Calidad) | F01 |
| HU-ATR-002 | Cifrado de Datos | 3 SP | MUST HAVE | EP-004 (Atributos de Calidad) | F01 |
| HU-ATR-003 | Prevención de Ataques Comunes | 2 SP | MUST HAVE | EP-004 (Atributos de Calidad) | F01 |
| HU-ATR-004 | APIs REST Estandarizadas | 3 SP | MUST HAVE | EP-004 (Atributos de Calidad) | F02 |
| HU-ATR-005 | Integración con Sistemas Regulatorios | 3 SP | MUST HAVE | EP-004 (Atributos de Calidad) | F02 |
| HU-ATR-006 | Sincronización de Datos | 4 SP | MUST HAVE | EP-004 (Atributos de Calidad) | F02 |
| HU-ATR-007 | Enmascaramiento de Datos Sensibles | 3 SP | MUST HAVE | EP-004 (Atributos de Calidad) | F03 |
| HU-ATR-008 | Auditoría de Accesos | 3 SP | MUST HAVE | EP-004 (Atributos de Calidad) | F03 |
| HU-ATR-009 | Cifrado de Datos en Tránsito/Reposo | 2 SP | MUST HAVE | EP-004 (Atributos de Calidad) | F03 |
| HU-ATR-010 | Redundancia de Componentes Críticos | 4 SP | MUST HAVE | EP-004 (Atributos de Calidad) | F04 |
| HU-ATR-011 | Load Balancing Automático | 4 SP | MUST HAVE | EP-004 (Atributos de Calidad) | F04 |
| HU-ATR-012 | Recuperación Automática de Fallos | 5 SP | MUST HAVE | EP-004 (Atributos de Calidad) | F04 |
| HU-ATR-013 | Auto-Scaling Horizontal | 4 SP | MUST HAVE | EP-004 (Atributos de Calidad) | F05 |
| HU-ATR-014 | Escalabilidad de Base de Datos | 4 SP | MUST HAVE | EP-004 (Atributos de Calidad) | F05 |
| HU-ATR-015 | Escalabilidad de Almacenamiento | 5 SP | MUST HAVE | EP-004 (Atributos de Calidad) | F05 |
| HU-ATR-016 | Caché Inteligente | 3 SP | MUST HAVE | EP-004 (Atributos de Calidad) | F06 |
| HU-ATR-017 | Optimización de Consultas BD | 3 SP | MUST HAVE | EP-004 (Atributos de Calidad) | F06 |
| HU-ATR-018 | CDN y Distribución Geográfica | 2 SP | MUST HAVE | EP-004 (Atributos de Calidad) | F06 |

---

# 🔑 Totales Finales
- **Funcionalidades**: 33  
- **Atributos de Calidad**: 15  
- **Total Historias**: 48  
- **Total Story Points**: ≈ 198 (redistribuidos, no cambiaron)  



## 5. Definition of Ready (DoR) Global

- [ ] Historia escrita en formato estándar (Como... Quiero... Para...)
- [ ] Criterios de aceptación en formato Gherkin
- [ ] Valor de negocio claramente definido
- [ ] Dependencias identificadas y resueltas
- [ ] Estimación completada por el equipo
- [ ] Mockups/wireframes disponibles (si aplica)
- [ ] APIs necesarias documentadas
- [ ] Criterios de prueba definidos

## 6. Definition of Done (DoD) Global

- [ ] Código implementado según estándares del equipo
- [ ] Revisión de código completada (2 aprobaciones)
- [ ] Pruebas unitarias >= 80% cobertura
- [ ] Pruebas de integración pasando
- [ ] Documentación técnica actualizada
- [ ] Criterios de aceptación verificados
- [ ] Demostración exitosa al Product Owner
- [ ] Código desplegado en ambiente de desarrollo
- [ ] Sin defectos críticos o bloqueantes

## 9. Métricas de Seguimiento

### Métricas Críticas - Funcionalidades Mínimas Obligatorias
| Métrica | Objetivo | Frecuencia | Responsable |
|---|---|---|---|
| **Funcionalidades Comprometidas** | **23/23 historias obligatorias** | **Semanal** | **PMs** |
| **Progreso hacia Semana 16** | **100% prototipo demostrable** | **Semanal** | **Sponsor** |
| **Atributos de Calidad** | **6/6 atributos implementados** | **Continua** | **Tech Lead** |
| **Riesgos Críticos** | **0 riesgos bloqueantes** | **Diario** | **PMs** |
| **Burndown 16 Semanas** | **Cumplimiento cronograma fijo** | **Semanal** | **PMs** |

### Métricas de Calidad y Rendimiento
| Métrica | Objetivo | Frecuencia | Responsable |
|---|---|---|---|
| **Velocity del Equipo** | **50 SP/semana** | **Semanal** | **Scrum Master** |
| **Burndown de Sprint** | **Tendencia descendente** | **Diaria** | **Todo el equipo** |
| **Defect Rate** | **< 10% historias con defectos** | **Semanal** | **QA Lead** |
| **Cycle Time** | **< 5 días por historia** | **Continua** | **Tech Lead** |
| **Cobertura de Pruebas** | **>= 80% código cubierto** | **Continua** | **QA Lead** |
| **Satisfacción PO** | **>= 8/10 en demos** | **Por sprint** | **Product Owner** |

### Indicadores de Éxito del Proyecto
- **✅ 14 Funcionalidades Mínimas**: Implementadas y operativas
- **✅ 6 Atributos de Calidad**: Demostrados con tácticas específicas
- **✅ Prototipo Completo**: Funcionando en semana 16
- **✅ Cumplimiento Académico**: Rúbricas 100% cumplidas
- **✅ Preparación para Inversión**: Prototipo demostrable para stakeholders

---

## 10. Resumen de Cumplimiento - Funcionalidades Mínimas Obligatorias

### ✅ COMPONENTE WEB - 5 Funcionalidades Obligatorias
1. **Registro de proveedores y carga de productos** - HU-WEB-001
2. **Registro de vendedores y creación de planes de venta** - HU-WEB-002
3. **Consulta de reportes e informes de los vendedores** - HU-WEB-003
4. **Consulta y localización de productos en bodegas** - HU-WEB-004
5. **Generación de rutas de entrega** - HU-WEB-005

### ✅ COMPONENTE MÓVIL - 9 Funcionalidades Obligatorias
**Fuerza de Ventas (5):**
1. **Consulta de clientes** - HU-MOV-001
2. **Consulta de ruta de visita** - HU-MOV-002
3. **Registro de la visita de un cliente** - HU-MOV-003
4. **Creación de un pedido en línea** - HU-MOV-004
5. **Procesamiento de video y generación de recomendación** - HU-MOV-005

**Clientes Institucionales (4):**
6. **Registro de cliente** - HU-MOV-006
7. **Creación de pedido** - HU-MOV-007
8. **Consulta de los estados de los pedidos** - HU-MOV-008
9. **Consulta de las entregas programadas** - HU-MOV-009

### ✅ ATRIBUTOS DE CALIDAD - 6 Obligatorios
1. **Seguridad** - HU-ATR-001
2. **Integración** - HU-ATR-002
3. **Confidencialidad** - HU-ATR-003
4. **Disponibilidad** - HU-ATR-004
5. **Escalabilidad** - HU-ATR-005
6. **Latencia** - HU-ATR-006

### ✅ APIS Y BACKEND - 2 Funcionalidades Obligatorias
1. **API de Gestión de Inventarios** - HU-API-001
2. **Sistema de Autenticación y Autorización** - HU-API-002

**TOTAL: 22 HISTORIAS DE USUARIO OBLIGATORIAS + 6 ATRIBUTOS DE CALIDAD = 28 ELEMENTOS MÍNIMOS**

---

*Documento controlado - Versión 2.0 - Proyecto MediSupply 2025*  
*ACTUALIZADO: 14 Agosto 2025 - JulioCesarForero*  
*ENFOQUE: 22 Funcionalidades Mínimas Obligatorias + 6 Atributos de Calidad*  
*ALINEADO CON: Acta de Constitución G4 + Entrega Semana 1*  
*PRIORIDAD: Cumplimiento 100% de compromisos del enunciado del proyecto*
