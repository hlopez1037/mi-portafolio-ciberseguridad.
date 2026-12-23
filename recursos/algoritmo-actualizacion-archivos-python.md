# 🛡️ Algoritmo para Actualizaciones de Archivos en Python (Control de Acceso IP)

## 📋 Descripción del proyecto
En mi rol como analista de seguridad, soy responsable de garantizar que únicamente los usuarios y sistemas autorizados tengan acceso a la información confidencial de la organización. En este escenario, se requiere mantener actualizada una lista de direcciones IP permitidas (`allow_list.txt`) revocando de forma automatizada aquellas direcciones que ya no deben tener acceso. Para lograrlo, desarrollé un algoritmo en Python que importa el archivo de texto de permisos, lo analiza sintácticamente y elimina las direcciones IP incluidas en una lista de revocación (`remove_list`). Finalmente, el script sobrescribe el archivo original con la lista depurada, reduciendo el error humano y fortaleciendo el control de accesos.

---

## 💻 Código Completo del Algoritmo (`update_allow_list.py`)

```python
# Asignar el nombre del archivo a la variable `import_file`
import_file = "allow_list.txt"

# Lista de direcciones IP que ya no tienen autorización de acceso
remove_list = ["192.168.97.225", "192.168.158.170", "192.168.201.40", "192.168.58.57"]

# 1. Abrir el archivo que contiene la lista de permisos
with open(import_file, "r") as file:

    # 2. Leer el contenido del archivo y almacenarlo como cadena
    ip_addresses = file.read()

# 3. Convertir la cadena en una lista
ip_addresses = ip_addresses.split()

# 4. Iterar a través de la lista de eliminación
for element in remove_list:

    # 5. Eliminar direcciones IP que están en la lista de eliminación
    if element in ip_addresses:
        ip_addresses.remove(element)

# 6. Actualizar el archivo con la lista revisada de direcciones IP
ip_addresses = "\n".join(ip_addresses)

with open(import_file, "w") as file:
    file.write(ip_addresses)
```

---

## 🔍 Explicación Paso a Paso del Algoritmo

### 1. Abrir el archivo que contiene la lista de permisos
```python
import_file = "allow_list.txt"
with open(import_file, "r") as file:
```
* **Explicación técnica:** Primero se asigna la cadena `"allow_list.txt"` a la variable `import_file` para referenciar el archivo de origen. Luego, se utiliza la palabra clave `with` junto con la función `open()` pasando dos argumentos: el nombre del archivo (`import_file`) y el modo de apertura `"r"` (*read*), que indica lectura. La palabra clave `as` almacena el objeto de archivo en la variable `file` dentro del bloque indentado y garantiza que el archivo se cierre automáticamente al finalizar, evitando fugas de recursos.

---

### 2. Leer el contenido del archivo
```python
    ip_addresses = file.read()
```
* **Explicación técnica:** Dentro del bloque `with`, se aplica el método `.read()` sobre la variable `file`. Este método extrae todo el contenido del archivo de texto y lo convierte en una única cadena de texto (*string*), almacenándola en la variable `ip_addresses` para su posterior procesamiento.

---

### 3. Convertir la cadena en una lista
```python
ip_addresses = ip_addresses.split()
```
* **Explicación técnica:** Para poder evaluar y eliminar direcciones IP individuales, es necesario transformar la cadena de texto en una estructura iterable. Al aplicar el método `.split()` sin argumentos a `ip_addresses`, Python divide la cadena en cada espacio en blanco o salto de línea y reasigna el resultado como una lista (*list*) de direcciones IP individuales.

---

### 4. Iterar a través de la lista de eliminación
```python
for element in remove_list:
```
* **Explicación técnica:** Se configura el encabezado de un bucle `for` utilizando `element` como variable de iteración para recorrer secuencialmente cada dirección IP almacenada dentro de `remove_list` (la lista de direcciones que deben ser revocadas).

---

### 5. Eliminar direcciones IP que están en la lista de eliminación
```python
    if element in ip_addresses:
        ip_addresses.remove(element)
```
* **Explicación técnica:** Dentro del cuerpo del bucle `for`, se emplea una sentencia condicional `if` con el operador `in` para verificar si el valor actual de `element` se encuentra presente dentro de `ip_addresses`. Si la condición se evalúa como verdadera (`True`), se aplica el método `.remove(element)` sobre `ip_addresses` para eliminar dicha dirección IP. Aplicar el método `.remove()` de esta manera es posible y seguro porque no existen direcciones IP duplicadas en la lista `ip_addresses` (ya que `.remove()` solo elimina la primera coincidencia que encuentra).

---

### 6. Actualizar el archivo con la lista revisada de direcciones IP
```python
ip_addresses = "\n".join(ip_addresses)

with open(import_file, "w") as file:
    file.write(ip_addresses)
```
* **Explicación técnica:** Dado que el método `.write()` requiere datos de tipo cadena, primero se convierte la lista `ip_addresses` nuevamente en un *string* aplicando el método `.join()` sobre el carácter de salto de línea `"\n"`, logrando que cada dirección IP quede separada en una línea distinta. A continuación, se abre nuevamente `import_file` mediante una instrucción `with open()` utilizando el parámetro `"w"` (*write*) para sobrescribir el archivo anterior, y se ejecuta `file.write(ip_addresses)` para guardar la lista de permisos actualizada.

---

## 📝 Resumen
Este algoritmo en Python automatiza la gestión y depuración de listas de control de acceso mediante un flujo estructurado de lectura, análisis sintáctico y escritura de archivos. Inicialmente, utiliza la sentencia `with open()` en modo `"r"` y el método `.read()` para importar el archivo `allow_list.txt` como una cadena de texto, la cual se transforma en una lista manipulable mediante `.split()`. Posteriormente, recorre la lista de revocación con un bucle `for`, valida coincidencias mediante una condición `if` y depura los accesos no autorizados utilizando el método `.remove()`. Finalmente, reconstruye el formato de texto separando cada elemento por saltos de línea con `"\n".join()` y sobrescribe el archivo original de forma segura utilizando `with open()` en modo `"w"` junto con `.write()`. Este enfoque garantiza la integridad de los permisos del sistema y optimiza las tareas operativas de ciberseguridad.
