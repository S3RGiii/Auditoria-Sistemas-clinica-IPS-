# Control de Consistencia - Informe Ejecutivo

## 1. Proposito

Este archivo funciona como lista de chequeo para validar que el Informe Ejecutivo no contradiga la fuente de verdad del proyecto.

## 2. Validaciones obligatorias

| Item | Regla | Estado |
|---|---|---|
| Fechas | El proyecto debe ubicarse en julio de 2026. | Cumple en resumen V0.2 |
| Antiguedad de la clinica | Debe indicar 17 anos de operacion, no 15. | Cumple en resumen V0.2 |
| Presupuesto total | Debe indicar USD 2.800.000. | Cumple en resumen V0.2 |
| Presupuesto TI | Debe indicar USD 420.000. | Cumple en resumen V0.2 |
| DAC | Debe indicar 40 controles evaluados. | Cumple en resumen V0.2 |
| Resultado DAC | Debe indicar 30 no implementados y 10 deficientes. | Cumple en resumen V0.2 |
| OET | Debe indicar que se probaron los 10 controles deficientes. | Cumple en resumen V0.2 |
| Resultado OET | Debe indicar 100% "No opero efectivamente". | Cumple en resumen V0.2 |
| Hallazgos | Debe indicar 10 hallazgos: 5 criticos y 5 altos. | Cumple en resumen V0.2 |
| Metodologia | Debe conservar DAC -> OET -> Hallazgos. | Cumple en resumen V0.2 |
| Referencias | Debe usar R-XX, DAC-XXX, PA-XXX, PT-XXX y Hallazgo #N. | Cumple en resumen V0.2; pendiente extender a hallazgos detallados |
| Tono | Debe mantener tercera persona y lenguaje formal. | Cumple en resumen V0.2 |
| Carta de presentacion | Debe incluir remitente, destinatario, fecha de emision y alcance general. | Cumple en `09_carta_presentacion.md` V0.1 |
| Indice | Debe reflejar la estructura recomendada por el supervisor. | Cumple en `10_indice_informe.md` V0.1 |
| Alcance | Debe explicar que se audito y sobre que componentes tecnologicos. | Cumple en `02_alcance_y_metodologia.md` V0.2 |
| Metodologia detallada | Debe explicar por que OET se aplico a controles deficientes y no a controles no implementados. | Cumple en `02_alcance_y_metodologia.md` V0.2 |
| Fuentes formales | Debe excluir el acta de trabajo de campo como fuente citable del informe. | Cumple en `02_alcance_y_metodologia.md` V0.2 |

## 3. Alertas activas

- El informe no debe presentar la URL de Netlify como portal de pacientes.
- El informe no debe usar informacion de `Carpeta sin titulo/Plantilla_Matriz_Riesgos_Mapa_Calor_Sesion3.xlsx`.
- El informe no debe decir que la clinica tiene 15 anos de operacion.
- El informe no debe decir que se aplicaron OET sobre controles no implementados.
- El informe no debe crear hallazgos nuevos fuera de los 10 documentados.

## 4. Pendientes de consistencia

- Incorporar referencias PA-XXX en la version final de hallazgos detallados.
- Mantener la carta de presentacion como primera seccion del informe final.
- Definir en el ensamblaje Word si se incluye portada independiente antes de la carta.
- Validar si se insertara `mapa de calor.png` como anexo grafico.
- Verificar que hallazgos detallados conserve la trazabilidad completa R-XX -> DAC-XXX -> PA-XXX -> PT-XXX -> Hallazgo #N.
