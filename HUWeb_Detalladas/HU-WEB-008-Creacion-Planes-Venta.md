# HU-WEB-008: Creación de Planes de Venta (OBLIGATORIA)

## Información General
- **ID**: HU-WEB-008
- **Título**: Creación de Planes de Venta
- **Tipo**: OBLIGATORIA
- **Estimación**: 5 Story Points
- **Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)
- **Épica**: EP-003 (Gestión de Ventas y Clientes)
- **Feature**: F01 (Registro y gestión de vendedores)

## Historia de Usuario
**Como** Administrador de Ventas  
**Quiero** crear un plan de ventas con metas por producto y territorio, asignadas a vendedores, dentro de un período de vigencia
**Para** establecer objetivos comerciales claros para su seguimiento posterior

## Criterios de Aceptación (Gherkin)
```gherkin
Feature: Creación de Planes de Venta (MVP)
  Como Administrador de Ventas
  Quiero crear planes de venta con metas por producto y territorio asignadas a vendedores
  Para establecer objetivos de ventas dentro de un período de vigencia

  Background:
    Given que estoy autenticado con el rol Administrador de Ventas

  Scenario: Creación de un plan con metas válidas
    Given que estoy en la pantalla "Nuevo Plan de Venta"
    When ingreso nombre del plan, fechas de vigencia válidas y selecciono los territorios
    And agrego metas con producto, territorio, vendedor y objetivo (cantidad y/o valor)
    And confirmo la creación
    Then el sistema crea el plan en estado "activo" en ≤ 2 segundos
    And las metas quedan asociadas al plan sin duplicados por producto-territorio-vendedor
    And el plan aparece disponible en el Listado de Planes de Venta

  Scenario: Validaciones de datos y formato
    When dejo campos obligatorios vacíos, defino fechas inválidas o agrego metas sin producto/territorio/vendedor
    Then el sistema muestra errores por campo y no permite crear el plan

  Scenario: Prevención de metas duplicadas dentro del plan
    Given que agregué una meta con el mismo producto, territorio y vendedor
    When intento guardar otra meta con esa misma combinación
    Then el sistema lo impide y muestra un mensaje de duplicidad
```

## Alcance Funcional (MVP)

### Datos mínimos del Plan de Venta
- **nombre** (obligatorio, único por período para evitar confusión)
- **periodo.desde** (fecha, obligatorio)
- **periodo.hasta** (fecha, obligatorio; hasta >= desde)
- **ambitoTerritorial** (lista de territorios involucrados; al menos uno)
- **estado** (valores: borrador | activo — en MVP se crea como activo por simplicidad)

### Metas dentro del Plan
Cada meta pertenece al plan y define:
- **productoId** (obligatorio)
- **territorioId** (obligatorio)
- **vendedorId** (obligatorio)
- **objetivo_cantidad** (entero ≥ 0; al menos uno de los objetivos debe existir)
- **objetivo_valor** (decimal ≥ 0, opcional)
- **(Opcional) nota** (texto breve)

**Regla de unicidad (MVP)**: dentro del mismo plan, no se permiten metas duplicadas con la misma combinación (productoId, territorioId, vendedorId).

### Fuera del MVP
- Notificaciones a vendedores ("se notifica…") → mover a HU futura
- "Seguimiento automático" (KPIs/alertas) → se aborda en HU de reportes/listados de planes y métricas
- Aprobaciones/Workflows multi-nivel
- Metas por valor con múltiples monedas (si aún no existe configuración de precios/país)

## Criterios de Aceptación — Frontend

1. **Formulario (wizard de 2 pasos recomendado)**:
   - Datos del plan: nombre, fechas (desde/hasta), territorios (multi-select)
   - Metas: grilla para añadir filas con producto, territorio, vendedor, objetivo_cantidad, objetivo_valor (opcional)

2. **Validaciones UI**:
   - Obligatorios: nombre, desde, hasta, al menos 1 territorio y 1 meta
   - hasta >= desde
   - En metas: producto, territorio, vendedor y al menos un objetivo (cantidad o valor)
   - Bloquear duplicados en la grilla antes de enviar

3. **UX**: estados loading, error por campo, success toast + redirección a detalle o listado
4. **Rendimiento UX**: confirmación visible en ≤ 2 s (p95)
5. **RBAC**: solo Administrador de Ventas accede

## Criterios de Aceptación — Backend (API y Reglas)

### Crear plan con metas (orquestado)
**POST /api/planes-venta**

**Request:**
```json
{
  "nombre": "Plan Q1 2026 Zona Norte",
  "periodo": { "desde": "2026-01-01", "hasta": "2026-03-31" },
  "territorios": ["TERR-NORTE-BOG", "TERR-SABANA"],
  "metas": [
    {
      "productoId": "PROD-123",
      "territorioId": "TERR-NORTE-BOG",
      "vendedorId": "VEN-001",
      "objetivo_cantidad": 500
    },
    {
      "productoId": "PROD-456",
      "territorioId": "TERR-SABANA",
      "vendedorId": "VEN-002",
      "objetivo_valor": 15000000
    }
  ]
}
```

**Response 201:**
```json
{
  "planId": "PLAN-8f1d2a2c-55b6-4c1e-9bd5-3f7e536ad01a",
  "estado": "activo",
  "metas_creadas": 2
}
```

### Reglas/SLA
- **Validaciones hard**: campos obligatorios, fechas válidas, existencia de productoId, territorioId, vendedorId
- **Duplicados**: rechazar peticiones que contengan metas repetidas por (productoId, territorioId, vendedorId) dentro del mismo payload
- **Transaccionalidad**: crear plan + metas en una transacción (todo o nada)
- **Tiempo**: p95 ≤ 2 s (validación + inserción)
- **Seguridad**: JWT + RBAC (Admin Ventas); sanitizar entradas; rate limit
- **Auditoría**: plan_venta.creado con usuario, timestamp, ip, cantidad de metas

### Modelo esperado (ya previsto en el dominio)
- **PlanVenta**(planId, nombre, desde, hasta, estado)
- **PlanVentaTerritorio**(planId, territorioId)
- **PlanMeta**(metaId, planId, productoId, territorioId, vendedorId, objetivo_cantidad, objetivo_valor)

## Flujo del Proceso

```mermaid
flowchart TD
  A[Admin Ventas autenticado] --> B[Abrir 'Nuevo Plan de Venta']
  B --> C[Completar datos del plan 'nombre, fechas, territorios']
  C --> D[Agregar metas 'producto, territorio, vendedor, objetivos']
  D --> E{Validaciones UI}
  E -- Error --> D
  E -- OK --> F[POST /api/planes-venta]
  F -->|201 ≤ 2s| G[Crear Plan + Metas 'transacción']
  G --> H[Registrar auditoría]
  H --> I[Mostrar éxito y redirigir a Listado/Detalle]
```

### Imagen Mockup


## Definition of Ready (DoR)
- [ ] Campos del plan y metas cerrados
- [ ] Catálogos disponibles en UI: productos, territorios, vendedores (para selects)
- [ ] Contrato POST /api/planes-venta acordado (payload/respuesta y errores)
- [ ] Validaciones de duplicidad definidas (en UI y BE)
- [ ] Diseño de UI aprobado (wizard 2 pasos o formulario dividido)

## Definition of Done (DoD)
- [ ] Creación de plan y metas operativa y consistente (transacción)
- [ ] Validaciones activas (obligatorios, fechas, existencia de IDs, duplicidad)
- [ ] p95 ≤ 2 s en creación normal
- [ ] Plan visible en Listado de Planes (HU-WEB-009)
- [ ] Auditoría del evento de creación
- [ ] Tests: unit (reglas/duplicidad), contract (API), E2E (flujo UI)

## Notas y Siguientes Pasos (fuera del MVP)

**Para futuras HU:**
- Notificaciones a vendedores y seguimiento automático (KPIs/alertas) → tratar en HU futuras (reportes, tareas de seguimiento)
- Reglas de coherencia avanzadas (p. ej., evitar superposición de metas para el mismo vendedor/producto/territorio en períodos solapados entre planes distintos) → se puede introducir en una iteración posterior cuando el negocio lo solicite
- Versionado de planes y estados adicionales (archivado, borrador) → evolución futura si hace falta control de cambios



---
**Revisión y detalle de la HU por:**
César Forero  
27/09/2025
