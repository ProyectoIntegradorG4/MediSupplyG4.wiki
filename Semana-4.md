# Semana 4 - Modelos de Arquitectura y Patrones de Diseño

## **1. Hoja de trabajo con avance de los modelos de arquitectura, patrones detallados y experimento (70 puntos)**

### **1.1. Modelos de arquitectura (20 puntos)**

#### **Vista Funcional**
- **Modelo de Casos de Uso**: Diagrama UML mostrando actores principales (Vendedor, Cliente, Gerente, Operador) y casos de uso del sistema
- **Modelo de Actividades**: Flujos de trabajo para procesos críticos como gestión de pedidos, control de inventario y gestión de clientes
- **Modelo de Estados**: Estados del ciclo de vida de entidades como Pedido, Producto, Cliente y Proveedor

#### **Vista de Despliegue**
- **Modelo de Nodos**: Infraestructura cloud con Load Balancer, Web Servers, Application Servers, Database Cluster
- **Modelo de Componentes**: Distribución de componentes software en nodos de ejecución
- **Modelo de Conectores**: Comunicación entre nodos mediante HTTP/HTTPS, TCP/IP y APIs REST

#### **Vista de Información**
- **Modelo de Datos**: Esquema de base de datos relacional con entidades principales
- **Modelo de Flujos de Control**: Secuencia de operaciones para transacciones críticas
- **Estructuras de Datos**: Definición de tipos de datos complejos y estructuras de almacenamiento
- **Estrategia de Replicación**: Políticas de replicación de datos para alta disponibilidad

### **1.2. Diseño detallado de arquitectura con patrones de diseño detallado (30 puntos)**

#### **Patrón MVC (Model-View-Controller)**
- **Razonamiento**: Separación clara de responsabilidades entre lógica de negocio, presentación y control de flujo
- **Relación con ASRs**: Cumple requisitos de mantenibilidad y escalabilidad
- **Implementación**: 
  - Model: Entidades de dominio y servicios de negocio
  - View: Componentes React/React Native
  - Controller: APIs REST y controladores de aplicación

#### **Patrón Repository**
- **Razonamiento**: Abstracción del acceso a datos, facilitando testing y cambio de implementación
- **Relación con ASRs**: Cumple requisitos de testabilidad y flexibilidad
- **Implementación**: Interfaces para acceso a datos con implementaciones para diferentes fuentes

#### **Patrón Observer**
- **Razonamiento**: Notificaciones en tiempo real para cambios de estado críticos
- **Relación con ASRs**: Cumple requisitos de responsividad y comunicación
- **Implementación**: Sistema de eventos para notificaciones de inventario, pedidos y alertas

#### **Patrón Strategy**
- **Razonamiento**: Diferentes algoritmos para cálculo de precios, rutas de entrega y optimización
- **Relación con ASRs**: Cumple requisitos de flexibilidad y extensibilidad
- **Implementación**: Interfaces para algoritmos con implementaciones específicas por país

#### **Patrón Factory**
- **Razonamiento**: Creación de objetos complejos como pedidos, reportes y notificaciones
- **Relación con ASRs**: Cumple requisitos de consistencia y mantenibilidad
- **Implementación**: Factories para crear entidades según el contexto y configuración

### **1.3. Propuesta de experimentos de arquitectura (20 puntos)**

#### **Experimento 1: Validación de Rendimiento de Base de Datos**
- **Propósito**: Validar que la base de datos puede manejar 1000 usuarios concurrentes
- **Respuesta Esperada**: Tiempo de respuesta < 3 segundos para consultas críticas
- **Tecnologías**: PostgreSQL, pgBench, JMeter
- **Interpretación**: Si se cumple el SLA, confirmar diseño. Si no, considerar optimizaciones
- **Esfuerzo**: 3 días (1 desarrollador)

#### **Experimento 2: Validación de Escalabilidad de APIs**
- **Propósito**: Verificar que las APIs pueden escalar horizontalmente
- **Respuesta Esperada**: Throughput proporcional al número de instancias
- **Tecnologías**: Docker, Kubernetes, Artillery
- **Interpretación**: Confirmar arquitectura de microservicios si escala linealmente
- **Esfuerzo**: 2 días (1 desarrollador)

#### **Experimento 3: Validación de Disponibilidad**
- **Propósito**: Verificar que el sistema mantiene 99.5% de disponibilidad
- **Respuesta Esperada**: Sistema operativo durante 99.5% del tiempo de prueba
- **Tecnologías**: AWS, CloudWatch, Chaos Engineering
- **Interpretación**: Confirmar estrategia de alta disponibilidad si se cumple el objetivo
- **Esfuerzo**: 4 días (2 desarrolladores)

## **2. Refinamiento estrategia de pruebas (10 puntos)**

### **2.1. Documento de estrategia de pruebas refinado**
- **Pruebas de Carga**: Implementar pruebas de carga con JMeter para validar ASRs de rendimiento
- **Pruebas de Disponibilidad**: Implementar pruebas de disponibilidad con herramientas de monitoreo
- **Pruebas de Escalabilidad**: Implementar pruebas de escalabilidad con Docker y Kubernetes
- **Automatización**: Implementar pipeline de CI/CD para ejecución automática de pruebas

## **3. Plan de trabajo y tablero (10 puntos)**
- [ ] Actualizar tablero con tareas de implementación de patrones
- [ ] Crear milestones para experimentos de arquitectura
- [ ] Asignar recursos para ejecución de experimentos
- [ ] Configurar herramientas de monitoreo y testing
- [ ] Establecer métricas de éxito para experimentos

## **4. Showcase (10 puntos)**
- [ ] Preparar video de 5-10 minutos
- [ ] Mostrar modelos de arquitectura implementados
- [ ] Demostrar patrones de diseño seleccionados
- [ ] Presentar propuesta de experimentos
- [ ] Mostrar estrategia de pruebas refinada
- [ ] Evidenciar actualización del plan de trabajo y tablero
