# 🔍 Análisis de Tráfico de Red e Inspección de Paquetes con Wireshark

## 📋 Resumen Ejecutivo
En esta práctica se realizó el análisis forense y de seguridad de un archivo de captura de paquetes de red (`sample.pcap`) utilizando **Wireshark**. El objetivo principal fue investigar una sesión de navegación web hacia un sitio externo, identificando las direcciones IP y MAC involucradas, los protocolos de red utilizados en cada capa del modelo OSI/TCP-IP y el contenido de la carga útil (*payload*) mediante filtros de visualización específicos.

**Herramientas y Tecnologías:**
* **Analizador de Protocolos:** Wireshark (GUI)
* **Protocolos Analizados:** ICMP, DNS (UDP/53), TCP, HTTP (TCP/80), IPv4, Ethernet II
* **Habilidades Clave:** Filtrado de tráfico, inspección de encabezados, resolución DNS y detección de cadenas en carga útil.

---

## 🎯 Objetivos de la Investigación
1. Explorar la estructura de las capturas de red y clasificar el tráfico mediante reglas de color y columnas de metadatos.
2. Inspeccionar las distintas capas de un paquete de red (Trama, Enlace de Datos, Red y Transporte).
3. Aplicar filtros de visualización (*Display Filters*) por dirección IP, dirección MAC, puertos y contenido de texto.
4. Reconstruir el flujo de comunicación desde la consulta DNS hasta la petición web HTTP.

---

## 🛠️ Metodología y Hallazgos Técnicos

### 1. Reconocimiento General e Identificación de Protocolos
Al cargar el archivo `sample.pcap`, se identificaron patrones de tráfico diferenciados por códigos de color (azul claro para DNS, verde claro para TCP/HTTP y rosa claro para ICMP):
* **Tráfico de diagnóstico:** Se localizaron paquetes con la descripción `"Solicitud de eco (ping)"`, confirmando el uso del protocolo **ICMP** para pruebas de conectividad.

### 2. Filtrado por Dirección IP e Inspección de Capas
Para aislar la comunicación con el servidor web externo, se aplicó el siguiente filtro:
```wireshark
ip.addr == 142.250.1.139
```
Al inspeccionar el primer paquete **TCP** de esta sesión, se desglosaron sus encabezados por capa:
* **Capa de Enlace (Ethernet II):** Identificación de direcciones MAC de origen y destino.
* **Capa de Red (IPv4):** Confirmación de las direcciones IP de origen y destino (`142.250.1.139`) y el protocolo encapsulado (`TCP`).
* **Capa de Transporte (TCP):** Se determinó que el **puerto de destino es el `80`**, correspondiente a una solicitud web **HTTP** sin cifrar, además de verificar las banderas TCP (*Flags*) para el control de la sesión.

### 3. Filtrado Granular por Origen, Destino y Dirección MAC
Se ejecutaron filtros específicos para segmentar la direccionalidad del tráfico y rastrear activos a nivel de hardware:

| Objetivo del Filtro | Sintaxis en Wireshark | Hallazgo Principal |
| :--- | :--- | :--- |
| Tráfico saliente desde el servidor | `ip.src == 142.250.1.139` | Aislamiento exclusivo de respuestas enviadas por el servidor externo. |
| Tráfico entrante hacia el servidor | `ip.dst == 142.250.1.139` | Aislamiento de solicitudes originadas por el cliente. |
| Tráfico asociado a interfaz física | `eth.addr == 42:01:ac:15:e0:02` | Se confirmó que el protocolo interno transportado en IPv4 era **TCP**. |

### 4. Análisis de Resolución de Nombres (DNS)
Para auditar cómo el sistema resolvió el dominio antes de establecer la conexión web, se filtró el puerto estándar de DNS:
```wireshark
udp.port == 53
```
* **Consulta (Query):** El cliente solicitó la resolución del dominio `opensource.google.com`.
* **Respuesta (Answer):** El servidor DNS respondió asociando el dominio `opensource.google.com` a la dirección IP **`142.250.1.139`**.

### 5. Inspección de Tráfico Web (TCP/80) y Búsqueda en Carga Útil (*Payload*)
Al filtrar el tráfico web estándar (`tcp.port == 80`), se detectó comunicación hacia la dirección de enlace local **`169.254.169.254`** (típica de servicios de metadatos en entornos cloud), obteniendo las siguientes métricas de encabezado:
* **Longitud de la trama (*Frame*):** 54 bytes
* **Longitud del encabezado IPv4:** 20 bytes
* **Tiempo de Vida (*TTL*):** 64 saltos

Finalmente, para buscar indicadores específicos dentro de los datos transmitidos, se aplicó un filtro de inspección profunda de texto:
```wireshark
tcp contains "curl"
```
Este filtro permitió identificar de inmediato las peticiones HTTP generadas mediante la herramienta de línea de comandos **`curl`**, demostrando cómo detectar agentes de usuario (*User-Agents*) o scripts automatizados en la red.

---

## 🛡️ Perspectiva de Seguridad y Recomendaciones (Enfoque GRC / SOC)
Desde el punto de vista de la auditoría de seguridad y monitoreo continuo:
1. **Riesgo de Tráfico en Texto Claro (HTTP - Puerto 80):** Las comunicaciones observadas en el puerto 80 viajan sin cifrado, exponiendo encabezados, parámetros y agentes de usuario (`curl`) a posibles ataques de interceptación (*Man-in-the-Middle*). **Recomendación:** Forzar el uso de **HTTPS (TLS 1.2/1.3)** en el puerto 443 mediante redirección estricta y políticas HSTS.
2. **Protección de Metadatos en la Nube (`169.254.169.254`):** El acceso a direcciones de metadatos de instancia debe estar estrictamente controlado para evitar ataques de falsificación de solicitudes del lado del servidor (**SSRF**). **Recomendación:** Exigir el uso de **IMDSv2** (basado en tokens de sesión) y restringir el acceso a nivel de firewall local.
3. **Detección de Herramientas CLI en Red:** La identificación de cadenas como `"curl"` en tráfico saliente o interno es un indicador útil para analistas SOC al detectar posibles descargas automatizadas de scripts o actividad anómala si no corresponde a tareas administrativas autorizadas.
