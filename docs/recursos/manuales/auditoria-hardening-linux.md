---
hide:
  - navigation
---

# Guía de auditoría y hardening en servidores Linux

Lista de comprobación operativa para reducir la superficie de ataque, verificar la integridad de paquetes y depurar incidentes en Debian/Ubuntu Server (`UD1`, `UD2` y `UD4`).

---

## 1. Inventario de servicios, puertos y procesos

Antes de aplicar cualquier cortafuegos o parche, identifica qué está escuchando en el equipo:

```bash
# Puertos TCP/UDP en escucha con proceso y PID
sudo ss -tulnp

# Servicios systemd habilitados al arranque
systemctl list-unit-files --type=service --state=enabled

# Verificar conexiones activas establecidas
sudo ss -tupn state established
```

Cualquier servicio que no tenga justificación operativa debe detenerse y deshabilitarse (`sudo systemctl disable --now <servicio>`). Los servicios locales (bases de datos, Redis, PHP-FPM) deben escuchar exclusivamente en `127.0.0.1` o en una interfaz privada.

---

## 2. Verificación de parches e integridad de paquetes

```bash
# Comprobar actualizaciones de seguridad pendientes (Debian/Ubuntu)
sudo apt update && apt list --upgradable

# Activar actualizaciones automáticas de seguridad
sudo apt install -y unattended-upgrades apt-listchanges
sudo dpkg-reconfigure -plow unattended-upgrades

# Verificar integridad de archivos instalados por paquetes APT
sudo apt install -y debsums
sudo debsums -c
```

---

## 3. Endurecimiento del núcleo (`sysctl`) y políticas de contraseñas

Crea `/etc/sysctl.d/99-sad-hardening.conf`:

```ini
# Protección contra IP spoofing (Reverse Path Filtering)
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1

# Mitigación SYN flood
net.ipv4.tcp_syncookies = 1

# Ignorar redirecciones ICMP y paquetes source-routed
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.all.accept_source_route = 0
net.ipv6.conf.all.accept_redirects = 0

# Restringir acceso al búfer dmesg y punteros del kernel
kernel.dmesg_restrict = 1
kernel.kptr_restrict = 2
```

Aplica los cambios con `sudo sysctl --system`.

---

## 4. Auditoría automatizada con Lynis y bloqueo con Fail2ban

```bash
# Auditoría completa del sistema con puntuación de hardening
sudo apt install -y lynis
sudo lynis audit system --quick

# Estado de cárceles Fail2ban (usando nftables como backend)
sudo fail2ban-client status
sudo fail2ban-client status sshd
```

---

## 5. Diagnóstico rápido de registros (`journalctl` y logs)

```bash
# Intentos fallidos de autenticación SSH recientes
sudo journalctl -u ssh -n 50 --no-pager

# Eventos de cortafuegos nftables registrados por el kernel
sudo journalctl -k --grep="NFT-DROP" --since "1 hour ago"

# Últimos inicios de sesión exitosos y fallidos
last -n 15
sudo lastb -n 15
```

---

[:lucide-arrow-left: Volver a Manuales adicionales](index.md)
