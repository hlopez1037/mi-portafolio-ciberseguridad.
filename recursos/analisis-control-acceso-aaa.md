# 🔐 Investigación de Incidente: Controles de Acceso (AAA)

Análisis forense y evaluación de controles de **Autenticación, Autorización y Contabilidad (AAA)** para una pequeña empresa, realizado como parte del **Certificado de Ciberseguridad de Google**.

---

## 📋 Escenario del Incidente

El departamento de finanzas detectó una transferencia no autorizada hacia una cuenta bancaria desconocida (`FAUX_BANK`) programada desde el sistema de nómina. Aunque el pago logró detenerse a tiempo, se realizó una auditoría cruzando los registros del sistema (*Event Log*) con el directorio de empleados (*Employee Directory*) para identificar al actor de la amenaza y corregir las fallas de seguridad.

---

## 📊 Hoja de Trabajo de Controles de Acceso (*Access Controls Worksheet*)

| Categoría | Notas de Investigación (*Notes*) | Problemas Identificados (*Issues*) | Recomendaciones de Mitigación (*Recommendations*) |
| :--- | :--- | :--- | :--- |
| **Autenticación y Autorización** | • **Actor de la amenaza:** Al cruzar la IP `152.207.255.255` y la hora exacta (`8:29:57 AM`) del *Event Log* con el directorio, se identificó a **Robert Taylor Jr.** (abogado contratista), quien usó la cuenta `Legal\Administrator`.<br>• **Detalles técnicos:** El evento (`Event ID: 1227`) ocurrió el **10/03/2023** desde un equipo no autorizado llamado **`Up2-NoGud`** para añadir el pago fraudulento `FAUX_BANK`. | 1. **Falta de baja de cuentas (*Offboarding*):** El contrato de Robert Taylor Jr. finalizó el **2019-12-27**, pero su cuenta permaneció activa casi 4 años después. (Otros ex-empleados como Joanne Phelps y Lei Chu también mantienen acceso activo desde 2020).<br>2. **Privilegios excesivos:** El 100% del personal (incluyendo contratistas, diseño gráfico y ventas) tiene rol de **`Admin`**, violando el principio de menor privilegio. | 1. **Control Operativo (Proceso de baja inmediata):** Implementar una lista de verificación (*offboarding checklist*) entre RR. HH. y TI para revocar credenciales y accesos el mismo día en que finaliza un contrato.<br>2. **Control Técnico (RBAC y Menor Privilegio):** Aplicar el Control de Acceso Basado en Roles (**RBAC**) para restringir los permisos de administrador y limitar el acceso al sistema de nómina únicamente al personal autorizado de Finanzas y RR. HH.<br>3. **Control Técnico (MFA y Lista Blanca):** Habilitar la Autenticación Multifactor (**MFA**) y bloquear el acceso de dispositivos no corporativos (como `Up2-NoGud`) mediante políticas de control de acceso a la red. |

---

## 💡 Lecciones Clave Aprendidas

* **Contabilidad (*Accounting*):** Los registros de eventos (*logs*) permiten rastrear acciones específicas (quién, qué, cuándo y desde qué IP) para atribuir responsabilidad tras un incidente.
* **Principio de Menor Privilegio (*Principle of Least Privilege*):** Otorgar permisos de administrador a todos los usuarios convierte cualquier cuenta comprometida o ex-empleado malintencionado en un riesgo crítico para toda la organización.
* **Gestión del Ciclo de Vida de Identidades:** Las cuentas de contratistas y empleados temporales deben tener fechas de expiración automática vinculadas al fin de su contrato.
