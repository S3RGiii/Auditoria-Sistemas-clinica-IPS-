# Informe Ejecutivo - Fuente de verdad y reglas de trabajo

## 1. Proposito del archivo

Este archivo define las reglas de produccion, control y consistencia del Informe Ejecutivo de Auditoria de Seguridad de la Informacion de la Clinica Salud Integral S.A.S.

Debe consultarse antes de modificar cualquier insumo del informe final.

## 2. Fuente de verdad obligatoria

La fuente de verdad del informe es:

- `INDICE_MAESTRO.md`

Ningun dato, cifra, control, riesgo, hallazgo, fecha, responsable, norma o conclusion debe incorporarse al informe si contradice el indice maestro o si no puede trazarse razonablemente hacia los documentos ya indexados.

## 2.1. Memoria contextual no citable

El archivo `Acta_Trabajo_Campo_Clinica_Salud_Integral.md`, ubicado en la raiz del proyecto, puede utilizarse unicamente como memoria de contexto para comprender la historia de la simulacion: fases, fechas, interlocutores, preguntas y respuestas de entrevistas.

Este archivo no debe usarse como fuente citable en el Informe Ejecutivo, el Plan de Accion o el Acta de Cierre. Los entregables formales siguen basandose unicamente en `INDICE_MAESTRO.md` y en los documentos formales ya indexados alli.

Si existe diferencia entre la memoria contextual y `INDICE_MAESTRO.md`, prevalece siempre `INDICE_MAESTRO.md`.

## 3. Datos base inamovibles

- Entidad auditada: Clinica Salud Integral S.A.S.
- Naturaleza del proyecto: auditoria de seguridad de la informacion simulada, con fines academicos.
- Ubicacion: Tunja, Boyaca, con sucursal en Duitama.
- Fundacion: 2009.
- Periodo del proyecto: julio de 2026.
- Anos de operacion: 17 anos.
- Empleados: 240.
- Presupuesto anual total: USD 2.800.000.
- Presupuesto anual de TI: USD 420.000.
- Controles evaluados en DAC: 40.
- Resultado DAC: 30 controles no implementados y 10 controles deficientes.
- Controles probados en OET: 10 controles deficientes.
- Resultado OET: 100% no opero efectivamente.
- Hallazgos: 10 en total, 5 criticos y 5 altos.
- Madurez general: Nivel 1, Inicial.

## 4. Marcos normativos y tecnicos permitidos

Los marcos y normas que pueden citarse en el informe son los documentados en el indice maestro:

- Ley 1581 de 2012.
- Resolucion 866 de 2021.
- ISO/IEC 27001.
- NIST CSF.
- ISO 27034.
- ISO 22301.
- ISO 27035.
- OWASP Top 10.
- CIS Controls v8.
- CONPES 3995 de 2020.
- Circular SIC 042 de 2012.
- NIST SP 800-40.
- OWASP SAMM.

## 5. Convenciones de referencia cruzada

El informe debe conservar las referencias cruzadas del proyecto:

`Riesgo R-XX -> Control DAC-XXX -> Programa PA-XXX -> Papel PT-XXX -> Hallazgo #N`

Ejemplo:

`R-17 -> DAC-009 -> PA-009 -> PT-009 -> Hallazgo #2`

## 6. Reglas de redaccion

- Tono formal.
- Tercera persona.
- Enfoque ejecutivo, claro y sustentado.
- No usar afirmaciones especulativas.
- No inventar cifras financieras, legales o operativas.
- No proponer controles ajenos a los hallazgos sin marcar claramente su relacion con un riesgo o control existente.
- Mantener coherencia con la metodologia DAC -> OET -> Hallazgos.

## 7. Regla metodologica clave para sustentacion

Aunque la matriz DAC indicaba que no se recomendaba ejecutar OET hasta documentar los disenos deficientes, el equipo auditor decidio aplicar pruebas OET sobre los 10 controles deficientes porque dichos controles tenian operacion empirica observable.

La justificacion canonica es:

Un control con diseno deficiente no necesariamente es inexistente; si opera de forma empirica, puede someterse a pruebas de efectividad operativa para determinar si, en la practica, mitiga o no el riesgo asociado. En este proyecto, los 10 controles deficientes fueron probados y todos concluyeron como "No opero efectivamente".
