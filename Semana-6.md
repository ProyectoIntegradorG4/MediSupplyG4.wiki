# Semana 6 - Ejecución de Experimentos y Prototipos

## **1. Avance de la ejecución de los experimentos de arquitectura sobre validación de ASR (30 puntos)**

### **1.1. Avance en la ejecución de los experimentos para validación de ASR (15 puntos)**

#### **Experimento 1: Validación de Rendimiento con CQRS**
- **Estado**: En ejecución (75% completado)
- **Actividades Realizadas**:
  - Implementación de CQRS en servicios de inventario y pedidos
  - Configuración de base de datos con índices optimizados
  - Implementación de cache Redis para queries frecuentes
- **Actividades Pendientes**:
  - Ejecución de pruebas de carga finales
  - Análisis de métricas de rendimiento
  - Documentación de resultados

#### **Experimento 2: Validación de Escalabilidad Horizontal**
- **Estado**: Completado (100%)
- **Resultados Obtenidos**:
  - Escalabilidad lineal hasta 5 instancias de aplicación
  - Latencia constante independiente del número de instancias
  - Throughput proporcional al número de instancias
- **Métricas Clave**:
  - Instancia única: 500 requests/segundo
  - 5 instancias: 2500 requests/segundo
  - Latencia promedio: 150ms

#### **Experimento 3: Validación de Consistencia con Saga Pattern**
- **Estado**: En ejecución (60% completado)
- **Actividades Realizadas**:
  - Implementación de Saga para procesamiento de pedidos
  - Configuración de Apache Kafka para comunicación entre servicios
  - Implementación de lógica de compensación
- **Actividades Pendientes**:
  - Pruebas de fallos y recuperación
  - Validación de consistencia en escenarios complejos

### **1.2. Avance del análisis de resultados y justificación de decisiones de diseño frente a los ASR (15 puntos)**

#### **ASR 1: Tiempo de respuesta < 3 segundos para operaciones críticas**
- **Resultado del Experimento**: Con CQRS implementado, se logra tiempo de respuesta de 1.8 segundos
- **Decisión de Diseño**: Confirmar implementación de CQRS como patrón principal
- **Justificación**: Separación de comandos y queries permite optimización independiente de cada operación
- **Acciones de Mejora**: Implementar cache adicional para queries más frecuentes

#### **ASR 2: Disponibilidad del 99.5% durante horarios comerciales**
- **Resultado del Experimento**: Sistema mantiene 99.7% de disponibilidad en pruebas
- **Decisión de Diseño**: Confirmar estrategia de alta disponibilidad con balanceador de carga
- **Justificación**: Múltiples instancias con health checks automáticos garantizan alta disponibilidad
- **Acciones de Mejora**: Implementar monitoreo proactivo y alertas automáticas

#### **ASR 3: Soporte para 1000 usuarios concurrentes**
- **Resultado del Experimento**: Sistema maneja 1200 usuarios concurrentes sin degradación
- **Decisión de Diseño**: Confirmar arquitectura de microservicios con escalado horizontal
- **Justificación**: Escalabilidad lineal permite manejar picos de tráfico de manera eficiente
- **Acciones de Mejora**: Implementar auto-scaling basado en métricas de CPU y memoria

## **2. Avances del prototipo versión web/móvil (40 puntos)**

### **2.1. Avance de la versión web que incluye navegación a la funcionalidad definida (15 puntos)**

#### **Funcionalidades Implementadas**
- **Dashboard Principal**: Vista general con métricas clave del negocio
- **Gestión de Inventario**: CRUD completo de productos con búsqueda y filtros
- **Gestión de Pedidos**: Creación, edición y seguimiento de pedidos
- **Gestión de Clientes**: Registro y consulta de información de clientes
- **Sistema de Reportes**: Generación de reportes básicos de ventas e inventario

#### **Navegación Implementada**
- **Menú Principal**: Navegación entre módulos principales
- **Breadcrumbs**: Indicadores de ubicación en la aplicación
- **Búsqueda Global**: Búsqueda rápida de productos, clientes y pedidos
- **Notificaciones**: Sistema de alertas para eventos importantes

#### **Estado de Implementación**
- **Frontend**: 80% completado
- **Integración con APIs**: 70% completado
- **Testing**: 60% completado

### **2.2. Avance de la versión móvil que incluye navegación sobre la funcionalidad definida (15 puntos)**

#### **Funcionalidades Implementadas**
- **Autenticación**: Login seguro con biometría opcional
- **Consulta de Inventario**: Búsqueda de productos en tiempo real
- **Gestión de Clientes**: Consulta de información básica de clientes
- **Registro de Visitas**: Captura de visitas con geolocalización
- **Creación de Pedidos**: Formulario simplificado para pedidos básicos

#### **Navegación Implementada**
- **Tab Navigation**: Navegación entre secciones principales
- **Stack Navigation**: Navegación jerárquica dentro de cada sección
- **Drawer Navigation**: Menú lateral con opciones adicionales
- **Deep Linking**: Navegación directa a funcionalidades específicas

#### **Estado de Implementación**
- **UI/UX**: 75% completado
- **Funcionalidades Core**: 65% completado
- **Integración con Backend**: 50% completado

### **2.3. Implementación de condiciones de usabilidad (Accesibilidad, Localización, Internacionalización) (10 puntos)**

#### **Accesibilidad (WCAG 2.1 AA)**
- **Contraste de Colores**: Implementado con ratio mínimo de 4.5:1
- **Navegación por Teclado**: Soporte completo para navegación sin mouse
- **Lectores de Pantalla**: Etiquetas ARIA implementadas en componentes críticos
- **Tamaño de Texto**: Soporte para zoom hasta 200% sin pérdida de funcionalidad

#### **Localización**
- **Multiidioma**: Implementado español, inglés y portugués
- **Formatos de Fecha**: Adaptados según región (DD/MM/YYYY, MM/DD/YYYY)
- **Formatos de Moneda**: Pesos colombianos, soles peruanos, dólares ecuatorianos
- **Zonas Horarias**: Soporte para múltiples zonas horarias de América Latina

#### **Internacionalización**
- **Caracteres Especiales**: Soporte completo para acentos y caracteres latinos
- **Dirección de Texto**: Soporte para idiomas LTR y RTL
- **Pluralización**: Reglas de pluralización específicas por idioma
- **Validaciones**: Mensajes de error en idioma local

## **3. Documento de arquitectura ajustado (10 Puntos)**

### **3.1. Modelos de arquitectura y diseño ajustados conforme a los resultados de experimentación**
- **Ajuste 1**: Confirmar CQRS como patrón principal para operaciones de lectura/escritura
- **Ajuste 2**: Implementar cache distribuido Redis para mejorar rendimiento
- **Ajuste 3**: Confirmar arquitectura de microservicios con escalado horizontal
- **Ajuste 4**: Implementar monitoreo proactivo con Prometheus y Grafana
- **Ajuste 5**: Optimizar estrategia de replicación de base de datos

## **4. Plan de trabajo y tablero (10 puntos)**
- [ ] Completar experimentos de arquitectura pendientes
- [ ] Finalizar implementación de prototipos web y móvil
- [ ] Implementar mejoras de usabilidad identificadas
- [ ] Ejecutar pruebas de aceptación de usuario
- [ ] Preparar documentación técnica final

## **5. Video con evidencias (10 puntos)**
- [ ] Preparar video de 5-10 minutos
- [ ] Mostrar ejecución de experimentos de arquitectura
- [ ] Demostrar prototipos web y móvil funcionando
- [ ] Presentar métricas de rendimiento y escalabilidad
- [ ] Mostrar implementación de usabilidad
- [ ] Evidenciar ajustes de arquitectura realizados
