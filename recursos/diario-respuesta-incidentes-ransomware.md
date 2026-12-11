# 🚨 Registro en el Diario de Respuesta a Incidentes: Ataque de Ransomware en Clínica de Salud

Documentación estructurada de un incidente de seguridad bajo la metodología de **Las 5 W** y análisis de impacto operativo y normativo (HIPAA / NIST), desarrollada como actividad de portafolio del **Certificado de Ciberseguridad de Google**.

---

## 📋 Resumen del Escenario
Una pequeña clínica de atención primaria en Estados Unidos sufrió una parálisis operativa total tras el cifrado de sus computadoras e historiales médicos mediante un ataque de **ransomware**. El vector inicial fue una campaña de *phishing* con archivos adjuntos maliciosos dirigidos al personal, seguida de una nota de extorsión exigiendo un rescate económico por la clave de descifrado.

---

## 📝 Entrada del Diario del Responsable del Incidente

| Campo del Registro | Detalle Documentado |
| :--- | :--- |
| **Fecha de Registro** | 11 de diciembre de 2026 |
| **Número de Asiento** | #01 |
| **Descripción** | Ataque de ransomware contra una clínica de atención primaria iniciado mediante *phishing* con adjunto malicioso, resultando en el cifrado de historiales médicos (PHI) y la detención de operaciones. |
| **Herramientas Utilizadas** | Pendiente de despliegue en fase de investigación (requiere revisión de logs de correo, consola EDR y verificación de respaldos inmutables). |

### 🔍 Análisis de "Las 5 W" (*The 5 W's*)
* **¿Quién? (*Who*):** Un grupo organizado de ciberdelincuentes con motivación financiera, especializado en atacar infraestructuras críticas de los sectores de salud y transporte.
* **¿Qué? (*What*):** Infección inicial mediante descarga de adjunto malicioso, movimiento hacia archivos críticos de la red, despliegue de cifrado (*ransomware*) sobre historiales de pacientes y publicación de una nota de rescate, forzando el apagado preventivo de los sistemas.
* **¿Cuándo? (*When*):** Un martes por la mañana, aproximadamente a las 9:00 a. m.
* **¿Dónde? (*Where*):** En las estaciones de trabajo y servidores de archivos internos de una clínica de atención primaria en Estados Unidos.
* **¿Por qué? (*Why*):** Objetivo financiero (extorsión) facilitado por la ausencia de bloqueo de adjuntos ejecutables/maliciosos en el correo electrónico y la falta de segmentación para contener el cifrado.

---

## 🛡️ Notas Adicionales y Enfoque GRC / Cumplimiento
Desde una perspectiva de **Gobierno, Riesgo y Cumplimiento (GRC)** y respuesta a incidentes (**NIST SP 800-61**):
1. **Contención y Continuidad (BCP/DRP):** El apagado inmediato de los equipos ayudó a frenar la propagación lateral. El siguiente paso crítico es validar la limpieza e integridad de los **respaldos *offline* (inmutables)** para restaurar el servicio sin pagar el rescate.
2. **Cumplimiento Regulatorio (HIPAA):** Al comprometerse la disponibilidad (y posible confidencialidad) de Información Médica Protegida (**PHI**), la clínica debe evaluar sus obligaciones legales de notificación de brechas ante el Departamento de Salud (HHS) y los pacientes afectados.
3. **Controles Preventivos Recomendados:** Implementar filtrado avanzado de correo (*Email Security Gateway*), aplicar el **Principio de Mínimo Privilegio (PoLP)** para evitar que un usuario estándar cifre carpetas compartidas, habilitar **MFA** y ejecutar simulaciones periódicas de *phishing*.
