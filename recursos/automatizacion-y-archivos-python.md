# ⚙️ Pilares de Automatización y Manejo de Archivos de Registro en Python

## 📋 Resumen Ejecutivo
En operaciones de ciberseguridad (SOC) y auditoría de sistemas, la **automatización** reduce el esfuerzo manual, minimiza errores humanos y acelera la respuesta ante incidentes. Este módulo integra los componentes fundamentales de la programación en Python —variables, condicionales, bucles, funciones, cadenas y listas— aplicados al análisis automatizado de eventos e introduce el manejo de archivos de texto plano (`.txt` y `.csv`) donde residen los registros (*logs*) de seguridad.

**Componentes Fundamentales Integrados:**
* **Estructuras de Control:** Variables, sentencias condicionales (`if/else`) y bucles iterativos (`for`/`while`).
* **Modularidad:** Creación de funciones reutilizables con parámetros y retorno de valores (`return`).
* **Estructuras de Datos:** Indexación, segmentación y métodos de listas (`.append()`, `.remove()`, `.index()`) y cadenas (`str()`, `len()`).
* **Archivos de Registro (*Logs*):** Procesamiento de formatos `.txt` (texto sin estructura fija) y `.csv` (valores separados por comas).

---

## 🛠️ Caso de Uso: Auditoría Automatizada de Inicios de Sesión Anómalos

* **Escenario:** Un usuario ha sido marcado por comportamiento sospechoso y se requiere contabilizar cuántas veces intentó iniciar sesión durante la jornada a partir de un registro diario de accesos.
* **Lógica del Algoritmo:**
  1. **Función parametrizada:** Recibe el usuario objetivo (`usuario_marcado`) y la lista de eventos (`registro_accesos`).
  2. **Iteración (`for`):** Recorre secuencialmente cada evento registrado.
  3. **Evaluación (`if`):** Compara cada entrada con el usuario investigado.
  4. **Conteo (`counter`):** Incrementa un acumulador cada vez que existe coincidencia y devuelve el total auditado.

---

## 💻 Código Fuente (`auditoria_logins_python.py`)

```python
"""
Script: Contador Automatizado de Inicios de Sesión y Generador de Reporte
Autor: [Tu Nombre]
Descripción: Integra variables, condicionales, bucles, funciones y manejo básico
             de listas/cadenas para auditar intentos de acceso de usuarios marcados.
"""

def contar_inicios_sesion(usuario_marcado, lista_logins):
    """
    Recorre una lista de registros de inicio de sesión y contabiliza
    cuántas veces aparece un usuario específico marcado para investigación.
    """
    contador = 0
    for usuario in lista_logins:
        if usuario == usuario_marcado:
            contador += 1
    return contador

def evaluar_riesgo_acceso(usuario, total_accesos, umbral_alerta=4):
    """
    Evalúa si la frecuencia de acceso supera el umbral permitido por política
    y genera un resumen estructurado en formato CSV.
    """
    estado = "ALERTA - REVISAR" if total_accesos >= umbral_alerta else "NORMAL"
    print(f"[AUDITORÍA] Usuario: {usuario} | Accesos: {total_accesos} | Estado: {estado}")
    return f"{usuario},{total_accesos},{estado}"

if __name__ == "__main__":
    print("=== AUDITORÍA AUTOMATIZADA DE INICIOS DE SESIÓN ===\n")

    # Simulación de eventos extraídos de un log diario (.txt / .csv)
    logins_del_dia = [
        "elarson", "bmoreno", "tshah", "bmoreno", "sgilmore",
        "bmoreno", "eraab", "tshah", "bmoreno", "bmoreno"
    ]

    usuarios_investigados = ["bmoreno", "tshah", "sgilmore"]
    reporte_csv = ["usuario,total_accesos,estado"]

    # Automatización sobre múltiples objetivos
    for objetivo in usuarios_investigados:
        cantidad = contar_inicios_sesion(objetivo, logins_del_dia)
        linea_csv = evaluar_riesgo_acceso(objetivo, cantidad)
        reporte_csv.append(linea_csv)

    print("\n[EXPORTACIÓN] Vista previa de salida estructurada (.csv):")
    for fila in reporte_csv:
        print(f"  {fila}")
```

---

## 📂 Formatos Estándar de Logs en Ciberseguridad

| Formato | Estructura | Uso Habitual en Seguridad |
|---|---|---|
| **`.txt`** *(Texto Plano)* | Sin delimitadores fijos; los campos suelen separarse por espacios, tabulaciones o saltos de línea. | Registros crudos de sistemas operativos, syslog, firewalls y alertas de autenticación. |
| **`.csv`** *(Comma-Separated Values)* | Datos tabulares estructurados donde cada campo está separado por comas (`,`). | Exportaciones de SIEM, inventarios de activos, listas de control de acceso (IAM) y reportes de auditoría. |

---

## 🛡️ Valor para Auditoría de TI y Operaciones (GRC / SOC)
* **Escalabilidad Operativa:** El uso de funciones permite auditar cientos de cuentas sospechosas reutilizando la misma lógica sin duplicar código.
* **Trazabilidad Estructurada:** Transformar eventos crudos en salidas tabulares (`.csv`) facilita la generación de evidencia para auditorías y el cruce de datos en herramientas SIEM.
