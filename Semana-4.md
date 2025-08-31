# Semana 4 - Modelos de Arquitectura y Patrones de Diseño

## **1. Hoja de trabajo con avance de los modelos de arquitectura, patrones detallados y experimento (70 puntos)**

### **1.1. Se incluyen los modelos de arquitectura (vista funcional, de despliegue y de información con sus respectivos modelos) (20 puntos)**

#### **Vista Funcional**
>- **Modelo de Casos de Uso**: 
>Este modelo representa las interacciones principales entre los actores y el sistema MediSupply, mostrando las funcionalidades clave organizadas en módulos funcionales.
>   - **Actores por canal:** **Canal Móvil** (Gerentes de Cuenta y Clientes Institucionales) y **Canal Web** (Administradores de Compras, Ventas, Supervisores y Admin. Sistema), diferenciados por colores según su tipo de acceso.
>   - **Sistemas externos:** Proveedores, Sistema de Mapas y Sensores IoT, que proporcionan integraciones mediante APIs externas con patrones de resiliencia.
>   - **Casos de uso organizados:** Funcionalidades agrupadas por dominio (Autenticación, Gestión Comercial, Transacciones, Inventario, Operaciones) reflejando la arquitectura modular orientada a microservicios.
>   - **Escenarios críticos:** Incluye métricas de calidad específicas (99.95% disponibilidad, <3s latencia, 100 pedidos/min) como notas arquitectónicas.


<img width="1183" height="2713" alt="casosdeuso" src="https://github.com/user-attachments/assets/b313d509-0ff3-4fb6-bd8d-1e071ee09b34" />


***

>- **Modelo de Actividades**: 
>Se representan los flujos de trabajo del sistema MediSupply para la gestión distribuida de pedidos según las historias de usuario del MVP. El >diagrama muestra la coordinación entre servicios para completar la creación de pedidos, consultas de inventario en tiempo real, y programación de >entregas de manera eficiente y robusta.

#### **Servicios**

- **Aplicación Móvil**: Interfaz de usuario para creación y seguimiento de pedidos (HU-MOV-005/008)
- **Gateway de API**: Punto de entrada con validación de seguridad y enrutamiento
- **Servicio de Pedidos**: Coordinador principal para gestión de estados de pedidos (HU-MOV-009)
- **Servicio de Inventario**: Consultas de stock en tiempo real (<2s) (HU-MOV-005/008)
- **Servicio de Logística**: Programación y seguimiento de entregas (HU-MOV-010)

#### **Flujo Principal de Trabajo**

1. **Creación del Pedido**: El usuario inicia la creación desde la aplicación móvil (HU-MOV-005/008)
2. **Validación de Entrada**: Gateway de API procesa la autenticación del usuario
3. **Coordinación Central**: Servicio de Pedidos coordina el proceso distribuido
4. **Consulta de Inventario**: Verificación de disponibilidad en tiempo real (<2s)
5. **Programación de Entrega**: Servicio de Logística programa la entrega (HU-MOV-010)
6. **Confirmación Final**: Se actualiza el estado del pedido y se notifica al usuario

#### **Decisiones y Puntos de Control**

El proceso incluye puntos de decisión que determinan el flujo del pedido:
- **Validación de Datos**: Verificación de la información del pedido
- **Disponibilidad de Stock**: Confirmación de existencias antes de proceder
- **Programación de Entrega**: Verificación de disponibilidad para entrega

#### **Manejo de Errores**

Se implementa compensación automática para mantener la consistencia cuando ocurren fallos:
- **Stock no disponible**: Cancelación del pedido con notificación al usuario
- **Error en entrega**: Liberación automática del stock reservado y cancelación del pedido

#### **Características del Sistema**

- **Consulta en tiempo real**: Verificación instantánea de inventario disponible
- **Procesamiento distribuido**: Coordinación entre múltiples servicios del sistema
- **Control de transacciones**: Manejo consistente de operaciones de pedido
- **Notificaciones**: Actualización de estados y confirmaciones al usuario

### **Estados de Pedidos**

El sistema maneja los siguientes estados según la historia de usuario HU-MOV-009:
- **Pendiente**: Estado inicial al crear el pedido
- **Procesando**: Validación y preparación del pedido
- **Enviado**: Pedido en tránsito hacia el cliente
- **Entregado**: Pedido completado exitosamente

<img width="1257" height="2724" alt="actividad-saga-pedidos" src="https://github.com/user-attachments/assets/75e132c7-2e69-4349-ae13-ab3154280af7" />

>    - **Diagrama de secuencia de actividades:**
>    Se muestra la coordinación de varios microservicios que manejan transacciones distribuidas y asegurar la consistencia del sistema utilizando el patrón Saga. Cada servicio ejecuta sus tareas localmente y envía eventos para avanzar o compensar acciones en caso de fallo, garantizando la resiliencia y escalabilidad propias de una arquitectura de microservicios distribuida.

```mermaid
sequenceDiagram
    participant C as Cliente
    participant AG as API Gateway
    participant OS as Orden Service
    participant IS as Inventario Service
    participant PS as Pago Service
    participant LS as Logística Service
    participant NS as Notificación Service

    Note over C,NS: Patrón Saga - Transacción Distribuida

    C->>AG: POST /pedidos
    AG->>OS: Crear Orden
    OS->>OS: Validar Datos
    OS-->>AG: Orden Creada (ID: 12345)
    
    Note over OS,IS: Paso 1: Reservar Inventario
    OS->>IS: Reservar Productos
    alt Stock Disponible
        IS->>IS: Reservar Items
        IS-->>OS: Reserva Exitosa
        
        Note over OS,PS: Paso 2: Procesar Pago
        OS->>PS: Procesar Pago
        alt Pago Exitoso
            PS-->>OS: Pago Confirmado
            
            Note over OS,LS: Paso 3: Crear Envío
            OS->>LS: Crear Envío
            LS->>LS: Asignar Ruta
            LS-->>OS: Envío Programado
            
            Note over OS,NS: Paso 4: Notificar Cliente
            OS->>NS: Enviar Confirmación
            NS->>C: Pedido Confirmado
            
        else Pago Fallido
            PS-->>OS: Error en Pago
            Note over OS,IS: Compensación: Liberar Reserva
            OS->>IS: Cancelar Reserva
            IS-->>OS: Reserva Liberada
            OS->>NS: Notificar Error
            NS->>C: Pedido Rechazado
        end
        
    else Sin Stock
        IS-->>OS: Stock Insuficiente
        OS->>NS: Notificar Sin Stock
        NS->>C: Productos No Disponibles
    end
```

## Tabla de Convenciones de Diagramas de Actividades

| Elemento             | Representación                     | Descripción                                                                       |
|----------------------|----------------------------------|-----------------------------------------------------------------------------------|
| 🟢 Estado Inicial     | Círculo verde                    | Punto de inicio del flujo de actividades                                          |
| 🔵 Actividad          | Rectángulo azul                  | Acción o proceso que se ejecuta                                                  |
| 🟡 Decisión           | Rombo amarillo                  | Punto donde se toma una decisión condicional                                     |
| 🟣 Paralelismo        | Rectángulo púrpura               | Actividades que se ejecutan concurrentemente                                    |
| 🔴 Estado Final       | Círculo rojo                    | Punto donde termina el flujo de actividades                                      |
| ⚪ Servicio Externo    | Rectángulo gris                 | Módulos o servicios externos integrados al flujo                                 |
| Carriles (Swimlane)  | Área sombreada                  | División lógica del diagrama según responsables o servicios                      |



>- **Modelo de Estados**
>     Se representan los ciclos de vida y transiciones válidas para las entidades principales de MediSupply: Pedido, Inventario y Ruta de Entrega. Cada diagrama establece las reglas de negocio que gobiernan los cambios de estado y asegura la consistencia en el comportamiento del sistema.
>    - **Diagrama de Estados - Entidad Pedido**: 
>    Abarca desde la creación hasta la finalización, incluyendo validación, procesamiento, logística y facturación con manejo completo de excepciones.

```mermaid
stateDiagram-v2
    classDef initial fill:#C8E6C9,stroke:#2E7D32,stroke-width:3px,color:#1B5E20,font-weight:bold
    classDef active fill:#E3F2FD,stroke:#1976D2,stroke-width:2px,color:#0D47A1,font-weight:bold
    classDef process fill:#FFF9C4,stroke:#F57F17,stroke-width:2px,color:#E65100,font-weight:bold
    classDef final fill:#FFCDD2,stroke:#C62828,stroke-width:3px,color:#B71C1C,font-weight:bold
    classDef error fill:#FFEBEE,stroke:#D32F2F,stroke-width:2px,color:#C62828,font-weight:bold

    [*] --> Creado : Cliente crea pedido
    
    Creado --> Validado : Validar datos
    Creado --> Cancelado : Cliente cancela
    
    Validado --> Confirmado : Stock disponible
    Validado --> Rechazado : Sin stock/Error validación
    
    Confirmado --> EnProceso : Iniciar preparación
    Confirmado --> Cancelado : Cliente/Admin cancela
    
    EnProceso --> Preparado : Productos alistados
    EnProceso --> Cancelado : Error en preparación
    
    Preparado --> Despachado : Asignar a ruta
    Preparado --> Cancelado : Cancelación tardía
    
    Despachado --> EnTransito : Vehículo en ruta
    Despachado --> Devuelto : Error en despacho
    
    EnTransito --> Entregado : Entrega exitosa
    EnTransito --> Devuelto : Cliente rechaza
    EnTransito --> Perdido : Pérdida en tránsito
    
    Entregado --> Facturado : Generar factura
    Entregado --> DevolucionParcial : Devolución parcial
    
    Facturado --> Completado : Pago confirmado
    Facturado --> PendientePago : Pago diferido
    
    PendientePago --> Completado : Pago recibido
    PendientePago --> Vencido : Plazo agotado
    
    DevolucionParcial --> Completado : Proceso finalizado
    
    Cancelado --> [*]
    Rechazado --> [*]
    Completado --> [*]
    Devuelto --> [*]
    Perdido --> [*]
    Vencido --> [*]

    %% Aplicar estilos
    class Creado initial
    class Validado,Confirmado,EnProceso,Preparado,Despachado,EnTransito,Entregado,Facturado active
    class PendientePago,DevolucionParcial process
    class Completado final
    class Cancelado,Rechazado,Devuelto,Perdido,Vencido error
```

>    -**Diagrama de Estados - Entidad Inventario**
>    Controla el flujo desde solicitud hasta disposición final, incluyendo calidad, vencimientos y alertas para productos médicos críticos.

```mermaid
stateDiagram-v2
    classDef initial fill:#C8E6C9,stroke:#2E7D32,stroke-width:3px,color:#1B5E20,font-weight:bold
    classDef active fill:#E3F2FD,stroke:#1976D2,stroke-width:2px,color:#0D47A1,font-weight:bold
    classDef warning fill:#FFF9C4,stroke:#F57F17,stroke-width:2px,color:#E65100,font-weight:bold
    classDef critical fill:#FFEBEE,stroke:#D32F2F,stroke-width:2px,color:#C62828,font-weight:bold

    [*] --> Solicitado : Orden de compra creada
    
    Solicitado --> EnTransito : Proveedor confirma envío
    Solicitado --> Cancelado : Cancelar orden
    
    EnTransito --> Recibido : Mercancía llega a bodega
    EnTransito --> Perdido : Pérdida en tránsito
    
    Recibido --> Inspeccion : Iniciar control calidad
    
    Inspeccion --> Disponible : Aprobado
    Inspeccion --> Rechazado : No cumple estándares
    Inspeccion --> Cuarentena : Requiere análisis adicional
    
    Cuarentena --> Disponible : Análisis aprobado
    Cuarentena --> Rechazado : Análisis reprobado
    
    Disponible --> Reservado : Asignado a pedido
    Disponible --> StockBajo : Cantidad < mínimo
    Disponible --> PorVencer : Próximo vencimiento
    
    Reservado --> Despachado : Enviado a cliente
    Reservado --> Disponible : Reserva cancelada
    
    Despachado --> Vendido : Entrega confirmada
    Despachado --> Devuelto : Cliente devuelve
    
    StockBajo --> Disponible : Reabastecido
    StockBajo --> Agotado : Stock = 0
    
    PorVencer --> Disponible : Vendido a tiempo
    PorVencer --> Vencido : Fecha expirada
    
    Devuelto --> Disponible : Producto en buen estado
    Devuelto --> Dañado : Producto deteriorado
    
    Vencido --> Descartado : Eliminado del inventario
    Dañado --> Descartado : Eliminado del inventario
    Rechazado --> Descartado : Eliminado del inventario
    Agotado --> [*] : Producto sin stock
    Vendido --> [*] : Transacción completada
    Descartado --> [*] : Proceso finalizado
    Cancelado --> [*]
    Perdido --> [*]

    %% Aplicar estilos
    class Solicitado initial
    class EnTransito,Recibido,Inspeccion,Disponible,Reservado,Despachado active
    class Cuarentena,StockBajo,PorVencer,Devuelto warning
    class Agotado,Vencido,Dañado,Rechazado,Perdido,Cancelado,Descartado critical
```

>    -**Diagrama de Estados - Entidad Ruta de Entrega** 
>    Gestiona la logística desde planificación hasta cierre, con optimización dinámica y seguimiento detallado de entregas.

```mermaid
stateDiagram-v2
    classDef initial fill:#C8E6C9,stroke:#2E7D32,stroke-width:3px,color:#1B5E20,font-weight:bold
    classDef active fill:#E3F2FD,stroke:#1976D2,stroke-width:2px,color:#0D47A1,font-weight:bold
    classDef process fill:#FFF9C4,stroke:#F57F17,stroke-width:2px,color:#E65100,font-weight:bold
    classDef final fill:#E8F5E8,stroke:#4CAF50,stroke-width:3px,color:#2E7D32,font-weight:bold
    classDef error fill:#FFEBEE,stroke:#D32F2F,stroke-width:2px,color:#C62828,font-weight:bold

    [*] --> Planificada : Sistema crea ruta
    
    Planificada --> Optimizada : Calcular mejor ruta
    Planificada --> Cancelada : Pedidos cancelados
    
    Optimizada --> Asignada : Asignar vehículo y conductor
    Optimizada --> Replanificada : Cambios en pedidos
    
    Replanificada --> Optimizada : Nueva optimización
    
    Asignada --> Iniciada : Conductor inicia recorrido
    Asignada --> Cancelada : Problemas operativos
    
    Iniciada --> EnCurso : Primera entrega iniciada
    Iniciada --> Suspendida : Problemas en ruta
    
    EnCurso --> Pausada : Descanso/Parada técnica
    EnCurso --> Completada : Todas las entregas realizadas
    EnCurso --> Suspendida : Emergencia/Problema
    
    Pausada --> EnCurso : Reanudar recorrido
    Pausada --> Suspendida : Problema durante pausa
    
    Suspendida --> EnCurso : Problema resuelto
    Suspendida --> Abortada : Imposible continuar
    
    Completada --> Cerrada : Documentación completa
    
    Abortada --> [*] : Ruta terminada anormalmente
    Cancelada --> [*] : Ruta no ejecutada
    Cerrada --> [*] : Ruta finalizada exitosamente

    %% Estados compuestos para En Curso
    state EnCurso {
        [*] --> PrimerDestino
        PrimerDestino --> EnRuta : Salir hacia destino
        EnRuta --> EnEntrega : Llegar a destino
        EnEntrega --> SiguienteDestino : Entrega completada
        SiguienteDestino --> EnRuta : Más destinos pendientes
        SiguienteDestino --> [*] : Último destino completado
    }

    %% Aplicar estilos
    class Planificada initial
    class Optimizada,Asignada,Iniciada,EnCurso,Pausada active
    class Replanificada,Suspendida process
    class Completada,Cerrada final
    class Cancelada,Abortada error
```
> ## Tabla de Convenciones de Diagramas de Estado

| Elemento               | Representación               | Descripción                                                 |
|------------------------|------------------------------|-------------------------------------------------------------|
| 🟢 Estado Inicial       | Círculo verde                | Estado de partida de la entidad                             |
| 🔵 Estado Activo        | Rectángulo azul              | Estados normales de operación                               |
| 🟡 Estado de Proceso    | Rectángulo amarillo          | Estados que requieren atención o procesamiento especial     |
| 🟢 Estado Final Exitoso | Rectángulo verde             | Finalización exitosa del ciclo de vida                      |
| 🔴 Estado de Error      | Rectángulo rojo              | Estados de excepción o terminación anómala                  |
| ➡️ Transición           | Flecha etiquetada            | Cambio de estado con evento disparador                      |
| ⚫ Estado Compuesto      | Rectángulo con subestados    | Estado que contiene otros estados internos                  |


***

#### **Vista de Despliegue**
- **Modelo de Nodos**: [Descripción del modelo]
- **Modelo de Componentes**: [Descripción del modelo]
- **Modelo de Conectores**: [Descripción del modelo]

#### **Vista de Información**
- **Modelo de Datos**: [Descripción del modelo]
- **Modelo de Flujos de Control**: [Descripción del modelo]
- **Estructuras de Datos**: [Descripción del modelo]
- **Estrategia de Replicación**: [Descripción del modelo]

### **1.2. Se incluyen el diseño detallado de arquitectura con los patrones de diseño detallado. Se explica el razonamiento para la selección de dichos patrones y su relación con los ASRs del proyecto (30 puntos)**

### Patrón: Microservicios con API Gateway
- **Razonamiento:** Permite independencia de cada módulo (Inventario, Órdenes, Ruteo, etc.), escalabilidad y resiliencia. El API Gateway centraliza seguridad y enrutamiento.  
- **Relación con ASRs:**
  - Escalabilidad → despliegue independiente de cada servicio.  
  - Seguridad → autenticación/autorización centralizadas.  
  - Disponibilidad → resiliencia por aislamiento de fallas.  
- **Implementación:** AWS API Gateway expone endpoints hacia servicios en EKS, con balanceo de carga y políticas de seguridad perimetral.  

### Patrón: Event-Driven Architecture (EDA) / Event Bus
- **Razonamiento:** Los servicios publican y consumen eventos (p. ej. `OrdenConfirmada`, `InventarioReservado`), lo que reduce acoplamiento y facilita consistencia eventual.  
- **Relación con ASRs:**
  - Consistencia eventual en operaciones distribuidas.  
  - Escalabilidad en escenarios de alto volumen de órdenes.  
- **Implementación:** Kafka / SNS-SQS como bus de eventos, con patrón Outbox para confiabilidad en la publicación.  


### Patrón: CQRS (Command Query Responsibility Segregation)
- **Razonamiento:** Separar lectura y escritura en el dominio de pedidos e inventario permite optimizar consultas sin comprometer transacciones críticas.  
- **Relación con ASRs:**
  - Desempeño → consultas rápidas en vistas especializadas.  
  - Consistencia → comandos con transacciones atómicas, lecturas con consistencia eventual.  
- **Implementación:** PostgreSQL para escrituras críticas; MongoDB / vistas materializadas para consultas de reporting.  


### Patrón: Saga Pattern (Orquestación de transacciones distribuidas)
- **Razonamiento:** Los procesos como *crear pedido → reservar inventario → planificar ruta → notificar cliente* involucran múltiples servicios; las sagas aseguran compensación en caso de fallos.  
- **Relación con ASRs:**
  - Resiliencia ante fallas parciales.  
  - Consistencia distribuida.  
- **Implementación:** Orquestación con un coordinador de saga (p. ej. Temporal.io o implementación custom en el bus de eventos).  


### Patrón: Circuit Breaker
- **Razonamiento:** Protege al sistema cuando fallan servicios externos (ej. pasarelas de pago o servicios de mapas).  
- **Relación con ASRs:**
  - Disponibilidad y tolerancia a fallos.  
  - Evita cascadas de errores.  
- **Implementación:** Configuración en los microservicios vía librerías de resiliencia (p. ej. Resilience4j en Node/Java, AWS SDK retries).  

---

### **1.3. Se proponen los experimentos de arquitectura, para validar o refutar las hipótesis de diseño. La propuesta incluye el propósito, respuesta esperada, tecnologías asociadas, interpretación de resultado y esfuerzo asociado (20 puntos)**

#### **Experimento 1: Validación de Diseño para Carga Masiva de Productos Médicos**
- [Experimento Carga Masiva de Productos Médicos](ExperimentoCargaMasivaProductos)

#### **Experimento 2: Experimento de Registro de Clientes Institucionales desde APP Móvil con Validación de Lista Blanca**
- [Experimento Registro Clientes](ExperimentoRegistroClientesInstitucionales)
- [Vista Arquitectura Registro Clientes](VistasArquitecturaRegistroClientes)

## **2. Refinamiento estrategia de pruebas (10 puntos)**

### **2.1. Documento de estrategia de pruebas refinado - si aplica (10 puntos)**
- **Pruebas de Carga**: [Descripción de las pruebas de carga]
- **Pruebas de Disponibilidad**: [Descripción de las pruebas de disponibilidad]
- **Pruebas de Escalabilidad**: [Descripción de las pruebas de escalabilidad]
- **Automatización**: [Descripción de la automatización]

## **3. Plan de trabajo y tablero (10 puntos)**
[Tablero de Actividades](https://uniandes-team-4.atlassian.net/jira/core/projects/PIDA/board?filter=&groupBy=status)<br>
[Tablero de HU](https://uniandes-team-4.atlassian.net/jira/software/projects/ECS/boards/1)


