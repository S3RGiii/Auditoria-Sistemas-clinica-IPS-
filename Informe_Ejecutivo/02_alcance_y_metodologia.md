# Alcance y Metodologia - Borrador V0.2

## Estado del documento

- Version: 0.2
- Estado: Borrador metodologico refinado
- Fecha de trabajo: julio de 2026
- Fuente principal: `INDICE_MAESTRO.md`
- Uso previsto: seccion 4 del Informe Ejecutivo final

## 1. Alcance

La auditoria de seguridad de la informacion se realizo sobre la Clinica Salud Integral S.A.S., IPS privada ficticia con sede principal en Tunja, Boyaca, y sucursal en Duitama. El trabajo se desarrollo como ejercicio academico en julio de 2026, sobre una organizacion fundada en 2009, con 17 anos de operacion, 240 empleados, presupuesto anual de USD 2.800.000 y presupuesto anual de TI de USD 420.000.

El alcance comprendio el area de Tecnologia e Informatica y los procesos de seguridad de la informacion en ambas sedes. La revision se concentro en los controles asociados a la proteccion de la Historia Clinica Electronica, la infraestructura tecnologica, los servicios en nube, los procesos de desarrollo, la continuidad operativa y el cumplimiento normativo sobre datos personales sensibles en salud.

Los componentes tecnologicos considerados fueron:

- Historia Clinica Electronica.
- Base de datos PostgreSQL del HCE y datos de pacientes.
- Active Directory.
- NAS DICOM.
- Segmentacion de red por VLAN.
- Firewall Fortinet.
- Servicios AWS S3/RDS.
- Portal de Pacientes.
- Microsoft 365.
- VPN site-to-site Tunja-Duitama.
- Procesos de desarrollo y repositorio Git.
- Procesos de cumplimiento asociados a datos personales.

El informe no incorpora informacion del archivo `Carpeta sin titulo/Plantilla_Matriz_Riesgos_Mapa_Calor_Sesion3.xlsx`, por tratarse de un ejercicio externo ajeno a la clinica. Tampoco utiliza `Acta_Trabajo_Campo_Clinica_Salud_Integral.md` como fuente formal; dicho archivo se conserva unicamente como memoria contextual de la simulacion.

## 2. Metodologia aplicada

La metodologia aplicada siguio la secuencia:

`DAC -> OET -> Hallazgos`

Primero se evaluo el diseno de 40 controles mediante la matriz DAC. Esta fase permitio determinar si los controles estaban formalmente definidos, implementados y alineados con el riesgo que pretendian mitigar. Los controles fueron clasificados en cuatro posibles estados: adecuado, con debilidad, deficiente o no implementado.

Posteriormente se ejecutaron pruebas de efectividad operativa OET sobre los 10 controles clasificados como deficientes. Esta decision metodologica se fundamento en que dichos controles no eran inexistentes: tenian una operacion empirica observable, aunque no estuvieran formalizados ni documentados de manera suficiente. Por esa razon, era posible verificar si en la practica operaban efectivamente para mitigar el riesgo asociado.

Los 30 controles clasificados como no implementados fueron excluidos de OET, porque no existia una operacion observable que pudiera probarse. En esos casos, la deficiencia quedo documentada desde la evaluacion de diseno.

Finalmente, los resultados de las pruebas OET fueron consolidados en la matriz de hallazgos, manteniendo la trazabilidad:

`Riesgo R-XX -> Control DAC-XXX -> Programa PA-XXX -> Papel PT-XXX -> Hallazgo #N`

## 3. Resultado metodologico

La evaluacion DAC concluyo:

- 0 controles con diseno adecuado.
- 0 controles con diseno con debilidad.
- 10 controles con diseno deficiente.
- 30 controles no implementados.

Las pruebas OET concluyeron:

- 10 controles deficientes probados.
- 10 controles con resultado "No opero efectivamente".
- 100% de falla operativa en los controles probados.

El resultado final fue la consolidacion de 10 hallazgos documentados: 5 de nivel critico y 5 de nivel alto.

## 4. Evidencia documental utilizada

Los insumos formales utilizados para construir el Informe Ejecutivo son los documentos ya indexados en `INDICE_MAESTRO.md`:

- Carta de terminos de auditoria.
- Contexto Empresa.
- Matriz de Riesgos de Seguridad.
- Matriz de Evaluacion DAC.
- Plan de Pruebas OET.
- Programas de Auditoria.
- Papeles de Trabajo.
- Matriz de Hallazgos.

La evidencia operativa de los hallazgos se referencia mediante los papeles de trabajo PT-008, PT-009, PT-013, PT-018, PT-019, PT-025, PT-029, PT-033, PT-036 y PT-037, segun el mapa de referencias cruzadas del proyecto.

## 5. Marcos de referencia

La auditoria tomo como referencia:

- Ley 1581 de 2012.
- Resolucion 866 de 2021.
- ISO/IEC 27001.
- NIST CSF.
- Marcos complementarios documentados en el indice maestro, segun el riesgo evaluado.

Estos marcos fueron utilizados como criterios de referencia para evaluar la madurez de los controles, la proteccion de datos personales sensibles, la seguridad de la Historia Clinica Electronica, la gestion de accesos, la continuidad operativa, la seguridad en desarrollo y el cumplimiento frente a obligaciones normativas aplicables.

## 6. Criterio de lectura ejecutiva

La seccion de alcance y metodologia debe leerse como soporte del diagnostico general. Su funcion no es reemplazar los papeles de trabajo, sino explicar a la Junta Directiva por que los resultados son trazables, comparables y defendibles.

En consecuencia, el informe final debe mantener el detalle tecnico profundo en anexos y conservar en el cuerpo principal solamente la informacion necesaria para comprender la exposicion institucional, el impacto y las decisiones requeridas.
