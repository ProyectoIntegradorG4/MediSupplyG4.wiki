# HU-WEB-007: Listar Vendedores (OBLIGATORIA)

## Información General
- **ID**: HU-WEB-007
- **Título**: Listar Vendedores
- **Tipo**: OBLIGATORIA
- **Estimación**: 3 Story Points
- **Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)
- **Épica**: EP-003 (Gestión de Ventas y Clientes)
- **Feature**: F01 (Registro y gestión de vendedores)

## Historia de Usuario
**Como** Administrador de Ventas  
**Quiero** ver, buscar y filtrar listado paginado de vendedores
**Para** poder consultar o buscar un un vendedor del 
listado.

## Criterios de Aceptación (Gherkin)
```gherkin
Feature: Listado de Vendedores (MVP)
  Como Administrador de Ventas
  Quiero ver, buscar y filtrar listado paginado de vendedores
  Para poder consultar o buscar un un vendedor del 
listado.

  Background:
    Given que estoy autenticado con rol Administrador de Ventas

  Scenario: Visualización paginada
    Given que existen vendedores registrados
    When ingreso al módulo "Vendedores"
    Then veo una tabla paginada con 25 registros por página
    And cada fila muestra nombres, apellidos, tipo y número de documento, email, país, territorio y estado
    And la respuesta llega en 2 segundos o menos

  Scenario: Búsqueda por nombre, documento o correo
    When escribo un término en el buscador
    Then se listan los vendedores cuyo nombre, documento o correo coinciden con el término

  Scenario: Filtro por territorio y estado
    When selecciono un territorio y un estado
    Then la tabla muestra únicamente los vendedores que cumplen ambos filtros

  Scenario: Ordenamiento
    When ordeno por apellidos o por fecha de actualización
    Then el listado se reordena respetando el criterio seleccionado
```

## Alcance Funcional (MVP)

### Columnas mínimas
- **nombres**
- **apellidos**
- **tipoDocumento · numeroDocumento**
- **email**
- **pais**
- **territorio** (nombre legible)
- **estado** (activo | inactivo)
- **actualizado_en** (timestamp)

*Coherente con HU-WEB-006 (registro): usa los mismos atributos ya definidos.*

### Búsqueda y filtros (MVP)
- **Búsqueda (q)**: por nombres apellidos, numeroDocumento y email
- **Filtros mínimos**:
  - territorioId
  - estado (activo | inactivo)
  - (Opcional) pais si el modelo lo trae en Vendedor

### Orden y paginación
- **Ordenar por**: apellidos, nombres, actualizado_en
- **Paginación**: 25 por página (máx 50 en MVP)

### Rendimiento y seguridad
- **SLA**: p95 ≤ 2 s con filtros simples y paginación
- **RBAC**: acceso solo para Administrador de Ventas

## Criterios de Aceptación — Frontend

1. **Tabla con paginación**: 25 por página; controles Siguiente/Anterior
2. **Buscar**: input único (q); aplica a nombre completo, documento y correo; al buscar, vuelve a página 1
3. **Filtros**: territorioId, estado (y pais si está en el modelo)
4. **Orden**: apellidos, nombres, actualizado_en
5. **Estados de UI**: loading, empty ("No se encontraron vendedores"), error con reintento
6. **Accesibilidad**: navegación por teclado; aria-live para mensajes
7. **Rendimiento UX**: datos en ≤ 2 s (p95)
8. **RBAC**: ocultar el módulo a usuarios sin rol Administrador de Ventas

## Criterios de Aceptación — Backend (API y Reglas)

### Endpoint
**GET /api/vendedores**

**Query params (MVP):**
- q, territorioId, estado, pais (opcional)
- sort (apellidos|nombres|actualizado_en), order (asc|desc)
- page (>=1), page_size (<=50, default 25)

**Response 200:**
```json
{
  "page": 1,
  "page_size": 25,
  "total": 412,
  "items": [
    {
      "vendedorId": "e6a7c1f2-5b9f-4a67-8fae-1a7b2d9c0f11",
      "nombres": "Laura",
      "apellidos": "González",
      "tipoDocumento": "CC",
      "numeroDocumento": "1032456789",
      "email": "laura.gonzalez@empresa.com",
      "pais": "colombia",
      "territorio": "Bogotá Norte",
      "territorioId": "TERR-BOG-NORTE",
      "estado": "activo",
      "actualizado_en": "2025-01-11T14:22:03Z"
    }
  ]
}
```

### Reglas/SLA
- **Índices recomendados**: apellidos, nombres, numeroDocumento, email, territorioId, estado, actualizado_en
- **Búsqueda**: concatenar nombres || ' ' || apellidos para ILIKE del nombre completo; exacta o prefix en documento y correo
- **Rendimiento**: p95 ≤ 2 s; p50 ≤ 500 ms para consultas indexadas
- **RBAC**: JWT + verificación de rol
- **Auditoría**: registrar consulta de listado (usuario, filtros, fecha/hora)
- **Fuera del MVP**: exportar Excel/PDF; reasignaciones/validaciones de territorio (eso es de creación/edición)

## Validación contra Modelo y Flujos

- **Modelo**: usa Vendedor, Territorio y atributos ya utilizados en HU-WEB-006. No agrega campos ni relaciones nuevas
- **Flujos**: lectura simple con filtros y paginado; al crear/editar vendedor (HU-WEB-006) se invalida caché del listado

## Flujo del Proceso

```mermaid
flowchart TD
  A[Admin Ventas autenticado] --> B[Abrir módulo Vendedores]
  B --> C[Ingresar búsqueda/filtros/orden]
  C --> D[GET /api/vendedores?page=1&page_size=25&filtros]
  D -->|<=2s| E[Renderizar tabla paginada]
  E --> F{Cambiar página/filtros/orden?}
  F -->|Sí| C
  F -->|No| G[Fin]
```

### Imagen Mockup
<img width="1190" height="796" alt="Mockup_HU-WEB-007_Listar Vendedores" src="https://github.com/user-attachments/assets/bac8ef5d-7770-4d2e-80e0-a2c5f4704a30" />


## Definition of Ready (DoR)
- [ ] Columnas confirmadas (sin export, sin reasignación)
- [ ] Índices definidos (apellidos, nombres, numeroDocumento, email, territorioId, estado)
- [ ] Contrato GET /api/vendedores acordado (params/payload)
- [ ] Diseño de UI aprobado (tabla, buscador, filtros, orden, paginación)
- [ ] SLA de 2 s pactado para consultas paginadas

## Definition of Done (DoD)
- [ ] Listado paginado con búsqueda, filtros (territorio/estado) y orden (apellidos/fecha)
- [ ] p95 ≤ 2 s con dataset realista
- [ ] RBAC aplicado; auditoría básica de consultas
- [ ] Estados de UI: loading/empty/error + pruebas E2E


---
**Revisión y detalle de la HU por:**
César Forero  
27/09/2025
