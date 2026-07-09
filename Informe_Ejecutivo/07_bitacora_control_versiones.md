# Bitacora de Control de Versiones - Informe Ejecutivo

## 1. Proposito

Este archivo registra la trazabilidad del proceso de construccion del Informe Ejecutivo. Su funcion es permitir que cualquier integrante del equipo auditor pueda conocer que se modifico, por que se modifico, que fuente lo respalda y cual es el estado actual del entregable.

## 2. Reglas de versionamiento

- Version 0.x: borradores de trabajo.
- Version 1.0: version final lista para entrega academica.
- Todo cambio relevante debe registrarse en esta bitacora.
- Cada entrada debe indicar archivo afectado, descripcion del cambio, razon y fuente de respaldo.
- Ningun cambio debe cerrar como aprobado si contradice `INDICE_MAESTRO.md`.

## 3. Registro de cambios

| Version | Fecha | Archivo(s) afectado(s) | Cambio realizado | Razon | Fuente / respaldo | Estado |
|---|---|---|---|---|---|---|
| 0.1 | Julio 2026 | Estructura completa `Informe_Ejecutivo/` | Creacion de archivos intermedios para construir el Informe Ejecutivo. | Evitar dispersion, mejorar trazabilidad y facilitar continuidad si cambia el equipo de trabajo. | Orientacion del supervisor e `INDICE_MAESTRO.md` | Registrado |
| 0.1 | Julio 2026 | `01_resumen_ejecutivo_borrador.md` | Redaccion inicial del resumen ejecutivo. | Cumplir la regla de oro del supervisor: escribir primero el resumen ejecutivo. | `INDICE_MAESTRO.md`, secciones 1, 5, 6, 7 y 10 | Registrado |
| 0.1 | Julio 2026 | `06_control_de_consistencia.md` | Creacion de matriz de validacion contra datos canonicos. | Prevenir contradicciones, cifras inventadas y perdida de enfoque. | `INDICE_MAESTRO.md` | Registrado |
| 0.1 | Julio 2026 | `08_backlog_controlado.md` | Creacion de backlog controlado de tareas del Informe Ejecutivo. | Asegurar seguimiento, continuidad del equipo y control del trabajo pendiente. | Buenas practicas de trazabilidad; orientacion del estudiante | Registrado |
| 0.1 | Julio 2026 | `00_fuente_verdad_y_reglas.md` | Clasificacion de `Acta_Trabajo_Campo_Clinica_Salud_Integral.md` como memoria contextual no citable. | Permitir entendimiento del proceso sin usar el archivo como fuente formal de entregables. | Instruccion del estudiante | Registrado |
| 0.2 | Julio 2026 | `01_resumen_ejecutivo_borrador.md` | Refinamiento del resumen ejecutivo para Junta Directiva. | Hacer el texto mas directivo, menos tecnico y centrado en decision, impacto y priorizacion. | `INDICE_MAESTRO.md`; backlog BK-001 y BK-002 | Registrado |
| 0.2 | Julio 2026 | `06_control_de_consistencia.md` | Actualizacion de validaciones del resumen V0.2. | Confirmar que el resumen conserva fechas, cifras, metodologia, hallazgos y referencias canonicas. | `INDICE_MAESTRO.md` | Registrado |
| 0.2 | Julio 2026 | `08_backlog_controlado.md` | Actualizacion del estado de BK-001 y BK-002. | Reflejar avance del resumen ejecutivo. | `01_resumen_ejecutivo_borrador.md` V0.2 | Registrado |
| 0.3 | Julio 2026 | `09_carta_presentacion.md` | Creacion de carta de presentacion del Informe Ejecutivo. | Cumplir la estructura recomendada por el supervisor: remitente, destinatario, fecha de emision y alcance general. | `INDICE_MAESTRO.md`; backlog BK-003 | Registrado |
| 0.3 | Julio 2026 | `10_indice_informe.md` | Creacion del indice propuesto del Informe Ejecutivo. | Establecer una estructura navegable y alineada con el orden solicitado. | Orientacion del supervisor; `INDICE_MAESTRO.md`; backlog BK-004 | Registrado |
| 0.3 | Julio 2026 | `06_control_de_consistencia.md`, `08_backlog_controlado.md` | Actualizacion de controles y estado de tareas BK-003 y BK-004. | Dejar trazabilidad del avance y validar la estructura formal. | `09_carta_presentacion.md`, `10_indice_informe.md` | Registrado |
| 0.4 | Julio 2026 | `02_alcance_y_metodologia.md` | Refinamiento de alcance, metodologia, evidencia documental y criterio de lectura ejecutiva. | Explicar con mayor precision que se audito, como se audito y por que se aplicaron OET a controles deficientes. | `INDICE_MAESTRO.md`; backlog BK-005 | Registrado |
| 0.4 | Julio 2026 | `06_control_de_consistencia.md`, `08_backlog_controlado.md` | Actualizacion de control de consistencia y estado de BK-005. | Registrar validacion del alcance y metodologia contra la fuente de verdad. | `02_alcance_y_metodologia.md` V0.2 | Registrado |
| 0.5 | Julio 2026 | `03_hallazgos_por_dominio.md` | Redaccion de 10 hallazgos detallados (5 puntos: Trazabilidad, Descripcion, Causa Raiz, Recomendacion, Impacto) por dominio. | Cumplir estructura ITAF/ISACA solicitada por el usuario, traduciendo deficiencias tecnicas a impacto ejecutivo. | `INDICE_MAESTRO.md` y `Acta_Trabajo_Campo_Clinica_Salud_Integral.md` | Registrado |

## 4. Estado actual del informe

- Estado global: Borrador V0.5 en construccion.
- Ultimo hito completado: desarrollar hallazgos detallados por dominio con evidencia documentada (BK-006).
- Siguiente hito: completar recomendaciones priorizadas (BK-007).
- Riesgo principal de calidad: que las secciones tecnicas posteriores sobrecarguen el documento principal.
- Control aplicado: mantener el cuerpo principal orientado a decision ejecutiva y mover detalle tecnico profundo a anexos.
