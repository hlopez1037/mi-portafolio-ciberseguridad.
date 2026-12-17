# 🐧 Captura y Análisis de Tráfico de Red en Linux con tcpdump

## 📋 Resumen Ejecutivo
En esta práctica se utilizó la herramienta de línea de comandos **`tcpdump`** en un entorno Linux para identificar interfaces de red, capturar tráfico HTTP en tiempo real y almacenar paquetes en un archivo de evidencia (`capture.pcap`) para su posterior análisis forense. Se aplicaron buenas prácticas de seguridad operativa (OpSec) deshabilitando la resolución de nombres durante la investigación y se inspeccionaron los encabezados y la carga útil (*payload*) en formatos hexadecimal y ASCII.

**Herramientas y Tecnologías:**
* **Analizador CLI:** `tcpdump`, `ifconfig`
* **Generación de Tráfico:** `curl`
* **Protocolos y Capas:** IPv4, TCP, HTTP (Puerto 80), Ethernet
* **Habilidades Clave:** Reconocimiento de interfaces, captura selectiva en segundo plano, OpSec en análisis de red (`-nn`) e inspección Hex/ASCII.

---

## 🎯 Objetivos de la Investigación
1. Enumerar e identificar las interfaces de red activas en un sistema Linux.
2. Inspeccionar paquetes en tiempo real interpretando marcas de tiempo, direcciones, puertos y banderas TCP.
3. Capturar tráfico específico (puerto 80) en segundo plano y almacenarlo en formato `.pcap`.
4. Analizar encabezados y contenido de paquetes guardados aplicando medidas de seguridad operativa.

---

## 🛠️ Metodología y Comandos Ejecutados

### 1. Identificación de Interfaces de Red
Antes de iniciar la captura, se verificaron las interfaces disponibles en la máquina virtual para determinar el punto de escucha adecuado:
```bash
sudo ifconfig
sudo tcpdump -D
```
* **Resultado:** Se identificó la interfaz Ethernet **`eth0`** (activa y con tráfico) junto con la interfaz de bucle invertido (`lo`). El uso de `tcpdump -D` garantiza compatibilidad en sistemas modernos donde `ifconfig` no esté instalado por defecto.

### 2. Inspección de Tráfico en Tiempo Real
Se ejecutó una captura controlada de 5 paquetes con salida detallada (*verbose*) sobre la interfaz `eth0`:
```bash
sudo tcpdump -i eth0 -v -c5
```
* **Análisis de salida:** Se desglosaron los componentes clave de cada paquete: marca de tiempo, parámetros IPv4 (`ttl 64`, `proto TCP (6)`, longitud), flujo de comunicación (`origen.puerto > destino.puerto`) y banderas TCP como **`Flags [P.]`** (*Push* + *Acknowledge*), que indican transmisión activa de datos.

### 3. Captura Selectiva y Generación de Tráfico Web
Para aislar únicamente tráfico web HTTP sin generar ruido de resolución DNS, se inició `tcpdump` en segundo plano (`&`) y se generó una petición controlada con `curl`:
```bash
sudo tcpdump -i eth0 -nn -c9 port 80 -w capture.pcap &
curl opensource.google.com
ls -l capture.pcap
```
* **Parámetros críticos aplicados:**
  * `-nn`: Evita la resolución de nombres de host y puertos (práctica esencial de OpSec).
  * `port 80`: Filtra exclusivamente el tráfico HTTP.
  * `-w capture.pcap`: Guarda la captura en un archivo binario estándar compatible con herramientas gráficas como Wireshark.

### 4. Lectura Forense y Análisis Hexadecimal / ASCII
Finalmente, se leyó el archivo `capture.pcap` generado para auditar tanto los metadatos de red como el contenido transportado:

| Objetivo del Análisis | Comando Ejecutado | Hallazgo Técnico |
| :--- | :--- | :--- |
| Inspección detallada de encabezados | `sudo tcpdump -nn -r capture.pcap -v` | Se observó el inicio del *Three-Way Handshake* TCP (`Flags [S]` seguido de `Flags [S.]`) entre el cliente (`172.17.0.2:46498`) y el servidor (`146.75.38.132:80`). |
| Inspección profunda de carga útil | `sudo tcpdump -nn -r capture.pcap -X` | Extracción de los datos en formato **Hexadecimal y ASCII**, permitiendo auditar texto en claro dentro de la petición HTTP. |

---

## 🛡️ Perspectiva de Seguridad y Buenas Prácticas (OpSec / SOC)
Desde el enfoque de respuesta a incidentes y auditoría técnica:
1. **Seguridad Operativa durante Investigaciones (`-nn`):** Siempre se debe utilizar la bandera `-nn` al capturar o leer tráfico sospechoso. Si `tcpdump` intenta resolver nombres DNS de direcciones IP maliciosas, generará consultas DNS salientes que podrían alertar al atacante de que su infraestructura está siendo investigada.
2. **Integridad de Evidencia Digital:** Capturar tráfico directamente en servidores Linux mediante `tcpdump -w` permite preservar la evidencia en formato `.pcap` con mínima carga de CPU, facilitando su posterior traslado seguro a una estación de trabajo aislada para análisis profundo.
3. **Visibilidad en Texto Claro (`-X`):** La inspección en ASCII demuestra que cualquier tráfico sobre el puerto 80 expone encabezados y cargas útiles sin cifrar, reforzando la necesidad de auditar y exigir TLS/HTTPS en todos los servicios web corporativos.
