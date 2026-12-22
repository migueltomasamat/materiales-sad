---
hide:
  - navigation
---

# UD5. Servidores proxy directos, transparentes e inversos

| Propiedad | Detalle |
| :--- | :--- |
| **Resultado de aprendizaje** | [RA5. Implanta servidores «proxy», aplicando criterios de configuración que garanticen el funcionamiento seguro del servicio.](../../guia/resultados-aprendizaje/ra5.md) |
| **Peso en el módulo** | **15 %** (`CE5a`–`CE5i`) |
| **Temas clave** | Proxy directo (*forward*), proxy-caché, proxy transparente (`intercept` + `nftables`), proxy inverso (*reverse proxy*), despliegue de **Squid** (ACLs, horarios, listas de dominios, autenticación NCSA/LDAP, `delay_pools`), monitorización gráfica (`SquidAnalyzer`/`GoAccess`), y proxy inverso endurecido con **Nginx** (TLS 1.3, `X-Forwarded-For`, `limit_req`) |
| **Boletín práctico** | [Boletín UD5 — Actividades y casos prácticos](../../ejercicios/ud05.md) |

---

## 1. Tipos de servidores proxy y funciones principales

Un **servidor proxy** actúa como intermediario de nivel de aplicación entre clientes y servidores, aportando **control de acceso, ocultación de arquitectura, caché de contenidos, auditoría y terminación TLS**:

| Tipo de proxy | Dirección del flujo | Función principal | Software de referencia |
| :--- | :--- | :--- | :--- |
| **Proxy directo (*Forward*)** | LAN → Internet | Controlar navegación saliente, autenticar usuarios, filtrar dominios y cachear | **Squid** |
| **Proxy transparente** | LAN → Internet *(interceptado)* | Forzar el paso por el proxy desde el router sin configurar el navegador | **Squid (`intercept`) + `nftables`** |
| **Proxy inverso (*Reverse*)** | Internet → DMZ/LAN | Publicar backends internos con TLS 1.3, cabeceras de seguridad, caché y balanceo | **Nginx**, **HAProxy**, **Caddy** |
| **Proxy SOCKS5** | Cliente → TCP/UDP genérico | Túnel de aplicación multiprotocolo (p. ej. `ssh -D 1080`) | **OpenSSH**, Dante |

---

## 2. Implantación de **Squid** (proxy-caché, ACLs y autenticación)

Nunca despliegues Squid como ***open proxy*** (`http_access allow all`): autoriza exclusivamente la subred LAN y cierra el fichero con `http_access deny all`.

<iframe class="anatomy-embed" src="../../assets/ud05/proxy-directo-cache-squid.html" loading="lazy"></iframe>

### Ejemplo de `/etc/squid/squid.conf` con caché, autenticación NCSA y ACLs

```squid
http_port 3128

# Caché en RAM y en disco (inicializar con: sudo squid -z)
cache_mem 256 MB
maximum_object_size 32 MB
cache_dir ufs /var/spool/squid 2048 16 256

# Autenticación básica NCSA (/etc/squid/passwd generado con htpasswd -B)
auth_param basic program /usr/lib/squid/basic_ncsa_auth /etc/squid/passwd
auth_param basic children 5
auth_param basic realm "Proxy Corporativo ASIR"
auth_param basic credentialsttl 2 hours

# Definición de ACLs
acl red_lan src 10.50.20.0/24
acl usuarios_auth proxy_auth REQUIRED
acl horario_laboral time MTWHF 08:00-15:00
acl dominios_bloqueados dstdomain "/etc/squid/listas/bloqueados.txt"
acl SSL_ports port 443
acl Safe_ports port 80 443
acl CONNECT method CONNECT

# Reglas de acceso (evaluadas en orden estricto de arriba abajo)
http_access deny !Safe_ports
http_access deny CONNECT !SSL_ports
http_access deny !red_lan
http_access deny dominios_bloqueados horario_laboral
http_access allow red_lan usuarios_auth
http_access deny all
```

```bash
# Validar sintaxis, inicializar caché y recargar Squid
sudo squid -k parse
sudo squid -z
sudo systemctl reload squid

# Probar desde cliente verificando respuesta y registros (TCP_HIT / TCP_MISS / TCP_DENIED)
curl -x http://admin_lan:Clave2026@10.50.20.1:3128 -I http://example.com
tail -f /var/log/squid/access.log
```

---

## 3. Modo transparente, diagnóstico en clientes y monitorización

### Proxy transparente con `nftables`

Para evitar que el alumnado o empleados puenteen el proxy cambiando la configuración del navegador:

1. En `squid.conf`, añade un puerto de intercepción independiente del puerto explícito: `http_port 3129 intercept`.
2. En el router/cortafuegos `nftables`, redirige el tráfico TCP saliente al puerto `80` procedente de la LAN hacia `3129`:
   `iifname "eth2" tcp dport 80 redirect to :3129`
3. **Limitación importante:** el modo transparente es incompatible con la autenticación HTTP estándar (`407 Proxy Authentication Required`) y la intercepción de HTTPS requiere **SSL Bump** (certificado de CA corporativa instalado en todos los equipos), con serias implicaciones de privacidad y RGPD que obligan a excluir banca y portales sanitarios.

### Resolución de errores habituales en clientes y monitorización gráfica

- **`407 Proxy Authentication Required`:** credenciales faltantes o incorrectas.
- **`403 Forbidden` / `TCP_DENIED`:** bloqueado por una ACL de dominio, horario o puerto no seguro.
- **`502` / `504`:** fallo DNS en el servidor proxy o servidor destino inalcanzable.
- **Intranet local:** definir `no_proxy="localhost,127.0.0.1,.asir.local,10.50.0.0/16"` o un fichero **PAC (`proxy.pac`)** para no enviar tráfico interno al proxy.
- **Monitorización gráfica:** **`SquidAnalyzer`**, **`SARG`** o **`GoAccess`** transforman `/var/log/squid/access.log` en informes HTML con consumo por usuario, dominios más visitados, bloqueos y tasa de aciertos `HIT/MISS`.

---

## 4. Proxy inverso endurecido con **Nginx**

El **proxy inverso** se sitúa en la **DMZ** protegiendo aplicaciones internas: termina **TLS 1.3**, oculta versiones y direcciones IP reales de los *backends*, aplica limitación de tasa (`limit_req`) e inyecta cabeceras de seguridad.

<iframe class="anatomy-embed" src="../../assets/ud05/proxy-inverso-tls-nginx.html" loading="lazy"></iframe>

```nginx
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;

server {
    listen 443 ssl http2;
    server_name app.empresa.es;

    ssl_certificate     /etc/ssl/certs/app.crt;
    ssl_certificate_key /etc/ssl/private/app.key;
    ssl_protocols       TLSv1.2 TLSv1.3;

    server_tokens off;
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "SAMEORIGIN" always;

    location / {
        limit_req zone=api_limit burst=20 nodelay;
        proxy_pass http://10.50.30.15:8080;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

---

## 5. Actividades de la unidad

| Actividad | Enfoque | Criterios | Enlace |
| :---: | :--- | :---: | :---: |
| **Act. 1** | Tipos de proxy y despliegue de **Squid** como proxy-caché restringido a la LAN | `CE5a`, `CE5b` | [Ir a Act. 1](../../ejercicios/ud05.md#act-1-squid-proxy-cache) |
| **Act. 2** | Autenticación de usuarios (`basic_ncsa_auth`) y ACLs por dominio, horario y extensión | `CE5c`, `CE5e` | [Ir a Act. 2](../../ejercicios/ud05.md#act-2-squid-autenticacion-acls) |
| **Act. 3** | Proxy transparente (`intercept` + `nftables`), diagnóstico cliente y monitorización gráfica | `CE5d`, `CE5f`, `CE5g` | [Ir a Act. 3](../../ejercicios/ud05.md#act-3-proxy-transparente-monitorizacion) |
| **Act. 4** | Proxy inverso en DMZ con **Nginx** (TLS 1.3, cabeceras, `limit_req`) y documentación | `CE5h`, `CE5i` | [Ir a Act. 4](../../ejercicios/ud05.md#act-4-proxy-inverso-nginx-doc) |

---

## 6. Recursos y lecturas complementarias

- [Squid Cache Official Documentation](https://wiki.squid-cache.org/)
- [Nginx Reverse Proxy & TLS Hardening Guide](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
- [GoAccess — Real-time Web & Proxy Log Analyzer](https://goaccess.io/)
- [Vídeos explicativos de la UD5](../../recursos/videos.md#ud5-servidores-proxy-directos-transparentes-e-inversos)
