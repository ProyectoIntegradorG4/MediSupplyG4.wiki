# HU-WEB-014: Sistema de Autenticación

## Información General
- **ID**: HU-WEB-014
- **Título**: Sistema de Autenticación
- **Tipo**: OBLIGATORIA
- **Estimación**: 5 Story Points
- **Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)
- **Épica**: EP-004 (Seguridad y Autenticación)
- **Feature**: F01 (Sistema de autenticación web)

## Historia de Usuario
**Como** Administrador del Sistema (y todo usuario de la app web)  
**Quiero** autenticarme con usuario y contraseña, obteniendo una sesión/token válida y permisos según rol
**Para** control de acceso seguro y consistente para todas las funcionalidades web

## Criterios de Aceptación (Gherkin)
```gherkin
Feature: Sistema de Autenticación (MVP)
  Como Administrador del Sistema
  Quiero un sistema de autenticación
  Para controlar el acceso seguro a la aplicación web

  Background:
    Given que existe un usuario registrado y activo

  Scenario: Acceso exitoso
    Given que estoy en la pantalla de login
    When ingreso usuario y contraseña válidos
    Then el sistema valida las credenciales
    And emite una sesión/token en ≤ 2 segundos
    And me permite el acceso según mi rol

  Scenario: Credenciales inválidas
    Given que estoy en la pantalla de login
    When ingreso credenciales incorrectas
    Then veo un mensaje genérico de error
    And el acceso es denegado

  Scenario: Bloqueo por intentos fallidos
    Given que realizo intentos fallidos de login repetidos
    When supero el umbral de intentos
    Then el sistema bloquea temporalmente el inicio de sesión para ese usuario
    And muestra un mensaje indicando el bloqueo
```

## Alcance Funcional (MVP)

### Qué incluye
- **Login con usuario y contraseña**
- **Emisión de token (JWT) o cookie de sesión** (una de las dos, definida por arquitectura) tras validar credenciales
- **RBAC aplicado al back y visibilidad de menús en el front** (roles ya utilizados: admin_compras, admin_ventas, vendedor, supervisor_logistica, gerente_cuenta, supervisor_ventas)
- **Bloqueo por intentos fallidos** (p.ej., 5 intentos → bloqueo temporal 15 min)
- **Auditoría de accesos**: intento, resultado (éxito/fallo), IP, user-agent, timestamp
- **Logout básico** (invalidación en front; si hay lista de tokens revocados, registrarla)

### Qué queda fuera del MVP
- MFA (autenticación de dos factores)
- Recuperación de contraseña por correo/SMS
- Alertas automáticas por accesos sospechosos (pasan a mejora posterior)
- SSO/OAuth corporativo (si se requiere, será otra HU)

*Nota: Estos extras pueden agregarse luego sin romper el MVP.*

## Criterios de Aceptación — Frontend

1. **Formulario**: usuario, contraseña, botón Iniciar sesión
2. **Mensajes**: error genérico ("Usuario o contraseña inválidos"), aviso de bloqueo temporal cuando aplique
3. **Estados de UI**: loading, error, deshabilitar doble envío
4. **RBAC en UI**: tras login, solo se muestran menús/acciones permitidos por el rol
5. **Accesibilidad**: foco inicial, aria-live para mensajes
6. **Rendimiento UX**: feedback visible en ≤ 2 s cuando las credenciales son correctas

## Criterios de Aceptación — Backend (API y Reglas)

### Endpoints

#### Login
**POST /api/auth/login**

**Request:**
```json
{
  "username": "usuario@empresa.com",
  "password": "Secreta123"
}
```

**Response 200 (JWT ejemplo):**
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

**Errores**: 401 inválido; 423 o 403 bloqueado; 5xx error servidor

#### Logout (opcional)
**POST /api/auth/logout**

Front-side invalidate; si hay blacklist de tokens, revocar server-side

#### Datos del usuario (opcional)
**GET /api/auth/me**

Para datos del usuario autenticado (refrescar UI)

### Políticas de seguridad (MVP)
- **Contraseñas**: mínimo 8 caracteres, al menos 1 letra y 1 número (No forzamos símbolos ni caducidad en MVP; si ya existe política corporativa, se acata)
- **Bloqueo**: tras 5 intentos fallidos → bloqueo 15 min (parámetros configurables)
- **Transporte**: HTTPS obligatorio; CORS configurado para dominios de la app
- **Sesión**:
  - JWT: firmar con algoritmo robusto; expiración (p. ej. 60 min). Refresh token fuera del MVP si no existe
  - Cookies (si se usa sesión): HttpOnly, Secure, protección CSRF
- **Rate limiting**: p. ej., 5 logins/min por IP y 5/min por usuario
- **Auditoría**: registrar intento (usuario, ip, user-agent, resultado, ts). No guardar contraseñas ni hashes en logs
- **RBAC**: middleware que valide roles para endpoints protegidos

### SLA
- **Autenticación p95 ≤ 2 s** (validación + emisión token/sesión)

## Modelo de Datos — Uso (sin cambiar el esquema)

- **Usuario**: id, username/email, password_hash, estado (activo/inactivo/bloqueado_temporal), ultimo_acceso (opcional)
- **Rol / UsuarioRol**: asignación para RBAC
- **(Opcional si existe) AuditoriaSeguridad**: evento, usuario_id, ip, ua, resultado, timestamp
- **Contadores de intentos fallidos**: en tabla Usuario o en almacén de sesión/cache; reset en login exitoso

*El MVP no crea tablas nuevas. Usa los artefactos existentes o un contador en cache (p. ej., Redis) para lockout.*

## Flujo del Proceso

```mermaid
flowchart TD
  A[Usuario en /login] --> B[Envia usuario/contraseña]
  B --> C[Validar credenciales y estado de usuario]
  C -->|OK| D[Emitir JWT / sesión]
  D --> E[Registrar auditoría 'éxito']
  E --> F[Redirigir al Home y aplicar RBAC]
  C -->|Fallo| G[Incrementar intentos fallidos]
  G -->|>= umbral| H[Marcar usuario bloqueado temporal]
  G -->|< umbral| I[Responder 401 genérico]
  H --> J[Responder bloqueo '423/403']
  I --> K[Registrar auditoría 'fallo']
  J --> K
```

## Definition of Ready (DoR)
- [ ] Campos de login definidos (usuario, contraseña) y mensajes de error aprobados
- [ ] Política de contraseña mínima y bloqueo por intentos documentadas (valores por defecto arriba)
- [ ] Esquema de roles y permisos (RBAC) documentado
- [ ] Decisión técnica: JWT vs. cookie de sesión (una sola para MVP) y su configuración
- [ ] Diseño de UI de login aprobado
- [ ] API POST /api/auth/login documentada

## Definition of Done (DoD)
- [ ] Autenticación implementada y funcional (p95 ≤ 2 s)
- [ ] RBAC aplicado en endpoints y en visibilidad de menús
- [ ] Bloqueo por intentos fallidos operativo y parametrizable
- [ ] Auditoría de todos los intentos de acceso (éxito/fallo) con IP y timestamp
- [ ] Logout básico implementado
- [ ] Tests: unit (validadores), contract (API), E2E (login → acceso por rol → logout)

## Notas y Siguientes Pasos (fuera del MVP)

**Para futuras HU:**
- MFA (autenticación de dos factores) → HU de autenticación multifactor
- Recuperación de contraseña por correo/SMS → HU de recuperación de credenciales
- Alertas automáticas por accesos sospechosos → HU de monitoreo de seguridad avanzado
- SSO/OAuth corporativo → HU de integración con sistemas corporativos

**Notas técnicas:**
- "Alertas automáticas por accesos sospechosos" del borrador original se pospone a una mejora posterior (requiere umbrales, heurísticas/IA o SIEM; fuera del MVP)
- Este HU-WEB-014 se alinea 1:1 con HU-WEB-013 (Login Web) y formaliza las políticas mínimas de seguridad, rendimiento y auditoría para toda la plataforma


---
**Revisión y detalle de la HU por:**
César Forero  
27/09/2025
