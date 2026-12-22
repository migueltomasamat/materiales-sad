---
hide:
  - navigation
---

# RA6. Implanta soluciones de alta disponibilidad empleando técnicas de virtualización y configurando los entornos de prueba.

| Propiedad | Valor |
| :--- | :--- |
| **Código** | `RA6` |
| **Peso en el módulo** | **15 %** |
| **Unidad didáctica asociada** | [UD6. Soluciones de alta disponibilidad y virtualización](../../temario/ud06/index.md) |
| **Boletín de prácticas** | [Boletín UD6](../../ejercicios/ud06.md) |
| **Número de criterios** | 9 |

## Criterios de evaluación

| Código | Criterio de evaluación | Peso en el RA | Peso global en el módulo |
| :---: | :--- | :---: | :---: |
| **CE6a** | Se han analizado supuestos y situaciones en las que se hace necesario implementar soluciones de alta disponibilidad. | 10 % | 1,50 % |
| **CE6b** | Se han identificado soluciones hardware para asegurar la continuidad en el funcionamiento de un sistema. | 10 % | 1,50 % |
| **CE6c** | Se han evaluado las posibilidades de la virtualización de sistemas para implementar soluciones de alta disponibilidad. | 10 % | 1,50 % |
| **CE6d** | Se ha implantado un servidor redundante que garantice la continuidad de servicios en casos de caída del servidor principal. | 14 % | 2,10 % |
| **CE6e** | Se ha implantado un balanceador de carga a la entrada de la red interna. | 14 % | 2,10 % |
| **CE6f** | Se han implantado sistemas de almacenamiento redundante sobre servidores y dispositivos específicos. | 12 % | 1,80 % |
| **CE6g** | Se ha evaluado la utilidad de los sistemas de «clusters» para aumentar la fiabilidad y productividad del sistema. | 10 % | 1,50 % |
| **CE6h** | Se han analizado soluciones de futuro para un sistema con demanda creciente. | 10 % | 1,50 % |
| **CE6i** | Se han esquematizado y documentado soluciones para diferentes supuestos con necesidades de alta disponibilidad. | 10 % | 1,50 % |
| **Total** | **9 criterios de evaluación** | **100 %** | **15,00 %** |

---

## Rúbrica de evaluación (UD6 · Soluciones de alta disponibilidad y virtualización)

!!! info "Escala de consecución"
    Cada criterio se valora en 5 niveles progresivos aplicados al diseño HA, redundancia con **Keepalived (VRRP)**, balanceo con **HAProxy**, almacenamiento redundante (**RAID/ZFS/Ceph**) y virtualización (**Proxmox VE/KVM/Docker**) trabajados en el [Boletín UD6](../../ejercicios/ud06.md).

<div class="rubric-wrap" markdown>

| Criterio (Peso) | Nivel 1 · Insuficiente (0–2) | Nivel 2 · En proceso (3–4) | Nivel 3 · Suficiente (5–6) | Nivel 4 · Notable (7–8) | Nivel 5 · Excelente (9–10) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CE6a** *(10 %)*<br>Supuestos de HA | No identifica puntos únicos de fallo (SPOF) ni métricas de disponibilidad. | Cita porcentajes de disponibilidad sin calcular tiempos de caída. | Analiza SLA ("los nueves"), MTBF, MTTR, **RTO** y **RPO** sobre casos reales identificando SPOF. | Relaciona coste de inactividad frente a inversión en redundancia para servicios críticos. | Diseña objetivos de continuidad diferenciados por criticidad (Tier de servicio, plan DRP). |
| **CE6b** *(10 %)*<br>Soluciones hardware | Desconoce qué componentes hardware se duplican en servidores. | Menciona únicamente discos duplicados o un SAI básico. | Identifica fuentes redundantes, NIC *bonding*/LACP, SAI *on-line*, memoria ECC, doble enlace ISP y componentes *hot-swap*. | Configura agregación de enlaces (`bonding` LACP / Linux bridge) y evalúa niveles Tier de CPD. | Propone una lista de materiales (BOM) sin SPOF hardware coherente con el presupuesto y SLA. |
| **CE6c** *(10 %)*<br>Virtualización y HA | Confunde hipervisores tipo 1, tipo 2 y contenedores. | Usa VMs aisladas sin valorar instantáneas ni migración. | Evalúa hipervisores tipo 1 (**Proxmox VE/KVM**) y contenedores (**Docker**) para *snapshots*, migración en vivo y pruebas HA. | Configura un laboratorio virtualizado multi-nodo con redes aisladas para simular caídas reales. | Compara VMs frente a contenedores orquestados justificando aislamiento, densidad y recuperación ante fallos. |
| **CE6d** *(14 %)*<br>Servidor redundante | No consigue conmutar el servicio al detener el nodo primario. | Configura dos nodos pero sin IP virtual ni comprobación de salud. | Implanta redundancia activo-pasivo con **Keepalived (VRRP)** y *script* `vrrp_script` verificando conmutación automática ante caída. | Ajusta prioridades, *preempt*, autenticación VRRP y comprueba recuperación (*failback*) sin pérdida perceptible. | Evita escenarios *split-brain* y demuestra conmutación en vivo con métricas de tiempo de corte (< 3 s). |
| **CE6e** *(14 %)*<br>Balanceador de carga | No distribuye tráfico entre nodos backend o falla ante un nodo caído. | Configura reparto básico sin *health checks* activos. | Implanta **HAProxy** (o Nginx) repartiendo tráfico (`roundrobin`/`leastconn`) con comprobaciones de salud (`option httpchk`) y retirada automática de nodos caídos. | Integra terminación TLS 1.3, panel de estadísticas protegido y persistencia de sesión si la aplicación lo requiere. | Combina **Keepalived + HAProxy** en pareja redundante eliminando el SPOF del propio balanceador. |
| **CE6f** *(12 %)*<br>Almacenamiento redundante | Confunde RAID con copia de seguridad o elige niveles inadecuados. | Crea un RAID básico sin probar degradación ni reconstrucción. | Configura almacenamiento redundante (`mdadm` RAID 1/5/10 o **ZFS** mirror/RAIDZ) y simula fallo + reconstrucción de disco. | Evalúa almacenamiento compartido/distribuido (NFS/iSCSI, **DRBD**, **Ceph**) necesario para clústeres HA. | Combina redundancia local/distribuida con copias externas `3-2-1-1-0` verificando integridad (*scrub*). |
| **CE6g** *(10 %)*<br>Sistemas de clústeres | No distingue clústeres HA, balanceo y alto rendimiento (HPC). | Describe un clúster como varios servidores sin quórum ni *fencing*. | Evalúa clústeres activo-pasivo, activo-activo, quórum (Corosync/Pacemaker/Proxmox HA) y prevención de *split-brain* (STONITH). | Analiza requisitos de número impar de nodos (o QDevice) y red dedicada de latido (*heartbeat*). | Diseña un clúster de 3 nodos en Proxmox VE detallando quórum, migración automática y almacenamiento compartido. |
| **CE6h** *(10 %)*<br>Escalabilidad y futuro | Propone únicamente comprar hardware más grande sin analizar cuellos de botella. | Menciona la nube sin diferenciar escalado vertical y horizontal. | Contrasta escalado vertical (*scale-up*) y horizontal (*scale-out*), arquitectura *stateless*, réplicas de BD, CDN y contenedores/Kubernetes. | Identifica el cuello de botella (sesiones locales, BD monolítica, disco) y propone la evolución por fases. | Diseña una hoja de ruta realista de crecimiento (Docker → Kubernetes/Proxmox + nube híbrida) con observabilidad. |
| **CE6i** *(10 %)*<br>Esquematización y docs | No entrega diagramas ni documenta los entornos probados. | Presenta un esquema incompleto sin IPs ni evidencias de *failover*. | Esquematiza y documenta arquitecturas HA completas (IPs, VIP, nodos, ficheros `haproxy.cfg`/`keepalived.conf` y pruebas). | Incluye matriz de pruebas de fallo (caída backend, caída master, fallo disco) con resultados medidos. | Entrega un dossier de arquitectura HA de nivel profesional reproducible en laboratorio. |

</div>

---

[:lucide-arrow-left: Volver a resultados de aprendizaje](index.md) · [Guía didáctica](../index.md#resultados-de-aprendizaje)
