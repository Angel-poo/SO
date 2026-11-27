# Proyecto Integrador - Administración de Servicios en Ubuntu Server 24.04 LTS

## Estructura del repositorio
- `src/TcpMonitorService.java`: Servidor TCP en Java 21 con manejo de señales (`SIGTERM`/`SIGINT`) y auditoría en log.
- `src/config.properties`: Configuración de puerto (`9090`) y archivo de registro.
- `systemd/tcp-monitor.service`: Unidad de servicio con usuario `tcpmon` y límites cgroups (`MemoryMax=256M`, `CPUQuota=50%`).
- `ssh/99-hardening.conf`: Endurecimiento de SSH (`PermitRootLogin no`, `PasswordAuthentication no`).

## Pasos para desplegar y continuar (Apartados 5 - 8)
1. Cambiar el hostname del servidor al formato `ID-Apellido`:
   `sudo hostnamectl set-hostname <TU_ID>-<TU_APELLIDO>`
2. Crear el usuario de sistema `tcpmon` y carpetas `/opt/tcp-monitor`, `/etc/tcp-monitor` y `/var/log/tcp-monitor` con sus permisos.
3. Editar `src/TcpMonitorService.java` para reemplazar `10161793-Belliard` por tu `ID-Apellido` y compilar con `javac`.
4. Copiar `src/config.properties` a `/etc/tcp-monitor/` y `systemd/tcp-monitor.service` a `/etc/systemd/system/`, recargar `systemctl daemon-reload` y habilitar el servicio.
5. **Importante:** Configurar la llave pública SSH (`authorized_keys`) antes de copiar `ssh/99-hardening.conf` a `/etc/ssh/sshd_config.d/`.
6. Continuar con la validación de `cgroups` (Apartado 5), `tmux` (Apartado 6) y el empaquetado `.deb` (Apartado 7).
