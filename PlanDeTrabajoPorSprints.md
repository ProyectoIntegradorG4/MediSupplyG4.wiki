## **4. Versión inicial del plan de trabajo Proyecto Final 2 (20 puntos)**

### **4.1. Versión inicial del plan de trabajo para los sprints 1, 2 y 3 de Proyecto Final 2 (10 puntos)**

# Planificación de Sprints – Proyecto MediSupply

# Resumen de Planificación de Sprints – Proyecto MediSupply

El proyecto MediSupply se ha planificado en **3 sprints**, considerando:

- **Equipo de 4 personas** con **48 horas semanales por persona**.
- **Capacidad total por sprint**:
  - Sprint 1: 2 semanas → 96 horas
  - Sprint 2: 2 semanas → 96 horas
  - Sprint 3: 3 semanas → 144 horas
- **Total de HU:** 112 puntos de historia
- **Criterios de priorización:** funcionalidad crítica primero, luego cumplimiento de requisitos de calidad según documento.
- **Dependencias:** Cada HU respeta el orden de precondiciones entre historias para garantizar que la funcionalidad esté disponible de forma incremental.

## Sprint 1 (2 semanas – 96 h capacidad total del equipo)

| HU         | Nombre | Descripción | PHU | Horas | Prioridad | Dependencias |
|---|---|---|---|---|---|---|
| HU-WEB-014 | Sistema Autenticación | Como Administrador quiero un sistema de autenticación | 5 | 15 | Alta | Ninguna |
| HU-WEB-015 | Sistema Autorización | Como Administrador quiero un sistema de autorización | 5 | 15 | Alta | HU-WEB-014 |
| HU-MOV-001 | Ingreso App Móvil | Como Usuario de la app móvil, quiero loguearme para acceder a la información | 5 | 15 | Alta | HU-WEB-014,015 |
| HU-WEB-013 | Login App Web | Como Usuario de la app Web quiero loguearme | 5 | 15 | Alta | HU-WEB-014,015 |
| HU-MOV-007 | Registro Cliente | Como Cliente Institucional quiero registrarme en la app móvil | 8 | 24 | Alta | HU-MOV-014,015 |
| HU-WEB-003 | Carga Producto Individual | Como Administrador de Compras quiero cargar productos individualmente | 5 | 15 | Alta | HU-WEB-001|


**Total horas Sprint 1:** 33 PHU ~ 99 h

**Nota**: este sprint muestra más de la capacidad del equipo, pero algunas HU ya se adelantaron en los experimentos, por lo tanto se espera poder atender atareas de CI/CD y otras configuraciones requeridas para el proyecto. 

---

## Sprint 2 (2 semanas – 96 h capacidad total del equipo)

| HU         | Nombre | Descripción | PHU | Horas | Prioridad | Dependencias |
|---|---|---|---|---|---|---|
| HU-WEB-005 | Lista de Productos | Como Administrador de Compras quiero consultar listado de productos | 3 | 9 | Baja | HU-WEB-003 |
| HU-WEB-004 | Carga de productos masivos | Como Administrador de comparas quiero cargar producto médicos de manera masiva | 8 | 24| Alta| HU-WEB-003|
| HU-WEB-006 | Registro Vendedores | Como Administrador de Ventas quiero registrar vendedores | 3 | 9 | Alta | HU-WEB-013 |
| HU-WEB-007 | Listar Vendedores | Como Administrador de Ventas quiero consultar vendedores | 3 | 9 | Baja | HU-WEB-006 |
| HU-WEB-001 | Registro Proveedores | Como Administrador de Compras quiero registrar proveedores | 5 | 15 | Media | HU-WEB-013 |
| HU-WEB-002 | Listado Proveedores | Como Administrador de Compras quiero consultar proveedores | 3 | 9 | Baja | HU-WEB-001 |
| HU-MOV-002 | Consulta Clientes | Como Gerente de Cuenta quiero consultar clientes asignados | 5 | 15 | Media | HU-MOV-001, HU-MOV-007 |
| HU-MOV-005 | Creación Pedidos en Línea | Como Gerente de Cuenta quiero crear pedidos en línea | 5 | 15 | Media | HU-MOV-004 |
| HU-MOV-008 | Creación de Pedido | Como Cliente Institucional quiero crear pedidos | 5 | 15 | Media | HU-MOV-007 |


**Total horas Sprint 2:** 40 PHU ~ 105 h

---

## Sprint 3 (3 semanas – 144 h capacidad total del equipo)

| HU         | Nombre | Descripción | PHU | Horas | Prioridad | Dependencias |
|---|---|---|---|---|---|---|
| HU-WEB-011 | Consulta Productos en Bodegas | Como Supervisor de Inventario quiero consultar productos en bodegas | 5 | 15 | Alta | HU-WEB-003 |
| HU-WEB-008 | Creación Planes de Venta | Como Administrador de Ventas quiero crear planes de venta | 5 | 7 | Baja | HU-WEB-006 |
| HU-WEB-012 | Generación Rutas Entrega | Como Supervisor de Logística quiero generar rutas óptimas | 8 | 24 | Media | HU-MOV-005, HU-WEB-011 |
| HU-MOV-004 | Registro Visita Cliente | Como Gerente de Cuenta quiero registrar visitas | 3 | 9 | Media | HU-MOV-002 |
| HU-MOV-003 | Consulta Ruta Visitas | Como Gerente de Cuenta quiero consultar ruta de visitas por fecha | 8 | 24 | Baja | HU-MOV-002, HU-WEB-012 |
| HU-MOV-006 | Cargar Evidencia Foto/Video | Como Gerente de Cuenta quiero cargar evidencia y comentario | 8 | 24 | Baja | HU-MOV-004 |
| HU-MOV-009 | Consulta Estado Pedidos | Como Cliente Institucional quiero consultar estado de pedidos | 3 | 9 | Baja | HU-MOV-008 |
| HU-MOV-010 | Consulta Entregas Programadas | Como Cliente Institucional quiero consultar entregas | 3 | 9 | Baja | HU-MOV-008 |
| HU-WEB-010 | Consulta Reportes Vendedores | Como Supervisor de Ventas quiero consultar reportes | 5 | 15 | Baja | HU-WEB-008 |



**Total horas Sprint 3:** 144 h

**Notas generales:**

- Las dependencias entre HU se respetan estrictamente para asegurar que cada funcionalidad requerida por el proyecto esté disponible de manera incremental.
- Se priorizó la funcionalidad crítica y cumplimiento de los requisitos de calidad, asegurando que las funcionalidades esenciales estén implementadas en los primeros sprints.
- Cada sprint maximiza la capacidad del equipo, respetando las horas disponibles por persona y por sprint.
- **Compromiso de entrega:** 112 PUH en total, respetando capacidad de desarrollo real; cualquier tiempo adicional disponible se podrá usar para abordar más historias si se considera viable.



## Detalle de Historias de Usuario a desarrollar en el Sprint 1

- [**HU-WEB-013-Login-Usuario-Web**](https://github.com/ProyectoIntegradorG4/MediSupplyG4/wiki/HU-WEB-013-Login-Usuario-Web)
- [**HU-WEB-014-Sistema-Autenticacion**](https://github.com/ProyectoIntegradorG4/MediSupplyG4/wiki/HU-WEB-014-Sistema-Autenticacion)
- [**HU-WEB-015-Sistema-Autorizacion**](https://github.com/ProyectoIntegradorG4/MediSupplyG4/wiki/HU-WEB-015-Sistema-Autorizacion)
- [HU-MOV-001  - Ingreso App Movil](https://uniandes-team-4.atlassian.net/browse/ECS-57)
- [HU-MOV-007 - Registro de Cliente](https://uniandes-team-4.atlassian.net/browse/ECS-49)
- [**HU-WEB-003-Carga-Productos-Individual**](https://github.com/ProyectoIntegradorG4/MediSupplyG4/wiki/HU-WEB-003-Carga-Productos-Individual)