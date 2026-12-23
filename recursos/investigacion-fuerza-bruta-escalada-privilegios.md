# 🔐 Investigación de Fuerza Bruta y Escalada de Privilegios (Análisis de Logs)

## 📋 Resumen Ejecutivo
Este laboratorio documenta la investigación forense basada en registros (*logs*) tras detectar un intento de intrusión sobre un servidor Linux crítico. Mediante la correlación de registros de autenticación (`/var/log/auth.log`) y comandos administrativos, se reconstruye la línea de tiempo del ataque y se proponen controles de endurecimiento (*hardening*).

---

## 🕒 Reconstrucción de la Línea de Tiempo (Correlación de Logs)

```text
[02:14:05] sshd[4812]: Failed password for invalid user admin from 185.220.101.44 port 51234 ssh2
[02:14:07] sshd[4815]: Failed password for invalid user root from 185.220.101.44 port 51238 ssh2
... (420 intentos fallidos en 3 minutos desde 185.220.101.44) ...
[02:17:42] sshd[5190]: Accepted password for jdoe from 185.220.101.44 port 54910 ssh2
[02:18:15] sudo: jdoe : TTY=pts/0 ; PWD=/home/jdoe ; USER=root ; COMMAND=/bin/bash
[02:19:03] useradd[5211]: new user: name=svc_backup, UID=1005, GID=1005, home=/home/svc_backup
[02:19:18] usermod[5215]: add 'svc_backup' to group 'sudo'
```

### Hallazgos Clave del Análisis
1. **Reconocimiento y Fuerza Bruta (`02:14:05` - `02:17:41`):** La IP externa `185.220.101.44` ejecutó un ataque de diccionario automatizado contra usuarios comunes (`admin`, `root`) generando múltiples eventos `Failed password`.
2. **Acceso Inicial Comprometido (`02:17:42`):** El atacante logró autenticar exitosamente con la cuenta legítima `jdoe` (`Accepted password`), evidenciando uso de contraseña débil y ausencia de llaves SSH.
3. **Escalada de Privilegios (`02:18:15`):** El usuario comprometido ejecutó `sudo /bin/bash`, obteniendo una consola interactiva con privilegios totales de `root`.
4. **Persistencia (`02:19:03` - `02:19:18`):** Creación de una cuenta oculta con nombre administrativo (`svc_backup`) y asignación inmediata al grupo `sudo` para mantener acceso futuro.

---

## 🛠️ Acciones de Remediación y Controles de Auditoría

| Nivel de Control | Acción Técnica Implementada | Estándar / Marco de Referencia |
|---|---|---|
| **Identidad y Acceso** | Deshabilitar inicio de sesión SSH por contraseña (`PasswordAuthentication no`) y exigir llaves criptográficas + MFA. | NIST SP 800-53 (IA-2) / CIS Benchmark |
| **Privilegios Mínimos** | Revocar permisos `sudo` genéricos de `jdoe` y restringir ejecución únicamente a binarios específicos requeridos. | ISO/IEC 27001 (A.5.15 / A.8.2) |
| **Detección Automatizada** | Implementar **Fail2Ban** para bloquear automáticamente IPs tras 5 intentos fallidos en 10 minutos y alertar al SIEM. | NIST SP 800-53 (AC-7) |
| **Integridad de Cuentas** | Eliminar el usuario no autorizado `svc_backup` y auditar claves en `~/.ssh/authorized_keys` de todos los usuarios. | SOC 2 (CC6.1 - Control de Acceso) |
