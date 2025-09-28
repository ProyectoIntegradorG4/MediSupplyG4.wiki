# HU-WEB-001: Registro de Proveedores (OBLIGATORIA)

## Información General
- **ID**: HU-WEB-001
- **Título**: Registro de Proveedores
- **Tipo**: OBLIGATORIA
- **Estimación**: 5 Story Points
- **Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)
- **Épica**: EP-002 (Gestión de Compras y Proveedores)
- **Feature**: F01 (Gestión y registro de productos médicos)

## Historia de Usuario
**Como** Administrador de Compras  
**Quiero** registrar proveedores 
**Para** garantizar un portafolio actualizado para los procesos de adquisición

## Criterios de Aceptación (Gherkin)
```gherkin
Feature: Registro de Proveedores
  Como Administrador de Compras
  Quiero registrar proveedores
  Para garantizar un portafolio actualizado para los procesos de adquisición

  Background:
    Given que estoy autenticado como Administrador de Compras

  Scenario: Registro individual de proveedor con validación inicial
    Given estoy en la pantalla de registro de proveedores
    When completo razón social, NIT, tipo, país y datos de contacto válidos
    And adjunto certificados sanitarios en PDF/imagen (máx 10MB)
    And confirmo el registro
    Then el proveedor se registra exitosamente en ≤2s
    And se valida unicidad de NIT y se rechazan duplicados
    And los archivos quedan almacenados y auditados
    And el estado de validación regulatoria queda "en_revision"
    And recibo confirmación en pantalla

  Scenario: Detección de NIT duplicado
    Given que existe un proveedor con el mismo NIT
    When intento registrar un nuevo proveedor con ese NIT
    Then la operación se rechaza con un mensaje claro y no se crea el registro

  Scenario: Validación regulatoria asincrónica
    Given que el proveedor fue registrado y marcado "en_revision"
    When el sistema completa las verificaciones regulatorias (MOCK)
    Then el estado cambia a "validado" o "observado" con detalle de la causa

```

2) Campos/atributos (según modelo actual)

De Proveedor (existe en modelo-datos.puml):

- proveedor_id: UUID (PK, generado backend)
- razon_social: VARCHAR(255)
- nit: VARCHAR(50) (UK – validar duplicados)
- tipo_proveedor: ENUM('laboratorio','distribuidor','importador')
- email: VARCHAR(255) 
- telefono: VARCHAR(20)
- direccion: TEXT  
- ciudad: VARCHAR(100) 
- pais: ENUM('colombia','peru','ecuador','mexico')
- certificaciones: TEXT[] (en el modelo actual es un arreglo de textos)
- estado: ENUM('activo','inactivo','suspendido')
- calificacion: DECIMAL(3,2) (opcional negocio)
- tiempo_entrega_promedio: INTEGER (opcional negocio)
- created_at, updated_at, version

Evidencias/documentos (según modelo-estructuras-datos.puml):

- Uso de DocumentBuckets / DocumentStructure / FileTypes para almacenar certificados sanitarios (PDF/IMG), con metadatos (tipo, autoridad, fecha de expedición/vigencia, hash, tamaño).


## Criterios de Aceptación — Frontend (WEB)

1. Formulario con campos: razón social, NIT, tipo, email, teléfono, dirección, ciudad, país, carga de 1..N certificados (PDF/JPG/PNG) con nombre del documento y autoridad.

2. Validaciones UI inmediatas:

- Campos obligatorios: razón social, NIT, tipo, país.
- NIT con formato válido por país; email válido; teléfono numérico (permitir + y espacios).
- Archivos: tamaño ≤ 10 MB c/u; tipos permitidos: pdf, jpg, jpeg, png; máx 10 archivos por proveedor.

3. Prevención de duplicados: Consutlar que el nit no esté duplicado, consulta GET /proveedores/exists?nit=....

    Then si existe: bloquear confirmación y mostrar mensaje claro.

4. Accesibilidad y estados: loader al confirmar; estados de éxito/error; reintento; visual de progreso de upload.

5. Tiempos: la confirmación se muestra en ≤2 s en condiciones normales (excluye latencia de cargas >10MB).

6. Resultado: tras guardar, la ficha muestra estado inicial del proveedor: activo y estado_validacion_regulatoria: en_revision.

7. Retroalimentacion visible para el usuario: con el evento “Proveedor registrado” (fecha, usuario).

8. Seguridad: solo rol Admin Compras puede ver/boton “Registrar proveedor”.

## Criterios de Aceptación — Backend (APIs/Reglas/SLA)

1. API de creación: POST /api/proveedores

    - Body mínimo: razón_social, nit, tipo_proveedor, email, teléfono, dirección, ciudad, pais, certificados[] (metadatos)

    - Idempotencia por X-Idempotency-Key (header) para evitar duplicados por reintentos.

    - SLA: p50 ≤ 500 ms, p95 ≤ 2 s (sin contar upload binario; ver punto 2).

2. Subida de archivos: POST /api/proveedores/{id}/certificados (multipart) o pre-signed URL; max 10MB; respuesta con archivo_id y metadatos. (Se gurada en S3 el binario pero se guarda la URL en la base de datos ver punto 9).
3. Unicidad: rechazo con 409 si nit ya existe.
4. Auditoría: evento proveedor.creado (usuario, ip, user-agent, timestamp).
5. Estados: crear proveedor con estado='activo' y validacion_regulatoria='en_revision'.
6. Validación regulatoria (asincrónica): publicar evento proveedor.validacion_pendiente → job consulta/regla → actualizar validacion_regulatoria a validado o observado + razón.
7. Consulta de existencia: GET /api/proveedores/exists?nit= → {exists: true/false} en ≤100 ms (cacheable).
8. Listados (para otras HU): caché TTL 1h (alineado a flujos); <1 s consulta simple.

9. Esquema de datos:

   - Proveedor (tabla existente)
   - CertificacionSanitaria (recomendado): id, proveedor_id, autoridad, numero, emision, vencimiento, estado, archivo_id, hash, created_at
   - Documento (en bucket S3): archivo_id, uri, tipo_mime, tamano, hash, metadatos

10. Seguridad: RBAC Role-Based Access Control (Admin Compras), validación JWT, tamaño total por solicitud ≤ 50 MB, tipos de archivo restringidos, limpieza de metadata EXIF.

```mermaid
flowchart TD
    A[Admin Compras autenticado] --> B[Abrir formulario 'Nuevo Proveedor']
    B --> C{Completa campos<br/>y adjunta certificados}
    C -->|Validaciones UI| D[Validar formato: NIT/email/teléfono<br/>Tipos y tamaños de archivos]
    D --> E[Verificar duplicado NIT<br/>GET /proveedores/exists]
    E -->|Existe| E1[Mostrar error y bloquear envío]
    E -->|No existe| F[Confirmar registro<br/>POST /proveedores]
    F --> G[Subir archivos<br/>POST /proveedores/id'NIT'/certificados o pre-signed]
    G --> H[Crear eventos auditoría: proveedor.creado]
    H --> I[Marcar validación_regulatoria='en_revision']
    I --> J[[Publicar evento proveedor.validacion_pendiente]]
    J --> K[[Job Validación Regulatoria]]
    K -->|OK| L[Actualizar a 'validado']
    K -->|Observado| M[Actualizar a 'observado' + motivo]
    L --> N[Notificar éxito en UI]
    M --> N
```

imagen: 
<img width="678" height="467" alt="Mockup_HU-Web-001-Registro-Proveedores" src="https://github.com/user-attachments/assets/354e4ec2-e95a-4c0a-ba95-07b812a1d34f" />

## Definition of Ready (DoR) — refinado

 - [ ] Formulario y diseño responsivo UX definidos (campos obligatorios, adjuntos, estados de error).
 - [ ] Reglas de validación FE (máscaras, formatos, límites de archivos) documentadas.
 - [ ] Esquema de Proveedor y (opcional) CertificacionSanitaria acordado.
 - [ ] Endpoints y contratos API (POST create, GET exists, POST upload) documentados.
 - [ ] Estrategia de auditoría y RBAC definida.

## Definition of Done (DoD) — refinado

 - [ ] Registro individual funcionando con p95 ≤ 2 s (sin upload).
 - [ ] Validaciones automáticas activas: formato, duplicado NIT (sincrónico) y workflow regulatorio (asincrónico).
 - [ ] Auditoría completa (evento proveedor.creado, cambios de estado).
 - [ ] Pruebas E2E (UI + API), manejo de errores, y escaneo antivirus en adjuntos.


Revision y detalle de la HU por:
César Forero 
26/09/2025
