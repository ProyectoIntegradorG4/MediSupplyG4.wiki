# HU-WEB-005: Lista de Productos (OBLIGATORIA)

## Información General
- **ID**: HU-WEB-005
- **Título**: Lista de Productos
- **Tipo**: OBLIGATORIA
- **Estimación**: 3 Story Points
- **Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)
- **Épica**: EP-002 (Gestión de Compras y Proveedores)
- **Feature**: F01 (Gestión y registro de productos médicos)

## Historia de Usuario
**Como** Administrador de Compras  
**Quiero** consultar el listado paginado con búsqueda y filtros básicos
**Para** tener acceso inmediato de los productos 
disponibles para la venta

## Criterios de Aceptación (Gherkin)
```gherkin
Feature: Lista de Productos
  Como Administrador de Compras
  Quiero consultar el listado paginado de productos
  Para tener acceso inmediato al catálogo de los productos activos disponibles para la venta

  Background:
    Given que estoy autenticado con rol Administrador de Compras

  Scenario: Visualización paginada con columnas mínimas
    Given que existen productos registrados en el catálogo
    When ingreso al módulo "Productos"
    Then veo una tabla paginada con 25 registros por página
    And cada fila muestra nombre, categoría, forma farmacéutica, requiere prescripción, registro sanitario (si aplica), estado y fecha de actualización
    And la respuesta llega en 2 segundos o menos

  Scenario: Búsqueda por nombre o código de barras
    When escribo un término en el buscador
    Then se listan los productos cuyo nombre o código de barras coinciden con el término

  Scenario: Filtro por categoría y estado del producto
    When selecciono una categoría y un estado (activo/inactivo)
    Then la tabla muestra únicamente los productos que cumplen ambos filtros

  Scenario: Ordenamiento
    When ordeno por nombre o por fecha de actualización
    Then el listado se reordena respetando el criterio seleccionado
```

## Alcance Funcional (MVP)

### Columnas mínimas
- **nombre**
- **categoria** (nombre legible)
- **formaFarmaceutica**
- **requierePrescripcion** (sí/no)
- **registroSanitario** (si aplica)
- **estado_producto** (activo | inactivo)
- **actualizado_en** (timestamp)
- **(Opcional UI) SKU visible**: alias derivado de productoId (ej. PROD-8C8E0D2) sin persistir

### Búsqueda y filtros (MVP)
- **Búsqueda (q)**: por nombre (contains, case-insensitive) y por codigoBarras (si existe)
- **Filtros mínimos**:
  - categoriaId
  - estado_producto (activo | inactivo)

### Fuera del MVP
- País, rango de precio, stock/inventario u otros filtros avanzados

### Orden y paginación
- **Ordenar por**: nombre, actualizado_en
- **Paginación**: 25 por página (máx 50 en MVP)

### Desempeño y seguridad
- **SLA**: p95 ≤ 2 s con filtros simples y paginación
- **RBAC**: solo Administrador de Compras accede al módulo/listado

## Criterios de Aceptación — Frontend

1. **Tabla con paginación**: 25 por página; controles Siguiente/Anterior
2. **Buscar**: input único (q); al aplicar, vuelve a página 1
3. **Filtros**: categoriaId, estado_producto
4. **Orden**: nombre, actualizado_en
5. **SKU visible (opcional UI)**: render como alias de productoId (sin tocar BD)
6. **Estados de UI**: loading, empty ("No se encontraron productos"), error con reintento
7. **Accesibilidad**: navegación por teclado; aria-live para mensajes
8. **Rendimiento UX**: datos en ≤ 2 s (p95)
9. **RBAC**: ocultar módulo a usuarios sin rol Administrador de Compras

## Criterios de Aceptación — Backend (API y Reglas)

### Endpoint
**GET /api/productos**

**Query params (MVP):**
- q, categoriaId, estado_producto
- sort (nombre|actualizado_en), order (asc|desc)
- page (>=1), page_size (<=50, default 25)

**Response 200:**
```json
{
  "page": 1,
  "page_size": 25,
  "total": 982,
  "items": [
    {
      "productoId": "8c8e0d2e-1f8f-4b52-9a8f-6e9dcb7a2a44",
      "nombre": "Vacuna XYZ 10ml",
      "categoria": "Inmunológicos",
      "formaFarmaceutica": "suspension_inyectable",
      "requierePrescripcion": true,
      "registroSanitario": "INVIMA 2025M-000123-R1",
      "estado_producto": "activo",
      "actualizado_en": "2025-01-11T14:22:03Z"
    }
  ]
}
```

### Reglas/SLA
- **Índices mínimos**: nombre, categoriaId, estado_producto, actualizado_en
- **Búsqueda**: ILIKE/CONTAINS en nombre, exacta/startswith en codigoBarras (si existe)
- **Rendimiento**: p95 ≤ 2 s; p50 ≤ 500 ms en consultas indexadas
- **RBAC**: JWT + verificación de rol
- **Auditoría**: registrar consulta (usuario, filtros, fecha/hora)
- **Fuera del MVP**: exportar Excel/PDF

## Validación contra Modelo y Flujos

- **Modelo**: usa Producto y Categoria existentes; no depende de SKU persistido, precios ni país
- **Flujos**: lectura simple con filtros y paginado; al crear/editar producto (HU-003/004) se invalida caché del listado

## Flujo del Proceso

```mermaid
flowchart TD
  A[Admin Compras autenticado] --> B[Abrir módulo Productos]
  B --> C[Ingresar búsqueda/filtros/orden]
  C --> D[GET /api/productos?page=1&page_size=25&filtros]
  D -->|<=2s| E[Renderizar tabla paginada]
  E --> F{Cambiar página/filtros/orden?}
  F -->|Sí| C
  F -->|No| G[Fin]
```

### Imagen Mockup
<img width="984" height="677" alt="Mockup_HU-WEB-005_Lista de Productos" src="https://github.com/user-attachments/assets/d3a91b67-dbea-4446-a8eb-8f000be331de" />


## Definition of Ready (DoR)
- [ ] Columnas confirmadas (sin SKU persistente ni precios/país)
- [ ] Índices definidos (nombre, categoriaId, estado_producto, actualizado_en)
- [ ] Contrato GET /api/productos acordado (params/payload)
- [ ] Diseño de UI aprobado (tabla, buscador, filtros, orden, paginación)
- [ ] SLA de 2 s pactado para consultas paginadas

## Definition of Done (DoD)
- [ ] Listado paginado con búsqueda, filtros (categoría/estado) y orden (nombre/fecha)
- [ ] p95 ≤ 2 s con dataset realista
- [ ] RBAC aplicado; auditoría básica de consultas
- [ ] Estados de UI: loading/empty/error
- [ ] Tests: unit (queries/validaciones), contract (API), E2E (flujo UI)

---

**Revisión y detalle de la HU por:**
César Forero  
27/09/2025
