---
hide:
  - navigation
---

# Temario

Unidades didácticas completas del módulo **Seguridad y Alta Disponibilidad (`0378` · 2.º ASIR)**. Cada unidad se presenta consolidada en una sola página con fundamentos técnicos actualizados a 2026, configuraciones reales verificables en Linux/Docker/Proxmox, figuras interactivas autocontenidas y enlaces directos a su boletín de prácticas.

| Unidad | Título | RA asociado | Contenidos principales | Teoría | Boletín |
| :---: | :--- | :---: | :--- | :---: | :---: |
| **UD1** | Seguridad física, lógica, criptografía y análisis forense | `RA1` *(15 %)* | Tríada CIA, CPD/SAI/RAID, backups `3-2-1-1-0` (`BorgBackup`/`Restic`), vulnerabilidades, ingeniería social, contraseñas, biometría, criptografía (`AES-256-GCM`, `Argon2id`, `Ed25519`), perímetro y forense | [Abrir UD1](ud01/index.md) | [Boletín UD1](../ejercicios/ud01.md) |
| **UD2** | Mecanismos de seguridad activa, PKI y detección de intrusiones | `RA2` *(15 %)* | Amenazas lógicas y malware, autenticidad de paquetes y parches, anatomía de ataques, análisis controlado, antimalware/EDR (`ClamAV`, `Fail2ban`, `Wazuh`), PKI X.509 (`OpenSSL`/`Let's Encrypt`), Wi-Fi `WPA3`, inventario de servicios e IDS/IPS (`Suricata`) | [Abrir UD2](ud02/index.md) | [Boletín UD2](../ejercicios/ud02.md) |
| **UD3** | Acceso remoto seguro, VPN y seguridad perimetral | `RA3` *(15 %)* | Fortificación de redes internas, zonas perimetrales y DMZ (débil y fuerte), protocolos seguros (`TLS 1.3`, `SSH`, `IPsec`, `WireGuard`), VPN de red y aplicación, pasarela de acceso, MFA y servidor remoto RADIUS/LDAP | [Abrir UD3](ud03/index.md) | [Boletín UD3](../ejercicios/ud03.md) |
| **UD4** | Cortafuegos y filtrado de tráfico en red | `RA4` *(15 %)* | Tipos y funciones de cortafuegos, niveles de filtrado, planificación de zonas, reglas *stateful* con `nftables` y `ufw`, logs, soluciones software/hardware (`OPNsense`/`pfSense`), diagnóstico de conectividad y documentación | [Abrir UD4](ud04/index.md) | [Boletín UD4](../ejercicios/ud04.md) |
| **UD5** | Servidores proxy directos, transparentes e inversos | `RA5` *(15 %)* | Tipos de proxy, `Squid` proxy-caché, autenticación básica/LDAP, modo transparente con `nftables`, restricciones web por ACLs, diagnóstico de clientes, monitorización gráfica, proxy inverso `Nginx`/`HAProxy` y documentación | [Abrir UD5](ud05/index.md) | [Boletín UD5](../ejercicios/ud05.md) |
| **UD6** | Soluciones de alta disponibilidad y virtualización | `RA6` *(15 %)* | Supuestos de HA (SLA, RTO, RPO), hardware redundante, virtualización (`Proxmox VE`/KVM/Docker), servidores redundantes (`Keepalived` VRRP), balanceo con `HAProxy`, almacenamiento redundante (`RAID`/ZFS/Ceph), clústeres, escalabilidad y documentación | [Abrir UD6](ud06/index.md) | [Boletín UD6](../ejercicios/ud06.md) |
| **UD7** | Legislación y normativa sobre seguridad y protección de datos | `RA7` *(10 %)* | RGPD y LOPDGDD, control de accesos a datos personales, figuras legales y derechos ARSULIPO, brechas en 72 h, LSSI-CE, gestión de la seguridad (ENS RD 311/2022, ISO/IEC 27001, Directiva NIS2) y ética profesional | [Abrir UD7](ud07/index.md) | [Boletín UD7](../ejercicios/ud07.md) |
