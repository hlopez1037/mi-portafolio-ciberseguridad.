# 📋 Matriz de Cumplimiento y Mapeo de Controles (ISO/IEC 27001 & SOC 2)

Proyecto práctico de **Gobierno, Riesgo y Cumplimiento (GRC)** enfocado en la alineación de controles técnicos de seguridad con estándares internacionales y la definición de evidencias de auditoría para una organización SaaS en la nube.

---

## 🎯 Objetivo del Proyecto
Establecer una matriz unificada de controles (*Common Controls Framework*) que permita evaluar simultáneamente el cumplimiento frente a **ISO/IEC 27001:2022** y los criterios de confianza **SOC 2 Type II**, reduciendo la duplicidad de esfuerzos durante las auditorías internas y externas.

---

## 📊 Matriz de Mapeo y Recolección de Evidencias

| Dominio de Control | Control Implementado en la Organización | Referencia ISO/IEC 27001:2022 | Criterio SOC 2 (TSC) | Evidencia Solicitada en Auditoría | Estado |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **Control de Acceso e Identidad** | Autenticación Multifactor (MFA) obligatoria para todos los empleados y accesos privilegiados. | **A.8.5** Autenticación segura | **CC6.1** Seguridad lógica y control de acceso | Capturas de configuración del proveedor de identidad (IdP) mostrando política MFA activa al 100%. | ✅ Cumple |
| **Gestión de Privilegios** | Revisión trimestral de permisos bajo el Principio de Mínimo Privilegio (PoLP) y revocación inmediata tras bajas. | **A.5.18** Derechos de acceso | **CC6.2 / CC6.3** Registro y revocación de usuarios | Actas de revisión trimestral de accesos, tickets de bajas de RR. HH. y logs de desactivación en Active Directory/IAM. | ✅ Cumple |
| **Gestión de Vulnerabilidades** | Escaneo mensual de vulnerabilidades en servidores críticos y parcheo de fallos críticos en menos de 72 horas. | **A.8.8** Gestión de vulnerabilidades técnicas | **CC7.1** Detección de cambios y vulnerabilidades | Reportes mensuales del escáner de vulnerabilidades y tickets de cierre de remediación con fechas. | ⚠️ En mejora |
| **Cifrado de Datos** | Cifrado en tránsito mediante TLS 1.2+ y cifrado en reposo (AES-256) en bases de datos de producción. | **A.8.24** Uso de criptografía | **CC6.7** Protección de datos en transmisión y almacenamiento | Configuración de certificados SSL/TLS y capturas de cifrado habilitado en volúmenes de base de datos (AWS RDS / SQL). | ✅ Cumple |
| **Registro y Monitoreo** | Centralización de logs de seguridad en un SIEM con alertas automatizadas y retención mínima de 1 año. | **A.8.15** Registro de eventos (*Logging*) | **CC7.2** Monitoreo de anomalías e incidentes | Configuración de políticas de retención del SIEM y muestra de alertas atendidas durante el período auditado. | ✅ Cumple |
| **Continuidad y Respaldos** | Copias de seguridad diarias automatizadas con pruebas semestrales de restauración. | **A.8.13** Copias de seguridad de la información | **A1.2** Disponibilidad y recuperación | Logs de ejecución exitosa de backups y reporte firmado de la última prueba de restauración (*DRP test*). | ✅ Cumple |

---

## 🤖 Uso de Inteligencia Artificial en el Proceso GRC
Para optimizar el flujo de auditoría sin comprometer la confidencialidad de los datos corporativos:
1. **Análisis de Brechas (*Gap Analysis*):** Uso de prompts estructurados para comparar políticas internas anonimizadas contra los requisitos de control de ISO 27001 y SOC 2.
2. **Estandarización de Cuestionarios de Terceros (TPRM):** Generación de listas de verificación (*checklists*) personalizadas según el nivel de riesgo del proveedor.
3. **Redacción Ejecutiva:** Síntesis de hallazgos técnicos en planes de remediación claros para la alta dirección.
