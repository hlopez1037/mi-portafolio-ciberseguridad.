# 🤖 Evaluación de Riesgos y Gobernanza de Inteligencia Artificial (NIST AI RMF)

## 📋 Resumen Ejecutivo
La adopción acelerada de herramientas de Inteligencia Artificial Generativa (GenAI) en entornos corporativos introduce riesgos emergentes de seguridad de la información, cumplimiento normativo y calidad operativa. Este proyecto aplica el marco **NIST AI Risk Management Framework (AI RMF 1.0)** e **ISO/IEC 42001** para auditar e implementar controles sobre el uso empresarial de modelos de lenguaje (LLM).

---

## 🎯 Funciones de Gobernanza Evaluadas (NIST AI RMF)

```text
[ GOVERN (Gobernar) ] ──▶ Políticas de uso aceptable, roles y comité de supervisión de IA.
         │
[ MAP (Mapear) ]      ──▶ Inventario de herramientas IA, clasificación de datos y contexto de uso.
         │
[ MEASURE (Medir) ]   ──▶ Evaluación de fugas de datos (DLP), alucinaciones y sesgos en salidas.
         │
[ MANAGE (Gestionar) ]──▶ Controles técnicos de bloqueo, anonimización y monitoreo continuo.
```

---

## 📊 Matriz de Riesgos de Inteligencia Artificial y Controles

| Riesgo de IA Identificado | Impacto en Seguridad / Negocio | Control Preventivo / Detectivo Propuesto | Marco de Referencia |
|---|---|---|---|
| **Exposición de Datos Confidenciales (Shadow AI)** | Empleados ingresan código fuente, contratos o PII en herramientas públicas que entrenan modelos externos. | Implementar reglas **DLP (Data Loss Prevention)** en proxy/navegador para bloquear cargas a plataformas no aprobadas y habilitar entornos Enterprise con *Zero Data Retention*. | NIST AI RMF (Manage 2.2) / ISO 27001 |
| **Inyección de Prompts (*Prompt Injection*)** | Manipulación maliciosa de entradas en asistentes internos para eludir restricciones o exfiltrar contexto del sistema. | Aplicar validación y sanitización estricta de entradas, aislamiento de privilegios en conectores API y principio de mínimo privilegio en bases vectoriales (RAG). | OWASP Top 10 for LLM (LLM01) |
| **Alucinaciones y Errores en Toma de Decisiones** | Generación de información financiera o normativa inexacta utilizada sin verificación humana en auditorías o reportes. | Establecer política obligatoria de **Human-in-the-Loop (HITL)** exigiendo validación documental antes de aprobar entregables asistidos por IA. | NIST AI RMF (Measure 2.5) / ISO 42001 |
| **Falta de Trazabilidad y Auditoría** | Imposibilidad de reconstruir qué prompts o respuestas generaron una acción automatizada durante una revisión. | Activar registro centralizado de auditoría (*AI Audit Logs*) con retención mínima de 1 año en el SIEM corporativo. | SOC 2 (CC7.2) / NIST AI RMF (Govern 1.5) |

---

## 💡 Conclusión de Auditoría
Un programa efectivo de **Gobernanza de IA** no bloquea la innovación, sino que habilita su adopción segura mediante **inventarios claros, entornos empresariales aislados, controles DLP y supervisión humana obligatoria**.
