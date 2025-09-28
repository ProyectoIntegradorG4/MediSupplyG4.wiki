# HU-WEB-002: Listado de Proveedores (OBLIGATORIA)

## Información General
- **ID**: HU-WEB-002
- **Título**: Listado de Proveedores
- **Tipo**: OBLIGATORIA
- **Estimación**: 3 Story Points
- **Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)
- **Épica**: EP-002 (Gestión de Compras y Proveedores)
- **Feature**: F01 (Gestión y registro de productos médicos)

## Historia de Usuario
**Como** Administrador de Compras  
**Quiero** ver, buscar y filtrar lista paginada de proveedores
**Para** consultar o buscar los proveedores creados

## Criterios de Aceptación (Gherkin)
```gherkin
Feature: Listado de Proveedores
  Como Administrador de Compras
  Quiero ver y filtrar el listado paginado de proveedores
  Para consultar o buscar los proveedores creados

  Background:
    Given que estoy autenticado con rol Administrador de Compras

  Scenario: Visualización paginada
    Given que existen proveedores registrados
    When ingreso al módulo de proveedores
    Then veo una tabla paginada con 25 registros por página
    And cada fila muestra Nombre, NIT, País, Estado del proveedor y Estado de certificación
    And la respuesta llega en 2 segundos o menos

  Scenario: Búsqueda por nombre o NIT
    When escribo un término en el buscador
    Then se listan los proveedores cuyo Nombre o NIT coinciden con el término

  Scenario: Filtro por país y estado de certificación
    When selecciono un País y un Estado de certificación
    Then la tabla muestra únicamente los proveedores que cumplen ambos filtros

  Scenario: Ordenamiento básico
    When ordeno el listado por nombre o NIT
    Then la tabla refleja el nuevo orden en la misma página
```

## Alcance Funcional (MVP)

### Columnas mínimas
- **Nombre** (razón social)
- **NIT**
- **País**
- **Estado del proveedor** (activo | inactivo | suspendido)
- **Estado de certificación** (derivado en API): vigente | expirada | no_registrada

### Estado de certificación (calculado en API)
Se calcula a partir de los adjuntos/metadatos de certificados (sin crear campos nuevos):
- **vigente**: existe al menos un certificado con vencimiento >= hoy
- **expirada**: existen certificados, pero ninguno vigente
- **no_registrada**: no hay certificados

### Búsqueda y filtros (MVP)
- **Búsqueda**: término único (q) sobre Nombre y NIT
- **Filtros mínimos (obligatorios)**:
  - pais
  - estado_certificacion (vigente | expirada | no_registrada)

### Orden y paginación
- **Ordenar por**: razon_social o nit
- **Paginación**: 25 por página (máx 50 en MVP)

### Desempeño y seguridad
- **SLA**: respuesta del listado p95 ≤ 2 s con filtros básicos y paginación
- **RBAC**: acceso solo para Administrador de Compras

## Criterios de Aceptación — Frontend

1. **Tabla con paginación**: 25 por página; controles Siguiente/Anterior
2. **Buscar**: input único que aplica a Nombre/NIT; al enviar, vuelve a página 1
3. **Filtros**: pais, estado_certificacion
4. **Orden**: razon_social o nit
5. **Estados de UI**: loading, empty ("No se encontraron proveedores"), error con reintento
6. **Accesibilidad**: navegación por teclado; aria-live para mensajes
7. **Rendimiento UX**: datos en ≤ 2 s (p95)
8. **RBAC**: ocultar módulo a usuarios sin rol Administrador de Compras

## Criterios de Aceptación — Backend (API y Reglas)

### Endpoint
**GET /api/proveedores**

**Query params (MVP):**
- q, pais, estado_certificacion (vigente|expirada|no_registrada)
- sort (razon_social|nit), order (asc|desc)
- page (>=1), page_size (<=50, default 25)

**Response 200:**
```json
{
  "page": 1,
  "page_size": 25,
  "total": 2487,
  "items": [
    {
      "proveedor_id": "uuid",
      "razon_social": "ACME Labs",
      "nit": "900123456",
      "pais": "colombia",
      "estado_proveedor": "activo",
      "estado_certificacion": "vigente"
    }
  ]
}
```

### Reglas/SLA
- **Derivar estado_certificacion** en la respuesta (no persistir):
  - vigente si COUNT(cert) > 0 con vencimiento >= hoy
  - expirada si COUNT(cert) > 0 y ninguna vigente
  - no_registrada si COUNT(cert) = 0
- **Índices**: nit, razon_social, pais para cumplir p95 ≤ 2 s
- **RBAC**: JWT + verificación de rol
- **Rate limiting**: defensivo (ej. 60 req/min) y auditoría mínima (quién/filtros/cuándo)

## Flujo del Proceso

```mermaid
flowchart TD
  A[Admin Compras autenticado] --> B[Abrir módulo Proveedores]
  B --> C[Ingresar búsqueda y filtros mínimos]
  C --> D[GET /api/proveedores?page=1&page_size=25&filtros]
  D -->|<=2s| E[Renderizar tabla paginada]
  E --> F{Cambiar página/filtros/orden?}
  F -->|Sí| C
  F -->|No| G[Fin]
```

## Imagen Mockup
<img width="985" height="871" alt="Mockup_HU-WEB-002-Listado-Proveedores" src="https://github.com/user-attachments/assets/9f7f85c3-283d-4489-835a-59d559031ad8" />


## Definition of Ready (DoR)
- [ ] Campos de UI confirmados: Nombre, NIT, País, Estado proveedor, Estado certificación (calculado)
- [ ] Regla de derivación de estado_certificacion acordada (sin tocar modelo)
- [ ] Índices definidos (nit, razon_social, pais)
- [ ] Contrato GET /api/proveedores acordado (params/payload)
- [ ] Diseño de UI aprobado (tabla, buscador, filtros, orden, paginación)

## Definition of Done (DoD)
- [ ] Listado paginado operativo con búsqueda y filtros mínimos
- [ ] p95 ≤ 2 s con dataset realista (25 por página)
- [ ] estado_certificacion calculado en API (sin cambios de BD)
- [ ] RBAC aplicado y auditoría básica de consultas
- [ ] Estados de UI: loading/empty/error + pruebas E2E

## Notas y Límites

**Fuera del MVP:**
- Exportar Excel/PDF
- Filtro por "tipo de producto"
- Filtros avanzados (autoridad sanitaria, fechas)

**Compatibilidad:**
- Cuando HU-WEB-001 cree/actualice proveedores/certificados, se debe invalidar para reflejar el estado de certificación.

---
**Revisión y detalle de la HU por:**
César Forero  
27/09/2025
