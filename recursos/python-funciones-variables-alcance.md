# 🐍 Funciones, Parámetros y Alcance de Variables en Python para Ciberseguridad

## 📋 Resumen Ejecutivo
El diseño modular mediante funciones es fundamental para automatizar tareas repetitivas en ciberseguridad (como validar intentos de inicio de sesión, auditar listas de control de acceso o generar alertas). Este documento sintetiza el manejo de **parámetros**, **argumentos**, **sentencias de retorno (`return`)** y el **alcance de variables (globales vs. locales)**, aplicando buenas prácticas de desarrollo seguro para evitar conflictos de memoria y comportamientos inesperados en scripts de automatización.

**Conceptos Clave:**
* **Modularidad:** Creación de funciones reutilizables con `def`.
* **Flujo de Datos:** Paso de argumentos posicionales y captura de salidas mediante `return`.
* **Gestión de Ámbito (*Scope*):** Diferenciación estricta entre variables locales y globales.

---

## ⚙️ Parámetros, Argumentos y Sentencias `return`

### 1. Parámetros vs. Argumentos
Aunque suelen confundirse, cumplen roles distintos en el ciclo de vida de una función:
* **Parámetros:** Son las variables definidas en el encabezado de la función (`def`) que actúan como marcadores de posición para recibir datos.
* **Argumentos:** Son los valores reales que se envían a la función en el momento en que es invocada.

```python
# Definición: `maximum_attempts` y `total_attempts` son PARÁMETROS
def remaining_login_attempts(maximum_attempts, total_attempts):
    print(maximum_attempts - total_attempts)

# Llamada: `3` y `2` son ARGUMENTOS posicionales
remaining_login_attempts(3, 2)
```

### 2. Uso de la Palabra Clave `return`
Mientras que `print()` únicamente muestra información en pantalla, la sentencia **`return`** devuelve un resultado procesado para que pueda almacenarse en una variable y reutilizarse en condicionales o cálculos posteriores.

> **Nota técnica:** Al ejecutar `return`, Python finaliza inmediatamente la ejecución de la función; cualquier línea de código ubicada debajo de `return` dentro del mismo bloque será ignorada.

```python
def remaining_login_attempts(maximum_attempts, total_attempts):
    return maximum_attempts - total_attempts

# Almacenamos el resultado devuelto para evaluar una política de bloqueo
remaining_attempts = remaining_login_attempts(3, 3)

if remaining_attempts <= 0:
    print("Your account is locked")
```

---

## 🌐 Alcance de Variables (*Scope*): Globales vs. Locales

Comprender dónde vive cada variable en memoria es crítico para evitar errores lógicos o sobrescrituras accidentales en playbooks automatizados:

| Característica | Variable Global | Variable Local |
| :--- | :--- | :--- |
| **Ubicación** | Se define fuera de cualquier función (nivel principal). | Se define dentro de una función (incluye los parámetros). |
| **Accesibilidad** | Disponible en todo el script (dentro y fuera de funciones). | Accesible únicamente dentro de la función donde fue creada. |
| **Ciclo de vida** | Permanece en memoria durante toda la ejecución del programa. | Se crea al invocar la función y se destruye al finalizarla. |

### Ejemplo Práctico de Ámbito
```python
# Variable global
device_id = "7ad2130bd"

def greet_employee(name):
    # `name` y `total_string` son variables locales
    total_string = "Welcome " + name
    return total_string

print(greet_employee("elarson"))
# Intentar ejecutar `print(total_string)` fuera de la función generaría un NameError
```

---

## 🛡️ Buenas Prácticas de Código Seguro y Limpio

Para mantener la integridad y legibilidad de los scripts de seguridad:
1. **Evitar colisiones de nombres (*Shadowing*):** Nunca reutilices el nombre de una variable global dentro de una función para una variable local. Si lo haces, Python creará dos variables independientes con el mismo nombre, dificultando la depuración y auditoría del código.
2. **Preferir parámetros sobre variables globales:** En lugar de depender de variables globales dentro de una función (lo que obliga a modificarlas externamente), pasa los datos explícitamente mediante parámetros. Esto hace que las funciones sean predecibles, independientes y fáciles de probar.

```python
# ❌ Práctica no recomendada: reutilizar el mismo nombre global y local
username = "elarson"

def greet():
    username = "bmoreno"  # Crea una variable local distinta; no altera la global
    print("Dentro de la función:", username)

greet()
print("Fuera de la función:", username)  # Sigue siendo "elarson"
```
