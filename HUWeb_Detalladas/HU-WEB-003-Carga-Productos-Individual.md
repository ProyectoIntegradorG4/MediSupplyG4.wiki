# HU-WEB-003: Carga de Productos Individual (OBLIGATORIA)

## Información General
- **ID**: HU-WEB-003
- **Título**: Carga de Productos Individual
- **Tipo**: OBLIGATORIA
- **Estimación**: 5 Story Points
- **Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)
- **Épica**: EP-002 (Gestión de Compras y Proveedores)
- **Feature**: F01 (Gestión y registro de productos médicos)

## Historia de Usuario
**Como** Administrador de Compras  
**Quiero** cargar un producto médico de forma individual
**Para** mantener un catálogo actualizado de productos disponibles para la venta

## Criterios de Aceptación (Gherkin)
```gherkin
Feature: Carga de Producto Individual
  Como Administrador de Compras
  Quiero cargar un producto médico de forma individual
  Para mantener el catálogo actualizado de productos disponibles para la venta

  Background:
    Given que estoy autenticado con el rol Administrador de Compras

  Scenario: Registro exitoso de producto
    Given que estoy en la pantalla "Nuevo Producto"
    When completo los campos obligatorios (nombre, descripcion, categoria, forma farmacéutica, registro sanitario si aplica, requiere prescripción)
    And cargo los datos técnicos (principio activo, concentración, laboratorio)
    And confirmo el registro
    Then el sistema guarda el producto en ≤ 2 segundos
    And me muestra el detalle del producto con un identificador (SKU visible) basado en el productId
    And el producto queda disponible en el listado de productos

  Scenario: Validaciones de obligatoriedad y formato
    Given que estoy completando el formulario
    When omito un campo obligatorio o ingreso un dato en formato inválido
    Then el sistema muestra mensajes de error específicos y no permite confirmar el registro

  Scenario: Categoría con cadena de frío
    Given que selecciono una categoría que requiere cadena de frío
    Then el sistema indica que el producto hereda esa condición desde la categoría
    And muestra una nota sobre manejo de inventario por lote y vencimiento (a nivel logístico)
```

## Alcance Funcional (MVP)

### Campos Obligatorios
- **Básicos**: nombre, descripcion, categoriaId, formaFarmaceutica, registroSanitario (si aplica al tipo), requierePrescripcion (boolean)
- **Técnicos**: principioActivo, concentracion, codigoBarras (si disponible)
- **Referencia**: laboratorio (texto, usado como fabricante/proveedor referencial en MVP; sin FK)
- **Condiciones de almacenamiento**: heredadas desde CategoriaProducto.requiereCadenaFrio

### Campos Opcionales
- subcategoria, codigoAtc (si aplica), notas internas

### Fuera del MVP
- Asignación automática a Proveedor (sin relación FK en modelo actual)
- SKU como campo propio en BD (usar productoId como base)
- Precios, impuestos, listas por país
- Imágenes y documentos técnicos (opcional, usar estructura existente)

## Criterios de Aceptación — Frontend

1. **Formulario dividido en secciones**: Básicos, Datos técnicos, Regulación
2. **Validaciones UI**:
   - Obligatorios: nombre, descripcion, categoriaId, formaFarmaceutica, requierePrescripcion, y registroSanitario si la categoría lo exige
   - codigoBarras si se ingresa: longitud y dígito de control (EAN/GTIN) básico
3. **Mensajería**: errores por campo, loading en submit, success toast
4. **Desempeño UX**: al guardar, feedback en ≤ 2 s p95
5. **SKU visible**: mostrar un identificador legible (e.g., PROD-<7chars de productId>) solo en UI, sin persistir campo nuevo

## Criterios de Aceptación — Backend (API y Reglas)

### Endpoint de creación
**POST /api/productos**

**Request:**
```json
{
  "nombre": "Vacuna XYZ 10ml",
  "descripcion": "Suspensión inyectable...",
  "categoriaId": "CAT-IMM-001",
  "subcategoria": "Vacunas pediátricas",
  "laboratorio": "BioPharma LATAM",
  "principioActivo": "Antígeno X",
  "concentracion": "10 ml",
  "formaFarmaceutica": "suspension_inyectable",
  "registroSanitario": "INVIMA 2025M-000123-R1",
  "requierePrescripcion": true,
  "codigoBarras": "7701234567896"
}
```

**Response 201:**
```json
{
  "productoId": "8c8e0d2e-1f8f-4b52-9a8f-6e9dcb7a2a44",
  "sku_visible": "PROD-8C8E0D2", 
  "nombre": "Vacuna XYZ 10ml",
  "categoriaId": "CAT-IMM-001",
  "requiereCadenaFrio": true,
  "registroSanitario": "INVIMA 2025M-000123-R1",
  "requierePrescripcion": true
}
```

### Reglas/SLA
- **Rendimiento**: p95 ≤ 2 s (validaciones + inserción)
- **Idempotencia**: opcional por X-Idempotency-Key (recomendado)
- **Validación regulatoria**: en MVP solo validación de formato y obligatoriedad del registroSanitario
- **RBAC**: sólo Administrador de Compras puede crear
- **Auditoría**: evento producto.creado (usuario, timestamp)
- **Sin cambios de modelo**: no agregamos sku ni FK a Proveedor

## Flujo del Proceso

```mermaid
flowchart TD
  A[Admin Compras autenticado] --> B[Abrir 'Nuevo Producto']
  B --> C[Completar formulario 'campos obligatorios  técnicos']
  C --> D{Validaciones UI/BE}
  D -->|Error| C1[Mostrar mensajes por campo]
  D -->|OK| E[POST /api/productos]
  E -->|201 ≤ 2s| F[Mostrar detalle con SKU visible 'alias de productId']
  F --> G[Producto incluido en Listado de Productos]
```

### Imagen Mockup
<img width="949" height="808" alt="Mockup_HU-WEB-003-Carga de Productos Individual" src="https://github.com/user-attachments/assets/75f001a4-d413-4c0e-8ed0-a4252e8b7ae0" />



## Definition of Ready (DoR)
- [ ] Campos obligatorios/formatos cerrados (según modelo actual de Producto y CategoriaProducto)
- [ ] Contrato de POST /api/productos acordado (payload/respuesta)
- [ ] Regla UI de SKU visible basada en productoId (sin BD)
- [ ] Mensajes de error y diseño de formulario aprobados
- [ ] RBAC definido (Admin Compras)

## Definition of Done (DoD)
- [ ] Registro individual implementado con validaciones y p95 ≤ 2 s
- [ ] Producto nuevo aparece en el listado inmediatamente tras crear
- [ ] Sin cambios de modelo: no se persistió sku, no se creó relación con Proveedor
- [ ] Auditoría básica del evento de creación
- [ ] Tests unitarios (validadores), de contrato (API) y E2E (flujo UI)

## Notas y Siguientes Pasos (fuera del MVP)

**Para futuras HU:**
- SKU formal (reglas de generación y persistencia) en HU separada o en carga masiva (HU-WEB-004)
- Relación Producto–Proveedor (si negocio la requiere) en una HU posterior con ajuste de modelo
- Validación regulatoria avanzada (autoridades por país) en HU de proveedores/productos enfocada a cumplimiento


---
**Revisión y detalle de la HU por:**
César Forero  
27/09/2025
