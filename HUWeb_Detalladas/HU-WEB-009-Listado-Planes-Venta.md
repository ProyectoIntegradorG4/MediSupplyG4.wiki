# HU-WEB-009: Listado de Planes de Venta (OBLIGATORIA)

## Información General
- **ID**: HU-WEB-009
- **Título**: Listado de Planes de Venta
- **Tipo**: OBLIGATORIA
- **Estimación**: 3 Story Points
- **Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)
- **Épica**: EP-003 (Gestión de Ventas y Clientes)
- **Feature**: F01 (Registro y gestión de vendedores)

## Historia de Usuario
**Como** Administrador de Ventas  

**Quiero** ver, buscar y filtrar el listado paginado de planes de venta

**Para** consulta rápida para identificar y gestionar planes vigentes

## Criterios de Aceptación (Gherkin)
```gherkin
Feature: Listado de Planes de Venta (MVP)
  Como Administrador de Ventas
  Quiero ver y filtrar el listado paginado de planes de venta
  Para consultar rápidamente los planes creados

  Background:
    Given que estoy autenticado con rol Administrador de Ventas

  Scenario: Visualización paginada
    Given que existen planes de venta registrados
    When ingreso al módulo "Planes de Venta"
    Then veo una tabla paginada con 25 registros por página
    And cada fila muestra nombre, periodo (desde-hasta), estado, cantidad de territorios y cantidad de metas
    And la respuesta llega en 2 segundos o menos

  Scenario: Búsqueda por nombre y filtrado por período
    When escribo un nombre en el buscador
    And aplico un rango de fechas de período
    Then el listado muestra solo los planes cuyo nombre coincide y cuyo período intersecta el rango

  Scenario: Filtro por estado y territorio
    When selecciono un estado y un territorio
    Then la tabla muestra únicamente los planes que cumplen ambos filtros

  Scenario: Ordenamiento
    When ordeno por nombre o por fecha de inicio del periodo
    Then el listado se reordena según el criterio seleccionado
```

## Alcance Funcional (MVP)

### Columnas mínimas a mostrar
- **nombre**
- **periodo.desde · periodo.hasta**
- **estado** (activo | borrador | archivado) — en HU-008 sugerimos crear como activo, pero el listado debe soportar estados
- **territorios_count** (cantidad de territorios incluidos)
- **metas_count** (cantidad de metas del plan)
- **actualizado_en** (timestamp)

*Nota: No se muestran métricas/avance de cumplimiento en el MVP (eso corresponde a reportes/seguimiento).*

### Búsqueda y filtros (MVP)
- **Búsqueda (q)**: por nombre (contains, case-insensitive)
- **Filtros mínimos**:
  - Por período: periodo_from, periodo_to (intersección con el rango del plan)
  - Por estado: activo | borrador | archivado
  - Por territorio: territorioId (si el plan lo incluye)
  - *(Opcional, si el modelo ya lo permite sin costo)*: filtro por productoId (requiere JOIN a metas; mantenerlo si el rendimiento cumple SLA)

### Orden y paginación
- **Ordenar por**: nombre, periodo.desde, actualizado_en
- **Paginación**: 25 por página (máx 50 en MVP)

### Desempeño y seguridad
- **SLA**: p95 ≤ 2 s con filtros simples y paginación
- **RBAC**: acceso solo para Administrador de Ventas

## Criterios de Aceptación — Frontend

1. **Tabla con 25 por página**, controles Siguiente/Anterior
2. **Buscar**: input q (nombre); al aplicar, vuelve a página 1
3. **Filtros**: periodo_from, periodo_to, estado, territorioId
4. **Orden**: nombre, periodo.desde, actualizado_en
5. **Estados de UI**: loading, empty ("No se encontraron planes"), error con reintento
6. **Accesibilidad**: navegación por teclado; aria-live para mensajes
7. **Rendimiento UX**: datos en ≤ 2 s (p95)
8. **RBAC**: ocultar módulo a usuarios sin rol Administrador de Ventas

## Criterios de Aceptación — Backend (API y Reglas)

### Endpoint
**GET /api/planes-venta**

**Query params (MVP):**
q, periodo_from, periodo_to, estado, territorioId, sort (nombre|periodo_desde|actualizado_en), order (asc|desc), page (>=1), page_size (<=50, default 25)
*(Opcional) productoId si el rendimiento se mantiene (JOIN a metas).*

**Respuesta 200 (ejemplo):**
```json
{
  "page": 1,
  "page_size": 25,
  "total": 137,
  "items": [
    {
      "planId": "PLAN-8f1d2a2c-55b6-4c1e-9bd5-3f7e536ad01a",
      "nombre": "Plan Q1 2026 Zona Norte",
      "periodo": { "desde": "2026-01-01", "hasta": "2026-03-31" },
      "estado": "activo",
      "territorios_count": 2,
      "metas_count": 12,
      "actualizado_en": "2026-01-05T09:41:22Z"
    }
  ]
}
```

### Reglas/SLA
- **Búsqueda**: ILIKE en nombre
- **Filtrado por período**: incluir planes cuyo rango intersecte [periodo_from, periodo_to]
- **territorioId**: EXISTS sobre tabla de relación PlanVentaTerritorio
- *(Opcional) productoId*: EXISTS sobre PlanMeta (si se incluye)
- **Índices recomendados**: nombre, periodo.desde, estado, actualizado_en
- **p95 ≤ 2 s; p50 ≤ 500 ms** para consultas indexadas
- **RBAC**: JWT + verificación de rol
- **Auditoría mínima**: registrar consulta (usuario, filtros, fecha/hora)
- **Fuera del MVP**: exportar Excel/PDF

### Validación contra modelo y flujos
**Modelo**: utiliza entidades previstas por HU-008:
- **PlanVenta**(planId, nombre, desde, hasta, estado, actualizado_en)
- **PlanVentaTerritorio**(planId, territorioId)
- **PlanMeta**(planId, productoId, territorioId, vendedorId, ...) (solo para contar metas; y filtro por producto si se habilita)

*No se crean tablas nuevas ni se exigen cambios de esquema.*

**Flujos**: lectura con filtros y paginado; invalida caché cuando HU-008 crea/edita planes.

## Flujo del Proceso

```mermaid
flowchart TD
  A[Admin Ventas autenticado] --> B[Abrir módulo Planes de Venta]
  B --> C[Ingresar búsqueda/filtros/orden]
  C --> D[GET /api/planes-venta?page=1&page_size=25&filtros]
  D -->|<=2s| E[Renderizar tabla paginada]
  E --> F{Cambiar página/filtros/orden?}
  F -->|Sí| C
  F -->|No| G[Fin]
```

### Imagen Mockup


## Definition of Ready (DoR)
- [ ] Columnas confirmadas (nombre, período, estado, territorios_count, metas_count, actualizado_en)
- [ ] Índices definidos (nombre, periodo.desde, estado, actualizado_en)
- [ ] Contrato GET /api/planes-venta acordado (params/payload)
- [ ] Diseño de UI aprobado (tabla, buscador, filtros, orden, paginación)
- [ ] SLA de 2 s pactado para consultas paginadas

## Definition of Done (DoD)
- [ ] Listado paginado con búsqueda (nombre), filtros (período/estado/territorio) y orden (nombre/fecha)
- [ ] p95 ≤ 2 s con dataset realista
- [ ] RBAC aplicado; auditoría básica de consultas
- [ ] Estados de UI: loading/empty/error; pruebas E2E del flujo

## Notas y Siguientes Pasos (fuera del MVP)

**Para futuras HU:**
- Exportación Excel/PDF → tratar en HU futura de reportes
- Métricas de avance de cumplimiento → HU de seguimiento y reportes
- Filtros avanzados por producto (si no se incluye en MVP)
- Estados adicionales de planes (archivado, etc.)



---
**Revisión y detalle de la HU por:**
César Forero  
27/09/2025
