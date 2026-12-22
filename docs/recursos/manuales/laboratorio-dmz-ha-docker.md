---
hide:
  - navigation
---

# Laboratorio reproducible de DMZ y Alta Disponibilidad (Docker + KVM/Proxmox)

Este manual establece una topología estándar y aislada para ejecutar de forma segura y repetible las prácticas de perímetro (`UD3`), cortafuegos (`UD4`), proxies (`UD5`) y alta disponibilidad (`UD6`) sin afectar nunca a la red real del centro ni a Internet.

---

## 1. Esquema de direccionamiento de laboratorio

| Zona | Subred CIDR | Puerta de enlace | Rol principal |
| :--- | :--- | :--- | :--- |
| **WAN simulada** | `198.51.100.0/24` | `198.51.100.1` | Red externa no confiable (clientes remotos / atacantes simulados) |
| **DMZ** | `172.16.10.0/24` | `172.16.10.1` | Servidores públicos: proxy inverso, HAProxy + Keepalived (`VIP .100`), web |
| **LAN interna** | `10.20.0.0/24` | `10.20.0.1` | Estaciones de trabajo, proxy directo Squid, bases de datos y LDAP/RADIUS |
| **VPN WireGuard** | `10.88.0.0/24` | `10.88.0.1` | Clientes *road-warrior* y enlace *site-to-site* cifrado |
| **Red de latido HA** | `10.99.0.0/24` | — | Tráfico VRRP/Corosync/DRBD aislado entre nodos del clúster |

!!! warning "Regla de oro del laboratorio"
    En Proxmox VE, VirtualBox o KVM/libvirt, conecta `DMZ`, `LAN` y `HA` a puentes/redes **internas aisladas** (*vmbr* sin interfaz física o *internal network*) para que ningún ensayo de escaneo o ARP/VRRP salga a la red del aula.

---

## 2. Escenario rápido de HAProxy + dos nodos web en Docker Compose

Para validar balanceo de carga, *health checks* y proxy inverso TLS en menos de un minuto:

```yaml
services:
  haproxy:
    image: haproxy:3.0-alpine
    ports:
      - "8080:80"
      - "8404:8404"
    volumes:
      - ./haproxy.cfg:/usr/local/etc/haproxy/haproxy.cfg:ro
    depends_on: [web1, web2]
    networks: [dmz, backend]

  web1:
    image: nginx:1.27-alpine
    volumes:
      - ./web1:/usr/share/nginx/html:ro
    networks: [backend]

  web2:
    image: nginx:1.27-alpine
    volumes:
      - ./web2:/usr/share/nginx/html:ro
    networks: [backend]

networks:
  dmz:
  backend:
    internal: true
```

Comandos clave de prueba de caída controlada (*failover* de backend):

```bash
# 1. Comprobar reparto round-robin
for i in {1..6}; do curl -s http://127.0.0.1:8080/ | head -n 1; done

# 2. Simular caída de web1
docker compose stop web1

# 3. Verificar continuidad sin errores 502/503
for i in {1..4}; do curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8080/; done

# 4. Recuperar nodo y revisar panel /stats en :8404
docker compose start web1
```

---

## 3. Enrutamiento y `ip_forward` en pasarelas Linux (KVM / Proxmox)

En cualquier máquina Linux que actúe como cortafuegos perimetral (`nftables`), pasarela VPN (`WireGuard`) o proxy transparente (`Squid`), el núcleo debe tener activado el reenvío IPv4 de forma persistente:

```bash
echo "net.ipv4.ip_forward = 1" | sudo tee /etc/sysctl.d/99-routing.conf
sudo sysctl --system
```

Comprobaciones rápidas antes de depurar reglas de cortafuegos o VPN:

```bash
ip -br addr                  # Verificar IPs e interfaces activas
ip route show                # Confirmar rutas y puerta de enlace
sudo nft list ruleset        # Inspeccionar reglas activas en memoria
sudo tcpdump -n -i eth0 port 443 or icmp   # Confirmar llegada de paquetes
```

---

[:lucide-arrow-left: Volver a Manuales adicionales](index.md)
