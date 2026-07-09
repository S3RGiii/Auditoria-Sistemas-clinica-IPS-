# Hallazgos por Dominio

Este documento detalla los 10 hallazgos consolidados de la auditoría, clasificados por dominio, tras la ejecución de las pruebas de Efectividad Operativa (OET).

## 1. Dominio: Seguridad

### Hallazgo #1: NAS sin cifrado ni RBAC
**Nivel de Riesgo:** Alto | **Plazo Sugerido de Remediación:** 30-60 días

**1. Trazabilidad de la Evidencia:**
- **Riesgo Mitigado:** R-13 - Acceso no autorizado NAS DICOM
- **Control Evaluado:** DAC-008 - Cifrado NAS y control de acceso por rol (DICOM)
- **Papel de Trabajo (Evidencia):** PT-008

**2. Descripción de la Deficiencia:**
El control no operó efectivamente. El NAS que almacena las imágenes diagnósticas opera de forma empírica sin un diseño de accesos restrictivo ni mecanismos de protección criptográfica, exponiendo la información médica de los pacientes.

**3. Causa Raíz:**
El NAS se encuentra integrado al Active Directory (AD) mediante un grupo global genérico (sin matriz de roles/RBAC). Adicionalmente, el área de infraestructura no ha configurado cifrado en reposo para el volumen de almacenamiento, dejando los archivos DICOM en texto plano.

**4. Recomendación:**
Implementar Control de Acceso Basado en Roles (RBAC) creando grupos específicos en el AD para restringir el acceso al NAS DICOM, y habilitar el cifrado en reposo en el dispositivo.
- **Responsable sugerido:** Administrador de Infraestructura / Director de TI.

**5. Impacto para el Negocio:**
- **Operativo:** Posible alteración, secuestro (ransomware) o pérdida de imágenes diagnósticas necesarias para la continuidad de la atención médica.
- **Normativo:** Incumplimiento crítico de confidencialidad en datos sensibles de salud regulados por la Ley 1581 de 2012 y la Resolución 866 de 2021.
- **Reputacional:** Daño significativo a la confianza de los pacientes y exposición pública a sanciones en caso de materializarse una fuga de información.

### Hallazgo #2: Sin pgaudit y desarrolladores con superusuario
**Nivel de Riesgo:** Crítico | **Plazo Sugerido de Remediación:** Inmediato (0-30 días)

**1. Trazabilidad de la Evidencia:**
- **Riesgo Mitigado:** R-17 - Acceso directo no autorizado PostgreSQL
- **Control Evaluado:** DAC-009 - Restricción acceso PostgreSQL + pgaudit
- **Papel de Trabajo (Evidencia):** PT-009

**2. Descripción de la Deficiencia:**
El control no operó efectivamente. No existe un esquema de auditoría habilitado sobre la base de datos principal y los accesos administrativos no están limitados de forma estricta, lo que imposibilita la trazabilidad sobre alteraciones a la Historia Clínica Electrónica.

**3. Causa Raíz:**
Con el objetivo de solucionar incidencias rápidamente, se permite a los desarrolladores del HCE utilizar credenciales de superusuario en la base de datos de producción (sumándose a los 2 DBA formales). Además, nunca se priorizó la habilitación de la extensión `pgaudit` para generar logs transaccionales detallados.

**4. Recomendación:**
Revocar de forma inmediata los accesos de superusuario a los desarrolladores en el ambiente de producción y configurar la extensión `pgaudit` en PostgreSQL para asegurar trazabilidad total.
- **Responsable sugerido:** DBA / Director de TI.

**5. Impacto para el Negocio:**
- **Operativo:** Riesgo inminente de corrupción de bases de datos por errores humanos de un desarrollador operando con privilegios máximos en vivo.
- **Normativo:** Violación a los principios de seguridad de la Ley 1581 de 2012 y pérdida del valor probatorio legal de la HCE (Resolución 866) por no garantizar su inalterabilidad.
- **Reputacional:** Exposición máxima ante investigaciones de la SIC o MinSalud si se presentara alguna irregularidad con los expedientes clínicos.

---

## 2. Dominio: Operaciones

### Hallazgo #3: Sin pruebas de restauración
**Nivel de Riesgo:** Alto | **Plazo Sugerido de Remediación:** 60-90 días

**1. Trazabilidad de la Evidencia:**
- **Riesgo Mitigado:** R-07 - Sin DRP/BCP documentado (parcial)
- **Control Evaluado:** DAC-013 - Política respaldo diario/semanal
- **Papel de Trabajo (Evidencia):** PT-013

**2. Descripción de la Deficiencia:**
El control de respaldos opera de manera completamente empírica y no operó efectivamente bajo evaluación, ya que, si bien se ejecutan copias, no existen garantías reales comprobadas de que la información pueda recuperarse ante un desastre.

**3. Causa Raíz:**
El equipo asume el éxito del proceso confiando únicamente en el código de finalización satisfactorio del script de backup. Sin embargo, nunca se ha ejecutado ni agendado un simulacro formal de restauración (Test Restore) hacia un entorno de pruebas.

**4. Recomendación:**
Diseñar, documentar y ejecutar un calendario periódico (ej. semestral) de pruebas de restauración (Test Restore) validando la usabilidad e integridad de los datos recuperados del HCE y los DICOM.
- **Responsable sugerido:** Administrador de Infraestructura.

**5. Impacto para el Negocio:**
- **Operativo:** Falsa sensación de seguridad; en caso de fallo crítico, la clínica podría descubrir demasiado tarde que sus backups estaban corruptos, paralizando la atención.
- **Normativo:** Incumplimiento de las obligaciones de disponibilidad y continuidad del servicio exigidas para instituciones prestadoras de salud.
- **Reputacional:** Paralización pública de los servicios de la clínica por indisponibilidad prolongada del HCE.

### Hallazgo #4: Cambios firewall sin RFC
**Nivel de Riesgo:** Alto | **Plazo Sugerido de Remediación:** 30-60 días

**1. Trazabilidad de la Evidencia:**
- **Riesgo Mitigado:** R-08 - Firewall sin revisión formal
- **Control Evaluado:** DAC-018 - Revisión/hardening reglas Firewall Fortinet
- **Papel de Trabajo (Evidencia):** PT-018

**2. Descripción de la Deficiencia:**
El control no operó efectivamente. Las reglas del firewall perimetral (Fortinet) se administran y modifican sin ningún marco de gobernanza, impidiendo realizar trazabilidad, revisiones técnicas o revertir de manera segura configuraciones defectuosas.

**3. Causa Raíz:**
Los cambios a nivel de red se aplican de forma reactiva ante incidencias o solicitudes informales, y se aplican directamente en producción sin cursar un proceso documentado de Solicitud de Cambio (RFC) ni mantener aprobaciones formales.

**4. Recomendación:**
Implementar un proceso formal de gestión de cambios (RFC) que exija la revisión técnica, la aprobación del director de área y la documentación detallada antes de alterar reglas en el firewall.
- **Responsable sugerido:** Director de TI / Administrador de Infraestructura.

**5. Impacto para el Negocio:**
- **Operativo:** Un error de configuración no revisado puede dejar sin conectividad a toda la clínica (incluyendo la comunicación Tunja-Duitama) o abrir brechas críticas.
- **Normativo:** Incapacidad de demostrar diligencia y control operativo sobre la infraestructura tecnológica ante una auditoría regulatoria.
- **Reputacional:** Exposición a ciberataques que comprometan la seguridad de toda la red institucional por un error humano inadvertido.

### Hallazgo #5: Enrutamiento inter-VLAN abierto
**Nivel de Riesgo:** Crítico | **Plazo Sugerido de Remediación:** Inmediato (0-15 días)

**1. Trazabilidad de la Evidencia:**
- **Riesgo Mitigado:** R-09 - Movimiento lateral por VLAN
- **Control Evaluado:** DAC-019 - Auditoría enrutamiento inter-VLAN
- **Papel de Trabajo (Evidencia):** PT-019

**2. Descripción de la Deficiencia:**
El control no operó efectivamente y actualmente representa una vulnerabilidad crítica activa: la red no presenta la separación lógica esperada entre la red de invitados y las redes corporativas internas.

**3. Causa Raíz:**
Existen errores de configuración y omisiones en el enrutamiento inter-VLAN a nivel de switches de core y firewall. Al no realizar auditorías ni pruebas de conectividad periódicas, la red de visitantes quedó con enrutamiento habilitado hacia los segmentos administrativos y médicos de la clínica.

**4. Recomendación:**
Configurar de forma urgente Listas de Control de Acceso (ACLs) estrictas en el firewall para bloquear cualquier tráfico que intente fluir desde la VLAN de visitantes hacia los segmentos corporativos y servidores clínicos.
- **Responsable sugerido:** Administrador de Infraestructura.

**5. Impacto para el Negocio:**
- **Operativo:** Cualquier dispositivo infectado o actor malintencionado conectado al Wi-Fi de la sala de espera puede ejecutar un movimiento lateral hacia el Active Directory o el NAS de la clínica.
- **Normativo:** Incumplimiento de controles elementales de seguridad (aislamiento de red) para proteger sistemas que manejan datos sensibles de pacientes.
- **Reputacional:** Escándalo inminente derivado de un acceso no autorizado o infección de ransomware originada por un usuario externo no controlado.

---

## 3. Dominio: Desarrollo

### Hallazgo #6: Devs con acceso directo a producción, sin CI/CD
**Nivel de Riesgo:** Crítico | **Plazo Sugerido de Remediación:** 60-90 días

**1. Trazabilidad de la Evidencia:**
- **Riesgo Mitigado:** R-18 - SDLC sin pruebas de seguridad (parcial)
- **Control Evaluado:** DAC-025 - Separación ambientes Dev/QA/Prod
- **Papel de Trabajo (Evidencia):** PT-025

**2. Descripción de la Deficiencia:**
El control no operó efectivamente. El área de ingeniería no cuenta con una separación estricta entre el entorno de trabajo diario de los desarrolladores y el ambiente crítico donde operan los médicos de la clínica.

**3. Causa Raíz:**
Ante la ausencia de herramientas para automatizar el ciclo de vida del software (CI/CD), los despliegues de las actualizaciones del HCE se realizan de manera completamente manual. Los 6 desarrolladores ejecutan subidas de archivos mediante SFTP directamente al ambiente de producción.

**4. Recomendación:**
Revocar el acceso directo de escritura a producción para el equipo de desarrollo e implementar un pipeline automatizado (CI/CD) para el despliegue de las nuevas versiones.
- **Responsable sugerido:** Líder de Desarrollo HCE.

**5. Impacto para el Negocio:**
- **Operativo:** Un error de código sobreescrito directamente en producción por un desarrollador causaría fallas masivas e interrupción del sistema clínico durante la atención de pacientes.
- **Normativo:** Vulneración de principios de calidad y separación de funciones exigibles en la administración del HCE.
- **Reputacional:** Daño permanente a la confianza de la gerencia médica hacia el área de TI por la inestabilidad de la aplicación principal.

### Hallazgo #7: Sin branch protection en Git
**Nivel de Riesgo:** Alto | **Plazo Sugerido de Remediación:** 30 días

**1. Trazabilidad de la Evidencia:**
- **Riesgo Mitigado:** R-05 - Vulnerabilidades OWASP en HCE (parcial)
- **Control Evaluado:** DAC-029 - Repositorio Git con rama protegida
- **Papel de Trabajo (Evidencia):** PT-029

**2. Descripción de la Deficiencia:**
El control no operó efectivamente. La administración del código fuente carece de salvaguardas para evitar que cualquier modificación errónea, insegura o no auditada se incorpore en la versión final de la Historia Clínica Electrónica.

**3. Causa Raíz:**
La cultura operativa del equipo permite que los desarrolladores ejecuten cargas directas (`push`) hacia la rama principal (`main`) del repositorio. No hay una política formal implementada que exija una revisión técnica de pares (Code Review) ni un modelo formal de `Pull Requests`.

**4. Recomendación:**
Activar inmediatamente las políticas de "Branch Protection" sobre la rama `main`, exigiendo como mínimo una revisión y aprobación obligatoria de código (Pull Request) por parte de un par antes de la fusión.
- **Responsable sugerido:** Líder de Desarrollo HCE.

**5. Impacto para el Negocio:**
- **Operativo:** Facilita la introducción silenciosa de "bugs" o de código malicioso en el aplicativo base de la clínica, afectando la estabilidad sistémica del HCE.
- **Normativo:** Ausencia de evidencia auditable respecto a la garantía de integridad en la evolución del software de historia clínica.
- **Reputacional:** Impacto negativo al servicio y a la imagen de fiabilidad y solidez de las plataformas digitales provistas a pacientes y médicos.

---

## 4. Dominio: Cumplimiento

### Hallazgo #8: Bases de datos no inscritas ante RNBD/SIC
**Nivel de Riesgo:** Crítico | **Plazo Sugerido de Remediación:** Inmediato (0-30 días)

**1. Trazabilidad de la Evidencia:**
- **Riesgo Mitigado:** R-15 - Incumplimiento SGSI ante SIC/MinSalud (parcial)
- **Control Evaluado:** DAC-033 - Registro Tratamiento Datos Personales (Ley 1581)
- **Papel de Trabajo (Evidencia):** PT-033

**2. Descripción de la Deficiencia:**
El control no operó efectivamente. La clínica se encuentra actualmente incurriendo en una falta explícita frente al organismo nacional de control en materia de protección de datos.

**3. Causa Raíz:**
Ha existido omisión y falta de seguimiento normativo, lo que ha provocado que la clínica no haya levantado el inventario ni registrado (o actualizado) formalmente la información de sus bases de datos digitales con información sensible de pacientes ante el Registro Nacional de Bases de Datos de la SIC.

**4. Recomendación:**
Consolidar con apoyo de TI un inventario detallado de las bases de datos de pacientes y ejecutar su respectiva inscripción y actualización en el RNBD administrado por la SIC.
- **Responsable sugerido:** Área Jurídica y Cumplimiento.

**5. Impacto para el Negocio:**
- **Operativo:** Requerimientos legales imprevistos que desvíen la atención gerencial y recursos hacia procesos de descargos y defensa.
- **Normativo:** Infracción inobjetable a la Ley 1581 de 2012, sancionable con multas de hasta 2.000 SMLMV o la suspensión de actividades de tratamiento de datos.
- **Reputacional:** Exposición pública ante investigaciones de oficio de la Superintendencia que puedan hacerse de conocimiento de los entes reguladores de la salud.

### Hallazgo #9: Contratos AWS/M365 sin DPA
**Nivel de Riesgo:** Alto | **Plazo Sugerido de Remediación:** 60-90 días

**1. Trazabilidad de la Evidencia:**
- **Riesgo Mitigado:** R-15 - Incumplimiento SGSI ante SIC/MinSalud (parcial)
- **Control Evaluado:** DAC-036 - Cláusulas seguridad contratos AWS/M365
- **Papel de Trabajo (Evidencia):** PT-036

**2. Descripción de la Deficiencia:**
El control no operó efectivamente. La clínica transfirió y confió sus respaldos e información corporativa a proveedores en la nube sin amparar dichas operaciones en un marco contractual que regule el manejo de la seguridad y confidencialidad.

**3. Causa Raíz:**
La organización aceptó únicamente los Términos y Condiciones generales (modelo Clickwrap) estandarizados por los proveedores cloud (AWS, Microsoft 365), obviando la suscripción de un Addendum de Procesamiento de Datos (DPA) que faculte el derecho a auditoría u obligaciones de notificación por brechas de datos.

**4. Recomendación:**
Negociar o adherirse a los Addendums de Procesamiento de Datos (DPA) con los proveedores cloud para garantizar cobertura legal en el tratamiento transfronterizo de información sensible.
- **Responsable sugerido:** Área Jurídica y Cumplimiento / Director de TI.

**5. Impacto para el Negocio:**
- **Operativo:** Imposibilidad jurídica de exigir responsabilidades, niveles de servicio o realizar auditorías ante incidentes generados desde la plataforma del proveedor.
- **Normativo:** Vulneración normativa sobre las reglas estrictas para la transferencia de datos personales y transmisión a encargados de tratamiento.
- **Reputacional:** Incapacidad de brindar certezas o indemnizaciones a los pacientes de la clínica frente a un evento de pérdida de datos originado en proveedores tercerizados.

### Hallazgo #10: Aviso de privacidad desactualizado
**Nivel de Riesgo:** Crítico | **Plazo Sugerido de Remediación:** 30-60 días

**1. Trazabilidad de la Evidencia:**
- **Riesgo Mitigado:** R-15 - Incumplimiento SGSI ante SIC/MinSalud (parcial)
- **Control Evaluado:** DAC-037 - Aviso Privacidad actualizado
- **Papel de Trabajo (Evidencia):** PT-037

**2. Descripción de la Deficiencia:**
El control no operó efectivamente. Los documentos públicos dirigidos a los pacientes para informarles sobre cómo la clínica maneja sus datos personales no corresponden con la infraestructura ni el modelo de atención actuales.

**3. Causa Raíz:**
El Aviso de Privacidad y la Política de Tratamiento de Datos Personales no han sido actualizados desde el año 2015, ignorando por completo la inclusión del nuevo Portal de Pacientes web y la externalización de copias de seguridad de las historias clínicas hacia la nube.

**4. Recomendación:**
Actualizar la Política de Tratamiento y el Aviso de Privacidad abarcando explícitamente todos los flujos digitales (como el portal web y respaldos) y publicarlos de manera prominente en instalaciones físicas y canales virtuales.
- **Responsable sugerido:** Área Jurídica y Cumplimiento.

**5. Impacto para el Negocio:**
- **Operativo:** Riesgo de incremento de peticiones, quejas y reclamos (PQR) por falta de claridad, lo cual consume capacidad operativa del área de servicio al cliente.
- **Normativo:** Incumplimiento del principio de transparencia y del deber de informar estipulado en la Ley 1581 de 2012.
- **Reputacional:** Percepción desfavorable, falta de confianza y aparente informalidad percibida por los pacientes en su interacción en línea con la clínica.
