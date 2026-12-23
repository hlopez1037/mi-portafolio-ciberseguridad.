# 🤝 Auditoría de Gestión de Riesgos de Terceros (TPRM) y Proveedores Cloud

## 📋 Resumen Ejecutivo
La externalización de procesos críticos hacia proveedores SaaS y en la nube amplía la superficie de ataque organizacional. Este proyecto documenta una evaluación integral de **Gestión de Riesgos de Terceros (TPRM - *Third-Party Risk Management*)** aplicada a un proveedor estratégico de procesamiento de nómina y datos financieros, bajo los lineamientos de **ISO/IEC 27001 (A.5.19 - A.5.22)** y **SOC 2**.

---

## 🔍 Fases de la Evaluación del Proveedor

### 1. Clasificación de Criticidad (Inherente)
* **Nivel de Acceso a Datos:** Alto (procesamiento de información personalmente identificable - PII y datos bancarios).
* **Impacto Operacional:** Crítico (la indisponibilidad superior a 4 horas afecta el cumplimiento legal y financiero).
* **Calificación de Riesgo Inherente:** **Crítico (Tier 1)** — Requiere auditoría documental profunda antes de la firma contractual.

### 2. Revisión de Evidencias y Aseguramiento
* **Certificaciones Vigentes:** Validación del certificado **ISO/IEC 27001:2022** (alcance aplicable al centro de datos donde reside el servicio).
* **Análisis de Informe SOC 2 Tipo II:** Revisión de la opinión del auditor independiente, alcance de los *Trust Services Criteria* (Seguridad, Disponibilidad y Confidencialidad) y evaluación de **Controles Complementarios de la Entidad Usuaria (CUEC)**.
* **Cuestionario Estandarizado (SIG / CAIQ):** Verificación de cifrado en tránsito (TLS 1.3), cifrado en reposo (AES-256), gestión de vulnerabilidades y planes de continuidad de negocio (BCP/DRP).

---

## 📊 Matriz de Hallazgos y Plan de Remediación (TPRM)

| ID | Hallazgo Identificado | Nivel de Riesgo | Control / Cláusula Exigida | Estado |
|---|---|---|---|---|
| **TPRM-01** | El informe SOC 2 Tipo II reporta 2 excepciones en la revocación oportuna de accesos de exempleados del proveedor. | **Alto** | Solicitar evidencia de remediación trimestral y exigir notificación de cambios de personal con acceso privilegiado en < 24h. | En Mitigación |
| **TPRM-02** | Ausencia de un Acuerdo de Nivel de Servicio (SLA) explícito para notificación de brechas de seguridad. | **Crítico** | Incorporar anexo contractual exigiendo notificación formal de incidentes dentro de las primeras **24 horas** desde su detección. | Aprobado / Firmado |
| **TPRM-03** | El proveedor no exige autenticación multifactor (MFA) por defecto en el portal administrativo del cliente. | **Medio** | Habilitar integración **SSO (SAML 2.0) + MFA obligatorio** gestionado desde el proveedor de identidad interno (IdP). | Implementado |

---

## 🛡️ Valor para el Control Interno y GRC
* **Transferencia y Mitigación Contractual:** Traduce hallazgos técnicos en cláusulas exigibles de auditoría, derecho a auditar (*Right to Audit*) y tiempos de recuperación (RTO/RPO).
* **Gobernanza Continua:** Establece un ciclo de reevaluación anual obligatorio para proveedores Tier 1.
