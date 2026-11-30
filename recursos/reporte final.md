# 🐧 Guía de Referencia de Comandos Linux — Google Cybersecurity Certificate

Compendio oficial de comandos esenciales de administración, análisis de logs, gestión de usuarios y permisos en entornos Linux para operaciones de ciberseguridad (SOC).

---

## 1. Navegación del Sistema de Archivos (*Navigate the file system*)

| Comando / Ejemplo | Descripción |
| :--- | :--- |
| `pwd` | Muestra la ruta completa del directorio de trabajo actual (ej. `/home/analyst`). |
| `whoami` | Devuelve el nombre del usuario actual conectado al sistema (ej. `analyst`). |
| `cd reports` | Navega desde el directorio actual hacia el subdirectorio `reports`. |
| `cd /home/analyst/reports` | Navega usando la ruta absoluta (necesaria cuando `reports` no está dentro del directorio actual). |
| `cd ..` | Sube un nivel en la jerarquía de directorios (directorio padre). |
| `ls` | Lista los nombres de archivos y directorios visibles en la carpeta actual. |
| `ls /home/analyst/reports` | Lista el contenido de un directorio específico sin cambiar la ubicación actual. |
| `ls -a` | Muestra todos los archivos, incluyendo los **ocultos** (que empiezan con `.`). |
| `ls -l` | Muestra el formato largo: permisos, propietario, grupo, tamaño y fecha de modificación. |
| `ls -la` | Combina `-l` y `-a`: detalles completos incluyendo archivos ocultos. |

---

## 2. Lectura de Archivos (*Read files*)

| Comando / Ejemplo | Descripción |
| :--- | :--- |
| `cat updates.txt` | Imprime el contenido completo del archivo `updates.txt` en pantalla. |
| `head updates.txt` | Muestra únicamente las **primeras 10 líneas** de un archivo (por defecto). |
| `head -n 5 updates.txt` | Muestra las primeras `5` líneas especificadas mediante la opción `-n`. |
| `tail updates.txt` | Muestra únicamente las **últimas 10 líneas** de un archivo (ideal para revisar logs recientes). |
| `tail -n 5 updates.txt` | Muestra las últimas `5` líneas de `updates.txt`. |
| `less updates.txt` | Muestra el contenido página por página permitiendo desplazarse hacia adelante y atrás. |

---

## 3. Gestión de Archivos y Directorios (*Manage the file system*)

| Comando / Ejemplo | Descripción |
| :--- | :--- |
| `touch permissions.txt` | Crea un archivo vacío nuevo en el directorio actual (o en una ruta específica). |
| `mkdir network` | Crea un nuevo directorio llamado `network` en el directorio actual. |
| `cp permissions.txt /home/analyst/logs` | Copia un archivo a una nueva ubicación manteniendo intacto el archivo original. |
| `mv permissions.txt /home/analyst/logs` | Mueve un archivo a una nueva ubicación eliminándolo de la ubicación anterior. |
| `mv permissions.txt perm.txt` | Renombra el archivo `permissions.txt` como `perm.txt` dentro del mismo directorio. |
| `nano permissions.txt` | Abre o crea un archivo en el editor de texto de línea de comandos `nano`. |
| `rm permissions.txt` | Elimina (borra) definitivamente un archivo. |
| `rmdir network` | Elimina un directorio **únicamente si está vacío**. |

---

## 4. Filtrado y Búsqueda de Contenido (*Filter content*)

| Comando / Ejemplo | Descripción |
| :--- | :--- |
| `find /home/analyst/projects` | Lista todos los archivos y carpetas a partir del directorio `projects`. |
| `find /home/analyst/projects -name "*log*"` | Busca archivos que contengan `log` en su nombre (**sensible a mayúsculas**). |
| `find /home/analyst/projects -iname "*log*"` | Busca archivos que contengan `log` en su nombre (**ignora mayúsculas/minúsculas**). |
| `find /home/analyst/projects -mtime -3` | Encuentra archivos modificados en los **últimos 3 días**. |
| `find /home/analyst/projects -mmin -15` | Encuentra archivos modificados en los **últimos 15 minutos** (clave en respuesta a incidentes). |
| `grep OS updates.txt` | Busca y devuelve todas las líneas dentro de `updates.txt` que contengan la cadena `OS`. |
| `ls /home/analyst/reports \| grep users` | **Tubería (`\|`):** Envía la salida del primer comando como entrada del segundo para filtrar resultados. |

---

## 5. Gestión de Usuarios, Grupos y Permisos (*Manage users and their permissions*)

### 🔐 Permisos y Propiedad (`chmod`, `chown`)
* `chmod u+rwx,g+rwx,o+rwx login_sessions.txt` → Añade (`+`) lectura (`r`), escritura (`w`) y ejecución (`x`) a usuario (`u`), grupo (`g`) y otros (`o`).
* `chmod g-rw bonuses.txt` → Quita (`-`) lectura y escritura al grupo (`g`).
* `chmod u=r,g=r,o=r login_sessions.txt` → Asigna exactamente (`=`) solo permiso de lectura a todos.
* `sudo chown fgarcia access.txt` → Cambia el **usuario propietario** del archivo a `fgarcia`.
* `sudo chown :security access.txt` → Cambia el **grupo propietario** del archivo a `security` (usando `:` antes del grupo).

### 👤 Administración de Cuentas y Grupos (`sudo`, `useradd`, `usermod`, `userdel`, `groupdel`)
* `sudo useradd fgarcia` → Crea una nueva cuenta de usuario.
* `sudo useradd -g security fgarcia` → Crea el usuario asignando `security` como su **grupo primario**.
* `sudo useradd -G finance,admin fgarcia` → Crea el usuario añadiéndolo a grupos **suplementarios**.
* `sudo usermod -g executive fgarcia` → Cambia el grupo primario de un usuario existente.
* `sudo usermod -a -G marketing fgarcia` → Añade (`-a`) un grupo suplementario (`-G`) **sin eliminar** sus grupos actuales.
* `sudo usermod -d /home/garcia_f fgarcia` → Cambia el directorio personal (*home*) del usuario.
* `sudo usermod -L fgarcia` → **Bloquea (`-L`)** la cuenta para impedir el inicio de sesión.
* `sudo usermod -l garcia_f fgarcia` → Cambia el nombre de inicio de sesión (*login*) del usuario.
* `sudo userdel fgarcia` → Elimina la cuenta del usuario.
* `sudo userdel -r fgarcia` → Elimina la cuenta del usuario **junto con todos los archivos de su directorio personal**.
* `sudo groupdel accounting` → Elimina un grupo del sistema.

---

## 6. Obtener Ayuda en Linux (*Get help in Linux*)

| Comando / Ejemplo | Descripción |
| :--- | :--- |
| `man chown` | Abre la página completa del manual oficial (*man page*) de un comando. |
| `whatis nano` | Muestra una descripción breve de una sola línea sobre qué hace el comando. |
| `apropos password` | Busca en las descripciones de los manuales todos los comandos relacionados con la palabra clave `password`. |
| `apropos -a graph editor` | Busca comandos cuyas descripciones contengan **ambas** palabras clave (`graph` y `editor`). |
