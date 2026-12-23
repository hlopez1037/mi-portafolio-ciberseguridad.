# 🧩 Importación y Análisis Sintáctico de Archivos de Texto (Logs) en Python

## 📋 Resumen Ejecutivo
El análisis sintáctico (*parsing*) es el proceso de transformar datos sin procesar en estructuras organizadas y legibles para automatizar decisiones de seguridad. En operaciones SOC y auditoría de accesos (IAM), los archivos de registro o listas de permitidos (*Allowlists*) suelen almacenarse como texto plano. Mediante los métodos **`.split()`** y **`.join()`** de Python, es posible convertir cadenas de texto en listas iterables para filtrar o revocar usuarios no autorizados, y reconstruir el archivo actualizado de forma segura.

**Conceptos Técnicos Implementados:**
* **Deserialización (`.read()` + `.split()`):** Convierte el contenido completo de un archivo de texto en una lista de elementos individuales utilizando delimitadores específicos (comas, espacios o saltos de línea `\n`).
* **Procesamiento Iterativo:** Permite recorrer, auditar o eliminar registros mediante bucles `for` y condicionales sobre una estructura de lista.
* **Serialización (`.join()` + `.write()`):** Recompone la lista modificada en una cadena de texto formateada para sobrescribir o actualizar el archivo original sin errores de tipo de dato.

---

## 🔄 Flujo de Transformación de Datos (Parsing Lifecycle)

```text
[ Archivo .txt / .csv ] ──▶ .read() ──▶ [ Cadena (str) ] ──▶ .split() ──▶ [ Lista (list) ]
                                                                               │
                                                                    (Auditoría / Filtrado)
                                                                               ▼
[ Archivo Actualizado ] ◀── .write() ◀── [ Cadena (str) ] ◀── .join() ◀── [ Lista Limpia ]
```

---

## 💻 Código Fuente (`parser_lista_permitidos.py`)

```python
"""
Script: Análisis Sintáctico y Depuración de Listas de Acceso (Allowlist)
Autor: Henry Lopez
Descripción: Importa un archivo de usuarios aprobados, lo convierte en lista con .split(),
             revoca usuarios dados de baja y guarda el archivo limpio con .join().
"""

def depurar_lista_permitidos(ruta_archivo, usuarios_revocados):
    """
    Lee un archivo de texto con usuarios separados por espacios o saltos de línea,
    elimina los usuarios incluidos en la lista de revocación y actualiza el archivo.
    """
    # 1. Importar y leer el archivo completo como cadena de texto
    with open(ruta_archivo, "r", encoding="utf-8") as archivo:
        contenido_crudo = archivo.read()

    # 2. Análisis sintáctico (.split()): Convertir cadena en lista iterable
    # Al no pasar argumentos, .split() separa por cualquier espacio en blanco o salto de línea
    lista_aprobados = contenido_crudo.split()
    print(f"[INFO] Total inicial de usuarios en archivo: {len(lista_aprobados)}")

    # 3. Filtrar y revocar accesos no autorizados
    eliminados = []
    for usuario in usuarios_revocados:
        if usuario in lista_aprobados:
            lista_aprobados.remove(usuario)
            eliminados.append(usuario)

    # 4. Reconstrucción (.join()): Convertir la lista depurada nuevamente en cadena de texto
    contenido_actualizado = "\n".join(lista_aprobados)

    # 5. Guardar cambios de forma segura sobrescribiendo el archivo original ('w')
    with open(ruta_archivo, "w", encoding="utf-8") as archivo:
        archivo.write(contenido_actualizado + "\n")

    print(f"[AUDITORÍA] Usuarios revocados ({len(eliminados)}): {eliminados}")
    print(f"[OK] Archivo '{ruta_archivo}' actualizado. Usuarios activos: {len(lista_aprobados)}")

if __name__ == "__main__":
    # Archivo de ejemplo con usuarios autorizados
    archivo_allowlist = "allow_list.txt"

    # Poblado inicial de prueba
    usuarios_iniciales = "elarson bmoreno tshah sgilmore eraab wjaffrey jsoto"
    with open(archivo_allowlist, "w", encoding="utf-8") as f:
        f.write(" ".join(usuarios_iniciales.split()))

    # Lista de cuentas dadas de baja tras revisión de Recursos Humanos
    bajas_rrhh = ["bmoreno", "wjaffrey", "usuario_inexistente"]

    # Ejecutar flujo completo de parsing y actualización
    depurar_lista_permitidos(archivo_allowlist, bajas_rrhh)
```

---

## 🛡️ Valor para Auditoría de TI y Control de Accesos (IAM / GRC)
* **Automatización de Revisiones de Acceso (UAR):** Reduce el error humano al comparar listas de empleados activos contra registros de permisos en servidores o aplicaciones.
* **Cierre Rápido de Recursos:** Al ejecutar `.split()` fuera del bloque `with open()`, se libera inmediatamente el archivo en memoria antes de realizar operaciones de análisis, cumpliendo buenas prácticas de ingeniería segura.
