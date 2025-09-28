# HU-WEB-012: Generación de Rutas de Entrega (OBLIGATORIA)

## Información General
- **ID**: HU-WEB-012
- **Título**: Generación de Rutas de Entrega
- **Tipo**: OBLIGATORIA
- **Estimación**: 8 Story Points
- **Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)
- **Épica**: EP-001 (Gestión de Inventario y Logística)
- **Feature**: F02 (Generación de rutas de entrega)

## Historia de Usuario
**Como** Supervisor de Logística  
**Quiero** generar rutas óptimas y ajustarlas manualmente, con validación de restricciones
**Para** reducir costos/tiempos de transporte y asegurar cumplimiento de condiciones (capacidad, frío, ventanas)

## Criterios de Aceptación (Gherkin)
```gherkin
Feature: Generación de Rutas de Entrega (MVP)
  Como Supervisor de Logística
  Quiero generar y ajustar rutas con validaciones clave
  Para optimizar la distribución cumpliendo restricciones

  Background:
    Given que estoy autenticado con rol Supervisor de Logística
    And existen pedidos pendientes con ubicación, ventanas de tiempo y requerimientos de frío
    And existen vehículos con capacidad y atributo de cadena de frío

  Scenario: Generación automática dentro de límites del MVP
    When selecciono pedidos y vehículos
    And elijo objetivo de optimización (min_distancia o min_tiempo)
    And genero la ruta automáticamente
    Then el sistema entrega rutas con secuencia de paradas y ETA por parada en 3 segundos o menos
    And valida capacidad, cadena de frío y ventanas de tiempo
    And muestra las rutas en mapa y tabla

  Scenario: Ajuste manual con validación
    Given que existe una ruta generada
    When cambio el orden de dos paradas por drag and drop
    Then el sistema recalcula la ruta afectada en 1 segundo o menos
    And si hay violación de ventana de tiempo o capacidad, bloquea el cambio y muestra el motivo

  Scenario: Asignación por capacidad y frío
    When asigno pedidos a un vehículo sin cadena de frío
    Then los pedidos con requerimiento de frío se rechazan en esa ruta y se informa la restricción
```

## Alcance Funcional (MVP)

### Entradas mínimas
- **Pedidos seleccionados** (pendientes de entrega) con: ubicación (lat,lon), ventana_atención (desde-hasta), tiempo_servicio, requisitos_frío (sí/no), volumen/peso (unidad acordada)
- **Vehículos disponibles** con: capacidad_volumen/peso, cadena_frio (sí/no), inicio (depot lat,lon), máx_duración_ruta (opcional)
- **Parámetros**: objetivo min_distancia | min_tiempo (MVP: uno), considerar tráfico (si la fuente de tiempos está disponible)

### Salidas
- **Rutas** (una por vehículo) con: secuencia de paradas, ETA por parada, distancias/tiempos totales, uso de capacidad (%), avisos de conflicto (si los hay)
- **Mapa** (mínimo): polilínea por ruta + marcadores (no tracking en tiempo real)
- **Tablas**: lista de rutas y detalle por parada

### Validaciones (hard-block en generación y en ajuste manual)
- **Capacidad**: no exceder volumen/peso del vehículo
- **Cadena de frío**: pedidos con frío solo en vehículos con frío
- **Ventanas de tiempo**: respetar desde-hasta por cliente; recalcular ETA y prohibir secuencias inviables
- **Máx. duración de ruta** (si se define): no exceder

### Rendimiento (SLA del MVP)
- **Generación automática** (tamaño estándar): ≤ 3 s para ≤ 10 vehículos y ≤ 100 paradas totales
- **Re-cálculo por drag & drop**: ≤ 1 s para la ruta afectada
- Si se supera el tamaño estándar, retornar aviso "excede límite del MVP"; se podrá tratar como proceso asíncrono en una mejora posterior

### Fuera del MVP
- Tracking en tiempo real, mensajería a conductores, optimizaciones multi-depósito, ventanas de descanso conductor, costos complejos (peajes), optimizaciones estocásticas

## Criterios de Aceptación — Frontend

1. **Panel de selección**: lista de pedidos y vehículos con filtros básicos (p. ej., por zona)
2. **Vista de planificación**:
   - Mapa básico con polilínea por ruta (sin tracking)
   - Panel de rutas con tarjetas: vehículo, capacidad usada, distancia/tiempo totales, número de paradas
   - Detalle por ruta con tabla de paradas: cliente, ETA, ventana, tiempo servicio, advertencias
3. **Drag & drop** entre paradas de la misma ruta (y, opcional, mover entre rutas si no viola reglas)
4. **Estados UI**: loading, errores de validación legibles, toasts de éxito, indicador de recálculo
5. **Rendimiento UX**: cumplir los SLA (3 s generación, 1 s re-cálculo)
6. **RBAC**: módulo visible solo para Supervisor de Logística

## Criterios de Aceptación — Backend (API y Reglas)

### Endpoints propuestos

#### Generar rutas
**POST /api/logistica/rutas/generar**

**Body (ejemplo):**
```json
{
  "objetivo": "min_distancia",
  "vehiculos": [
    {"id": "V1", "cap_vol": 30, "cap_peso": 1200, "frio": true, "depot": {"lat": 4.65, "lon": -74.1}}
  ],
  "pedidos": [
    {"id": "P1001", "lat": 4.72, "lon": -74.05, "win_desde": "09:00", "win_hasta": "12:00", "svc_min": 10, "frio": true, "vol": 2, "peso": 8}
  ],
  "limites": {"duracion_max_min": 480}
}
```

**Respuesta 200 (ejemplo):**
```json
{
  "rutas": [
    {
      "vehiculoId": "V1",
      "orden": ["DEPOT","P1001","P1002","DEPOT"],
      "eta": {"P1001": "09:45", "P1002": "10:20"},
      "distancia_km": 62.3,
      "duracion_min": 135,
      "uso_capacidad": {"vol": 18, "peso": 720, "porcentaje": 60}
    }
  ],
  "warnings": []
}
```

#### Recalcular (ajuste manual)
**POST /api/logistica/rutas/recalcular**

Body: ruta afectada + nueva secuencia; Respuesta: misma estructura + validaciones.

### Reglas/SLA
- **SLA**: generación ≤ 3 s (tamaño estándar), re-cálculo ≤ 1 s
- **Validaciones hard**: si una propuesta viola capacidad/ventanas/frío, devolver 400 con detalle
- **Origen de tiempos/distancias**: matriz de costos (carretera) interna o servicio definido; si "tráfico" no está disponible, usar tiempos estáticos (señalar en UI)
- **Transaccionalidad**: la planificación es borrador; la publicación o despacho pertenece a otra HU
- **Seguridad**: JWT + RBAC; rate limiting; auditoría rutas.generadas y rutas.recalculadas

## Validación contra Modelo y Flujos

**Modelo**: usa entidades operativas existentes de Pedido, Vehículo y (si existe) Restricción/Parada para persistir el resultado (o mantenerlo en sesión/borrador si aún no hay tablas definitivas de "Ruta").

**Flujos**: planificación → validación → (opcional) guardar borrador; no incluye tracking ni entrega (eso está en HU móviles/logística).

## Flujo del Proceso

```mermaid
flowchart TD
  A[Supervisor de Logística] --> B[Selecciona pedidos y vehículos]
  B --> C[Define objetivo y límites]
  C --> D[POST /rutas/generar]
  D -->|<=3s| E[Ver rutas: mapa + tarjetas + tabla de paradas]
  E --> F{Drag & drop cambio de orden}
  F -->|Sí| G[POST /rutas/recalcular 'ruta afectada']
  G -->|<=1s| E
  F -->|No| H[Guardar borrador / Fin]
```

### Imagen Mockup
<img width="1059" height="453" alt="Mockup_HU-WEB-012_Generación de Rutas de Entrega" src="https://github.com/user-attachments/assets/6b16111c-18f6-4d93-b8c2-a871ed4d619a" />


## Definition of Ready (DoR)
- [ ] Algoritmo/servicio de optimización definido (VRP con ventanas de tiempo y capacidades; frío como restricción)
- [ ] Geocodificación / matriz de costos disponible (con o sin tráfico)
- [ ] Contratos de API acordados (/rutas/generar, /rutas/recalcular)
- [ ] Unidades/formatos definidos (volumen/peso, minutos, HH:MM)
- [ ] Diseño de UI aprobado (panel selección, mapa mínimo, tarjetas/tabla)

## Definition of Done (DoD)
- [ ] Generación y ajuste manual operativos con validaciones
- [ ] SLA cumplidos (≤ 3 s generación, ≤ 1 s re-cálculo)
- [ ] Mapa mínimo integrado (líneas y marcadores)
- [ ] RBAC y auditoría implementados
- [ ] Tests: unit (validadores restricciones), contract (API), E2E (planificar → ajustar)

## Notas y Siguientes Pasos (fuera del MVP)

**Para futuras HU:**
- Tracking en tiempo real → HU de seguimiento de entregas en tiempo real
- Mensajería a conductores → HU de comunicación con conductores
- Optimizaciones multi-depósito → HU de optimización avanzada de rutas
- Ventanas de descanso conductor → HU de gestión de horarios de conductores
- Costos complejos (peajes) → HU de cálculo de costos avanzado
- Optimizaciones estocásticas → HU de algoritmos avanzados de optimización


---
**Revisión y detalle de la HU por:**
César Forero  
27/09/2025
