# HU-WEB-004: Carga de Productos Masiva (OBLIGATORIA)

## Información General
- **ID**: HU-WEB-004
- **Título**: Carga de Productos Masiva
- **Tipo**: OBLIGATORIA
- **Estimación**: 8 Story Points
- **Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)
- **Épica**: EP-002 (Gestión de Compras y Proveedores)
- **Feature**: F01 (Gestión y registro de productos médicos)

## Historia de Usuario
**Como** Administrador de Compras 

**Quiero** subir un archivo (Excel/CSV) para registrar productos en lote con validaciones automáticas.

**Para** mantener el catálogo actualizado con eficiencia operativa y tiempos de carga alineados al negocio

## Criterios de Aceptación (Gherkin)
```gherkin
Feature: Carga de Productos Masiva (MVP)
  Como Administrador de Compras
  Quiero cargar productos médicos de manera masiva
  Para mantener un catálogo actualizado

  Background:
    Given que estoy autenticado con el rol Administrador de Compras

  Scenario: Carga estándar (sincrónica)
    Given que tengo un archivo Excel o CSV con hasta 500 filas y tamaño <= 5MB >
    When subo el archivo y confirmo la validación
    Then el sistema valida formato y campos obligatorios por fila
    And registra los productos válidos
    And muestra un resumen con filas insertadas y filas con error
    And el proceso completa en 3 segundos o menos

  Scenario: Carga superior a estándar (asíncrona)
    Given que tengo un archivo con más de 500 filas o tamaño > 5MB
    When subo el archivo
    Then el sistema acepta el archivo y arranca el procesamiento en segundo plano
    And puedo consultar el estado de la carga masiva y descargar el reporte de errores al finalizar
```

## Alcance Funcional (MVP)

### Entradas (plantilla mínima)
Por fila, los mismos campos obligatorios que en la carga individual (HU-WEB-003):

**Obligatorios**: nombre, descripcion, categoriaId, formaFarmaceutica, requierePrescripcion, registroSanitario (si aplica al tipo/categoría)

**Técnicos**: principioActivo, concentracion, laboratorio (texto referencial), codigoBarras (si disponible)

### Fuera del MVP
- SKU persistente
- Asociación Producto–Proveedor
- Precios/impuestos por país (se tratan en HU futuras)

### Comportamiento clave (MVP)
- **Validación**: de formato y de reglas de obligatoriedad (por fila)
- **Resultado**: 
  - Registros válidos → insertados
  - Errores → mostrados con detalle por fila/campo (sin detener a los válidos)
- **Rendimiento**: completar en ≤ 3 s para "carga estándar"

### Nota "carga estándar" (MVP)
Hasta 500 filas / 1 hoja / ≤ 5 MB. Para tamaños superiores, el flujo será asíncrono (misma HU, pero el SLA de 3s aplica al "aceptado + validación sintáctica" y puesta en cola).

## Criterios de Aceptación — Frontend

1. **Pantalla "Carga Masiva"**:
   - Paso 1: Descargar plantilla (XLSX/CSV) con encabezados y tips
   - Paso 2: Subir archivo (drag&drop o selector)
   - Paso 3: Validar y procesar

2. **Restricciones**: XLSX/CSV; tamaño ≤ 5 MB (MVP estándar)

3. **Estados de UI**: loading, éxito (métricas: total, insertados, con error), error con detalle

4. **Reporte de errores**: tabla con fila, campo, mensaje; botón Descargar CSV de errores

5. **Rendimiento UX**: feedback en ≤ 3 s para carga estándar

6. **RBAC**: solo Administrador de Compras

## Criterios de Aceptación — Backend (API y Reglas)

### Endpoints

**POST /api/productos/carga-masiva**
- Form-data con archivo (file) y format=excel|csv
- **Respuesta 200 (sincrónico)** si ≤500 filas y ≤5MB:
```json
{
  "status": "completed",
  "total": 480,
  "insertados": 450,
  "errores": 30,
  "reporteErroresUrl": "/descargas/rep-uuid.csv"
}
```

- **Respuesta 202 (asíncrono)** si supera estándar:
```json
{
  "status": "queued",
  "job_id": "uuid"
}
```

**GET /api/productos/carga-masiva/{job_id}**
- Estado: queued|processing|completed|failed
- Métricas y reporteErroresUrl cuando aplique

### Reglas de validación (por fila)
- **Obligatorios**: nombre, descripcion, categoriaId, formaFarmaceutica, requierePrescripcion, registroSanitario (si aplica)
- **Tipos/formato**: categoriaId existente, requierePrescripcion booleano, codigoBarras (si viene) con validación EAN/GTIN básica
- **Sin side-effects**: no se generan SKUs persistidos ni asociaciones con Proveedor en el MVP

### Rendimiento/Operación
- **Carga estándar**: p95 ≤ 3 s total (lectura + validación + inserción) para ≤500 filas
- **Asíncrono**: para archivos mayores (job + consulta de estado)
- **Idempotencia**: opcional por X-Idempotency-Key (evitar duplicados en reintentos)
- **Auditoría**: evento productos.carga_masiva (usuario, total, insertados, errores, duración)
- **Seguridad**: validación de tipo de archivo, antivirus (si la plataforma lo contempla), límites de tamaño

## Flujo del Proceso

```mermaid
flowchart TD
  A[Admin Compras autenticado] --> B[Descarga plantilla XLSX/CSV]
  A --> C[Selecciona y sube archivo]
  C --> D{Tamaño/filas <= estándar?}
  D -- Sí --> E[Validación sintáctica y de reglas]
  E --> F[Insertar filas válidas]
  F --> G[Generar reporte de errores 'CSV']
  G --> H[Respuesta 200 con métricas y enlace al reporte]
  D -- No --> I[Encolar job asíncrono y responder 202]
  I --> J[[Worker procesa: valida/insertar/genera reporte]]
  J --> K[Consultar estado y descargar reporte al finalizar]
```

### Imagen Mockup
<img width="1628" height="727" alt="Mockup_HU-WEB-004-Carga de Productos Masiva" src="https://github.com/user-attachments/assets/a0ddc23a-2904-4434-8e4f-fb4da98d01c4" />


## Definition of Ready (DoR)
- [ ] Plantilla XLSX/CSV definida y aprobada (encabezados = campos de HU-003)
- [ ] Reglas de validación (obligatorios y formatos) documentadas
- [ ] Diseño de UI de carga masiva aprobado
- [ ] API(s) disponibles en dev
- [ ] Mensajes de error definidos (catálogo de causas)

## Definition of Done (DoD)
- [ ] Carga masiva operativa en web (con validaciones automáticas)
- [ ] Productos válidos insertados; errores visibles por fila/campo
- [ ] Tiempo: carga estándar completada en ≤ 3 s (p95)
- [ ] Auditoría del proceso registrada
- [ ] Tests: unit (reglas), contract (API), E2E (subida → métricas → errores)

## Justificación con el Documento Oficial

- La carga masiva forma parte del objetivo del módulo web de compras/proveedores, incluyendo fichas técnicas y condiciones de almacenamiento
- Se exige poder cargar catálogos externos en ≤ 3 s para flujos estándar, lo cual define el SLA del MVP y el límite de "estándar" vs. "asíncrono"
- El diseño mantiene disponibilidad y rendimiento requeridos para el portal web administrativo

## Tickets Sugeridos (listos para backlog)

**FE**: Pantalla de carga masiva con validaciones de archivo, barra de progreso, tabla de resultados y descarga de reporte

**BE**: Endpoint POST /productos/carga-masiva (sincrónico y asíncrono), GET estado de job, generación de reporte CSV de errores, auditoría

**Plantilla**: XLSX/CSV con encabezados y ejemplos válidos/inválidos

---

**Revisión y detalle de la HU por:**
César Forero  
27/09/2025
