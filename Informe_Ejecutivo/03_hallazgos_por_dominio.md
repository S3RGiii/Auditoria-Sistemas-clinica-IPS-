# Hallazgos por Dominio - Borrador V0.1

## 1. Seguridad

| Hallazgo | Control | Riesgo asociado | Nivel | Evidencia |
|---|---|---|---|---|
| Hallazgo #1 | DAC-008 - NAS sin cifrado ni RBAC | R-13 | Alto | PT-008 |
| Hallazgo #2 | DAC-009 - Sin pgaudit y desarrolladores con superusuario | R-17 | Critico | PT-009 |

## 2. Operaciones

| Hallazgo | Control | Riesgo asociado | Nivel | Evidencia |
|---|---|---|---|---|
| Hallazgo #3 | DAC-013 - Sin pruebas de restauracion | R-07 parcial | Alto | PT-013 |
| Hallazgo #4 | DAC-018 - Cambios firewall sin RFC | R-08 | Alto | PT-018 |
| Hallazgo #5 | DAC-019 - Enrutamiento inter-VLAN abierto | R-09 | Critico | PT-019 |

## 3. Desarrollo

| Hallazgo | Control | Riesgo asociado | Nivel | Evidencia |
|---|---|---|---|---|
| Hallazgo #6 | DAC-025 - Devs con acceso directo a produccion, sin CI/CD | R-18 parcial | Critico | PT-025 |
| Hallazgo #7 | DAC-029 - Sin branch protection en Git | R-05 parcial | Alto | PT-029 |

## 4. Cumplimiento

| Hallazgo | Control | Riesgo asociado | Nivel | Evidencia |
|---|---|---|---|---|
| Hallazgo #8 | DAC-033 - Bases de datos no inscritas ante RNBD/SIC | R-15 parcial | Critico | PT-033 |
| Hallazgo #9 | DAC-036 - Contratos AWS/M365 sin DPA | R-15 parcial | Alto | PT-036 |
| Hallazgo #10 | DAC-037 - Aviso de privacidad desactualizado | R-15 parcial | Critico | PT-037 |

