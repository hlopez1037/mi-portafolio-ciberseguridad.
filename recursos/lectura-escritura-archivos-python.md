# 📂 Lectura y Escritura de Archivos de Registro (Logs) en Python

## 📋 Resumen Ejecutivo
En operaciones de seguridad (SOC) y auditoría de sistemas, la evidencia digital y los registros de eventos (*logs*) residen en archivos dentro del sistema. Python permite automatizar el acceso, lectura, actualización y generación de archivos de registro mediante la gestión segura de recursos con la sentencia **`with open()`**, evitando corrupción de datos o fugas de memoria al garantizar el cierre automático de los archivos tras su procesamiento.

**Conceptos Técnicos Implementados:**
* **Gestor de Contexto (`with ... as`):** Abre el archivo, gestiona excepciones y lo cierra automáticamente al finalizar el bloque indentado.
* **Función `open(ruta, modo)`:** Soporta rutas relativas (mismo directorio) o absolutas (`/home/analyst/logs/access_log.txt`) junto con modos de operación (`"r"`, `"w"`, `"a"`).
* **Métodos de E/S:** `.read()` para extraer el contenido como cadena de texto manipulable y `.write()` para registrar nuevos eventos o reportes.

---

## 🛠️ Modos de Apertura de Archivos en Seguridad

| Modo | Nombre | Comportamiento | Caso de Uso en Ciberseguridad / GRC |
|---|---|---|---|
| **`"r"`** | *Read* (Lectura) | Abre el archivo solo para lectura (falla si no existe). | Analizar registros históricos (`update_log.txt`, `access_log.txt`) en busca de anomalías. |
| **`"w"`** | *Write* (Escritura) | Crea un archivo nuevo o **sobrescribe** por completo uno existente. | Generar reportes limpios de auditoría o reemplazar listas de control de acceso (Allowlists). |
| **`"a"`** | *Append* (Anexar) | Agrega contenido **al final** del archivo sin borrar el historial previo. | Registrar nuevos eventos de inicio de sesión o alertas en tiempo real manteniendo la trazabilidad. |

---

## 💻 Código Fuente (`gestor_logs_seguridad.py`)

```python
"""
Script: Gestor Seguro de Lectura y Escritura de Logs en Python
Autor: [Tu Nombre]
Descripción: Automatización de creación, actualización (append) y lectura de 
             registros de acceso utilizando el gestor de contexto 'with open()'.
"""

def inicializar_log_accesos(ruta_archivo):
    """
    Crea (o reinicia) un archivo de registro con encabezados estándar CSV
    utilizando el modo de escritura ('w').
    """
    encabezado = "usuario,direccion_ip,hora,acceso_exitoso\n"
    with open(ruta_archivo, "w", encoding="utf-8") as archivo:
        archivo.write(encabezado)
    print(f"[INIT] Archivo de registro inicializado en: {ruta_archivo}")

def registrar_evento_acceso(ruta_archivo, registro_csv):
    """
    Añade una nueva línea de evento al final del archivo existente
    utilizando el modo anexar ('a') para preservar la integridad del historial.
    """
    with open(ruta_archivo, "a", encoding="utf-8") as archivo:
        archivo.write(registro_csv + "\n")
    print(f"[APPEND] Evento registrado -> {registro_csv}")

def auditar_log_completo(ruta_archivo, ip_sospechosa):
    """
    Lee el archivo completo como una cadena de texto ('r' + .read())
    y verifica la presencia de una dirección IP marcada.
    """
    print(f"\n[LECTURA] Analizando contenido de '{ruta_archivo}'...")
    with open(ruta_archivo, "r", encoding="utf-8") as archivo:
        contenido_log = archivo.read()

    print("--- Contenido Actual del Log ---")
    print(contenido_log.strip())
    print("--------------------------------")

    if ip_sospechosa in contenido_log:
        indice = contenido_log.index(ip_sospechosa)
        print(f"[ALERTA] IP sospechosa '{ip_sospechosa}' detectada (inicia en carácter {indice}).")
    else:
        print(f"[OK] No se encontraron registros asociados a '{ip_sospechosa}'.")

if __name__ == "__main__":
    archivo_log = "access_log.txt"

    # 1. Crear archivo base con modo 'w'
    inicializar_log_accesos(archivo_log)

    # 2. Agregar eventos de conexión con modo 'a' sin sobrescribir
    registrar_evento_acceso(archivo_log, "elarson,192.168.140.81,08:15:10,True")
    registrar_evento_acceso(archivo_log, "jrafael,192.168.243.140,04:56:27,True")
    registrar_evento_acceso(archivo_log, "tshah,10.0.0.15,09:02:44,False")

    # 3. Leer el log completo con modo 'r' y auditar actividad fuera de horario
    auditar_log_completo(archivo_log, "192.168.243.140")
```

---

## 🛡️ Valor para Auditoría de TI y Operaciones (GRC / SOC)
* **Integridad de Registros:** El uso correcto del modo `"a"` (*append*) evita sobrescribir accidentalmente evidencia histórica durante investigaciones forenses.
* **Prevención de Pérdida de Datos:** Emplear `with open()` asegura que el búfer de escritura se vacíe y cierre correctamente incluso si ocurre un error durante la ejecución del script.
