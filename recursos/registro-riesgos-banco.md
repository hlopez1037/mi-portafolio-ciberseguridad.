# 🛡️ Registro de Riesgos: Evaluación de Probabilidad y Gravedad

Actividad práctica del **Certificado de Ciberseguridad de Google** enfocada en analizar el entorno operativo de una institución financiera, identificar vulnerabilidades y calcular puntuaciones de prioridad mediante una matriz de riesgos.

---

## 🏦 Entorno Operativo (*Operational Environment*)

El banco está ubicado en una zona costera con baja tasa de criminalidad. Sus datos son gestionados por **100 empleados presenciales** y **20 empleados remotos**, atendiendo a **2,000 cuentas individuales** y **200 cuentas comerciales**, además de contar con socios de marketing (un equipo deportivo profesional y diez comercios locales). Asimismo, está sujeto a estrictas regulaciones financieras que exigen proteger los datos y mantener reservas diarias de efectivo conforme a los requisitos de la Reserva Federal.

---

## 📊 Matriz de Evaluación de Riesgos (*Risk Register*)

**Escala de puntuación (1–3):**
* **Probabilidad (*Likelihood*):** `1` = Baja (*Rare*) | `2` = Moderada (*Likely*) | `3` = Alta (*Certain*)
* **Gravedad (*Severity*):** `1` = Baja (*Low*) | `2` = Moderada (*Moderate*) | `3` = Catastrófica (*Catastrophic*)
* **Fórmula de Prioridad (*Priority*):** `Probabilidad × Gravedad = Riesgo General`

| Activo (*Asset*) | Riesgo (*Risk*) | Descripción / Vulnerabilidad (*Description*) | Probabilidad (*Likelihood*) | Gravedad (*Severity*) | Prioridad (*Priority*) |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **Fondos (*Funds*)** | Compromiso del correo electrónico empresarial (*Business email compromise*) | Un empleado es engañado para compartir información confidencial. | **3** | **3** | **9** |
| **Fondos / Datos de clientes** | Base de datos de usuarios comprometida (*Compromised user database*) | Los datos de los clientes tienen un cifrado deficiente. | **2** | **3** | **6** |
| **Registros financieros** | Filtración de registros financieros (*Financial records leak*) | Un servidor de bases de datos con copias de seguridad es accesible públicamente. | **3** | **3** | **9** |
| **Fondos (Efectivo)** | Robo físico (*Theft*) | La caja fuerte del banco se deja sin llave. | **1** | **3** | **3** |
| **Operaciones / Efectivo** | Interrupción de la cadena de suministro (*Supply chain disruption*) | Retrasos en las entregas debido a desastres naturales. | **2** | **2** | **4** |

---

## 📝 Notas sobre Factores de Riesgo (*Notes*)

> **¿Cómo son posibles los eventos de seguridad considerando los riesgos que enfrenta el activo en su entorno operativo?**
>
> El banco maneja un alto volumen de datos sensibles a través de 120 empleados (incluyendo 20 trabajadores remotos) y múltiples socios externos, lo que amplía significativamente la superficie de ataque para ingeniería social y configuraciones erróneas en la nube. Además, su ubicación en una zona costera expone sus operaciones físicas a desastres naturales que pueden interrumpir el suministro de efectivo exigido por las regulaciones financieras. Aunque la baja tasa de criminalidad local reduce la probabilidad de robo físico directo, una falla humana como dejar la caja fuerte abierta tendría un impacto catastrófico.

---

## 💡 Justificación de las Puntuaciones Clave

* **Prioridad Crítica (`9` — Compromiso de correo y Filtración de copias de seguridad):** Con 120 empleados y 20 trabajando de forma remota, el phishing es altamente probable (`3`). De igual forma, una base de datos de respaldo expuesta públicamente en internet es fácilmente detectable por escáneres automatizados (`3`). Ambos escenarios implican multas regulatorias graves y pérdida directa de fondos o datos de 2,200 clientes (`3`).
* **Prioridad Alta (`6` — Cifrado deficiente):** Si un atacante logra acceder a la red, el cifrado débil facilita la exposición de las cuentas individuales y comerciales (`3`), aunque requiere una intrusión previa (`2`).
* **Prioridad Moderada (`4` — Desastres naturales):** Al estar en una zona costera, los eventos climáticos tienen una probabilidad moderada (`2`) y podrían afectar el cumplimiento diario de efectivo ante la Reserva Federal (`2`).
* **Prioridad Baja (`3` — Caja fuerte sin llave):** Dado que el banco se encuentra en una zona con baja delincuencia y controles de acceso internos, la probabilidad de que un intruso físico aproveche un descuido puntual es baja (`1`), pero la pérdida de efectivo sería catastrófica (`3`).
