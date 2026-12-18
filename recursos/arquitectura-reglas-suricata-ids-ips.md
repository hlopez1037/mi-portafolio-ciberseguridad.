# 🛡️ Detección y Prevención de Intrusiones (IDS/IPS/NSM) con Suricata

## 📋 Resumen Ejecutivo
En una arquitectura de defensa en profundidad, la visibilidad del tráfico de red y la capacidad de detectar o bloquear comportamientos maliciosos en tiempo real son pilares fundamentales. Este documento técnico analiza la arquitectura operativa de **Suricata**, la anatomía de sus reglas de detección basadas en firmas, la gestión de sus archivos de configuración y registro (`eve.json` y `fast.log`), así como su impacto directo en la auditoría de controles y el cumplimiento normativo (GRC).

**Tecnologías y Estándares Clave:**
* **Motor de Seguridad:** Suricata (IDS / IPS / NSM de código abierto)
* **Formatos de Configuración y Logs:** YAML (`suricata.yaml`), JSON (`eve.json`), Texto estructurado (`fast.log`)
* **Enfoque Operativo:** Detección basada en firmas, correlación por `flow_id`, reducción de falsos positivos y evaluación de controles técnicos.

---

## ⚙️ Modos de Operación de Suricata

Suricata actúa como un motor multifunción capaz de desempeñar tres roles críticos dentro de la infraestructura de red:

| Modo Operativo | Función Principal | Naturaleza del Control | Caso de Uso en Seguridad |
| :--- | :--- | :--- | :--- |
| **IDS** (*Intrusion Detection System*) | Monitorea el tráfico (red o host) y genera alertas ante patrones sospechosos sin interrumpir el flujo. | **Detectivo** | Visibilidad pasiva, monitoreo inicial en producción sin riesgo de latencia o bloqueo accidental. |
| **IPS** (*Intrusion Prevention System*) | Inspecciona el tráfico en línea (*inline*) y bloquea o descarta paquetes maliciosos en tiempo real. | **Preventivo** | Mitigación activa de exploits, malware o escaneos no autorizados en el perímetro. |
| **NSM** (*Network Security Monitoring*) | Captura tráfico completo o condicional y genera metadatos detallados de protocolos de red. | **Forense / Investigativo** | Respuesta a incidentes, caza de amenazas (*Threat Hunting*) y validación de reglas. |

---

## 🧩 Anatomía y Lógica de Evaluación de Reglas (Firmas)

En Suricata, las **reglas o firmas** definen qué patrones de tráfico deben identificarse. Toda firma se estructura en tres bloques obligatorios:

```text
alert http $HOME_NET any -> $EXTERNAL_NET any (msg:"Posible Exfiltracion HTTP sospechosa"; content:"POST"; http_method; sid:1000001; rev:1;)
```

1. **Acción (`alert`):** Define el veredicto que ejecutará Suricata cuando un paquete coincida con la firma (`pass`, `drop`, `reject` o `alert`).
2. **Encabezado (`http $HOME_NET any -> $EXTERNAL_NET any`):** Especifica el protocolo (`http`, `tcp`, `udp`, `ip`), las direcciones IP de origen y destino, los puertos y la dirección del flujo (`->` unidireccional o `<>` bidireccional).
3. **Opciones de Regla (`(msg:...; sid:1000001; rev:1;)`):** Contienen la lógica de inspección profunda (cadenas de texto `content`, metadatos, identificador único `sid` y revisión `rev`). **El orden de estas opciones es estricto y altera la evaluación lógica de la firma.**

### Orden Predeterminado de Evaluación de Acciones
Cuando un mismo paquete coincide con múltiples firmas que tienen acciones contradictorias, Suricata aplica por defecto la siguiente jerarquía de prioridad:

```text
1. pass (Aprobar)  ➔  2. drop (Descartar)  ➔  3. reject (Rechazar)  ➔  4. alert (Alertar)
```

---

## 📂 Archivos Críticos de Configuración y Registro

### 1. Configuración Principal (`suricata.yaml`)
Define las variables de red (como `$HOME_NET` y `$EXTERNAL_NET`), las interfaces de escucha, las rutas de los archivos de reglas y los parámetros de rendimiento del motor.

### 2. Comparativa de Archivos de Salida (Logs)

| Archivo de Registro | Formato | Nivel de Detalle | Uso Recomendado en Operaciones SOC |
| :--- | :--- | :--- | :--- |
| **`eve.json`** | JSON | **Alto** (Metadatos completos de red, alertas, DNS, HTTP, TLS y el identificador **`flow_id`**). | **Estándar recomendado.** Ideal para ingesta en SIEM, correlación de eventos y análisis forense profundo. |
| **`fast.log`** | Texto plano | **Básico** (Marca de tiempo, SID, mensaje breve, IPs y puertos). | Monitoreo rápido en consola o entornos legados; insuficiente para investigaciones complejas. |

> **Valor del `flow_id`:** Este identificador único presente en `eve.json` permite agrupar todas las alertas y registros de protocolos asociados a una misma sesión de red, acelerando la reconstrucción de incidentes.

---

## 🛡️ Perspectiva de Auditoría, Control Interno y GRC

Desde la óptica de **Gobierno, Riesgo y Cumplimiento (GRC)** y auditoría de seguridad de la información, la implementación de Suricata aporta evidencia clave para el cumplimiento de marcos internacionales (como **ISO/IEC 27001**, **NIST CSF** y **PCI-DSS**):

1. **Trazabilidad y Evidencia Auditables (`eve.json`):** El registro estructurado en formato JSON con `flow_id` satisface los requisitos de auditoría sobre monitoreo continuo, retención de registros de seguridad y capacidad de reconstrucción forense tras un incidente.
2. **Gestión del Riesgo Operativo (IDS vs. IPS):** Antes de habilitar el modo preventivo (`IPS` con acciones `drop`/`reject`) en entornos críticos de producción, se debe exigir un período de prueba en modo pasivo (`IDS` con acción `alert`) y ajuste de reglas personalizadas (*tuning*). Esto mitiga el riesgo de interrupción del negocio causado por falsos positivos.
3. **Control de Cambios en Configuración (`suricata.yaml`):** Dado que una modificación no autorizada en el orden de evaluación de reglas (por ejemplo, insertar una regla `pass` amplia) puede anular controles de bloqueo (`drop`), los archivos `suricata.yaml` y los repositorios de firmas deben estar sujetos a control de versiones, revisión de pares y monitoreo de integridad de archivos (FIM).
