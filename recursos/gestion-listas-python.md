# 📋 Gestión de Listas en Python para Control de Accesos (IAM) y Ciberseguridad

## 📋 Resumen Ejecutivo
En ciberseguridad y auditoría de TI, las **listas (`list`)** son estructuras fundamentales para almacenar y manipular colecciones dinámicas de activos, direcciones IP, indicadores de compromiso (IoCs) y cuentas de usuario. A diferencia de las cadenas de texto (*strings*), las listas son **mutables**, lo que permite actualizar registros de acceso en tiempo real durante procesos de altas, cambios y bajas (*Joiner-Mover-Leaver*).

**Conceptos Técnicos Implementados:**
* **Indexación y Segmentación (*Slicing*):** Extracción de elementos individuales y sublistas.
* **Mutabilidad:** Actualización directa de elementos mediante notación de corchetes (`lista[i] = nuevo_valor`).
* **Métodos de Lista:** `.insert()`, `.remove()`, `.append()` e `.index()`.
* **Iteración:** Poblado dinámico de listas mediante bucles `for`.

---

## 🛠️ Operaciones de Seguridad Implementadas

### 1. Extracción y Sublistas de Auditoría (`lista[i]` y `lista[inicio:fin]`)
* **Aplicación:** Permite aislar subconjuntos específicos de usuarios o direcciones IP sospechosas para generar reportes parciales sin alterar la lista maestra.

### 2. Actualización de Registros por Rotación (`lista[1] = "bmoreno"`)
* **Aplicación:** Aprovecha la mutabilidad de las listas en Python para reasignar permisos o actualizar propietarios de activos directamente sobre su índice correspondiente.

### 3. Ciclo de Vida de Identidades (`.insert()`, `.remove()`, `.append()`)
* **Altas Prioritarias (`.insert()`):** Ubica cuentas críticas en posiciones específicas de evaluación.
* **Revocación / *Offboarding* (`.remove()`):** Elimina la primera ocurrencia de un usuario dado de baja para prevenir cuentas huérfanas.
* **Altas Estándar (`.append()`):** Incorpora nuevos ingresos o eventos detectados al final de la cola de procesamiento.

### 4. Verificación y Trazabilidad (`.index()`)
* **Aplicación:** Permite confirmar la presencia y ubicación exacta de un identificador dentro de una lista blanca (*allowlist*) o lista negra (*blocklist*) durante una revisión de controles.

---

## 💻 Código Fuente (`gestion_listas_iam.py`)

```python
"""
Script: Gestor de Listas de Control de Acceso (IAM) y Auditoría de Usuarios
Autor: [Tu Nombre]
Descripción: Automatización de altas, bajas, modificaciones y auditoría 
             de cuentas autorizadas en sistemas corporativos mediante listas en Python.
"""

def gestionar_accesos():
    # Lista inicial de usuarios autorizados (Allowlist)
    usuarios_autorizados = ["elarson", "fgarcia", "tshah", "sgilmore"]
    print(f"[INICIO] Lista actual de accesos: {usuarios_autorizados}\n")

    # 1. Auditoría puntual mediante índices y segmentación (slicing)
    print(f"[AUDITORÍA] Usuario en posición crítica (índice 2): {usuarios_autorizados[2]}")
    print(f"[AUDITORÍA] Primeros 2 usuarios registrados (sublista): {usuarios_autorizados[0:2]}\n")

    # 2. Modificación directa (Mutabilidad de listas)
    # Reemplazo de 'fgarcia' por 'bmoreno' tras rotación de puesto
    usuarios_autorizados[1] = "bmoreno"
    print(f"[UPDATE] Cambio de titular en índice 1 -> {usuarios_autorizados}")

    # 3. Inserción prioritaria (.insert)
    # Agregar a 'wjaffrey' en el índice 2 por requerimiento de nivel de privilegio
    usuarios_autorizados.insert(2, "wjaffrey")
    print(f"[INSERT] Alta prioritaria en índice 2 -> {usuarios_autorizados}")

    # 4. Revocación de acceso (.remove)
    # Eliminar a 'elarson' tras baja laboral (offboarding)
    usuarios_autorizados.remove("elarson")
    print(f"[REMOVE] Baja de usuario 'elarson' -> {usuarios_autorizados}")

    # 5. Alta estándar al final de la lista (.append)
    usuarios_autorizados.append("btang")
    print(f"[APPEND] Nuevo ingreso 'btang' al final -> {usuarios_autorizados}\n")

    # 6. Localización de usuario para revisión de permisos (.index)
    objetivo = "tshah"
    if objetivo in usuarios_autorizados:
        posicion = usuarios_autorizados.index(objetivo)
        print(f"[VERIFICACIÓN] El usuario '{objetivo}' se encuentra activo en el índice {posicion}.")

def generar_lote_ids_temporales(cantidad):
    """
    Genera una lista secuencial de identificadores temporales mediante bucle for y .append().
    """
    ids_temporales = []
    for i in range(cantidad):
        ids_temporales.append(f"TEMP-{100 + i}")
    print(f"\n[PROVISIÓN] Lote de IDs temporales generados: {ids_temporales}")

if __name__ == "__main__":
    print("=== SISTEMA DE AUDITORÍA Y CONTROL DE LISTAS IAM ===\n")
    gestionar_accesos()
    generar_lote_ids_temporales(5)
```

---

## 🛡️ Relevancia en Auditoría de TI y SOC
* **Control de Cuentas Privilegiadas:** Facilita la comparación automatizada entre usuarios activos en el sistema y la lista aprobada por Recursos Humanos.
* **Automatización de Respuesta:** Base esencial para iterar sobre listas de IPs maliciosas y aplicar reglas de bloqueo masivo en firewalls o SIEM.
