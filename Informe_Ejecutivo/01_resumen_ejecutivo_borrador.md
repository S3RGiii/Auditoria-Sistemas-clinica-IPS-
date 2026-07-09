# Resumen Ejecutivo - Borrador V0.2

## Estado del documento

- Version: 0.2
- Estado: Borrador ejecutivo refinado
- Fecha de trabajo: julio de 2026
- Fuente principal: `INDICE_MAESTRO.md`
- Uso previsto: nucleo argumental del Informe Ejecutivo final

## Resumen ejecutivo

La auditoria de seguridad de la informacion realizada a la Clinica Salud Integral S.A.S. evidencia una condicion de exposicion institucional que requiere decision prioritaria por parte de la Junta Directiva. La organizacion, IPS privada ficticia con sede principal en Tunja y sucursal en Duitama, fue evaluada en julio de 2026 sobre los controles que protegen la Historia Clinica Electronica, la infraestructura tecnologica, los servicios en nube, los procesos de desarrollo, la continuidad operativa y el cumplimiento normativo asociado al tratamiento de datos personales sensibles en salud.

La clinica fue fundada en 2009 y cuenta con 17 anos de operacion, 240 empleados, un presupuesto anual de USD 2.800.000 y una asignacion anual de USD 420.000 para tecnologia. En ese contexto, el resultado de la auditoria no corresponde a debilidades aisladas, sino a una condicion estructural de madurez baja en seguridad de la informacion. El diagnostico general ubica a la entidad en Nivel 1, Inicial, con controles mayoritariamente no implementados, controles empiricos sin efectividad demostrada y brechas relevantes frente a la Ley 1581 de 2012, la Resolucion 866 de 2021, ISO/IEC 27001 y NIST CSF.

La evaluacion DAC comprendio 40 controles distribuidos en los dominios de Seguridad, Operaciones, Desarrollo y Cumplimiento. Ningun control fue calificado como adecuado. Treinta controles, equivalentes al 75%, fueron clasificados como no implementados, y diez controles, equivalentes al 25%, fueron clasificados como deficientes. Sobre estos diez controles deficientes se ejecutaron pruebas OET porque existia operacion empirica observable. El resultado fue concluyente: el 100% de los controles probados no opero efectivamente.

Como consecuencia, se consolidaron diez hallazgos de auditoria: cinco criticos y cinco altos. Los hallazgos criticos se concentran en exposiciones que pueden afectar directamente la confidencialidad, integridad y disponibilidad de la informacion clinica: acceso directo no controlado a PostgreSQL y ausencia de pgaudit (R-17, DAC-009, PA-009, PT-009, Hallazgo #2), enrutamiento inter-VLAN abierto con posibilidad de movimiento lateral (R-09, DAC-019, PA-019, PT-019, Hallazgo #5), falta de separacion efectiva entre ambientes Dev/QA/Prod (R-18 parcial, DAC-025, PA-025, PT-025, Hallazgo #6), bases de datos no inscritas ante RNBD/SIC (R-15 parcial, DAC-033, PA-033, PT-033, Hallazgo #8) y aviso de privacidad desactualizado desde 2015 (R-15 parcial, DAC-037, PA-037, PT-037, Hallazgo #10).

Los hallazgos altos refuerzan el mismo patron de riesgo: debilidades en cifrado y control de acceso sobre NAS DICOM (R-13, DAC-008, PA-008, PT-008, Hallazgo #1), ausencia de pruebas formales de restauracion de respaldos (R-07 parcial, DAC-013, PA-013, PT-013, Hallazgo #3), cambios de firewall Fortinet sin RFC ni revision formal (R-08, DAC-018, PA-018, PT-018, Hallazgo #4), repositorio Git sin branch protection (R-05 parcial, DAC-029, PA-029, PT-029, Hallazgo #7) y contratos AWS/Microsoft 365 sin clausulas DPA documentadas (R-15 parcial, DAC-036, PA-036, PT-036, Hallazgo #9).

Desde la perspectiva de gobierno, la situacion representa un riesgo agregado para la operacion asistencial, la confianza de pacientes, la continuidad de los servicios digitales, la trazabilidad de cambios en sistemas clinicos y el cumplimiento de obligaciones legales sobre datos personales sensibles. La principal preocupacion ejecutiva no es solamente tecnica: es la posibilidad de que una falla de control derive en interrupcion operativa, exposicion de informacion clinica, perdida de evidencia sobre responsabilidades, requerimientos regulatorios o deterioro reputacional.

El impacto financiero potencial debe analizarse como una combinacion de costos de respuesta ante incidentes, recuperacion de servicios, atencion de requerimientos legales, remediacion urgente de infraestructura y reasignacion no planificada del presupuesto de TI. Dado que la organizacion cuenta con USD 420.000 anuales para tecnologia, la Junta Directiva debe evitar que los recursos se consuman de forma reactiva y fragmentada. La decision recomendada es aprobar un plan de accion priorizado, con responsables, fechas compromiso y seguimiento directivo.

El equipo auditor recomienda actuar en tres horizontes. En el horizonte inmediato deben atenderse los riesgos criticos con exposicion activa: cierre del enrutamiento inter-VLAN no autorizado, restriccion de accesos privilegiados a PostgreSQL con habilitacion de pgaudit, regularizacion del RNBD/SIC y actualizacion del aviso de privacidad. En el corto plazo deben fortalecerse el cifrado y control de acceso sobre NAS DICOM, la revision formal de reglas del Firewall Fortinet y la configuracion de branch protection en Git. En el mediano plazo deben consolidarse las pruebas de restauracion, la separacion Dev/QA/Prod y la formalizacion de clausulas de seguridad y tratamiento de datos con proveedores de nube.

En conclusion, la Clinica Salud Integral S.A.S. debe pasar de una seguridad operada de forma empirica y reactiva a un modelo formal, documentado, medible y supervisado por la direccion. La Junta Directiva no deberia tratar este resultado como una lista de ajustes tecnicos, sino como una decision de gobierno institucional orientada a proteger la continuidad asistencial, la informacion clinica y el cumplimiento normativo.
