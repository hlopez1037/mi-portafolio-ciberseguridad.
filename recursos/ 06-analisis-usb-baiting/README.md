# 🔌 Caso Práctico 06: Análisis de Riesgos y Ataques de Señuelo USB (*USB Baiting*)

Análisis forense preventivo y evaluación de controles de seguridad frente a dispositivos extraíbles no verificados, realizado como proyecto práctico del **Certificado de Ciberseguridad de Google**.

---

## 📋 Escenario del Incidente
Como miembro del equipo de seguridad del **Hospital Retórico**, se encontró una memoria USB con el logotipo institucional en el suelo del estacionamiento. Siguiendo los protocolos de manejo seguro de evidencia, el dispositivo no se conectó a la red corporativa, sino que fue analizado en una **estación de trabajo aislada mediante software de virtualización (sandbox)**.

---

## 🔍 Hallazgos del Análisis (*Contents*)
Al inspeccionar el directorio de la unidad, se detectó una mezcla crítica de información personal y corporativa:
* **Archivos Personales:** Carpetas de fotografías familiares (`Family photos`, `Pet pics`) y planificación de eventos privados (`Event list.gslides`, `Vacation ideas.gdoc`).
* **Archivos Corporativos y PII:** Documentación interna del hospital con Información Personal Identificable (PII), incluyendo horarios operativos (`Shift schedules.gsheet`), presupuestos de personal (`Employee budget.gsheet`), currículums (`Resume.gdoc`) y cartas de contratación (`New hire letter.gdoc`).

---

## 🧠 Mentalidad del Atacante (*Attacker Mindset*)
Un actor malicioso que encontrara o fabricara este dispositivo podría explotar los hallazgos mediante tres vectores:
1. **Ingeniería Social y *Spear-Phishing*:** Utilizar los nombres, correos y cargos laborales para diseñar ataques de suplantación altamente creíbles dirigidos al personal o a sus colegas de Recursos Humanos.
2. **Intrusión Física:** Analizar la hoja de turnos (`Shift schedules`) para identificar horarios con menor supervisión en el hospital y planificar accesos físicos no autorizados.
3. **Ataque de Señuelo (*USB Baiting*):** Si el dispositivo fue dejado deliberadamente por un atacante, los archivos personales funcionan como distracción mientras un *payload* oculto ejecuta código malicioso en segundo plano.

---

## 🛡️ Evaluación de Riesgos y Controles de Mitigación (*Risk Analysis*)

| Tipo de Control | Medida Recomendada | Objetivo de Seguridad |
| :--- | :--- | :--- |
| **Técnico** | Bloqueo de puertos USB mediante políticas de *Endpoint* (DLP) y cifrado obligatorio en unidades aprobadas. | Prevenir la ejecución automática de *ransomware*, troyanos o puertas traseras y proteger datos ante extravíos. |
| **Operativo** | Uso exclusivo de estaciones aisladas (*sandboxes* virtuales sin conexión de red) para inspeccionar medios desconocidos. | Contener infecciones potenciales sin comprometer la infraestructura crítica del hospital. |
| **Administrativo** | Capacitación periódica en concientización (*Security Awareness*) y política estricta de separación de dispositivos personales y laborales (guía CISA). | Reducir el error humano y evitar que los empleados conecten unidades encontradas o mezclen PII corporativa con datos privados. |
