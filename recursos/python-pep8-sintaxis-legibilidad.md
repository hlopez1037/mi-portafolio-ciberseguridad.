# 📐 Guía de Estilo PEP 8, Legibilidad y Sintaxis Segura en Python

## 📋 Resumen Ejecutivo
En ciberseguridad, los scripts de automatización y respuesta a incidentes deben ser fáciles de auditar, mantener y depurar por cualquier miembro del equipo SOC. Este documento resume las convenciones de la guía de estilo **PEP 8** de Python —enfocadas en documentación mediante comentarios e indentación— junto con una lista de verificación de errores de sintaxis críticos para garantizar la estabilidad del código.

**Estándares Aplicados:**
* **Guía de Estilo:** PEP 8 (límite de 79 caracteres por línea e indentación de 4 espacios).
* **Documentación de Código:** Comentarios de una línea (`#`) y *docstrings* (`""" """`).
* **Prevención de Errores:** Validación de tipos de datos y delimitadores de bloque (`:`).

---

## 💬 Documentación del Código: Comentarios y Docstrings

Documentar la intención detrás de cada bloque facilita las auditorías de código y acelera la respuesta durante un incidente activo.

### 1. Comentarios de una Sola Línea (`#`)
Comienzan con el símbolo `#` y explican el propósito de secciones específicas. Según **PEP 8**, ninguna línea de código o comentario debe superar los **79 caracteres** para mantener una lectura limpia.

```python
# Imprimir los activos de red registrados en el inventario
computer_assets = ["laptop1", "desktop20", "smartphone03"]

for asset in computer_assets:
    print(asset)
```

### 2. Comentarios de Múltiples Líneas y *Docstrings* (`""" """`)
Cuando la explicación de una función, sus entradas o sus salidas requiere más de 79 caracteres, se utilizan múltiples líneas con `#` o cadenas de documentación (*docstrings*) encerradas entre comillas triples:

```python
"""
La función remaining_login_attempts() recibe dos parámetros enteros:
el número máximo de intentos permitidos y el total de intentos realizados.
Devuelve un entero con los intentos de inicio de sesión restantes.
"""
def remaining_login_attempts(maximum_attempts, total_attempts):
    return maximum_attempts - total_attempts
```

---

## 📏 Indentación (Sangría) Correcta

A diferencia de otros lenguajes que usan llaves (`{}`), Python utiliza la sangría para definir la jerarquía de los bloques de código (funciones, bucles y condicionales). **PEP 8 establece exactamente 4 espacios por nivel de indentación.**

```python
count = 0
login_status = True

while login_status == True:
    # Nivel 1: 4 espacios (cuerpo del bucle while)
    print("Try again.")
    count = count + 1
    if count == 4:
        # Nivel 2: 8 espacios (cuerpo del condicional if anidado)
        login_status = False
```

---

## 🔍 Lista de Verificación de Sintaxis Crítica

Antes de desplegar un script de automatización en producción, se auditan los siguientes puntos para evitar excepciones (`SyntaxError` o `TypeError`):

| Elemento | Regla de Sintaxis en Python | Ejemplo Correcto |
| :--- | :--- | :--- |
| **Cadenas (`str`)** | Siempre encerradas entre comillas simples o dobles. | `username = "bmoreno"` |
| **Números y Booleanos** | Sin comillas (`int`, `float`, `bool`). | `login_attempts = 5` / `login_status = True` |
| **Listas (`list`)** | Delimitadas por corchetes `[]` y separadas por comas. | `username_list = ["bmoreno", "tshah"]` |
| **Cabeceras de bloque** | Deben finalizar obligatoriamente con dos puntos (`:`). | `if count == 4:` / `def alert():` |

---

## 🛡️ Perspectiva de Seguridad y Calidad de Software
1. **Auditabilidad del Código:** Un script sin comentarios ni estructura PEP 8 se convierte en deuda técnica. Durante una crisis de seguridad, un código legible permite modificar reglas de bloqueo o filtros de logs sin introducir errores humanos.
2. **Prevención de Fallos Silenciosos por Indentación:** Una línea mal indentada dentro de un bucle o condicional puede alterar la lógica de seguridad (por ejemplo, ejecutando una acción de bloqueo fuera de la condición esperada).
