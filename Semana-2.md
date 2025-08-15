# Semana 2 - Documento del Alcance y Arquitectura

## **1. Documento del alcance (20 puntos)**

### **1.1. EDT formato árbol (10 puntos)**

![EDT ARBO](https://github.com/user-attachments/assets/f63aad30-e945-44f9-9776-08bfa1cbeb14)

### **1.2. EDT formato mermaid**

```mermaid
graph LR
    A[Proyecto MediSupply - Sistema de Gestión de Cadena de Suministros Médicos] --> B[1. Gerencia del Proyecto]
    A --> C[2. Análisis y Diseño de Arquitectura]
    A --> D[3. Adecuación de Infraestructura]
    A --> E[4. Desarrollo de Aplicación Web y Móvil]
    
    %% Nivel 2 - Gerencia del Proyecto
    B --> B1[1.1 Planeación del Proyecto]
    B --> B2[1.2 Estimación y Presupuesto]
    B --> B3[1.3 Control y Seguimiento]
    B --> B4[1.4 Gestión de Riesgos]
    
    %% Nivel 3 - Planeación del Proyecto
    B1 --> B11[1.1.1 Definición del alcance del proyecto]
    B1 --> B12[1.1.2 Cronograma detallado del proyecto]
    B1 --> B13[1.1.3 Plan de comunicación y stakeholders]
    
    %% Nivel 3 - Estimación y Presupuesto
    B2 --> B21[1.2.1 Estimación de recursos humanos]
    B2 --> B22[1.2.2 Estimación de costos de desarrollo]
    B2 --> B23[1.2.3 Estimación de costos de infraestructura]
    B2 --> B24[1.2.4 Estimación de Tiempos]
    
    %% Nivel 3 - Control y Seguimiento
    B3 --> B31[1.3.1 Reportes de progreso semanales]
    B3 --> B32[1.3.2 Control de cambios y desviaciones]
    B3 --> B33[1.3.3 Gestión de la calidad del proyecto]
    B3 --> B34[1.3.4 Implementación de cambios]
    
    %% Nivel 3 - Gestión de Riesgos
    B4 --> B41[1.4.1 Identificación de riesgos técnicos]
    B4 --> B42[1.4.2 Identificación de riesgos de negocio]
    B4 --> B43[1.4.3 Plan de mitigación de riesgos]
    
    %% Nivel 2 - Análisis y Diseño de Arquitectura
    C --> C1[2.1 Análisis de Requisitos]
    C --> C2[2.2 Diseño de Arquitectura del Sistema]
    C --> C3[2.3 Diseño de Arquitectura de Software]
    C --> C4[2.4 Experimentos de Arquitectura]
    
    %% Nivel 3 - Análisis de Requisitos
    C1 --> C11[2.1.1 Levantamiento de requisitos funcionales]
    C1 --> C12[2.1.2 Levantamiento de requisitos no funcionales]
    C1 --> C13[2.1.3 Análisis de stakeholders y usuarios]
    
    %% Nivel 3 - Diseño de Arquitectura del Sistema
    C2 --> C21[2.2.1 Arquitectura de microservicios]
    C2 --> C22[2.2.2 Diseño de la base de datos]
    C2 --> C23[2.2.3 Arquitectura de seguridad]
    
    %% Nivel 3 - Diseño de Arquitectura de Software
    C3 --> C31[2.3.1 Patrones de diseño MVC Repository]
    C3 --> C32[2.3.2 Diseño de APIs REST]
    C3 --> C33[2.3.3 Diseño de la interfaz de usuario]
    
    %% Nivel 3 - Experimentos de Arquitectura
    C4 --> C41[2.4.1 Pruebas de concepto con Python Flask]
    C4 --> C42[2.4.2 Validación de patrones de diseño]
    C4 --> C43[2.4.3 Evaluación de tecnologías]
    
    %% Nivel 2 - Adecuación de Infraestructura
    D --> D1[3.1 Selección de Plataforma Cloud]
    D --> D2[3.2 Configuración de Infraestructura]
    D --> D3[3.3 Pruebas de Infraestructura]
    D --> D4[3.4 Configuración de Monitoreo]
    
    %% Nivel 3 - Selección de Plataforma Cloud
    D1 --> D11[3.1.1 Evaluación de proveedores cloud AWS Azure GCP]
    D1 --> D12[3.1.2 Análisis de costos y beneficios]
    D1 --> D13[3.1.3 Selección final de plataforma]
    
    %% Nivel 3 - Configuración de Infraestructura
    D2 --> D21[3.2.1 Configuración de balanceador de carga]
    D2 --> D22[3.2.2 Configuración de auto-scaling]
    D2 --> D23[3.2.3 Configuración de contenedores Docker]
    
    %% Nivel 3 - Pruebas de Infraestructura
    D3 --> D31[3.3.1 Pruebas de carga con JMeter]
    D3 --> D32[3.3.2 Pruebas de estrés del sistema]
    D3 --> D33[3.3.3 Pruebas de disponibilidad]
    
    %% Nivel 3 - Configuración de Monitoreo
    D4 --> D41[3.4.1 Configuración de CloudWatch]
    D4 --> D42[3.4.2 Configuración de logging centralizado]
    D4 --> D43[3.4.3 Configuración de alertas automáticas]
    
    %% Nivel 2 - Desarrollo de Aplicación
    E --> E1[4.1 Fase de Inicio]
    E --> E2[4.2 Sprint 1 - Fundamentos del Sistema]
    E --> E3[4.3 Sprint 2 - Funcionalidades Core]
    E --> E4[4.4 Sprint 3 - Integración y Optimización]
    
    %% Nivel 3 - Fase de Inicio
    E1 --> E1A[4.1.1 Definición detallada del alcance]
    E1 --> E1B[4.1.2 Elaboración de historias de usuario]
    E1 --> E1C[4.1.3 Preparación del entorno de desarrollo]
    E1 --> E1D[4.1.4 Configuración de herramientas de trabajo]
    
    %% Nivel 3 - Sprint 1 (2 semanas)
    E2 --> E2A[4.2.1 Planeación del Sprint 1]
    E2 --> E2B[4.2.2 Desarrollo del Sprint 1]
    E2 --> E2C[4.2.3 Implementación de historias de usuario]
    E2 --> E2D[4.2.4 Pruebas del Sprint 1]
    E2 --> E2E[4.2.5 Refinamiento para Sprint 2]
    E2 --> E2F[4.2.6 Revisión del Sprint 1]
    E2 --> E2G[4.2.7 Retrospectiva del Sprint 1]
    
    %% Nivel 4 - Implementación Sprint 1
    E2C --> E2C1[4.2.3.1 Sistema de autenticación básica]
    E2C --> E2C2[4.2.3.2 Gestión de usuarios y roles]
    E2C --> E2C3[4.2.3.3 Estructura base de la aplicación web]
    
    %% Nivel 4 - Pruebas Sprint 1
    E2D --> E2D1[4.2.4.1 Pruebas unitarias del sistema de autenticación]
    E2D --> E2D2[4.2.4.2 Pruebas de integración básicas]
    E2D --> E2D3[4.2.4.3 Pruebas de la interfaz de usuario]
    
    %% Nivel 3 - Sprint 2 (2 semanas)
    E3 --> E3A[4.3.1 Planeación del Sprint 2]
    E3 --> E3B[4.3.2 Desarrollo del Sprint 2]
    E3 --> E3C[4.3.3 Implementación de historias de usuario]
    E3 --> E3D[4.3.4 Pruebas del Sprint 2]
    E3 --> E3E[4.3.5 Refinamiento para Sprint 3]
    E3 --> E3F[4.3.6 Revisión del Sprint 2]
    E3 --> E3G[4.3.7 Retrospectiva del Sprint 2]
    
    %% Nivel 4 - Implementación Sprint 2
    E3C --> E3C1[4.3.3.1 Gestión de inventario de medicamentos]
    E3C --> E3C2[4.3.3.2 Sistema de pedidos y ventas]
    E3C --> E3C3[4.3.3.3 Aplicación móvil básica con React Native]
    
    %% Nivel 4 - Pruebas Sprint 2
    E3D --> E3D1[4.3.4.1 Pruebas unitarias del sistema de inventario]
    E3D --> E3D2[4.3.4.2 Pruebas funcionales del sistema de pedidos]
    E3D --> E3D3[4.3.4.3 Pruebas de la aplicación móvil]
    
    %% Nivel 3 - Sprint 3 (3 semanas)
    E4 --> E4A[4.4.1 Planeación del Sprint 3]
    E4 --> E4B[4.4.2 Desarrollo del Sprint 3]
    E4 --> E4C[4.4.3 Implementación de historias de usuario]
    E4 --> E4D[4.4.4 Pruebas del Sprint 3]
    E4 --> E4E[4.4.5 Integración final del sistema]
    E4 --> E4F[4.4.6 Revisión del Sprint 3]
    E4 --> E4G[4.4.7 Retrospectiva del Sprint 3]
    
    %% Nivel 4 - Implementación Sprint 3
    E4C --> E4C1[4.4.3.1 Sistema de gestión de rutas de distribución]
    E4C --> E4C2[4.4.3.2 Integración completa web-móvil]
    E4C --> E4C3[4.4.3.3 Optimizaciones de rendimiento]
    E4C --> E4C4[4.4.3.4 Funcionalidades avanzadas de reportes]
    
    %% Nivel 4 - Pruebas Sprint 3
    E4D --> E4D1[4.4.4.1 Pruebas de integración completa]
    E4D --> E4D2[4.4.4.2 Pruebas de rendimiento del sistema]
    E4D --> E4D3[4.4.4.3 Pruebas de usabilidad final]
    E4D --> E4D4[4.4.4.4 Pruebas de seguridad del sistema]
    
    %% Estilos para hacer el diagrama más legible
    classDef default font-size:12px
    classDef nivel1 fill:#e1f5fe,stroke:#01579b,stroke-width:4px,font-size:18px,font-weight:bold
    classDef nivel2 fill:#f3e5f5,stroke:#4a148c,stroke-width:3px,font-size:14px,font-weight:bold
    classDef nivel3 fill:#e8f5e8,stroke:#2e7d32,stroke-width:2px,font-size:12px,font-weight:bold
    classDef nivel4 fill:#fff3e0,stroke:#e65100,stroke-width:2px,font-size:11px
    
    class A nivel1
    class B,C,D,E nivel2
    class B1,B2,B3,B4,C1,C2,C3,C4,D1,D2,D3,D4,E1,E2,E3,E4 nivel3
    class B11,B12,B13,B21,B22,B23,B31,B32,B33,B41,B42,B43,C11,C12,C13,C21,C22,C23,C31,C32,C33,C41,C42,C43,D11,D12,D13,D21,D22,D23,D31,D32,D33,D41,D42,D43,E1A,E1B,E1C,E1D,E2A,E2B,E2C,E2D,E2E,E2F,E2G,E3A,E3B,E3C,E3D,E3E,E3F,E3G,E4A,E4B,E4C,E4D,E4E,E4F,E4G nivel3
    class E2C1,E2C2,E2C3,E2D1,E2D2,E2D3,E3C1,E3C2,E3C3,E3D1,E3D2,E3D3,E4C1,E4C2,E4C3,E4C4,E4D1,E4D2,E4D3,E4D4 nivel4
```

---

### **1.3. EDT en Formato Lista Detallado**

### 1. **Gerencia del Proyecto**
   - **1.1. Planeación del Proyecto**
     - 1.1.1. Definición del alcance del proyecto
     - 1.1.2. Cronograma detallado del proyecto
     - 1.1.3. Plan de comunicación y stakeholders
   - **1.2. Estimación y Presupuesto**
     - 1.2.1. Estimación de recursos humanos
     - 1.2.2. Estimación de costos de desarrollo
     - 1.2.3. Estimación de costos de infraestructura
     - 1.2.4. Estimación de Tiempos
   - **1.3. Control y Seguimiento**
     - 1.3.1. Reportes de progreso semanales
     - 1.3.2. Control de cambios y desviaciones
     - 1.3.3. Gestión de la calidad del proyecto
     - 1.3.4. Implementación de cambios
   - **1.4. Gestión de Riesgos**
     - 1.4.1. Identificación de riesgos técnicos
     - 1.4.2. Identificación de riesgos de negocio
     - 1.4.3. Plan de mitigación de riesgos

### 2. **Análisis y Diseño de Arquitectura**
   - **2.1. Análisis de Requisitos**
     - 2.1.1. Levantamiento de requisitos funcionales
     - 2.1.2. Levantamiento de requisitos no funcionales
     - 2.1.3. Análisis de stakeholders y usuarios
   - **2.2. Diseño de Arquitectura del Sistema**
     - 2.2.1. Arquitectura de microservicios
     - 2.2.2. Diseño de la base de datos
     - 2.2.3. Arquitectura de seguridad
       - **2.3. Diseño de Arquitectura de Software**
      - 2.3.1. Patrones de diseño MVC Repository
      - 2.3.2. Diseño de APIs REST
      - 2.3.3. Diseño de la interfaz de usuario
   - **2.4. Experimentos de Arquitectura**
     - 2.4.1. Pruebas de concepto con Python Flask
     - 2.4.2. Validación de patrones de diseño
     - 2.4.3. Evaluación de tecnologías

### 3. **Adecuación de Infraestructura**
   - **3.1. Selección de Plataforma Cloud**
      - 3.1.1. Evaluación de proveedores cloud AWS Azure GCP
      - 3.1.2. Análisis de costos y beneficios
      - 3.1.3. Selección final de plataforma
   - **3.2. Configuración de Infraestructura**
     - 3.2.1. Configuración de balanceador de carga
     - 3.2.2. Configuración de auto-scaling
     - 3.2.3. Configuración de contenedores Docker
   - **3.3. Pruebas de Infraestructura**
     - 3.3.1. Pruebas de carga con JMeter
     - 3.3.2. Pruebas de estrés del sistema
     - 3.3.3. Pruebas de disponibilidad
   - **3.4. Configuración de Monitoreo**
     - 3.4.1. Configuración de CloudWatch
     - 3.4.2. Configuración de logging centralizado
     - 3.4.3. Configuración de alertas automáticas

### 4. **Desarrollo de Aplicación Web y Móvil**
   - **4.1. Fase de Inicio**
     - 4.1.1. Definición detallada del alcance
     - 4.1.2. Elaboración de historias de usuario
     - 4.1.3. Preparación del entorno de desarrollo
     - 4.1.4. Configuración de herramientas de trabajo
   
   - **4.2. Sprint 1 - Fundamentos del Sistema (2 semanas)**
     - 4.2.1. Planeación del Sprint 1
     - 4.2.2. Desarrollo del Sprint 1
     - 4.2.3. Implementación de historias de usuario
       - 4.2.3.1. Sistema de autenticación básica
       - 4.2.3.2. Gestión de usuarios y roles
       - 4.2.3.3. Estructura base de la aplicación web
     - 4.2.4. Pruebas del Sprint 1
       - 4.2.4.1. Pruebas unitarias del sistema de autenticación
       - 4.2.4.2. Pruebas de integración básicas
       - 4.2.4.3. Pruebas de la interfaz de usuario
     - 4.2.5. Refinamiento para Sprint 2
     - 4.2.6. Revisión del Sprint 1
     - 4.2.7. Retrospectiva del Sprint 1
   
   - **4.3. Sprint 2 - Funcionalidades Core (2 semanas)**
     - 4.3.1. Planeación del Sprint 2
     - 4.3.2. Desarrollo del Sprint 2
     - 4.3.3. Implementación de historias de usuario
       - 4.3.3.1. Gestión de inventario de medicamentos
       - 4.3.3.2. Sistema de pedidos y ventas
       - 4.3.3.3. Aplicación móvil básica con React Native
     - 4.3.4. Pruebas del Sprint 2
       - 4.3.4.1. Pruebas unitarias del sistema de inventario
       - 4.3.4.2. Pruebas funcionales del sistema de pedidos
       - 4.3.4.3. Pruebas de la aplicación móvil
     - 4.3.5. Refinamiento para Sprint 3
     - 4.3.6. Revisión del Sprint 2
     - 4.3.7. Retrospectiva del Sprint 2
   
   - **4.4. Sprint 3 - Integración y Optimización (3 semanas)**
     - 4.4.1. Planeación del Sprint 3
     - 4.4.2. Desarrollo del Sprint 3
     - 4.4.3. Implementación de historias de usuario
       - 4.4.3.1. Sistema de gestión de rutas de distribución
       - 4.4.3.2. Integración completa web-móvil
       - 4.4.3.3. Optimizaciones de rendimiento
       - 4.4.3.4. Funcionalidades avanzadas de reportes
     - 4.4.4. Pruebas del Sprint 3
       - 4.4.4.1. Pruebas de integración completa
       - 4.4.4.2. Pruebas de rendimiento del sistema
       - 4.4.4.3. Pruebas de usabilidad final
       - 4.4.4.4. Pruebas de seguridad del sistema
     - 4.4.5. Integración final del sistema
     - 4.4.6. Revisión del Sprint 3
     - 4.4.7. Retrospectiva del Sprint 3

---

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
- Localización de productos en bodega menor o igual a 1 segundo.
- Registro y carga inicial de datos en menos de 1 segundo.
- Respuesta a consultas de estado en menos de 1 segundo.
- Procesamiento de 100 pedidos por minutos

### **2.5. Backlog de arquitectura (10 puntos)**
- Definir arquitectura de microservicios
- Implementar patrones de diseño (MVC, Repository, Observer)
- Configurar infraestructura cloud escalable
- Establecer estrategia de testing automatizado

## **3. Documento de estrategia de pruebas (20 puntos)**
- **[📋 Estrategia de Pruebas (PDF)](https://proyectointegradorg4.github.io/MediSupplyG4/index.html)**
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
El cliente MediSupply presenta ineficiencias en la gestión de compras, inventarios y distribución en su operación multinacional, lo que ocasiona:
- Falta de integración con inventarios reales y demanda proyectada, lo que conduce a sobreabastecimiento o
desabastecimiento de productos clave. Descoordinación entre áreas de ventas y compras, generando compras
tardías o mal dimensionadas.
- Información incompleta sobre proveedores, lo que dificulta la comparación entre fabricantes y limita las
opciones de negociación regional.
- Pérdidas anuales cercanas a los USD $650.000 por vencimientos de medicamentos,productos sin rotación o
rupturas en la cadena de frío.
- Información incompleta sobre proveedores, lo que dificulta la comparación entre fabricantes y limita las
opciones de negociación regional.
- Duplicidad de compras de productos que ya existían en inventario.
- Poca visibilidad del equipo comercial con el inventario actualizado.
- Reprogramación constante de pedidos por falta de disponibilidad.
- Nula visibilidad de alertas sanitarias, pronósticos epidemiológicos o eventos regionales que afecten la demanda.
- Inexistencia de registro de información recolectada en campo como comentarios de médicos, patrones de uso y preferencias institucionales.
- Pérdidas anuales de más de USD $400,000 por deterioro de productos sensibles a temperatura, asociados a
fallas en la cadena de frío o tiempos excesivos de tránsito.
- Ineficiencia y errores en la planeación de rutas de entrega.
- Problemas con devoluciones por errores de surtido o condiciones no aceptables.

### **4.2. Objetivos de los stakeholders (1 punto)**
- Incrementar los ingresos anuales en un 10% año a año durante los próximos 4 años.
- Aumentar el número de clientes activos en un 5% anual
- Incrementar el número de pedidos mensuales en un 12% anual.
- Mantener un nivel de satisfacción del cliente mayor o igual al 90%
- Reducir en un 30% los pedidos rechazados, en menos de 2 años.
- Reducir en un 60% las perdidas por vencimiento de productos, en un año.

### **4.3. Identificación de riesgos (2 puntos)**
**Riesgos Técnicos:**
- Gestión de datos distribuidos al usar una arquitectura no monolítica.
- Latencias inter-país que afecten tiempos de respuesta.
- Complejidad algorítmica de la generación de rutas de entrega.
- Disponibilidad multiplataforma para dispositivos móviles.

**Riesgos de negocio:**
- Resistencia al cambio por parte de usuarios internos.
- Dependencia de proveedores externos de mapas/IoT/pagos.
- Cambios repentinos en regulaciones y reglamentaciones sanitarias.
- Cambios repentinos en regulaciones y reglamentaciones tributarias.


### **4.4. Restricciones de negocio y tecnología (2 puntos)**
**Restricciones de negocio:**
- Operación 7x24x365.
- Cumplimiento de normativas sanitarias, tributarias y regulatorias por país.
- Soporte de la operación en los cuatro países.

**Restricciones de tecnología:**
- Uso de infraestrcutura Cloud.
- Uso de sharding geográfico.
- Integración con hardware IoT existente.
- Disponibilidad mínima 99.95% mensual.
- Latencia máxima ≤1s en inventario y ≤5s en ruteo.
- Escalabilidad horizontal de forma automática.

### **4.5. Esfuerzo estimado para construir la aplicación (2 puntos)**
- **Esfuerzo de desarrollo:**  
  - **Fase 1 – Diseño y pruebas de concepto (8 semanas)**  
    - **Equipo:** 4 personas (arquitectos/desarrolladores senior)  
    - **Actividades:** diseño de arquitectura, modelos C4, definición de patrones y stack tecnológico, implementación de POCs (latencia inventario ≤ 1s, ruteo ≤ 5s, tracking ≤ 500 ms, seguridad/auditoría), documentación y validación con stakeholders.  
    - **Carga:** 4 personas × 8 semanas = **32 semanas-persona**.  
  - **Fase 2 – Desarrollo de la primera versión (8 semanas)**  
    - **Equipo:** 4 desarrolladores (incluye 1 con rol DevOps)  
    - **Actividades:** implementación de funcionalidades clave en portal web y app móvil, integración con servicios externos (mock si aplica), configuración de infraestructura y CI/CD, pruebas funcionales/carga/seguridad, despliegue de MVP.  
    - **Carga:** 4 personas × 8 semanas = **32 semanas-persona**.  
  - **Subtotal desarrollo:** **64 semanas-persona** (~16 semanas calendario con trabajo paralelo).

- **Esfuerzo de implementación:**  
  - **Infraestructura y despliegue:** 2 DevOps × 4 semanas = **8 semanas-persona**.  
  - **Capacitación y puesta en marcha:** 2 personas × 2 semanas = **4 semanas-persona**.  
  - **Subtotal implementación:** **12 semanas-persona** (~1 mes calendario paralelo al cierre del desarrollo).

**Total estimado:** 76 semanas-persona.


### **4.6. Modelo de contexto (3 puntos)**
```mermaid
flowchart LR
    %% Actores a la izquierda
    A["Equipo de inventario"]:::actor
    B["Clientes Institucionales"]:::actor
    C["Fuerza de Campo / Ventas"]:::actor

    %% Sistema en el centro
    subgraph MediSupply["Sistema MediSupply"]
        PW["Portal Web (Backoffice)"]
        AM["Aplicación Móvil (Ventas / Clientes)"]
    end

    %% Terceros a la derecha
    D["Bancos / Pasarelas de pago"]:::actor
    E["Entidades regulatorias"]:::actor
    F["Sensores IoT (GPS / Temperatura)"]:::actor
    G["Servicios de mapas y optimización"]:::actor

    %% Relaciones con etiquetas (sin duplicar flechas)
    A -- "Envía info productos / recibe órdenes" --> PW
    B -- "Pedidos / seguimiento" --> AM
    C -- "Visitas / gestión clientes / pedidos" --> AM
    PW -- "Procesa pagos" --> D
    PW -- "Reportes regulatorios" --> E
    MediSupply -- "Datos GPS y temperatura" --> F
    MediSupply -- "Optimización de rutas" --> G

    
    %% Estilos generales para dark mode
    classDef actor fill:#2e86c1,stroke:#ffffff,stroke-width:1px,color:#ffffff;
    classDef internal fill:#117a65,stroke:#ffffff,stroke-width:1px,color:#ffffff;
    classDef storage fill:#9b59b6,stroke:#ffffff,stroke-width:1px,color:#ffffff;
    classDef gateway fill:#d35400,stroke:#ffffff,stroke-width:1px,color:#ffffff;
    classDef external fill:#7f8c8d,stroke:#ffffff,stroke-width:1px,color:#ffffff;

```

### **4.7. Modelo de dominio (3 puntos)**
```mermaid
classDiagram
    class Producto {
        +sku
        +nombre
        +categoria
        +fechaVencimiento
    }

    class Proveedor {
        +id
        +nombre
    }

    class Inventario {
        +idBodega
        +cantidad
        +ubicacion
    }

    class Pedido {
        +id
        +fecha
        +estado
        +ETA
    }

    class Ruta {
        +id
        +vehiculo
    }

    class Cliente {
        +id
        +nombre
        +direccion
    }

    %% Relaciones
    Producto "1" --> "N" Proveedor : es suministrado por
    Inventario "1" --> "N" Producto : contiene
    Pedido "1" --> "N" Producto : incluye
    Pedido "1" --> "1" Cliente : solicitado por
    Ruta "1" --> "N" Pedido : entrega


```
### **4.8. Modelo de componentes (3 puntos)**
```mermaid
flowchart LR
    %% Usuarios y apps
    Compras["Compras / Abastecimiento"]:::actor --> WebApp
    Logistica["Logística"]:::actor --> WebApp

    Ventas["Fuerza de Campo / Ventas"]:::actor --> MobileApp
    ClientesInst["Clientes Institucionales"]:::actor --> MobileApp

    %% Apps -> API Gateway
    WebApp --> APIGW["API Gateway"]
    MobileApp --> APIGW

    %% Servicios de dominio
    subgraph Servicios["Servicios de Dominio"]
        Cat["Catálogo"]
        Compr["Compras"]
        Inv["Inventario"]
        Ord["Órdenes"]
        Rut["Ruteo"]
        Track["Tracking"]
        CRM["CRM Ventas"]
        Rec["Recomendador"]
        Alertas["Alertas y Pronósticos"]
        Int["Integraciones externas"]
    end

    %% API Gateway -> Servicios
    APIGW --> Servicios

    %% Actores externos
    Proveedores["Proveedores"]:::actor
    Bancos["Bancos / Pasarelas de pago"]:::actor
    Reguladores["Entidades regulatorias"]:::actor
    IoT["Sensores IoT (GPS / Temperatura)"]:::actor
    Mapas["Servicios de mapas y optimización"]:::actor
    Salud["Fuentes de datos sanitarios y epidemiológicos"]:::actor

    %% Servicios -> Actores externos
    Compr --> Proveedores
    Int --> Bancos
    Int --> Reguladores
    Track --> IoT
    Rut --> Mapas
    Alertas --> Salud

    %% Estilos generales para dark mode
    classDef actor fill:#2e86c1,stroke:#ffffff,stroke-width:1px,color:#ffffff;
    classDef internal fill:#117a65,stroke:#ffffff,stroke-width:1px,color:#ffffff;
    classDef storage fill:#9b59b6,stroke:#ffffff,stroke-width:1px,color:#ffffff;
    classDef gateway fill:#d35400,stroke:#ffffff,stroke-width:1px,color:#ffffff;
    classDef external fill:#7f8c8d,stroke:#ffffff,stroke-width:1px,color:#ffffff;
```

### **4.9. Modelo de despliegue (3 puntos)**
```mermaid
flowchart LR
    %% Estilos generales para dark mode
    classDef actor fill:#2e86c1,stroke:#ffffff,stroke-width:1px,color:#ffffff;
    classDef internal fill:#117a65,stroke:#ffffff,stroke-width:1px,color:#ffffff;
    classDef storage fill:#9b59b6,stroke:#ffffff,stroke-width:1px,color:#ffffff;
    classDef gateway fill:#d35400,stroke:#ffffff,stroke-width:1px,color:#ffffff;
    classDef external fill:#7f8c8d,stroke:#ffffff,stroke-width:1px,color:#ffffff;
    classDef note fill:#34495e,stroke:#ffffff,stroke-width:1px,color:#ecf0f1,font-size:10px;

    %% Usuarios
    subgraph Usuarios["Usuarios"]
        Compras["Compras / Abastecimiento"]:::actor
        Logistica["Logística"]:::actor
        Ventas["Fuerza de Campo / Ventas"]:::actor
        ClientesInst["Clientes Institucionales"]:::actor
    end

    %% Frontends
    Compras --> WebBrowser["Navegador Web (HTTPS)"]:::actor
    Logistica --> WebBrowser
    Ventas --> MobileApp["App Móvil (iOS/Android)"]:::actor
    ClientesInst --> MobileApp

    %% Hosting
    WebBrowser --> CDN["AWS CloudFront (CDN / Hosting Web)"]:::internal
    MobileApp --> AppStores["App Store / Google Play"]:::external

    %% API Gateway
    CDN --> APIGW["AWS API Gateway"]:::gateway
    AppStores --> APIGW

    %% Backend cluster
    subgraph Cluster["Backend en AWS EKS"]
        Cat["Catálogo"]:::internal
        Compr["Compras"]:::internal
        Inv["Inventario"]:::internal
        Ord["Órdenes"]:::internal
        Rut["Ruteo"]:::internal
        Track["Tracking"]:::internal
        CRM["CRM Ventas"]:::internal
        Rec["Recomendador"]:::internal
        Alertas["Alertas y Pronósticos"]:::internal
        Int["Integraciones externas"]:::internal
    end

    APIGW --> Cluster

    %% Base de datos
    Cluster --> DB["Amazon RDS PostgreSQL / MongoDB Atlas (Sharding geográfico)"]:::storage

    %% Actores externos
    Proveedores["Proveedores"]:::external
    Bancos["Pasarelas de pago"]:::external
    Reguladores["Entidades regulatorias"]:::external
    IoT["Sensores IoT (HTTPS)"]:::external
    Mapas["Servicios de mapas (REST APIs)"]:::external
    Salud["Fuentes sanitarias y epidemiológicas (REST/JSON)"]:::external

    %% Conexiones externas
    Compr --> Proveedores
    Int --> Bancos
    Int --> Reguladores
    Track --> IoT
    Rut --> Mapas
    Alertas --> Salud

    %% Notas de decisiones tecnológicas
    noteCloud[["Ambiente: AWS (CloudFront, API Gateway, EKS, RDS, S3)"]]:::note
    noteProto[["Protocolos: HTTPS/REST, JSON para intercambio de datos"]]:::note
    APIGW --- noteCloud
    APIGW --- noteProto

```

---
---
---

## 6. Modelo de Contexto

```mermaid
graph TB
    subgraph "MediSupply System"
        A[Web Portal - React] 
        B[Mobile App - React Native + Expo]
        C[API Gateway - Flask]
        D[Core Business Logic]
        E[Data Layer - PostgreSQL]
    end
    
    subgraph "External Systems"
        F[Regulatory Authorities<br/>FDA, EMA, INVIMA]
        G[Banking Platforms]
        H[IoT Sensors<br/>Temperature, GPS]
        I[3rd Party APIs]
    end
    
    subgraph "Users"
        J[Administrative Users]
        K[Sales Force]
        L[Warehouse Staff]
        M[Customers]
    end
    
    A --> C
    B --> C
    C --> D
    D --> E
    
    F --> C
    G --> C
    H --> C
    I --> C
    
    J --> A
    K --> B
    L --> A
    M --> A
    M --> B
    
    style A fill:#61dafb
    style B fill:#61dafb
    style C fill:#ff6b6b
    style D fill:#4ecdc4
    style E fill:#45b7d1
    style F fill:#f7b731
    style G fill:#f7b731
    style H fill:#f7b731
    style I fill:#f7b731
    style J fill:#e8f5e8
    style K fill:#e8f5e8
    style L fill:#e8f5e8
    style M fill:#e8f5e8
```

## 7. Modelo de Dominio

```mermaid
erDiagram
    USER ||--o{ ROLE : has
    USER ||--o{ ORDER : creates
    USER ||--o{ INVENTORY_UPDATE : performs
    
    PRODUCT ||--o{ SUPPLIER : supplied_by
    PRODUCT ||--o{ INVENTORY : stored_in
    PRODUCT ||--o{ ORDER_ITEM : contains
    PRODUCT ||--o{ CERTIFICATION : requires
    
    SUPPLIER ||--o{ CERTIFICATION : has
    SUPPLIER ||--o{ PRODUCT : supplies
    
    CUSTOMER ||--o{ ORDER : places
    CUSTOMER ||--o{ DELIVERY_ADDRESS : has
    
    ORDER ||--o{ ORDER_ITEM : contains
    ORDER ||--o{ ROUTE : assigned_to
    ORDER ||--o{ DELIVERY : generates
    
    INVENTORY ||--o{ WAREHOUSE : located_in
    INVENTORY ||--o{ PRODUCT : stores
    INVENTORY ||--o{ INVENTORY_UPDATE : tracks
    
    ROUTE ||--o{ DELIVERY : serves
    ROUTE ||--o{ VEHICLE : uses
    
    WAREHOUSE ||--o{ INVENTORY : contains
    WAREHOUSE ||--o{ LOCATION : has
    
    USER {
        int id PK
        string username
        string email
        string password_hash
        datetime created_at
        datetime last_login
        boolean is_active
    }
    
    ROLE {
        int id PK
        string name
        string description
        json permissions
    }
    
    PRODUCT {
        int id PK
        string name
        string description
        string sku
        string category
        decimal price
        int min_stock
        int max_stock
        boolean requires_cold_chain
        int shelf_life_days
    }
    
    SUPPLIER {
        int id PK
        string name
        string contact_person
        string email
        string phone
        string address
        string country
        boolean is_certified
        datetime certification_expiry
    }
    
    CUSTOMER {
        int id PK
        string name
        string contact_person
        string email
        string phone
        string address
        string country
        string customer_type
        boolean is_active
    }
    
    ORDER {
        int id PK
        int customer_id FK
        int user_id FK
        string order_number
        datetime order_date
        string status
        decimal total_amount
        string payment_status
        datetime delivery_date
    }
    
    INVENTORY {
        int id PK
        int product_id FK
        int warehouse_id FK
        int quantity
        int reserved_quantity
        datetime last_updated
        string location_code
        decimal temperature
        datetime expiry_date
    }
    
    ROUTE {
        int id PK
        int vehicle_id FK
        string route_code
        datetime departure_time
        datetime estimated_arrival
        string status
        json waypoints
        decimal total_distance
    }
```


## 8. Modelo de Componentes

```mermaid
graph TB
    subgraph "Presentation Layer"
        A[Web Portal - React] 
        B[Mobile App - React Native + Expo]
        C[API Gateway - Flask]
    end
    
    subgraph "Application Layer"
        D[Authentication Service<br/>Flask + JWT]
        E[Product Service<br/>Flask]
        F[Inventory Service<br/>Flask]
        G[Order Service<br/>Flask]
        H[Route Service<br/>Flask]
        I[Notification Service<br/>Flask]
    end
    
    subgraph "Infrastructure Layer"
        J[Database Service<br/>PostgreSQL]
        K[Cache Service<br/>Redis]
        L[Message Queue<br/>Celery + Redis]
        M[File Storage<br/>AWS S3]
        N[Monitoring Service<br/>CloudWatch]
    end
    
    subgraph "External Integrations"
        O[Regulatory APIs]
        P[Payment Gateways]
        Q[IoT Sensors]
        R[Email/SMS Services]
    end
    
    A --> C
    B --> C
    C --> D
    C --> E
    C --> F
    C --> G
    C --> H
    C --> I
    
    D --> J
    E --> J
    F --> J
    G --> J
    H --> J
    I --> J
    
    E --> K
    F --> K
    G --> K
    
    G --> L
    H --> L
    
    G --> M
    H --> M
    
    E --> O
    G --> P
    F --> Q
    I --> R
    
    style A fill:#61dafb
    style B fill:#61dafb
    style C fill:#ff6b6b
    style D fill:#4ecdc4
    style E fill:#4ecdc4
    style F fill:#4ecdc4
    style G fill:#4ecdc4
    style H fill:#4ecdc4
    style I fill:#4ecdc4
    style J fill:#45b7d1
    style K fill:#f7b731
    style L fill:#f7b731
    style M fill:#ff6b6b
    style N fill:#f7b731
```

## 9. Modelo de Despliegue

```mermaid
graph TB
    subgraph "AWS Cloud Infrastructure"
        subgraph "VPC - us-east-1"
            subgraph "Public Subnets"
                A[Application Load Balancer]
                B[NAT Gateway]
            end
            
            subgraph "Private Subnets"
                C[ECS Fargate Cluster]
                D[RDS PostgreSQL]
                E[ElastiCache Redis]
            end
            
            subgraph "Security Groups"
                F[ALB Security Group]
                G[ECS Security Group]
                H[Database Security Group]
            end
        end
        
        I[S3 Bucket - File Storage]
        J[CloudWatch - Monitoring]
        K[Secrets Manager]
    end
    
    subgraph "Docker Containers"
        L[Flask Backend Container]
        M[React Web Container]
        N[React Native Expo Container]
        O[PostgreSQL Container]
        P[Redis Container]
    end
    
    subgraph "CI/CD Pipeline"
        Q[GitHub Repository]
        R[GitHub Actions]
        S[ECR - Container Registry]
        T[ECS Deployment]
    end
    
    A --> C
    C --> L
    C --> M
    C --> N
    L --> O
    L --> P
    
    Q --> R
    R --> S
    S --> T
    T --> C
    
    style A fill:#ff6b6b
    style B fill:#f7b731
    style C fill:#4ecdc4
    style D fill:#45b7d1
    style E fill:#f7b731
    style F fill:#e8f5e8
    style G fill:#e8f5e8
    style H fill:#e8f5e8
    style I fill:#61dafb
    style J fill:#f7b731
    style K fill:#e8f5e8
    style L fill:#4ecdc4
    style M fill:#61dafb
    style N fill:#61dafb
    style O fill:#45b7d1
    style P fill:#f7b731
    style Q fill:#333
    style R fill:#f7b731
    style S fill:#ff6b6b
    style T fill:#4ecdc4
```

Arquitectura Tecnológica del Sistema

```mermaid
graph TB
    subgraph "Frontend Layer"
        A[Web Portal - React] 
        B[Mobile App - React Native + Expo]
    end
    
    subgraph "API Gateway Layer"
        C[API Gateway - Flask]
    end
    
    subgraph "Backend Services"
        D[Authentication Service - Flask JWT]
        E[Product Service - Flask]
        F[Inventory Service - Flask]
        G[Order Service - Flask]
        H[Route Service - Flask]
    end
    
    subgraph "Data Layer"
        I[PostgreSQL - Main Database]
        J[Redis - Cache Layer]
        K[File Storage - AWS S3]
    end
    
    subgraph "External Systems"
        L[Regulatory APIs]
        M[Payment Gateways]
        N[IoT Sensors]
    end
    
    A --> C
    B --> C
    C --> D
    C --> E
    C --> F
    C --> G
    C --> H
    
    D --> I
    E --> I
    F --> I
    G --> I
    H --> I
    
    E --> J
    F --> J
    G --> J
    
    G --> K
    H --> K
    
    E --> L
    G --> M
    F --> N
    
    style A fill:#61dafb
    style B fill:#61dafb
    style C fill:#ff6b6b
    style D fill:#4ecdc4
    style E fill:#4ecdc4
    style F fill:#4ecdc4
    style G fill:#4ecdc4
    style H fill:#4ecdc4
    style I fill:#45b7d1
    style J fill:#f7b731
    style K fill:#ff6b6b
```

---
---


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