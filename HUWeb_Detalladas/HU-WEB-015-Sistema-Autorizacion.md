# HU-WEB-015: Sistema de Autorización

## Información General
- **ID**: HU-WEB-015
- **Título**: Sistema de Autorización
- **Tipo**: OBLIGATORIA
- **Estimación**: 5 Story Points
- **Prioridad**: MUST HAVE (Funcionalidad Mínima Obligatoria)
- **Épica**: EP-004 (Seguridad y Autenticación)
- **Feature**: F02 (Sistema de autorización RBAC)

## Historia de Usuario
**Como** Administrador del sistema  
**Quiero** un sistema de autorización basado en roles y permisos
**Para** controlar el acceso seguro a módulos y acciones de la aplicación

## Criterios de Aceptación (Gherkin)
```gherkin
Feature: Sistema de Autorización (MVP)
  Como Administrador del sistema
  Quiero controlar el acceso por roles y permisos
  Para asegurar que solo se usen las funcionalidades autorizadas

  Background:
    Given que estoy autenticado y el sistema aplica RBAC

  Scenario: Acceso autorizado según rol
    Given que tengo el rol "admin_compras"
    When intento acceder al módulo "Proveedores"
    Then el backend valida mi permiso "proveedores:view"
    And la UI me permite navegar y ver solo las acciones permitidas

  Scenario: Acceso denegado por falta de permiso
    Given que tengo el rol "vendedor"
    When intento acceder al módulo "Proveedores"
    Then el backend responde 403 Forbidden
    And la UI muestra el estado "Acceso denegado"

  Scenario: Cambio de permisos
    Given que se actualizó la matriz de permisos de mi rol
    When cierro sesión y vuelvo a iniciar sesión
    Then el nuevo conjunto de permisos aplica a mis accesos
```

## Alcance Funcional (MVP)

### ¿Qué incluye?
- **RBAC con matriz de permisos** (role → permissions) aplicada en backend (middleware/policy) y frontend (guard de rutas y visibilidad de acciones)
- **Control por recurso/acción**:
  - Recurso = módulo o endpoint (p. ej., proveedores:listar, productos:crear, vendedores:listar, planes:crear, reportes:ver, rutas:generar)
  - Acción = view | create | update | delete | export (MVP: solo las que ya aparezcan en HUs actuales)
- **Respuestas estándar**:
  - 403 Forbidden en backend para accesos sin permiso
  - Página/estado "Acceso denegado" en frontend
  - Auditoría mínima: registrar denegaciones (usuario, rol(es), recurso, acción, fecha/hora)

### ¿Qué queda fuera del MVP?
- UI para administrar roles/permisos
- Alertas automáticas por intentos reiterados
- Políticas dinámicas complejas (ABAC, PBAC)
- Delegación/impersonación

### Matriz de ejemplo (alineada a HUs ya definidas – ilustrativa)
- **admin_compras**: proveedores:view|create|list, productos:view|create|list|bulk_upload
- **admin_ventas**: vendedores:view|create|list, planes:view|create|list
- **supervisor_ventas**: reportes:view|list
- **supervisor_logistica**: rutas:generate|adjust, inventario:localizar:view
- **vendedor**: (web) sin acceso a módulos administrativos (según alcance actual)

*La matriz definitiva se cierra en DoR y se versiona en configuración/BD.*

## Criterios de Aceptación — Frontend

1. **Route guards**: proteger rutas por permiso (ej. canActivate(['proveedores:view']))
2. **Component-level guards**: ocultar/inhabilitar botones/acciones si falta el permiso
3. **Página 403**: pantalla de Acceso denegado reutilizable
4. **Sin UI de administración de roles** (fuera del MVP)
5. **RBAC en UI**: el menú solo muestra lo permitido

## Criterios de Aceptación — Backend

1. **Middleware/policy de autorización** por recurso+acción antes del handler del endpoint
2. **Fuente de verdad de permisos**:
   - MVP permite configuración estática en BD (roles, permissions, role_permissions) o archivo de configuración cargado al inicio
   - El token (JWT) porta roles; la verificación de permisos siempre se hace server-side con la matriz
3. **Respuestas**: 403 con código/mensaje estándar (sin filtrar info sensible)
4. **Auditoría mínima**: log de denegaciones con {userId, roles, recurso, acción, ts}
5. **Aplicación de cambios**: en el siguiente login (o al refrescar permisos si hay endpoint GET /auth/me y política lo permite)

## Modelo de Datos — Uso (sin cambios innecesarios)

- **Rol**(id, nombre)
- **Permiso**(id, recurso, accion)
- **RolPermiso**(rolId, permisoId)
- **UsuarioRol**(usuarioId, rolId)

*Si ya existen tablas equivalentes, reutilizarlas. El MVP no requiere nuevas entidades.*

## Flujo del Proceso

```mermaid
flowchart TD
  A[Usuario autenticado] --> B[Frontend intenta acceder a ruta /módulo]
  B --> C[Guard FE: ¿tiene permiso?]
  C -- No --> D[Mostrar 403 en UI]
  C -- Sí --> E[Request al backend /endpoint]
  E --> F[Middleware autorización]
  F -- Permiso OK --> G[Handler ejecuta acción]
  F -- Sin permiso --> H[Responder 403]
  H --> D
  G --> I[Auditar acceso 'opcional']
  H --> J[Auditar denegación]
```

## Definition of Ready (DoR)
- [ ] Matriz de roles ↔ permisos definida y aprobada (recursos/acciones mínimos según HUs vigentes)
- [ ] Mapa de rutas/endpoint ↔ permiso documentado
- [ ] Política de aplicación de cambios (siguiente login / refresh)
- [ ] Middlewares/guards diseñados (FE/BE) y mensajes 403 acordados
- [ ] (Opcional) Endpoint GET /auth/me para exponer roles/permisos efectivos a la UI

## Definition of Done (DoD)
- [ ] Autorización activa en FE (guards) y BE (middleware) para módulos y acciones clave
- [ ] Accesos restringidos según matriz; menú y botones coherentes con permisos
- [ ] 403 consistente en BE + pantalla 403 en FE
- [ ] Cambios de permisos aplican en el siguiente login (o vía refresh si habilitado)
- [ ] Auditoría mínima de denegaciones
- [ ] Tests: unit (policy/guards), contract (endpoints protegidos), E2E (navegación con/ sin permisos)

## Notas y Siguientes Pasos (fuera del MVP)

**Para futuras HU:**
- UI de administración de roles/permisos → HU de gestión de roles y permisos
- Alertas automáticas por intentos reiterados → HU de monitoreo de seguridad avanzado
- Políticas dinámicas complejas (ABAC, PBAC) → HU de autorización avanzada
- Delegación/impersonación → HU de gestión de sesiones avanzada

**Notas técnicas:**
- Alertas automáticas por intentos reiterados no forman parte del MVP (requieren motor de reglas/umbral y coordinación con autenticación)
- La UI de administración de roles/permisos se tratará en HU separada (alta/modificación/consulta), sin bloquear este MVP



---
**Revisión y detalle de la HU por:**
César Forero  
27/09/2025
