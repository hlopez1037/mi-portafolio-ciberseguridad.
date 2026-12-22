# 🧰 Funciones Integradas de Python para Análisis de Seguridad

## 📋 Resumen Ejecutivo
Las funciones integradas (*built-in functions*) son herramientas nativas de Python disponibles sin necesidad de importar librerías externas. En el análisis de seguridad y auditoría de registros (*logs*), estas funciones permiten inspeccionar tipos de datos, detectar valores atípicos en tiempos de sesión y organizar listas de indicadores de manera rápida y eficiente.

**Funciones Analizadas:**
* **Salida y Diagnóstico:** `print()`, `type()`
* **Análisis Estadístico / Detección de Anomalías:** `min()`, `max()`
* **Organización de Datos:** `sorted()`

---

## ⚙️ Desglose Técnico y Aplicaciones en Ciberseguridad

### 1. Salida de Alertas y Validación de Tipos: `print()` y `type()`
* **`print()`:** Muestra mensajes, variables y resultados en consola. Acepta múltiples argumentos separados por comas (cadenas, enteros, variables) y los concatena automáticamente con espacios.
* **`type()`:** Devuelve el tipo de dato exacto de un único argumento (`str`, `int`, `float`, `list`, `bool`). Es fundamental para validar entradas antes de procesarlas y prevenir errores de ejecución en scripts automatizados.

```python
# Ejemplo: Generación de alerta combinando cadenas, variables y enteros
month = "September"
print("Investigate failed login attempts during", month, "if more than", 100)

# Composición de funciones: pasar el resultado de type() directamente a print()
print(type("This is a string"))  # Salida: <class 'str'>
```

### 2. Detección de Valores Extremos: `min()` y `max()`
Estas funciones evalúan múltiples valores numéricos o un objeto iterable (como una lista) para extraer el valor mínimo o máximo, respectivamente.
* **Caso de uso SOC:** Identificar la duración más corta y más larga de las sesiones activas de un usuario durante la semana para detectar posibles sesiones persistentes no autorizadas o conexiones automatizadas breves.

```python
# Tiempos de sesión de un usuario en minutos
time_list = [12, 2, 32, 19, 57, 22, 14]

print("Sesión más corta (min):", min(time_list))  # Salida: 2
print("Sesión más larga (max):", max(time_list))  # Salida: 57
```

### 3. Ordenamiento Seguro de Registros: `sorted()`
La función `sorted()` recibe un iterable (lista o cadena) y devuelve una **nueva lista ordenada** de forma ascendente (de menor a mayor en números, o alfabéticamente en texto).

| Característica | Comportamiento de `sorted()` | Importancia en Auditoría / Forense |
| :--- | :--- | :--- |
| **Inmutabilidad del original** | No modifica la lista original en memoria; devuelve una copia ordenada. | Preserva la secuencia cronológica original de los eventos registrados (*logs*). |
| **Homogeneidad de tipos** | Requiere que todos los elementos sean del mismo tipo de dato. | Evita corrupción al analizar listas mixtas (ej. `[1, 2, "hola"]` lanza un `TypeError`). |

```python
time_list = [12, 2, 32, 19, 57, 22, 14]

# Muestra la lista ordenada ascendentemente
print("Ordenada:", sorted(time_list))  # Salida: [2, 12, 14, 19, 22, 32, 57]

# La lista original conserva su orden cronológico intacto
print("Original:", time_list)          # Salida: [12, 2, 32, 19, 57, 22, 14]
```

---

## 🛡️ Buenas Prácticas para Scripts de Automatización
1. **Validación previa con `type()`:** Antes de aplicar `min()`, `max()` o `sorted()` sobre datos extraídos de registros externos, verifica que los elementos tengan un tipo de dato homogéneo para evitar interrupciones inesperadas en los playbooks.
2. **Preservación de evidencia:** Aprovecha que `sorted()` no altera la lista original para analizar métricas ordenadas sin perder el orden secuencial en que ocurrieron los eventos en el sistema.
