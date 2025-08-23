# Semana 3 - Escenarios de Calidad y Historias de Usuario

## **1. Hoja de trabajo escenarios de calidad (20 puntos)**

### **1.1. Se incluyen al menos dos escenarios de calidad por cada requisito definido (20 puntos)**

#### **Requisito 1: Tiempo de respuesta < 3 segundos para operaciones críticas**
- **Escenario 1**: **Como** usuario de MediSupply **cuando** solicito la generación de rutas de entrega para los vehículos **dado que**  se debe considerar restricciones de tipo de producto como cadenas de frio **quiero** que el sistema calcule la ruta optima automáticamente **para** garantizar entregas eficientes y seguras. **Esto debe suceder** en menos de 3 segundos y el 99.95% de las veces.

- **Escenario 2**: **Como** usuario de MediSupply **cuando** realizo la carga de un catálogo **dado que** el sistema debe soportar registros individuales y masivos **quiero** que el sistema procese y registre la información de forma rápida **para** garantizar que los productos estén disponibles en el inventario. **Esto debe suceder** en menos de 3 segundos el 99.95% de las veces.

#### **Requisito 2: Disponibilidad del 99.95% durante horarios comerciales**
- **Escenario 1**: **Como** gerente de cuenta **cuando** ingreso al sistema en horario comercial  desde el dispositivo móvil **dado que** el servicio debe estar en línea durante la jornada laboral **quiero** poder ingresar sin interrupciones ni fallos **para** poder crear en el sistema mis pedidos. **Esto debe suceder** con una disponibilidad mínima mensual del 99.95%

- **Escenario 2**: **Como** usuario encargado de logística en MediSupply en la aplicación WEB **cuando** necesito localizar un producto en bodega para preparar un despacho durante horario comercial **dado que** esta consulta es crítica para la operación y el sistema está desplegado en alta disponibilidad, **quiero** que la funcionalidad de localización de productos en bodega esté operativa y si interrupción **para** garantizar la continuidad del alistamiento y las entregas sin retrasos. **Esto debe suceder** en una disponibilidad superior o igual al 99.95% dentro del horario comercial.

#### **Requisito 3: Soporte para hasta 100 usuarios concurrentes**
- **Escenario 1**: **Como** administrador de bodega **cuando** 100 usuarios accedan de forma simultanea al sistema **dado** que el sistema se encuentra en condiciones normales **quiero que** todas las operaciones críticas funcionen normalmente **para** garantizar la operación sin interrupciones. **Esto debe suceder** manteniendo tiempos de respuesta menores a 3 segundos el 99.95% de las veces.

- **Escenario 2**: **Como** administrador del sistema, **cuando** se abren operaciones en un nuevo país, **dado que** aumenta el número de usuarios, **quiero** que el sistema siga respondiendo rápido, **para** no afectar la experiencia de usuario. **Esto debe suceder** soportando 100 usuarios concurrentes por país y con una disponibilidad del 99.95%.

#### **Requisito 4: Cumplimiento de estándares WCAG 2.1 AA e interfaz intuitiva y multilenguaje**
- **Escenario 1**: **Como** usuario con movilidad reducida **Cuando** navego la aplicación usando solo el teclado **dado que** necesito acceder a formularios **quiero** que el foco sea visible  **para** completar mis tareas sin depender del mouse. **Esto debe suceder** aplicando los estándares de accesibilidad WCAG 2.1 AA.

- **Escenario 2**: **Como** administrador de un laboratorio, **cuando** ingreso al sistema y selecciono el idioma inglés, **dado que** parte de mi personal maneja ese idioma, **quiero** que todos los menús, botones y mensajes se muestren en inglés, **para** operar el sistema sin necesidad de traducción adicional. **Esto debe suceder** mostrando traducciones completas en el 100% de las pantallas el el 100% de las veces que ingrese al sistema.

#### **Requisito 5: Localización de productos en bodega menor o igual a 1 segundo**
- **Escenario 1**: **Como** encargado de bodega, **cuando** recibo la orden de preparación del pedido de un hospital, **dado que** el producto debe localizarse rápidamente para cumplir la promesa de entrega en menos de 24 horas, **quiero** que el sistema me muestre la ubicación exacta del producto, **para** recogerlo de inmediato y agilizar la preparación. **Esto debe suceder** con una respuesta del sistema en menos de 1 segundo el 99.95% de las veces.

- **Escenario 2**: **Como** usuario encargado de bodega, **cuando** recibo un lote nuevo de medicamentos que debo almacenar, **dado que** necesito ubicar los espacios disponibles y evitar duplicar referencias en distintas zonas, **quiero** consultar en el sistema la ubicación actual de ese producto, **para** colocar el nuevo lote en la misma sección y mantener el orden del inventario. **Esto debe suceder** en menos de 1 minuto garantizando que el 99.95% de las consultas se devuelvan en la ubicación correcta.

#### **Requisito 6: Registro y carga inicial de datos en menos de 1 segundo**
- **Escenario 1**: **Como** gerente de cuenta de MediSupply, **cuando** ingreso un nuevo hospital a la plataforma, **dado que** debo caracterizarlo con nivel de atención, especialidad y la ubicación, **quiero** que el sistema registre y guarde la información en tiempo real, **para** que el hospital quede habilitado de inmediato para hacer pedidos. **Esto debe suceder** en menos de 1 segundo y el 99.95% de las veces.

- **Escenario 2**: **Como** cliente institucional que se registra por primera vez, **cuando**  cuando ingreso mis datos básico, **dado que** el sistema debe validar automáticamente el número de identificación tributaria, **quiero** que si el número es válido, mi cuenta quede creada y activa inmediatamente, **para** poder iniciar a crear pedidos sin intervención de un agente de un agente de cuenta. **Esto debe suceder** con un tiempo menor a 1 segundo y el 99.95% de las veces.

#### **Requisito 7: Respuesta a consultas de estado en menos de 1 segundo**
- **Escenario 1**: **Como** cliente institucional, **cuando** consulto en la aplicación móvil el estado de un pedido de medicamentos, **dado que** se debe planear cirugías y tratamientos que dependen de la llegada oportuna de los insumos, **quiero** que el sistema me muestre de inmediato si el pedido está recibido, en preparación, en tránsito, entregado o devuelto, **para** poder coordinar recursos clínicos y evitar suspensiones de procedimientos.  **Esto debe suceder** con tiempo de respuesta menor a 1 segundo y el 99.95% de las veces que se realice la consulta.

- **Escenario 2**: **Como** gerente de cuenta de MediSupply, **cuando** estoy en visita con una clínica o consulto desde la aplicación móvil el estado de un pedido previo realizado por dicha institución, **dado que** necesito dar información precisa al cliente para mantener su confianza, **quiero** que el sistema me devuelva el estado del pedido, **para** brindar  respuestas rápidas. **Esto debe suceder** contiempo de respuesta menor a 1 segundo y el 99.95% de las veces que se realice la consulta.

#### **Requisito 8: Procesamiento de 100 pedidos por minuto**
- **Escenario 1**: **Como** cliente institucional, **cuando** múltiples hospitales realizan pedidos simultáneamente, **dado que** la demanda aumenta en campañas sanitarias, **quiero** que los pedidos sean procesados, **para** garantizar la disponibilidad de insumos. **Esto debe suceder** soportando 100 pedidos por minuto durante 1 hora.

- **Escenario 2**: **Como** gerente de cuenta de MediSupply, **cuando** registro múltiples pedidos en línea desde la aplicación móvil durante mis visitas hospitalarias, **dado que** los 150 gerentes de cuenta pueden estar generando órdenes de forma concurrente, **quiero** que el sistema procese todos los pedidos de manera continua, **para** garantizar que los hospitales y clínicas reciban confirmación inmediata de sus órdenes. **Esto debe suceder** con capacidad de procesar 100 pedidos por minuto de forma sostenida, sin perdida de pedidos ni retrasos de confirmación el 99.95% de las veces.

#### **Requisito 9: Control de acceso y autenticación

- **Escenario 1**: Autenticación y control de roles
**Como** usuario del sistema web y/o Movil,  
**cuando** inicio sesión para cargar proveedores, consultar inventario o gestionar pedidos,  
**dado que** el acceso involucra datos confidenciales y operaciones críticas,  
**quiero** que se requiera autenticación y validación por rol antes de permitirme visualizar o modificar información,  
**para** prevenir el acceso no autorizado o por usuarios que intenten obtener privilegios indebidos.

- **Escenario 2**: Creación de cuentas controlada
**Como** administrador de sistema,  
**cuando** se intenten crear cuentas nuevas de vendedores/usuarios,  
**dado que** un atacante puede intentar crear cuentas falsas o privilegiadas,  
**quiero** que todo intento de creación de cuentas requiera validación y registro en auditoría,  
**para** garantizar que sólo usuarios verificados puedan operar en el sistema con los privilegios correctos.


## 2. Protección de datos sensibles en tránsito y reposo

### Escenario 1: Cifrado de información crítica
**Como** encargado de bodega o representante comercial,  
**cuando** consulto la ubicación o estado de productos y pedidos,  
**dado que** esta información puede revelar inventarios, clientes y patrones de compra,  
**quiero** que todos los datos sean transmitidos y almacenados cifrados (TLS y cifrado de base de datos),  
**para** evitar la exposición o fuga de información privada por interceptación o acceso no autorizado.

### Escenario 2: Auditoría y anonimización de logs
**Como** auditor o responsable de seguridad,  
**cuando** reviso logs de acceso y acciones sobre productos, clientes y pedidos,  
**dado que** estos logs pueden contener datos sensibles,  
**quiero** que sólo usuarios con rol de auditoría puedan consultar estos registros y que los datos personales aparezcan anonimizados,  
**para** asegurarse de que la consulta/el reporte no exponga información confidencial innecesaria.

---

## 3. Integridad de datos en operaciones críticas

### Escenario 1: Protección de escritura y actualización
**Como** usuario autorizado,  
**cuando** registro o modifica pedidos, ubicaciones de producto o datos de clientes,  
**dado que** errores o ataques pueden intentar alterar información crítica,  
**quiero** que cada operación sea protegida por mecanismos de integridad (hash de la transacción, firma digital, registro inmutable de auditoría),  
**para** poder garantizar que ningún dato fue cambiado de forma inadvertida, maliciosa o sin trazabilidad.

### Escenario 2: Evidencia y trazabilidad antirepudio
**Como** auditor o supervisor,  
**cuando** reviso el historial de pedidos y registros,  
**dado que** un usuario podría negar acciones previas o manipular evidencias,  
**quiero** que las acciones sobre el sistema sean irrefutables, manteniendo evidencias (timestamp, usuario, hash),  
**para** evitar el repudio y asegurar la integridad y trazabilidad de todas las operaciones.

---

## 4. Prevención de exposición de datos en acciones concurrentes o masivas

### Escenario 1: Aislamiento y auditoría de sesiones
**Como** administrador,  
**cuando** el sistema procesa consultas o carga masiva de catálogos, productos y clientes,  
**dado que** en condiciones de alta concurrencia hay riesgo de acceso cruzado a datos,  
**quiero** que el sistema garantice el aislamiento de cada sesión y audite los intentos de acceso cruzado,  
**para** evitar la exposición de información privada y la obtención de privilegios no autorizados.

### Escenario 2: Restricción de consultas y reportes
**Como** gerente de cuenta,  
**cuando** consulto reportes de ventas e inventario,  
**dado que** el sistema debe mostrar solamente los datos asignados a mi usuario/institución,  
**quiero** que no pueda acceder, ni por error ni por diseño, a los datos de otras instituciones,  
**para** proteger la confidencialidad de la información comercial y médica.

---

## 5. Verificación de integridad tras restauraciones y fallos

### Escenario 1: Comprobación post-restauración
**Como** responsable de TI,  
**cuando** ocurre una restauración desde backup o recuperación ante falla,  
**dado que** pueden presentarse alteraciones o pérdidas de consistencia,  
**quiero** que el sistema verifique la integridad de toda la información restaurada (comprobando hashes, registros de auditoría, consistencia cruzada),  
**para** garantizar que la información sensible, comercial y médica no fue corrompida ni alterada.

### Escenario 2: Registro de historiales y cambios
**Como** auditor,  
**cuando** se detectan diferencias entre copias de inventario, clientes y pedidos antes/después de una restauración de datos,  
**dado que** una acción maliciosa podría intentar borrar evidencias,  
**quiero** que el sistema registre toda restauración y cambio, asociando usuario, fecha y huella digital del registro,  
**para** poder verificar el historial completo de modificaciones y evitar el repudio de acciones tras un incidente.

---

## 6. Monitoreo y alerta ante intentos de acceso/modificación no autorizados

### Escenario 1: Alerta ante acceso indebido
**Como** responsable de seguridad,  
**cuando** un usuario intenta acceder a registros fuera de sus permisos,  
**dado que** esto puede indicar intento de suplantación o de obtención de privilegios,  
**quiero** que el sistema genere alertas automáticas, bloquee la acción y registre el evento en un log de seguridad,  
**para** prevenir exposición de información y ataques.

### Escenario 2: Validación y alerta por cambios masivos
**Como** usuario autorizado,  
**cuando** realizo cambios masivos en registros críticos,  
**dado que** una mala práctica o ataque puede alterar información sensible,  
**quiero** que el sistema valide la consistencia post-cambios y genere alertas si se detectan anomalías,  
**para** detectar intentos de manipulación y asegurar la integridad de datos.

---

## **2. Documento con historias de usuario (alto nivel funcional y detalladas arquitectura) en la plataforma seleccionada. Priorización. (50 puntos)**

### **2.1. Se incluyen las historias de usuario web y móvil para el proyecto (15 puntos)**

#### **Componente Web**
- **HU-W1**: [Historia de usuario web]
- **HU-W2**: [Historia de usuario web]
- **HU-W3**: [Historia de usuario web]

#### **Componente Móvil**
- **HU-M1**: [Historia de usuario móvil]
- **HU-M2**: [Historia de usuario móvil]
- **HU-M3**: [Historia de usuario móvil]

### **2.2. Se detallan las historias de arquitectura (15 puntos)**

#### **Arquitectura de Seguridad**
- **HU-A1**: [Historia de arquitectura]
- **HU-A2**: [Historia de arquitectura]
- **HU-A3**: [Historia de arquitectura]

#### **Arquitectura de Integración**
- **HU-A4**: [Historia de arquitectura]
- **HU-A5**: [Historia de arquitectura]

### **2.3. Se realiza la priorización de las historias según la importancia (10 puntos)**

#### **Prioridad ALTA (Must Have)**
- [Lista de historias de prioridad alta]

#### **Prioridad MEDIA (Should Have)**
- [Lista de historias de prioridad media]

#### **Prioridad BAJA (Could Have)**
- [Lista de historias de prioridad baja]

### **2.4. Se define la capacidad del grupo en términos de puntos de historia por semana (10 puntos)**
- **Capacidad del equipo**: [Número] puntos de historia por semana
- **Velocidad promedio**: [Número] puntos por desarrollador por semana
- **Distribución por componente**:
  - Web: [Número] puntos/semana ([Número] desarrolladores)
  - Móvil: [Número] puntos/semana ([Número] desarrolladores)
  - Backend: [Número] puntos/semana ([Número] desarrolladores)

## **3. Documento de estrategia de pruebas (6 puntos)**

### **3.1. El documento incluye componentes a probar (2 puntos)**
- **Frontend Web**: [Componentes a probar]
- **Aplicación Móvil**: [Componentes a probar]
- **Backend**: [Componentes a probar]

### **3.2. El documento incluye alcance de las pruebas (unitarias, módulo, integrales) (2 puntos)**
- **Pruebas Unitarias**: [Herramientas y alcance]
- **Pruebas de Integración**: [Herramientas y alcance]
- **Pruebas de Sistema**: [Herramientas y alcance]

### **3.3. El documento incluye tipos de pruebas (manuales, automáticas, rendimiento, usabilidad, seguridad, internacionalización) (2 puntos)**
- **Pruebas Manuales**: [Tipos de pruebas manuales]
- **Pruebas Automáticas**: [Tipos de pruebas automáticas]
- **Pruebas de Rendimiento**: [Herramientas y alcance]
- **Pruebas de Usabilidad**: [Tipos de pruebas de usabilidad]
- **Pruebas de Seguridad**: [Herramientas y alcance]
- **Pruebas de Internacionalización**: [Tipos de pruebas de internacionalización]

## **4. Definición de frameworks y ambientes (4 puntos)**

### **4.1. Se define el framework para pruebas (1 punto)**
- **Framework de Pruebas:** Para asegurar eficiencia y control de costos, se selecciona un conjunto consolidado de herramientas que pueden ejecutarse principalmente en entornos locales. El framework base para el backend es **pytest**, que ofrece integración nativa con FastAPI para pruebas unitarias, de integración y funcionales. Para pruebas end-to-end en el frontend se emplea **Cypress** para la web y **Detox** para la aplicación móvil en React Native. Esta combinación permite una cobertura completa y adaptable a las diferentes capas del sistema, sin incurrir en costos adicionales por infraestructura externa.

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
  - **MSW (Mock Service Worker)** para la simulación controlada de APIs durante pruebas y desarrollo.
  - **axe-core** para pruebas automatizadas de accesibilidad.

### **4.3. Se define el framework para el componente móvil, alineado con test e internacionalización (1 punto)**
**Framework Móvil:** El desarrollo móvil se realiza con **React Native (versión 0.72)** bajo el flujo gestionado de **Expo**, que facilita la integración rápida de módulos nativos como cámara, geolocalización y notificaciones, esenciales para el monitoreo y la logística médica en terreno.

**Componentes principales:**
- **React Native 0.72:** Brinda soporte multiplataforma para iOS y Android con código compartido.
- **Expo SDK:** Simplifica la gestión de dependencias y despliegues, acelerando el ciclo de desarrollo.
- **react-i18next:** Permite una internacionalización coherente con el frontend web, sosteniendo terminologías médicas uniformes para cada país.
- **AsyncStorage:** Soporta persistencia local para garantizar funcionamiento offline en entornos hospitalarios con conectividad irregular.
- **React Navigation:** Implementa una navegación optimizada y accesible acorde a los flujos de trabajo de personal de salud.
- **Testing:**
  - **Jest** para pruebas unitarias de lógica y componentes.
  - **Detox** para pruebas end-to-end en simuladores locales, cubriendo funcionalidades críticas como geolocalización y captura de evidencias mediante cámara.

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
  - **SQLAlchemy / Tortoise ORM:** ORM para manejo eficiente de bases de datos PostgreSQL.
  - **Alembic:** Migraciones de esquema para mantener consistencia de la base de datos.
  - **pytest:** Framework principal para pruebas unitarias, de integración y funcionales.
  - **httpx:** Cliente HTTP asíncrono para pruebas de endpoints API.
  - **pytest-cov:** Herramienta para reportes de cobertura.

- **Herramientas de Test**: 
  - **pytest:** Framework principal para todas las pruebas en backend, soportando testing unitario, integración y funcional con capacidades asincrónicas.
  - **Jest:** Para pruebas unitarias de frontend web y móvil, permitiendo testing rápido y cobertura basada en JavaScript.
  - **Cypress:** Motor principal de pruebas end-to-end para la aplicación web, ejecutándose localmente para control y eficiencia.
  - **Detox:** Herramienta líder para pruebas automáticas end-to-end en React Native, versátil para ejecutar localmente en simuladores.
  - **Postman:** Para pruebas de carga y estrés, permite ejecutar colecciones de pruebas de APIs y realizar pruebas de rendimiento.
  - **OWASP ZAP (versión community):** Para análisis básico de seguridad DAST, ejecutable localmente para detectar vulnerabilidades comunes.
  - **SonarQ:** Para análisis de seguridad y calidad del código en el backend, abarca análisis estático, calidad y vulnerabilidades, compatible con pipelines locales de CI/CD.
  - **pytest-cov:** Herramienta para generación de informes de cobertura, asegurando el cumplimiento de los estándares de calidad.

  **CICD y DevOps:**
  - **GitHub Actions** con el fin de integrar las pruebas dentro del ciclo de desarrollo.
  - **Docker** facilita la coherencia del ambiente de desarrollo, testing y producción, garantizando replicabilidad.
  - **Docker Compose:** Para orquestar el ambiente de testing local que incluye el backend, bases de datos y servicios auxiliares.

## **5. Plan de trabajo y tablero (10 puntos)**
- [ ] [Tarea del plan de trabajo]
- [ ] [Tarea del plan de trabajo]
- [ ] [Tarea del plan de trabajo]
- [ ] [Tarea del plan de trabajo]
- [ ] [Tarea del plan de trabajo]

## **6. Showcase (10 puntos)**
- [ ] [Evidencia del showcase]
- [ ] [Evidencia del showcase]
- [ ] [Evidencia del showcase]
- [ ] [Evidencia del showcase]
- [ ] [Evidencia del showcase]
- [ ] [Evidencia del showcase]
