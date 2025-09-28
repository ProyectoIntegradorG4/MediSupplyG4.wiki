# HU-WEB-010: Consulta de Reportes e Informes de Vendedores (OBLIGATORIA)

## Información General
- **ID**: HU-WEB-010
- **Título**: Consulta de Reportes e Informes de Vendedores
- **Tipo**: OBLIGATORIA
- **Estimación**: 5 Story Points
- **Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)
- **Épica**: EP-003 (Gestión de Ventas y Clientes)
- **Feature**: F04 (Consulta de reportes e informes de ventas)

## Historia de Usuario
**Como** Supervisor de Ventas  
**Quiero** consultar reportes en pantalla por vendedor o región, en un periodo dado, con ranking y comparación vs metas
**Para** monitoreo operativo para decisiones rápidas, sin procesos pesados de exportación ni jobs

## Criterios de Aceptación (Gherkin)
```gherkin
Feature: Consulta de Reportes de Vendedores (MVP)
  Como Supervisor de Ventas
  Quiero consultar reportes en pantalla con filtros básicos
  Para monitorear desempeño y comparar contra metas

  Background:
    Given que estoy autenticado con rol Supervisor de Ventas

  Scenario: Reporte por vendedor en un periodo
    Given que estoy en la pantalla de reportes
    And selecciono un periodo (desde-hasta)
    And selecciono un vendedor
    When genero el reporte
    Then veo ventas (valor, unidades), # de pedidos y tendencia del periodo
    And veo el cumplimiento vs. meta del periodo para ese vendedor
    And la respuesta llega en 2 segundos o menos

  Scenario: Reporte consolidado por región con ranking
    Given que estoy en la pantalla de reportes
    And selecciono un periodo (desde-hasta)
    And selecciono una región/territorio
    When genero el reporte
    Then veo el resumen consolidado de la región
    And veo el ranking de vendedores por ventas en el periodo
    And veo el % de cumplimiento agregado vs. meta de la región
    And la respuesta llega en 2 segundos o menos

  Scenario: Aplicar filtros adicionales sin exportar
    Given que ya generé un reporte
    When cambio el filtro de producto (si está habilitado)
    Then los datos se recalculan respetando el SLA de 2 segundos
```

## Alcance Funcional (MVP)

### KPIs mínimos (en pantalla)
- **Ventas (valor)**: suma de ventas del periodo
- **Ventas (unidades)**: pedidos o ítems vendidos (según disponibilidad del modelo; MVP usa pedidos facturados/confirmados)
- **# Pedidos**: cantidad de pedidos en el periodo (estado final distinto de cancelado)
- **Cumplimiento vs. meta**: % = ventas (unidades o valor) / meta definida en HU-008, por producto+territorio+vendedor agregada al nivel consultado
- **Ranking por vendedor** (en la selección de región/periodo)
- **Tendencia** (pequeño sparklines/serie por semana o mes dentro del periodo)

*Nota: si el modelo sólo soporta metas en unidades, el MVP compara unidades. Si existen metas por valor, mostrar ambas (siempre que no impacte el SLA).*

### Filtros y vista
- **Filtros obligatorios**: periodo_from, periodo_to
- **Filtros opcionales**: vendedorId, region/territorioId, productoId (este último sólo si no degrada el SLA)
- **Vistas**:
  - Por vendedor (detalle de un vendedor dentro del periodo)
  - Consolidado por región (lista/ranking de vendedores en la región)

### Rendimiento y seguridad
- **SLA**: tiempo de respuesta p95 ≤ 2 s por consulta
- **RBAC**: acceso para Supervisor de Ventas (y Gerente de Cuenta si está definido)

### Fuera del MVP
- Exportar PDF/Excel
- Programar envíos automáticos
- Drill-down hasta pedido/cliente (se puede abrir el detalle desde otros módulos, pero no es parte del reporte)
- Filtros masivos avanzados (múltiples regiones simultáneas, multi-periodo comparativo, etc.)

## Criterios de Aceptación — Frontend

1. **UI**: panel de filtros (periodo, vendedor o región, producto opcional) + panel KPI + tabla de ranking + gráfico de tendencia (línea simple semanal/mensual)
2. **Estados de UI**: loading, empty (no hay datos), error con reintento
3. **Interacción**: al cambiar filtros, refrescar consulta y reiniciar estados
4. **Accesibilidad**: navegación por teclado; aria-live en mensajes
5. **Rendimiento UX**: respuesta visible ≤ 2 s (p95)

## Criterios de Aceptación — Backend (API y Reglas)

### Endpoints

#### KPI por vendedor
**GET /api/reportes/vendedores/kpi?vendedorId&desde&hasta[&productoId][&territorioId]**

**Respuesta (ejemplo):**
```json
{
  "periodo": {"desde": "2026-01-01", "hasta": "2026-03-31"},
  "vendedor": {"id": "VEN-001", "nombre": "Laura González"},
  "ventas_valor": 15000000,
  "ventas_unidades": 820,
  "pedidos": 96,
  "cumplimiento_unidades": 0.94,
  "cumplimiento_valor": null,
  "tendencia": [
    {"fecha": "2026-01-31", "valor": 4200000, "unidades": 220},
    {"fecha": "2026-02-29", "valor": 5200000, "unidades": 300},
    {"fecha": "2026-03-31", "valor": 5600000, "unidades": 300}
  ]
}
```

#### Consolidado y ranking por región
**GET /api/reportes/vendedores/region?territorioId&desde&hasta[&productoId]**

**Respuesta (ejemplo):**
```json
{
  "periodo": {"desde": "2026-01-01", "hasta": "2026-03-31"},
  "territorio": {"id": "TERR-NORTE-BOG", "nombre": "Bogotá Norte"},
  "resumen": {
    "ventas_valor": 42000000,
    "ventas_unidades": 2300,
    "pedidos": 265,
    "cumplimiento_unidades": 0.88,
    "cumplimiento_valor": null
  },
  "ranking": [
    {"vendedorId": "VEN-001", "nombre": "Laura González", "ventas_valor": 15000000, "ventas_unidades": 820, "cumplimiento_unidades": 0.94},
    {"vendedorId": "VEN-002", "nombre": "Carlos Ruiz", "ventas_valor": 14000000, "ventas_unidades": 780, "cumplimiento_unidades": 0.90}
  ]
}
```

### Reglas/SLA
- **Cálculo de cumplimiento vs. meta**:
  - Unidades: sumar ventas/unidades del periodo y dividir por la suma de metas (HU-008) aplicables al nivel de consulta (vendedor o región)
  - Valor: si existen metas por valor, análogo; si no, null
- **Agregaciones**: se recomienda vista materializada o índices en tablas de pedidos y metas para cumplir ≤ 2 s
- **Integridad**: contar sólo pedidos válidos (excluir cancelados)
- **Seguridad**: JWT + RBAC (Supervisor de Ventas / Gerente)
- **Auditoría**: registrar consulta de reportes (usuario, filtros, fecha/hora)
- **Sin exportar ni programar envíos** en este MVP

## Modelo de Datos — Uso (sin cambios)

- **Pedidos/Ventas**: fuente de ventas_valor, ventas_unidades, pedidos
- **PlanVenta / PlanMeta (HU-008)**: fuente de metas por productoId/territorioId/vendedorId
- **Territorio / Vendedor**: para filtros y ranking

*No se crean nuevas tablas; se leen y agregan datos existentes.*

## Flujo del Proceso

```mermaid
flowchart TD
  A[Supervisor autenticado] --> B[Abrir módulo Reportes]
  B --> C[Seleccionar periodo y 'vendedor o región']
  C --> D[GET KPIs / Ranking]
  D -->|<=2s| E[Renderizar KPIs, tabla ranking y tendencia]
  E --> F{Cambiar filtros?}
  F -->|Sí| C
  F -->|No| G[Fin]
```

### Imagen Mockup
<img width="725" height="870" alt="Mockup_HU-WEB-010_Consulta de Reportes e Informes de Vendedores" src="https://github.com/user-attachments/assets/eae48055-f95e-484b-8bb3-71f1e8172d72" />


## Definition of Ready (DoR)
- [ ] KPIs definidos (ventas valor/unidades, # pedidos, cumplimiento vs meta, ranking, tendencia)
- [ ] Catálogos disponibles: vendedores, territorios, (opcional) productos
- [ ] Contratos API acordados (/reportes/vendedores/kpi, /reportes/vendedores/region)
- [ ] Estrategia de agregación/índices para cumplir ≤ 2 s
- [ ] Diseño de UI aprobado (filtros + KPIs + ranking + tendencia)

## Definition of Done (DoD)
- [ ] Reportes por vendedor y por región operativos en pantalla
- [ ] Cumplimiento vs. meta calculado (unidades y/o valor según datos)
- [ ] p95 ≤ 2 s por consulta en dataset realista
- [ ] RBAC y auditoría de consultas implementados
- [ ] Tests unit (agregaciones), contract (API) y E2E (flujo UI y cambio de filtros)

## Notas y Siguientes Pasos (fuera del MVP)

**Para futuras HU:**
- Exportación PDF/Excel → tratar en HU futura de reportes avanzados
- Programación de envíos automáticos → HU de automatización de reportes
- Drill-down hasta pedido/cliente → HU de detalle de transacciones
- Filtros masivos avanzados → HU de reportes avanzados con múltiples criterios


---
**Revisión y detalle de la HU por:**
César Forero  
27/09/2025
