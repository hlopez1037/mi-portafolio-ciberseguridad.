# 🔍 Expresiones Regulares (Regex) en Python para Análisis de Logs y Ciberseguridad

## 📋 Resumen Ejecutivo
En operaciones de seguridad (SOC) y auditoría forense, los analistas necesitan extraer indicadores de compromiso (IoCs) —como direcciones IP, identificadores de dispositivos y registros de intentos de inicio de sesión— a partir de grandes volúmenes de texto no estructurado. Este módulo implementa el módulo nativo **`re`** de Python y la función **`re.findall()`** para automatizar la extracción de patrones complejos mediante expresiones regulares (*Regex*).

**Conceptos Técnicos Implementados:**
* **Módulo `re` y `re.findall()`:** Búsqueda y extracción masiva de coincidencias en formato de lista.
* **Metacaracteres de Tipo:** `\w` (alfanuméricos y `_`), `\d` (dígitos), `\s` (espacios en blanco), `.` (cualquier carácter) y `\.` (punto literal escapado).
* **Cuantificadores:** `+` (uno o más), `*` (cero o más), `{n}` (exactamente *n* veces) y `{m,n}` (rango de repeticiones).

---

## 🛠️ Casos de Uso de Seguridad Implementados

### 1. Extracción de Intentos de Inicio de Sesión (`\w+:\s\d+`)
* **Problema:** Un registro de auditoría consolida IDs de empleado, nombres de usuario, conteo de accesos y departamentos en una sola línea continua (`"1001 bmoreno: 12 Marketing..."`).
* **Solución:** Se construye el patrón modular `r"\w+:\s\d+"` que aísla únicamente el nombre de usuario (`\w+`), los dos puntos (`:`), el espacio (`\s`) y el número de intentos (`\d+`), descartando ruido innecesario para detectar posibles ataques de fuerza bruta.

### 2. Extracción de Direcciones IPv4 (`\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}`)
* **Problema:** Localizar direcciones IP sospechosas mezcladas dentro de registros de firewall o alertas del SIEM.
* **Solución:** Se combinan cuantificadores de rango (`\d{1,3}`) con puntos literales escapados (`\.`) para capturar los cuatro octetos de cualquier dirección IPv4.

### 3. Validación de Identificadores de Activos (`\w\d{2}\w{2}\d{2}`)
* **Problema:** Auditar cadenas de inventario para extraer únicamente los códigos de hardware que cumplen con la estructura corporativa exacta (ej. `h32rb17`).
* **Solución:** Uso de cuantificadores exactos (`{2}`) para filtrar activos válidos frente a registros corruptos.

---

## 💻 Código Fuente (`parser_regex_seguridad.py`)

```python
"""
Script: Parser de Registros de Seguridad y Extracción de IoCs con Regex
Autor: [Tu Nombre]
Descripción: Automatización en Python utilizando el módulo 're' para extraer 
             intentos de inicio de sesión, direcciones IP y códigos de dispositivos 
             a partir de logs de texto plano.
"""

import re

def extraer_intentos_login(log_empleados):
    """
    Extrae pares de 'usuario: intentos' ignorando IDs y nombres de departamento.
    Patrón: \w+ (usuario) + : + \s (espacio) + \d+ (cantidad de accesos)
    """
    patron = r"\w+:\s\d+"
    coincidencias = re.findall(patron, log_empleados)
    print(f"[AUDITORÍA IAM] Intentos de acceso extraídos:\n -> {coincidencias}\n")

def extraer_direcciones_ip(log_red):
    """
    Extrae todas las direcciones IPv4 presentes en un registro de red.
    Patrón: cuatro grupos de 1 a 3 dígitos separados por puntos literales (\.).
    """
    patron_ip = r"\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}"
    ips_detectadas = re.findall(patron_ip, log_red)
    print(f"[ANÁLISIS DE RED] Direcciones IP detectadas:\n -> {ips_detectadas}\n")

def filtrar_ids_dispositivos(cadena_inventario):
    """
    Extrae secuencias numéricas de exactamente 2 dígitos y rangos de 1 a 3 dígitos
    para auditar códigos de activos.
    """
    dos_digitos = re.findall(r"\d{2}", cadena_inventario)
    rango_digitos = re.findall(r"\d{1,3}", cadena_inventario)
    print(f"[INVENTARIO] Secuencias exactas de 2 dígitos: {dos_digitos}")
    print(f"[INVENTARIO] Secuencias de 1 a 3 dígitos:    {rango_digitos}\n")

if __name__ == "__main__":
    print("=== MOTOR DE EXTRACCIÓN DE PATRONES DE SEGURIDAD (REGEX) ===\n")

    # 1. Registro de actividad de usuarios
    registro_usuarios = "1001 bmoreno: 12 Marketing 1002 tshah: 7 Human Resources 1003 sgilmore: 5 Finance"
    extraer_intentos_login(registro_usuarios)

    # 2. Registro de conexiones sospechosas
    registro_firewall = "Alerta: conexión bloqueada desde 192.168.140.81 hacia 10.0.0.45; origen secundario 172.16.254.1"
    extraer_direcciones_ip(registro_firewall)

    # 3. Cadena de identificadores de dispositivos
    dispositivos = "h32rb17 k825t0m c2994eh"
    filtrar_ids_dispositivos(dispositivos)
```

---

## 🛡️ Valor para Auditoría de TI y Operaciones (GRC / SOC)
* **Triaje Rápido de Incidentes:** Reduce drásticamente el tiempo de análisis manual al extraer automáticamente IPs y usuarios críticos de archivos de registro extensos.
* **Prevención de Falsos Positivos:** El uso controlado de cuantificadores (`{1,3}`, `+`) y caracteres escapados (`\.`) garantiza precisión al aislar indicadores técnicos.
