# Semana 5 - Arquitectura Refinada y Experimentos Finales

## **1. Documento de arquitectura refinado y detallado (40 puntos)**

### **1.1. Vista funcional con modelos de componentes, flujo de control y conectores con responsabilidades definidas (10 puntos)**

#### **Modelo de Componentes Funcionales**
- **Componente de Gestión de Usuarios**: Responsable de autenticación, autorización y gestión de perfiles
- **Componente de Gestión de Productos**: Responsable de catálogo, inventario y características técnicas
- **Componente de Gestión de Pedidos**: Responsable de creación, procesamiento y seguimiento de pedidos
- **Componente de Gestión de Clientes**: Responsable de información de clientes, historial y preferencias
- **Componente de Reportes**: Responsable de generación de reportes y analytics

#### **Flujo de Control**
- **Flujo de Creación de Pedido**: Cliente → Validación → Verificación de Inventario → Confirmación → Procesamiento
- **Flujo de Gestión de Inventario**: Operador → Registro → Validación → Actualización → Notificación
- **Flujo de Autenticación**: Usuario → Credenciales → Validación → Generación de Token → Acceso

#### **Conectores y Responsabilidades**
- **API Gateway**: Responsable de enrutamiento, autenticación y rate limiting
- **Message Queue**: Responsable de comunicación asíncrona entre componentes
- **Database Connector**: Responsable de persistencia y recuperación de datos

### **1.2. Vista de despliegue con modelos de componentes y asignación de componentes y conectores a nodos de ejecución (10 puntos)**

#### **Modelo de Nodos de Ejecución**
- **Nodo Web**: Hosting de aplicación React.js, balanceador de carga
- **Nodo de Aplicación**: Ejecución de servicios backend, APIs REST
- **Nodo de Base de Datos**: Almacenamiento persistente, réplicas de lectura
- **Nodo de Cache**: Redis para sesiones y datos frecuentemente accedidos
- **Nodo de Almacenamiento**: S3 para archivos y documentos

#### **Asignación de Componentes**
- **Frontend Components**: Asignados al Nodo Web
- **Business Logic Services**: Asignados al Nodo de Aplicación
- **Data Access Layer**: Asignados al Nodo de Base de Datos
- **Session Management**: Asignados al Nodo de Cache
- **File Storage**: Asignados al Nodo de Almacenamiento

### **1.3. Vista de información con modelos de datos, flujos de control, estructuras de datos y estrategia de replicación (10 puntos)**

#### **Modelo de Datos**
- **Entidad Usuario**: ID, nombre, email, rol, país, fecha_creacion
- **Entidad Producto**: ID, nombre, descripción, precio, categoría, proveedor
- **Entidad Pedido**: ID, cliente_id, fecha, estado, total, items
- **Entidad Cliente**: ID, nombre, tipo_institucion, pais, gerente_cuenta

#### **Flujos de Control de Datos**
- **Flujo de Creación de Pedido**: Validación → Verificación de Stock → Cálculo de Precio → Persistencia
- **Flujo de Actualización de Inventario**: Verificación de Disponibilidad → Actualización → Notificación
- **Flujo de Autenticación**: Validación de Credenciales → Generación de Token → Almacenamiento de Sesión

#### **Estrategia de Replicación**
- **Replicación Maestro-Esclavo**: Base de datos principal con réplicas de lectura
- **Replicación Síncrona**: Para transacciones críticas (pedidos, pagos)
- **Replicación Asíncrona**: Para datos de reportes y analytics

### **1.4. Patrones de diseño detallado refinado de la semana anterior con razonamiento para la selección y relación con ASRs del proyecto (10 puntos)**

#### **Patrón CQRS (Command Query Responsibility Segregation)**
- **Razonamiento Refinado**: Separación de operaciones de lectura y escritura para optimizar rendimiento
- **Relación con ASRs**: Cumple requisitos de rendimiento y escalabilidad
- **Implementación Refinada**: 
  - Commands: Para operaciones de escritura (crear pedido, actualizar inventario)
  - Queries: Para operaciones de lectura (consultar inventario, reportes)

#### **Patrón Event Sourcing**
- **Razonamiento Refinado**: Mantener historial completo de cambios para auditoría y trazabilidad
- **Relación con ASRs**: Cumple requisitos de cumplimiento regulatorio y trazabilidad
- **Implementación Refinada**: Eventos para cambios de estado de pedidos, inventario y clientes

#### **Patrón Saga**
- **Razonamiento Refinado**: Manejo de transacciones distribuidas complejas (pedidos multi-producto)
- **Relación con ASRs**: Cumple requisitos de consistencia y confiabilidad
- **Implementación Refinada**: Orquestación de pasos para procesamiento de pedidos

## **2. Diseño final de los experimentos que permitan validar o refutar las hipótesis de diseño (30 puntos)**

### **2.1. Experimento 1: Validación de Rendimiento de Base de Datos (Refinado)**
- **Propósito**: Validar que la base de datos puede manejar 1000 usuarios concurrentes con CQRS implementado
- **Respuesta Esperada**: Tiempo de respuesta < 2 segundos para consultas críticas (mejora del 33%)
- **Interpretación de Resultados**: 
  - Si se cumple: Confirmar implementación de CQRS
  - Si no se cumple: Considerar optimizaciones adicionales o cambio de estrategia
- **Tecnologías**: PostgreSQL 15, pgBench, JMeter, Prometheus
- **Esfuerzo Asociado**: 4 días (2 desarrolladores)

### **2.2. Experimento 2: Validación de Escalabilidad Horizontal (Refinado)**
- **Propósito**: Verificar que las APIs pueden escalar horizontalmente con Event Sourcing
- **Respuesta Esperada**: Throughput proporcional al número de instancias con latencia constante
- **Interpretación de Resultados**:
  - Si escala linealmente: Confirmar arquitectura de microservicios con Event Sourcing
  - Si no escala: Identificar cuellos de botella y optimizar
- **Tecnologías**: Docker, Kubernetes, Artillery, Jaeger para tracing
- **Esfuerzo Asociado**: 3 días (2 desarrolladores)

### **2.3. Experimento 3: Validación de Consistencia con Saga Pattern (Refinado)**
- **Propósito**: Verificar que las transacciones distribuidas mantienen consistencia
- **Respuesta Esperada**: 100% de consistencia en transacciones exitosas, rollback automático en fallos
- **Interpretación de Resultados**:
  - Si se mantiene consistencia: Confirmar implementación de Saga
  - Si hay inconsistencias: Revisar lógica de compensación
- **Tecnologías**: Apache Kafka, Temporal, Chaos Engineering tools
- **Esfuerzo Asociado**: 5 días (3 desarrolladores)

## **3. Refinamiento estrategia de pruebas (10 puntos)**

### **3.1. Documento de estrategia de pruebas refinado**
- **Pruebas de Carga con CQRS**: Validar separación de comandos y queries
- **Pruebas de Consistencia**: Validar Event Sourcing y Saga Pattern
- **Pruebas de Trazabilidad**: Validar auditoría completa de cambios
- **Pruebas de Recuperación**: Validar recuperación ante fallos con Event Sourcing

## **4. Plan de trabajo y tablero (10 puntos)**
- [ ] Implementar CQRS en servicios críticos
- [ ] Implementar Event Sourcing para entidades principales
- [ ] Implementar Saga Pattern para transacciones complejas
- [ ] Ejecutar experimentos de validación
- [ ] Analizar resultados y ajustar arquitectura

## **5. Showcase (10 puntos)**
- [ ] Preparar video de 5-10 minutos
- [ ] Mostrar arquitectura refinada implementada
- [ ] Demostrar patrones de diseño refinados
- [ ] Presentar resultados de experimentos
- [ ] Mostrar estrategia de pruebas actualizada
- [ ] Evidenciar implementación de mejoras arquitectónicas
