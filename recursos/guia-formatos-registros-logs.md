# 📊 Guía Técnica de Interpretación de Formatos de Registro (Logs) para Análisis SOC

## 📋 Resumen Ejecutivo
En operaciones de seguridad (SOC) y auditoría técnica, los eventos provienen de múltiples fuentes heterogéneas (servidores Linux/Windows, aplicaciones web, entornos cloud, firewalls e IPS). Dado que no existe un formato único universal, un analista debe dominar la estructura sintáctica de los principales estándares de registro para extraer indicadores clave de compromiso (IoCs), reconstruir líneas de tiempo y normalizar datos en herramientas SIEM.

Este documento sintetiza la anatomía y el análisis práctico de los cinco formatos fundamentales de registro: **JSON**, **Syslog**, **XML**, **CSV** y **CEF**.

---

## 🗂️ Comparativa Rápida de Formatos de Registro

| Formato | Uso Principal / Entorno | Estructura Base | Ventaja Clave para el Analista |
| :--- | :--- | :--- | :--- |
| **JSON** | Aplicaciones web, APIs, Cloud (AWS/GCP/Azure) | Pares `"clave": valor`, llaves `{}` y corchetes `[]` | Altamente legible, jerárquico y nativo para ingesta moderna en SIEM. |
| **Syslog** | Sistemas Unix/Linux y dispositivos de red | Encabezado + Datos estructurados `[]` + Mensaje | Estándar nativo para centralización de logs (Puertos UDP/TCP `514` y TLS `6514`). |
| **XML** | Registros de eventos de Windows (*Event Viewer*) | Etiquetas `<tag>`, elementos raíz/hijo y atributos | Estructura estricta ideal para auditar eventos críticos de Active Directory y endpoints Windows. |
| **CSV** | Exportaciones de firewalls, IPS y escáneres | Valores delimitados por comas `,` | Ligero y fácil de procesar en hojas de cálculo o scripts de Python/Bash. |
| **CEF** | Soluciones de seguridad (IDS/IPS, WAF, SIEM) | Campos separados por `|` + Extensiones `clave=valor` | Diseñado específicamente para interoperabilidad y correlación rápida de alertas de seguridad. |

---

## 🔍 Anatomía Detallada y Ejemplos Prácticos

### 1. JSON (JavaScript Object Notation)
Formato ligero basado en texto utilizado ampliamente en servicios web e infraestructura en la nube.
* **Componentes:** Pares `"clave": valor`, objetos encerrados en `{}` (agrupan propiedades), matrices en `[]` (listas ordenadas) y cadenas entre comillas dobles `""` (los valores numéricos no llevan comillas).

```json
{
  "Alerta": "Malware",
  "Código de alerta": 1090,
  "Gravedad": 10,
  "Usuario": {
    "id": "1234",
    "nombre": "usuario",
    "rol": "ingeniero"
  },
  "Grupos": ["Administradores", "Usuarios", "Ingeniería"]
}
```

---

### 2. Syslog
Estándar nativo de sistemas Unix/Linux que opera como protocolo de transporte (puerto `514` en texto plano, `6514` cifrado con TLS), servicio de reenvío y formato de registro.

```text
<236>1 2022-03-21T01:11:11.003Z virtual.machine.com evntslog - ID01 [user@32473 iut="1" eventSource="Application" eventID="9999"] ¡Esta es una entrada de registro!
```
* **Desglose de campos:**
  * **Prioridad (`<236>`):** Indica la urgencia del evento (a menor número, mayor criticidad).
  * **Encabezado:** Marca de tiempo en formato ISO 8601 UTC (`2022-03-21T01:11:11.003Z`), host origen (`virtual.machine.com`), aplicación (`evntslog`) e ID del mensaje (`ID01`).
  * **Datos estructurados (`[...]`):** Metadatos adicionales en formato clave-valor (`eventID="9999"`).
  * **Mensaje:** Descripción legible del evento ocurrido.

---

### 3. XML (Extensible Markup Language)
Formato nativo de los registros de seguridad de **Windows** (*Windows Event Logs*). Organiza la información jerárquicamente mediante etiquetas de apertura y cierre.

```xml
<Event>
  <EventID>4688</EventID>
  <Version>5</Version>
  <EventData>
    <Data Name='SubjectUserSid'>S-2-3-11-160321</Data>
    <Data Name='SubjectUserName'>JSMITH</Data>
    <Data Name='SubjectDomainName'>ADCOMP</Data>
    <Data Name='NewProcessId'>0x1404</Data>
  </EventData>
</Event>
```
* **Interpretación Forense:** En este ejemplo, el `EventID 4688` (creación de un nuevo proceso en Windows) permite identificar exactamente qué usuario (`JSMITH`) y dominio (`ADCOMP`) ejecutaron un proceso (`0x1404`).

---

### 4. CSV (Comma-Separated Values)
Almacena registros como texto plano separando cada columna con comas. Dado que muchas exportaciones omiten la fila de encabezados, el analista debe conocer el esquema del dispositivo origen.

```csv
2009-11-24T21:27:09.534255,ALERT,192.168.2.7,1041,xx250.50,80,TCP,ALLOWED,1:2001999:9,"ET MALWARE BTGrab.com Spyware Descargando Anuncios",1
```
* **Extracción de datos:** Fecha/hora, tipo (`ALERT`), IP/puerto origen (`192.168.2.7:1041`), IP/puerto destino (`xx250.50:80`), protocolo (`TCP`), acción (`ALLOWED`) y firma de detección de spyware.

---

### 5. CEF (Common Event Format)
Estándar abierto creado para facilitar la normalización de eventos de seguridad hacia plataformas SIEM. Utiliza barras verticales (`|`) para los campos obligatorios del encabezado y pares `clave=valor` para las extensiones.

```text
Sep 29 08:26:10 host CEF:1|Seguridad|threatmanager|1.0|100|gusano detenido correctamente|10|src=10.0.0.2 dst=2.1.2.2 spt=1232
```
* **Estructura estándar:** `CEF:Versión|Proveedor|Producto|VersiónDispositivo|ID_Firma|Nombre|Gravedad|Extensión`
* **Interpretación:** El producto `threatmanager` bloqueó la propagación de un gusano (Gravedad `10`) desde el host interno `10.0.0.2` (puerto `1232`) hacia la IP externa `2.1.2.2`.

---

## 🛡️ Perspectiva de Seguridad y Recomendaciones (Enfoque SOC / Auditoría)
1. **Cifrado de Logs en Tránsito:** Al configurar servidores Syslog, se debe exigir el uso del **puerto `6514` (Syslog sobre TLS)** en lugar del puerto `514` (UDP/texto plano) para evitar la interceptación o manipulación de registros sensibles durante su envío al SIEM.
2. **Normalización y Correlación:** Comprender la equivalencia entre campos (ej. `src` en CEF, `SubjectUserName` en XML, o direcciones IP posicionales en CSV) es fundamental para construir reglas de detección efectivas y evitar puntos ciegos durante una investigación.
3. **Sincronización Horaria (NTP / UTC):** Como se observa en los estándares Syslog y CSV, registrar marcas de tiempo en **UTC (`Z`)** sincronizadas mediante NTP es obligatorio para correlacionar eventos entre distintas zonas horarias y preservar la validez forense de los registros.
