# ÍNDICE MAESTRO — Proyecto de Auditoría de Seguridad de la Información
## Clínica Salud Integral S.A.S.

**Materia:** Auditoría de Sistemas — UPTC Curso Intersemestral 2026  
**Fecha de indexación:** 2026-07-08  
**Equipo auditor:** Wilson Alexander Niño Rodriguez (Coordinador), Luis Alfonso Rojas Martínez (Experto Seguridad), Sergio Nicolás Ruiz Pinzón (Experto Infraestructura), María Fernanda Medina Mojica (Redactora)

---

## 1. Resumen Ejecutivo del Proyecto

Auditoría de seguridad de la información **simulada** (ejercicio académico) sobre la **Clínica Salud Integral S.A.S.**, una IPS privada ficticia con sede en Tunja, Boyacá y sucursal en Duitama. La clínica fue fundada en 2009, cuenta con 240 empleados y un presupuesto anual de USD 2.800.000 (USD 420.000 en TI).

**Alcance:** Área de Tecnología e Informática y procesos de seguridad de la información en ambas sedes. Se evaluaron **40 controles** distribuidos en 4 dominios (Seguridad, Operaciones, Desarrollo, Cumplimiento) bajo la metodología DAC → OET → Hallazgos.

**Resultado general:** Madurez de control **Nivel 1 (Inicial)**. 30 controles (75%) no implementados, 10 controles (25%) deficientes (operan empíricamente sin formalización). De los 10 probados en OET, el 100% resultó "No operó efectivamente". Se identificaron **5 hallazgos críticos** y **5 hallazgos altos**.

**Marco normativo base:** Ley 1581/2012 (Habeas Data), Resolución 866/2021 (HCE), ISO/IEC 27001, NIST CSF.

---

## 2. Inventario de Documentos

| # | Archivo | Tipo | Versión/Estado | Líneas extraídas |
|---|---------|------|----------------|------------------|
| 1 | `Carta de terminos.docx` | Carta de Términos de Auditoría | Final (firmada) | 100 |
| 2 | `Contexto Empresa.docx` | Informe de contexto / Perfil de la empresa | Final | 167 |
| 3 | `Matriz_Riesgos_Clinica.xlsx` | Matriz de Riesgos de Seguridad | Final (20 riesgos) | 57 |
| 4 | `Matriz Evaluacion DAC Clinica Salud Integral.xlsx` | Matriz de Evaluación DAC (Design Assessment) | Final (40 controles) | 57 |
| 5 | `Plan de Pruebas OET Clinica.docx` | Plan de Pruebas de Efectividad Operativa (OET) | Final | 293 |
| 6 | `Programas de Auditoria Clinica Salud Integral.docx` | Programas de Auditoría (procedimientos OET) | Final | 255 |
| 7 | `Papeles de Trabajo Clinica Salud Integral.docx` | Papeles de Trabajo (P/T) — Evidencia y conclusiones OET | Final | 164 |
| 8 | `Matriz_de_Hallazgos_Clinica_Salud_Integral.xlsx` | Matriz de Hallazgos de Auditoría | Final (10 hallazgos) | 29 |
| 9 | `Carpeta sin título/Plantilla_Matriz_Riesgos_Mapa_Calor_Sesion3.xlsx` | Plantilla de ejercicio de clase (Distribuidora Nacional S.A.) | Ejercicio externo — NO es parte del proyecto de la clínica | 81 |

**Archivos de imagen (no indexados como texto):**
- `Organigrama clinica salud integral.jpeg` — Organigrama de la clínica
- `mapa de calor.png` — Mapa de calor de la matriz de riesgos

**Carpetas vacías:**
- `Empresa/` — vacía
- `Presentaciones/` — vacía

---

## 3. Línea de Tiempo de Documentos (orden lógico de producción)

```
Semana 1    → Carta de Términos (firma del acuerdo, definición de alcance)
Semana 1    → Contexto Empresa (perfil, infraestructura, situación actual)
Semana 1-2  → Matriz de Riesgos (20 riesgos identificados y priorizados)
Semana 2    → Matriz Evaluación DAC (40 controles evaluados en diseño)
Semana 2-3  → Plan de Pruebas OET (definición de pruebas sobre los 10 deficientes)
Semana 2-3  → Programas de Auditoría (procedimientos detallados por control)
Semana 3-4  → Papeles de Trabajo (ejecución de las pruebas OET, evidencia)
Semana 4    → Matriz de Hallazgos (consolidación de 10 hallazgos)
```

**Documentos pendientes según cronograma (Carta de Términos) — ⚠️ DEADLINE: VIERNES 2026-07-11:**
- Semana 5: Informe Ejecutivo ❌ PENDIENTE DE PRODUCIR
- Semana 5: Plan de Acción ❌ PENDIENTE DE PRODUCIR
- Fin Semana 5: Acta de Reunión de Cierre ❌ PENDIENTE DE PRODUCIR

---

## 4. Glosario Canónico

> **⚠️ FUENTE DE VERDAD:** Cualquier dato, cifra, nombre o definición citada en este glosario es la versión canónica. Nunca contradecir sin autorización expresa del estudiante.

### 4.1. Entidad auditada

| Término | Definición | Fuente(s) |
|---------|-----------|-----------|
| **Clínica Salud Integral S.A.S.** | IPS privada, sede Tunja (Boyacá), sucursal Duitama. Fundada 2009, 17 años de operación (a 2026). ⚠️ *Contexto Empresa dice "15 años (a 2024)" — error confirmado, debe corregirse a 17.* | Contexto Empresa, Carta de Términos |
| **Empleados** | 240 total: 110 área médica, 60 enfermería, 35 admin/finanzas, 18 TI, 10 RRHH, 7 jurídica | Contexto Empresa (Tabla 4) |
| **Presupuesto anual total** | USD 2.800.000 | Carta de Términos, Contexto Empresa |
| **Presupuesto TI anual** | USD 420.000 (≈15% del total) | Carta de Términos, Contexto Empresa |
| **Gerente General** | Dra. Marcela Uribe Santos | Carta de Términos |
| **Director de TI** | Ing. Felipe Ávila | Carta de Términos |

### 4.2. Equipo auditor

| Rol | Nombre | Fuente |
|-----|--------|--------|
| Coordinador | Wilson Alexander Niño Rodriguez | Carta de Términos (Tabla 2) |
| Experto en Seguridad | Luis Alfonso Rojas Martínez | Carta de Términos (Tabla 2) |
| Experto en Infraestructura | Sergio Nicolás Ruiz Pinzón | Carta de Términos (Tabla 2) |
| Redactora | María Fernanda Medina Mojica | Carta de Términos (Tabla 2) |

### 4.3. Infraestructura tecnológica

| Componente | Detalle | Tipo | Fuente |
|-----------|---------|------|--------|
| **HCE** | Historia Clínica Electrónica — desarrollo propio, equipo de 6 devs | On-premise | Contexto Empresa |
| **PostgreSQL** | BD principal del HCE y datos de pacientes. 2 DBA autorizados | On-premise | Contexto Empresa, PT-009 |
| **Active Directory (AD)** | Gestión de usuarios y accesos internos | On-premise | Contexto Empresa |
| **NAS DICOM** | Almacenamiento de imágenes diagnósticas en formato DICOM | On-premise | Contexto Empresa |
| **VLAN** | Red segmentada en 3 segmentos: médicos, administrativos, visitantes | On-premise | Contexto Empresa |
| **Firewall Fortinet** | Seguridad perimetral | On-premise | Contexto Empresa |
| **AWS S3/RDS** | Backup del HCE con réplica | Nube | Contexto Empresa |
| **Portal de Pacientes** | Plataforma web para citas y resultados | Nube (AWS) | Contexto Empresa |
| **Microsoft 365** | Correo corporativo | Nube | Contexto Empresa |
| **VPN site-to-site** | Conectividad Tunja ↔ Duitama | Híbrido | Contexto Empresa |

### 4.4. Marco normativo y referencias

| Norma / Marco | Alcance en el proyecto | Fuente(s) |
|---------------|----------------------|-----------|
| **Ley 1581 de 2012** | Habeas Data — protección de datos personales sensibles | Carta de Términos, Contexto Empresa, Matriz Riesgos |
| **Resolución 866 de 2021 (MinSalud)** | Regulación de HCE en Colombia | Carta de Términos, Contexto Empresa |
| **ISO/IEC 27001** | Marco de referencia SGSI — evaluación de madurez | Carta de Términos, Matriz Riesgos |
| **NIST CSF** | Guía para gestión de accesos, seguridad desarrollo, seguridad cloud | Carta de Términos |
| **ISO 27034** | Seguridad en aplicaciones (referenciada en riesgos R-05, R-18) | Matriz Riesgos |
| **ISO 22301** | Continuidad de negocio (referenciada en R-07) | Matriz Riesgos |
| **ISO 27035** | Gestión de incidentes (referenciada en R-16) | Matriz Riesgos |
| **OWASP Top 10** | Vulnerabilidades de aplicaciones web | Matriz Riesgos |
| **CIS Controls v8** | Controles de ciberseguridad (citados en R-04, R-08, R-09, etc.) | Matriz Riesgos |
| **CONPES 3995/2020** | Política Nacional de Confianza y Seguridad Digital | Matriz Riesgos (R-15, R-20) |
| **Circular SIC 042/2012** | Notificación de incidentes a SIC | Matriz Riesgos (R-16) |
| **NIST SP 800-40** | Gestión de parcheo (referenciada en R-06) | Matriz Riesgos |
| **OWASP SAMM** | Modelo de madurez de seguridad en software (R-18) | Matriz Riesgos |

### 4.5. Siglas recurrentes

| Sigla | Significado |
|-------|-------------|
| IPS | Institución Prestadora de Servicios de Salud |
| HCE | Historia Clínica Electrónica |
| SGSI | Sistema de Gestión de Seguridad de la Información |
| DAC | Design Assessment of Controls (Evaluación de Diseño de Controles) |
| OET | Operating Effectiveness Testing (Pruebas de Efectividad Operativa) |
| MFA | Autenticación Multifactor |
| IAM | Identity and Access Management |
| DBA | Administrador de Base de Datos |
| NAS | Network Attached Storage |
| DICOM | Digital Imaging and Communications in Medicine |
| VLAN | Virtual Local Area Network |
| DRP | Plan de Recuperación ante Desastres |
| BCP | Plan de Continuidad de Negocio |
| RTO | Recovery Time Objective |
| RPO | Recovery Point Objective |
| RFC | Request for Change (Solicitud de Cambio) |
| DPA | Data Processing Agreement (Addendum de Procesamiento de Datos) |
| RNBD | Registro Nacional de Bases de Datos (SIC) |
| SIC | Superintendencia de Industria y Comercio |
| PBC | Prepared by Client (Evidencia solicitada al cliente) |
| P/T | Papel de Trabajo |
| SAST | Static Application Security Testing |
| DAST | Dynamic Application Security Testing |
| SCA | Software Composition Analysis |
| CI/CD | Continuous Integration / Continuous Deployment |
| PIR | Post-Implementation Review |
| CISO/RSI | Chief Information Security Officer / Responsable de Seguridad de la Información |
| RBAC | Role-Based Access Control |
| WAF | Web Application Firewall |
| DLP | Data Loss Prevention |

---

## 5. Matriz de Riesgos Consolidada (20 riesgos)

**Fórmula:** Nivel de Riesgo = Probabilidad (1-5) × Impacto (1-5)  
**Escala:** Bajo (1-4) | Medio (5-9) | Alto (10-16) | Crítico (17-25)

| ID | Descripción corta | Prob | Imp | Nivel | Clasif. | Riesgo Residual | Docs que lo tratan |
|----|-------------------|------|-----|-------|---------|-----------------|-------------------|
| **R-01** | Acceso no autorizado HCE (sin MFA) | 5 | 5 | **25** | Crítico | 10 (Alto) | Matriz Riesgos, DAC-001 |
| **R-02** | Credenciales compartidas Duitama | 4 | 4 | **16** | Alto | 8 (Medio) | Matriz Riesgos, DAC-002 |
| **R-03** | Backups S3 sin cifrado verificado | 3 | 5 | **15** | Alto | 5 (Medio) | Matriz Riesgos, DAC-003 |
| **R-04** | Permisos excesivos IAM AWS | 3 | 4 | **12** | Alto | 4 (Bajo) | Matriz Riesgos, DAC-004 |
| **R-05** | Vulnerabilidades OWASP en HCE | 4 | 5 | **20** | Crítico | 10 (Alto) | Matriz Riesgos, DAC-021/022 |
| **R-06** | Infraestructura sin parchear | 4 | 4 | **16** | Alto | 8 (Medio) | Matriz Riesgos, DAC-016/017 |
| **R-07** | Sin DRP/BCP documentado | 3 | 5 | **15** | Alto | 5 (Medio) | Matriz Riesgos, DAC-011/012 |
| **R-08** | Firewall sin revisión formal | 3 | 4 | **12** | Alto | 4 (Bajo) | Matriz Riesgos, DAC-018, PT-018, Hallazgo #4 |
| **R-09** | Movimiento lateral por VLAN | 3 | 4 | **12** | Alto | 4 (Bajo) | Matriz Riesgos, DAC-019, PT-019, Hallazgo #5 |
| **R-10** | Cuentas huérfanas en AD | 3 | 4 | **12** | Alto | 4 (Bajo) | Matriz Riesgos, DAC-005 |
| **R-11** | Portal web expuesto sin protección | 4 | 4 | **16** | Alto | 8 (Medio) | Matriz Riesgos, DAC-006 |
| **R-12** | Phishing/fuga M365 | 4 | 4 | **16** | Alto | 8 (Medio) | Matriz Riesgos, DAC-007/010 |
| **R-13** | Acceso no autorizado NAS DICOM | 3 | 4 | **12** | Alto | 4 (Bajo) | Matriz Riesgos, DAC-008, PT-008, Hallazgo #1 |
| **R-14** | Fallo VPN Tunja-Duitama | 2 | 4 | **8** | Medio | 4 (Bajo) | Matriz Riesgos, DAC-014/015 |
| **R-15** | Incumplimiento SGSI ante SIC/MinSalud | 4 | 5 | **20** | Crítico | 10 (Alto) | Matriz Riesgos, DAC-031 |
| **R-16** | Sin procedimiento de respuesta a incidentes | 3 | 5 | **15** | Alto | 5 (Medio) | Matriz Riesgos, DAC-034 |
| **R-17** | Acceso directo no autorizado PostgreSQL | 3 | 5 | **15** | Alto | 5 (Medio) | Matriz Riesgos, DAC-009, PT-009, Hallazgo #2 |
| **R-18** | SDLC sin pruebas de seguridad | 4 | 4 | **16** | Alto | 8 (Medio) | Matriz Riesgos, DAC-023/025 |
| **R-19** | Acceso físico no autorizado servidores | 2 | 5 | **10** | Alto | 5 (Medio) | Matriz Riesgos, DAC-020 |
| **R-20** | Personal médico sin concientización | 4 | 3 | **12** | Alto | 6 (Medio) | Matriz Riesgos, DAC-010 |

**Distribución:** 3 Críticos (R-01, R-05, R-15), 16 Altos, 1 Medio (R-14). Ninguno Bajo.

---

## 6. Mapa de Controles (40 controles DAC)

### 6.1. Resumen de Diseño DAC

| Conclusión DAC | # Controles | % |
|---------------|-------------|---|
| Diseño ADECUADO | 0 | 0% |
| Diseño CON DEBILIDAD | 0 | 0% |
| Diseño DEFICIENTE | 10 | 25% |
| Diseño NO IMPLEMENTADO | 30 | 75% |

### 6.2. Los 10 controles DEFICIENTES (probados en OET)

| ID DAC | Control | Dominio | Resultado OET | Hallazgo # | Nivel Riesgo Hallazgo | PT |
|--------|---------|---------|---------------|------------|----------------------|-----|
| DAC-008 | Cifrado NAS y control de acceso por rol (DICOM) | Seguridad | No operó efectivamente | #1 | **Alto** | PT-008 |
| DAC-009 | Restricción acceso PostgreSQL + pgaudit | Seguridad | No operó efectivamente | #2 | **Crítico** | PT-009 |
| DAC-013 | Política respaldo diario/semanal | Operaciones | No operó efectivamente | #3 | **Alto** | PT-013 |
| DAC-018 | Revisión/hardening reglas Firewall Fortinet | Operaciones | No operó efectivamente | #4 | **Alto** | PT-018 |
| DAC-019 | Auditoría enrutamiento inter-VLAN | Operaciones | No operó efectivamente | #5 | **Crítico** | PT-019 |
| DAC-025 | Separación ambientes Dev/QA/Prod | Desarrollo | No operó efectivamente | #6 | **Crítico** | PT-025 |
| DAC-029 | Repositorio Git con rama protegida | Desarrollo | No operó efectivamente | #7 | **Alto** | PT-029 |
| DAC-033 | Registro Tratamiento Datos Personales (Ley 1581) | Cumplimiento | No operó efectivamente | #8 | **Crítico** | PT-033 |
| DAC-036 | Cláusulas seguridad contratos AWS/M365 | Cumplimiento | No operó efectivamente | #9 | **Alto** | PT-036 |
| DAC-037 | Aviso Privacidad actualizado | Cumplimiento | No operó efectivamente | #10 | **Crítico** | PT-037 |

### 6.3. Los 30 controles NO IMPLEMENTADOS (excluidos de OET)

DAC-001, DAC-002, DAC-003, DAC-004, DAC-005, DAC-006, DAC-007, DAC-010, DAC-011, DAC-012, DAC-014, DAC-015, DAC-016, DAC-017, DAC-020, DAC-021, DAC-022, DAC-023, DAC-024, DAC-026, DAC-027, DAC-028, DAC-030, DAC-031, DAC-032, DAC-034, DAC-035, DAC-038, DAC-039, DAC-040

---

## 7. Matriz de Hallazgos Consolidada (10 hallazgos)

| # | Dominio | Control | Nivel | Plazo sugerido | Estado |
|---|---------|---------|-------|----------------|--------|
| 1 | Seguridad | DAC-008 — NAS sin cifrado ni RBAC | **Alto** | 30-60 días | Documentado |
| 2 | Seguridad | DAC-009 — Sin pgaudit + devs con superusuario | **Crítico** | Inmediato (0-30 días) | Documentado |
| 3 | Operaciones | DAC-013 — Sin pruebas de restauración | **Alto** | 60-90 días | Documentado |
| 4 | Operaciones | DAC-018 — Cambios firewall sin RFC | **Alto** | 30-60 días | Documentado |
| 5 | Operaciones | DAC-019 — **Vulnerabilidad activa: enrutamiento inter-VLAN abierto** | **Crítico** | Inmediato (0-15 días) | Documentado |
| 6 | Desarrollo | DAC-025 — Devs con acceso directo a Producción, sin CI/CD | **Crítico** | 60-90 días | Documentado |
| 7 | Desarrollo | DAC-029 — Sin branch protection en Git | **Alto** | 30 días | Documentado |
| 8 | Cumplimiento | DAC-033 — BD no inscritas ante RNBD/SIC | **Crítico** | Inmediato (0-30 días) | Documentado |
| 9 | Cumplimiento | DAC-036 — Contratos AWS/M365 sin DPA | **Alto** | 60-90 días | Documentado |
| 10 | Cumplimiento | DAC-037 — Aviso de Privacidad de 2015 desactualizado | **Crítico** | 30-60 días | Documentado |

**Distribución hallazgos:** 5 Críticos (50%), 5 Altos (50%). Ninguno Medio o Bajo.

---

## 8. Convenciones de Formato Detectadas

| Aspecto | Convención observada |
|---------|---------------------|
| **Encabezado de documentos** | `CLÍNICA SALUD INTEGRAL S.A.S.` + `Auditoría de Seguridad de la Información` + nombre del documento |
| **Portada** | Título, "Informe de Auditoría Interna", Fecha: Julio 2026, "Preparado para: Junta Directiva", lista de equipo auditor |
| **Secciones** | Numeración arábiga: `1. Introducción`, `2. ...` |
| **Tablas de detalle** | Formato Campo/Detalle (2 columnas) para OET y Programas |
| **Tablas de papeles de trabajo** | Formato de ficha: Control/Programa, Preparado por, Fuente de la evidencia, Procedimiento, Evidencia, Análisis, Conclusión, Referencia a hallazgo, Nivel de riesgo |
| **Referencia cruzada** | PT-XXX → PA-XXX → DAC-XXX → Riesgo #XX → Hallazgo #XX |
| **Conclusiones OET** | Siempre: "No operó efectivamente." + justificación |
| **Negrita / Énfasis** | Usado en nombres de controles, conclusiones clave |
| **Niveles de riesgo (hallazgos)** | Bajo / Medio / Alto / Crítico |
| **Niveles de riesgo (matriz)** | Bajo (1-4) / Medio (5-9) / Alto (10-16) / Crítico (17-25) |
| **Plazos de remediación** | Inmediato (0-15/0-30 días), Corto (30-60 días), Mediano (60-90 días) |
| **Identificadores** | Riesgos: R-XX, Controles: DAC-XXX, Programas: PA-XXX, Papeles: PT-XXX, Hallazgos: #N |
| **Fecha del proyecto** | Julio 2026 |
| **Idioma** | Español formal, tercera persona, tono técnico-profesional |

---

## 9. Vacíos y Pendientes Detectados

### 9.1. Documentos faltantes (citados pero no existentes en la carpeta)

| Documento citado | Dónde se cita | Observación |
|-----------------|---------------|-------------|
| **Informe Ejecutivo** | Carta de Términos (Hito #7, Semana 5) | ❌ No existe. Debe incluir "diagnóstico general y traducción del impacto técnico a nivel financiero y reputacional para la junta" |
| **Plan de Acción** | Carta de Términos (Hito #8, Semana 5) | ❌ No existe. Debería incluir contramedidas inmediatas (habilitar pgaudit, configurar Branch Protection, aislar VLAN visitantes) |
| **Acta de Reunión de Cierre** | Carta de Términos (Hito #9, Fin Semana 5) | ❌ No existe. Presentación final, firmas de aceptación y fechas de seguimiento |

### 9.2. Carpetas vacías

- `Empresa/` — vacía (¿debería contener documentos del cliente?)
- `Presentaciones/` — vacía (¿debería contener slides de sustentación?)

### 9.3. Archivo no relacionado con el proyecto (CONFIRMADO por el estudiante)

- `Carpeta sin título/Plantilla_Matriz_Riesgos_Mapa_Calor_Sesion3.xlsx` — Ejercicio de clase sobre **"Distribuidora Nacional S.A."**. **Confirmado: ajeno al proyecto de la clínica.** No considerar para ningún análisis.

### 9.4. Datos inconsistentes confirmados

| Observación | Detalle | Estado |
|-------------|---------|--------|
| **Años de operación** | Contexto Empresa Tabla 1 dice "15 años (a 2024)" pero el proyecto es de Julio 2026 y la clínica se fundó en 2009 → deberían ser **17 años**. | ❌ **ERROR CONFIRMADO** — Corregir en Contexto Empresa a "17 años (a 2026)" |
| **Nota DAC vs. OET** | La Matriz DAC dice "NO se recomienda ejecutar OET hasta que los diseños deficientes se documenten", pero sí se ejecutaron OET sobre los 10 deficientes. | ✅ **DECISIÓN CONSCIENTE** del equipo: se consideró necesario avanzar con las OET sobre los controles deficientes (que operan empíricamente) en lugar de ignorarlos. Justificación: un control que opera empíricamente sí tiene ejecución observable que puede probarse, aunque su diseño no esté formalizado. Preparar argumento sólido para sustentación. |
| **URL Netlify** | `https://spectacular-crumble-a51728.netlify.app/` en Contexto Empresa. | ✅ **ACLARADO** — Es una app desplegada que muestra el mapa de calor 3D de la matriz de riesgos del proyecto. No es el portal de pacientes simulado. |
| **Tabla de alcance vacía** | En la Carta de Términos, la sección 5 (Alcance) remite a una tabla, pero el texto entre las secciones 5 y 6 solo tiene líneas vacías antes de la tabla; la tabla existe al final del documento como Tabla 1. | ⚠️ Verificar formato en Word original |
| **Tablas de Equipo Auditor y Cronograma** | En Carta de Términos, las secciones 7 y 9 remiten a tablas que aparecen consolidadas al final (Tablas 2 y 3 respectivamente). | ⚠️ Verificar formato en Word original |

---

## 10. Mapa de Referencias Cruzadas

```
Riesgo R-XX  ←→  Control DAC-XXX  ←→  Programa PA-XXX  ←→  Papel PT-XXX  ←→  Hallazgo #N
```

| Riesgo | Control DAC | Programa PA | Papel PT | Hallazgo # |
|--------|------------|------------|---------|-----------|
| R-13 | DAC-008 | PA-008 | PT-008 | #1 |
| R-17 | DAC-009 | PA-009 | PT-009 | #2 |
| R-07 (parcial) | DAC-013 | PA-013 | PT-013 | #3 |
| R-08 | DAC-018 | PA-018 | PT-018 | #4 |
| R-09 | DAC-019 | PA-019 | PT-019 | #5 |
| R-18 (parcial) | DAC-025 | PA-025 | PT-025 | #6 |
| R-05 (parcial) | DAC-029 | PA-029 | PT-029 | #7 |
| R-15 (parcial) | DAC-033 | PA-033 | PT-033 | #8 |
| R-15 (parcial) | DAC-036 | PA-036 | PT-036 | #9 |
| R-15 (parcial) | DAC-037 | PA-037 | PT-037 | #10 |

---

*Última actualización: 2026-07-08 20:56 COT — Post-revisión con el estudiante*
