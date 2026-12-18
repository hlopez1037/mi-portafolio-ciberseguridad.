# 🛡️ Detección de Intrusiones y Análisis de Alertas con Suricata y jq

## 📋 Resumen Ejecutivo
En esta práctica de laboratorio se configuró y ejecutó **Suricata** (IDS/IPS/NSM) en un entorno Linux para auditar tráfico de red capturado (`sample.pcap`) mediante reglas personalizadas (`custom.rules`). Se analizó la sintaxis de las firmas de detección, se validó la generación de alertas en `/var/log/suricata/fast.log` y se realizó una extracción forense de metadatos estructurados en **`eve.json`** utilizando el procesador de línea de comandos **`jq`** para correlacionar sesiones mediante `flow_id`.

**Herramientas y Tecnologías:**
* **Motor IDS/IPS:** Suricata (`-r`, `-S`, `-k none`)
* **Procesamiento de Logs:** `jq`, `cat`, `less`
* **Formatos Analizados:** Reglas Suricata (`.rules`), Captura de paquetes (`.pcap`), JSON (`eve.json`), Texto plano (`fast.log`)
* **Habilidades Clave:** Anatomía de firmas IDS, validación de reglas, análisis de telemetría JSON y correlación de flujos de red.

---

## 🎯 Objetivos del Laboratorio
1. Analizar la estructura lógica (acción, encabezado y opciones) de una regla personalizada de Suricata (`custom.rules`).
2. Ejecutar Suricata en modo de prueba contra un archivo de captura de red (`sample.pcap`) para validar la activación de alertas.
3. Comparar el formato legado `fast.log` frente al estándar estructurado `eve.json`.
4. Utilizar consultas avanzadas con **`jq`** para extraer campos críticos y correlacionar eventos de una misma sesión usando **`flow_id`**.

---

## 🛠️ Metodología y Ejecución Técnica

### 1. Inspección de la Regla Personalizada (`custom.rules`)
Se examinó la firma almacenada en `/home/analyst/custom.rules`:
```bash
cat custom.rules
```
**Regla analizada:**
```text
alert http $HOME_NET any -> $EXTERNAL_NET any (msg:"GET on wire"; flow:established,to_server; content:"GET"; http_method; sid:12345; rev:3;)
```
* **Desglose técnico:**
  * **Acción (`alert`):** Genera una alerta cuando el paquete cumple todas las condiciones.
  * **Encabezado (`http $HOME_NET any -> $EXTERNAL_NET any`):** Monitorea tráfico HTTP saliente desde la subred interna (`$HOME_NET` = `172.21.224.0/20`) desde cualquier puerto hacia cualquier destino externo.
  * **Opciones de regla:**
    * `msg:"GET on wire"`: Etiqueta descriptiva de la alerta.
    * `flow:established,to_server`: Evalúa únicamente conexiones TCP establecidas enviadas del cliente al servidor.
    * `content:"GET"; http_method;`: Inspecciona la presencia del método HTTP `GET`.
    * `sid:12345; rev:3;`: Identificador único de firma (`12345`) y versión de revisión (`3`).

### 2. Ejecución de Suricata y Validación en `fast.log`
Tras verificar que `/var/log/suricata` estaba vacío, se ejecutó Suricata contra la captura de red desactivando la validación de sumas de verificación (`-k none`, buena práctica al analizar archivos `.pcap` de prueba):
```bash
ls -l /var/log/suricata
sudo suricata -r sample.pcap -S custom.rules -k none
cat /var/log/suricata/fast.log
```
**Salida de alertas generadas en `fast.log`:**
```text
11/23/2022-12:38:34.624866  [**] [1:12345:3] GET on wire [**] [Classification: (null)] [Priority: 3] {TCP} 172.21.224.2:49652 -> 142.250.1.139:80
11/23/2022-12:38:58.958203  [**] [1:12345:3] GET on wire [**] [Classification: (null)] [Priority: 3] {TCP} 172.21.224.2:58494 -> 142.250.1.139:80
```
* **Hallazgo:** La regla `1:12345:3` se activó correctamente al detectar peticiones HTTP `GET` salientes desde el host interno `172.21.224.2` hacia los servidores externos en el puerto `80`.

### 3. Análisis Forense de `eve.json` con `jq`
Dado que `fast.log` ofrece información limitada y se considera legado para investigaciones complejas, se analizó el archivo estándar **`/var/log/suricata/eve.json`** utilizando `jq`:

```bash
# Visualización estructurada y paginada
jq . /var/log/suricata/eve.json | less

# Extracción compacta de campos clave de telemetría
jq -c "[.timestamp,.flow_id,.alert.signature,.proto,.dest_ip]" /var/log/suricata/eve.json
```
**Resultado extraído:**
```json
["2022-11-23T12:38:34.624866+0000",14500150016149,"GET on wire","TCP","142.250.1.139"]
["2022-11-23T12:38:58.958203+0000",1647223379236084,"GET on wire","TCP","142.250.1.102"]
```
* **Métricas identificadas:** Gravedad (`severity`) de nivel **`3`**, firma `"GET on wire"`, protocolo `TCP` e IPs de destino `142.250.1.139` y `142.250.1.102`.

Finalmente, se aisló todo el contexto de red asociado a una misma sesión utilizando el identificador único **`flow_id`**:
```bash
jq "select(.flow_id==14500150016149)" /var/log/suricata/eve.json
```

---

## 🛡️ Perspectiva de Auditoría, Control Interno y GRC

Desde la visión de **Gobierno, Riesgo y Cumplimiento (GRC)** y auditoría de seguridad informática, este flujo de trabajo aporta controles clave:

1. **Pruebas Pre-Producción y Control de Calidad (QA):** Validar reglas personalizadas contra archivos `.pcap` controlados antes de desplegarlas en producción evita falsos positivos masivos y previene interrupciones operativas si el motor opera en modo IPS (`drop`/`reject`).
2. **Estándares de Registro para Auditoría y SIEM (`eve.json` vs. `fast.log`):** Mientras `fast.log` sirve únicamente para verificaciones rápidas de calidad, `eve.json` cumple con los requisitos modernos de auditoría y cumplimiento (ISO/IEC 27001, PCI-DSS) al proporcionar marcas de tiempo en UTC, severidad, metadatos completos y correlación por `flow_id` listos para ingesta en SIEM.
3. **Gobernanza de Firmas (`sid` y `rev`):** El uso estricto de identificadores únicos (`sid`) y números de revisión (`rev`) en reglas personalizadas permite mantener trazabilidad y control de versiones sobre las políticas de detección de la organización.
