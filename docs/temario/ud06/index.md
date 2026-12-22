---
hide:
  - navigation
---

# UD6. Soluciones de alta disponibilidad y virtualización

| Propiedad | Detalle |
| :--- | :--- |
| **Resultado de aprendizaje** | [RA6. Implanta soluciones de alta disponibilidad empleando técnicas de virtualización y configurando los entornos de prueba.](../../guia/resultados-aprendizaje/ra6.md) |
| **Peso en el módulo** | **15 %** (`CE6a`–`CE6i`) |
| **Temas clave** | Métricas de disponibilidad (SLA, MTBF, MTTR, **RTO/RPO**, SPOF), redundancia hardware (SAI, fuentes dobles, *bonding* LACP, ECC), virtualización (**Proxmox VE/KVM**, Docker), redundancia activo-pasivo (**Keepalived VRRP**), balanceo de carga (**HAProxy**), almacenamiento redundante (**RAID `mdadm`**, **ZFS**, **DRBD/Ceph**), clústeres HA (quórum/STONITH) y escalabilidad horizontal |
| **Boletín práctico** | [Boletín UD6 — Actividades y casos prácticos](../../ejercicios/ud06.md) |

---

## 1. Fundamentos de alta disponibilidad y redundancia hardware

Un sistema posee **alta disponibilidad (HA)** cuando elimina los **puntos únicos de fallo (*SPOF — Single Point of Failure*)** y mantiene la continuidad del servicio incluso ante caídas de hardware, red o software.

| Nivel de SLA | Disponibilidad anual | Tiempo máximo de caída al año |
| :---: | :---: | :--- |
| **Dos nueves** | `99 %` | 3 días, 15 horas y 36 minutos |
| **Tres nueves** | `99,9 %` | 8 horas y 45 minutos |
| **Cuatro nueves** | `99,99 %` | **52 minutos y 35 segundos** |
| **Cinco nueves** | `99,999 %` | **5 minutos y 15 segundos** |

- **Disponibilidad:** $A = \frac{\text{MTBF}}{\text{MTBF} + \text{MTTR}}$ (aumenta incrementando el tiempo medio entre fallos y reduciendo el tiempo medio de recuperación).
- **Redundancia hardware imprescindible en servidores:** doble fuente de alimentación en circuitos eléctricos separados con **SAI *on-line* de doble conversión**, memoria **ECC**, discos *hot-swap* en RAID/ZFS y agregación de tarjetas de red (**LACP / IEEE 802.3ad**).

---

## 2. Balanceo de carga (**HAProxy**) y redundancia VRRP (**Keepalived**)

Colocar un único balanceador delante de tres servidores web crea un nuevo SPOF. La arquitectura estándar de alta disponibilidad combina **dos nodos balanceadores (HAProxy 1 + HAProxy 2)** gestionados por **Keepalived** mediante el protocolo **VRRP**, que comparte una **IP virtual flotante (VIP)**.

<iframe class="anatomy-embed" src="../../assets/ud06/ha-keepalived-haproxy.html" loading="lazy"></iframe>

### 2.1. Configuración de **Keepalived** (`/etc/keepalived/keepalived.conf` en el nodo MASTER)

```text
vrrp_script chk_haproxy {
    script "/usr/bin/killall -0 haproxy"
    interval 2
    weight 20
}

vrrp_instance VI_WEB {
    state MASTER              # BACKUP en el nodo secundario
    interface eth0
    virtual_router_id 51
    priority 110              # 100 en el nodo secundario
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass ClaveVrrp26
    }
    virtual_ipaddress {
        10.50.10.100/24
    }
    track_script {
        chk_haproxy
    }
}
```

### 2.2. Configuración de **HAProxy** (`/etc/haproxy/haproxy.cfg`)

```haproxy
frontend ft_https
    bind *:443 ssl crt /etc/haproxy/certs/portal.pem alpn h2,http/1.1
    mode http
    default_backend bk_web_nodes

backend bk_web_nodes
    mode http
    balance leastconn
    option httpchk GET /health
    http-check expect status 200
    server web1 10.50.10.21:8080 check inter 3s fall 3 rise 2
    server web2 10.50.10.22:8080 check inter 3s fall 3 rise 2
    server web3 10.50.10.23:8080 check inter 3s fall 3 rise 2

listen stats
    bind 10.50.20.10:8404
    mode http
    stats enable
    stats uri /stats
    stats auth admin_ha:ClavePanel#2026
```

---

## 3. Almacenamiento redundante, virtualización y clústeres

### Almacenamiento redundante (`mdadm`, **ZFS** y almacenamiento distribuido)

- **RAID 1 (espejo):** tolera el fallo de 1 disco; lectura rápida, 50 % de capacidad útil.
- **RAID 10 (espejo + *striping*):** mínimo 4 discos, óptimo para bases de datos OLTP y virtualización.
- **ZFS (*Mirror* / *RAIDZ1/RAIDZ2*):** combina gestión de volúmenes, suma de comprobación de bloques contra corrupción silenciosa (*bit-rot*), *scrub* periódico e instantáneas instantáneas (*snapshots*).
- **Almacenamiento compartido/distribuido para clústeres:** NFS/iSCSI redundante, **DRBD** (espejo en red) o **Ceph** (clúster distribuido sin SPOF integrado nativamente en Proxmox VE).

!!! warning "RAID / ZFS NO sustituye a una copia de seguridad"
    RAID protege frente al fallo físico de discos (**disponibilidad**), pero replica al instante cualquier `rm -rf`, `DROP TABLE` o cifrado por *ransomware*. Combínalo siempre con copias externas `3-2-1-1-0`.

### Clústeres HA, quórum y escalabilidad futura

<iframe class="anatomy-embed" src="../../assets/ud06/cluster-proxmox-raid-almacenamiento.html" loading="lazy"></iframe>

En un clúster de virtualización como **Proxmox VE (KVM + Corosync)**:

- Se requieren al menos **3 nodos** (o 2 nodos + un testigo *QDevice*) para mantener **quórum** ($\lfloor N/2 \rfloor + 1$) y evitar ***split-brain*** mediante mecanismos de aislamiento forzoso (**STONITH / *fencing***).
- **Escalado de futuro:** pasar de **escalado vertical (*scale-up*)** (más CPU/RAM en una máquina) a **escalado horizontal (*scale-out*)** exige aplicaciones ***stateless*** (sesiones externalizadas en Redis/BD), réplicas de lectura en base de datos, CDN para estáticos y orquestación de contenedores (Docker / Kubernetes).

---

## 4. Actividades de la unidad

| Actividad | Enfoque | Criterios | Enlace |
| :---: | :--- | :---: | :---: |
| **Act. 1** | Análisis de SPOF, cálculo de SLA/MTBF/MTTR/RTO/RPO y redundancia hardware | `CE6a`, `CE6b` | [Ir a Act. 1](../../ejercicios/ud06.md#act-1-spof-sla-hardware-ha) |
| **Act. 2** | Redundancia activo-pasivo con **Keepalived (VRRP)** y prueba de conmutación en vivo | `CE6c`, `CE6d` | [Ir a Act. 2](../../ejercicios/ud06.md#act-2-keepalived-vrrp-failover) |
| **Act. 3** | Balanceo de carga con **HAProxy** (*health checks*, TLS 1.3 y panel de estadísticas) | `CE6e` | [Ir a Act. 3](../../ejercicios/ud06.md#act-3-haproxy-balanceo-carga) |
| **Act. 4** | Laboratorio de almacenamiento redundante (`mdadm` RAID 1/10 o ZFS) con simulación de fallo | `CE6f` | [Ir a Act. 4](../../ejercicios/ud06.md#act-4-raid-zfs-reconstruccion) |
| **Act. 5** | Diseño y documentación de clúster HA (**Proxmox VE/Ceph**) y plan de escalabilidad futura | `CE6g`, `CE6h`, `CE6i` | [Ir a Act. 5](../../ejercicios/ud06.md#act-5-cluster-ha-escalabilidad-doc) |

---

## 5. Recursos y lecturas complementarias

- [HAProxy Configuration Manual](https://docs.haproxy.org/)
- [Keepalived Official Documentation (VRRP)](https://www.keepalived.org/manpage.html)
- [Proxmox VE High Availability & Ceph Documentation](https://pve.proxmox.com/pve-docs/)
- [Manual del laboratorio DMZ y HA con Docker](../../recursos/manuales/laboratorio-dmz-ha-docker.md)
- [Vídeos explicativos de la UD6](../../recursos/videos.md#ud6-soluciones-de-alta-disponibilidad-y-virtualizacion)
