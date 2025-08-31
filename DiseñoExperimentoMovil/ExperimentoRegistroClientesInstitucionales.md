# Diseño de experimento

---

# Experimento de Registro de Clientes Institucionales desde APP Móvil con Validación de Lista Blanca

## Propósito del experimento

Validar la implementación de un sistema de registro de clientes institucionales desde APP Móvil desarrollada en React Native que integre validación automática de identificación tributaria contra una lista blanca precargada, con gestión automática de roles y cumplimiento de atributos de calidad críticos: latencia (<1 segundo), seguridad (autenticación y autorización) y usabilidad (interfaz intuitiva). El experimento busca probar la viabilidad técnica de React Native para este dominio crítico en la aplicación, considerando que ningún integrante del equipo tiene experiencia previa en esta tecnología.

## Resultados esperados

- **Técnico**: Demostrar que React Native puede cumplir los requisitos de latencia (<1 segundo) para registro y validación requeridas.
- **Funcional**: Implementar un flujo de registro que valide automáticamente contra lista blanca y asigne rol de cliente institucional.
- **Arquitectónico**: Validar que la integración con microservicios backend funciona eficientemente desde React Native.
- **Usabilidad**: Confirmar que la interfaz es intuitiva para usuarios de instituciones de salud sin capacitación técnica.
- **Seguridad**: Implementar autenticación segura y control de acceso basado en roles.

## Recursos requeridos

**Software:**
- React Native 0.72 con Expo SDK
- Visual Studio Code con extensiones React Native
- Node.js 18+, npm/yarn
- Android Studio (emuladores Android)
- Xcode (simuladores iOS - opcional)

**Backend y Servicios:**
- FastAPI (Python) para microservicios
- PostgreSQL para base de datos
- Redis para caché
- Docker para contenedores

**Hardware:**
- Dispositivos móviles Android/iOS para pruebas reales
- Máquinas de desarrollo con 16GB RAM mínimo

<!--
**Librerías específicas:**
- React Navigation para navegación
- AsyncStorage para persistencia local
- Axios para comunicación HTTP
- react-hook-form para manejo de formularios
- React Native Paper para componentes UI
-->

## Elementos de arquitectura involucrados

**ASR Asociados:**
- **Latencia** (Escenario 4): Registro de clientes institucionales con validación automática en <1 segundo 99.95% de las veces
- **Seguridad** (Escenario 2): Creación controlada de cuentas con validación y auditoría 100% de las veces
- **Usabilidad** (Escenario 2): Interfaz intuitiva y multilenguaje

**Elementos de Arquitectura:**
- **Vista Funcional**: Microservicio de gestión de usuarios, microservicio de validación tributaria
- **Vista de Información**: Flujo de datos entre app móvil, API Gateway y servicios backend
- **Vista de Despliegue**: Aplicación móvil React Native, contenedores de microservicios
- **Vista de Concurrencia**: Procesamiento asíncrono de validaciones tributarias

**Puntos de Sensibilidad:**
- Tiempo de respuesta de validación de NIT
- Capacidad de React Native para manejar validación en tiempo real
- Seguridad en transmisión y almacenamiento de datos tributarios
- Usabilidad del formulario de registro para usuarios no técnicos

## Esfuerzo estimado

**Total**: 32 horas hombre (8 horas por integrante)
- Desarrollo React Native: 16 horas
- Desarrollo microservicios backend: 8 horas  
- Integración y pruebas: 6 horas
- Documentación y análisis de resultados: 2 horas

---

# Hipótesis de diseño

React Native con Expo puede implementar efectivamente un sistema de registro de clientes institucionales que cumpla con los requisitos de latencia (<1 segundo), seguridad (validación automática contra lista blanca) y usabilidad (interfaz intuitiva) en el dominio de suministros médicos, sin requerir experiencia previa significativa del equipo en la tecnología.

# Punto de sensibilidad

**Principal**: Tiempo de respuesta del proceso completo de registro y validación de NIT contra lista blanca desde la aplicación móvil React Native hasta los microservicios backend.

**Secundarios**: 
- Facilidad de desarrollo para equipo sin experiencia en React Native
- Calidad de experiencia de usuario en dispositivos móviles reales
- Robustez de la validación de seguridad y gestión de roles

# Historia de arquitectura asociada

**HU-MOBILE-003**: Como cliente institucional que se registra por primera vez, quiero que el sistema valide automáticamente mi número de identificación tributaria contra una lista blanca precargada y me asigne el rol de cliente institucional, para poder acceder a las funcionalidades de creación de pedidos sin intervención manual.

# Nivel de incertidumbre

**Alto** - Ningún integrante del equipo tiene experiencia previa con React Native, y los requisitos de latencia y seguridad son críticos para el dominio de suministros médicos.

---

# Estilos de Arquitectura asociados al experimento

**Microservicios**: Separación de responsabilidades entre gestión de usuarios, validación tributaria y auditoría.

**Cliente-Servidor**: Aplicación móvil React Native como cliente, microservicios FastAPI como servidores.

**Capas**: Separación entre presentación (React Native UI), lógica de negocio (validación y gestión de roles) y persistencia (PostgreSQL).

# Análisis (Atributos de calidad que favorece y desfavorece)

**Favorece:**
- **Latencia**: Comunicación directa HTTP/REST entre móvil y microservicios
- **Usabilidad**: React Native permite UI nativa con desarrollo JavaScript familiar
- **Modificabilidad**: Microservicios permiten cambios independientes en validación tributaria
- **Portabilidad**: React Native despliega en iOS y Android con mismo código

**Desfavorece:**
- **Seguridad**: Aplicación móvil como cliente puede ser menos segura que web
- **Disponibilidad**: Dependencia de conectividad móvil para validación en tiempo real
- **Performance**: Overhead de React Native vs desarrollo nativo puro

---

# Tácticas de Arquitectura asociadas al experimento

**Latencia:**
- Caché local de validaciones recientes con AsyncStorage
- Compresión de payloads HTTP
- Validación asíncrona no bloqueante de UI

**Seguridad:**
- Autenticación basada en JWT con refresh tokens
- Validación de entrada en cliente y servidor
- Comunicación HTTPS obligatoria
- Sanitización de datos de entrada

**Usabilidad:**
- Validación en tiempo real con feedback inmediato
- Mensajes de error claros y específicos
- Indicadores de progreso durante validación
- Formularios con validación incremental

---

# Listado de componentes (Microservicios) involucrados en el experimento

| Microservicio | Propósito y comportamiento esperado | Tecnología Asociada |
| --- | --- | --- |
| **API Gateway** | Enrutamiento de peticiones, autenticación JWT, rate limiting | FastAPI + Nginx |
| **User Management Service** | Gestión de registro, roles y perfiles de usuarios institucionales | FastAPI + SQLAlchemy + PostgreSQL |
| **Tax Validation Service** | Validación de NIT contra lista blanca, consultas a servicios externos | FastAPI + Redis Cache + PostgreSQL |
| **Audit Service** | Registro de eventos de seguridad, trazabilidad de acciones | FastAPI + PostgreSQL |
| **Mobile App** | Interfaz de usuario, formularios de registro, gestión de estado local | React Native + Expo + AsyncStorage |

---

# Listado de conectores involucrados en el experimento

| Conector | Comportamiento deseado en el experimento | Tecnología Asociada |
| --- | --- | --- |
| **HTTP/REST API** | Comunicación entre móvil y API Gateway con latencia <1 segundo | Axios + JSON |
| **Database Connector** | Acceso a datos de usuarios y lista blanca con transacciones ACID | SQLAlchemy + PostgreSQL |
| **Cache Connector** | Almacenamiento temporal de validaciones para mejorar latencia | Redis Client + JSON |
| **Local Storage** | Persistencia local de datos de sesión y caché en móvil | AsyncStorage + React Native |

---

| Tecnología asociada con el experimento (Desarrollo, infraestructura, almacenamiento) | Justificación |
| --- | --- |
| **Lenguajes de programación** - JavaScript/TypeScript, Python | JavaScript para React Native (requerido), Python para microservicios (equipo familiarizado) |
| **Plataforma de despliegue** - Docker + Local/AWS | Contenedores para microservicios, desarrollo local inicial |
| **Bases de datos** - PostgreSQL, Redis | PostgreSQL para datos persistentes ACID, Redis para caché de latencia |
| **Herramientas de análisis** - React Native Flipper, FastAPI Profiler | Debugging y análisis de performance específicos para el stack |
| **Librerías** - Expo SDK, React Navigation, Axios, SQLAlchemy | Expo acelera desarrollo móvil, otras son estándar para stack elegido |
| **Frameworks de desarrollo** - React Native + Expo, FastAPI | React Native objetivo del experimento, FastAPI para APIs rápidas |

---

# Distribución de actividades por integrante

| Integrante | Tareas a realizar | Esfuerzo Estimado |
| --- | --- | --- |
| **Julio César Forero** | Configuración React Native + Expo, desarrollo componentes UI de registro, integración con APIs | 8 horas |
| **Luz Stella Ochoa** | Desarrollo User Management Service, implementación validación de roles y lista blanca | 8 horas |
| **Wilson Aponte** | Desarrollo Tax Validation Service, implementación de caché Redis, estrategia de testing | 8 horas |
| **Juan Pablo Rodriguez** | Configuración API Gateway, Audit Service, orquestación de microservicios, documentación | 8 horas |
