# 🐞 Depuración de Código y Manejo de Errores en Python

## 📋 Resumen Ejecutivo
En el desarrollo de scripts de automatización defensiva y auditoría de seguridad, los fallos silenciosos o las interrupciones inesperadas pueden comprometer la integridad de los controles de acceso o dejar alertas sin procesar. Este documento sistematiza la identificación y resolución de los **tres tipos principales de errores en Python** (sintaxis, lógica y excepciones), aplicando técnicas de depuración controlada mediante puntos de interrupción (*breakpoints*) y trazabilidad por consola.

**Conceptos Técnicos Implementados:**
* **Errores de Sintaxis (`SyntaxError` / `IndentationError`):** Violaciones estructurales de la gramática de Python detectadas antes de la ejecución.
* **Errores de Lógica:** Fallos silenciosos donde el código es sintácticamente válido pero produce resultados erróneos (por ejemplo, duplicar permisos o invertir operadores relacionales).
* **Excepciones en Tiempo de Ejecución (`NameError`, `IndexError`, `TypeError`, `FileNotFoundError`):** Interrupciones provocadas por variables no definidas, índices fuera de rango, tipos incompatibles o archivos ausentes.
* **Estrategias de Depuración (*Debugging*):** Uso de trazas `print()` con referencia de línea y depuradores de IDE para aislar cambios de estado en variables críticas.

---

## 📊 Taxonomía de Errores y Resolución en Ciberseguridad

| Categoría de Error | Etiquetas Comunes | Comportamiento | Impacto en Scripts de Seguridad |
|---|---|---|---|
| **Sintaxis** | `SyntaxError`, `IndentationError`, `EOL / EOF` | Detiene el programa antes de ejecutarse; indica línea exacta. | Impide el despliegue del script de monitoreo o respuesta. |
| **Lógica** | *Sin mensaje de error* | El código ejecuta sin fallos aparentes, pero la salida es incorrecta. | **Alto riesgo:** Puede otorgar acceso indebido o no revocar usuarios. |
| **Excepciones** | `NameError`, `IndexError`, `TypeError`, `FileNotFoundError` | Código válido sintácticamente que colapsa durante la ejecución. | Interrumpe el procesamiento por lotes de logs o listas de IPs. |

---

## 💻 Código Fuente: Caso Práctico de Depuración (`depuracion_control_accesos.py`)

```python
"""
Script: Demostración de Depuración de Errores de Lógica en Control de Accesos
Autor: Henry Lopez
Descripción: Identifica y corrige un error lógico silencioso al actualizar listas
             de usuarios aprobados, aplicando trazabilidad mediante print().
"""

def agregar_usuarios_con_bug(nuevos_usuarios, usuarios_aprobados):
    """
    VERSIÓN CON ERROR DE LÓGICA:
    Añade usuarios duplicados porque .append() está fuera de un bloque 'else'.
    """
    lista_temporal = usuarios_aprobados.copy()
    for usuario in nuevos_usuarios:
        # Traza de depuración para observar flujo
        print(f"[DEBUG - L16] Evaluando usuario: '{usuario}'")
        if usuario in lista_temporal:
            print(f"[DEBUG - L18] '{usuario}' ya existe en la lista aprobada.")
        # ERROR LÓGICO: Se ejecuta siempre, incluso si entró en el 'if'
        lista_temporal.append(usuario)
    return lista_temporal


def agregar_usuarios_corregido(nuevos_usuarios, usuarios_aprobados):
    """
    VERSIÓN CORREGIDA:
    Utiliza estructura 'if / else' para garantizar unicidad en la lista de permisos.
    """
    lista_segura = usuarios_aprobados.copy()
    for usuario in nuevos_usuarios:
        if usuario in lista_segura:
            print(f"[AUDITORÍA] Omitido (ya autorizado): {usuario}")
        else:
            lista_segura.append(usuario)
            print(f"[AUDITORÍA] Acceso concedido a nuevo usuario: {usuario}")
    return lista_segura


if __name__ == "__main__":
    aprobados_iniciales = ["bmoreno", "tshah", "elarson"]
    solicitudes_altas = ["sgilmore", "bmoreno"]

    print("--- 1. Ejecución con Error de Lógica ---")
    resultado_erroneo = agregar_usuarios_con_bug(solicitudes_altas, aprobados_iniciales)
    print(f"Resultado con duplicado (Fallo lógico): {resultado_erroneo}\n")

    print("--- 2. Ejecución Corregida ---")
    resultado_limpio = agregar_usuarios_corregido(solicitudes_altas, aprobados_iniciales)
    print(f"Lista final íntegra: {resultado_limpio}")
```

---

## 🛡️ Buenas Prácticas de Depuración para Analistas de Seguridad
* **Resolución Secuencial:** Python reporta los errores de sintaxis y excepciones uno a la vez; corregir siempre el primer error reportado antes de reevaluar.
* **Validación de Asistentes IA:** Al utilizar herramientas como *Gemini Code Assist* o copilotos dentro del IDE para depurar, auditar siempre el código sugerido para evitar introducir vulnerabilidades o errores lógicos sutiles.
* **Control de Límites y Rutas:** Verificar la existencia de archivos de registro antes de abrirlos (`FileNotFoundError`) y validar longitudes de listas (`IndexError`) antes de indexar datos extraídos de logs.
