# 🐍 Manipulación y Validación de Cadenas de Texto en Python para Ciberseguridad

## 📋 Resumen Ejecutivo
En operaciones de seguridad (SOC) y auditoría de sistemas, gran parte de los datos críticos —como direcciones IP, identificadores de activos, nombres de usuario y registros de eventos (*logs*)— se procesan como **cadenas de texto (*strings*)**. Este proyecto implementa un script en Python diseñado para automatizar la validación de estándares de inventario de dispositivos, normalizar atributos de control de acceso y extraer información clave de registros textuales.

**Tecnologías y Conceptos Aplicados:**
* **Lenguaje:** Python 3
* **Funciones Nativas:** `str()`, `len()`
* **Métodos de Cadena:** `.upper()`, `.lower()`, `.index()`
* **Técnicas:** Indexación positiva/negativa y segmentación de cadenas (*slicing*).

---

## 🛠️ Casos de Uso Implementados en el Código

### 1. Validación de Estándares de Inventario (`str()` y `len()`)
* **Problema:** Los sistemas de registro suelen exportar identificadores numéricos o alfanuméricos sin validar si cumplen con la política de nomenclatura corporativa.
* **Solución:** Se utiliza `str()` para garantizar el tratamiento textual del identificador y `len()` para verificar que cumpla con la longitud obligatoria de **7 caracteres**, generando una alerta automática en caso de desviación.

### 2. Extracción de Metadatos de Activos (*Slicing* e Índices)
* **Problema:** En entornos corporativos, los primeros caracteres de un ID de dispositivo (`h32rb17`) suelen codificar el tipo de hardware o su ubicación en la red.
* **Solución:** Mediante la notación de corchetes (`device_id[0]` y `device_id[0:3]`), el script extrae automáticamente la categoría del equipo (`h`) y su prefijo de subred (`h32`) sin alterar el registro original.

### 3. Normalización para Auditorías IAM (`.upper()` y `.lower()`)
* **Problema:** Las inconsistencias entre mayúsculas y minúsculas (ej. `"Information Technology"` vs `"information technology"`) pueden provocar fallos en reglas de correlación SIEM o controles de acceso basados en roles (RBAC).
* **Solución:** Se aplican `.upper()` y `.lower()` para estandarizar los nombres de departamentos antes de cruzar bases de datos de usuarios.

### 4. Búsqueda Precisa en Registros de Eventos (`.index()`)
* **Problema:** Identificar la aparición de un usuario específico dentro de cadenas extensas de registros de cambios (`"tsnow, tshah, bmoreno - updated"`).
* **Solución:** Se implementa `.index()` acompañado de manejo de excepciones (`try/except ValueError`) para localizar el índice exacto de la subcadena completa (`"tshah"`), evitando falsos positivos por coincidencias parciales (como buscar `"ts"` y coincidir con `"tsnow"`).

---

## 🛡️ Valor para Auditoría y Operaciones (GRC / SOC)
* **Prevención de Errores Humanos:** Automatiza la revisión de cumplimiento en inventarios de activos y listas de control de acceso.
* **Preparación para Análisis de Logs:** Sienta las bases para el desarrollo de *parsers* personalizados capaces de extraer indicadores de compromiso (IoCs) desde archivos de texto plano.



```python
"""
Script: Validador y Parser de Identificadores de Seguridad
Autor: [Tu Nombre]
Descripción: Herramienta básica de automatización en Python para auditar 
             identificadores de dispositivos, normalizar departamentos y 
             localizar usuarios en registros de acceso (logs).
"""

def auditar_dispositivo(device_id_raw):
    """
    Convierte un ID a cadena, valida su longitud estándar (7 caracteres)
    y extrae el prefijo de clasificación del activo (primeros 3 caracteres).
    """
    # Asegurar que el dato sea tratado como cadena de texto
    device_id = str(device_id_raw)
    
    # Validar longitud mediante len() según política de inventario
    if len(device_id) == 7:
        prefijo = device_id[0:3]  # Extracción de porción (índices 0, 1 y 2)
        tipo_equipo = device_id[0] # Primer carácter define categoría
        print(f"[OK] Dispositivo '{device_id}' cumple estándar (7 caracteres).")
        print(f"     -> Categoría: '{tipo_equipo}' | Prefijo de red: '{prefijo}'")
    else:
        print(f"[ALERTA] Dispositivo '{device_id}' NO cumple el estándar (Longitud: {len(device_id)}).")


def normalizar_departamento(departamento):
    """
    Estandariza nombres de departamentos para evitar discrepancias en auditorías de control de acceso.
    """
    print(f"\n[INFO] Normalizando departamento: '{departamento}'")
    print(f"       -> Formato Estándar (UPPER): {departamento.upper()}")
    print(f"       -> Formato Logs (lower):     {departamento.lower()}")


def buscar_usuario_en_log(registro_log, usuario_objetivo):
    """
    Localiza la posición exacta de un usuario dentro de una cadena de registro de cambios.
    """
    print(f"\n[AUDITORÍA] Buscando usuario '{usuario_objetivo}' en el registro...")
    try:
        posicion = registro_log.index(usuario_objetivo)
        print(f"[ENCONTRADO] El usuario '{usuario_objetivo}' inicia en el índice {posicion}.")
    except ValueError:
        print(f"[NO ENCONTRADO] El usuario '{usuario_objetivo}' no figura en este registro.")


# --- Ejecución de pruebas de auditoría ---
if __name__ == "__main__":
    print("=== INICIANDO AUDITORÍA AUTOMATIZADA DE CADENAS ===\n")
    
    # 1. Validación de IDs de dispositivos (incluyendo conversión desde entero)
    auditar_dispositivo("h32rb17")
    auditar_dispositivo(19329302)  # Fallará por tener 8 dígitos
    
    # 2. Normalización de texto para políticas IAM
    normalizar_departamento("Information Technology")
    
    # 3. Búsqueda de subcadenas en registros de actividad
    log_accesos = "tsnow, tshah, bmoreno - updated"
    buscar_usuario_en_log(log_accesos, "tshah")
    buscar_usuario_en_log(log_accesos, "admin_ext")
```
