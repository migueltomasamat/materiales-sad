---
hide:
  - navigation
---

# UD3. Acceso remoto seguro, VPN y seguridad perimetral

| Propiedad | Detalle |
| :--- | :--- |
| **Resultado de aprendizaje** | [RA3. Implanta técnicas seguras de acceso remoto a un sistema informático, interpretando y aplicando el plan de seguridad.](../../guia/resultados-aprendizaje/ra3.md) |
| **Peso en el módulo** | **15 %** (`CE3a`–`CE3g`) |
| **Temas clave** | Escenarios de fortificación perimetral, segmentación de zonas (**WAN / DMZ / LAN / Gestión**), protocolos seguros (TLS 1.3, SSHv2, **WireGuard**, IPsec IKEv2, OpenVPN), despliegue de VPN *road-warrior* y *site-to-site*, pasarela bastión **OpenSSH** endurecida (Ed25519 + MFA TOTP + `ProxyJump`) y autenticación centralizada con **FreeRADIUS / LDAP** |
| **Boletín práctico** | [Boletín UD3 — Actividades y casos prácticos](../../ejercicios/ud03.md) |

---

## 1. Seguridad perimetral y zonificación del riesgo (DMZ)

Cuando una organización publica servicios en Internet o ofrece teletrabajo, conectar todos los servidores a la misma red plana implica que el compromiso de un servidor web público expone inmediatamente las bases de datos y los puestos internos.

La **seguridad perimetral** segmenta la red por niveles de confianza:

- **WAN (Internet — confianza cero):** origen de todo el tráfico no controlado.
- **DMZ (*Demilitarized Zone* — confianza baja):** aloja únicamente los servidores accesibles desde el exterior (proxy inverso, correo entrante, DNS público, pasarela VPN). **Nunca** puede iniciar conexiones hacia la LAN interna; solo responde o accede a puertos estrictamente autorizados.
- **LAN interna (confianza media/alta):** puestos de trabajo, directorio corporativo, bases de datos y aplicaciones internas.
- **Red de gestión (*OOB / Management*):** acceso SSH/Proxmox/switches reservado únicamente a administradores mediante bastión o VPN.

<iframe class="anatomy-embed" src="../../assets/ud03/arquitectura-dmz-perimetral.html" loading="lazy"></iframe>

---

## 2. Protocolos seguros de comunicación y VPN

| Protocolo | Capa | Criptografía moderna | Ventajas principales |
| :--- | :---: | :--- | :--- |
| **WireGuard** | L3 (UDP `51820`) | ChaCha20-Poly1305, Curve25519, BLAKE2s | Integrado en kernel Linux, rendimiento nativo altísimo, ~4 000 líneas de código, reconexión instantánea |
| **IPsec (IKEv2)** | L3 (UDP `500`/`4500`, ESP) | AES-GCM, SHA-256, DH Grupo 14+ | Estándar universal para túneles *site-to-site* entre routers/firewalls corporativos |
| **OpenVPN** | L2/L3 (UDP/TCP `1194`/`443`) | TLS 1.3 + AES-256-GCM (DCO) | Atraviesa cortafuegos restrictivos (puerto TCP `443`), soporte PKI maduro |
| **OpenSSH (SSHv2)** | L7 (TCP `22`) | Ed25519, ChaCha20-Poly1305 / AES-GCM | Administración remota, SFTP, salto seguro (`ProxyJump`) y reenvío de puertos (`-L`/`-D`) |

<iframe class="anatomy-embed" src="../../assets/ud03/tunel-vpn-wireguard-ssh.html" loading="lazy"></iframe>

---

## 3. Despliegue de VPN con **WireGuard** en Linux

```bash
# 1. Generar par de claves del servidor WireGuard (permisos estrictos)
umask 077
wg genkey | tee /etc/wireguard/server.key | wg pubkey > /etc/wireguard/server.pub
```

Fichero `/etc/wireguard/wg0.conf` en la pasarela Linux (habilitando previamente `net.ipv4.ip_forward = 1` en `/etc/sysctl.d/99-vpn.conf`):

```ini
[Interface]
Address = 10.66.66.1/24
ListenPort = 51820
PrivateKey = <CLAVE_PRIVADA_SERVIDOR>

# Cliente administrador (road-warrior) con clave precompartida adicional (PSK)
[Peer]
PublicKey = <CLAVE_PUBLICA_CLIENTE>
PresharedKey = <CLAVE_PSK_OPCIONAL>
AllowedIPs = 10.66.66.2/32
```

```bash
sudo systemctl enable --now wg-quick@wg0
sudo wg show   # Verificar handshake, IP remota y tráfico cifrado
```

En el cliente, configurar `AllowedIPs = 10.50.0.0/16` implementa ***split-tunneling*** (solo el tráfico corporativo entra por el túnel), mientras que `AllowedIPs = 0.0.0.0/0, ::/0` fuerza todo el tráfico por la VPN corporativa.

---

## 4. Pasarela bastión **OpenSSH** (Ed25519 + MFA) y autenticación centralizada

### Endurecimiento de `/etc/ssh/sshd_config.d/99-bastion.conf`

```text
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication yes
PubkeyAuthentication yes
AuthenticationMethods publickey,keyboard-interactive
AllowUsers admin_asir
MaxAuthTries 3
ClientAliveInterval 300
ClientAliveCountMax 2
AllowAgentForwarding no
X11Forwarding no
```

- **Segundo factor (MFA):** instalar `libpam-google-authenticator`, configurar `google-authenticator` en la cuenta y añadir `auth required pam_google_authenticator.so` en `/etc/pam.d/sshd`. Así SSH exige **llave criptográfica Ed25519 + código TOTP de 6 dígitos**.
- **Salto limpio a servidores internos (`ProxyJump`):** desde el portátil del administrador (`~/.ssh/config`), `ssh -J admin_asir@bastion.empresa.es srv-bd-interno` evita copiar jamás claves privadas al servidor bastión.

### Autenticación remota centralizada con **FreeRADIUS** (o LDAP/SSSD)

Cuando la organización crece, gestionar usuarios locales en cada pasarela VPN o router resulta inmanejable. Un servidor **FreeRADIUS** (UDP `1812` autenticación / `1813` *accounting*) o un directorio **LDAP sobre TLS (`ldaps://`)** centraliza credenciales, grupos y revocación inmediata de bajas:

```bash
# Prueba de verificación contra FreeRADIUS desde la pasarela
radtest admin_vpn 'ClaveFuerte#2026' 10.50.20.5 1812 'SecretoCompartidoRADIUS'
```

---

## 5. Actividades de la unidad

| Actividad | Enfoque | Criterios | Enlace |
| :---: | :--- | :---: | :---: |
| **Act. 1** | Diseño de arquitectura perimetral (WAN / DMZ / LAN / Gestión) y selección de protocolos seguros | `CE3a`, `CE3b`, `CE3c` | [Ir a Act. 1](../../ejercicios/ud03.md#act-1-perimetro-dmz-protocolos) |
| **Act. 2** | Despliegue de VPN de red con **WireGuard** (*road-warrior* y verificación con `wg show`/`tcpdump`) | `CE3d`, `CE3e` | [Ir a Act. 2](../../ejercicios/ud03.md#act-2-vpn-wireguard-pasarela) |
| **Act. 3** | Pasarela bastión **OpenSSH** endurecida con llaves **Ed25519**, MFA TOTP y `ProxyJump` | `CE3d`, `CE3e`, `CE3f` | [Ir a Act. 3](../../ejercicios/ud03.md#act-3-bastion-openssh-mfa) |
| **Act. 4** | Integración de servidor de autenticación centralizado (**FreeRADIUS** o **LDAP**) con la pasarela | `CE3f`, `CE3g` | [Ir a Act. 4](../../ejercicios/ud03.md#act-4-autenticacion-remota-radius) |

---

## 6. Recursos y lecturas complementarias

- [WireGuard — Quick Start & Protocol Whitepaper](https://www.wireguard.com/quickstart/)
- [OpenSSH Manual Pages (`sshd_config`, `ssh_config`)](https://man.openbsd.org/sshd_config)
- [FreeRADIUS Official Documentation](https://www.freeradius.org/documentation/)
- [Manual de OpenSSL, PKI y WireGuard](../../recursos/manuales/openssl-pki-wireguard.md)
- [Vídeos explicativos de la UD3](../../recursos/videos.md#ud3-acceso-remoto-seguro-vpn-y-seguridad-perimetral)
