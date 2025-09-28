# HU-WEB-011: Consulta y Localización de Productos en Bodegas (OBLIGATORIA)

## Información General
- **ID**: HU-WEB-011
- **Título**: Consulta y Localización de Productos en Bodegas
- **Tipo**: OBLIGATORIA
- **Estimación**: 5 Story Points
- **Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)
- **Épica**: EP-001 (Gestión de Inventario y Logística)
- **Feature**: F01 (Localización de productos en bodegas)

## Historia de Usuario
**Como** Supervisor de Inventario  
**Quiero** buscar un producto y localizarlo en bodegas con detalle de ubicación y lotes
**Para** responder rápido a consultas de disponibilidad y ubicación para reabastecimiento y preparación de pedidos

## Criterios de Aceptación (Gherkin)
```gherkin
Feature: Consulta y Localización de Productos en Bodegas (MVP)
  Como Supervisor de Inventario
  Quiero buscar y localizar productos por bodega
  Para responder disponibilidad y ubicación con rapidez

  Background:
    Given que estoy autenticado con rol Supervisor de Inventario

  Scenario: Búsqueda por SKU con detalle de ubicación y lotes
    Given que estoy en la pantalla de "Localización de inventario"
    When busco un producto por su SKU
    Then veo el stock disponible por bodega
    And observo la ubicación (estante, nivel, posición)
    And veo los lotes con sus fechas de vencimiento
    And la respuesta llega en 1 segundo o menos

  Scenario: Filtrar por bodega específica
    Given que realicé una búsqueda por SKU
    When selecciono una bodega
    Then la lista muestra solo las ubicaciones y lotes de esa bodega
    And mantiene el tiempo de respuesta dentro de 1 segundo

  Scenario: Alerta de stock bajo (visual)
    Given que el stock del producto en una bodega está por debajo del umbral
    When visualizo el resultado
    Then veo una alerta visual de "stock bajo" en esa bodega
    And se sugiere reposición sin generar órdenes automáticas
```

## Alcance Funcional (MVP)

### Consultas soportadas
- **Búsqueda por SKU** (y opcionalmente código de barras si existe en el modelo)
- **Filtro por Bodega**: ver solo una bodega específica o todas

### Datos a mostrar (por coincidencia)
- **Bodega** (nombre/ID)
- **Ubicación física**: estante, nivel, posición
- **Stock disponible** (total y —si el modelo lo soporta— reservado)
- **Lotes**: loteId, cantidad, fecha de vencimiento
- **Condiciones de almacenamiento** (texto/bandera: p. ej., "requiere cadena de frío" si la categoría/producto lo indica)

### Alertas (MVP)
- **Stock bajo**: etiqueta/ícono en la fila cuando stock <= umbral_bajo de la bodega
- **Sin automatismos**: no se genera OC automática en MVP (sólo recomendación textual "Nivel bajo: considerar reposición")

### Fuera del MVP
- Mapa visual de bodegas y navegación por estantes
- Generar orden de compra automática
- Filtros avanzados (categorías múltiples, estados complejos de lote, etc.)

## Criterios de Aceptación — Frontend

1. **Búsqueda**: input para SKU (y opcionalmente código de barras)
2. **Filtros**: selector Bodega (Todas | una específica)
3. **Tabla de resultados** (paginada si hay >50 ubicaciones): Bodega, Estante, Nivel, Posición, Stock, Lote, Vencimiento, Alerta (si aplica)
4. **Estados de UI**: loading, empty ("Sin coincidencias"), error con reintento
5. **Rendimiento UX**: mostrar resultados en ≤ 1 s (p95) para búsqueda por SKU
6. **Accesibilidad**: navegación por teclado; aria-live para mensajes
7. **RBAC**: sólo perfiles autorizados (Supervisor de Inventario / Logística)

## Criterios de Aceptación — Backend (API y Reglas)

### Endpoints

#### Localización por SKU
**GET /api/inventario/localizacion?sku=...&bodegaId?=...&page=1&page_size=50**

**Respuesta 200 (ejemplo):**
```json
{
  "sku": "ABC-123",
  "resultados": [
    {
      "bodegaId": "BOD-01",
      "bodega": "Central Bogotá",
      "ubicacion": { "estante": "E-12", "nivel": "N-03", "posicion": "P-07" },
      "stock_disponible": 84,
      "alerta_stock_bajo": false,
      "lotes": [
        { "loteId": "L-9001", "cantidad": 24, "vencimiento": "2026-01-31" },
        { "loteId": "L-9002", "cantidad": 60, "vencimiento": "2026-05-30" }
      ],
      "condicion_almacenamiento": "Cadena de frío (2-8°C)"
    }
  ],
  "page": 1,
  "page_size": 50,
  "total": 1
}
```

#### Umbrales de stock (si se manejan por bodega/producto)
**GET /api/inventario/umbrales?sku=...&bodegaId=...** → `{ "umbral_bajo": 20 }`

*Si ya está embebido en la entidad de inventario, no se requiere endpoint aparte.*

### Reglas/SLA
- **SLA**:
  - Búsqueda por SKU: p95 ≤ 1 s
  - Con filtro por bodega y paginado: p95 ≤ 1 s (consultas indexadas)
- **Cálculos**:
  - `alerta_stock_bajo = stock_disponible <= umbral_bajo` (umbral configurable por bodega/producto o global)
- **Seguridad**: JWT + RBAC; rate limit defensivo (p. ej. 60 req/min)
- **Auditoría**: registrar consultas (usuario, SKU, bodega, timestamp)
- **Sin automatismos**: no se generan órdenes; sólo sugerencia textual

## Validación contra el Modelo de Datos (sin introducir cambios)

- **InventarioBodega**: bodegaId, sku, cantidad (y si existe reservado)
- **Lote**: loteId, sku, vencimiento, cantidad
- **UbicacionFisica**: bodegaId, estante, nivel, posicion
- **Producto/Categoría**: para derivar "requiere cadena de frío" u otra condición (campo booleano o descripción)

*El MVP lee estas entidades; no agrega tablas. Si ubicación está embebida en Inventario/Lote, se usa esa.*

## Validación contra el Flujo de Procesos

**Consulta → Resolución de SKU → Agregación por bodega → Join con ubicaciones físicas → Join con lotes → Derivación de alerta → Respuesta.**

*Caché de lectura (breve, opcional) para SKU muy consultados; cache-bust cuando cambien inventarios.*

## Flujo del Proceso

```mermaid
flowchart TD
  A[Supervisor autenticado] --> B[Abrir 'Localización de inventario']
  B --> C[Ingresar SKU y 'opcional' seleccionar bodega]
  C --> D[GET /api/inventario/localizacion?sku=&bodegaId=]
  D -->|<=1s| E[Renderizar tabla 'bodega, ubicación, stock, lotes, alerta']
  E --> F{Cambiar filtro bodega o paginar?}
  F -->|Sí| C
  F -->|No| G[Fin]
```

### Imagen Mockup
<img width="789" height="677" alt="Mockup_HU-WEB-011 Consulta y Localización de Productos en Bodegas" src="https://github.com/user-attachments/assets/1df23e9c-3c02-434e-bcd5-5ae9719dc99c" />


## Definition of Ready (DoR)
- [ ] Confirmar campos en Inventario/Lote/Ubicación que usará la consulta
- [ ] Definir umbral_bajo (global o por bodega/producto) y cómo se obtiene
- [ ] Contrato GET /api/inventario/localizacion acordado (params y payload)
- [ ] Diseño de UI aprobado (buscador, selector bodega, tabla con columnas mínimas)
- [ ] Índices en sku, bodegaId y claves de join para cumplir ≤ 1 s

## Definition of Done (DoD)
- [ ] Búsqueda por SKU con detalle de bodega + ubicación + lotes operativa
- [ ] Filtro por bodega funcionando
- [ ] Alerta visual de stock bajo sin automatismos
- [ ] p95 ≤ 1 s para búsqueda por SKU (dataset realista)
- [ ] RBAC y auditoría de consultas
- [ ] Tests: unit (cálculo alerta, joins), contract (API), E2E (flujo UI)

## Notas y Siguientes Pasos (fuera del MVP)

**Para futuras HU:**
- Mapa visual de bodegas y navegación por estantes → HU de visualización avanzada de inventario
- Generar orden de compra automática → HU de automatización de reabastecimiento
- Filtros avanzados (categorías múltiples, estados complejos de lote) → HU de consultas avanzadas de inventario

**Notas técnicas:**
- El mapa visual y la orden automática se tratarán en HUs posteriores, cuando el modelo/proceso de reaprovisionamiento y el layout de bodega estén operativos
- Si en el futuro se añaden reservas por lote y cadena de frío avanzada, la UI podrá resaltar lotes comprometidos y condiciones de forma más rica (sin romper este MVP)


---
**Revisión y detalle de la HU por:**
César Forero  
27/09/2025
