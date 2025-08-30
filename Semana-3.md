# Semana 3 - Escenarios de Calidad e Historias de Usuario

## **1. Hoja de trabajo escenarios de calidad (20 puntos)**

### **1.1. Se incluyen al menos dos escenarios de calidad por cada atributo de calidad definido (20 puntos)**

#### **Atributo de Calidad: Latencia**

**Escenario 1: Generación de rutas de entrega**
- **Título del Escenario**: Cálculo óptimo de rutas de entrega con restricciones de productos
- **Fuente del Estímulo**: Usuario de MediSupply
- **Estímulo**: Solicitud de generación de rutas de entrega para vehículos con productos de cadena de frío
- **Artefacto**: Módulo de planificación de rutas del sistema
- **Respuesta**: El sistema calcula la ruta óptima automáticamente considerando restricciones de tipo de producto
- **Medida de la Respuesta**: En menos de 3 segundos el 99.95% de las veces
- **Ambiente**: En operación normal del sistema

**Escenario 2: Carga masiva de catálogos**
- **Título del Escenario**: Procesamiento rápido de carga de productos médicos
- **Fuente del Estímulo**: Usuario de MediSupply
- **Estímulo**: Carga de catálogo de productos (individual y masiva)
- **Artefacto**: Módulo de gestión de productos del sistema
- **Respuesta**: El sistema procesa y registra la información de productos en el inventario
- **Medida de la Respuesta**: En menos de 3 segundos el 99.95% de las veces
- **Ambiente**: En operación normal del sistema

**Escenario 3: Localización de productos en bodega**
- **Título del Escenario**: Búsqueda instantánea de ubicación de productos
- **Fuente del Estímulo**: Encargado de bodega
- **Estímulo**: Orden de preparación de pedido de un hospital
- **Artefacto**: Sistema de gestión de inventarios y localización
- **Respuesta**: El sistema muestra la ubicación exacta del producto para agilizar la preparación
- **Medida de la Respuesta**: Con una respuesta del sistema en menos de 1 segundo el 99.95% de las veces
- **Ambiente**: Durante la preparación de pedidos para cumplir entrega en menos de 24 horas

**Escenario 4: Registro de clientes institucionales**
- **Título del Escenario**: Validación automática y registro instantáneo de instituciones
- **Fuente del Estímulo**: Cliente institucional registrándose por primera vez
- **Estímulo**: Ingreso de datos básicos con número de identificación tributaria
- **Artefacto**: Módulo de registro de clientes institucionales con validación automática
- **Respuesta**: El sistema valida automáticamente el número de identificación tributaria y crea la cuenta activa inmediatamente
- **Medida de la Respuesta**: Con un tiempo menor a 1 segundo y el 99.95% de las veces
- **Ambiente**: Durante el proceso de auto-registro de nuevos clientes institucionales

**Escenario 5: Consulta de estado de pedidos**
- **Título del Escenario**: Consulta instantánea de estado de pedidos críticos
- **Fuente del Estímulo**: Cliente institucional
- **Estímulo**: Consulta del estado de un pedido de medicamentos desde aplicación móvil
- **Artefacto**: Sistema de gestión de pedidos y seguimiento
- **Respuesta**: El sistema muestra de inmediato el estado del pedido (recibido, en preparación, en tránsito, entregado o devuelto)
- **Medida de la Respuesta**: Con tiempo de respuesta menor a 1 segundo y el 99.95% de las veces
- **Ambiente**: Durante la planificación de cirugías y tratamientos que dependen de la llegada oportuna de insumos

#### **Atributo de Calidad: Disponibilidad**

**Escenario 1: Acceso durante horarios comerciales**
- **Título del Escenario**: Acceso continuo al sistema durante jornada laboral
- **Fuente del Estímulo**: Gerente de cuenta
- **Estímulo**: Ingreso al sistema en horario comercial desde dispositivo móvil
- **Artefacto**: Sistema completo de MediSupply
- **Respuesta**: El sistema permite ingresar sin interrupciones ni fallos para crear pedidos
- **Medida de la Respuesta**: Con una disponibilidad mínima mensual del 99.95%
- **Ambiente**: Durante horarios comerciales y jornada laboral

**Escenario 2: Funcionalidad de localización crítica**
- **Título del Escenario**: Operatividad continua de localización de productos
- **Fuente del Estímulo**: Usuario encargado de logística
- **Estímulo**: Necesidad de localizar un producto en bodega para preparar despacho
- **Artefacto**: Módulo de localización de productos en bodega de la aplicación web
- **Respuesta**: La funcionalidad de localización está operativa sin interrupción
- **Medida de la Respuesta**: En una disponibilidad superior o igual al 99.95% dentro del horario comercial
- **Ambiente**: Durante horario comercial con sistema desplegado en alta disponibilidad

#### **Atributo de Calidad: Escalabilidad**

**Escenario 1: Carga concurrente normal**
- **Título del Escenario**: Mantenimiento de operaciones bajo carga concurrente
- **Fuente del Estímulo**: Administrador de bodega
- **Estímulo**: 100 usuarios acceden de forma simultánea al sistema
- **Artefacto**: Sistema completo de MediSupply
- **Respuesta**: Todas las operaciones críticas funcionan normalmente
- **Medida de la Respuesta**: Manteniendo tiempos de respuesta menores a 3 segundos el 99.95% de las veces
- **Ambiente**: Sistema en condiciones normales de operación

**Escenario 2: Escalamiento geográfico**
- **Título del Escenario**: Escalamiento por expansión a nuevos países
- **Fuente del Estímulo**: Administrador del sistema
- **Estímulo**: Apertura de operaciones en un nuevo país con aumento de usuarios
- **Artefacto**: Sistema completo de MediSupply
- **Respuesta**: El sistema sigue respondiendo rápido sin afectar la experiencia de usuario
- **Medida de la Respuesta**: Soportando 100 usuarios concurrentes por país y con una disponibilidad del 99.95%
- **Ambiente**: Durante expansión geográfica y crecimiento de base de usuarios

**Escenario 3: Procesamiento masivo de pedidos**
- **Título del Escenario**: Procesamiento continuo durante campañas sanitarias
- **Fuente del Estímulo**: Múltiples hospitales y gerentes de cuenta
- **Estímulo**: Registro de múltiples pedidos simultáneos durante campañas sanitarias
- **Artefacto**: Módulo de procesamiento de pedidos
- **Respuesta**: El sistema procesa todos los pedidos de manera continua con confirmación inmediata
- **Medida de la Respuesta**: Con capacidad de procesar 100 pedidos por minuto de forma sostenida, sin pérdida de pedidos ni retrasos de confirmación el 99.95% de las veces
- **Ambiente**: Durante campañas sanitarias con demanda aumentada y 150 gerentes de cuenta generando órdenes concurrentemente

#### **Atributo de Calidad: Usabilidad**

**Escenario 1: Accesibilidad para usuarios con movilidad reducida**
- **Título del Escenario**: Navegación accesible mediante teclado
- **Fuente del Estímulo**: Usuario con movilidad reducida
- **Estímulo**: Navegación de la aplicación usando solo el teclado para acceder a formularios
- **Artefacto**: Interfaz de usuario de la aplicación web
- **Respuesta**: El foco es visible permitiendo completar tareas sin depender del mouse
- **Medida de la Respuesta**: Aplicando los estándares de accesibilidad WCAG 2.1 AA en el 100% de los casos
- **Ambiente**: Durante operación normal del sistema por usuarios con necesidades especiales

**Escenario 2: Soporte multilenguaje**
- **Título del Escenario**: Interfaz completamente traducida por idioma seleccionado
- **Fuente del Estímulo**: Administrador de laboratorio
- **Estímulo**: Ingreso al sistema y selección del idioma inglés
- **Artefacto**: Interfaz de usuario de la aplicación web
- **Respuesta**: Todos los menús, botones y mensajes se muestran en inglés
- **Medida de la Respuesta**: Mostrando traducciones completas en el 100% de las pantallas el 100% de las veces
- **Ambiente**: Durante operación normal con personal que maneja idioma inglés

#### **Atributo de Calidad: Seguridad**

**Escenario 1: Control de acceso y autenticación**
- **Título del Escenario**: Autenticación segura y validación de roles
- **Fuente del Estímulo**: Usuario del sistema web y/o móvil
- **Estímulo**: Inicio de sesión para cargar proveedores, consultar inventario o gestionar pedidos
- **Artefacto**: Módulo de autenticación y autorización del sistema
- **Respuesta**: Se requiere autenticación y validación por rol antes de permitir visualizar o modificar información
- **Medida de la Respuesta**: Prevención del 100% de accesos no autorizados o con privilegios indebidos
- **Ambiente**: Durante acceso a datos confidenciales y operaciones críticas

**Escenario 2: Creación controlada de cuentas**
- **Título del Escenario**: Validación y auditoría en creación de cuentas
- **Fuente del Estímulo**: Administrador de sistema
- **Estímulo**: Intento de creación de cuentas nuevas de vendedores/usuarios
- **Artefacto**: Módulo de gestión de usuarios y auditoría
- **Respuesta**: Todo intento de creación de cuentas requiere validación y registro en auditoría
- **Medida de la Respuesta**: Garantizando que solo usuarios verificados operen con privilegios correctos el 100% de las veces
- **Ambiente**: Durante creación de cuentas ante posibles intentos de creación de cuentas falsas o privilegiadas

#### **Atributo de Calidad: Integridad**

**Escenario 1: Protección de datos en operaciones críticas**
- **Título del Escenario**: Mecanismos de integridad en escritura y actualización
- **Fuente del Estímulo**: Usuario autorizado
- **Estímulo**: Registro o modificación de pedidos, ubicaciones de producto o datos de clientes
- **Artefacto**: Sistema de gestión de datos y trazabilidad
- **Respuesta**: Cada operación es protegida por mecanismos de integridad
- **Medida de la Respuesta**: Garantizando que ningún dato sea cambiado de forma inadvertida, maliciosa o sin trazabilidad el 100% de las veces
- **Ambiente**: Durante operaciones críticas con riesgo de errores o ataques que alteren información crítica

**Escenario 2: Trazabilidad y evidencia antirepudio**
- **Título del Escenario**: Evidencia irrefutable de acciones del sistema
- **Fuente del Estímulo**: Auditor o supervisor
- **Estímulo**: Revisión del historial de pedidos y registros
- **Artefacto**: Sistema de auditoría y trazabilidad
- **Respuesta**: Las acciones sobre el sistema son irrefutables, manteniendo evidencias (timestamp, usuario)
- **Medida de la Respuesta**: Evitando el repudio y asegurando la integridad y trazabilidad de todas las operaciones el 100% de las veces
- **Ambiente**: Durante auditorías ante posibles intentos de negar acciones previas o manipular evidencias

#### **Atributo de Calidad: Confidencialidad**

**Escenario 1: Aislamiento de sesiones en alta concurrencia**
- **Título del Escenario**: Protección de datos en procesamiento concurrente
- **Fuente del Estímulo**: Administrador
- **Estímulo**: Procesamiento de consultas o carga masiva de catálogos, productos y clientes
- **Artefacto**: Sistema de gestión de sesiones y acceso a datos
- **Respuesta**: El sistema garantiza el aislamiento de cada sesión
- **Medida de la Respuesta**: Evitando la exposición de información privada y obtención de privilegios no autorizados el 100% de las veces
- **Ambiente**: En condiciones de alta concurrencia con riesgo de acceso cruzado a datos

**Escenario 2: Restricción de acceso a datos por usuario**
- **Título del Escenario**: Control de acceso a información por rol/institución
- **Fuente del Estímulo**: Gerente de cuenta
- **Estímulo**: Consulta de reportes de ventas e inventario
- **Artefacto**: Módulo de reportes y control de acceso
- **Respuesta**: El sistema muestra solamente los datos asignados al usuario/institución
- **Medida de la Respuesta**: Protegiendo la confidencialidad de información comercial y médica, evitando acceso a datos de otras instituciones el 100% de las veces
- **Ambiente**: Durante operación normal con múltiples instituciones en el sistema

**Escenario 3: Cifrado de información crítica**
- **Título del Escenario**: Protección mediante cifrado de datos sensibles
- **Fuente del Estímulo**: Encargado de bodega o representante comercial
- **Estímulo**: Consulta de ubicación o estado de productos y pedidos
- **Artefacto**: Sistema de comunicación y almacenamiento de datos
- **Respuesta**: Todos los datos son transmitidos y almacenados cifrados (TLS)
- **Medida de la Respuesta**: Evitando la exposición o fuga de información privada por interceptación o acceso no autorizado el 100% de las veces
- **Ambiente**: Durante transmisión y almacenamiento de información que revela inventarios, clientes y patrones de compra

---

## **2. Documento con historias de usuario (alto nivel funcional y detalladas arquitectura) en la plataforma seleccionada. Priorización. (50 puntos)**

### **2.3. Se realiza la priorización de las historias según la importancia (10 puntos)**
[Listado de Historias de Usuario con priorización](https://github.com/ProyectoIntegradorG4/MediSupplyG4/wiki/Historias_Usuario)

### **2.4. Se define la capacidad del grupo en términos de puntos de historia por semana (10 puntos)**
- **Capacidad del equipo**: 16 puntos de historia por semana
- **Velocidad promedio**: 4 puntos por desarrollador por semana
- **Capacidad total del equipo**: 112 puntos de historia por las 7 semanas
  

## **3. Documento de estrategia de pruebas (6 puntos) **
[Estrategia de pruebas S3.pdf](https://github.com/user-attachments/files/21959864/Estrategia.de.pruebas.S3.pdf)

## **4. Definición de frameworks y ambientes (4 puntos)**

### **4.1. Se define el framework para pruebas (1 punto)**
- **Framework de Pruebas:** Para asegurar eficiencia y control de costos, se selecciona un conjunto consolidado de herramientas que pueden ejecutarse principalmente en entornos locales. El framework base para el backend es **pytest**, que ofrece integración nativa con FastAPI para pruebas unitarias, de integración y funcionales. Para pruebas end-to-end en el frontend se emplea **Cypress** para la web y **Jest con React Testing Library** para la aplicación móvil en React Native.

### **4.2. Se define el framework para el componente web, alineado con test e internacionalización (1 punto)**
- **Framework Web:** Se opta por un stack moderno basado en **React 18** con **TypeScript** para garantizar tipado estricto y manejabilidad del código, lo que es fundamental ante la sensibilidad del dominio médico. Para la internacionalización se utiliza **react-i18next**, que permite administrar traducciones específicas para cada país objetivo (Colombia, Perú, Ecuador, México), incluyendo terminología regulatoria y formatos regionales de fecha y moneda.
  **Componentes principales:**
  - **React 18:** Aprovecha características concurrentes para una experiencia de usuario fluida y reactiva bajo cargas variables.
  - **TypeScript:** Facilita la detección temprana de errores relacionados con datos clínicos o transaccionales sensibles.
  - **react-i18next:** Soporta estrategias de internacionalización avanzadas adaptadas a la regulación médica regional.
 - **Testing:** 
  - **Jest** para pruebas unitarias de componentes React.
  - **React Testing Library** para tests de comportamiento centrados en el usuario.
  - **Cypress** para pruebas end-to-end del flujo crítico, garantizando cumplimiento de tiempos y funcionalidades.

### **4.3. Se define el framework para el componente móvil, alineado con test e internacionalización (1 punto)**
**Framework Móvil:** El desarrollo móvil se realiza con **React Native (versión 0.72)** bajo el flujo gestionado de **Expo**, que facilita la integración rápida de módulos nativos como cámara, geolocalización y notificaciones, esenciales para el monitoreo y la logística médica en terreno.

**Componentes principales:**
- **React Native 0.72:** Brinda soporte multiplataforma para iOS y Android con código compartido.
- **Expo SDK:** Simplifica la gestión de dependencias y despliegues, acelerando el ciclo de desarrollo.
- **react-i18next:** Permite una internacionalización coherente con el frontend web, sosteniendo terminologías médicas uniformes para cada país.
- **AsyncStorage:** Soporta persistencia local para garantizar funcionamiento offline en entornos hospitalarios con conectividad irregular.
- **React Navigation:** Implementa una navegación optimizada y accesible acorde a los flujos de trabajo.
- **Testing:**
  - **Jest** para pruebas unitarias de lógica y componentes.

### **4.4. Se define el ambiente cloud para backend, herramientas para test (1 punto)**
- **Ambiente Cloud:** Se propone desplegar la plataforma backend en AWS con un esquema basado en servicios administrados que garantizan alta disponibilidad y escalabilidad, incluyendo:
  - **Amazon ECS (Fargate):** Orquestación de contenedores para los microservicios desarrollados en FastAPI, permitiendo escalado automático y despliegue continuo.
  - **Amazon RDS (PostgreSQL):** Base de datos relacional con configuración multi-AZ para resiliencia y performance.
  - **Amazon ElastiCache (Redis):** Caché distribuida que mejora la latencia en consultas frecuentes, vital para operaciones en cadena de frío.
  - **Amazon API Gateway:** Entrada unificada para las APIs, con capacidades integradas de seguridad, limitación de tráfico y monitoreo.

- **Framework Backend:** Se selecciona Python con FastAPI para el desarrollo del backend, dada su capacidad para construir APIs RESTful de alto rendimiento con soporte nativo para programación asíncrona.
  **Componentes principales:**
  - **FastAPI:** Framework web ASGI de alto rendimiento, ideal para aplicaciones con alta concurrencia.
  - **Pydantic:** Validación y serialización de datos para mantener la integridad y seguridad.
  - **Uvicorn:** Servidor ASGI eficiente para correr la aplicación.
  - **SQLAlchemy:** ORM para manejo eficiente de bases de datos PostgreSQL.
  - **Alembic:** Migraciones de esquema para mantener consistencia de la base de datos.
  - **pytest:** Framework principal para pruebas unitarias, de integración y funcionales.
  - **httpx:** Cliente HTTP asíncrono para de endpoints API.
  - **pytest-cov:** Herramienta para reportes de cobertura.

- **Herramientas de Test**: 
  - **pytest:** Framework principal para todas las pruebas en backend, soportando testing unitario, integración y funcional con capacidades asincrónicas.
  - **Jest:** Para pruebas unitarias de frontend web y móvil, permitiendo testing rápido y cobertura basada en JavaScript.
  - **Cypress:** Motor principal de pruebas end-to-end para la aplicación web, ejecutándose localmente para control y eficiencia.
  - **OWASP ZAP (versión community):** Para análisis básico de seguridad DAST, ejecutable localmente para detectar vulnerabilidades comunes.
  - **SonarQ:** Para análisis de seguridad y calidad del código en el backend, abarca análisis estático, calidad y vulnerabilidades, compatible con pipelines locales de CI/CD.
  - **pytest-cov:** Herramienta para generación de informes de cobertura, asegurando el cumplimiento de los estándares de calidad.

  **CICD y DevOps:**
  - **GitHub Actions** con el fin de integrar las pruebas dentro del ciclo de desarrollo.
  - **Docker** facilita la coherencia del ambiente de desarrollo, testing y producción, garantizando replicabilidad.
  - **Docker Compose:** Para orquestar el ambiente de testing local que incluye el backend, bases de datos y servicios auxiliares.

## **5. Plan de trabajo y tablero (10 puntos)**
[Tablero de Actividades](https://uniandes-team-4.atlassian.net/jira/core/projects/PIDA/board?filter=&groupBy=status)<br>
[Tablero de HU](https://uniandes-team-4.atlassian.net/jira/software/projects/ECS/boards/1)


