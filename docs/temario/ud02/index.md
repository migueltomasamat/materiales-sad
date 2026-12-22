---
hide:
  - navigation
---

# UD2. Mecanismos de seguridad activa, PKI y detección de intrusiones

| Propiedad | Detalle |
| :--- | :--- |
| **Resultado de aprendizaje** | [RA2. Implanta mecanismos de seguridad activa, seleccionando y ejecutando contramedidas ante amenazas o ataques al sistema.](../../guia/resultados-aprendizaje/ra2.md) |
| **Peso en el módulo** | **15 %** (`CE2a`–`CE2i`) |
| **Temas clave** | Taxonomía de malware y anatomía de ataques, autenticidad de software y parcheo (`unattended-upgrades`, `AIDE`), análisis controlado (*sandbox*), antimalware y defensa activa (`ClamAV`, `Fail2ban`, `Lynis`), infraestructura de clave pública (**PKI X.509**, CA privada OpenSSL, SAN, ACME/Let's Encrypt, CRL/OCSP), seguridad inalámbrica (**WPA3-SAE** y **802.1X/RADIUS**), inventario de puertos (`ss`/`nmap`) e **IDS/IPS/SIEM** (`Suricata`, `Wazuh`) |
| **Boletín práctico** | [Boletín UD2 — Actividades y casos prácticos](../../ejercicios/ud02.md) |

---

## 1. Amenazas lógicas, anatomía de ataques y autenticidad del software

La **seguridad activa** comprende el conjunto de controles técnicos desplegados para **prevenir, detectar y contener** ataques mientras el sistema opera:

- **Malware habitual:** *ransomware* (cifrado + extorsión), troyanos de acceso remoto (RAT), gusanos de propagación lateral, *rootkits* en espacio de usuario o kernel, *spyware/infostealers* y *botnets*.
- **Anatomía de un ataque (*Cyber Kill Chain* / MITRE ATT&CK):** Reconocimiento → Acceso inicial → Ejecución → Persistencia → Escalada de privilegios → Movimiento lateral → Exfiltración o impacto.
- **Autenticidad y parcheo continuo:** instalar solo desde repositorios firmados con GPG, verificar sumas `SHA-256`, habilitar actualizaciones automáticas de seguridad (`unattended-upgrades` en Debian/Ubuntu) y controlar integridad de ficheros críticos con **`AIDE`** o **`Wazuh FIM`**.

```bash
# Comprobar actualizaciones de seguridad pendientes y firmas de repositorios APT
sudo apt update && apt list --upgradable
sudo apt install -y unattended-upgrades apt-listchanges
sudo dpkg-reconfigure -plow unattended-upgrades

# Verificar integridad de paquetes instalados en Debian/Ubuntu
sudo apt install -y debsums && sudo debsums -s
```

---

## 2. Análisis controlado, antimalware y respuesta activa

Antes de analizar una muestra sospechosa o reproducir un ataque, **jamás** se trabaja sobre equipos de producción: se utiliza una máquina virtual aislada (*host-only* sin salida a Internet) con instantánea limpia previa (*snapshot*). En laboratorio se emplea la cadena estándar inocua **EICAR** para validar detectores sin riesgo real.

### Protección en Linux: `ClamAV`, `Fail2ban` y auditoría `Lynis`

```bash
# 1. Antimalware ClamAV (actualización de firmas y análisis de directorio)
sudo apt install -y clamav clamav-daemon
sudo systemctl stop clamav-freshclam && sudo freshclam && sudo systemctl start clamav-freshclam
clamscan -ri --move=/var/quarantine /srv/uploads

# 2. Defensa contra fuerza bruta con Fail2ban (/etc/fail2ban/jail.local)
cat <<'EOF' | sudo tee /etc/fail2ban/jail.local
[DEFAULT]
bantime  = 1h
findtime = 10m
maxretry = 5
banaction = nftables-multiport

[sshd]
enabled = true
EOF
sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
```

---

## 3. Infraestructura de Clave Pública (PKI), certificados X.509 y TLS

Para garantizar identidad y cifrado en redes públicas se emplea una **PKI (*Public Key Infrastructure*)** basada en certificados digitales **X.509 v3**:

- **CA (*Certificate Authority*):** entidad que firma certificados vinculando una clave pública a uno o varios dominios (**SAN — *Subject Alternative Name***, obligatorio en navegadores modernos).
- **Cadena de confianza:** Certificado de servidor → CA Intermedia → CA Raíz (instalada en el almacén de confianza del sistema operativo/navegador).
- **Automatización en Internet:** protocolo **ACME** con **Let's Encrypt** (`certbot` / Caddy) para emisión y renovación gratuita cada 90 días.
- **Revocación:** listas **CRL** y protocolo en línea **OCSP** (*OCSP Stapling* en Nginx/Apache).

<iframe class="anatomy-embed" src="../../assets/ud02/pki-cadena-confianza-tls.html" loading="lazy"></iframe>

```bash
# Crear CA privada de laboratorio (ECDSA P-256) y firmar un certificado con SAN
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out ca.key
openssl req -x509 -new -key ca.key -sha256 -days 1825 -subj "/CN=ASIR Lab Root CA" -out ca.crt

openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out srv.key
openssl req -new -key srv.key -subj "/CN=portal.asir.local" -out srv.csr
printf "subjectAltName=DNS:portal.asir.local,IP:10.50.10.10\n" > san.ext
openssl x509 -req -in srv.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out srv.crt -days 365 -sha256 -extfile san.ext

# Verificar la cadena de confianza completa
openssl verify -CAfile ca.crt srv.crt
```

---

## 4. Seguridad en redes inalámbricas, inventario de servicios e IDS/IPS

### Seguridad Wi-Fi corporativa

| Estándar | Cifrado / autenticación | Estado en 2026 |
| :--- | :--- | :--- |
| WEP / WPA (TKIP) | RC4 / TKIP | **Completamente roto** (prohibido) |
| WPA2-Personal (PSK) | AES-CCMP + clave compartida | Aceptable solo en doméstico con clave larga; vulnerable a diccionario *offline* |
| **WPA3-Personal (SAE)** | Intercambio *Dragonfly* + **PMF (802.11w)** obligatorio | Recomendado en pequeñas oficinas; inmune a ataques de diccionario *offline* |
| **WPA2/WPA3-Enterprise** | **802.1X + RADIUS (EAP-TLS)** + VLAN dinámica | **Estándar corporativo:** credenciales individuales o certificados por dispositivo |

### Inventario de servicios expuestos y detección de intrusiones (IDS/IPS/SIEM)

Cada puerto abierto innecesario amplía la superficie de ataque. Audita periódicamente tanto desde el propio host (`ss -tulnp`) como desde la red (`nmap -sV -sC 10.50.10.0/24`) y deshabilita cualquier servicio no autorizado (`systemctl disable --now ...`).

<iframe class="anatomy-embed" src="../../assets/ud02/defensa-activa-ids-siem.html" loading="lazy"></iframe>

- **NIDS / NIPS (red):** **`Suricata`** inspecciona tráfico en tiempo real mediante reglas (Emerging Threats) generando alertas JSON (`eve.json`) o bloqueando en modo *inline* (IPS).
- **HIDS / SIEM (host y correlación):** **`Wazuh`** combina monitorización de integridad de archivos (FIM), análisis de logs, detección de vulnerabilidades y respuesta activa centralizada.

---

## 5. Actividades de la unidad

| Actividad | Enfoque | Criterios | Enlace |
| :---: | :--- | :---: | :---: |
| **Act. 1** | Taxonomía de amenazas, anatomía de ataques y verificación de software/parches | `CE2a`, `CE2b`, `CE2c` | [Ir a Act. 1](../../ejercicios/ud02.md#act-1-amenazas-parches-integridad) |
| **Act. 2** | Laboratorio aislado de detección (`EICAR` + `ClamAV`) y contención con `Fail2ban` | `CE2d`, `CE2e` | [Ir a Act. 2](../../ejercicios/ud02.md#act-2-sandbox-clamav-fail2ban) |
| **Act. 3** | Despliegue de CA privada con OpenSSL, certificados X.509 con SAN y validación TLS 1.3 | `CE2f` | [Ir a Act. 3](../../ejercicios/ud02.md#act-3-pki-certificados-tls) |
| **Act. 4** | Evaluación de seguridad Wi-Fi (WPA3-SAE vs. 802.1X) e inventario de servicios (`ss`/`nmap`) | `CE2g`, `CE2h` | [Ir a Act. 4](../../ejercicios/ud02.md#act-4-wifi-inventario-servicios) |
| **Act. 5** | Clasificación e implantación básica de detección de intrusiones (`Suricata` / `Wazuh`) | `CE2i` | [Ir a Act. 5](../../ejercicios/ud02.md#act-5-ids-ips-suricata-wazuh) |

---

## 6. Recursos y lecturas complementarias

- [Suricata User Guide — NIDS/NIPS de código abierto](https://docs.suricata.io/)
- [Wazuh Documentation — Open Source SIEM & XDR](https://documentation.wazuh.com/)
- [Manual de auditoría y hardening Linux](../../recursos/manuales/auditoria-hardening-linux.md)
- [Vídeos explicativos de la UD2](../../recursos/videos.md#ud2-seguridad-activa-pki-y-deteccion-de-intrusiones)
