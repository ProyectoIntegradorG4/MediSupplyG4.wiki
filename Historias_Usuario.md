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

### HU-MOV-001: Ingreso App Movil
**Como** Usuario de la aplicación Movil  
**Quiero** poder loguearme a la aplicación   
**Para**  tener acceso inmediato a información a la que tengo acceso

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Consulta de Clientes Móvil
  Como Usuario de la aplicación Movil 
  Quiero poder loguearme a la aplicación 
  Para  tener acceso inmediato a información a la que tengo acceso

  Scenario: Inicio de sesión exitoso en la aplicación móvil
    Given que soy un usuario registrado en el sistema
    And tengo credenciales válidas (usuario y contraseña)
    When ingreso mis credenciales en la aplicación móvil
    And confirmo el inicio de sesión
    Then el sistema valida mis credenciales
    And me muestra la pantalla principal con las opciones correspondientes a mi rol

```

**Definition of Ready (DoR)**:
- [ ] Campos de login definidos (usuario, contraseña).
- [ ] Políticas de autenticación y seguridad documentadas
- [ ] Reglas de bloqueo por intentos fallidos especificadas.
- [ ] API de autenticación móvil disponible y probada.
- [ ] Diseño de la pantalla de login aprobado para Android/iOS.
- [ ] Mensajes de error y confirmación definidos.

**Definition of Done (DoD)**:
- [ ] Inicio de sesión implementado en la app móvil (Android e iOS).
- [ ] Validación de credenciales activa contra el sistema central.
- [ ] Autenticación habilitada según políticas de seguridad.
- [ ] Bloqueo de cuenta por intentos fallidos funcionando.
- [ ]  Mensajes de error claros mostrados en la app móvil.
- [ ] Registro de auditoría generado (usuario, fecha, dispositivo, IP, resultado del intento).
- [ ] Tiempo de respuesta del login en móvil ≤ 2 segundos.

**Estimación**: 5 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**: EP-001 (Gestión de Fuerza Comercial en Campo)  
**Feature**: F01 (Consulta de clientes)

---
### HU-MOV-002: Consulta de Clientes (OBLIGATORIA)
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

### HU-MOV-003: Consulta de Ruta de Visita (OBLIGATORIA)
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

### HU-MOV-004: Registro de Visita a Cliente (OBLIGATORIA)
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

### HU-MOV-005: Creación de Pedidos en Línea (OBLIGATORIA)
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

### HU-MOV-006: Cargar Evidencia Foto/Video y Redactar Comentario (OBLIGATORIA)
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

### HU-MOV-007: Registro de Cliente (OBLIGATORIA)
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
    And recibo confirmación desde la app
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

### HU-MOV-008: Creación de Pedido (OBLIGATORIA)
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

### HU-MOV-009: Consulta de Estados de Pedidos (OBLIGATORIA)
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

### HU-MOV-010: Consulta de Entregas Programadas (OBLIGATORIA)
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
  Then el sistema muestra la lista de productos con sus datos principales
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
### HU-WEB-007: Listar Vendedores
**Como** Administrador de Ventas  
**Quiero** ver un listado de los vendedores 
**Para** poder consultar o buscar un un vendedor del listado. 

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Registro de Vendedores y Planes de Venta
  Como Administrador de Ventas
  Quiero ver un listado de los vendedores 
  Para poder consultar o buscar un un vendedor del listado.

  Scenario: Consulta del listado de vendedores
  Given que soy Administrador de Ventas autenticado
  And existen vendedores registrados en el sistema
  When ingreso al módulo "Vendedores"
  And solicito ver el listado
  Then el sistema muestra la lista de vendedores con sus datos principales
  And puedo buscar un vendedor por nombre, documento o correo
  And puedo filtrar por zona asignada o estado
  And puedo exportar el listado a Excel o PDF

 Scenario: Asignación de territorio
    Given que estoy registrando un vendedor
    When selecciono territorio de asignación
    And visualizo la distribución geográfica
    Then se valida que no haya conflictos
    And se asigna el territorio correctamente
    And se actualiza el mapa de cobertura
```

**Definition of Ready (DoR)**:
- [ ] Campos a mostrar definidos
- [ ] Reglas de búsqueda y filtrado especificadas
- [ ] Diseño de la vista de listado aprobado
- [ ] API de consulta de vendedores disponible con soporte para filtros
- [ ] Criterios de exportación (Excel/PDF) documentados.
- [ ] Objetivo de rendimiento definido para la consulta

**Definition of Done (DoD)**:
- [ ] Listado de vendedores visible en la aplicación con los campos definidos.
- [ ] Funcionalidad de búsqueda y filtrado operativa.
- [ ] Exportación de resultados a Excel y PDF implementada.
- [ ] Manejo de estados: vacío, cargando y error con mensajes claros.
- [ ] Consulta del listado responde en ≤3 segundos.

**Estimación**: 3 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**: EP-003 (Gestión de Ventas y Clientes)  
**Feature**: F01 (Registro y gestión de vendedores)

---
### HU-WEB-008: Creación de Planes de Venta (OBLIGATORIA)
**Como** Administrador de Ventas  
**Quiero** crear planes de venta
**Para** establecer metas de ventas

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Registro de Vendedores y Planes de Venta
  Como Administrador de Ventas
  Quiero crear planes de venta
  Para establecer metas de ventas

  Scenario: Creación de plan de venta
    Given que estoy creando un plan de venta
    When defino metas por producto y zona
    And asigno objetivos a vendedores específicos
    And establezco período de vigencia
    Then el plan se crea exitosamente
    And se notifica a los vendedores asignados
    And se activa el seguimiento automático
 
```

**Definition of Ready (DoR)**:
- [ ] Campos requeridos definidos
- [ ] Reglas de negocio documentadas
- [ ] Validaciones de datos especificadas
- [ ] Diseño de la interfaz de creación de planes aprobado.
- [ ] API para registrar planes de venta disponible.
- [ ] Mensajes de error y confirmación definidos.

**Definition of Done (DoD)**:
- [ ] Creación de planes de venta funcionando en la aplicación web.
- [ ] Validaciones activas en todos los campos obligatorios.
- [ ] Manejo de errores implementado
- [ ] Plan de ventas guardado correctamente en la base de datos.
- [ ] Plan disponible para consulta en el listado de planes de ventas.

**Estimación**: 5 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**: EP-003 (Gestión de Ventas y Clientes)  
**Feature**: F01 (Registro y gestión de vendedores)

---

### HU-WEB-009: Listado de Planes de Venta (OBLIGATORIA)
**Como** Administrador de Ventas  
**Quiero** un listado de planes de venta
**Para** poder consultar o buscar los planes de venta creados

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Registro de Vendedores y Planes de Venta
  Como Administrador de Ventas
  Quiero un listado de planes de venta
  Para poder consultar o buscar los planes de venta creados

Scenario: Consulta del listado de planes de venta
  Given que soy Administrador de Ventas autenticado
  And existen planes de venta registrados en el sistema
  When ingreso al módulo "Planes de Venta"
  And solicito ver el listado
  Then el sistema muestra la lista de planes con sus datos principales 
  And puedo buscar un plan por nombre o periodo
  And puedo filtrar por producto, región o estado
  And puedo exportar el listado a Excel o PDF

```

**Definition of Ready (DoR)**:
- [ ] Campos a mostrar definidos
- [ ] Reglas de búsqueda y filtrado especificadas
- [ ] Diseño de la vista de listado aprobado
- [ ] API de consulta de planes de venta disponible con soporte para filtros
- [ ] Criterios de exportación (Excel/PDF) documentados.
- [ ] Objetivo de rendimiento definido para la consulta

**Definition of Done (DoD)**:
- [ ] Listado de planes de venta visible en la aplicación con los campos definidos.
- [ ] Funcionalidad de búsqueda y filtrado operativa.
- [ ] Exportación de resultados a Excel y PDF implementada.
- [ ] Manejo de estados: vacío, cargando y error con mensajes claros.
- [ ] Consulta del listado responde en ≤3 segundos.

**Estimación**: 3 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**: EP-003 (Gestión de Ventas y Clientes)  
**Feature**: F01 (Registro y gestión de vendedores)

---
### HU-WEB-010: Consulta de Reportes e Informes de Vendedores (OBLIGATORIA)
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

**Estimación**: 5 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**: EP-003 (Gestión de Ventas y Clientes)  
**Feature**: F04 (Consulta de reportes e informes de ventas)

---

### HU-WEB-011: Consulta y Localización de Productos en Bodegas (OBLIGATORIA)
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

**Estimación**: 5 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**: EP-001 (Gestión de Inventario y Logística)  
**Feature**: F01 (Localización de productos en bodegas)

---

### HU-WEB-012: Generación de Rutas de Entrega (OBLIGATORIA)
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

**Estimación**: 8 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**: EP-001 (Gestión de Inventario y Logística)  
**Feature**: F02 (Generación de rutas de entrega)

---

### HU-WEB-013: Login de Usuario a la aplicación WEB (OBLIGATORIA)
**Como** Usuario de la aplicación web  
**Quiero** poder loguearme a la aplicación  
**Para** tener acceso inmediato a información a la que tengo acceso

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Usuario de la aplicación web
  Como Supervisor de Logística
  Quiero poder loguearme a la aplicación 
  Para tener acceso inmediato a información a la que tengo acceso

 Scenario: Inicio de sesión exitoso
  Given que soy un usuario registrado en el sistema
  And tengo credenciales válidas (usuario y contraseña)
  When ingreso mis credenciales en el formulario de login
  And confirmo el inicio de sesión
  Then el sistema valida mis credenciales
  And me muestra la pantalla principal con las opciones correspondientes

```

**Definition of Ready (DoR)**:
- [ ] Campos de login definidos (usuario, contraseña)
- [ ] Reglas de validación de credenciales especificadas.
- [ ] Política de autenticación definida.
- [ ] lujos de error documentados (credenciales inválidas, usuario bloqueado, error de servidor).
- [ ] Diseño del formulario de login aprobado.
- [ ] API de autenticación disponible.
- [ ] Mensajes de error y confirmación definidos.

**Definition of Done (DoD)**:
- [ ] Login implementado con validación de credenciales.
- [ ] Autenticación activa según políticas de seguridad.
- [ ] Acceso al sistema restringido por rol (solo ve las opciones permitidas).
- [ ] Mensajes de error claros mostrados al usuario
- [ ] Tiempo de respuesta del login ≤ 2 segundos.

**Estimación**: 5 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**:  
**Feature**: 

---

### HU-WEB-014: Sistema de Autenticación
**Como** Administrador del Sistema  
**Quiero** un sistema autenticación 
**Para** controlar el acceso seguro a las funcionalidades del sistema

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Administrador del Sistema 
  Como Supervisor de Logística
  Quiero un sistema autenticación 
  Para controlar el acceso seguro a las funcionalidades del sistema

 Scenario: Acceso mediante autenticación segura
  Given que soy un usuario registrado en el sistema
  When intento acceder a la aplicación web
  Then el sistema solicita mis credenciales (usuario y contraseña)
  And valida los datos contra el sistema de autenticación
  And si las credenciales son correctas, me permite el acceso según mi rol
  And si las credenciales son incorrectas, rechaza el acceso y muestra un mensaje de error

```

**Definition of Ready (DoR)**:
- [ ] Campos de autenticación definidos (usuario, contraseña).
- [ ] Política de seguridad documentada (mínimo de caracteres, complejidad de contraseña, caducidad).
- [ ] Reglas de bloqueo por intentos fallidos especificadas.
- [ ] Esquema de roles y permisos documentado.
- [ ] Definición de integración con autenticación
- [ ] Diseño de la interfaz de login aprobado.
- [ ] API de autenticación disponible y documentada.

**Definition of Done (DoD)**:
- [ ] Sistema de autenticación implementado y funcional.
- [ ] Validación de credenciales y roles operativa.
- [ ] Autenticación activa para usuarios configurados.
- [ ] Bloqueo de cuentas por intentos fallidos funcionando.
- [ ] Auditoría registrada de todos los intentos de acceso (usuario, fecha, hora, IP, resultado).
- [ ] Alertas automáticas generadas ante accesos sospechosos.
- [ ] Tiempo de respuesta de autenticación ≤ 2 segundos.

**Estimación**:  5 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**:  
**Feature**: 

---

### HU-WEB-015: Sistema de Autorización
**Como** Administrador del sistema 
**Quiero** un sistema de autorización 
**Para**  controlar el acceso seguro a las funcionalidades del sistema

**Criterios de Aceptación (Gherkin)**:
```gherkin
Feature: Sistema de Autorización
  Como Administrador del sistema 
  Quiero un sistema de autorización 
  Para  controlar el acceso seguro a las funcionalidades del sistema

Scenario: Acceso autorizado según rol de usuario
  Given que soy un usuario autenticado en el sistema
  And tengo asignado el rol "Administrador de Compras"
  When intento acceder al módulo de "Proveedores"
  Then el sistema valida mis permisos
  And me permite acceder al módulo
  And muestra únicamente las funcionalidades habilitadas para mi rol

```

**Definition of Ready (DoR)**:
- [ ] Roles y permisos definidos y documentados
- [ ] Matriz de control de acceso aprobada
- [ ] API de autorización diseñada y documentada.
- [ ] Flujos de error especificados (acceso denegado, mensaje de restricción).
- [ ] Interfaz de administración de roles aprobada (para asignar/quitar permisos).
- [ ] Políticas de permisos definidas (si aplica).

**Definition of Done (DoD)**:
- [ ] Sistema de autorización implementado con control por roles y permisos.
- [ ] Acceso a módulos restringido correctamente según la matriz de roles.
- [ ] Cambios en roles/permisos aplicados en tiempo real o en el siguiente inicio de sesión.
- [ ] Alertas automáticas activas ante intentos reiterados de acceso no autorizado.

**Estimación**: 5 Story Points  
**Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)  
**Épica**:  
**Feature**: 

---


## 5. Backlog Priorizado - Funcionalidades Mínimas Obligatorias

# Tabla Final de Historias de Usuario - Proyecto MediSupply

| ID                | Nombre                  | Descripción              | PHU | #Horas | Prioridad |Requisito Calidad |
|-------------------|-------------------------|--------------------------|-----|----------------------|-----------|------------------|
| HU-MOV-001   | Ingreso App Movil       | **Como** Usuario de la aplicacion Movil<br> **Quiero** poder loguearme a la aplicación <br> **Para** tener acceso inmediato a información a la que tengo acceso | 5 | 15 | Alta |**Requisito 3**: Soporte para hasta 100 usuarios concurrentes <br> **Requisito 9**: Control de acceso y autenticación|
| HU-MOV-002   | Consulta de Clientes (OBLIGATORIA)| **Como** Gerente de Cuenta<br> **Quiero** consultar un listado de los clientes asignados a mi territorio <br> **Para** tener acceso inmediato a información de contacto y datos de clientes durante visitas | 5 | 15 | Media |**Requisito 3**: Soporte para hasta 100 usuarios concurrentes <br>**Requisito 2:** Disponibilidad del 99.95% durante horarios comerciales|
| HU-MOV-003   | Consulta de Ruta de Visita (OBLIGATORIA)| **Como** Como Gerente de Cuenta <br> **Quiero** consultar, dada una fecha, la ruta de visitas sugerida que debo hacer <br> **Para** optimizar mi tiempo y cumplir con el plan de visitas establecido | 8 | 24 | Baja |**Requisito 2:** Disponibilidad del 99.95% durante horarios comerciales <br> **Requisito 1:** Tiempo de respuesta < 3 segundos para operaciones críticas <br> **Requisito 3**: Soporte para hasta 100 usuarios concurrentes|
| HU-MOV-004   |Registro de Visita a Cliente (OBLIGATORIA)| **Como** Gerente de Cuenta <br> **Quiero** registrar una visita a un cliente<br> **Para** mantener un historial completo de interacciones y seguimiento comercial | 3 | 9 | Media |**Requisito 2:** Disponibilidad del 99.95% durante horarios comerciales <br> **Requisito 3**: Soporte para hasta 100 usuarios concurrentes|
| HU-MOV-005   |Creación de Pedidos en Línea (OBLIGATORIA)| **Como** Gerente de Cuenta <br>**Quiero** crear un pedido en línea con consulta de inventario en tiempo real<br>**Para** agilizar el proceso de ventas y responder inmediatamente a la demanda del cliente | 5 | 15 | Media |**equisito 1:** Tiempo de respuesta < 3 segundos para operaciones críticas <br> **Requisito 2:** Disponibilidad del 99.95% durante horarios comerciales.<br> **Requisito 8:** Procesamiento de 100 pedidos por minuto|
| HU-MOV-006   |Cargar Evidencia Foto/Video y Redactar Comentario (OBLIGATORIA)| **Como** Gerente de Cuenta <br>**Quiero** cargar una Foto/Video como evidencia del correcto uso del equipo, brindando un comentario de recomendación. <br>**Para** mejorar la calidad de las visitas y proporcionar valor agregado al cliente| 8 | 24 | Baja |**Requisito 2:** Disponibilidad del 99.95% durante horarios comerciales <br> **Requisito 3**: Soporte para hasta 100 usuarios concurrentes|
| HU-MOV-007   |Registro de Cliente (OBLIGATORIA)| **Como** Cliente Institucional <br>**Quiero** registrarme en la aplicación móvil <br>**Para** acceder a los servicios de autogestión y realizar pedidos| 8 | 24 | Alta |**Requisito 2:** Disponibilidad del 99.95% durante horarios comerciales <br> **Requisito 3**: Soporte para hasta 100 usuarios concurrentes<br> **Requisito 6:** Registro y carga inicial de datos en menos de 1 segundo|
| HU-MOV-008   |Creación de Pedido (OBLIGATORIA)| **Como** Cliente Institucional <br>**Quiero** crear un nuevo pedido basado en el inventario disponible actualmente <br>**Para** solicitar productos médicos de manera autónoma y eficiente| 5 | 15| Media|**equisito 1:** Tiempo de respuesta < 3 segundos para operaciones críticas<br> **Requisito 2:** Disponibilidad del 99.95% durante horarios comerciales <br> **Requisito 3**: Soporte para hasta 100 usuarios concurrentes<br> **Requisito 6:** Registro y carga inicial de datos en menos de 1 segundo. <br> **Requisito 8:** Procesamiento de 100 pedidos por minuto|
| HU-MOV-009   |Consulta de Estados de Pedidos (OBLIGATORIA)| **Como** Cliente Institucional <br>**Quiero** consultar el estado de los pedidos que he creado<br>**Para** hacer seguimiento del progreso de mis solicitudes|  3| 9| Baja|**Requisito 2:** Disponibilidad del 99.95% durante horarios comerciales <br> **Requisito 3**: Soporte para hasta 100 usuarios concurrentes.<br> **Requisito 7:** Respuesta a consultas de estado en menos de 1 segundo|
| HU-MOV-010   |Consulta de Entregas Programadas (OBLIGATORIA)| **Como** Cliente Institucional <br>**Quiero** consultar el estado actual y el histórico de las entregas que solicité<br>**Para** planificar la recepción de productos y coordinar con mi equipo|  3| 9| |**Requisito 2:** Disponibilidad del 99.95% durante horarios comerciales <br> **Requisito 3**: Soporte para hasta 100 usuarios concurrentes|
| HU-WEB-001  |Registro de Proveedores (OBLIGATORIA)| **Como** Administrador de Compras <br>**Quiero**  registrar proveedores<br>**Para** garantizar un portafolio actualizado para los procesos de adquisición| 5 | 15| Media|**Requisito 2:** Disponibilidad del 99.95% durante horarios comerciales <br> **Requisito 3**: Soporte para hasta 100 usuarios concurrentes<br> **Requisito 6:** Registro y carga inicial de datos en menos de 1 segundo|
| HU-WEB-002  |Listado de Proveedores| **Como** Administrador de Compras <br>**Quiero**  poder ver el listado de proveedores creados<br>**Para** consultar o buscar los proveedores creados| 3 | 9| Baja|**Requisito 2:** Disponibilidad del 99.95% durante horarios comerciales <br> **Requisito 3**: Soporte para hasta 100 usuarios concurrentes|
| HU-WEB-003  |Carga de Productos Individual (OBLIGATORIA) | **Como** Administrador de Compras <br>**Quiero** cargar productos médicos de manera individual<br>**Para** mantener un catálogo actualizado de productos disponibles para la venta| 5 |15 | Alta|**Requisito 2:** Disponibilidad del 99.95% durante horarios comerciales <br> **Requisito 3**: Soporte para hasta 100 usuarios concurrentes|
| HU-WEB-004  |Carga de Productos Masiva (OBLIGATORIA)| **Como** Administrador de Compras <br>**Quiero**  cargar productos médicos de manera masiva<br>**Para** mantener un catálogo actualizado de productos disponibles para la venta| 8 | 24| Alta|**Requisito 2:** Disponibilidad del 99.95% durante horarios comerciales <br> **Requisito 3**: Soporte para hasta 100 usuarios concurrentes|
| HU-WEB-005  |Lista de Productos| **Como** Administrador de Compras <br>**Quiero** consultar un listado de los productos <br>**Para**  tener acceso inmediato de los productos disponibles para la venta| 3 | 9| Baja|**Requisito 2:** Disponibilidad del 99.95% durante horarios comerciales <br> **Requisito 3**: Soporte para hasta 100 usuarios concurrentes|
| HU-WEB-006  |Registro de Vendedores (OBLIGATORIA)| **Como** Administrador de Ventas <br>**Quiero** registrar vendedores individualmente<br>**Para** gestionar la fuerza comercial | 3 | 9|Alta |**Requisito 2:** Disponibilidad del 99.95% durante horarios comerciales <br> **Requisito 3**: Soporte para hasta 100 usuarios concurrentes.<br> **Requisito 6:** Registro y carga inicial de datos en menos de 1 segundo|
| HU-WEB-007  |Listar Vendedores| **Como** Administrador de Ventas <br>**Quiero** ver un listado de los vendedores<br>**Para** poder consultar o buscar un un vendedor del listado. | 3 | 9| Baja|**Requisito 2:** Disponibilidad del 99.95% durante horarios comerciales. <br> **Requisito 3**: Soporte para hasta 100 usuarios concurrentes|
| HU-WEB-008  |Creación de Planes de Venta (OBLIGATORIA)| **Como** Administrador de Ventas <br>**Quiero** crear planes de venta <br>**Para** establecer metas de ventas| 5 | 15| Baja|**Requisito 2:** Disponibilidad del 99.95% durante horarios comerciales <br> **Requisito 3**: Soporte para hasta 100 usuarios concurrentes|
| HU-WEB-009  |Listado de Planes de Venta (OBLIGATORIA)| **Como** Administrador de Ventas <br>**Quiero** un listado de planes de venta<br>**Para** poder consultar o buscar los planes de venta creados| 3 | 9| Baja|**Requisito 2:** Disponibilidad del 99.95% durante horarios comerciales <br> **Requisito 3**: Soporte para hasta 100 usuarios concurrentes|
| HU-WEB-010  |Consulta de Reportes e Informes de Vendedores (OBLIGATORIA)| **Como** Supervisor de Ventas <br>**Quiero** consultar reportes e informes de los vendedores <br>**Para** monitorear el desempeño comercial y tomar decisiones informadas| 5 | 15| Baja|**Requisito 2:** Disponibilidad del 99.95% durante horarios comerciales <br> **Requisito 3**: Soporte para hasta 100 usuarios concurrentes|
| HU-WEB-011  |Consulta y Localización de Productos en Bodegas (OBLIGATORIA)| **Como** Supervisor de Inventario <br>**Quiero** consultar y localizar productos en las diferentes bodegas<br>**Para** optimizar la gestión de inventarios y responder consultas de disponibilidad|  5| 15| Alta|**Requisito 2:** Disponibilidad del 99.95% durante horarios comerciales <br> **Requisito 3**: Soporte para hasta 100 usuarios concurrentes. <br> **Requisito 5:** Localización de productos en bodega menor o igual a 1 segundo|
| HU-WEB-012  |Generación de Rutas de Entrega (OBLIGATORIA)| **Como** Supervisor de Logística <br>**Quiero** generar rutas óptimas de entrega para los vehículos <br>**Para** optimizar la distribución y reducir costos de transporte| 8 | 24| Media|**Requisito 1:** Tiempo de respuesta < 3 segundos para operaciones críticas <br>**Requisito 2:** Disponibilidad del 99.95% durante horarios comerciales <br> **Requisito 3**: Soporte para hasta 100 usuarios concurrentes|
| HU-WEB-013  |Login de Usuario a la aplicación WEB| **Como** Usuario de la aplicación web <br>**Quiero** poder loguearme a la aplicación <br>**Para** tener acceso inmediato a información a la que tengo acceso| 5 | 15| Alta|**Requisito 2:** Disponibilidad del 99.95% durante horarios comerciales <br> **Requisito 3**: Soporte para hasta 100 usuarios concurrentes|
| HU-WEB-014  |Sistema de Autenticación| **Como** Administrador del Sistema <br>**Quiero** un sistema autenticación<br>**Para** controlar el acceso seguro a las funcionalidades del sistema| 5 | 15| Alta|**Requisito 2:** Disponibilidad del 99.95% durante horarios comerciales <br> **Requisito 3**: Soporte para hasta 100 usuarios concurrentes|
| HU-WEB-015  |Sistema de Autorización| **Como** Administrador del Sistema <br>**Quiero** un sistema de autorización<br>**Para** controlar el acceso seguro a las funcionalidades del sistema| 5 | 15| Alta|**Requisito 2:** Disponibilidad del 99.95% durante horarios comerciales <br> **Requisito 3**: Soporte para hasta 100 usuarios concurrentes|
---

# Totales Finales
- **Total Historias**: 25  
- **Total Story Points**: ≈ 124 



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
| **Funcionalidades Comprometidas** | **22/25 historias obligatorias** | **Semanal** | **PMs** |
| **Progreso hacia Semana 16** | **100% prototipo demostrable** | **Semanal** | **Sponsor** |
| **Atributos de Calidad** | **6/6 atributos implementados** | **Continua** | **Tech Lead** |
| **Riesgos Críticos** | **0 riesgos bloqueantes** | **Diario** | **PMs** |
| **Burndown 16 Semanas** | **Cumplimiento cronograma fijo** | **Semanal** | **PMs** |

### Métricas de Calidad y Rendimiento
| Métrica | Objetivo | Frecuencia | Responsable |
|---|---|---|---|
| **Velocity del Equipo** | **16 PHU/semana** | **Semanal** | **Scrum Master** |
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

### ✅ COMPONENTE WEB - 9 Funcionalidades Obligatorias
1. **Registro de Proveedores** - HU-WEB-001
2. **Carga de Productos Individual** - HU-WEB-003
3. **Carga de Productos Masiva** - HU-WEB-004
4. **Registro de Vendedores ** - HU-WEB-006
5. **Creación de Planes de Venta** - HU-WEB-008
6. **Listado de Planes de Venta** - HU-WEB-009
7. **Consulta de Reportes e Informes de Vendedores** - HU-WEB-010
8. **Consulta y Localización de Productos en Bodegas ** - HU-WEB-011
9. **Generación de Rutas de Entrega ** - HU-WEB-012

### ✅ COMPONENTE MÓVIL - 9 Funcionalidades Obligatorias
**Fuerza de Ventas (5):**
1. **Consulta de clientes** - HU-MOV-002
2. **Consulta de ruta de visita** - HU-MOV-003
3. **Registro de Visita a Cliente ** - HU-MOV-004
4. **Creación de Pedidos en Línea ** - HU-MOV-005
5. **Cargar Evidencia Foto/Video y Redactar Comentario ** - HU-MOV-006

**Clientes Institucionales (4):**
6. **Registro de cliente** - HU-MOV-007
7. **Creación de pedido** - HU-MOV-008
8. **Consulta de los estados de los pedidos** - HU-MOV-009
9. **Consulta de las entregas programadas** - HU-MOV-010


**TOTAL: 18 HISTORIAS DE USUARIO OBLIGATORIAS - Total PHU: 95  Comprometidos obligatorios + 17 PHU adicional comprometidos**<BR>
**TOTAL PHU COMPROMETIDOS SEGUN CAPACIDAD EQUIPO :112**

---

*Documento controlado - Versión 2.1 - Proyecto MediSupply 2025*  
*ACTUALIZADO: 24 Agosto 2025 - Luz Stella Ochoa*  
*ENFOQUE: 18 Funcionalidades Mínimas Obligatorias*  
*ALINEADO CON: Acta de Constitución G4 + Entrega Semana 1*  
*PRIORIDAD: Cumplimiento 100% de compromisos del enunciado del proyecto*
