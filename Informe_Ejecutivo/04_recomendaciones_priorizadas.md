# Recomendaciones Priorizadas - Borrador V0.1

## 1. Criterio de priorizacion

Las recomendaciones se priorizan segun:

- Nivel del hallazgo.
- Exposicion activa del riesgo.
- Impacto sobre HCE, datos personales sensibles, continuidad operativa y cumplimiento normativo.
- Plazo sugerido documentado en la matriz de hallazgos.

## 2. Horizonte inmediato

| Prioridad | Hallazgo | Accion recomendada | Plazo compromiso | Referencia |
|---|---|---|---|---|
| 1 | Hallazgo #5 | Cerrar el enrutamiento inter-VLAN no autorizado y aislar la VLAN de visitantes segun segmentacion prevista. | 0-15 dias | DAC-019, PT-019 |
| 2 | Hallazgo #2 | Restringir accesos privilegiados a PostgreSQL, retirar superusuario a desarrolladores y habilitar pgaudit. | 0-30 dias | DAC-009, PT-009 |
| 3 | Hallazgo #8 | Regularizar la inscripcion de bases de datos ante RNBD/SIC. | 0-30 dias | DAC-033, PT-033 |

## 3. Horizonte corto

| Prioridad | Hallazgo | Accion recomendada | Plazo compromiso | Referencia |
|---|---|---|---|---|
| 4 | Hallazgo #7 | Configurar branch protection en el repositorio Git y exigir revision previa a cambios en ramas principales. | 30 dias | DAC-029, PT-029 |
| 5 | Hallazgo #10 | Actualizar el aviso de privacidad y alinearlo con las condiciones actuales de tratamiento de datos personales. | 30-60 dias | DAC-037, PT-037 |
| 6 | Hallazgo #1 | Implementar cifrado y control de acceso por rol sobre NAS DICOM. | 30-60 dias | DAC-008, PT-008 |
| 7 | Hallazgo #4 | Formalizar RFC y revision periodica para cambios en reglas del Firewall Fortinet. | 30-60 dias | DAC-018, PT-018 |

## 4. Horizonte mediano

| Prioridad | Hallazgo | Accion recomendada | Plazo compromiso | Referencia |
|---|---|---|---|---|
| 8 | Hallazgo #3 | Ejecutar y documentar pruebas de restauracion de respaldos. | 60-90 dias | DAC-013, PT-013 |
| 9 | Hallazgo #6 | Separar ambientes Dev/QA/Prod y reducir acceso directo de desarrolladores a produccion. | 60-90 dias | DAC-025, PT-025 |
| 10 | Hallazgo #9 | Formalizar clausulas de seguridad y DPA en contratos AWS/Microsoft 365. | 60-90 dias | DAC-036, PT-036 |

