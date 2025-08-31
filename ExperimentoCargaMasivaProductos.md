# Diseño de experimento


---


# Validación de Diseño para Carga Masiva de Productos Médicos

## Propósito del experimento

El objetivo principal es validar, en el contexto de MediSupply, que la arquitectura propuesta basada en microservicios Python, orquestación serverless y despliegue en AWS (con paridad local mediante Docker) es capaz de soportar de manera confiable y eficiente la carga masiva de productos médicos. El objetivo es demostrar que el sistema puede manejar volúmenes de datos propios de una cadena de suministro multinacional (más de 5,500 SKUs activos y crecimiento proyectado al doble en 5 años) con los atributos de calidad exigidos: disponibilidad ≥ 99.95%, latencia de consultas ≤ 2 segundos, seguridad regulatoria y trazabilidad end-to-end. Para ello se construirá un prototipo mínimo del flujo de ingestión y se medirán resultados de forma objetiva; con esa evidencia se decidirá mantener, ajustar o replantear el diseño.

Los puntos de sensibilidad clave son: la variabilidad y calidad de datos, la capacidad de Aurora y tamaño de lote (5K–50K filas) que impactan throughput y locks, la configuración de memoria y concurrencia de Lambdas (afecta duración y costos), la latencia de eventos S3→Step Functions y cuotas de servicios (API Gateway, Aurora connections), además de factores de seguridad/regulación (KMS, WAF, residencia de datos) y costos operativos. Estos elementos definen la estabilidad, eficiencia y sostenibilidad del diseño, y son los que se medirán y ajustarán en el experimento.

## Resultados esperados

Explique el tipo de resultados esperados al finalizar el experimento.

## Recursos requeridos

Lista de recursos requeridos para ejecutar el experimento: Software, librerías, hardware, etc.

## Elementos de arquitectura involucrados

Identificador del ASR asociado. Elementos de arquitectura que se verán involucrados en el experimento. En que vista y modelo de arquitectura se encuentran. Puntos de sensibilidad que se desean probar.

## Esfuerzo estimado

Tiempo y horas hombre estimadas para realizar el experimento.


---


# Hipótesis de diseño

# Punto de sensibilidad

# Historia de arquitectura asociada

# Nivel de incertidumbre


---


# Estilos de Arquitectura asociados al experimento

# Análisis (Atributos de calidad que favorece y desfavorece)


---


# Tácticas de Arquitectura asociadas al experimento
Descripción




---


# Listado de componentes (Microservicios) involucrados en el experimento

| Microservicio | Propósito y comportamiento esperado | Tecnología Asociada |
| --- | --- | --- |
|     |     |     |
|     |     |     |
|     |     |     |
|     |     |     |
|     |     |     |



---


# Listado de conectores involucrados en el experimento

| Conector | Comportamiento deseado en el experimento | Tecnología Asociada |
| --- | --- | --- |
|    |     |    |
|    |     |    |
|    |     |    |



---



| Tecnología asociada con el experimento (Desarrollo, infraestructura, almacenamiento) | Justificación |
| --- | --- |
|  - Lenguajes de programación  |     | 
|  - Plataforma de despliegue  |     | 
|  - Bases de datos  |     | 
|  - Herramientas de análisis  |     | 
|  - Librerías  |     | 
|  - Frameworks de desarrollo  |     | 



---

# Distribución de actividades por integrante<br/>

| Integrante | Tareas a realizar | Esfuerzo Estimado |
| --- | --- | --- |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |

