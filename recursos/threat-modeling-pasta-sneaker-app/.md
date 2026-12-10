# 🛡️ Modelado de Amenazas con Marco PASTA: Aplicación E-Commerce de Zapatillas

## 📌 Descripción del Proyecto
Evaluación de seguridad proactiva utilizando la metodología **PASTA (Process for Attack Simulation and Threat Analysis)** de 7 etapas para una nueva aplicación móvil de compra y venta de calzado deportivo de colección. El objetivo es alinear los requisitos del negocio con controles técnicos y de cumplimiento (GRC) antes del lanzamiento a producción.

---

## 🔍 Resumen Ejecutivo por Etapas

| Etapa PASTA | Enfoque | Hallazgos / Entregables Clave |
| :--- | :--- | :--- |
| **I. Objetivos Comerciales** | Alineación de negocio y cumplimiento | Conectar compradores/vendedores, procesar pagos multicanal sin fricción legal y garantizar la privacidad de datos (PII/PCI). |
| **II. Alcance Técnico** | Arquitectura y superficie de ataque | Priorización de auditoría sobre **APIs de terceros** y **Bases de Datos SQL** por ser los puntos críticos de exposición de datos. |
| **III. Descomposición** | Flujo de Datos (DFD) | Mapeo del flujo: `Usuario -> Proceso de Búsqueda -> Base de Datos SQL -> Inventario`, identificando puntos de validación. |
| **IV. Análisis de Amenazas** | Escenarios de ataque | 1. **Inyección SQL (SQLi)** en buscadores/login.<br>2. **Secuestro de sesión (Session Hijacking)** en transacciones. |
| **V. Vulnerabilidades** | Debilidades técnicas (OWASP) | 1. Ausencia de *Prepared Statements* en consultas SQL.<br>2. Políticas de contraseñas débiles y exposición de endpoints API. |
| **VI. Modelado de Ataques** | Árbol de Ataques (*Attack Tree*) | Rutas críticas hacia la exfiltración de *User Data* mediante explotación de credenciales o manipulación de consultas. |
| **VII. Controles y Mitigación** | Defensas técnicas y GRC | Implementación de **Consultas Parametrizadas**, **MFA**, **Cifrado PKI (AES/RSA) + SHA-256** y **RBAC (Mínimo Privilegio)**. |

---

## 🛠️ Habilidades Demostradas
* **Threat Modeling:** Aplicación estructurada del marco PASTA (7 etapas).
* **AppSec & Data Protection:** Identificación de riesgos OWASP Top 10 (SQLi, Broken Authentication) y controles criptográficos (PKI, Hashing).
* **Gobernanza y Cumplimiento (GRC):** Traducción de objetivos comerciales y requisitos legales de pagos (PCI-DSS / privacidad) en controles técnicos auditables.
