# Semana 4 - Modelos de Arquitectura y Patrones de Diseño

## **1. Hoja de trabajo con avance de los modelos de arquitectura, patrones detallados y experimento (70 puntos)**

### **1.1. Se incluyen los modelos de arquitectura (vista funcional, de despliegue y de información con sus respectivos modelos) (20 puntos)**

#### **Vista Funcional**
>- **Modelo de Casos de Uso**: 
>Este modelo representa las interacciones principales entre los actores y el sistema MediSupply, mostrando las funcionalidades clave organizadas en módulos funcionales.
>   - **Actores internos:** Comprador, Logística, Fuerza de Ventas y Clientes Institucionales, que representan a los usuarios principales del sistema.
>   - **Actores externos:** Proveedores, Sistema de Mapas, Entidades Regulatorias y Sensores IoT, que interactúan con MediSupply a través de integraciones.
>   - **Casos de uso:** Funciones y procesos del sistema organizados en módulos que reflejan la arquitectura modular y distribuida.
>   - **Sistema:** Define el alcance de MediSupply frente a los sistemas externos.

```mermaid
graph TB
    %% Estilos basados en UML estándar
    classDef actor fill:#E8F4FD,stroke:#1565C0,stroke-width:2px,color:#0D47A1,font-weight:bold
    classDef usecase fill:#E8F5E8,stroke:#2E7D32,stroke-width:2px,color:#1B5E20,font-weight:bold,border-radius:50px
    classDef system fill:#FFF3E0,stroke:#E65100,stroke-width:3px,color:#BF360C,font-weight:bold
    classDef external fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px,color:#4A148C,font-weight:bold
    classDef module fill:#FAFAFA,stroke:#616161,stroke-width:1px,color:#424242,font-style:italic

    %% Sistema 
    subgraph MediSupply["SISTEMA MEDISUPPLY"]
        direction TB
        
        %% Casos de uso principales organizados por módulos
        subgraph Catalogo["CATÁLOGO"]
            UC1((Gestionar<br/>Proveedores))
            UC2((Registrar<br/>Productos))
            UC3((Mantener<br/>Certificaciones))
        end
        
        subgraph Compras["COMPRAS"]
            UC4((Crear Orden<br/>de Compra))
            UC5((Recibir<br/>Mercancía))
            UC6((Conciliar<br/>Compras))
        end
        
        subgraph Inventario["INVENTARIO"]
            UC7((Consultar<br/>Stock))
            UC8((Reservar<br/>Productos))
            UC9((Gestionar<br/>Vencimientos))
        end
        
        subgraph Ordenes["ÓRDENES"]
            UC10((Crear<br/>Pedido))
            UC11((Confirmar<br/>Orden))
            UC12((Cancelar<br/>Pedido))
        end
        
        subgraph Logistica["LOGÍSTICA"]
            UC13((Planificar<br/>Rutas))
            UC14((Asignar<br/>Vehículos))
            UC15((Rastrear<br/>Entregas))
        end
        
        subgraph CRM["CLIENTES"]
            UC16((Registrar<br/>Clientes))
            UC17((Gestionar<br/>Visitas))
            UC18((Generar<br/>Reportes))
        end
        
        subgraph Analytics["ANALÍTICA"]
            UC19((Generar<br/>Recomendaciones))
            UC20((Procesar<br/>Alertas))
            UC21((Análisis<br/>Predictivo))
        end
    end

    %% Actores principales
    A1[Comprador]
    A2[Usuario<br/>Logística]
    A3[Fuerza<br/>de Ventas]
    A4[Cliente<br/>Institucional]
    
    %% Actores externos (sistemas)
    A5[Proveedores]
    A6[Sistema<br/>de Mapas]
    A7[Entidades<br/>Regulatorias]
    A8[Sensores<br/>IoT]

    %% Convenciones
    subgraph Convenciones["CONVENCIONES"]
        direction LR
        Conv1[Actor Interno]
        Conv2((Caso de Uso))
        Conv3[Actor Externo]
        Conv4[Sistema Principal]
        Conv5[Módulo Funcional]
    end

    %% Aplicar estilos
    class A1,A2,A3,A4 actor
    class A5,A6,A7,A8 external
    class UC1,UC2,UC3,UC4,UC5,UC6,UC7,UC8,UC9,UC10,UC11,UC12,UC13,UC14,UC15,UC16,UC17,UC18,UC19,UC20,UC21 usecase
    class MediSupply system
    class Catalogo,Compras,Inventario,Ordenes,Logistica,CRM,Analytics module
    class Conv1 actor
    class Conv2 usecase
    class Conv3 external
    class Conv4 system
    class Conv5 module

    %% Relaciones Actor-Caso de Uso
    A1 --- UC1
    A1 --- UC2
    A1 --- UC4
    A1 --- UC5
    A1 --- UC6
    A1 --- UC19
    
    A2 --- UC7
    A2 --- UC8
    A2 --- UC9
    A2 --- UC11
    A2 --- UC13
    A2 --- UC14
    A2 --- UC15
    
    A3 --- UC10
    A3 --- UC16
    A3 --- UC17
    A3 --- UC18
    
    A4 --- UC10
    A4 --- UC12
    A4 --- UC15
    
    A5 --- UC1
    A5 --- UC2
    A5 --- UC5
    
    A6 --- UC13
    A7 --- UC3
    A8 --- UC15
```

***

>- **Modelo de Actividades**: 
>Se representan los flujos de trabajo y procesos internos del sistema MediSupply, mostrando la secuencia de actividades, decisiones, y puntos de sincronización necesarios para completar las funcionalidades principales. se detalla cómo se ejecutan los procesos, incluyendo flujos paralelos, decisiones condicionales y estados de espera.
>    - **Flujo Gestión de Pedidos**:
>    Aqui se detalla el proceso para la creación y gestión de pedidos, incluye decisiones sobre validación, disponibilidad de stock y pago, así como actividades que se ejecutan en paralelo para optimizar el proceso, coordinando servicios internos y externos.
```mermaid
flowchart TD
    %% Estilos profesionales para actividades
    classDef start fill:#C8E6C9,stroke:#2E7D32,stroke-width:3px,color:#1B5E20,font-weight:bold
    classDef activity fill:#E3F2FD,stroke:#1976D2,stroke-width:2px,color:#0D47A,font-weight:bold
    classDef decision fill:#FFF9C4,stroke:#F57F17,stroke-width:2px,color:#E65100,font-weight:bold
    classDef parallel fill:#F3F5FA,stroke:#7A7A9D,stroke-width:2px,color:#4A4A6C,font-weight:bold
    classDef endstate fill:#FFCDD2,stroke:#C62828,font-weight:bold
    classDef external fill:#F5F5F5,stroke:#616161,stroke-width:2px,color:#424242,font-style:italic

    %% Estados inicial y final
    Start([🟢 Inicio: Crear Pedido])
    End1([🔴 Pedido Completado])
    End2([🔴 Pedido Cancelado])

    %% Actividades principales
    A1[Validar Cliente]
    A2[Verificar Disponibilidad Stock]
    A3[Calcular Precios y Descuentos]
    A4[Crear Orden en Sistema]
    A5[Procesar Pago]
    A6[Reservar Productos]
    A7[Generar Factura]
    A8[Planificar Ruta de Entrega]
    A9[Asignar Vehículo]
    A10[Notificar Cliente]
    A11[Registrar en Auditoría]

    %% Puntos de decisión
    D1{Cliente Válido?}
    D2{Stock Disponible?}
    D3{Pago Exitoso?}
    D4{¿Entrega Inmediata?}

    %% Procesos paralelos
    P1[Actualizar Inventario]
    P2[Generar Documentos]
    P3[Enviar Notificaciones]

    %% Servicios externos
    E1[Validar con Sistema Bancario]
    E2[Consultar Sistema de Rutas]

    %% Flujo principal
    Start --> A1
    A1 --> D1
    D1 -->|Sí| A2
    D1 -->|No| End2
    A2 --> D2
    D2 -->|Sí| A3
    D2 -->|No| End2
    A3 --> A4
    A4 --> A5
    A5 --> E1
    E1 --> D3
    D3 -->|Sí| A6
    D3 -->|No| End2

    %% Procesos paralelos después de reserva
    A6 --> P1
    A6 --> P2
    A6 --> P3
    
    P1 --> A7
    P2 --> A7
    P3 --> A7

    A7 --> D4
    D4 -->|Sí| A8
    D4 -->|No| A10
    A8 --> E2
    E2 --> A9
    A9 --> A10
    A10 --> A11
    A11 --> End1

    %% Aplicar estilos
    class Start start
    class A1,A2,A3,A4,A5,A6,A7,A8,A9,A10,A11 activity
    class D1,D2,D3,D4 decision
    class P1,P2,P3 parallel
    class E1,E2 external
    class End1,End2 endstate
```

>    - **Flujo Gestión de Inventarios**:
>    Se representa el proceso de control y actualización del inventario, abarcando desde la solicitud de reabastecimiento hasta la confirmación y actualización de stock. se representa la coordinación entre módulos de catálogo, compras, inventario y alertas para mantener la calidad y disponibilidad del inventario.

```mermaid
flowchart TD
    %% Estilos reutilizados
    classDef start fill:#C8E6C9,stroke:#14532d,stroke-width:3px,color:#1b5e20,font-weight:bold
    classDef activity fill:#e3f2fd,stroke:#1976d2,stroke-width:2px,color:#0d47a,font-weight:bold
    classDef decision fill:#fff9c4,stroke:#f57f17,stroke-width:2px,color:#e65100,font-weight:bold
    classDef swimlane fill:#fafafa,stroke:#9e9e9e,stroke-width:1px,color:#424242
    classDef endstate fill:#ffcdd2,stroke:#c62828,stroke-width:3px,color:#b71c1c,font-weight:bold

    %% Carriles (Swimlanes) por servicio
    subgraph Catalogo["SERVICIO CATÁLOGO"]
        direction TB
        S1([Solicitud de Reabastecimiento])
        A1[Consultar Políticas de Inventario]
        A2[Evaluar Proveedores]
    end

    subgraph Compras["SERVICIO COMPRAS"]
        direction TB
        A3[Crear Orden de Compra]
        A4[Enviar a Proveedor]
        A5[Confirmar Recepción]
    end

    subgraph Inventario["SERVICIO INVENTARIO"]
        direction TB
        D1{Stock < Mínimo?}
        A6[Actualizar Stock]
        A7[Verificar Vencimientos]
        A8[Registrar Ubicación]
        E1([Stock Actualizado])
    end

    subgraph Alertas["SERVICIO DE ALERTAS"]
        direction TB
        A9[Generar Alerta]
        A10[Notificar Responsables]
    end

    %% Flujo principal
    S1 --> A1
    A1 --> D1
    D1 -->|Sí| A2
    D1 -->|No| E1
    A2 --> A3
    A3 --> A4
    A4 --> A5
    A5 --> A6
    A6 --> A7
    A7 --> A8
    A8 --> E1

    %% Flujo de alertas (paralelo)
    A1 --> A9
    A9 --> A10

    %% Aplicar estilos
    class S1,E1 start
    class A1,A2,A3,A4,A5,A6,A7,A8,A9,A10 activity
    class D1 decision
    class Catalogo,Compras,Inventario,Alertas swimlane
```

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
- **Propósito**: 

El objetivo principal es validar, en el contexto de MediSupply, que la arquitectura propuesta basada en microservicios Python, orquestación serverless y despliegue en AWS (con paridad local mediante Docker) es capaz de soportar de manera confiable y eficiente la carga masiva de productos médicos. El objetivo es demostrar que el sistema puede manejar volúmenes de datos propios de una cadena de suministro multinacional (más de 5,500 SKUs activos y crecimiento proyectado al doble en 5 años) con los atributos de calidad exigidos: disponibilidad ≥ 99.95%, latencia de consultas ≤ 2 segundos, seguridad regulatoria y trazabilidad end-to-end. Para ello se construirá un prototipo mínimo del flujo de ingestión y se medirán resultados de forma objetiva; con esa evidencia se decidirá mantener, ajustar o replantear el diseño.

Los puntos de sensibilidad clave son: la variabilidad y calidad de datos, la capacidad de Aurora y tamaño de lote (5K–50K filas) que impactan throughput y locks, la configuración de memoria y concurrencia de Lambdas (afecta duración y costos), la latencia de eventos S3→Step Functions y cuotas de servicios (API Gateway, Aurora connections), además de factores de seguridad/regulación (KMS, WAF, residencia de datos) y costos operativos. Estos elementos definen la estabilidad, eficiencia y sostenibilidad del diseño, y son los que se medirán y ajustarán en el experimento.


- **Respuesta Esperada**: 
  * **Procesar 250K filas en ≤ 20 minutos (≥ 12.5K filas/min), error ≤ 0.1%, DLQ=0**
      - MediSupply hoy maneja 5.500+ SKUs y quiere crecer; la carga masiva debe escalar a volúmenes grandes sin re-trabajo manual.

      - Caso de estrés realista: fijamos  250K filas (150–300 MB en CSV) es alto, pero alcanzable para un MVP serio. Es varias veces el catálogo actual y simula escenarios de onboarding de nuevos proveedores/países.

      - Capacidad técnica: el pipeline S3 → Step Functions (Map) → Lambdas (validator/upserter) → Aurora permite paralelismo controlado. Con lotes de 10K filas y concurrencia 16–32, Aurora con COPY a staging + UPSERT paginado sostiene tasas de 10–30K filas/min en entornos similares, siempre que índices/locks estén bien diseñados. colocamos  ≥12.5K filas/min como meta conservadora para cumplir en ≤20 min.

      - Calidad: el ≤0.1% de error obliga a capturar/aislar filas malas (S3 errors/…csv + products_stg.errors) sin frenar el lote — esto reduce retrabajo y asegura trazabilidad.

      - DLQ=0 al cierre: indica que reintentos e idempotencia están correctos; si la DLQ crece, hay cuello de botella en validación o BD que exige tuning.

  * **Idempotencia por sha256_file + hash_key por fila; duplicados controlados con unique_key** en cargas reales hay reenvíos, duplicados o correcciones. Sin idempotencia, repites o pisas datos.

  * **Trazabilidad end-to-end con import_id y panel (CloudWatch)**

      - Motivo: sector salud = auditoría y cumplimiento. Necesitas demostrar qué entró, qué se rechazó y por qué.

      -  Métrica mínima útil: rows_processed, rows_error, duration_per_state, aurora_cpu, lambda_throttles, dlq_depth. Con eso sabes si el  límite es datos, compute, DB o cuotas.
     

- **Tecnologías**: 

  * Lenguaje/Runtime: Python 3.12 (FastAPI, Pydantic, SQLAlchemy/psycopg, boto3).

  * Local (paridad): Docker Compose, PostgreSQL (Aurora‑like), MinIO (S3), LocalStack (SQS/SNS/Step Functions opcional), Redis (cache  opcional), OpenSearch (opcional).
 
  * AWS (experimento): S3 (landing raw/processed/errors), API Gateway (HTTP), AWS Lambda (Import API vía Mangum; validator/upserter), Step Functions (Map), Aurora PostgreSQL Serverless v2, SQS DLQ, Cognito (OIDC/PKCE), CloudWatch (Logs/Metrics/Alarms), X‑Ray/OTel, KMS, IAM, WAF (en CloudFront/API GW).

  * CI/CD: GitHub Actions con OIDC → ECR; despliegue en ECS Fargate (si se empaqueta API como contenedor) o serverless puro (Lambda).
 
  * Pruebas de performance: Apache JMeter (local y en CI/CD, headless con Docker), opcional Taurus o jmeter‑maven‑plugin.

  * Herramientas: Postman para APIs, k6 o JET para micro‑carga del presign, pytest para unit tests.

- **Interpretación**: 
     * **Éxito (pasa criterios)**:
         * La arquitectura serverless por lotes (S3 + Step Functions + Lambdas + Aurora) es viable para el dominio y escalable: para 1M filas, se puede lograr con mayor maxConcurrency, memoria de Lambda y ACUs de Aurora, o partición por archivos (sharding temporal).

         * Coste controlado y operación simple: no hay servidores a mantener; autoscaling por demanda.

    * **Parcial/ajustes (no pasa algún umbral)**:

         * Rendimiento: subir memoria de Lambda (más CPU), ajustar chunk size (5–50K), habilitar COPY a products_stg y UPSERT en páginas, revisar ACU de Aurora y conexiones (max_connections, pool).

         * Errores de datos: reforzar reglas Pydantic, catálogo risk_class y normalización; mejorar mapeo de headers; enriquecer reportes de errores.

         * Estabilidad: revisar Map concurrency en Step Functions, retries con backoff y DLQ; verificar límites de API Gateway y tamaño de payloads (S3 multipart).

         * Con dos o más iteraciones de tuning, se espera cumplir los umbrales sin cambiar el diseño base.

   * **Negativa/criterios y plan de acción no viable:**

        * Rendimiento insuficiente: throughput sostenido < 8K filas/min (tiempo total > 30 min para 250K), Aurora CPU > 85% por ≥ 5 min o locks/reintentos que impidan cerrar la corrida; timeouts en Step Functions/Lambda al procesar lotes razonables (5–25K).

        * Calidad de datos: error rate > 1% o duplicados > 0.2% pese a validadores y unique_key; catálogos críticos (GMDN/risk_class) sin converger tras una iteración de mapping, impidiendo UPSERT confiable.

        * Confiabilidad: DLQ > 0 al finalizar o fallas repetidas de idempotencia (sha256_file/hash_key) causando efectos duplicados o inconsistentes.

        *  Costo muy elevados

- **Esfuerzo**: 

  La meta es terminar el experimento en ≤ 30 horas de reloj gracias a trabajo en paralelo del equipo de 4 personas:

    * Infra mínima (IaC) – S3, API GW+Lambda, Step Functions, Aurora Serverless v2, IAM/KMS, SG. 6h

    * Import API (FastAPI en Lambda/Mangum) – POST /imports (presign), GET /imports/{id} (status), persistencia imports. 5h

    * Validator Lambda – Pydantic schemas, mapping dinámico, escritura products_stg/S3 errores. 6h

    * Upserter Lambda – COPY a staging + UPSERT paginado a products; idempotencia hash_key. 5h

    * Orquestación Step Functions – definición Discover→Split→Validate(Map)→Upsert(Map)→Summarize, retries y DLQ. 3h

    * Observabilidad/Alarmas – métricas custom, dashboard CloudWatch, alarmas clave. 3h

    * Pruebas y reporte – datasets 250K/100K, ejecución, consolidado de resultados y recomendaciones. 2h

Total: 30 horas (dependencias: cuenta AWS/roles listos, VPC por defecto o endpoints administrados; dataset de prueba disponible).

   * Opcional (no suma al calendario si corre en paralelo): paridad local con Docker (opcional, 4–6h en paralelo)
docker-compose.yml (PostgreSQL + MinIO + servicios), .env.local, Makefile, smoke test 50K filas y JMeter headless.

#### **Experimento 2: [Nombre del experimento]**
- **Propósito**: [Descripción del propósito]
- **Respuesta Esperada**: [Descripción de la respuesta esperada]
- **Tecnologías**: [Lista de tecnologías asociadas]
- **Interpretación**: [Descripción de la interpretación de resultados]
- **Esfuerzo**: [Descripción del esfuerzo asociado]

#### **Experimento 3: [Nombre del experimento]**
- **Propósito**: [Descripción del propósito]
- **Respuesta Esperada**: [Descripción de la respuesta esperada]
- **Tecnologías**: [Lista de tecnologías asociadas]
- **Interpretación**: [Descripción de la interpretación de resultados]
- **Esfuerzo**: [Descripción del esfuerzo asociado]

## **2. Refinamiento estrategia de pruebas (10 puntos)**

### **2.1. Documento de estrategia de pruebas refinado - si aplica (10 puntos)**
- **Pruebas de Carga**: [Descripción de las pruebas de carga]
- **Pruebas de Disponibilidad**: [Descripción de las pruebas de disponibilidad]
- **Pruebas de Escalabilidad**: [Descripción de las pruebas de escalabilidad]
- **Automatización**: [Descripción de la automatización]

## **3. Plan de trabajo y tablero (10 puntos)**
- [ ] [Tarea del plan de trabajo]
- [ ] [Tarea del plan de trabajo]
- [ ] [Tarea del plan de trabajo]
- [ ] [Tarea del plan de trabajo]
- [ ] [Tarea del plan de trabajo]

## **4. Showcase (10 puntos)**
- [ ] [Evidencia del showcase]
- [ ] [Evidencia del showcase]
- [ ] [Evidencia del showcase]
- [ ] [Evidencia del showcase]
- [ ] [Evidencia del showcase]
- [ ] [Evidencia del showcase]
