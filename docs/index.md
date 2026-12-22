---
hide:
  - navigation
  - toc
---

# Seguridad y Alta Disponibilidad (SAD)

Apuntes, boletines de prácticas y recursos comunes del módulo **Seguridad y Alta Disponibilidad (`0378`)** — **2.º de ASIR** *(IES Poeta Paco Mollà)*.

**Versión actual:** `v1.0.0` · [Historial de versiones](versiones.md)

!!! info "Contenidos comunes y gestión de grupo"
    En esta web encontrarás la teoría, los boletines de ejercicios y los recursos técnicos comunes del módulo. Las entregas evaluables, plazos concretos, pruebas y avisos particulares de cada grupo se gestionan en **Aules**.

## Acceso rápido

<div class="grid cards" markdown>

-   :lucide-book-open:{ .lg .middle } **Guía del módulo**

    ---

    Guía didáctica de la asignatura, resultados de aprendizaje (`RA1`–`RA7`), filtro interactivo de los 58 criterios de evaluación, rúbricas, bibliografía y contacto del docente.

    [:lucide-arrow-right: Ir a la guía](guia/index.md)

-   :lucide-layers:{ .lg .middle } **Temario**

    ---

    Siete unidades didácticas completas desde la tríada CIA, criptografía y seguridad activa hasta VPN WireGuard, cortafuegos `nftables`, proxies, alta disponibilidad y marco legal RGPD/ENS.

    [:lucide-arrow-right: Explorar el temario](temario/index.md)

-   :lucide-clipboard-list:{ .lg .middle } **Ejercicios y boletines**

    ---

    Boletines de prácticas guiadas y casos reales de endurecimiento, perímetro, balanceo de carga y cumplimiento normativo organizados por unidad didáctica.

    [:lucide-arrow-right: Ver boletines](ejercicios/index.md)

-   :lucide-wrench:{ .lg .middle } **Manuales adicionales**

    ---

    Guías técnicas transversales de **laboratorio DMZ y HA con Docker/KVM**, **OpenSSL/PKI y WireGuard VPN**, y **auditoría y hardening Linux**.

    [:lucide-arrow-right: Consultar manuales](recursos/manuales/index.md)

-   :lucide-book-marked:{ .lg .middle } **Bibliografía del módulo**

    ---

    Manuales y libros de referencia del módulo `0378` con fichas editoriales, ISBN y orientación docente.

    [:lucide-arrow-right: Ver bibliografía](recursos/bibliografia/index.md)

-   :lucide-library:{ .lg .middle } **Vídeos y recursos**

    ---

    Selección de vídeos por unidad, documentación oficial de referencia (CCN-CERT, INCIBE, OpenSSL, WireGuard, nftables, HAProxy) y herramientas de auditoría.

    [:lucide-arrow-right: Abrir recursos](recursos/index.md)

</div>

## Mapa rápido de unidades

| Unidad | Título | Contenidos clave | Teoría | Práctica |
| :---: | :--- | :--- | :---: | :---: |
| **UD1** | Seguridad física, lógica, criptografía y forense | Tríada CIA, seguridad física/SAI/RAID, backups `3-2-1-1-0` (`BorgBackup`/`Restic`), políticas de contraseñas, criptografía (`AES-256-GCM`, `Argon2id`, `Ed25519`) y forense | [Apuntes](temario/ud01/index.md) | [Boletín](ejercicios/ud01.md) |
| **UD2** | Seguridad activa, PKI y detección de intrusiones | Amenazas lógicas y malware, hardening Linux, verificación de paquetes, PKI X.509/OpenSSL/Let's Encrypt, WPA3, control de servicios, Fail2ban, Suricata y Wazuh | [Apuntes](temario/ud02/index.md) | [Boletín](ejercicios/ud02.md) |
| **UD3** | Acceso remoto seguro, VPN y seguridad perimetral | Perímetros y DMZ fuerte/débil, OpenSSH (Ed25519 + MFA), TLS 1.3, VPN con WireGuard/IPsec/OpenVPN, pasarela de acceso y autenticación RADIUS/LDAP | [Apuntes](temario/ud03/index.md) | [Boletín](ejercicios/ud03.md) |
| **UD4** | Cortafuegos y filtrado de tráfico en red | Arquitectura y tipos de cortafuegos, `nftables`, `ufw`, OPNsense/pfSense, políticas stateful WAN/DMZ/LAN, logs, sondeo (`nmap`), diagnóstico y documentación | [Apuntes](temario/ud04/index.md) | [Boletín](ejercicios/ud04.md) |
| **UD5** | Servidores proxy directos, transparentes e inversos | Taxonomía de proxies, Squid proxy-caché, autenticación y ACLs, modo transparente con `nftables`, monitorización gráfica, proxy inverso Nginx/HAProxy y documentación | [Apuntes](temario/ud05/index.md) | [Boletín](ejercicios/ud05.md) |
| **UD6** | Soluciones de alta disponibilidad y virtualización | SLA/RTO/RPO, redundancia hardware y RAID/ZFS/Ceph, Keepalived (VRRP), balanceo con HAProxy, clústeres, virtualización Proxmox VE/KVM/Docker y escalabilidad | [Apuntes](temario/ud06/index.md) | [Boletín](ejercicios/ud06.md) |
| **UD7** | Legislación y normativa sobre seguridad y datos | RGPD, LOPDGDD, figuras legales y derechos ARSULIPO, brechas en 72 h, LSSI-CE, Esquema Nacional de Seguridad (ENS RD 311/2022), ISO/IEC 27001 y Directiva NIS2 | [Apuntes](temario/ud07/index.md) | [Boletín](ejercicios/ud07.md) |

## Anuncios

!!! tip "Bienvenidos al curso 2026-2027"
    Espacio para avisos breves generales del módulo **Seguridad y Alta Disponibilidad (2.º ASIR)**. Recuerda consultar **Aules** para fechas de entrega, criterios de pruebas y convocatorias específicas de tu grupo.

!!! note "Entorno de laboratorio seguro y aislado"
    Todas las prácticas de criptografía, VPN WireGuard, cortafuegos `nftables`, proxy Squid/Nginx, alta disponibilidad con HAProxy + Keepalived y análisis de amenazas se ejecutan exclusivamente en **redes de laboratorio aisladas** (Proxmox VE / KVM / Docker), aplicando siempre principios de ética profesional y cumplimiento legal.
