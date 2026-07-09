# Indice del Informe Ejecutivo - Borrador V0.1

## Estado del documento

- Version: 0.1
- Estado: Borrador validado como estructura navegable
- Fecha de trabajo: julio de 2026
- Fuente principal: `INDICE_MAESTRO.md`
- Uso previsto: indice del Informe Ejecutivo final

## Indice propuesto

| Seccion | Titulo | Proposito | Estado del insumo |
|---|---|---|---|
| 1 | Carta de presentacion | Presentar remitente, destinatario, fecha de emision y alcance general del informe. | Preparado en `09_carta_presentacion.md` |
| 2 | Indice | Facilitar la navegacion del documento final. | Preparado en este archivo |
| 3 | Resumen ejecutivo | Comunicar conclusiones principales, impacto y decision esperada de la Junta Directiva. | Preparado en `01_resumen_ejecutivo_borrador.md` V0.2 |
| 4 | Alcance y metodologia | Explicar que se audito, como se audito y que estandares se aplicaron. | Borrador en `02_alcance_y_metodologia.md` |
| 5 | Hallazgos detallados por dominio | Presentar los 10 hallazgos agrupados por Seguridad, Operaciones, Desarrollo y Cumplimiento, con evidencia documentada. | Borrador en `03_hallazgos_por_dominio.md` |
| 6 | Recomendaciones priorizadas | Proponer acciones ordenadas por urgencia e impacto, con fechas compromiso. | Borrador en `04_recomendaciones_priorizadas.md` |
| 7 | Anexos | Incluir evidencia de soporte, graficos y detalle tecnico que no debe sobrecargar el cuerpo principal. | Borrador en `05_anexos_y_referencias.md` |

## Detalle esperado por seccion

### 1. Carta de presentacion

Debe incluir remitente, destinatario, fecha de emision y alcance general. Su funcion es abrir formalmente el informe y contextualizar a la Junta Directiva sobre el documento recibido.

### 2. Indice

Debe permitir localizar rapidamente las secciones del informe. En la version final en Word, este indice podra convertirse en tabla de contenido con numeracion de paginas.

### 3. Resumen ejecutivo

Debe mantener una extension aproximada de 1 a 2 paginas. Es la seccion principal del documento y debe conservar el enfoque ya definido en la version V0.2: decision ejecutiva, riesgo institucional, impacto financiero/reputacional y priorizacion.

### 4. Alcance y metodologia

Debe explicar claramente el alcance sobre Tecnologia e Informatica y procesos de seguridad de la informacion en las sedes Tunja y Duitama. Debe conservar la metodologia DAC -> OET -> Hallazgos y los marcos de referencia documentados.

### 5. Hallazgos detallados por dominio

Debe organizar los hallazgos por dominio:

- Seguridad.
- Operaciones.
- Desarrollo.
- Cumplimiento.

Cada hallazgo debe indicar control DAC, riesgo asociado, programa PA, papel PT, nivel del hallazgo y evidencia documentada.

### 6. Recomendaciones priorizadas

Debe presentar acciones concretas, ordenadas por urgencia e impacto. Las recomendaciones deben incluir fechas compromiso coherentes con los plazos documentados en la matriz de hallazgos.

### 7. Anexos

Debe reservarse para evidencia de soporte y detalle tecnico profundo. El cuerpo principal no debe convertirse en repositorio de evidencia extensa; su funcion es facilitar la decision de la Junta Directiva.

## Regla de control

No deben agregarse secciones nuevas al informe final sin actualizar:

- `07_bitacora_control_versiones.md`
- `08_backlog_controlado.md`
- `06_control_de_consistencia.md`, cuando el cambio afecte datos, cifras, referencias o estructura formal.

