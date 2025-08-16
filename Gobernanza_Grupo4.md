# Gobernanza Inicial - Proyecto MediSupply

**Documento**: Marco de Gobernanza y Cadencias  
**Versión**: 1.0  
**Fecha**: 14/08/2025  
**Rúbrica**: Semana 1 - Ítem Gobernanza - Cubierto por: Tablero, DoR/DoD, Cadencias, Working Agreement

| Versión | Fecha | Descripción del Cambio | Realizado por | Revisado por | Aprobado por |
|---|---|---|---|---|---|
| 1.0 | 14/08/2025 | **ENTREGA INICIAL**: Acta de Constitución G4 (ActaConstitucionG4.md) | Julio César Forero |  |  |


---


## 1. Estructura de Tableros (Jira)

**Estrategia Dual de Tableros**:
- **Tablero 1**: Gestión del Proyecto (Artefactos académicos, entregas, rúbricas)
- **Tablero 2**: Producto de Software (Épicas, Features, Historias de Usuario)

### 1.1 Configuración de Columnas (Ambos Tableros)

```mermaid
graph LR
    A[Idea] --> B[Refinar]
    B --> C[Listo Sprint]
    C --> D[En Progreso]
    D --> E[En Revisión]
    E --> F[QA/Testing]
    F --> G[Done]
    G --> H[Evidencia]
    
    style A fill:#4a5568,stroke:#e2e8f0,stroke-width:2px,color:#e2e8f0
    style B fill:#d69e2e,stroke:#fbd38d,stroke-width:2px,color:#1a202c
    style C fill:#38a169,stroke:#9ae6b4,stroke-width:2px,color:#1a202c
    style D fill:#3182ce,stroke:#90cdf4,stroke-width:2px,color:#1a202c
    style E fill:#dd6b20,stroke:#fbb6ce,stroke-width:2px,color:#1a202c
    style F fill:#e53e3e,stroke:#feb2b2,stroke-width:2px,color:#1a202c
    style G fill:#319795,stroke:#81e6d9,stroke-width:2px,color:#1a202c
    style H fill:#553c9a,stroke:#b794f6,stroke-width:2px,color:#e2e8f0
```

### 1.2 Definición de Estados

| Estado | Descripción | Criterios de Entrada | Criterios de Salida | Responsable |
|---|---|---|---|---|
| **Idea** | Elementos identificados pero no refinados | - Título descriptivo<br/>- Valor de negocio inicial | - DoR completado<br/>- Estimación inicial | Product Owner |
| **Refinar** | En proceso de análisis y detalle | - Idea validada<br/>- Asignado para refinamiento | - Criterios de aceptación<br/>- Dependencias identificadas | BA + PO |
| **Listo Sprint** | Preparado para desarrollo | - DoR 100% completado<br/>- Estimación consensuada | - Asignado a desarrollador<br/>- Sprint planning | Scrum Master |
| **En Progreso** | Desarrollo activo | - Desarrollador asignado<br/>- Tareas técnicas creadas | - Código completado<br/>- Auto-testing pasando | Developer |
| **En Revisión** | Code review en proceso | - Pull request creado<br/>- Código auto-revisado | - 2 aprobaciones<br/>- Comentarios resueltos | Tech Lead |
| **QA/Testing** | Validación de calidad | - Código mergeado<br/>- Desplegado en dev | - Criterios aceptación ✓<br/>- Pruebas pasando | QA Lead |
| **Done** | Funcionalidad completa | - QA aprobado<br/>- Demo exitosa | - PO acepta<br/>- Documentado | Product Owner |
| **Evidencia** | Documentación para evaluación | - Funcionalidad en Done<br/>- Screenshots/videos | - Evidencia académica<br/>- Rúbrica cubierta | PM |

### 1.3 Configuración Específica por Tablero

#### Tablero 1: Gestión del Proyecto
**Propósito**: Seguimiento de artefactos académicos y cumplimiento de rúbricas  
**Work Item Types**:
```mermaid
graph TD
    A[Entregable Semanal] --> B[Artefacto]
    B --> C[Tarea de Documentación]
    B --> D[Revisión de Rúbrica]
    
    E[Riesgo del Proyecto] --> C
    F[Mejora de Proceso] --> C
    
    style A fill:#e53e3e,stroke:#feb2b2,stroke-width:2px,color:#ffffff
    style B fill:#319795,stroke:#81e6d9,stroke-width:2px,color:#ffffff
    style C fill:#3182ce,stroke:#90cdf4,stroke-width:2px,color:#ffffff
    style D fill:#38a169,stroke:#9ae6b4,stroke-width:2px,color:#ffffff
    style E fill:#d69e2e,stroke:#fbd38d,stroke-width:2px,color:#1a202c
    style F fill:#805ad5,stroke:#d6bcfa,stroke-width:2px,color:#ffffff
```

#### Tablero 2: Producto de Software
**Propósito**: Desarrollo del producto MediSupply (Épicas, Features, HU)  
**Work Item Types**:
```mermaid
graph TD
    A[Epic] --> B[Feature]
    B --> C[User Story]
    C --> D[Task]
    C --> E[Bug]
    
    F[Spike Técnico] --> C
    G[Technical Debt] --> D
    
    style A fill:#e53e3e,stroke:#feb2b2,stroke-width:2px,color:#ffffff
    style B fill:#319795,stroke:#81e6d9,stroke-width:2px,color:#ffffff
    style C fill:#3182ce,stroke:#90cdf4,stroke-width:2px,color:#ffffff
    style D fill:#38a169,stroke:#9ae6b4,stroke-width:2px,color:#ffffff
    style E fill:#d69e2e,stroke:#fbd38d,stroke-width:2px,color:#1a202c
    style F fill:#805ad5,stroke:#d6bcfa,stroke-width:2px,color:#ffffff
    style G fill:#38b2ac,stroke:#81e6d9,stroke-width:2px,color:#ffffff
```

## 2. Definition of Ready (DoR)

### 2.1 DoR para User Stories

**Criterios Obligatorios**:
- [ ] **Formato estándar**: "Como [rol] quiero [funcionalidad] para [valor]"
- [ ] **Criterios de aceptación**: Mínimo 3 escenarios en formato Gherkin
- [ ] **Valor de negocio**: Claramente articulado y cuantificado
- [ ] **Estimación**: Story points consensuados por el equipo
- [ ] **Dependencias**: Identificadas y documentadas
- [ ] **Mockups/Wireframes**: Disponibles para historias de UI
- [ ] **APIs**: Documentadas si la historia las requiere
- [ ] **Datos de prueba**: Identificados y disponibles

**Criterios Deseables**:
- [ ] **Spike completado**: Si hay incertidumbre técnica
- [ ] **Revisión de arquitectura**: Para historias con impacto arquitectónico
- [ ] **Análisis de riesgos**: Para historias complejas

### 2.2 DoR para Épicas

- [ ] **Objetivo de valor**: Claramente definido y medible
- [ ] **Features identificadas**: Al menos 3 features mapeadas
- [ ] **Criterios de aceptación**: A nivel de épica
- [ ] **Roadmap**: Secuencia de entrega definida
- [ ] **Riesgos**: Identificados y con estrategias de mitigación

## 3. Definition of Done (DoD)

### 3.1 DoD para User Stories

**Desarrollo**:
- [ ] **Código implementado**: Funcionalidad completa según criterios
- [ ] **Estándares de código**: Cumple convenciones del equipo
- [ ] **Code review**: Mínimo 2 aprobaciones de pares
- [ ] **Refactoring**: Código limpio y mantenible

**Testing**:
- [ ] **Pruebas unitarias**: >= 80% cobertura de código nuevo
- [ ] **Pruebas de integración**: Casos críticos cubiertos
- [ ] **Criterios de aceptación**: 100% verificados y pasando
- [ ] **Pruebas manuales**: Ejecutadas en ambiente de desarrollo

**Documentación**:
- [ ] **Documentación técnica**: APIs documentadas con Swagger
- [ ] **README actualizado**: Si aplica cambios de configuración
- [ ] **Comentarios de código**: En lógica compleja

**Despliegue**:
- [ ] **Build exitoso**: Pipeline de CI pasando
- [ ] **Desplegado en dev**: Funcionalidad disponible para testing
- [ ] **Configuración**: Variables de entorno documentadas

**Aceptación**:
- [ ] **Demo al PO**: Funcionalidad demostrada y aceptada
- [ ] **Evidencia académica**: Screenshots/videos para rúbrica

### 3.2 DoD para Sprints

- [ ] **Todas las historias**: Cumplen DoD individual
- [ ] **Integración**: Sistema funciona end-to-end
- [ ] **Performance**: Tiempos de respuesta dentro de SLA
- [ ] **Seguridad**: Vulnerabilidades críticas resueltas
- [ ] **Retrospectiva**: Completada con acciones de mejora

## 4. Cadencias y Ceremonias

### 4.1 Calendario de Ceremonias

```mermaid
gantt
    title Proyecto Final 1 - Cadencias Arquitectura (8 Semanas)
    dateFormat YYYY-MM-DD
    
    section Semana 1
    Lun Reunion Equipo 8PM   :active, s1lun, 2025-08-04, 1d
    Mie Reunion Equipo 8PM   :active, s1mie, 2025-08-06, 1d
    Sab Entrega Planning     :milestone, s1sab, 2025-08-09, 1d
    
    section Semana 2
    Lun Reunion Equipo 8PM   :active, s2lun, 2025-08-11, 1d
    Mie Reunion Equipo 8PM   :active, s2mie, 2025-08-13, 1d
    Sab Entrega Planning     :milestone, s2sab, 2025-08-16, 1d
    
    section Semana 3
    Lun Reunion Equipo 8PM   :active, s3lun, 2025-08-18, 1d
    Mie Reunion Equipo 8PM   :active, s3mie, 2025-08-20, 1d
    Sab Entrega Planning     :milestone, s3sab, 2025-08-23, 1d
    
    section Semana 4
    Lun Reunion Equipo 8PM   :active, s4lun, 2025-08-25, 1d
    Mie Reunion Equipo 8PM   :active, s4mie, 2025-08-27, 1d
    Sab Entrega Planning     :milestone, s4sab, 2025-08-30, 1d
    
    section Semana 5
    Lun Reunion Equipo 8PM   :active, s5lun, 2025-09-01, 1d
    Mie Reunion Equipo 8PM   :active, s5mie, 2025-09-03, 1d
    Sab Entrega Planning     :milestone, s5sab, 2025-09-06, 1d
    
    section Semana 6
    Lun Reunion Equipo 8PM   :active, s6lun, 2025-09-08, 1d
    Mie Reunion Equipo 8PM   :active, s6mie, 2025-09-10, 1d
    Sab Entrega Planning     :milestone, s6sab, 2025-09-13, 1d
    
    section Semana 7
    Lun Reunion Equipo 8PM   :active, s7lun, 2025-09-15, 1d
    Mie Reunion Equipo 8PM   :active, s7mie, 2025-09-17, 1d
    Sab Entrega Planning     :milestone, s7sab, 2025-09-20, 1d
    
    section Semana 8
    Lun Reunion Equipo 8PM   :active, s8lun, 2025-09-22, 1d
    Mie Reunion Equipo 8PM   :active, s8mie, 2025-09-24, 1d
    Sab ENTREGA FINAL P1     :crit, s8final, 2025-09-27, 1d
```

### 4.2 Detalle de Ceremonias

#### Reunión de Equipo Lunes (2 horas)
**Frecuencia**: Lunes 8:00 PM  
**Participantes**: Todo el equipo (4 integrantes)  
**Prerrequisito**: Material de la semana revisado por todos  
**Agenda**:
1. Review del material académico semanal (30 min)
2. Planificación de tareas de gestión del proyecto (45 min)
3. Coordinación y asignación de responsabilidades (30 min)
4. Identificación de riesgos y bloqueos (15 min)
**Tablero**: Gestión del Proyecto

#### Reunión de Equipo Miércoles (2 horas)
**Frecuencia**: Miércoles 8:00 PM  
**Participantes**: Todo el equipo (4 integrantes)  
**Prerrequisito**: Avances individuales completados  
**Agenda**:
1. Seguimiento de progreso semanal (30 min)
2. Refinamiento de épicas e historias de usuario (60 min)
3. Resolución de impedimentos técnicos (20 min)
4. Preparación para entrega semanal (10 min)
**Tablero**: Producto de Software (Épicas/HU)

#### Entrega Semanal + Sprint Planning (3 horas)
**Frecuencia**: Sábados (horario flexible)  
**Participantes**: Todo el equipo  
**Agenda**:
1. **Entrega Semanal** (2 horas):
   - Consolidación de artefactos
   - Review de cumplimiento de rúbrica
   - Preparación de evidencias
   - Demo interna si aplica
2. **Sprint Planning** (1 hora):
   - Retrospectiva de la semana
   - Planificación semana siguiente
   - Ajuste de prioridades y asignaciones

#### Trabajo Individual Asíncrono
**Frecuencia**: Martes, Jueves, Viernes  
**Compromiso**: 12 horas/semana por integrante  
**Actividades**:
- Desarrollo de artefactos asignados
- Investigación y spikes técnicos
- Documentación y evidencias
- Preparación para reuniones sincrónicas

#### Comunicación Continua
**Canal Principal**: Teams/Slack  
**Reglas**:
- Updates diarios de progreso (asíncrono)
- Escalamiento inmediato de bloqueos
- Decisiones importantes documentadas en JIRA
- Respuesta máxima: 4 horas en días laborales

## 5. Working Agreement

### 5.1 Horarios y Disponibilidad

**Compromiso Semanal**: 12 horas por integrante  
**Proyecto Final 1**: 8 semanas (4 agosto - 27 septiembre 2025) - Arquitectura y Diseño  
**Proyecto Final 2**: 8 semanas (29 septiembre - 23 noviembre 2025) - Implementación MVP

| Integrante | Reuniones Sincrónicas | Trabajo Individual | Zona Horaria |
|---|---|---|---|
| Juan Pablo Rodriguez | Lun/Mié 8:00 PM + Sáb flexible + Dom flexible (Entrega) | 8 horas distribuidas Mar/Jue/Vie | COT (UTC-5) |
| Luz Stella Ochoa | Lun/Mié 8:00 PM + Sáb flexible  + Dom flexible (Entrega) | 8 horas distribuidas Mar/Jue/Vie | COT (UTC-5) |
| Julio César Forero | Lun/Mié 8:00 PM + Sáb flexible  + Dom flexible (Entrega) | 8 horas distribuidas Mar/Jue/Vie | COT (UTC-5) |
| Wilson Aponte | Lun/Mié 8:00 PM + Sáb flexible  + Dom flexible (Entrega) | 8 horas distribuidas Mar/Jue/Vie | COT (UTC-5) |

**Distribución Semanal**:
- **4 horas sincrónicas**: 2h Lunes + 2h Miércoles
- **8 horas asíncronas**: Trabajo individual distribuido
- **Sábados**: Entrega + Planning (3h adicionales según necesidad)

### 5.2 Comunicación

**Canales Principales**:
- **Teams/Slack**: Comunicación diaria y coordinación
- **JIRA**: Seguimiento de trabajo y documentación
- **WhatsApp**: Comunicaciones urgentes únicamente
- **Email**: Comunicación formal con stakeholders

**Reglas de Comunicación**:
- Respuesta máxima: 4 horas en horario laboral
- Urgencias: Llamada telefónica directa
- Decisiones importantes: Documentar en JIRA
- Código: Solo comentarios en inglés

### 5.3 Estándares de Desarrollo

**Control de Versiones**:
```
Estructura de branches:
- main: Código de producción
- develop: Integración continua
- feature/[épica]-[código]: Desarrollo de funcionalidades
- hotfix/[descripción]: Correcciones críticas

Convención de commits:
- feat(scope): descripción
- fix(scope): descripción  
- docs(scope): descripción
- test(scope): descripción
```

**Code Review**:
- Mínimo 2 aprobaciones para merge
- Revisar: funcionalidad, estándares, pruebas, documentación
- Tiempo máximo de review: 24 horas
- Feedback constructivo y específico

**Testing**:
- Cobertura mínima: 80% para código nuevo
- Pruebas unitarias obligatorias
- Pruebas de integración para APIs
- Pruebas E2E para flujos críticos

### 5.4 Gestión de Conflictos

**Escalamiento**:
1. **Nivel 1**: Discusión directa entre involucrados (24h)
2. **Nivel 2**: Mediación del Tech Lead o PM (48h)
3. **Nivel 3**: Escalamiento al Product Owner (72h)
4. **Nivel 4**: Escalamiento al Sponsor Académico

**Toma de Decisiones**:
- **Técnicas**: Tech Lead tiene voto de calidad
- **Producto**: Product Owner decide
- **Proceso**: Project Manager facilita consenso
- **Académicas**: Sponsor tiene decisión final

## 6. Métricas y KPIs de Gobernanza

### 6.1 Métricas de Proceso

| Métrica | Objetivo | Frecuencia | Responsable |
|---|---|---|---|
| **Adherencia a DoR** | 100% historias cumplen DoR | Por sprint | Scrum Master |
| **Adherencia a DoD** | 100% historias cumplen DoD | Por sprint | QA Lead |
| **Tiempo en Code Review** | < 24 horas promedio | Semanal | Tech Lead |
| **Asistencia a Ceremonias** | >= 90% asistencia | Semanal | PM |
| **Burndown Accuracy** | ± 10% de estimación | Por sprint | Todo el equipo |

### 6.2 Métricas de Calidad

| Métrica | Objetivo | Frecuencia | Responsable |
|---|---|---|---|
| **Cobertura de Pruebas** | >= 80% código nuevo | Continua | QA Lead |
| **Defect Leakage** | < 10% defectos en producción | Por sprint | QA Lead |
| **Technical Debt** | < 20% tiempo en deuda técnica | Mensual | Tech Lead |
| **Cycle Time** | < 5 días por historia | Continua | PM |

## 7. Herramientas de Gobernanza

### 7.1 Tablero de Control

**JIRA Dashboards**:
- **Sprint Burndown**: Progreso diario del sprint
- **Velocity Chart**: Tendencia de velocity del equipo
- **Cumulative Flow**: Distribución de trabajo por estado
- **Lead Time**: Tiempo desde idea hasta done


<!-- 
### 7.2 Reportes Automáticos

**Reportes Diarios**:
- Build status y resultados de pruebas
- Cobertura de código actualizada
- Alertas de calidad de código (SonarQube)

**Reportes Semanales**:
- Sprint progress report
- Risk register actualizado
- Métricas de team performance

-->

## 8. Plan de Mejora Continua

### 8.1 Retrospectivas Estructuradas

**Semana 1**: Enfoque en setup y herramientas
**Semana 2**: Enfoque en proceso y comunicación  
**Semana 3**: Enfoque en calidad y testing
**Semana 4**: Enfoque en entrega y documentación

### 8.2 Experimentos de Proceso

- **Pair Programming**: Experimentar en historias complejas
- **Mob Programming**: Para decisiones arquitectónicas
- **Async Code Review**: Optimizar tiempo de review
- **Automated Testing**: Incrementar cobertura gradualmente

---

## 9. Checklist de Implementación

### Proyecto Final 1 - Setup Inicial (Semana 1: 4-9 Agosto 2025)
- [ ] Configurar **Tablero 1** en JIRA (Gestión del Proyecto)
- [ ] Configurar **Tablero 2** en JIRA (Producto de Software)  
- [ ] Definir work item types específicos para cada tablero
- [ ] Configurar repositorio con branch strategy
- [ ] Establecer pipeline básico de CI
- [ ] Documentar DoR/DoD en wiki del proyecto
- [ ] Configurar canales de comunicación (Teams/Slack)
- [ ] Agendar ceremonias para las 8 semanas: Lunes 8PM, Miércoles 8PM, Sábados

### Hitos del Proyecto Final 1 (Según Rúbricas)
- [ ] **Semana 1**: Épicas, Features, Acta, Board, Showcase (100 pts)
- [ ] **Semana 2**: EDT, Objetivos, Estrategia Pruebas, Visión Arquitectura (70 pts)
- [ ] **Semana 3**: Escenarios Calidad, HU Detalladas, Frameworks (90 pts)
- [ ] **Semana 4**: Modelos Arquitectura, Patrones, Experimentos (90 pts)
- [ ] **Semana 5**: Arquitectura Refinada, Experimentos Finales (70 pts)
- [ ] **Semana 6**: Ejecución Experimentos, Prototipo Web/Móvil (90 pts)
- [ ] **Semana 7**: Prototipo Final, Resultados, Plan Proyecto 2 (90 pts)
- [ ] **Semana 8**: Documento Final, HU Sprint 1, Lecciones Aprendidas (80 pts)

### Validación de Gobernanza
- [ ] Equipo entrenado en DoR/DoD para ambos tableros
- [ ] Ceremonias agendadas y confirmadas (8 semanas Proyecto 1)
- [ ] Herramientas JIRA configuradas y accesibles
- [ ] Working agreement firmado por todos (12h/semana)
- [ ] Compromiso de revisión previa del material académico
- [ ] Métricas baseline establecidas para seguimiento semanal
- [ ] **Total Proyecto Final 1**: 680 puntos distribuidos en 8 semanas

---
*Documento controlado - Versión 1.0 - Proyecto MediSupply 2025*  
*Rúbrica Semana 1: ✅ Tablero configurado ✅ DoR/DoD definidos ✅ Cadencias establecidas ✅ Working Agreement*
