# Semana 2 - Documento del Alcance y Arquitectura

## **1. Documento del alcance (20 puntos)**

### **1.1. EDT formato árbol (10 puntos)**
<img width="1306" height="761" alt="EDT ARBOL" src="https://github.com/user-attachments/assets/ea001fb0-ef80-4726-963d-6e53c8e46daf" />

### **1.2. EDT formato tabular (10 puntos)**
**Proyecto MediSupply**
1. Gerencia del proyecto<br> 
1.1. Planeación <br> 
1.2. Estimación <br> 
1.3. Seguimiento y Reportes <br> 
2. Gestión Clientes y Stakeholders<br> 
2.1. Identificación de Stakeholders<br> 
2.1. Levantamiento de requisitos<br> 
3. Adecuación Infraestructura<br> 
3.1. Selección de plataforma en la nube<br> 
3.2. Configuración de balanceador de carga<br> 

## **2. Hoja de trabajo de objetivos y restricciones (20 puntos)**

### **2.1. Objetivos (4 puntos)**
- Desarrollar un sistema integral de gestión de inventario y ventas para el sector farmacéutico
- Implementar funcionalidades web y móvil para diferentes tipos de usuarios
- Garantizar escalabilidad y alta disponibilidad del sistema
- Cumplir con estándares de accesibilidad y multiidioma

### **2.2. Restricciones de negocio (4 puntos)**
- Presupuesto limitado para infraestructura cloud
- Cumplimiento de regulaciones farmacéuticas locales
- Integración con sistemas existentes de proveedores
- Soporte para múltiples países de América Latina

### **2.3. Restricciones de tecnología (4 puntos)**
- Uso de tecnologías open source para reducir costos
- Compatibilidad con navegadores modernos y dispositivos móviles
- Integración con APIs de terceros existentes
- Cumplimiento de estándares de seguridad OWASP

### **2.4. Requisitos de calidad (4 puntos)**
- Tiempo de respuesta < 3 segundos para operaciones críticas
- Disponibilidad del 99.5% durante horarios comerciales
- Soporte para hasta 1000 usuarios concurrentes
- Cumplimiento de estándares WCAG 2.1 AA

### **2.5. Backlog de arquitectura (10 puntos)**
- Definir arquitectura de microservicios
- Implementar patrones de diseño (MVC, Repository, Observer)
- Configurar infraestructura cloud escalable
- Establecer estrategia de testing automatizado

## **3. Documento de estrategia de pruebas (20 puntos)**

### **3.1. Componentes a probar (7 puntos)**
- **Frontend Web**: React.js con TypeScript, componentes UI, formularios, validaciones
- **Aplicación Móvil**: React Native, navegación, sincronización de datos, funcionalidades offline
- **Backend**: APIs REST, servicios de negocio, autenticación, autorización
- **Base de Datos**: Esquemas, consultas, transacciones, integridad referencial

### **3.2. Alcance de las pruebas (7 puntos)**
- **Pruebas Unitarias**: Jest para JavaScript/TypeScript, JUnit para Java
- **Pruebas de Integración**: Testing Library para React, Detox para React Native
- **Pruebas de Sistema**: Cypress para web, Appium para móvil
- **Pruebas de Base de Datos**: Pruebas de esquemas y consultas

### **3.3. Tipos de pruebas (6 puntos)**
- **Pruebas Manuales**: Casos de uso, validación de UI/UX, pruebas exploratorias
- **Pruebas Automáticas**: Unitarias, integración, regresión, E2E
- **Pruebas de Rendimiento**: JMeter y Postman para APIs, Lighthouse para web
- **Pruebas de Usabilidad**: Accesibilidad, experiencia de usuario, navegación
- **Pruebas de Seguridad**: OWASP ZAP, análisis de vulnerabilidades
- **Pruebas de Internacionalización**: Multiidioma, formatos locales, caracteres especiales

## **4. Visión de arquitectura (20 puntos)**

### **4.1. Problema de negocio a resolver (1 punto)**
- [ ] Definir el problema de negocio a resolver

### **4.2. Objetivos de los stakeholders (1 punto)**
- [ ] Definir los objetivos de los stakeholders

### **4.3. Identificación de riesgos (2 puntos)**
- [ ] Identificar riesgos técnicos
- [ ] Identificar riesgos de negocio

### **4.4. Restricciones de negocio y tecnología (2 puntos)**
- [ ] Describir restricciones de negocio
- [ ] Describir restricciones de tecnología

### **4.5. Esfuerzo estimado para construir la aplicación (2 puntos)**
- [ ] Estimar esfuerzo de desarrollo
- [ ] Estimar esfuerzo de implementación

### **4.6. Modelo de contexto (3 puntos)**
- [ ] Incluir modelo de contexto

### **4.7. Modelo de dominio (3 puntos)**
- [ ] Incluir modelo de dominio

### **4.8. Modelo de componentes (3 puntos)**
- [ ] Incluir modelo de componentes

### **4.9. Modelo de despliegue (3 puntos)**
- [ ] Incluir modelo de despliegue

## **5. Board del proyecto (10 puntos)**

### **5.1. Actualización del tablero del proyecto (10 puntos)**
- [ ] Crear tablero Kanban en GitHub Projects
- [ ] Definir épicas y features para las próximas semanas
- [ ] Establecer milestones y fechas de entrega
- [ ] Asignar responsabilidades al equipo
- [ ] Configurar métricas de seguimiento

## **6. Showcase (10 puntos)**

### **6.1. Entrega de video con evidencias (10 puntos)**
- [ ] Preparar video de 5-10 minutos
- [ ] Mostrar documento de alcance con EDT
- [ ] Presentar hoja de trabajo de objetivos y restricciones
- [ ] Demostrar estrategia de pruebas definida
- [ ] Mostrar plan de trabajo y tablero configurado