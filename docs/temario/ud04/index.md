---
hide:
  - navigation
---

# UD4. Cortafuegos y filtrado de tráfico en red

| Propiedad | Detalle |
| :--- | :--- |
| **Resultado de aprendizaje** | [RA4. Implanta cortafuegos para asegurar un sistema informático, analizando sus prestaciones y controlando el tráfico hacia la red interna.](../../guia/resultados-aprendizaje/ra4.md) |
| **Peso en el módulo** | **15 %** (`CE4a`–`CE4h`) |
| **Temas clave** | Tipos de cortafuegos (*stateless*, *stateful* `conntrack`, WAF, NGFW), niveles de filtrado (L2–L7), arquitectura de *hooks* de **`nftables`**, política *default-deny*, reglas de entrada/reenvío/NAT (SNAT/DNAT) para **DMZ**, registro controlado (`log prefix` + `limit rate`), **`ufw`**, **OPNsense/pfSense** y diagnóstico de conectividad |
| **Boletín práctico** | [Boletín UD4 — Actividades y casos prácticos](../../ejercicios/ud04.md) |

---

## 1. Tipos de cortafuegos y niveles de filtrado

Un **cortafuegos (*firewall*)** inspecciona el tráfico que entra, sale o atraviesa un sistema y decide si permitirlo (`accept`), descartarlo silenciosamente (`drop`) o rechazarlo notificando al origen (`reject`).

| Generación / tipo | Nivel OSI | Capacidades | Ejemplos |
| :--- | :---: | :--- | :--- |
| **Filtrado sin estado (*stateless*)** | L3–L4 | Evalúa cada paquete de forma aislada (IP, puerto, protocolo) | ACLs estándar/extendidas de router |
| **Inspección de estado (*stateful*)** | L3–L4 | Mantiene tabla de conexiones (`conntrack`: `new`, `established`, `related`, `invalid`) | **`nftables`**, `ufw`, **OPNsense / pfSense** |
| **Proxy / WAF (aplicación)** | L7 | Comprende HTTP/DNS/SQL y bloquea ataques OWASP (SQLi, XSS) | ModSecurity, Coraza, Cloudflare WAF |
| **NGFW (*Next-Generation Firewall*)** | L3–L7 | Combina *stateful*, IPS integrado, identificación de aplicaciones y TLS inspection | OPNsense + Suricata, FortiGate, Palo Alto |

---

## 2. Arquitectura moderna en Linux: **`nftables`**

En Debian 12/13 y Ubuntu 24.04+, **`nftables`** sustituye por completo al antiguo `iptables`/`ip6tables`, unificando IPv4 e IPv6 en la familia **`inet`** con recarga atómica de reglas, conjuntos (*sets*) de alto rendimiento y menor consumo de CPU.

### Recorrido de paquetes por los *hooks* de `netfilter`

- **Tráfico dirigido al propio servidor:** `prerouting` → decisión de enrutamiento → **`input`** → proceso local.
- **Tráfico originado por el servidor:** proceso local → **`output`** → `postrouting`.
- **Tráfico que atraviesa el cortafuegos (router/DMZ):** `prerouting` (DNAT) → decisión de enrutamiento → **`forward`** → `postrouting` (SNAT / `masquerade`).

<iframe class="anatomy-embed" src="../../assets/ud04/flujo-paquetes-nftables.html" loading="lazy"></iframe>

---

## 3. Política *default-deny* y DMZ en `/etc/nftables.conf`

La regla de oro de todo cortafuegos es **denegar todo por defecto (`policy drop`)** y abrir exclusivamente los flujos documentados en la matriz de seguridad.

<iframe class="anatomy-embed" src="../../assets/ud04/politica-filtrado-dmz.html" loading="lazy"></iframe>

```nft
#!/usr/sbin/nft -f
flush ruleset

define IF_WAN = "eth0"
define IF_DMZ = "eth1"
define IF_LAN = "eth2"
define WEB_DMZ = 10.50.10.10

table inet filter {
    set admin_ips {
        type ipv4_addr
        elements = { 10.50.20.5, 10.66.66.2 }
    }

    chain input {
        type filter hook input priority 0; policy drop;

        iif "lo" accept
        ct state established,related accept
        ct state invalid drop

        # ICMP limitado para diagnóstico y descubrimiento MTU
        ip protocol icmp icmp type { echo-request, destination-unreachable, time-exceeded } limit rate 5/second accept

        # Gestión SSH únicamente desde IPs de administración autorizadas
        ip saddr @admin_ips tcp dport 22 ct state new accept

        limit rate 5/minute log prefix "[NFT-INPUT-DROP] " flags all
    }

    chain forward {
        type filter hook forward priority 0; policy drop;

        ct state established,related accept
        ct state invalid drop

        # WAN -> DMZ: solo HTTPS hacia el servidor web publicado
        iifname $IF_WAN oifname $IF_DMZ ip daddr $WEB_DMZ tcp dport { 80, 443 } ct state new accept

        # LAN -> DMZ y LAN -> WAN: navegación web y DNS
        iifname $IF_LAN oifname { $IF_WAN, $IF_DMZ } tcp dport { 80, 443 } ct state new accept
        iifname $IF_LAN oifname $IF_WAN udp dport 53 ct state new accept

        # DMZ -> LAN queda BLOQUEADO por la política drop por defecto
        limit rate 5/minute log prefix "[NFT-FWD-DROP] " flags all
    }

    chain output {
        type filter hook output priority 0; policy accept;
    }
}

table ip nat {
    chain prerouting {
        type nat hook prerouting priority dstnat; policy accept;
        # Publicación de servicio web en DMZ (DNAT)
        iifname $IF_WAN tcp dport { 80, 443 } dnat to $WEB_DMZ
    }

    chain postrouting {
        type nat hook postrouting priority srcnat; policy accept;
        # Salida a Internet de LAN (SNAT / masquerade)
        oifname $IF_WAN ip saddr 10.50.20.0/24 masquerade
    }
}
```

### Validación atómica, logs y diagnóstico

```bash
# Validar sintaxis ANTES de aplicar (evita dejarte fuera por SSH)
sudo nft -c -f /etc/nftables.conf

# Aplicar y habilitar persistencia al arranque
sudo nft -f /etc/nftables.conf
sudo systemctl enable --now nftables

# Inspeccionar reglas activas con contadores y consultar bloqueos en logs
sudo nft -a list ruleset
sudo journalctl -k -g "NFT-" -n 30
```

Para servidores individuales (*host firewall*), **`ufw`** ofrece una capa sencilla sobre `nftables` (`ufw default deny incoming`, `ufw allow from 10.50.20.0/24 to any port 22 proto tcp`, `ufw enable`). Para cortafuegos perimetrales dedicados con interfaz web, VPN, CARP/HA y Suricata integrado, **OPNsense** o **pfSense** son las referencias abiertas frente a appliances hardware propietarios.

---

## 4. Actividades de la unidad

| Actividad | Enfoque | Criterios | Enlace |
| :---: | :--- | :---: | :---: |
| **Act. 1** | Clasificación de cortafuegos, niveles de filtrado y matriz de reglas WAN / DMZ / LAN | `CE4a`, `CE4b`, `CE4c` | [Ir a Act. 1](../../ejercicios/ud04.md#act-1-matriz-politica-cortafuegos) |
| **Act. 2** | Implementación persistente en **`nftables`** (*default-deny*, `conntrack`, sets, DNAT/SNAT) | `CE4d`, `CE4h` | [Ir a Act. 2](../../ejercicios/ud04.md#act-2-nftables-dmz-nat) |
| **Act. 3** | Auditoría de registros (`log prefix` + `limit rate`) y pruebas de penetración controlada | `CE4e` | [Ir a Act. 3](../../ejercicios/ud04.md#act-3-logs-verificacion-reglas) |
| **Act. 4** | Comparativa práctica: `ufw` de host frente a appliance **OPNsense** y cortafuegos hardware | `CE4f` | [Ir a Act. 4](../../ejercicios/ud04.md#act-4-ufw-opnsense-comparativa) |
| **Act. 5** | Diagnóstico de incidencias de conectividad causadas por reglas erróneas (`nft`, `tcpdump`, `ss`) | `CE4g`, `CE4h` | [Ir a Act. 5](../../ejercicios/ud04.md#act-5-diagnostico-conectividad-fw) |

---

## 5. Recursos y lecturas complementarias

- [Netfilter / nftables Wiki Oficial](https://wiki.nftables.org/)
- [OPNsense Official Documentation](https://docs.opnsense.org/)
- [Manual del laboratorio DMZ y HA con Docker](../../recursos/manuales/laboratorio-dmz-ha-docker.md)
- [Vídeos explicativos de la UD4](../../recursos/videos.md#ud4-cortafuegos-y-filtrado-de-trafico-en-red)
