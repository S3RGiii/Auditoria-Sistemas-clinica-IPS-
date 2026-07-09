# Backlog Controlado - Informe Ejecutivo

## 1. Proposito

Este archivo registra el trabajo pendiente, en curso y completado para construir el Informe Ejecutivo. Su funcion es asegurar continuidad operativa, trazabilidad y control de avance si el equipo cambia o si otra persona debe retomar el documento.

El backlog no reemplaza la bitacora de versiones. La diferencia es:

- La bitacora registra cambios ya realizados.
- El backlog registra tareas planificadas, estado, criterio de cierre y dependencia.

## 2. Estados permitidos

- Pendiente: tarea identificada, no iniciada.
- En proceso: tarea activa.
- Completado: tarea ejecutada.
- Validado: tarea revisada contra `INDICE_MAESTRO.md` y lista para integrarse al informe final.
- Bloqueado: tarea detenida por falta de informacion o decision.

## 3. Backlog de construccion del informe

| ID | Tarea | Estado | Criterio de cierre | Dependencia / fuente | Responsable sugerido |
|---|---|---|---|---|---|
| BK-001 | Pulir el Resumen Ejecutivo de V0.1 a V0.2. | Validado | Resumen de 1 a 2 paginas, enfocado en decision, riesgo, impacto y priorizacion para Junta Directiva. | `INDICE_MAESTRO.md`, orientacion del supervisor | Redactora / equipo auditor |
| BK-002 | Ajustar el resumen para reducir lenguaje excesivamente tecnico. | Validado | Texto comprensible para Junta Directiva sin perder rigor tecnico. | `01_resumen_ejecutivo_borrador.md` V0.2 | Redactora |
| BK-003 | Incorporar carta de presentacion. | Validado | Carta con remitente, destinatario, fecha de emision y alcance general. | `09_carta_presentacion.md` V0.1; estructura recomendada por supervisor | Coordinador / redactora |
| BK-004 | Crear indice navegable del informe final. | Validado | Indice alineado con las secciones finales del documento. | `10_indice_informe.md` V0.1; estructura recomendada por supervisor | Redactora |
| BK-005 | Completar alcance y metodologia. | Validado | Explicar que se audito, como se audito y que estandares se aplicaron. | `02_alcance_y_metodologia.md` V0.2, `INDICE_MAESTRO.md` | Equipo auditor |
| BK-006 | Desarrollar hallazgos detallados por dominio. | Pendiente | Cada hallazgo debe incluir dominio, control, riesgo, evidencia PT y conclusion. | `03_hallazgos_por_dominio.md`, matriz de hallazgos indexada | Equipo auditor |
| BK-007 | Completar recomendaciones priorizadas. | Pendiente | Recomendaciones accionables, ordenadas por urgencia e impacto, con plazo compromiso. | `04_recomendaciones_priorizadas.md` | Equipo auditor |
| BK-008 | Definir anexos del informe final. | Pendiente | Anexos seleccionados sin sobrecargar el cuerpo principal. | `05_anexos_y_referencias.md` | Redactora |
| BK-009 | Validar consistencia integral del informe. | Pendiente | Sin contradicciones contra `INDICE_MAESTRO.md`; referencias cruzadas completas. | `06_control_de_consistencia.md` | Coordinador |
| BK-010 | Ensamblar version final en formato Word. | Pendiente | Documento `.docx` final con estructura formal, tablas y formato profesional. | Todos los insumos validados | Redactora |
| BK-011 | Registrar cada cambio relevante en la bitacora. | En proceso | Toda modificacion sustantiva debe quedar documentada en `07_bitacora_control_versiones.md`. | Buenas practicas de trazabilidad | Todo el equipo |
| BK-012 | Mantener `Acta_Trabajo_Campo_Clinica_Salud_Integral.md` como memoria contextual no citable. | Validado | Archivo leido y clasificado como contexto de fondo, no fuente formal del informe. | Instruccion del estudiante | Asistente / equipo auditor |

## 4. Reglas de uso del backlog

- No cerrar una tarea como Validado si no fue contrastada contra `INDICE_MAESTRO.md`.
- No incorporar datos del archivo de trabajo de campo como fuente formal del informe.
- Cada avance sustantivo debe reflejarse tambien en la bitacora de control de versiones.
- Las tareas pueden dividirse si el alcance crece, pero no deben eliminarse sin registrar la razon en la bitacora.
