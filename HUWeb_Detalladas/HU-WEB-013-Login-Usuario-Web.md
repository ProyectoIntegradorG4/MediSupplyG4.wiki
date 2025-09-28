# HU-WEB-013: Login de Usuario a la aplicación WEB (OBLIGATORIA)

## Información General
- **ID**: HU-WEB-013
- **Título**: Login de Usuario a la aplicación WEB
- **Tipo**: OBLIGATORIA
- **Estimación**: 5 Story Points
- **Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)
- **Épica**: EP-004 (Sistema de Autenticación y Autorización)
- **Feature**: F01 (Autenticación de usuarios)

## Historia de Usuario
**Como** Usuario de la aplicación web  
**Quiero** iniciar sesión con mi usuario y contraseña 
**Para** acceder a la información y opciones autorizadas según mi rol

## Criterios de Aceptación (Gherkin)
```gherkin
Feature: Login de Usuario WEB (MVP)
  Como Usuario de la aplicación web
  Quiero iniciar sesión con mis credenciales
  Para acceder a las opciones permitidas por mi rol

  Background:
    Given que existe un usuario registrado y activo

  Scenario: Inicio de sesión exitoso
    Given que estoy en la pantalla de login
    And ingreso mi usuario y contraseña válidos
    When confirmo el inicio de sesión
    Then el sistema valida mis credenciales
    And me autentica en ≤ 2 segundos
    And me redirige a la pantalla principal
    And solo veo las opciones correspondientes a mi rol

  Scenario: Credenciales inválidas
    Given que estoy en la pantalla de login
    When ingreso usuario o contraseña incorrectos
    Then veo un mensaje de error claro sin revelar detalles sensibles
    And permanezco en la pantalla de login

  Scenario: Usuario inactivo o bloqueado
    Given que mi usuario está inactivo o bloqueado
    When intento iniciar sesión
    Then el acceso es denegado con un mensaje claro
```

## Criterios de Aceptación — Frontend 

1. **Formulario**: campos usuario, contraseña y botón Iniciar sesión
2. **Validaciones UI**: campos obligatorios; no exponer si el usuario existe
3. **Estados de UI**: loading, error genérico ("Usuario o contraseña inválidos"), bloqueo visual de doble envío
4. **Redirección post-login**: al home; el layout solo muestra opciones del rol del usuario
5. **Accesibilidad**: foco en el primer campo, soporte teclado, aria-live para mensajes
6. **Rendimiento UX**: feedback en ≤ 2 s (cuando credenciales son válidas)

## Criterios de Aceptación — Backend (API y Reglas)

### Endpoint de autenticación
**POST /api/auth/login**

**Request:**
```json
{
  "username": "usuario@empresa.com",
  "password": "Secreta123"
}
```

**Response 200 (éxito):**
```json
{
  "access_token": "<jwt>",
  "expires_in": 3600,
  "user": { 
    "id": "uuid", 
    "name": "Jane Doe", 
    "roles": ["admin_compras"] 
  }
}
```

**Errores:**
- 401: credenciales inválidas (mensaje genérico)
- 403: usuario inactivo/bloqueado
- 5xx: error del servidor

### Reglas de Backend
- **Rendimiento**: p95 ≤ 2 s (autenticación + emisión de token)
- **RBAC**: los roles vienen embebidos en el token (claim roles) o se consultan en sesión
- **Auditoría mínima**: registrar intento (usuario, timestamp, ip, resultado)
- **Seguridad**:
  - Almacenar hash de contraseña (bcrypt/argon2)
  - Bloqueo temporal tras X intentos fallidos (configurable)
  - TTL del token (60 min) y refresh (opcional)
  - CORS y HTTPS obligatorios

## Modelo de Datos — 

- **Usuario**: id, username/email, password_hash, estado (activo/inactivo/bloqueado), ultimo_acceso
- **Rol y UsuarioRol**: asignación de roles para RBAC en UI/menú
- **AuditoriaSeguridad** (opcional): evento, usuario_id, timestamp, ip, resultado

## Flujo del Proceso

```mermaid
flowchart TD
  A[Usuario en pantalla de login] --> B[Ingresar usuario y contraseña]
  B --> C[POST /api/auth/login]
  C -->|200| D[Emitir JWT / crear sesión]
  D --> E[Registrar auditoría: login exitoso]
  E --> F[Redirigir a Home con menú según rol]
  C -->|401/403| G[Mostrar mensaje de error genérico]
  G --> H[Registrar auditoría: intento fallido]
```

### Imagen Mockup
<img width="1306" height="872" alt="Mockup_HU-WEB-013-Login-Usuario-Web" src="https://github.com/user-attachments/assets/5c07b378-af29-4924-b20f-51dfbf24b3e7" />


## Definition of Ready (DoR)
- [ ] Campos de login definidos (usuario, contraseña)
- [ ] Política de autenticación y RBAC documentadas (roles disponibles y su efecto en el menú)
- [ ] API POST /api/auth/login y formato de token (JWT o similar) definidos
- [ ] Mensajes de error y estados de UI aprobados
- [ ] Flujo de errores documentado (401, 403, 5xx)
- [ ] Diseño del formulario de login aprobado
- [ ] Estrategia de auditoría definida

## Definition of Done (DoD)
- [ ] Login implementado con validación de credenciales y emisión de token
- [ ] Tiempo de respuesta ≤ 2 s en p95 para autenticación exitosa
- [ ] Acceso restringido por rol: el usuario solo ve opciones permitidas
- [ ] Mensajes de error claros y sin filtración de datos sensibles
- [ ] Auditoría mínima de intentos de login en logs o tabla existente
- [ ] Tests: unitarios (validador), contract (API), E2E (flujo UI)
- [ ] Autenticación activa según políticas de seguridad

## Enfoque y Límites del MVP

**Dentro del MVP:**
- Login básico + RBAC en UI
- Rendimiento y manejo de errores mínimos
- Auditoría básica de intentos

**Fuera del MVP:**
- MFA (Multi-Factor Authentication)
- Recuperación de contraseña
- Bloqueo/recuperación de cuenta por correo
- Refresco de token y cierre de sesión server-side

## Notas para Stakeholder
*Espacio para comentarios y aclaraciones del stakeholder*

## Aceptación por Stakeholder
- [ ] Aprobado por Usuario de la aplicación web
- [ ] Aprobado por Product Owner
- [ ] Aprobado por Tech Lead

## Fecha de Aceptación
**Fecha**: _______________
**Firma**: _______________

---
**Revisión y detalle de la HU por:**
César Forero  
26/09/2025
