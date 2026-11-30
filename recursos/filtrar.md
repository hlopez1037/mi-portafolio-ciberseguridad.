---

## Caso #07: Filtrado de Logs, Tuberías (`|`) y Redirección de Evidencia (`grep`, `tail`, `>`)

### 📋 Escenario
Ante un posible ataque de fuerza bruta contra el servicio SSH, se analizó el archivo `/var/log/auth.log` (4,820 líneas) para aislar los intentos fallidos de autenticación y exportar la evidencia a un archivo de reporte.

### 🛠️ Comandos Ejecutados y Resultados

1. **Búsqueda de patrones específicos (`grep`):**
   ```bash
   grep "Failed" /var/log/auth.log
   ```
   *Resultado:* Se identificaron 5 intentos fallidos de inicio de sesión (`Failed password`) originados desde la IP externa `203.0.113.88` contra las cuentas `root`, `admin`, `analyst` y `sofia`.

2. **Encadenamiento de comandos mediante tubería (`|`):**
   ```bash
   grep "Failed" /var/log/auth.log | tail -n 3
   ```
   *Resultado:* Se filtraron únicamente los 3 eventos más recientes del ataque para validar los últimos usuarios objetivo.

3. **Exportación de evidencia a archivo (`touch` y `>`):**
   ```bash
   touch evidencia_ataque.txt
   grep "Failed" /var/log/auth.log > evidencia_ataque.txt
   ```
   *Resultado:* Se generó el archivo `evidencia_ataque.txt` conteniendo exclusivamente las líneas relevantes del incidente.

### 💡 Lecciones Clave Aprendidas
* **Filtrado rápido con `grep`:** Permite extraer líneas que coinciden con una cadena de texto sin necesidad de abrir archivos masivos.
* **Tuberías (`|`):** Conectan la salida estándar de un comando con la entrada de otro para refinar resultados en tiempo real.
* **Redirección (`>`):** Envía la salida de un comando directamente a un archivo nuevo (sobrescribiendo su contenido si ya existía; para añadir sin borrar se usa `>>`).
