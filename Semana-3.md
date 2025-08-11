# Semana 3 - Escenarios de Calidad y Historias de Usuario

## **1. Hoja de trabajo escenarios de calidad (20 puntos)**

### **1.1. Escenarios de calidad por requisito (20 puntos)**

#### **Requisito 1: Tiempo de respuesta máximo de 3 segundos para operaciones críticas**
- **Escenario 1**: Un vendedor consulta el inventario disponible en tiempo real durante una visita al cliente. El sistema debe responder en menos de 3 segundos para mostrar productos, cantidades y precios actualizados.
- **Escenario 2**: Un cliente institucional crea un pedido urgente de medicamentos críticos. El sistema debe procesar la transacción y confirmar disponibilidad en menos de 3 segundos.

#### **Requisito 2: Disponibilidad del sistema del 99.5% durante horarios comerciales**
- **Escenario 1**: Durante el horario comercial (8:00 AM - 6:00 PM), el sistema debe estar disponible para procesar pedidos, consultas de inventario y gestión de clientes sin interrupciones.
- **Escenario 2**: En caso de mantenimiento programado, el sistema debe notificar con anticipación y programar la actividad en horarios de baja demanda.

#### **Requisito 3: Soporte para hasta 1000 usuarios concurrentes**
- **Escenario 1**: Durante campañas de ventas masivas, 500 vendedores móviles y 500 clientes web deben poder acceder simultáneamente sin degradación del rendimiento.
- **Escenario 2**: El sistema debe escalar automáticamente para manejar picos de tráfico durante eventos sanitarios o emergencias.

#### **Requisito 4: Cumplimiento de estándares WCAG 2.1 AA y multiidioma**
- **Escenario 1**: Un usuario con discapacidad visual debe poder navegar por el sistema usando lectores de pantalla y navegación por teclado.
- **Escenario 2**: Un cliente en México debe poder cambiar el idioma a español mexicano y ver precios en pesos mexicanos.

## **2. Documento con historias de usuario (50 puntos)**

### **2.1. Historias de usuario web y móvil para el proyecto (15 puntos)**

#### **Componente Web - Gestión de Inventario**
- **HU-W1**: Como gerente de inventario, quiero consultar el stock disponible en todas las bodegas para tomar decisiones de reposición.
- **HU-W2**: Como operador de bodega, quiero registrar entradas y salidas de productos para mantener el inventario actualizado.
- **HU-W3**: Como supervisor logístico, quiero generar reportes de movimientos de inventario para análisis de tendencias.

#### **Componente Móvil - Fuerza Comercial**
- **HU-M1**: Como vendedor, quiero consultar el inventario disponible en tiempo real durante visitas a clientes.
- **HU-M2**: Como gerente de cuenta, quiero registrar visitas y observaciones clínicas con evidencia fotográfica.
- **HU-M3**: Como representante de ventas, quiero crear pedidos directamente desde la aplicación móvil.

### **2.2. Historias de arquitectura detalladas (15 puntos)**

#### **Arquitectura de Seguridad**
- **HU-A1**: Como sistema, debo implementar autenticación OAuth 2.0 con JWT para garantizar acceso seguro a las APIs.
- **HU-A2**: Como sistema, debo implementar autorización basada en roles (RBAC) para controlar acceso a funcionalidades según el perfil del usuario.
- **HU-A3**: Como sistema, debo encriptar datos sensibles en tránsito y en reposo para cumplir con regulaciones de protección de datos.

#### **Arquitectura de Integración**
- **HU-A4**: Como sistema, debo implementar un patrón de API Gateway para centralizar la gestión de requests y respuestas.
- **HU-A5**: Como sistema, debo implementar un patrón de Circuit Breaker para manejar fallos en servicios externos de manera resiliente.

### **2.3. Priorización de las historias según la importancia (10 puntos)**

#### **Prioridad ALTA (Must Have)**
- HU-W1, HU-W2, HU-M1, HU-M2, HU-A1, HU-A2

#### **Prioridad MEDIA (Should Have)**
- HU-W3, HU-M3, HU-A3, HU-A4

#### **Prioridad BAJA (Could Have)**
- HU-A5

### **2.4. Definición de capacidad del grupo en términos de puntos de historia por semana (10 puntos)**
- **Capacidad del equipo**: 40 puntos de historia por semana
- **Velocidad promedio**: 8 puntos por desarrollador por semana
- **Distribución por componente**:
  - Web: 16 puntos/semana (2 desarrolladores)
  - Móvil: 12 puntos/semana (2 desarrolladores)
  - Backend: 12 puntos/semana (2 desarrolladores)

## **3. Documento de estrategia de pruebas (6 puntos)**

### **3.1. Componentes a probar (2 puntos)**
- **Frontend Web**: React.js con TypeScript, componentes UI, formularios, validaciones
- **Aplicación Móvil**: React Native, navegación, sincronización de datos, funcionalidades offline
- **Backend**: APIs REST, servicios de negocio, autenticación, autorización

### **3.2. Alcance de las pruebas (2 puntos)**
- **Pruebas Unitarias**: Jest para JavaScript/TypeScript, JUnit para Java
- **Pruebas de Integración**: Testing Library para React, Detox para React Native
- **Pruebas de Sistema**: Cypress para web, Appium para móvil

### **3.3. Tipos de pruebas (2 puntos)**
- **Pruebas Manuales**: Casos de uso, validación de UI/UX, pruebas exploratorias
- **Pruebas Automáticas**: Unitarias, integración, regresión, E2E
- **Pruebas de Rendimiento**: JMeter para APIs, Lighthouse para web
- **Pruebas de Usabilidad**: Accesibilidad, experiencia de usuario, navegación
- **Pruebas de Seguridad**: OWASP ZAP, análisis de vulnerabilidades
- **Pruebas de Internacionalización**: Multiidioma, formatos locales, caracteres especiales

## **4. Definición de frameworks y ambientes (4 puntos)**

### **4.1. Framework para pruebas (1 punto)**
- **Jest**: Framework principal para pruebas unitarias y de integración
- **Testing Library**: Para pruebas de componentes React
- **Cypress**: Para pruebas E2E del componente web
- **Detox**: Para pruebas E2E del componente móvil

### **4.2. Framework para el componente web (1 punto)**
- **React.js 18** con TypeScript
- **Next.js 14** para SSR y optimización
- **Tailwind CSS** para estilos y responsive design
- **React Query** para gestión de estado del servidor

### **4.3. Framework para el componente móvil (1 punto)**
- **React Native 0.72** con TypeScript
- **Expo SDK 49** para desarrollo y despliegue
- **React Navigation 6** para navegación
- **AsyncStorage** para almacenamiento local

### **4.4. Ambiente cloud para backend y herramientas para test (1 punto)**
- **AWS**: EC2, RDS, S3, CloudFront, Route 53
- **Herramientas de Test**: Postman, Newman, JMeter, OWASP ZAP
- **CI/CD**: GitHub Actions, Docker, Kubernetes

## **5. Plan de trabajo y tablero (10 puntos)**
- [ ] Actualizar tablero Kanban con nuevas historias de usuario
- [ ] Crear milestones para Semana 3
- [ ] Asignar historias de arquitectura a desarrolladores senior
- [ ] Configurar pipeline de CI/CD para pruebas automáticas
- [ ] Establecer métricas de velocidad y calidad

## **6. Showcase (10 puntos)**
- [ ] Preparar video de 5-10 minutos
- [ ] Mostrar escenarios de calidad definidos
- [ ] Demostrar historias de usuario priorizadas
- [ ] Presentar estrategia de pruebas refinada
- [ ] Mostrar frameworks y ambientes seleccionados
- [ ] Evidenciar actualización del plan de trabajo y tablero
