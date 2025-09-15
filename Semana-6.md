# Semana 6 - Ejecución de Experimentos y Prototipos

## **1. Avance de la ejecución de los experimentos de arquitectura sobre validación de ASR (30 puntos)**

### **1.1. Avance en la ejecución de los experimentos que se realizaron para la validación de los ASR (15 puntos)**

#### **Experimento 1: Validación de Carga Masiva de Productos Médicos**
- **Estado**: En progreso

- **Repositorios:**
[BackEnd](https://github.com/ProyectoIntegradorG4/backend)

- **Colección de postman para probar el experimento**

[Colección Postman](https://app.getpostman.com/join-team?invite_code=2728f21e13b34202b10d82f8f13f453896e881a0a658f1a775566e450ff05109&target_code=7504702449a1c4cf0765f9edeb4ef59f)

- **Actividades Realizadas**: 
    * Diseño de microservicios en Python para ingestión y validación de productos.
    * Configuración local de pruebas con Docker para paridad con AWS.    
    * Desarrollo de validaciones de idempotencia por sha256_file + hash_key.
    * Captura y aislamiento de filas con errores (products_stg.errors) para trazabilidad.

- **Actividades Pendientes**: 

   * Despliegue completo en AWS con integración de API Gateway y Aurora Serverless v2.
   * Ajuste de configuración de Lambdas: memoria, concurrencia y manejo de cuotas de servicio.
   * Implementación del pipeline básico S3 → Step Functions (Map) → Lambdas → Aurora.
   * Desarrollo del Frontend en React/TypeScript con integración con APIs
   * Validación de métricas de latencia, throughput y disponibilidad bajo cargas ≥250K filas.
   * Implementación de alertas y dashboards CloudWatch completos.

#### **Experimento 2: Validación de Registro de Clientes Institucionales desde APP Móvil con Validación NIT**
- **Estado**: En progreso

- **Repositorios:**

[BackEnd](https://github.com/ProyectoIntegradorG4/backend)

[FrontEnd Movil](https://github.com/ProyectoIntegradorG4/MediSupplyMovilApp)

- **Documentación del experimento:**

[Experimento Registro Clientes](ExperimentoRegistroClientesInstitucionales)

[Vista Arquitectura Registro Clientes](VistasArquitecturaRegistroClientes)

- **Actividades Realizadas**: 
    * Diseño de arquitectura de microservicios para registro de clientes institucionales con validación NIT.
    * Desarrollo de formulario React Native con 4 campos (nombre, correo, NIT, contraseña) para registro móvil.
    * Implementación User Validation contra tabla Usuarios.
    * Implementación Nit Service contra tabla InstitucionesAsociadas.
    * Implementación de caché Redis para optimización de consultas NIT frecuentes.
    * Configuración de base de datos PostgreSQL con tablas Usuarios e InstitucionesAsociadas para lista blanca NIT.
    * Pruebas de usabilidad en dispositivos móviles reales (Android/iOS).


- **Actividades Pendientes**: 
   * Implementación de User Management Service con validación integrada contra tabla InstitucionesAsociadas.
   * Integracion completa de la aplicación móvil React Native con Expo SDK a Backend User Management Service.
   * Configuración de API Gateway con autenticación JWT y rate limiting.
   * Validación de métricas de latencia <1 segundo para registro con validación NIT.
   * Implementación de Audit Service para trazabilidad de registros.
   * Pruebas de concurrencia con 10 usuarios simultáneos.


### **1.2. Avance del análisis de resultados y justificación de las decisiones de diseño frente a los ASR, indicando aquellas decisiones que merecen ser corregidas y/o revisadas. (15 puntos)**

## **Experimento 1: Validación de Carga Masiva de Productos Médicos**

#### **ASR 1: Disponibilidad y resiliencia del pipeline de carga masiva**
- **Resultado del Experimento**: 
    * Pipeline local funciona con paridad Docker, procesando lotes de hasta 50K filas de prueba
    * Idempotencia y manejo de duplicados garantizados mediante unique_key y hashes.
    * Trazabilidad end-to-end asegurada con import_id y logs correlacionados.

- **Decisión de Diseño**: 
    * Mantener arquitectura serverless en AWS: S3 + Lambda + Step Functions + Aurora Serverless v2.
    * Exponer microservicios mediante API Gateway y preparar frontend para monitoreo.
    * Paridad local opcional con Docker para desarrollo y pruebas rápidas.

- **Justificación**: 
    * Permite procesar volúmenes grandes de datos sin retrabajo manual y asegura cumplimiento regulatorio y trazabilidad.
    * Cumple los ASRs críticos: disponibilidad ≥ 99.95%, latencia ≤ 2 s para consultas, escalabilidad controlada, integración con sistemas móviles y logísticos, y observabilidad completa.

- **Acciones de Mejora**: 
   * Desplegar y validar completamente en AWS para verificar desempeño real (250K filas / ≤20 min).
   * Ajustar memoria y concurrencia de Lambdas según métricas de throughput y costos.
   * Implementar panel de monitoreo y alertas en Frontend con React/TypeScript.
   * Revisar límites de Aurora, locks y índices para optimizar COPY y UPSERT paginado.
   * Evaluar métricas de errores y DLQ bajo carga completa, garantizar DLQ=0.

## **Experimento 2: **

#### **ASR 1: [Descripción del ASR]**
- **Resultado del Experimento**: [Descripción del resultado]
- **Decisión de Diseño**: [Descripción de la decisión]
- **Justificación**: [Descripción de la justificación]
- **Acciones de Mejora**: [Lista de acciones de mejora]


## **2. Avances del prototipo versión web/móvil (40 puntos)**

### **2.1. Avance de la versión web que incluye navegación a la funcionalidad definida (15 puntos)**

#### **Funcionalidades Implementadas**
- **[Funcionalidad 1]**: [Descripción de la funcionalidad]
- **[Funcionalidad 2]**: [Descripción de la funcionalidad]
- **[Funcionalidad 3]**: [Descripción de la funcionalidad]
- **[Funcionalidad 4]**: [Descripción de la funcionalidad]
- **[Funcionalidad 5]**: [Descripción de la funcionalidad]

#### **Navegación Implementada**
- **[Elemento de Navegación 1]**: [Descripción del elemento]
- **[Elemento de Navegación 2]**: [Descripción del elemento]
- **[Elemento de Navegación 3]**: [Descripción del elemento]
- **[Elemento de Navegación 4]**: [Descripción del elemento]

#### **Estado de Implementación**
- **Frontend**: [Porcentaje] completado
- **Integración con APIs**: [Porcentaje] completado
- **Testing**: [Porcentaje] completado

### **2.2. Avance de la versión móvil que incluye navegación sobre la funcionalidad definida (15 puntos)**

#### **Funcionalidades Implementadas**
- **[Funcionalidad 1]**: [Descripción de la funcionalidad]
- **[Funcionalidad 2]**: [Descripción de la funcionalidad]
- **[Funcionalidad 3]**: [Descripción de la funcionalidad]
- **[Funcionalidad 4]**: [Descripción de la funcionalidad]
- **[Funcionalidad 5]**: [Descripción de la funcionalidad]

#### **Navegación Implementada**
- **[Design System](https://www.figma.com/design/XyYELf0pRZBwut9XyN2GDQ/Dise%C3%B1o-Base?node-id=1-2&t=wL6LEGgAvHHJfOI4-1)**: Elementos básicos, componentes reutilizables, definición de íconos, tipografía y gama de colores.
- **[Navegación Web](https://www.figma.com/design/XyYELf0pRZBwut9XyN2GDQ/Dise%C3%B1o-Base?node-id=1-3&t=wL6LEGgAvHHJfOI4-1)**: Avances de la primera semana de la Navegación del componente Web
- **[Navegación Web](https://www.figma.com/design/XyYELf0pRZBwut9XyN2GDQ/Dise%C3%B1o-Base?node-id=0-1&t=wL6LEGgAvHHJfOI4-1)**: Avances de la primera semana de la Navegación del Componente Mobile

#### **Estado de Implementación**
- **UI/UX**: [Porcentaje] completado
- **Funcionalidades Core**: [Porcentaje] completado
- **Integración con Backend**: [Porcentaje] completado

### **2.3. Implementación de condiciones de usabilidad (Accesibilidad, Localización, Internacionalización) (10 puntos)**

#### **Accesibilidad (WCAG 2.1 AA)**
- **[Aspecto de Accesibilidad 1]**: [Descripción de la implementación]
- **[Aspecto de Accesibilidad 2]**: [Descripción de la implementación]
- **[Aspecto de Accesibilidad 3]**: [Descripción de la implementación]
- **[Aspecto de Accesibilidad 4]**: [Descripción de la implementación]

#### **Localización**
- **[Aspecto de Localización 1]**: [Descripción de la implementación]
- **[Aspecto de Localización 2]**: [Descripción de la implementación]
- **[Aspecto de Localización 3]**: [Descripción de la implementación]
- **[Aspecto de Localización 4]**: [Descripción de la implementación]

#### **Internacionalización**
- **[Aspecto de Internacionalización 1]**: [Descripción de la implementación]
- **[Aspecto de Internacionalización 2]**: [Descripción de la implementación]
- **[Aspecto de Internacionalización 3]**: [Descripción de la implementación]
- **[Aspecto de Internacionalización 4]**: [Descripción de la implementación]

## **3. Documento de arquitectura ajustado (10 Puntos)**

### **3.1. Modelos de arquitectura y diseño ajustados conforme a los resultados de experimentación**
- **Ajuste 1**: [Descripción del ajuste]
- **Ajuste 2**: [Descripción del ajuste]
- **Ajuste 3**: [Descripción del ajuste]
- **Ajuste 4**: [Descripción del ajuste]
- **Ajuste 5**: [Descripción del ajuste]

## **4. Plan de trabajo y tablero (10 puntos)**

[Tablero de Actividades](https://uniandes-team-4.atlassian.net/jira/core/projects/PIDA/board?filter=&groupBy=status)<br>
[Tablero de HU](https://uniandes-team-4.atlassian.net/jira/software/projects/ECS/boards/1)

## **5. Video con evidencias (10 puntos)**

