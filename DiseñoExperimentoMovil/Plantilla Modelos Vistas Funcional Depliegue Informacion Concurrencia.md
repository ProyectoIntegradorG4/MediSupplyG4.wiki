# Cuaderno de Trabajo IV

---

# Vista Funcional – (Estilo Microservicios)

| Proyecto | Vista | ID   | Elaboración | Modelo | Versión | Convención |
| --- | --- | --- | --- | --- | --- | --- |
|  *Nombre Proyecto*   | Funcional | VC-001 |  *Nombre Arquitecto  que elabora artefacto* | *Ejemplo: Estilo Microservicios* | 1.0 |   |

[Diagrama de arquitectura Vista Funcional]

```mermaid

```

---


# Vista Funcional – (Estilo Microservicios)

Justificaciones y Razonamiento del "Diagrama de arquitectura Vista Funcional"

## Tácticas de arquitectura utilizadas para favorecer la disponibilidad


## Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo



---




# Vista de despliegue

| Proyecto | Vista | ID   | Elaboración | Modelo | Versión | Convención |
| --- | --- | --- | --- | --- | --- | --- |
|  *Nombre Proyecto*   | Despliegue | VC-001 |  *Nombre Arquitecto  que elabora artefacto* | *Ejemplo: Estilo Microservicios Despliegue* | 1.0 |   |

[Diagrama de arquitectura Vista Despliegue]

```mermaid

```


---


# Vista de despliegue

Justificaciones y Razonamiento del "Diagrama de arquitectura Vista Despliegue"


## Tácticas de arquitectura utilizadas para favorecer la disponibilidad



## Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo




---




# Vista de Información

| Proyecto | Vista | ID   | Elaboración | Modelo | Versión | Convención |
| --- | --- | --- | --- | --- | --- | --- |
|  *Nombre Proyecto*   | Información  | VC-001 |  *Nombre Arquitecto  que elabora artefacto* | *Información* | 1.0 |   |


[Diagrama de arquitectura Vista de Información]

```mermaid

```

---

# Vista de Información

Justificaciones y Razonamiento del "Diagrama de arquitectura Vista Información"


## Tácticas de arquitectura utilizadas para favorecer la disponibilidad



## Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo




---


# Vista de Concurrencia

| Proyecto | Vista | ID   | Elaboración | Modelo | Versión | Convención |
| --- | --- | --- | --- | --- | --- | --- |
|  *Nombre Proyecto*   | Concurrencia | VC-001 |  *Nombre Arquitecto  que elabora artefacto* | *Ejemplo: Dominio de Concurrencia* | 1.0 |   |


[Diagrama de arquitectura Vista de Concurrencia]

```mermaid

```

---


# Vista de Concurrencia

Justificaciones y Razonamiento del "Diagrama de arquitectura Vista de Concurrencia"

## Tácticas de arquitectura utilizadas para favorecer la disponibilidad



## Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo





---

EJEMPLOS

---



# Vista Funcional – (Estilo Microservicios)

| Proyecto | Foto Alpes | ID   | VC-002   | Elaboración | Carlos I. Cortés | Versión | 1.0 |
| --- | --- | --- | --- | --- | ---- | --- | --- |
| Vista   | Funcional  | Modelo | Componentes |   |     |   |   |


```mermaid
graph TD
   A((Read)) --> B[<<service>><br>Orders Queue]
   B --> C((Write))
   C --> D[<<service>><br>Ordenes]
   E((OrderEntry)) --> D
   F[<<service>><br>API Gateway] --> E
   G[<<service>><br>Productos] --> D
   D --> H((Person))
   H --> I[<<service>><br>Usuarios]
```


---




# Vista de Concurrencia

| Proyecto | Foto Alpes   | ID   | VC-003   | Elaboración | Carlos I. Cortés | Versión | 1.0 |
| --- | --- | --- | --- | --- | ---- | --- | --- |
| Vista   | Concurrencia | Modelo | Concurrencia |   |     |   |   |


```mermaid
graph TD
   A[<<process_queue>><br>Orders Queue] --> B[<<process group>><br>Update stock processes]
   B --> C[<<service>><br>Productos]
   D[<<process>><br>Save cart process] --> E[<<process>><br>Confirm order process]
   E --> F[<<process>><br>Update customer process]
   D --> G[<<service>><br>API Gateway]
   E --> H[<<service>><br>Ordenes]
   F --> I[<<service>><br>Usuarios]
   A --> E
```


---




# Vista de Información

| Proyecto | Foto Alpes  | ID   | VC-004   | Elaboración | Carlos I. Cortés | Versión | 1.0 |
| --- | --- | --- | --- | --- | ---- | --- | --- |
| Vista   | Información | Modelo | Información |   |     |   |   |


```mermaid
graph TD
   A[Ordenes service] -->|customer order| B[Productos service]
   B -->|order details| A
   A -->|Write order details| C[Queue messages]
   B -->|Read order details| C
   D[API Gateway service] -->|order request| A
   E[Usuarios service] -->|Orders user| A
```


---




# Vista de Despliegue

| Proyecto | Foto Alpes | ID   | VC-005   | Elaboración | Carlos I. Cortés | Versión | 1.0 |
| --- | --- | --- | --- | --- | ---- | --- | --- |
| Vista   | Despliegue | Modelo | Despliegue |   |     |   |   |


```mermaid
graph TD
   A[Container<br><<service>><br>Ordenes] -->|TCP/IP| D[Container<br><<service>><br>Usuarios]
   B[Container<br><<service>><br>Productos] -->|TCP/IP| D
   D -->|TCP/IP| E[Container<br><<service>><br>API Gateway]
   A -->|TCP/IP| F[Queue server<br><<artifact>><br>Web Interface]
   
   A ---|TCP/IP| B
   F -->|TCP/IP| E
```


---


