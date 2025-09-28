# HU-WEB-006: Registro de Vendedores (OBLIGATORIA)

## Información General
- **ID**: HU-WEB-006
- **Título**: Registro de Vendedores
- **Tipo**: OBLIGATORIA
- **Estimación**: 3 Story Points
- **Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)
- **Épica**: EP-003 (Gestión de Ventas y Clientes)
- **Feature**: F01 (Registro y gestión de vendedores)

## Historia de Usuario
**Como** Administrador de Ventas  
**Quiero** registrar un vendedor (datos personales + territorio) y crear su usuario de acceso con rol adecuado
**Para** gestionar la fuerza comercial con control de acceso inmediato

## Criterios de Aceptación (Gherkin)
```gherkin
Feature: Registro de Vendedores 
  Como Administrador de Ventas
  Quiero registrar vendedores individualmente
  Para gestionar la fuerza comercial

  Background:
    Given que estoy autenticado con el rol Administrador de Ventas

  Scenario: Registro exitoso de vendedor
    Given que estoy en la pantalla de "Registro de vendedores"
    When completo nombres, apellidos, tipo y número de documento, email, país y territorio
    And confirmo el registro
    Then el sistema crea el vendedor y su usuario con rol "vendedor" en ≤ 2 segundos
    And el vendedor aparece como "activo" en el listado de la fuerza comercial
    And el sistema crea el usuario con rol vendedor y una contraseña única segura para su uso

  Scenario: Datos duplicados
    Given que ya existe un vendedor con el mismo email o número de documento
    When intento registrarlo nuevamente
    Then el sistema rechaza la operación indicando duplicado sin crear registros

  Scenario: Validaciones de formato y obligatoriedad
    When dejo campos obligatorios vacíos o con formato inválido
    Then el sistema muestra mensajes por campo y bloquea el envío
```

## Alcance Funcional (MVP)

### Campos del formulario (mínimos y válidos para el modelo actual)

**Datos personales:**
- nombres (obligatorio)
- apellidos (obligatorio)
- tipoDocumento (CC/CE/PAS u homólogo por país)
- numeroDocumento (obligatorio, único por país)
- email (obligatorio, único)
- telefono (opcional; validación de formato)
- pais (obligatorio)

**Asignación:**
- territorioId (obligatorio; uno en MVP)
- estado (activo|inactivo) — por defecto activo

**Acceso (creación de usuario):**
- rol (fijo en MVP: vendedor)

### Reglas de negocio (MVP)
- email y numeroDocumento únicos (rechazo si duplicados)
- territorioId existente (FK válida)
- Alta del usuario de plataforma con rol vendedor en el mismo flujo
- Generación automática de contraseña única y segura para el usuario
- Rendimiento: confirmación de registro en ≤ 2 s
- RBAC: solo Administrador de Ventas puede registrar

### Fuera del MVP
- Un solo territorio por vendedor en MVP (asignación múltiple en HUs posteriores)
- Envío de correos de bienvenida (no requerido en el enunciado oficial)

## Criterios de Aceptación — Frontend

1. **Formulario con secciones**: Datos personales, Asignación, Acceso
2. **Validaciones UI**:
   - Obligatorios: nombres, apellidos, tipo/número doc, email, país, territorio
   - Formatos: email válido; documento alfanumérico; teléfono si viene
3. **Prevención de duplicados (UX)**: al perder foco en email y numeroDocumento, consulta de existencia para advertir antes de enviar
4. **Estados de UI**: loading, error por campo, éxito (toast) y navegación a ficha o listado
5. **Rendimiento UX**: feedback de confirmación en ≤ 2 s (p95)
6. **Accesibilidad**: foco inicial, aria-live para mensajes

## Criterios de Aceptación — Backend (API y Reglas)

### Endpoint principal (alta orquestada)
**POST /api/vendedores**

**Request:**
```json
{
  "nombres": "Laura",
  "apellidos": "González",
  "tipoDocumento": "CC",
  "numeroDocumento": "1032456789",
  "email": "laura.gonzalez@empresa.com",
  "telefono": "+57 3001234567",
  "pais": "colombia",
  "territorioId": "TERR-BOG-NORTE"
}
```

**Response 201:**
```json
{
  "vendedorId": "e6a7c1f2-5b9f-4a67-8fae-1a7b2d9c0f11",
  "usuarioId": "b3d94f0c-a0a1-4709-9f8c-2f1fcd98a777",
  "estado": "activo",
  "rol": "vendedor",
  "territorioId": "TERR-BOG-NORTE",
  "password_generada": true
}
```

### Reglas/SLA
- **Validaciones hard (409)**: para email y numeroDocumento duplicados
- **FK**: territorioId debe existir
- **Creación de usuario**: con rol vendedor y estado activo
- **Generación de contraseña**: automática, única y segura (mínimo 8 caracteres, alfanumérica)
- **Tiempo**: p95 ≤ 2 s (alta + creación usuario + generación de contraseña)
- **Seguridad**: JWT + RBAC (solo Admin Ventas); rate limit defensivo; sanitización de inputs
- **Auditoría**: vendedor.creado (usuario admin, timestamp, ip)
- **Sin cambios de modelo**: usar entidades Vendedor, Territorio, Usuario, UsuarioRol

## Flujo del Proceso

```mermaid
flowchart TD
  A[Admin Ventas autenticado] --> B[Abrir 'Registro de vendedores']
  B --> C[Completar formulario]
  C --> D{Validaciones UI}
  D -- Error --> C
  D -- OK --> E[POST /api/vendedores]
  E -->|201 ≤ 2s| F[Crear Vendedor + Usuario'rol=vendedor']
  F --> G[Generar contraseña única y segura]
  G --> H[Mostrar éxito y redirigir a listado/ficha]
```

### Imagen Mockup


## Definition of Ready (DoR)
- [ ] Campos y formatos cerrados (doc, email, país, territorio)
- [ ] Contrato POST /api/vendedores acordado (payload/respuesta y errores 409/400)
- [ ] Política de generación de contraseñas definida (longitud mínima, complejidad)
- [ ] RBAC documentado (rol vendedor y permisos mínimos)

## Definition of Done (DoD)
- [ ] Registro individual operativo con creación de usuario y rol
- [ ] Validaciones automáticas (obligatorios/formatos/duplicados)
- [ ] Confirmación en ≤ 2 s (p95), contraseña generada automáticamente
- [ ] Vendedor visible en el listado de la fuerza comercial
- [ ] Auditoría del alta
- [ ] Tests: unit (validadores), contract (API), E2E (flujo completo)



---
**Revisión y detalle de la HU por:**
César Forero  
27/09/2025
