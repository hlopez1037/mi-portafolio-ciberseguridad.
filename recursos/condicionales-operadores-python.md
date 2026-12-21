# 🐍 Sentencias Condicionales y Operadores Lógicos en Python para Seguridad

## 📋 Resumen Ejecutivo
En esta guía técnica se documenta el uso de estructuras de control condicionales (`if`, `elif`, `else`) y operadores lógicos (`and`, `or`, `not`) en **Python** aplicados a tareas de monitoreo y automatización en ciberseguridad. Estas herramientas permiten a los analistas evaluar registros (*logs*), validar respuestas HTTP y automatizar alertas basadas en reglas de detección.

**Conceptos Clave:**
* **Control de Flujo:** `if`, `elif`, `else`
* **Operadores de Comparación:** `==`, `!=`, `>`, `<`, `>=`, `<=`
* **Operadores Lógicos:** `and`, `or`, `not`
* **Caso de Uso Aplicado:** Clasificación automatizada de códigos de estado HTTP.

---

## ⚙️ Operadores de Comparación
Las sentencias condicionales evalúan expresiones que devuelven un valor booleano (`True` o `False`). Los operadores principales utilizados para comparar valores numéricos y cadenas de texto (*strings*) son:

| Operador | Descripción | Ejemplo |
| :--- | :--- | :--- |
| `==` | Igual a | `status == 200` |
| `!=` | Distinto de | `status != 404` |
| `>` | Mayor que | `intentos_fallidos > 5` |
| `<` | Menor que | `puerto < 1024` |
| `>=` | Mayor o igual que | `status >= 200` |
| `<=` | Menor o igual que | `status <= 226` |

---

## 🔀 Estructuras Condicionales (`if`, `elif`, `else`)

### 1. Sentencia `if`
Inicia la evaluación condicional. Requiere dos puntos (`:`) al final del encabezado y una sangría (*indentación*) obligatoria en el cuerpo del código que se ejecutará si la condición es `True`.

```python
status = 200

if status == 200:
    print("OK")
```

### 2. Sentencias `elif` y `else`
Permiten encadenar múltiples evaluaciones alternativas (`elif`) y definir una acción por defecto (`else`) cuando ninguna condición previa se cumple. Python detiene la evaluación en cuanto encuentra la primera condición `elif` verdadera.

```python
status = 400

if status == 200:
    print("OK")
elif status == 400:
    print("Solicitud incorrecta (Bad Request)")
elif status == 500:
    print("Error interno del servidor (Internal Server Error)")
else:
    print("Verificar otro estado")
```

---

## 🧠 Operadores Lógicos para Reglas Complejas
Para construir reglas de detección más precisas (como validar rangos de direcciones IP, puertos o códigos de respuesta), se combinan condiciones mediante operadores lógicos:

### 1. Operador `and` (Y)
Exige que **ambas** condiciones se evalúen como `True`. Útil para verificar rangos numéricos.
```python
# Verifica si el código HTTP pertenece al rango de respuestas exitosas (200-226)
if status >= 200 and status <= 226:
    print("Respuesta exitosa")
```

### 2. Operador `or` (O)
Exige que **al menos una** de las condiciones se evalúe como `True`.
```python
# Verifica si el código HTTP corresponde a respuestas informativas específicas
if status == 100 or status == 102:
    print("Respuesta informativa")
```

### 3. Operador `not` (NO)
Invierte el resultado booleano de una condición (`True` pasa a `False` y viceversa). El uso de paréntesis es crítico para agrupar las expresiones antes de negarlas.
```python
# Alerta si el código HTTP está fuera del rango exitoso (menor a 200 o mayor a 226)
if not (status >= 200 and status <= 226):
    print("Alerta: Verificar estado HTTP anómalo")
```

---

## 🛡️ Aplicación en Ciberseguridad y Auditoría
Desde la perspectiva de un analista SOC o auditor de sistemas:
* **Detección de Anomalías Web:** Automatizar el análisis de logs de servidores web (como Apache o Nginx) permite filtrar rápidamente picos de códigos `400`/`403` (posibles escaneos de directorios o intentos de acceso no autorizado) o `500` (posibles intentos de inyección o fallos de aplicación).
* **Sintaxis y Prevención de Errores:** En scripts de automatización defensiva, el correcto uso de paréntesis con el operador `not` evita falsos negativos al evaluar rangos de seguridad.
