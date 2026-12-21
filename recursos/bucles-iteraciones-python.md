# 🔄 Instrucciones Iterativas (Bucles `for` y `while`) en Python para Seguridad

## 📋 Resumen Ejecutivo
En esta guía técnica se documenta el uso de estructuras iterativas (`for` y `while`) y sentencias de control de flujo (`break` y `continue`) en **Python** aplicadas a tareas de automatización en ciberseguridad. Los bucles permiten procesar grandes volúmenes de datos repetitivos —como listas de activos, registros de autenticación o direcciones IP— reduciendo el error humano y optimizando tiempos de auditoría.

**Conceptos Clave:**
* **Iteración por Secuencias:** Bucles `for`, listas, cadenas y función `range()`.
* **Iteración Condicional:** Bucles `while` basados en contadores enteros y estados booleanos.
* **Control de Flujo:** Sentencias `break` (interrupción) y `continue` (omisión de iteración).
* **Casos de Uso Aplicados:** Auditoría de inventario de activos y monitoreo de intentos de inicio de sesión.

---

## 🔁 Bucles `for` (Iteración sobre Secuencias)
Se utilizan cuando se conoce de antemano la colección de elementos o el número de veces que debe repetirse una acción.

### 1. Recorrer Listas de Usuarios y Activos
Permite auditar elementos individuales dentro de un inventario o lista de control de acceso:
```python
computer_assets = ["laptop1", "desktop20", "smartphone03"]

for asset in computer_assets:
    print("Auditando activo:", asset)
```
*(Nota: El operador `in` dentro del encabezado `for` recorre cada elemento, mientras que en una sentencia `if` verifica pertenencia).*

### 2. Uso de la Función `range()`
Genera secuencias numéricas controladas mediante `range(inicio, fin, incremento)`. El valor de inicio es **inclusivo** y el de fin es **exclusivo**.
```python
# Genera los números del 0 al 4 (el 5 queda excluido)
for i in range(0, 5, 1):
    print("Iteración:", i)

# Forma abreviada equivalente (inicio=0 e incremento=1 por defecto)
for i in range(5):
    print("Iteración:", i)
```

---

## ⏳ Bucles `while` (Iteración Basada en Condiciones)
Ejecutan un bloque de código repetidamente mientras una condición se evalúe como `True`. La variable de control debe inicializarse antes del bucle y actualizarse dentro de él para evitar **bucles infinitos** (que en terminal se detienen con `Ctrl + C`).

### 1. Control mediante Contadores Enteros
Útil para limitar intentos de autenticación y prevenir ataques de fuerza bruta:
```python
login_attempts = 0

while login_attempts < 5:
    print("Intento de inicio de sesión:", login_attempts)
    login_attempts = login_attempts + 1
```

### 2. Control mediante Estados Booleanos (`True` / `False`)
Permite mantener un monitoreo activo hasta que un evento específico cambie el estado del sistema:
```python
count = 0
login_status = True

while login_status == True:
    print("Acceso denegado. Intente nuevamente.")
    count = count + 1
    if count == 4:
        login_status = False
        print("Cuenta bloqueada por exceso de intentos.")
```

---

## 🎛️ Control de Flujo dentro de Bucles (`break` y `continue`)

| Sentencia | Función | Caso de Uso en Seguridad |
| :--- | :--- | :--- |
| `break` | Detiene y sale completamente del bucle cuando se cumple una condición. | Detener un escaneo inmediatamente al detectar un activo crítico o comprometido. |
| `continue` | Omite la iteración actual y salta directamente a la siguiente. | Ignorar activos excluidos o en mantenimiento sin detener la auditoría del resto de la red. |

### Ejemplo Comparativo
```python
computer_assets = ["laptop1", "desktop20", "smartphone03"]

# Uso de break: Se detiene al encontrar "desktop20" (solo imprime laptop1)
for asset in computer_assets:
    if asset == "desktop20":
        break
    print(asset)

# Uso de continue: Omite "desktop20" y continúa (imprime laptop1 y smartphone03)
for asset in computer_assets:
    if asset == "desktop20":
        continue
    print(asset)
```

---

## 🛡️ Aplicación en Ciberseguridad y Auditoría
Desde el punto de vista de operaciones de seguridad (SOC) y auditoría de TI:
* **Automatización de Revisión de Logs:** Los bucles `for` permiten recorrer miles de líneas de registros de firewall o servidores web en segundos para extraer indicadores de compromiso (IoCs).
* **Prevención de Bucles Infinitos en Producción:** Al desarrollar scripts de monitoreo continuo con `while`, es indispensable definir condiciones de salida claras y límites de reintentos para evitar el agotamiento de recursos (CPU/memoria) del servidor.
