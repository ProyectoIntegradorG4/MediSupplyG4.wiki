# Semana 7 - Prototipo Final y Experimentación

## **1. Versión final del prototipo (20 puntos)**

### **1.1. Versión web que incluye navegación a la funcionalidad definida y condiciones de usabilidad (10 puntos)**

#### **Funcionalidades Completadas**
- **[Funcionalidad 1]**: [Descripción de la funcionalidad]
- **[Funcionalidad 2]**: [Descripción de la funcionalidad]
- **[Funcionalidad 3]**: [Descripción de la funcionalidad]
- **[Funcionalidad 4]**: [Descripción de la funcionalidad]
- **[Funcionalidad 5]**: [Descripción de la funcionalidad]
- **[Funcionalidad 6]**: [Descripción de la funcionalidad]

#### **Condiciones de Usabilidad Implementadas**
- **[Condición de Usabilidad 1]**: [Descripción de la implementación]
- **[Condición de Usabilidad 2]**: [Descripción de la implementación]
- **[Condición de Usabilidad 3]**: [Descripción de la implementación]
- **[Condición de Usabilidad 4]**: [Descripción de la implementación]
- **[Condición de Usabilidad 5]**: [Descripción de la implementación]

#### **Estado Final**
- **Frontend**: [Porcentaje] completado
- **Integración con APIs**: [Porcentaje] completado
- **Testing**: [Porcentaje] completado
- **Documentación de Usuario**: [Porcentaje] completado

### **1.2. Versión móvil que incluye navegación sobre la funcionalidad definida y condiciones de usabilidad (10 puntos)**

#### **Funcionalidades Completadas**
- **[Funcionalidad 1]**: [Descripción de la funcionalidad]
- **[Funcionalidad 2]**: [Descripción de la funcionalidad]
- **[Funcionalidad 3]**: [Descripción de la funcionalidad]
- **[Funcionalidad 4]**: [Descripción de la funcionalidad]
- **[Funcionalidad 5]**: [Descripción de la funcionalidad]

#### **Condiciones de Usabilidad Implementadas**
- **[Condición de Usabilidad 1]**: [Descripción de la implementación]
- **[Condición de Usabilidad 2]**: [Descripción de la implementación]
- **[Condición de Usabilidad 3]**: [Descripción de la implementación]
- **[Condición de Usabilidad 4]**: [Descripción de la implementación]

#### **Estado Final**
- **UI/UX**: [Porcentaje] completado
- **Funcionalidades Core**: [Porcentaje] completado
- **Integración con Backend**: [Porcentaje] completado
- **Testing**: [Porcentaje] completado

## **2. Resultados finales de experimentación (20 puntos)**

### **2.1. Evidencias de la experimentación (10 puntos)**

#### **Experimento 1:  Validación de Carga Masiva de Productos Médicos**

- **Estado**: Finalizado

- **Repositorios:**
[BackEnd](https://github.com/ProyectoIntegradorG4/backend)

- **Colección de postman para probar el experimento:** [Colección Postman](https://app.getpostman.com/join-team?invite_code=2728f21e13b34202b10d82f8f13f453896e881a0a658f1a775566e450ff05109&target_code=7504702449a1c4cf0765f9edeb4ef59f)

- **Resultados Finales**: [Descripción de resultados finales]

- **Evidencias**: Proceso 50 K registros en Local con Docker

| Microservico | Tiempo | Imagen de evidencia                                               | 
|--------------|--------|-------------------------------------------------------------------|
| De carga     | 9.53 s|<img width="1065" height="653" alt="250 K Registros - carga" src="https://github.com/user-attachments/assets/7a94514b-0fe5-4680-8b37-5497b7b7733f" />|
| De validación| 14.88 s|<img width="1068" height="665" alt="50 K  validacion" src="https://github.com/user-attachments/assets/2aed86e5-197f-43da-bad7-445b8144961b" />|
| De insercción| 7.95 s|<img width="1065" height="548" alt="50 k inser" src="https://github.com/user-attachments/assets/821ce410-5cc9-46f5-8887-f9162db450f1" />|

- **Evidencias**: Proceso 250 K registros en AWS

#### **Experimento 2: [Nombre del experimento]**
- **Resultados Finales**: [Descripción de resultados finales]
- **Evidencias**: [Lista de evidencias]


### **2.2. Análisis de resultados indicando si se cumplieron o no las hipótesis de diseño (10 puntos)**

## **Informe del Experimento 1 : Carga Masiva de Productos Médicos – MediSupply**

### **Resultados con carga en local de 50 K - implementada en Docker** 

**Hipótesis de diseño:**  

Si implementamos un pipeline basado en microservicios Python, con orquestación serverless (Lambdas) y paridad local con Docker, y conectividad a Aurora PostgreSQL para staging y consolidación, entonces podremos procesar cargas masivas de productos médicos (≥ 50,000 filas) cumpliendo los objetivos de disponibilidad, latencia, escalabilidad y trazabilidad, con errores ≤ 0.1% y DLQ=0.  

**Tácticas Aplicadas**

- Uso de funciones safe_float y safe_int para normalización de datos.

- Validación de campos críticos: sku, name, category, import_id, unit_price, expiration_date, cold_chain_required.

- Captura de errores en tabla products_stg_errors para filas inválidas sin detener el flujo.

- Idempotencia mediante import_id para evitar inserciones duplicadas.

- Procesamiento parcial: solo los registros validados se insertan en la tabla final products y se marcan como processed en products_stg.


**Cumplimiento:**  

- La hipótesis se cumple parcialmente para el volumen de prueba de 50,000 registros.  
- El sistema ingirió, validó e insertó correctamente los registros con tiempos aceptables:  
  - **Carga en microservicio de ingesta:** 50,000 filas en 9.53 s → ~5,250 filas/s  
  - **Validación:** 50,000 filas en 14.88 s → ~3,360 filas/s  
  - **Inserción en tabla final:** 33,268 registros en 7.95 s → ~4,180 filas/s  
- Se mantiene la idempotencia y la trazabilidad por `import_id` y `SHA256`.


**Resultados del Experimento**

| Microservicio | Registros procesados | Tiempo (s) | Observaciones |
|---------------|-------------------|------------|---------------|
| Cargue        | 50,000            | 9.53       | CSV cargado correctamente, validación preliminar de campos completada |
| Validator     | 50,000            | 14.88      | 33,268 válidos, 16,732 inválidos. Errores registrados en tabla `products_stg_errors` |
| Inserción     | 33,268            | 7.95       | Inserción en tabla `products` exitosa. Registros validados marcados como procesados en `products_stg` |

**Gráfica de Distribución de Productos Validados vs Inválidos:**

Productos Validados: ██████████████████████████████ 33,268

Productos Inválidos: ██████████████ 16,732


**Análisis de Resultados**

- Tiempos de procesamiento: Todos los microservicios superan la meta mínima de 12,500 filas/min (~208 filas/s) para volúmenes de prueba de 50k, con latencia baja por fila.

- Errores: ~33% de registros inválidos principalmente por requerimiento de cadena de frío y fechas de expiración; correctamente aislados y trazados.

- Escalabilidad: Con 50k registros, el sistema muestra capacidad de paralelismo y manejo de carga; proyectable a 250k registros con ajuste de concurrencia y lotes en Aurora.

- Disponibilidad: Servicio estable sin interrupciones durante las pruebas.

- Trazabilidad: Cada fila tiene import_id único; errores y resultados validados pueden ser auditados.


### **Resultados con carga en local de 250 K - implementada en AWS** 

### Diagrama de arquitectura

flowchart LR
    subgraph VPC ["MediSupply VPC"]
        direction TB
        subgraph PublicSubnet ["Subred Pública"]
            APIGW[API Gateway]
            Internet["Internet"]
        end

        subgraph PrivateSubnet ["Subred Privada"]
            LambdaCarga[Lambda: CargaMicroservice]
            LambdaVal[Lambda: ValidatorMicroservice]
            LambdaUpsert[Lambda: UpserterMicroservice]
            AuroraDB[(Aurora PostgreSQL)]
            NatGW[NAT Gateway]
        end
    end

    Internet --> APIGW
    APIGW --> LambdaCarga
    APIGW --> LambdaVal
    APIGW --> LambdaUpsert

    LambdaCarga --> AuroraDB
    LambdaVal --> AuroraDB
    LambdaUpsert --> AuroraDB

    LambdaCarga -->|CloudWatch Logs| LogsCW[CloudWatch]
    LambdaVal -->|CloudWatch Logs| LogsCW
    LambdaUpsert -->|CloudWatch Logs| LogsCW


## **Informe del Experimento 2 : XXXXXXXX – MediSupply**

- **Cumplimiento**: [Descripción del cumplimiento]
- **Hipótesis de diseño**: [Descripción del impacto]
- **Resultado**: [Estado resultados]


## **3. Documento de arquitectura ajustado (20 puntos)**

### **3.1. Modelos de arquitectura y diseño ajustados conforme a los resultados de experimentación**

#### **Ajustes Confirmados por Experimentación**
- **[Ajuste 1]**: [Descripción del ajuste]
- **[Ajuste 2]**: [Descripción del ajuste]
- **[Ajuste 3]**: [Descripción del ajuste]
- **[Ajuste 4]**: [Descripción del ajuste]
- **[Ajuste 5]**: [Descripción del ajuste]

#### **Ajustes Adicionales Identificados**
- **[Ajuste Adicional 1]**: [Descripción del ajuste]
- **[Ajuste Adicional 2]**: [Descripción del ajuste]
- **[Ajuste Adicional 3]**: [Descripción del ajuste]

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
|------------|--------|-------------|-----|-------|-----------|--------------|
| HU-MOV-001 | Ingreso App Móvil | Como Usuario de la app móvil, quiero loguearme para acceder a la información | 5 | 15 | Alta | Ninguna |
| HU-WEB-013 | Login App Web | Como Usuario de la app Web quiero loguearme | 5 | 15 | Alta | Ninguna |
| HU-MOV-007 | Registro Cliente | Como Cliente Institucional quiero registrarme en la app móvil | 8 | 24 | Alta | HU-MOV-001 |
| HU-WEB-001 | Registro Proveedores | Como Administrador de Compras quiero registrar proveedores | 5 | 15 | Media | HU-WEB-013 |
| HU-WEB-003 | Carga Producto Individual | Como Administrador de Compras quiero cargar productos individualmente | 5 | 15 | Alta | HU-WEB-001|
| HU-WEB-004 | Carga de productos masivos | Como Administrador de comparas quiero cargar producto médicos de manera masiva | 8 | 24| Alta| HU-WEB-003|
| HU-WEB-006 | Registro Vendedores | Como Administrador de Ventas quiero registrar vendedores | 3 | 12 | Alta | HU-WEB-013 |

**Total horas Sprint 1:** 120 h

**Nota**: este sprint muestra más de la capacidad del equipo, pero algunas HU ya se adelantaron en los experimentos, solo sería reinarlas. 

---

## Sprint 2 (2 semanas – 96 h capacidad total del equipo)

| HU         | Nombre | Descripción | PHU | Horas | Prioridad | Dependencias |
|------------|--------|-------------|-----|-------|-----------|--------------|
| HU-MOV-002 | Consulta Clientes | Como Gerente de Cuenta quiero consultar clientes asignados | 5 | 15 | Media | HU-MOV-001, HU-MOV-007 |
| HU-MOV-004 | Registro Visita Cliente | Como Gerente de Cuenta quiero registrar visitas | 3 | 9 | Media | HU-MOV-002 |
| HU-MOV-005 | Creación Pedidos en Línea | Como Gerente de Cuenta quiero crear pedidos en línea | 5 | 15 | Media | HU-MOV-004 |
| HU-MOV-008 | Creación de Pedido | Como Cliente Institucional quiero crear pedidos | 5 | 15 | Media | HU-MOV-007 |
| HU-WEB-011 | Consulta Productos en Bodegas | Como Supervisor de Inventario quiero consultar productos en bodegas | 5 | 15 | Alta | HU-WEB-003 |
| HU-WEB-004 | Carga Productos Masiva | Como Administrador de Compras quiero cargar productos masivamente | 8 | 24 | Alta | HU-WEB-003 |
| HU-WEB-008 | Creación Planes de Venta | Como Administrador de Ventas quiero crear planes de venta | 5 | 7 | Baja | HU-WEB-006 |

**Total horas Sprint 2:** 96 h

---

## Sprint 3 (3 semanas – 144 h capacidad total del equipo)

| HU         | Nombre | Descripción | PHU | Horas | Prioridad | Dependencias |
|------------|--------|-------------|-----|-------|-----------|--------------|
| HU-WEB-012 | Generación Rutas Entrega | Como Supervisor de Logística quiero generar rutas óptimas | 8 | 24 | Media | HU-MOV-005, HU-WEB-011 |
| HU-MOV-003 | Consulta Ruta Visitas | Como Gerente de Cuenta quiero consultar ruta de visitas por fecha | 8 | 24 | Baja | HU-MOV-002, HU-WEB-012 |
| HU-MOV-006 | Cargar Evidencia Foto/Video | Como Gerente de Cuenta quiero cargar evidencia y comentario | 8 | 24 | Baja | HU-MOV-004 |
| HU-MOV-009 | Consulta Estado Pedidos | Como Cliente Institucional quiero consultar estado de pedidos | 3 | 9 | Baja | HU-MOV-008 |
| HU-MOV-010 | Consulta Entregas Programadas | Como Cliente Institucional quiero consultar entregas | 3 | 9 | Baja | HU-MOV-008 |
| HU-WEB-010 | Consulta Reportes Vendedores | Como Supervisor de Ventas quiero consultar reportes | 5 | 15 | Baja | HU-WEB-008 |
| HU-WEB-014 | Sistema Autenticación | Como Administrador quiero un sistema de autenticación | 5 | 15 | Alta | HU-WEB-013 |
| HU-WEB-015 | Sistema Autorización | Como Administrador quiero un sistema de autorización | 5 | 15 | Alta | HU-WEB-014 |
| HU-WEB-002 | Listado Proveedores | Como Administrador de Compras quiero consultar proveedores | 3 | 9 | Baja | HU-WEB-001 |
| HU-WEB-005 | Lista de Productos | Como Administrador de Compras quiero consultar listado de productos | 3 | 9 | Baja | HU-WEB-003 |
| HU-WEB-007 | Listar Vendedores | Como Administrador de Ventas quiero consultar vendedores | 3 | 9 | Baja | HU-WEB-006 |

**Total horas Sprint 3:** 144 h

**Notas generales:**

- Las dependencias entre HU se respetan estrictamente para asegurar que cada funcionalidad requerida por el proyecto esté disponible de manera incremental.
- Se priorizó la funcionalidad crítica y cumplimiento de los requisitos de calidad, asegurando que las funcionalidades esenciales estén implementadas en los primeros sprints.
- Cada sprint maximiza la capacidad del equipo, respetando las horas disponibles por persona y por sprint.
- **Compromiso de entrega:** 112 PUH en total, respetando capacidad de desarrollo real; cualquier tiempo adicional disponible se podrá usar para abordar más historias si se considera viable.

### **4.2. Versión inicial del detalle de historias de usuario refinadas para el Sprint 1 del Proyecto II (10 puntos)**


# Sprint 1 – Detalle de Historias de Usuario (Versión inicial)

**Duración:** 2 semanas  
**Capacidad del equipo:** 96 h  
**Objetivo:** Funcionalidad básica de acceso, registro de usuarios y carga inicial de datos críticos.

---

## HU-MOV-001 – Ingreso App Móvil
**Como:** Usuario de la app móvil  
**Quiero:** Loguearme  
**Para:** Tener acceso a la información  

**Detalles:**
- PHU: 5  
- Horas: 15  
- Prioridad: Alta  
- Dependencias: Ninguna  
- **Criterios de Aceptación:**  
  1. Usuario puede ingresar con credenciales válidas.  
  2. Mensaje de error para credenciales incorrectas.  
  3. Acceso al dashboard tras login.  
  4. Tiempo de respuesta < 3s.  
  5. Soporta hasta 100 usuarios concurrentes.

---

## HU-WEB-013 – Login App Web
**Como:** Usuario de la app web  
**Quiero:** Loguearme  
**Para:** Acceder a funcionalidades administrativas  

**Detalles:**
- PHU: 5  
- Horas: 15  
- Prioridad: Alta  
- Dependencias: Ninguna  
- **Criterios de Aceptación:**  
  1. Validación de usuario y contraseña.  
  2. Mensaje de error para credenciales inválidas.  
  3. Acceso a página principal.  
  4. Control de acceso por roles.

---

## HU-MOV-007 – Registro Cliente
**Como:** Cliente institucional  
**Quiero:** Registrarme en la app móvil  
**Para:** Acceder a servicios de autogestión y pedidos  

**Detalles:**
- PHU: 8  
- Horas: 24  
- Prioridad: Alta  
- Dependencias: HU-MOV-001  
- **Criterios de Aceptación:**  
  1. Registro de nombre, NIT, dirección y contacto.  
  2. Validación automática de NIT.  
  3. Confirmación de registro exitoso.  
  4. Información disponible para futuras consultas.

---

## HU-WEB-001 – Registro Proveedores
**Como:** Administrador de Compras  
**Quiero:** Registrar proveedores  
**Para:** Mantener portafolio actualizado para adquisiciones  

**Detalles:**
- PHU: 5  
- Horas: 15  
- Prioridad: Media  
- Dependencias: HU-WEB-013  
- **Criterios de Aceptación:**  
  1. Registro de nombre, NIT, país y contacto.  
  2. Validación de campos obligatorios.  
  3. Confirmación de registro exitoso.  
  4. Proveedor disponible en listado.

---

## HU-WEB-003 – Carga Producto Individual
**Como:** Administrador de Compras  
**Quiero:** Cargar productos individualmente  
**Para:** Mantener catálogo actualizado de productos  

**Detalles:**
- PHU: 5  
- Horas: 15  
- Prioridad: Alta  
- Dependencias: HU-WEB-001  
- **Criterios de Aceptación:**  
  1. Registro de nombre, código, categoría, unidad, precio y condiciones de almacenamiento.  
  2. Validación de campos obligatorios y SKU único.  
  3. Confirmación visual de carga.  
  4. Producto disponible en inventario.

---

## HU-WEB-004 – Carga Productos Masiva
**Como:** Administrador de Compras  
**Quiero:** Cargar productos médicos de manera masiva  
**Para:** Mantener un catálogo actualizado de productos disponibles  

**Detalles:**
- PHU: 8  
- Horas: 24  
- Prioridad: Alta  
- Dependencias: HU-WEB-003  
- **Criterios de Aceptación:**  
  1. Posibilidad de cargar múltiples productos desde archivo CSV/Excel.  
  2. Validación de cada registro antes de su inclusión.  
  3. Confirmación de carga exitosa con reporte de errores si existen.  
  4. Productos disponibles en inventario inmediatamente después de la carga.  
  5. Tiempo de carga optimizado (< 3 segundos por lote inicial de prueba).

---

## HU-WEB-006 – Registro Vendedores
**Como:** Administrador de Ventas  
**Quiero:** Registrar vendedores  
**Para:** Gestionar la fuerza comercial  

**Detalles:**
- PHU: 3  
- Horas: 12  
- Prioridad: Alta  
- Dependencias: HU-WEB-013  
- **Criterios de Aceptación:**  
  1. Registro de nombre, correo, teléfono y región.  
  2. Validación de campos obligatorios.  
  3. Confirmación de registro.  
  4. Vendedor disponible para asignación y consultas.



## **5. Plan de trabajo y tablero (10 puntos)**

[Tablero de Actividades](https://uniandes-team-4.atlassian.net/jira/core/projects/PIDA/board?filter=&groupBy=status)<br>
[Tablero de HU](https://uniandes-team-4.atlassian.net/jira/software/projects/ECS/boards/1)

## **6. Showcase (10 puntos)**
- [ ] [Evidencia del showcase]
- [ ] [Evidencia del showcase]
- [ ] [Evidencia del showcase]
- [ ] [Evidencia del showcase]
- [ ] [Evidencia del showcase]
- [ ] [Evidencia del showcase]
