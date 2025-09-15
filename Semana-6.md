# Semana 6 - Ejecución de Experimentos y Prototipos

## **1. Avance de la ejecución de los experimentos de arquitectura sobre validación de ASR (30 puntos)**

### **1.1. Avance en la ejecución de los experimentos que se realizaron para la validación de los ASR (15 puntos)**

#### **Experimento 1: Validación de Carga Masiva de Productos Médicos**
- **Estado**: En progreso

- **Repositorios:**
[BackEnd](https://github.com/ProyectoIntegradorG4/backend)

- **Colección de postman para probar el experimento**

[Colección Postman](https://app.getpostman.com/join-team?invite_code=2728f21e13b34202b10d82f8f13f453896e881a0a658f1a775566e450ff05109&target_code=7504702449a1c4cf0765f9edeb4ef59f)

- **Actividades Realizadas**: 
    * Diseño de microservicios en Python para ingestión y validación de productos.
    * Configuración local de pruebas con Docker para paridad con AWS.    
    * Desarrollo de validaciones de idempotencia por sha256_file + hash_key.
    * Captura y aislamiento de filas con errores (products_stg.errors) para trazabilidad.

- **Actividades Pendientes**: 

   * Despliegue completo en AWS con integración de API Gateway y Aurora Serverless v2.
   * Ajuste de configuración de Lambdas: memoria, concurrencia y manejo de cuotas de servicio.
   * Implementación del pipeline básico S3 → Step Functions (Map) → Lambdas → Aurora.
   * Desarrollo del Frontend en React/TypeScript con integración con APIs
   * Validación de métricas de latencia, throughput y disponibilidad bajo cargas ≥250K filas.
   * Implementación de alertas y dashboards CloudWatch completos.

### **1.2. Avance del análisis de resultados y justificación de las decisiones de diseño frente a los ASR, indicando aquellas decisiones que merecen ser corregidas y/o revisadas. (15 puntos)**

## **Experimento 1: Validación de Carga Masiva de Productos Médicos**

#### **ASR 1: Disponibilidad y resiliencia del pipeline de carga masiva**
- **Resultado del Experimento**: 
    * Pipeline local funciona con paridad Docker, procesando lotes de hasta 50K filas de prueba
    * Idempotencia y manejo de duplicados garantizados mediante unique_key y hashes.
    * Trazabilidad end-to-end asegurada con import_id y logs correlacionados.

- **Decisión de Diseño**: 
    * Mantener arquitectura serverless en AWS: S3 + Lambda + Step Functions + Aurora Serverless v2.
    * Exponer microservicios mediante API Gateway y preparar frontend para monitoreo.
    * Paridad local opcional con Docker para desarrollo y pruebas rápidas.

- **Justificación**: 
    * Permite procesar volúmenes grandes de datos sin retrabajo manual y asegura cumplimiento regulatorio y trazabilidad.
    * Cumple los ASRs críticos: disponibilidad ≥ 99.95%, latencia ≤ 2 s para consultas, escalabilidad controlada, integración con sistemas móviles y logísticos, y observabilidad completa.

- **Acciones de Mejora**: 
   * Desplegar y validar completamente en AWS para verificar desempeño real (250K filas / ≤20 min).
   * Ajustar memoria y concurrencia de Lambdas según métricas de throughput y costos.
   * Implementar panel de monitoreo y alertas en Frontend con React/TypeScript.
   * Revisar límites de Aurora, locks y índices para optimizar COPY y UPSERT paginado.
   * Evaluar métricas de errores y DLQ bajo carga completa, garantizar DLQ=0.

## **Experimento 2: Validación de Registro de Clientes Institucionales desde APP Móvil con Validación NIT**
- **Estado**: En progreso

- **Repositorios:**

[BackEnd](https://github.com/ProyectoIntegradorG4/backend)

[FrontEnd Movil](https://github.com/ProyectoIntegradorG4/MediSupplyMovilApp)

- **Documentación del experimento:**

[Experimento Registro Clientes](ExperimentoRegistroClientesInstitucionales)

[Vista Arquitectura Registro Clientes](VistasArquitecturaRegistroClientes)

- **Actividades Realizadas**: 
    * Diseño de arquitectura de microservicios para registro de clientes institucionales con validación NIT.
    * Desarrollo de formulario React Native con 4 campos (nombre, correo, NIT, contraseña) para registro móvil.
    * Implementación User Validation contra tabla Usuarios.
    * Implementación Nit Service contra tabla InstitucionesAsociadas.
    * Implementación de caché Redis para optimización de consultas NIT frecuentes.
    * Configuración de base de datos PostgreSQL con tablas Usuarios e InstitucionesAsociadas para lista blanca NIT.
    * Pruebas de usabilidad en dispositivos móviles reales (Android/iOS).


- **Actividades Pendientes**: 
   * Implementación de User Management Service con validación integrada contra tabla InstitucionesAsociadas.
   * Integracion completa de la aplicación móvil React Native con Expo SDK a Backend User Management Service.
   * Configuración de API Gateway con autenticación JWT y rate limiting.
   * Validación de métricas de latencia <1 segundo para registro con validación NIT.
   * Implementación de Audit Service para trazabilidad de registros.
   * Pruebas de concurrencia con 10 usuarios simultáneos.




## **2. Avances del prototipo versión web/móvil (40 puntos)**

### **2.1. Avance de la versión web que incluye navegación a la funcionalidad definida (15 puntos)**

#### **Funcionalidades Implementadas**
- **[Funcionalidad 1]**: [Descripción de la funcionalidad]
- **[Funcionalidad 2]**: [Descripción de la funcionalidad]
- **[Funcionalidad 3]**: [Descripción de la funcionalidad]
- **[Funcionalidad 4]**: [Descripción de la funcionalidad]
- **[Funcionalidad 5]**: [Descripción de la funcionalidad]

#### **Navegación Implementada**
- **[Design System](https://www.figma.com/design/XyYELf0pRZBwut9XyN2GDQ/Dise%C3%B1o-Base?node-id=1-2&t=wL6LEGgAvHHJfOI4-1)**: Elementos básicos, componentes reutilizables, definición de íconos, tipografía y gama de colores.
- **[Navegación Web](https://www.figma.com/design/XyYELf0pRZBwut9XyN2GDQ/Dise%C3%B1o-Base?node-id=1-3&t=wL6LEGgAvHHJfOI4-1)**: Avances de la primera semana de la Navegación del componente Web

#### **Estado de Implementación**
- **Frontend**: Pendiente
- **Integración con APIs**: Pendiente
- **Testing**: 0% Pendiente

### **2.2. Avance de la versión móvil que incluye navegación sobre la funcionalidad definida (15 puntos)**

#### **Funcionalidades Implementadas**
- **[Funcionalidad 1 Login ]**: [Login de usuarios desde la APP]
- **[Funcionalidad 2 Registro de Cliente]**: [Formulario de Registro de cliente desde APP Movil]
<!--
- **[Funcionalidad 3]**: [Descripción de la funcionalidad]`
- **[Funcionalidad 4]**: [Descripción de la funcionalidad]`
- **[Funcionalidad 5]**: [Descripción de la funcionalidad]`
-->
#### **Navegación Implementada**
- **[Design System](https://www.figma.com/design/XyYELf0pRZBwut9XyN2GDQ/Dise%C3%B1o-Base?node-id=1-2&t=wL6LEGgAvHHJfOI4-1)**: Elementos básicos, componentes reutilizables, definición de íconos, tipografía y gama de colores.
- **[Navegación Mobile](https://www.figma.com/design/XyYELf0pRZBwut9XyN2GDQ/Dise%C3%B1o-Base?node-id=0-1&t=wL6LEGgAvHHJfOI4-1)**: Avances de la primera semana de la Navegación del Componente Mobile

#### **Estado de Implementación**
- **UI/UX**: En Proceso
- **Funcionalidades Core**: En Proceso
- **Integración con Backend**: En Proceso

### **2.3. Implementación de condiciones de usabilidad (Accesibilidad, Localización, Internacionalización) (10 puntos)**

`#### **Accesibilidad (WCAG 2.1 AA)**`
- Contraste Dark / Light
<!--
`- **[Aspecto de Accesibilidad 1]**: [Descripción de la implementación]`
`- **[Aspecto de Accesibilidad 2]**: [Descripción de la implementación]`
`- **[Aspecto de Accesibilidad 3]**: [Descripción de la implementación]`
`- **[Aspecto de Accesibilidad 4]**: [Descripción de la implementación]`
-->

#### **Localización**
- No aplica para el experimento.

#### **Internacionalización**
- No aplica para el experimento.

## **3. Documento de arquitectura ajustado (10 Puntos)**

### **3.1. Modelos de arquitectura y diseño ajustados conforme a los resultados de experimentación**


- **Ajuste 1**: Se realiza ajuste a modelo de datos para incluir componentes de Auditoria, instituciones y cambios al elemento usuarios en el modelo de datos de la vista de información.
![Ver Modelo de Datos](http://www.plantuml.com/plantuml/svg/nJpRSjiuik_w2gnVx3ZshZEpsTfIPL9BIqnMixAaqSKxKwTEgM2oBM5C0Xe0zCI9yWdxj5ym7t2UzcrUysEd6Y0fa0HfRp9xJXvcBA9nwtit6lYBqbJgB4t8bOWX4KEgXUhzJcyX1K9_LkT2Khw1dhfZV4SbJSaDZUusKcGy7eX4IA8bvMf79N3jGANqtHKeHJUmOE-1V7rnuJJ6EqPUl7I_g2sDnS-CRyWjJHJqVXV3BUD0vk5W6KpUZaC7Dc4SzCCEY91wAtgzO_96oFTKaiYiXyD62eAWHCCxBKWCX6h9RZBSsM6OAA5A1Tgsm1l1jTtFPKAZkrQuKIIusT45JZmG_9PjCaaZzkbV76S2fK62q6md55bTZUr2W6iMqnWKWiJKiv1Nh-Xc8s53DPnB8VJhr-H3Zn12Bcle7hFDLbyc6PZM-h9D3o5ZaFRhaCgx4jWsBBSikkEW5Fcwzx6v35ogVkYU_gq4u4-Utq9xfhgdIGRdukP7Y1xPxm-G9EBd9yqujVpgszazS7skj93GFTkCyRkdxGvWPu0ziqcWyNcACjKzsU21FXsL1jWpMKIZBJmosz-tGFMJPXfiHIGIgX6BlMFo3VuZry5u5PBfvRVXOBamd6s-ztOqkgCR84VND17ISlZqvaVGGXqHgeWXyjeIMULBCwicLuB30sbX0_ptdD1KP5ptoHneudoECYc1HmzzCqPCGvwbPVFv-NG7A962Wpe_TqUBunEXjo1jluTd-VyTa3HBDDib3oUtDD92sfazS97Wzo3rKfpurbBfyD7yr_m7U9QIkKWGXg2ePIb8gfdWbNq7mwlHfFnr7Kw6uN0wBpyCngDmiWozWuTAqrWyDlvWERgUbZz7azg7o_7qkrKO3AVUAMQKgKSc64p7qwlBKL1-c8NpLVaZ7Am2TpzNuVUZWN-k0qexPviv4nqGjreC3tDyF_5Ei6GxCHHHbWBNZw5j40vNOsTFmIAOJUSv8V3VV3NmJl8MECZ7HhyA5eFLU3GvaE5DU1LEt0_JvToFfZT2fezXQHbSZiFbOVc3OBPmj_DjC0ykGuSfVa3JUpdkuhEP574MwI_bjs6u64mdoz5arSPp4tOFoPo1sZmsrsNmxTJXhE7ey2iOBwSTcnaB3OyDlWeTSipcq-z7LzFrTJWPX7DNNWUZuG5ii0hcAA-J89_SKQh1R4J2wt2o98lbV3LOhkPXNQqQ4BHSLftI7LiRGrRLfIi5SWuRfhHTDlRoMpoh8eF28I8n97PyKT6LfkloOGTzij2IyOtJnaLw8o5J6PLCUDep1H9IoX9VNwOzNqMc8v7wvg8HRiVJe5aAIjDqroT3gc79Kd2xPJ7JB2xwaGyPPpzbyF49LkAU9Yoc6kRmKmPAdpphaqiX4iZDj0LAnCOW3Lll1OkTffqK4IZbKgC-XiE0bdp1R6I6MsYPHJgJq6KMpyz3bSDHykrYEcaIpeClQRU35ksmi7oFlnabcfsgT7W2-hN0BI766eFTIf6QnX_LOI7F-atiUQZvA0ayQEdsJNvhANYS8qCSpS-F1SXajEpOgKzBxFVdv_kzXmFxv0XAFZio_Pj0UMyVylhaAEUv8rVb3QTNeybeIeOX2LRBSB8S3OB1wDC_9-G7ibgiWlbekgZhmA586MScabjPV5jbY2XUnoAbZ5UquOWhpNHcKHae4J4QKqKQmKrD5rQGRaWquXes8Ca75dzia7xD3jDuQBoZJFLBRybbOuYsT2qjoeHVVKMQtOiceJjyM-n1DUHRBxHEJJV5y3IuR6UOYQPmmk5d_ByZRYLiGuPouf3MOBOBuRaaZHobxSEw1zEHa1B46XA8j1ISHQ9TxoDTbFfPoFYlL6tRH3Edkwi-HT8lN7TNsnhNeU_utK_XW4W2rH07sajyY_osrdkGoZ3SM3n9UT1CRv7j8rI2nTuTQZPrIRJ527gMWo83p9hTQWn3bM8RFXS9d4YHG8ag3sJEWAYBEZcq1Q3GT0u31yg8kC_IVX4xpq3UikJ0rF-6zjYPhksyt63sf_0vtK6IiDXdR3GaS2kuhoakmfjHdAUXl3RSYOFwpR387Oz9Y5fqNiGo__WnxAZKD1_U8y4nsuYPK9hwpANHc1CQiPJP0L0kdFQD2R3wJg1LySVW5Z14PtGKCv7I5XVclU1UvV9PijhWfGMWr1vuoPUngRlc0mFZifK2XSCinHtmps4jjWlYM89IBVvAiF4xZzr8W7Sx9a6rj4gubQ2sbJLN9ILbPbUuAD2lBCHhrzccIWUe5PX-y4pnGUk4V4E--YFPYaogZtK2j7W3wBg83wNDwfEZ77EAK0iar57kDbcGtDcfgeK-ERB2teGL7sfaxvCZPJw0QlE9PlFfS3LOJXSa9AC9XeRe4NKuH4KCRZsYdVtbSueAmC-ppld07URPol0bbPAgBllRgjvYK95akpRLGZLiX4GXzhIgxAO4y3Gdz4P8geNVKzz9nYEsOoB8tIwFVk8HS6qDh4z1OGBc3PKfZI13Mzi_v6Ggec1zlWNbJBU43HQDWOvQOZW64cRIHPN7WWiUivpV4rmJfuNcR8nvpsAwqYov0WNAv_di94HChCeLDrAc9aVdJSNM_ICtN_J_v0xPqMQIHSONC7ySqi4rNyDwGWjDTQPEbFcVRoljJieSDbbY71FrQ00wAFZN4TH_m-FmoCUJ7UWdIjwCnXAyucUPTf1GnMvPr2Ob1ViEQ0oSlZ7Sr6HUViZrzUk9loSmJGEl8uuXA_Bkbsb0LexJZk6cbdGQRqGC6x_wYgZrp8PCxGHdD-X1DoMnW9g30dbFKUZQWQuOPsat17tN0f483Mrks3LwKYr-c8OKnGuJ1a6aC_JbQYStsoo5cCOjhTbDpZnlc39AjB44A5Er_LhQzZ-cCQJ1DYoqYEvEVige4SaIQzvuGq82L7LqyORRt-M0g9U-UxnJj8NeBaJNwsavneCS6B_oitrGq-jlyF1PCg25faatbrinKGUWLh_GMgQ2b-fs2K_oqfmFsVjS9xKvZrzVN105Q3UR_cEfDdB_hwce--IeL997pJxYWqy9zSdHGQNadgO7B9-qJZqpPRI5LZyo78w6qmNvWHWViYkbDeEOnRd_Q4w1lTwZ0NfCSs84jv6m-6vC_YwP1hB0iuTQP8m3hJ4dl5gDXkJLgzdVNhjKDMSlOctX-kGwc0_-6inFNbuy8wzUhQgmKOAA2DpHtbGXxe7740lP0OAnRpbTE5bTdHnpTDwIuxFZJ6941CTdnpifDfAcD1R7ptmEZkc7HYaMnsV74HQ6oDJ-i2S2b9iVaEvePBy3lsV5NngHQhjI7a5IdqTbDqPs-cGO3aPNmVZanLTdNxaGBDrXibMeTX2qynbgxWwOHsOfl3sxty5qTdnsF0idnsV7gyNm-Epuwlj9PTrbjc2Txx5Fbk7toqOw51HAQqmTiD5Lk5W6LpFtTEB6M3whfHiZvIx1ccf_xzmkjBQNbk5oz7OqMJfyNIqY66b8JmerTrRQqsTzSbrLqH9ISGy6d6b8HnwGY2OHkeYmHBoZ4Xz2nD9gkOFhXdBusVxb6mivvqG2LOAxpKrRe24j9ThZP3udkDuE8MrASKse2lHqW1HuMokHi8Xfwz1Cbk5RvpJL0IjboWjcZS4wA-EKaeClMeHWlHCIephw8noWNrQ17nSxz9NM5BEVr5LNBoukdZMO_FxWEwsjZpKCdFg1Gfki4Vc5YEs0nopNGHMjuYWIlyfe4vO6D-GHZI7fuxx176AM-mMVezxpBTBSQY-Myz7ahJj0IPHr9D9T0bQ_DWbkxNi-K6dWlN9Vk9NjirhrKzDJZQ7EpvVBSP-yC8ccVDkkes0bgZ3v1ndhawCN_OcHgTpGEw3xlOS0fiUB75aTkQBh44k3GhJpu-dRJ_zOu75QTxRe7j0UWhNtAjlj4jPYyWlOtyBg5sDrS8QaxmLVczHRSX2ahrw-V5O_dkdq2QmvB-OhnCZ901sV7SUOXc4t6Ok5F3uxPkbEICIqhDfsUthRif93ohq4k7ZcpvFNxLIU9M_H5VROA7SeH2BI6qRHYm2PeTX76RMhJk4TYweY7u7KPGHU2Fr__NUhlsBF6H43lFnJPShed9esYMZYnFQ5DlowvZmmI7UY426aGWenyuhl_ucnjeFCgMPyWvRJ_jMqd3IE1mNgJ325YFGOs6O-gDFCpZDDGukBDZihCqqxP08Z4ZIZijF5tR8eIxfChJK_fGjB6uPdAoHTCuv9GulkUjijuwMFre38TJhkfJHRvLp6lLr7cLJMCSvrEdNi5gsvZ4fJFAvP6zExlaiF_FPdFx_PXObrodXclDiclpcvYRMfIv3CuC5lzp_NqMomm3LJJDE1I46YNliDLEcz6R63PvuGyZmUDnajQgSwwA9y4yTdnneYpYAaeO9DbliqXhmtalBtj2D6-WBEQBAnJpDOA9UP_H2thCLVm8ojpkAA2_ddgi_7DpM85rM8Rlufd6ErJWMMpSJ8iaY7YgfECPoJL1NgDCPp5Qn_kcpuMsfjZa1R1jf9WPc-afo-FJ-cZf-aRirT4iFn9ucmchIfH8775YJ7aScEUrNoWY97597M6IaoQKrW5MqXpXAOmBjyVjJxLTti-515oULq7f9PC0-A3zFLV32QlAtxJwRcoKgYSPfCYTtQb5LM7AQYDWfesbbywGYvCtGDapXAXv2NMgI4yJPgKy7PucZOVV0ilS6I-1fXY-Rg23KVo8B45BcgpfcfaMLVosEyPkfvxB69RtSHpLHBu_dv24--QXbS5hzRk_XQknklmHqsNMiuBBebBx13hyaMXPf1cbow0MqhUK_ArPYKm9Wf_SgqlFP11xSQvCbEA9OBL1s-6T0PHkHqfxP2Tx3YSw9oeFymfxLf3sS1dyCgLP6Xzr3isKNm6Lwuebvg-C2ny3J_t87ScHHO4ie49zwhFWr1dmED_N5HFavNikK0n4tjKeiqOft4EYy_XdXTS8m7wyw8VhntUz_U4zLYHClzoelm0zIGQehPhlh4UDhYW9sq-DUkgitZxIhJvo5tmLvvsDtMpI5dtd4dnOCDtsgr6bVJOJYUBZ3-7eTOiH-GmNVpHdxTqDjSgLJat40Oqu6iiaxjPrznne1gceYD-3AkYl9HkdcgcfzhbhSM8AtyvbHSj43aIRaYxTAQailFUbXY4drvngtfmrVAE5gcTCworwN7sl30M4etmDUPJDniGaLdQRfHwvjC_PIPX7SZajw9NPPGQJEOaP3jISJ7XAdDPkLqAD5SQtOMK6kfBBsjt5rXTTyrfjhKbt6Rj4DrPeib4nW1rABEZQIys48H7iJCHXKfvTGaETJniwxWfdvqiJRdPEu1HuqQPJuvTvtzoUJIGQSAHymX6-R9nb5gJNK9uqbrY9IX-IkSTDfnl0AQhgCitIKcEhsSJiTXCFaDU2admRh0NwtPfSIZnyU2OyO-fl6Nggd3G9-fgIp5O_SykHdu6nYPrqnuSr7tU7LrVJYDRMUU_70Qpo8m08ZkMhZd7Kk5SlFz7kRX4849vINWiIl_JSbT8Es0cxfogStUZ9BcuJWOZAQJS472oN8U5gddmjPrt2PfARdiaoDR6KKce-LHrm1EnIIwW4LHwr6lzGgAQzhxvCXSF1Boq_zGdATIatb8okVYsu2e9srmtRdSD63T71yEMIJiZdg7_7aniNFqNoQeZthvUZuAttYCHqds04Uz-feQcx7AvGZfDuSaJpsu0MPzvJMC6RSD2n6gnnXjK2sb2XqzMdRG1bxTX-DFzUgr4GtdoTPZcByhsp4tbLoxP-uecG-j6whMNZYgpnAx-7daNEgSJ9U5u0n3eqeMzbSm_surMeQ3vQT_JaQ3iYYZnuK6eiMEYDiMqUcTdiwebf_-nKzF-oGqQH3od0pjgSsrBJTaWlTEJx_DL746a8FRvlA92blTR2VeENUOQ08AZzzGE7kdfy5YZfs3nVpyukAFv6G1cypOXsVaUVxrJ-GaAENiMGzuJ70hrGtbN5VTGL04N6GkXCQT38VUjIF6cTAcVDy-DK8ZkzWUS1BHz8QPIwo5XY0FUEF5NdWnWtJjX5oz2HhBJk1MstKtj5ED2YQg7afs3zpSv7rE3jZmRcOfwNkQUxcao7VsOYWBWzsTgFhA_qHEp7iZiK667SITih4JYUzBu5OgLUZLJRYdkS_9SZdsBdoHLwsJmy4PLMSznkyTrgAP5kcdNn3pXerKWURwHhuY9sEQa_JL2zLOzutGMgHM6Eeo-GWRJNUQfKnf5f6nYEwm-Ao5gxGK2M8RIxlj4mwCzinZBRche8XY-1p4fryuK4COO_2RcocauMjo4gg89WM5MpdBqNWUZY8BaSa82-kUcxZHku43rKi-Ekj9B60pLpRTvsWmANnceHXcrP_0LXqKiTgqkkm5tL0oerg3vEGvmVCn85SqsZ8ERN9Go76DftgHu6QjW01rjgel_GKv6LP2ntOHgDk8wWvC17ymCQYFmDQ0cS82gqRyoYbBq908mtVlgH6Bn65k-_xFpQTVRJ2cFBA0zqbmBXv11-9hrhEw_hUp1NbUOvz_JmEPuz_yZQ8oR8R6Sb-I4rEnMRnu5Bv3ehVg_bhLOWtffiGaK2n6rMEEkywNMocopTQxzYgfyxC_pAWalK8upr23OVvOvoz0HOxvw5H3BoykqeecAgpvO3enBphavdnCXgFWxJouAgei4jXWfvnGXjzw-s_8wUa0duZXEO-VvyzhcOTpOY3ccQtJK_BDlhS_FGqJC3VZJa_tfwV38e5Xjhq_FPq8NI1XRuSEQuzCvGCrpnRtDGKv70xth_01htxvZDJhu7sMlFe3VdnjnYYEgVUvbp4rbz_TRkP1fzVN86DmErRlok-lyQUdjttBwNMGKicIH5IdTjxTs8VsbsMqrTNuYOEu0UdUaMcKSNS8V4lfzO1HxdQkb3tjhLaq9ZBlQHvHUhsKR5DTk9jWtrVbq9qJ7ujwFHUA7ZeZFQ_igqCiCenz8EYBVVYEHlRQ992CYpso3oYqIJ6L-zx-ulU_Vx4VW1H4jBMV5krf5cs5Qe2yG90Lxu38kHaT8OOFZnmMYANVUtkl54KLOvrFl-85xFs7gEpm4G7pUs1xyqfK6v3MoSSzbcSJBSYOtKCT0bUoh76zhGlVsqibA5lcrJUpYPjFloYSfxVFoyptaq-_OdKnFiW6iWw4jn5AYDYMOTP0yWhxFJ8_ZK6AFxoXYQeFL5IPxz_WGJDvC2KK7fZzGYJ2daRNMaqnUuuiBBarEhGgKhqzLiKlN-y7Wl-OSItmp9x6TYsHIC1w0NlKQLP9zNf_0HvdQVA_)

- **Ajuste 2**: Se realiza ajuste a modelo de datos para incluir componentes de Auditoria, instituciones y cambios al elemento usuarios en el modelo de estructura datos de la vista de información.

![Ver Modelo De Estructuras De Datos](http://www.plantuml.com/plantuml/svg/bLZRSjiu4dtNL_Jg9N55Mibnl3NBSgL6bfMDTdrHT9bKTih5Wi2sX349S01GjYFxg-OJziUs090KAD7CZ1zS8jdTE7swqTt0pqeJgRCaXYiHOIn6IikCwamITK6qKAs_wJKc2EH1TOKaV8KjTSzuIYH9O4de_KgAZ4T34Gi9MXAkKYAHQqyg8OzNg1HPuOnzHpZfzxsFKShW-DH_ezOa4W-Ch-2En0fRhJSm5FoEhJ99AFlV7nmY16hMGmL61QX8Ki6HQrIUdV8jR5i00ETxO2_PQgrd6Z4-ZpDq8a96ADtd2oBlom-V1DVkzNbCw7thnLid9VIUhF2LLGOne_XN5YXV-sjmeR79ZMyOn-BXO8aR5x1w3rgQwHZpi1jElT2RHnV-Lk5UUueHKp0aT8qmooMndQFQaTsUeL9CS2lOXhCpQdvy_9WBchzVCuKoL4uksDed5htSGhVx4NxzzzSvpCKzSdW7LwX9H3IvtUdEvvS1V82ra4Ivro_s_pwCYHHHHdKJZDI91DlyXmSYruOBr8J52jx1J0jwlu_Zf0y9uvaMZL1kJ4HcccXiGcFZ5YeZ5cpTmmxFC9DcLu6r0kzW8iLAebBxW8ujCKrWndo3N0lvr8I55K8LRe9jB2ZHJF02rc13M4oMCJfwu1rCKQ7SOBGFxFJF43KLMJD7qWY48jKiOTyjac0R4OqlmVQxu5Z0kd42686rQC8tcW_s8Rsl9j6Bb-k3oHX66qVuwvc-K2Ydk69AIujbC1aRt2HbNJJALUpEtlmfnG1ioakhYjB3DSNVCrGwW2qNoL9YfZ8YcUXO1Km8Ypl0cNxnL6uoJKM20QYCKbJg-OwmsFi-e9OciDhmRDJX6OHULnQUimIL9aaQm7Xs0p_zetyCY_dGjvD5J8yl0bWinXUm-T0Kny5aRBtro3ix-qq9tbLqZGcf4cEv2g1T8QNjBIt_EYkYOANjq-8R9JalxHfYV3czOwRzll_-jDl_P_Vum_puDEYV1E-F_rknQJXYaV4bOr5tyw5TbrmJeVHAukpB9SpDtb4rgJNcIZETKIOuge4Ib968A4EZAOTBelOs1cSwWF7r72RJyTLW-Wt-C_hc0NEyXMndDO1V1jFXvy7qxVlJqoEulfd3zUBoqjD92LCxgUD-lrRg3kcQv56J8e3v-6eqcm-k9d0n-ZHONCvXk9XEHzVpiFoo5uID2E3yvkPoDBWkTURJnQWfmQu8umLthr6IPuaAW4Km6qt7WyiEE28gldU02YbHX1WZrL9mHaMLdCNr-CjYr86KAFKWP1IkYLhlsJ3PCxwUTq2AkFnqsZygNNgJu_63GE8t7QWok2Em0uwTWfpRWyRbV2kSwa24YagM6iiTI2LIiqSeqRWIaf6G-KKvnOX5XO4IMjG1a-oHw80MciGTe1A9nYWa-dQ_FHYL00eiLZbRCahC-lP9cPuGHaobWhDbZ5KFDeYHcU4S12eYjX8xNwZWcb0j6ikCsMu_IWDRNOGAAmwx1-Ul_HvgbeeEH6Rc2Tsh3fHRlzRrC14RbZ1hFRVgKs4CUY8c45opY4JrTXKgkzV3F1Q7WT5c9hAfrm5yJ9b45HBzIeHi9GfZiSgXQRACYSaebno-NUSpuHebC_4umFTAhqOIsTcnWNk9AakGXvOo5RXKt_TAapWNs75KHCido2OJYL5gzIUoZb2TcVnrJmdZB16tUnDeAiKTYqq6-eYoMBE4XCPLIGg0Av9lYrJY7Khab14VdHjCrapPeQbmzBlWf0CoqwISMI9Zac6IYj1Q_a636FC87sixn4IoXCYdKk3iZ9cV-tESrqR2z1wV0bXgYVYMCtrqUrWiAp8iEgehEaqoBcmD4jx-yOLUZUTHKmxEa4YwRgPW1rjPwG1MZByrErvja6eXt-OzuVdPBw17jUouJX50njdl6URO3zj7hQvjqRNaLwFau9IY1vtxTKtNiND22LDraIdBYnFp4tzNI7p5QlqipUyAQ5aj6aCrGNadP48unH_4AmVg-b1eTrAnQj6Rwf5wgULs_PByLWBUxqL7yFNpQ3eww55m1iVzsa8QUfEWirc-oElhKLqzpqjrwK9PkGi4kpVm4Qvllhuzggi9inEu4DHKq-OpII5qdj5xr9PaTT9TsgSgqOavpsTf6Zzrern9TSrkkQsLOGbPOPE0n5J8HXFckYXBVOdwN2byg1mVr4ctk9_OwpAz4dwFyOrW55Ll-uH4llIsYU1w_TBpyFIS8xsyBgZUDf-Gdch5JADGFR8XcaXL4SZzxMtrKuelJIlcVlUA9jbpPzPU4mUVM8pch5X4qCn31qVASUvk09EBJs1x6JmmlORayDwakD4OMxy2-8hB2OZYeEm9cbCj39p3kTZnQV_n-BHVEQXQvzt2X4SmUgGOWztYsc-Cvyxt08Qcdw9I687Ntw8iIVqJ-1kOOanSFGFaMg8PI8jhgPP_jsIF-hk300JG_eN4p52hxCaGyXicrMxvbq5Mhz8vZEgN32Kp5uevJOQzTcllviQgUbEdKJHpa09xN-DcITLkLUzOhDPX_JFAYzJ1jLKeNxDLSwrWJTIV2Qj-Nu_dW8_c1CqfjbyrLQLjQCkf0euFZZY9LCYetJeunzSHS2bM2gItI4b3wnN4XmYA9lbtSuoQZZwDfgFhuMW6bVvcFhPRdgAninj3ZPr_8KVf6CqICnxbdFgG3xK-sx6DKH83uIH-Kio0twkaLk-WCXdr6xaYtDus6JDaXUrMkNjVrngw3GtQRl9MwsVaKPR4_mS0)

- **Ajuste 3**: [Descripción del ajuste]
- **Ajuste 4**: [Descripción del ajuste]
- **Ajuste 5**: [Descripción del ajuste]

## **4. Plan de trabajo y tablero (10 puntos)**

[Tablero de Actividades](https://uniandes-team-4.atlassian.net/jira/core/projects/PIDA/board?filter=&groupBy=status)<br>
[Tablero de HU](https://uniandes-team-4.atlassian.net/jira/software/projects/ECS/boards/1)

## **5. Video con evidencias (10 puntos)**

