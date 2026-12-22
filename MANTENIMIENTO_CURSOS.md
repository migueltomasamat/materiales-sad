# Guía de mantenimiento anual (curso a curso)

Este documento recopila los elementos del repositorio que **cambian de un curso escolar a otro** (versiones del *stack*, normativa, herramientas de laboratorio y fechas) para actualizar el módulo sin dejar referencias obsoletas.

---

## 1. Variables del curso actual (`2026-2027`)

| Variable | Valor actual | Dónde aparece / qué revisar al cambiar de curso |
| :--- | :--- | :--- |
| **Curso escolar** | `2026-2027` | `docs/index.md`, `docs/guia/index.md`, `CHANGELOG.md`, `docs/versiones.md` |
| **Stack de seguridad y cifrado** | `OpenSSL 3.x`, `BorgBackup` / `Restic`, `AES-256-GCM`, `SHA-256`/`SHA-3`, `Argon2id`, `Ed25519`, `TLS 1.3`, `Let's Encrypt` | `UD1`, `UD2`, `UD3`, manual `openssl-pki-wireguard.md` |
| **Defensa activa y acceso remoto** | `OpenSSH 9.x` (Ed25519 + MFA TOTP/FIDO2), `WireGuard`, `OpenVPN`/`IPsec`, `Fail2ban`, `Wazuh`, `Suricata`, `ClamAV`, `Lynis` | `UD2`, `UD3`, manual `auditoria-hardening-linux.md` |
| **Perímetro, proxy y HA** | `nftables`, `ufw`, `OPNsense`/`pfSense`, `Squid 6.x`, `Nginx`, `HAProxy 3.x`, `Keepalived (VRRP)`, `Proxmox VE 8.x` / `KVM` / `Docker` | `UD4`, `UD5`, `UD6`, manual `laboratorio-dmz-ha-docker.md` |
| **Marco normativo vigente** | `RGPD (UE 2016/679)`, `LOPDGDD (LO 3/2018)`, `LSSI-CE (Ley 34/2002)`, `ENS (RD 311/2022)`, `ISO/IEC 27001:2022`, `Directiva NIS2` | `UD7`, `docs/ejercicios/ud07.md`, `docs/recursos/referencias.md` |
| **Versión de Zensical** | `uvx zensical` | `.github/workflows/docs.yml` y `zensical.toml` |

---

## 2. Checklist para renovar el repositorio al inicio de curso

1. Revisar versiones LTS de distribuciones Linux de laboratorio (Debian 12/13, Ubuntu 24.04/26.04 LTS), OpenSSL, nftables, Squid, HAProxy y Proxmox VE.
2. Verificar novedades normativas (transposición española de la Directiva NIS2, guías CCN-CERT del ENS y resoluciones AEPD).
3. Sincronizar `VERSION`, `CHANGELOG.md`, `docs/versiones.md`, `docs/index.md` y `copyright` en `zensical.toml`.
4. Ejecutar `audit_site.py audit` y `uvx zensical build --clean` (`No issues found`) antes de hacer `push` a `main` y crear el tag SemVer.
