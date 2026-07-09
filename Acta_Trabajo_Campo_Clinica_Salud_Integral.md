# Acta de Trabajo de Campo
## Registro de Comunicaciones y Levantamiento de Información
### Clínica Salud Integral S.A.S. — Auditoría de Seguridad de la Información
*Papel de trabajo — Fases de Contextualización, Matriz de Riesgos, Evaluación DAC y Pruebas OET*

---

## Resumen Ejecutivo

Entre el **1 y el 13 de julio de 2026**, el Equipo de Auditoría Independiente adelantó el levantamiento de información de la **Clínica Salud Integral S.A.S.** en el marco de una auditoría de seguridad de la información, tras la firma de la Carta de Términos. El ejercicio avanzó en cuatro fases secuenciales: (1) contextualización institucional con la Gerencia General, (2) entrevistas técnicas con la Dirección de TI para construir la **Matriz de Riesgos de Seguridad** (Entregable 2), (3) entrevistas de profundización para la **Evaluación DAC (Diseño de Controles)** (Entregable 3), y (4) un cuestionario formal de **Pruebas de Efectividad Operativa (OET)** sobre diez controles cuyo diseño había sido calificado como deficiente.

La contraparte técnica de la clínica estuvo representada por la **Dra. Marcela Uribe Santos** (Gerente General) y el **Ing. Felipe Ávila** (Director de TI), quienes reconocieron de forma transparente debilidades significativas: ausencia de MFA, credenciales compartidas en Duitama, desarrollo del HCE sin estándares de seguridad, backups viajando por internet público con llaves de acceso de privilegio global en AWS, ausencia de bloqueo de cuentas por intentos fallidos, falta de cifrado en el NAS local, ausencia de Branch Protection en el repositorio del HCE, y omisión del registro de las bases de datos ante el RNBD de la SIC, entre otros hallazgos que se documentan en detalle a continuación.

Este documento deja constancia formal de cómo se desarrolló la simulación —quién participó, qué se preguntó, qué se respondió y cuándo— para que cualquier auditor, agente o integrante del equipo pueda reconstruir el proceso sin necesidad de releer la correspondencia completa.

---

## 1. Datos Generales del Ejercicio de Auditoría

| Campo | Detalle |
|---|---|
| Cliente auditado | Clínica Salud Integral S.A.S. — IPS privada, fundada en 2009, sede en Tunja y sucursal en Duitama, Boyacá |
| Tipo de ejercicio | Auditoría de Seguridad de la Información (simulación académica) |
| Firma de la Carta de Términos | 1 de julio de 2026 |
| Periodo de ejecución de la auditoría | 1 al 13 de julio de 2026 |
| Consolidación de papeles de trabajo DAC | 2 al 5 de julio de 2026 |
| Entregables identificados en la correspondencia | Entregable 2 (Matriz de Riesgos), Entregable 3 (Evaluación DAC), Entregable 6 (Matriz de Hallazgos, pendiente al cierre de este registro) |

---

## 2. Equipo de Auditoría y Contrapartes de la Clínica

### 2.1. Equipo de Auditoría Independiente

| Nombre | Rol |
|---|---|
| Alexander Niño | Coordinador — dirección general y aprobación final de entregables |
| Luis Alfonso Rojas Martínez | Experto en Seguridad — evaluación técnica de controles, HCE y SGSI |
| Sergio Nicolás Ruiz Pinzón | Experto en Infraestructura — evaluación on-premise, entornos cloud, firewalls y backups |
| María Medina | Redactora — consolidación técnica, papeles de trabajo e informes |

> **Nota de consistencia:** en la correspondencia inicial de la fase de contextualización, el equipo auditor firmó bajo los nombres genéricos "Camila, Sebastián y Laura". A partir de la apertura formal del Entregable 3, el equipo confirmó por escrito su conformación real (tabla anterior) y solicitó indexar bajo esos nombres las comunicaciones futuras. Este registro homologa todas las referencias a la identidad real vigente, dejando constancia de que la correspondencia previa fue firmada bajo los nombres genéricos.

### 2.2. Contrapartes en la Clínica Salud Integral S.A.S.

| Nombre / Área | Rol |
|---|---|
| Dra. Marcela Uribe Santos | Gerente General — interlocutora de impacto normativo y presupuestal |
| Ing. Felipe Ávila | Director de TI — interlocutor técnico principal |
| Administrador de Infraestructura / DBA | Respuestas técnicas sobre NAS, PostgreSQL, backups, Firewall Fortinet y VLANs |
| Líder de Desarrollo HCE | Respuestas técnicas sobre ambientes de despliegue y repositorio Git del HCE |
| Área Jurídica y Cumplimiento | Respuestas sobre RNBD, contratos con AWS/Microsoft 365 y Aviso de Privacidad |

---

## 3. Cronología de Hitos

| Momento | Hito |
|---|---|
| 1 de julio de 2026 | Firma de la Carta de Términos; apertura formal de la auditoría |
| Fase de contextualización (fecha no explicitada) | Presentación institucional por la Dra. Marcela Uribe Santos; identificación de puntos críticos iniciales (MFA, credenciales compartidas, código HCE sin auditar, cifrado S3) |
| Fase de entrevistas R1–R7 (fecha no explicitada) | Entrevistas técnicas con el Ing. Felipe Ávila y la Dra. Marcela Uribe Santos para construir la Matriz de Riesgos |
| Envío y reenvío del Entregable 2 | Entrega de la Matriz de Riesgos de Seguridad; reenvío en Excel limpio por inconvenientes de codificación de caracteres |
| 2 al 5 de julio de 2026 | Consolidación de la Matriz de Riesgos Definitiva y estructuración de los papeles de trabajo de la Evaluación DAC |
| Apertura del Entregable 3 (fecha no explicitada) | Entrevistas de profundización sobre 3 controles: identidades (AD), perimetral (Fortinet) y respaldo local (NAS) |
| Corrección de identidades del equipo auditor (fecha no explicitada) | El equipo auditor formaliza su conformación real (Alexander Niño, Luis Rojas, Sergio Ruiz, María Medina) |
| Fase OET (fecha no explicitada) | Cuestionario formal de Pruebas de Efectividad Operativa sobre 10 controles con diseño calificado como deficiente (DAC-008 a DAC-037) |
| Pendiente al cierre de este registro | Consolidación de la Matriz de Hallazgos (Entregable 6) y proyección del Plan de Acción e Inversión Tecnológica ante la Junta Directiva |

> **Nota:** varias fechas puntuales no se especifican de forma explícita en la correspondencia revisada; se dejan marcadas como "fecha no explicitada" en lugar de asumirse, para que el equipo las complete con la información real de las sesiones si la tiene disponible.

---

## 4. Fase 1 — Contextualización Institucional

La Dra. Marcela Uribe Santos presentó a la clínica ante el equipo auditor: 240 empleados, presupuesto anual de USD 2.800.000 (USD 420.000 para TI), infraestructura híbrida on-premise/AWS, y un sistema de **Historia Clínica Electrónica (HCE)** desarrollado internamente. Se remitió como referencia el organigrama en el archivo **image_27a3b3.jpg**, con el detalle de las seis áreas funcionales y los roles del área de TI.

Desde esta primera sesión, la Gerencia reconoció de manera proactiva cuatro puntos críticos que el equipo auditor tendría en la mira: ausencia de **MFA**, credenciales compartidas en Duitama, ausencia de auditoría externa al código del HCE, y necesidad de revisar el cifrado de los respaldos en **AWS S3**. El Ing. Felipe Ávila quedó designado como interlocutor técnico principal.

---

## 5. Fase 2 — Entrevistas para la Matriz de Riesgos (R1–R7)

El equipo auditor formuló preguntas dirigidas para precisar siete riesgos preliminares. A continuación se resume el hallazgo clave de cada bloque temático y quién lo confirmó.

### 5.1. Bloque de Accesos e Identidad (R1, R2)

| Riesgo | Hallazgo clave | Confirmado por |
|---|---|---|
| R1 — Ausencia de MFA | AD on-premise no expuesto a internet, pero VPN y Microsoft 365 dependen solo de contraseña; portal de pacientes público sin capa adicional. Impacto proyectado: movimiento lateral hacia S3/RDS y sanciones de la SIC/MinSalud | Ing. Felipe Ávila / Dra. Marcela Uribe |
| R2 — Credenciales compartidas en Duitama | Trazabilidad legal del autor de un cambio está completamente rota; solo se identifica la IP de la estación vía VLAN/Fortinet, no a la persona, por rotación libre de personal sin bitácora física | Ing. Felipe Ávila |

### 5.2. Bloque de Desarrollo Seguro (R3)

| Riesgo | Hallazgo clave | Confirmado por |
|---|---|---|
| R3 — HCE in-house sin estándar de desarrollo seguro | No se adopta OWASP Top 10 de forma formal; parches y correcciones se aplican de forma reactiva, solo ante fallos operativos reportados; sin SAST ni revisiones previas a producción | Ing. Felipe Ávila |

### 5.3. Bloque de Respaldo en la Nube (R4, R5)

| Riesgo | Hallazgo clave | Confirmado por |
|---|---|---|
| R4 — Ruta de los backups | Los backups de HCE, réplica RDS y NAS/DICOM viajan por internet público vía TLS, no por la VPN site-to-site, para no saturar el ancho de banda operativo | Ing. Felipe Ávila |
| R5 — Privilegios de la llave de acceso AWS | La Access Key usada en el script de respaldo local tiene privilegios equivalentes a Administrador Global (AdministratorAccess); no se aplica el principio de mínimo privilegio | Ing. Felipe Ávila |

### 5.4. Bloque de Impacto Normativo (R6, R7)

| Riesgo | Hallazgo clave | Confirmado por |
|---|---|---|
| R6 — Conocimiento de sanciones de la SIC | La Gerencia reconoce que la Ley 1581 de 2012 cataloga los datos de salud como sensibles y que las sanciones pueden llegar hasta 2.000 SMLMV, además del cierre temporal o definitivo de la operación | Dra. Marcela Uribe Santos |
| R7 — Aprovisionamiento presupuestal ante riesgo legal | No existe fondo de reserva para sanciones; el presupuesto anual está comprometido en nómina y operación médica | Dra. Marcela Uribe Santos |

---

## 6. Fase 3 — Entrega y Validación del Entregable 2 (Matriz de Riesgos)

El equipo auditor remitió la Matriz de Riesgos de Seguridad consolidada. El primer envío presentó inconvenientes de codificación de caracteres, por lo que se reenvió en formato Excel limpio (**Matriz_Riesgos_Clinica (2).xlsx**). La clínica confirmó haber verificado los niveles asignados, incluyendo el **Riesgo 1 (ausencia de MFA) con Nivel 25 – Crítico** y el **Riesgo 2 (credenciales compartidas en Duitama) con Nivel 16 – Alto**, quedando el documento como base para la sustentación ante la Junta Directiva.

---

## 7. Fase 4 — Entrevistas para la Evaluación DAC (Diseño de Controles)

Con la Matriz de Riesgos archivada, el equipo auditor abrió el Entregable 3 y solicitó precisiones sobre el diseño de tres controles asociados a los riesgos ya validados.

### 7.1. Control de Identidades (Active Directory) — Relacionado con R1 y R2

| Tema | Hallazgo de diseño | Confirmado por |
|---|---|---|
| Política de contraseñas | Política por defecto de Windows Server (mínimo 8 caracteres, complejidad básica); sin bloqueo por intentos fallidos (configurado en 0) por temor a bloquear a personal médico en una urgencia | Equipo de Infraestructura / Felipe Ávila |
| Baja de cuentas | No existe flujo automatizado con Recursos Humanos; la desactivación es reactiva vía ticket de Helpdesk y puede tardar de varios días a dos semanas | Equipo de Infraestructura / Felipe Ávila |

### 7.2. Control Perimetral (Firewall Fortinet) — Relacionado con R4

| Tema | Hallazgo de diseño | Confirmado por |
|---|---|---|
| Filtrado web | Reglas genéricas (redes sociales, streaming, ocio); sin listas blancas estrictas para terminales asistenciales | Equipo de Infraestructura |
| Análisis de logs | Logs almacenados solo en memoria volátil local del Fortinet, sin extracción, SIEM ni análisis periódico | Equipo de Infraestructura |

### 7.3. Control de Respaldo Local (NAS) — Relacionado con R4 y R5

| Tema | Hallazgo de diseño | Confirmado por |
|---|---|---|
| Respaldo previo a la nube | El servidor PostgreSQL de Tunja ejecuta un pg_dump diario hacia un NAS local antes del envío a S3 | Equipo de Infraestructura / DBA |
| Control de acceso al NAS | NAS integrado a AD vía SMB/NFS, sin cifrado en reposo ni aislamiento lógico; expuesto si se compromete una credencial administrativa | Equipo de Infraestructura / DBA |

---

## 8. Fase 5 — Cuestionario y Evidencias de Efectividad Operativa (OET)

Tomando como base los diez controles cuyo diseño fue calificado como deficiente, el equipo auditor envió un cuestionario formal de **Pruebas de Efectividad Operativa (OET)** dirigido a los líderes de área. Las respuestas se agrupan a continuación por bloque temático.

### 8.1. Bloque de Seguridad e Infraestructura

| Código | Hallazgo clave | Respondido por |
|---|---|---|
| DAC-008 (NAS / DICOM) | Sin matriz de roles en AD para el NAS (grupo global genérico); sin cifrado en reposo, archivos DICOM en texto plano | Administrador de Infraestructura |
| DAC-009 (PostgreSQL) | pgaudit no está habilitado; los desarrolladores usan ocasionalmente credenciales de superusuario además de los 2 DBA autorizados | DBA |
| DAC-013 (Backups) | Nunca se ha realizado un simulacro de restauración (Test Restore); el control es empírico, se asume éxito por el código de finalización del script | Administrador de Infraestructura |
| DAC-018/019 (Fortinet y VLANs) | Sin tickets de cambio (RFC) para reglas del firewall; prueba de conectividad reveló que la VLAN de visitantes sí alcanza los segmentos médico y administrativo | Administrador de Infraestructura |

### 8.2. Bloque de Ingeniería

| Código | Hallazgo clave | Respondido por |
|---|---|---|
| DAC-025 (Ambientes) | Los 6 desarrolladores tienen acceso directo de escritura en producción; despliegues manuales por SFTP, sin CI/CD | Líder de Desarrollo HCE |
| DAC-029 (Repositorio Git) | La rama main no tiene Branch Protection; se permite push directo sin Pull Request ni revisión por pares | Líder de Desarrollo HCE |

### 8.3. Bloque Legal y Gobierno

| Código | Hallazgo clave | Respondido por |
|---|---|---|
| DAC-033 (Ley 1581) | Las bases de datos de pacientes (HCE y AWS) no están inscritas ni actualizadas ante el RNBD de la SIC | Área Jurídica y Cumplimiento |
| DAC-036/037 (Contratos y Privacidad) | Contratos con AWS y Microsoft 365 sin cláusula de derecho a auditoría; Aviso de Privacidad de 2015 no cubre tratamiento digital ni el Portal de Pacientes | Área Jurídica y Cumplimiento |

---

## 9. Estado al Cierre de este Registro y Próximos Pasos

Al cierre de la correspondencia revisada, la Matriz de Riesgos (Entregable 2) y las entrevistas de la Evaluación DAC (Entregable 3) se encuentran completas, así como el levantamiento de evidencias para las Pruebas de Efectividad Operativa sobre los diez controles priorizados. Queda pendiente la consolidación formal de la **Matriz de Hallazgos (Entregable 6)** y la proyección del Plan de Acción e Inversión Tecnológica que la Gerencia presentará ante la Junta Directiva.

---

## 10. Acta de Cierre y Validación

El presente registro se elabora con fines de trazabilidad interna del equipo auditor y como insumo de contexto para cualquier integrante del proyecto académico —o agente de IA— que requiera reconstruir la simulación sin releer la correspondencia completa. No sustituye los papeles de trabajo formales (Matriz de Riesgos, DAC, Plan OET) previamente elaborados, sino que documenta el proceso que dio origen a su contenido.

| Nombre | Rol | Firma / Validación |
|---|---|---|
| Alexander Niño | Coordinador | |
| Luis Alfonso Rojas Martínez | Experto en Seguridad | |
| Sergio Nicolás Ruiz Pinzón | Experto en Infraestructura | |
| María Medina | Redactora | |
