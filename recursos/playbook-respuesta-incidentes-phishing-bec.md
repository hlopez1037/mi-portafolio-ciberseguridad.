# 📧 Playbook de Respuesta a Incidentes: Phishing y Compromiso de Correo (BEC)

## 📋 Resumen Ejecutivo
Este documento establece el procedimiento operativo estándar (Playbook) para detectar, contener, erradicar y recuperar la operación ante un ataque de **Phishing dirigido** o **Compromiso de Correo Electrónico Empresarial (BEC - *Business Email Compromise*)**, alineado con el marco **NIST SP 800-61 Rev. 2** y controles de auditoría financiera (SOC 2 / ISO 27001).

---

## 🔍 Contexto del Escenario (Alerta Inicial)
* **Vector de Entrada:** Correo electrónico suplantando la identidad de un proveedor habitual solicitando el cambio urgente de cuenta bancaria para transferencias.
* **Sistema Afectado:** Buzón corporativo de un analista del departamento de Cuentas por Pagar (`analista.pagos@empresa.com`).
* **Indicadores Iniciales:** Reporte del usuario tras hacer clic en un enlace de inicio de sesión fraudulento y aparición de una regla de reenvío automático no autorizada.

---

## 🛡️ Fases de Respuesta al Incidente (NIST SP 800-61)

### 1. Detección y Análisis
* **Inspección de Cabeceras (*Email Headers*):** Verificación de fallos en registros **SPF**, **DKIM** y **DMARC**, además de la IP de origen real (`Return-Path` distinto al `From`).
* **Análisis de Registros de Autenticación (IdP / Azure AD):** Identificación de inicios de sesión exitosos desde ubicaciones geográficas atípicas (viaje imposible) minutos después del clic en el enlace malicioso.
* **Revisión de Reglas de Buzón:** Detección de una regla oculta que redirige correos con palabras clave (*"factura"*, *"pago"*, *"transferencia"*) hacia un dominio externo.

### 2. Contención
* **Contención Inmediata:** Revocación de todos los tokens de sesión activos (`Revoke-AzureADUserAllRefreshToken`) y restablecimiento forzado de credenciales del usuario afectado.
* **Bloqueo Perimetral:** Incorporación del dominio remitente, URL maliciosa e IP atacante en las listas de bloqueo del *Secure Email Gateway* (SEG) y Firewall.
* **Aislamiento Financiero:** Notificación urgente a Tesorería para congelar cualquier cambio de datos bancarios o pagos pendientes en las últimas 24 horas.

### 3. Erradicación
* Eliminación de las reglas de reenvío maliciosas en el servidor de correo.
* Verificación y revocación de aplicaciones OAuth de terceros vinculadas sin autorización al perfil del usuario.
* Búsqueda y purga (*Hard Delete*) del correo de phishing en el resto de los buzones de la organización.

### 4. Recuperación y Lecciones Aprendidas
* **Recuperación:** Activación de autenticación multifactor resistente a phishing (**MFA con FIDO2 / Authenticator con coincidencia de números**) y monitoreo reforzado del buzón durante 14 días.
* **Controles Preventivos (Enfoque GRC):** Implementación de doble verificación telefónica obligatoria (fuera de banda) antes de aprobar modificaciones en cuentas bancarias de proveedores.

---

## 📊 Matriz de Evidencias Recolectadas

| Artefacto / Evidencia | Fuente de Registro | Propósito en Auditoría / Forense |
|---|---|---|
| **Cabecera `.eml` original** | Servidor de Correo (SEG) | Trazabilidad de infraestructura atacante y validación SPF/DKIM. |
| **Logs de Inicio de Sesión** | Proveedor de Identidad (IAM) | Confirmar acceso no autorizado, IP, User-Agent y marca de tiempo. |
| **Registro de Auditoría de Buzón** | Exchange / Workspace Audit Log | Demostrar cuándo se creó la regla de reenvío y qué correos fueron exfiltrados. |
