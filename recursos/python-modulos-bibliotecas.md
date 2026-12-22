# 📦 Módulos y Bibliotecas de Python para Ciberseguridad

## 📋 Resumen Ejecutivo
El ecosistema de Python permite extender las capacidades de los scripts de seguridad sin necesidad de programar cada herramienta desde cero. Este documento detalla la diferencia entre **módulos** y **bibliotecas**, el uso de la **Biblioteca Estándar de Python** para análisis estadístico de registros (*logs*) e interacción con el sistema operativo, y la integración de **bibliotecas externas** en entornos de análisis.

**Conceptos Clave:**
* **Arquitectura Modular:** Uso de `import` y `from ... import ...` para optimizar la carga de código.
* **Biblioteca Estándar:** Módulos nativos (`re`, `csv`, `os`, `glob`, `datetime`, `statistics`).
* **Análisis Estadístico de Logs:** Detección de valores atípicos (*outliers*) en intentos de acceso mediante `mean()` y `median()`.

---

## 🛠️ Módulos Esenciales de la Biblioteca Estándar en Seguridad

La **Biblioteca Estándar** viene preinstalada con Python y ofrece herramientas clave para analistas SOC y auditores de TI:

| Módulo | Propósito Principal | Aplicación en Ciberseguridad / Auditoría |
| :--- | :--- | :--- |
| **`re`** | Expresiones regulares (*Regex*). | Búsqueda y extracción de patrones (IPs, hashes, correos) en logs masivos. |
| **`csv`** | Lectura y escritura de archivos CSV. | Procesamiento de reportes exportados desde SIEM, firewalls o bases de datos. |
| **`os` / `glob`** | Interacción con el sistema operativo y rutas. | Automatización de comandos CLI y búsqueda recursiva de archivos de evidencia. |
| **`time` / `datetime`** | Gestión de fechas y marcas de tiempo. | Correlación cronológica de eventos y cálculo de ventanas de ataque. |
| **`statistics`** | Cálculos estadísticos descriptivos. | Establecimiento de líneas base (*baselines*) y detección de anomalías numéricas. |

---

## ⚙️ Métodos de Importación y Caso Práctico (`statistics`)

### 1. Importar un Módulo Completo (`import`)
Carga todas las funciones del módulo en el entorno. Al invocar una función, se debe anteponer el nombre del módulo seguido de un punto (`.`):

```python
import statistics

# Registro mensual de intentos de inicio de sesión fallidos de un usuario
monthly_failed_attempts =

# Cálculo del promedio (media) y del valor central (mediana)
mean_failed_attempts = statistics.mean(monthly_failed_attempts)
median_failed_attempts = statistics.median(monthly_failed_attempts)

print("Media de intentos fallidos:", mean_failed_attempts)     # Salida: 35.25
print("Mediana de intentos fallidos:", median_failed_attempts) # Salida: 20.5
```

> **Análisis de Seguridad:** Observar la diferencia entre la **media (35.25)** y la **mediana (20.5)** permite detectar rápidamente que el valor **`178`** es un pico atípico (*outlier*), lo que amerita investigar un posible ataque de fuerza bruta o *password spraying* en ese mes específico.

### 2. Importar Funciones Específicas (`from ... import ...`)
Permite cargar únicamente las funciones necesarias, reduciendo el uso de memoria y permitiendo llamarlas directamente por su nombre sin prefijos:

```python
from statistics import mean, median

monthly_failed_attempts =

print("Media:", mean(monthly_failed_attempts))
print("Mediana:", median(monthly_failed_attempts))
```

---

## 🌐 Integración de Bibliotecas Externas

Cuando una tarea requiere capacidades especializadas fuera de la biblioteca estándar (como análisis de datos a gran escala con **`numpy`** o extracción de información web/HTML con **`bs4` / Beautiful Soup**), se deben instalar previamente en el entorno (Jupyter Notebook / Google Colab) antes de importarlas:

```python
# 1. Instalación de la biblioteca externa en el entorno
%pip install numpy

# 2. Importación estándar una vez instalada
import numpy
```

---

## 🛡️ Buenas Prácticas para Scripts de Automatización
1. **Importaciones selectivas:** Utiliza `from modulo import funcion` cuando solo necesites una o dos herramientas específicas de un módulo grande para mantener el código limpio y legible.
2. **Combinación de métricas estadísticas:** En monitoreo continuo (SOC), no dependas únicamente del promedio (`mean`), ya que un solo incidente grave distorsiona el resultado; acompáñalo siempre de la mediana (`median`) para conocer el comportamiento habitual real del usuario.
3. **Auditoría de dependencias externas:** Antes de instalar bibliotecas de terceros (`%pip install`) en entornos corporativos, verifica su fuente oficial para prevenir ataques a la cadena de suministro (*supply chain attacks*).
