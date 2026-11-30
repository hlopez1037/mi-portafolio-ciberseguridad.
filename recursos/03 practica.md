---

## Caso #08: Gestión de Directorios y Cadena de Custodia (`mkdir`, `cp`, `mv`, `sudo`, `ls -la`)

### 📋 Escenario
Para preservar la integridad de la evidencia recolectada del ataque SSH, se creó un directorio dedicado de resguardo (`registro_ataques`), se generó una copia de respaldo del archivo de logs y se trasladó la evidencia original verificando su contenido mediante privilegios elevados.

### 🛠️ Comandos Ejecutados y Resultados

1. **Creación de directorio y duplicación de respaldo (`mkdir` y `cp`):**
   ```bash
   mkdir registro_ataques
   cp evidencia_ataque.txt registro_ataques/evidencia_respaldo.txt
   ```
   *Resultado:* Se creó la carpeta `registro_ataques` y se almacenó una copia de seguridad renombrada como `evidencia_respaldo.txt`.

2. **Traslado de evidencia original y verificación (`mv`, `ls` y `sudo ls -la`):**
   ```bash
   mv evidencia_ataque.txt registro_ataques/
   ls
   sudo ls -la registro_ataques/
   ```
   *Resultado:* El archivo original `evidencia_ataque.txt` fue movido fuera del directorio personal hacia `registro_ataques/`, confirmando con `sudo ls -la` la presencia de ambos archivos (455 bytes cada uno).

### 💡 Lecciones Clave Aprendidas
* **`cp` vs. `mv`:** `cp` crea un duplicado independiente manteniendo el archivo origen intacto; `mv` traslada el archivo (o lo renombra si el destino está en la misma ruta) eliminándolo de su ubicación original.
* **Organización de directorios (`mkdir`):** Crear carpetas dedicadas para incidentes evita la pérdida o modificación accidental de archivos de evidencia.
* **Visibilidad total (`sudo ls -la`):** Combinar `sudo` con `ls -la` garantiza visualizar incluso archivos ocultos o protegidos dentro de carpetas restringidas.
