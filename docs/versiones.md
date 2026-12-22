---
hide:
  - navigation
---

# Historial de versiones

Los apuntes de **Seguridad y Alta Disponibilidad (2.º ASIR)** siguen [**Versionado Semántico (`MAJOR.MINOR.PATCH`)**](https://semver.org/lang/es/) para facilitar el seguimiento de cambios entre cursos y revisiones:

| Segmento | Cuándo se incrementa | Ejemplo |
| :---: | :--- | :--- |
| **`MAJOR`** | Renovación de curso con cambio mayor de *stack* o reorganización profunda del temario | `1.0.0` → `2.0.0` |
| **`MINOR`** | Nuevas figuras interactivas, manuales, ejercicios, rúbricas, secciones o mejoras del portal | `1.0.0` → `1.1.0` |
| **`PATCH`** | Corrección de erratas, enlaces, ejemplos concretos o pequeños ajustes de estilo | `1.0.0` → `1.0.1` |

---

## `v1.0.0` *(22 de diciembre de 2026)*

Primera publicación estable y completa del portal público de apuntes con **Zensical** y **GitHub Pages**, redactado desde cero a partir del currículo oficial (RD 1629/2009 y Orden 36/2012 CV):

- **Guía didáctica y evaluación:** guía consolidada en una página, tabla interactiva filtrable con los **58 criterios de evaluación** (`RA1`–`RA7`), instrumentos de evaluación, bibliografía con portadas SVG locales y **7 rúbricas detalladas de 5 niveles**.
- **Temario completo (`UD1`–`UD7`) y 7 boletines prácticos:**
  - **UD1:** tríada CIA, seguridad física y ambiental (SAI, RAID), seguridad lógica, backups `3-2-1-1-0` (`BorgBackup`/`Restic`), vulnerabilidades e ingeniería social, contraseñas y biometría, criptografía moderna (`AES-256-GCM`, `SHA-256`/`Argon2id`, `Ed25519`), protección perimetral y análisis forense.
  - **UD2:** amenazas lógicas y malware, verificación de integridad/actualizaciones, anatomía de ataques, análisis controlado, antimalware y EDR/HIDS (`ClamAV`, `Fail2ban`, `Wazuh`), PKI X.509 (`OpenSSL`, `Let's Encrypt`), seguridad Wi-Fi (`WPA3`), inventario de servicios y sistemas IDS/IPS (`Suricata`).
  - **UD3:** escenarios de fortificación, zonas perimetrales y DMZ (débil y fuerte), protocolos seguros (`TLS 1.3`, `SSH`, `IPsec`, `WireGuard`), despliegue de VPN a nivel de red y aplicación, pasarelas de acceso remoto, autenticación MFA y servidor remoto RADIUS/LDAP.
  - **UD4:** taxonomía y niveles de filtrado de cortafuegos, planificación de zonas, reglas *stateful* con `nftables` y `ufw`, revisión de logs, soluciones software y hardware (`OPNsense`/`pfSense`), diagnóstico de conectividad y documentación técnica.
  - **UD5:** tipos de servidores proxy, instalación y caché con `Squid`, autenticación, proxy transparente integrado con `nftables`, filtrado web por ACLs, diagnóstico de clientes, monitorización gráfica, proxy inverso con `Nginx`/`HAProxy` y documentación.
  - **UD6:** fundamentos de alta disponibilidad (SLA, RTO, RPO), redundancia hardware y almacenamiento (RAID, ZFS, Ceph, DRBD), virtualización (`Proxmox VE`, KVM, Docker), servidores redundantes con `Keepalived` (VRRP), balanceo con `HAProxy`, clústeres, escalabilidad y documentación.
  - **UD7:** legislación de protección de datos (`RGPD` y `LOPDGDD`), control de accesos, figuras legales y derechos ARSULIPO, brechas en 72 h, `LSSI-CE`, normas de gestión de seguridad (`ENS` RD 311/2022, `ISO/IEC 27001`, Directiva `NIS2`) y cumplimiento ético-legal.
- **14 figuras interactivas HTML autocontenidas** (2 por unidad didáctica) adaptadas a modo claro y oscuro, con controles explícitos y reproducción paso a paso.
- **Recursos completos:** 3 manuales transversales, bibliografía comentada, vídeos explicativos, referencias oficiales y enlaces técnicos.
- **Exportación a PDF:** botón de impresión/PDF en el header con maquetación A4 limpia.

---

[:lucide-arrow-left: Volver al inicio](index.md) · [Etiquetas y releases en GitHub](https://github.com/migueltomasamat/materiales-sad/tags)
