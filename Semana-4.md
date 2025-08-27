# Semana 4 - Modelos de Arquitectura y Patrones de Diseño

## **PROPUESTA 1: **

# Diseño Detallado de Arquitectura — MediSupplyG4

## 1. Componentes principales

- **API Gateway**
  - Enrutamiento central.
  - Autenticación/autorización.
  - Rate limiting y seguridad perimetral.

- **Órdenes**
  - Manejo del ciclo de vida de órdenes.
  - Confirmación, historial y estados.

- **Inventario**
  - Control de stock en bodegas.
  - Reservas y expiraciones.

- **Compras**
  - Gestión de órdenes de compra a proveedores.
  - Recepción y conciliación.

- **Ruteo**
  - Planificación de rutas de entrega.
  - Integración con proveedor de mapas externo.

- **Tracking**
  - Registro de eventos de entrega y trazabilidad.

- **Catálogo**
  - Definición de productos, certificados y atributos.

- **CRM Ventas**
  - Gestión de clientes institucionales y visitas.

- **Recomendador**
  - Algoritmos iniciales de predicción y sugerencias de reabastecimiento.

- **Alertas y Pronósticos**
  - Procesamiento de fuentes sanitarias/epidemiológicas para anticipar variaciones en la demanda.

- **Integraciones externas**
  - Adaptadores a entidades regulatorias, pasarelas de pago (futuro) y mapas.

- **Bus de eventos**
  - Publicación y consumo de eventos de dominio.
  - Garantía de consistencia eventual entre servicios.

---

## 2. Diagramas de arquitectura

### 2.1 Diagrama de componentes

```mermaid
flowchart LR
    %% Usuarios y apps - FUNCIONALIDADES MÍNIMAS OBLIGATORIAS
    Compras["Compras / Abastecimiento"]:::actor --> WebApp
    Logistica["Logística"]:::actor --> WebApp

    Ventas["Fuerza de Campo / Ventas"]:::actor --> MobileApp
    ClientesInst["Clientes Institucionales"]:::actor --> MobileApp

    %% Apps -> API Gateway
    WebApp --> APIGW["API Gateway"]:::gateway
    MobileApp --> APIGW

    %% Servicios de dominio - BASADOS EN ÉPICAS DE SEMANA 1
    subgraph Servicios["Servicios de Dominio"]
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

    %% API Gateway -> Servicios
    APIGW --> Servicios

    %% Actores externos - INTEGRACIONES REQUERIDAS
    Proveedores["Proveedores"]:::external
    Bancos["Bancos / Pasarelas de pago"]:::outscope
    Reguladores["Entidades regulatorias"]:::external
    IoT["Sensores IoT (GPS / Temperatura)"]:::outscope
    Mapas["Servicios de mapas y optimización"]:::external
    Salud["Fuentes de datos sanitarios y epidemiológicos"]:::external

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
    classDef gateway fill:#d35400,stroke:#ffffff,stroke-width:1px,color:#ffffff;
    classDef external fill:#7f8c8d,stroke:#ffffff,stroke-width:1px,color:#ffffff;
    classDef outscope fill:#555555,stroke:#ffffff,stroke-width:2px,color:#cccccc,stroke-dasharray: 5 5;
```

- 🟦 **Actor**: usuarios que interactúan con la aplicación.  
- 🟩 **Servicio de dominio interno**: funcionalidades propias del sistema.  
- 🟧 **API Gateway**: punto único de entrada que conecta las aplicaciones con los servicios.  
- 🔘 **Actor externo**: sistemas o entidades externas con las que se integra la plataforma.  
- ⚫ **Sombreado con línea discontinua**: elementos no incluídos en la versión del MVP.  


### 2.2 Diagrama de despliegue

```mermaid
flowchart LR
    %% Estilos generales para dark mode
    classDef actor fill:#2e86c1,stroke:#ffffff,stroke-width:1px,color:#ffffff;
    classDef client fill:#8e44ad,stroke:#ffffff,stroke-width:1px,color:#ffffff;
    classDef internal fill:#117a65,stroke:#ffffff,stroke-width:1px,color:#ffffff;
    classDef gateway fill:#d35400,stroke:#ffffff,stroke-width:1px,color:#ffffff;
    classDef external fill:#7f8c8d,stroke:#ffffff,stroke-width:1px,color:#ffffff;
    classDef platform fill:#16a085,stroke:#ffffff,stroke-width:1px,color:#ffffff;
    classDef storage fill:#9b59b6,stroke:#ffffff,stroke-width:1px,color:#ffffff;
    classDef note fill:#34495e,stroke:#ffffff,stroke-width:1px,color:#ecf0f1,font-size:10px;
    classDef outscope fill:#555555,stroke:#ffffff,stroke-width:2px,color:#cccccc,stroke-dasharray: 5 5;

    %% Usuarios
    subgraph Usuarios["Usuarios"]
        Compras["Compras / Abastecimiento"]:::actor
        Logistica["Logística"]:::actor
        Ventas["Fuerza de Campo / Ventas"]:::actor
        ClientesInst["Clientes Institucionales"]:::actor
    end

    %% Clientes (frontends)
    Compras --> WebBrowser["Navegador Web"]:::client
    Logistica --> WebBrowser
    Ventas --> MobileApp["App Móvil iOS/Android"]:::client
    ClientesInst --> MobileApp

    %% Plataformas externas
    WebBrowser --> CDN["AWS CloudFront"]:::platform
    MobileApp --> AppStores["App Store / Google Play"]:::platform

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

    %% Base de datos - SHARDING GEOGRÁFICO REQUERIDO
    Cluster --> DB["Amazon RDS PostgreSQL / MongoDB Atlas (Sharding geográfico)"]:::storage

    %% Actores externos
    Proveedores["Proveedores"]:::external
    Bancos["Pasarelas de pago"]:::outscope
    Reguladores["Entidades regulatorias"]:::external
    IoT["Sensores IoT"]:::outscope
    Mapas["Servicios de mapas"]:::external
    Salud["Fuentes sanitarias y epidemiológicas"]:::external

    %% Conexiones externas
    Compr --> Proveedores
    Int --> Bancos
    Int --> Reguladores
    Track --> IoT
    Rut --> Mapas
    Alertas --> Salud

    %% Notas
    noteCloud[["Infraestructura: AWS (CloudFront, API Gateway, EKS, RDS, S3)"]]:::note
    noteProto[["Protocolos: HTTPS/REST, JSON para intercambio de datos"]]:::note
    APIGW --- noteCloud
    APIGW --- noteProto

```

- 🟦 Actor: usuarios que interactúan con el sistema.  
- 🟪 Cliente: aplicaciones cliente en arquitectura cliente-servidor.  
- 🟩 Componente interno: servicios desplegados en AWS EKS.  
- 🟧 API Gateway: punto único de entrada que conecta aplicaciones y servicios.  
- 🟢 Plataforma: infraestructura externa de soporte.  
- 🟪 Almacenamiento: bases de datos o repositorios de datos.  
- 🔘 Actor externo: entidades o sistemas externos.  
- ⚫ Sombreado con línea discontinua: elementos fuera de alcance en esta fase de MVP.  
- 📝 Nota: decisiones o configuraciones tecnológicas relevantes.  

## 3. Modelo de datos (alto nivel)

```mermaid
erDiagram
    USUARIOS {
        int usuario_id PK
        string email UK
        string nombre
        enum rol
        string pais
        boolean activo
        datetime ultimo_acceso
    }
    
    CLIENTES {
        int cliente_id PK
        string nit UK
        string razon_social
        enum tipo_institucion
        string especialidad_medica
        json ubicacion_geo
        string contacto_principal
    }
    
    PROVEEDORES {
        int proveedor_id PK
        string nit UK
        string nombre_comercial
        json certificaciones
        string pais_origen
        float rating_calidad
        boolean activo
    }
    
    PRODUCTOS {
        int producto_id PK
        string codigo_interno UK
        string codigo_invima
        string nombre_comercial
        string principio_activo
        json condiciones_almacenamiento
        date fecha_vencimiento
        decimal precio_unitario
        int proveedor_id FK
    }
    
    INVENTARIOS {
        int inventario_id PK
        int producto_id FK
        int bodega_id FK
        int cantidad_disponible
        int cantidad_reservada
        string lote
        string ubicacion_fisica
        datetime ultima_actualizacion
    }
    
    BODEGAS {
        int bodega_id PK
        string codigo UK
        string nombre
        json ubicacion_geo
        string pais
        boolean cadena_frio
    }
    
    PEDIDOS {
        int pedido_id PK
        int cliente_id FK
        int usuario_vendedor_id FK
        enum estado
        datetime fecha_creacion
        date fecha_requerida
        decimal valor_total
        json coordenadas_entrega
    }
    
    DETALLE_PEDIDOS {
        int detalle_id PK
        int pedido_id FK
        int producto_id FK
        int cantidad_solicitada
        int cantidad_despachada
        decimal precio_unitario
        decimal subtotal
    }
    
    RUTAS {
        int ruta_id PK
        int vehiculo_id FK
        int conductor_id FK
        datetime fecha_programada
        json coordenadas_ruta
        enum estado_ruta
        int tiempo_estimado_minutos
        datetime hora_inicio_real
    }
    
    VEHICULOS {
        int vehiculo_id PK
        string placa UK
        enum tipo_vehiculo
        boolean cadena_frio
        json ubicacion_actual
        boolean activo
    }
    
    DETALLE_RUTAS {
        int detalle_ruta_id PK
        int ruta_id FK
        int pedido_id FK
        int orden_entrega
        datetime hora_estimada
        datetime hora_real_entrega
        enum estado_entrega
    }
    
    TRANSACCIONES_AUDITORIA {
        int transaccion_id PK
        string tabla_afectada
        int registro_id
        json datos_anteriores
        json datos_nuevos
        int usuario_id FK
        datetime timestamp
        string ip_origen
    }

    %% Relaciones principales
    USUARIOS ||--o{ PEDIDOS : "crea_pedido"
    CLIENTES ||--o{ PEDIDOS : "solicita"
    PROVEEDORES ||--o{ PRODUCTOS : "suministra"
    PRODUCTOS ||--o{ INVENTARIOS : "almacenado_en"
    PRODUCTOS ||--o{ DETALLE_PEDIDOS : "incluido_en"
    BODEGAS ||--o{ INVENTARIOS : "contiene"
    PEDIDOS ||--o{ DETALLE_PEDIDOS : "compuesto_por"
    PEDIDOS ||--o{ DETALLE_RUTAS : "asignado_a"
    RUTAS ||--o{ DETALLE_RUTAS : "incluye"
    VEHICULOS ||--o{ RUTAS : "ejecuta"
    USUARIOS ||--o{ TRANSACCIONES_AUDITORIA : "genera_auditoria"

```
### Observaciones clave

- **Trazabilidad y cumplimiento:** la tabla `TRANSACCIONES_AUDITORIA` asegura registro detallado de todas las operaciones sobre entidades críticas, garantizando transparencia y soporte a requerimientos regulatorios.  

- **Cadena de frío:** atributos específicos en `PRODUCTOS`, `BODEGAS` y `VEHICULOS` permiten modelar condiciones de almacenamiento, control de temperatura y transporte especializado.  

- **Escalabilidad geográfica:** el atributo `pais` en entidades como `USUARIOS`, `CLIENTES`, `PROVEEDORES` y `BODEGAS` facilita aplicar estrategias de sharding y segmentación regional.  

- **Relaciones críticas:**  
  - Los **clientes** generan pedidos que se relacionan con vendedores (`USUARIOS`) y se asignan a rutas (`RUTAS`).  
  - Los **pedidos** se descomponen en detalles (`DETALLE_PEDIDOS`) y se integran con la logística de entrega (`DETALLE_RUTAS`).  
  - Los **productos** dependen de proveedores y se conectan al inventario, asegurando control sobre disponibilidad y ubicación.  

- **Soporte a decisiones:** el diseño contempla atributos enriquecidos como `ubicacion_geo`, `condiciones_almacenamiento` y `rating_calidad` de proveedores, que permiten futuros módulos de optimización y recomendación.

**Consideraciones de modelado**

- Mantener esquemas por servicio (bounded contexts) y evitar esquemas compartidos fuertes.  
- Definir índices para consultas críticas (p. ej. `pedido_id`, `producto_id`).  
- Evitar joins cruzando shards: uso de vistas de base de datos / CQRS para consultas de lectura intensiva.

---

## 4. Tácticas de calidad (mapping a escenarios)

| Atributo       | Tácticas / Controles                                                                 | Cómo verificar (evidencia)                                    |
|----------------|---------------------------------------------------------------------------------------|---------------------------------------------------------------|
| **Desempeño**  | Caching (CloudFront, Redis), índices DB, paginación                       | Pruebas de carga (reportes p50/p95/p99), métricas RPS          |
| **Disponibilidad** | Réplicas, readiness/liveness probes, autoscaling                       | Métricas uptime           |
| **Consistencia**   | Outbox pattern, sagas para transacciones distribuidas, idempotencia               | Logs de eventos, pruebas de integración con retries            |
| **Seguridad**      | JWT/OIDC con roles y scopes                                                | Resultados de escaneo (OWASP ZAP)        |
| **Observabilidad** | Traces distribuidos (OTel), logs estructurados, métricas (Prom/Grafana)           | Dashboards con alertas SLO/SLA                                 |
| **Escalabilidad**  | Diseño stateless en servicios, particionado geográfico                       | Validaciones de escalado en pruebas de estrés                  |

---

## 5. Observabilidad

- **Logs estructurados** (JSON) en todos los servicios con campos mínimos: `traceId`, `spanId`, `timestamp`, `service`, `level`, `latency`, `userId`, `entityId`.  
- **Tracing distribuido**: instrumentar con OpenTelemetry.  
- **Métricas**: recolectar RPS, latencias (p50/p95/p99), error rate, saturación de CPU/memoria, tasa de reintentos.  
- **Dashboards**: Grafana o CloudWatch Dashboards con paneles para endpoints y transacciones críticos.  
- **Alertas**: reglas basadas en Service Level Objectives  (ej.: p95 > 3s, error rate > 2%, saturación de pods).  
- **Correlación**: propagar `traceId` en logs y eventos para trazabilidad completa de flujos (ej. creación de orden → reserva → ruteo → entrega).  
- **Retención y acceso**: política de retención para logs y traces; controles de acceso a dashboards.

---

## 6. Seguridad

- **Autenticación**: OIDC / OAuth2; proveedor corporativo o managed identity.  
- **Autorización**: scopes y roles (ej. `sales`, `logistics`, `backoffice`); controles a nivel de servicio.  
- **Datos en reposo**: cifrado con KMS (AWS) para RDS, S3 y discos; cifrado de campos sensibles cuando aplique.  
- **Protección perimetral**: Firewall en la capa del API Gateway, rate limiting y protección contra abuse patterns.  
- **Auditoría**: eventos de auditoría para cambios en órdenes, inventario y usuarios; almacenamiento de logs de auditoría con retención y control de acceso.  
- **Pruebas**: integración de scans automáticos (OWASP ZAP) y análisis estático en CI (SonarQube).  
- **Seguridad de secretos**: uso de Secrets Manager o Parameter Store con rotación.

---

## 7. Resiliencia y tolerancia a fallos

- **Retries con backoff exponencial** en integraciones externas.  
- **Circuit Breaker** para evitar sobrecargar servicios externos y mitigar fallos.  
- **Bulkheads**: particionar recursos por servicio (limites CPU / memoria, colas separadas) para aislar impactos.  
- **Sagas / Compensaciones**: para flujos que abarcan varios servicios (ej. creación de orden → reserva → confirmación → reabastecimiento).  
- **Health checks** y graceful shutdown: readiness/liveness y drains de pods para deploys seguros.  
- **Pruebas de resiliencia**: incluir escenarios de chaos engineering y pruebas de recuperación.
 

---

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
***

***


- **Modelo de Estados**: [Descripción del modelo]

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

#### **Patrón [Nombre del Patrón]**
- **Razonamiento**: [Explicación del razonamiento]
- **Relación con ASRs**: [Relación con los ASRs del proyecto]
- **Implementación**: [Descripción de la implementación]

#### **Patrón [Nombre del Patrón]**
- **Razonamiento**: [Explicación del razonamiento]
- **Relación con ASRs**: [Relación con los ASRs del proyecto]
- **Implementación**: [Descripción de la implementación]

#### **Patrón [Nombre del Patrón]**
- **Razonamiento**: [Explicación del razonamiento]
- **Relación con ASRs**: [Relación con los ASRs del proyecto]
- **Implementación**: [Descripción de la implementación]

#### **Patrón [Nombre del Patrón]**
- **Razonamiento**: [Explicación del razonamiento]
- **Relación con ASRs**: [Relación con los ASRs del proyecto]
- **Implementación**: [Descripción de la implementación]

#### **Patrón [Nombre del Patrón]**
- **Razonamiento**: [Explicación del razonamiento]
- **Relación con ASRs**: [Relación con los ASRs del proyecto]
- **Implementación**: [Descripción de la implementación]

### **1.3. Se proponen los experimentos de arquitectura, para validar o refutar las hipótesis de diseño. La propuesta incluye el propósito, respuesta esperada, tecnologías asociadas, interpretación de resultado y esfuerzo asociado (20 puntos)**

#### **Experimento 1: [Nombre del experimento]**
- **Propósito**: [Descripción del propósito]
- **Respuesta Esperada**: [Descripción de la respuesta esperada]
- **Tecnologías**: [Lista de tecnologías asociadas]
- **Interpretación**: [Descripción de la interpretación de resultados]
- **Esfuerzo**: [Descripción del esfuerzo asociado]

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
