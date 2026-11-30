---

## Caso #06: Configuración de Red, Contraseñas y Grupos (`ip a`, `passwd`, `usermod`)

### 📋 Escenario
Se verificó la dirección IP de la estación de trabajo en Linux, se estableció una contraseña inicial para la cuenta de la analista `sofia` y se le asignó pertenencia al grupo operativo `soc_team` aplicando el principio de mínimo privilegio.

### 🛠️ Comandos Ejecutados y Resultados

1. **Consulta de interfaces de red e IP (`ip a`):**
   ```bash
   ip a
   ```
   *Resultado:* Se identificó la interfaz activa `eth0` con la dirección IPv4 `192.168.1.45/24` (equivalente a `ipconfig` en Windows).

2. **Asignación de contraseña y pertenencia a grupo (`sudo passwd` y `sudo usermod -aG`):**
   ```bash
   sudo passwd sofia
   sudo usermod -aG soc_team sofia
   id sofia
   ```
   *Resultado:* Se configuró la contraseña de `sofia` y se añadió al grupo `soc_team` (GID 1005) conservando su grupo primario.

### 💡 Lecciones Clave Aprendidas
* **Red en Linux vs. Windows:** En Linux se emplea `ip a` (o `ifconfig`) para inspeccionar interfaces y direcciones IP, mientras que en Windows se utiliza `ipconfig`.
* **Gestión de contraseñas (`passwd`):** Un administrador usa `sudo passwd <usuario>` para asignar o restablecer credenciales.
* **Añadir usuarios a grupos (`usermod -aG`):** La opción `-a` (*append*) junto con `-G` (*Group*) garantiza que el usuario se sume al nuevo grupo sin perder los grupos a los que ya pertenecía.
