---
hide:
  - navigation
---

# RA4. Implanta cortafuegos para asegurar un sistema informático, analizando sus prestaciones y controlando el tráfico hacia la red interna.

| Propiedad | Valor |
| :--- | :--- |
| **Código** | `RA4` |
| **Peso en el módulo** | **15 %** |
| **Unidad didáctica asociada** | [UD4. Cortafuegos y filtrado de tráfico en red](../../temario/ud04/index.md) |
| **Boletín de prácticas** | [Boletín UD4](../../ejercicios/ud04.md) |
| **Número de criterios** | 8 |

## Criterios de evaluación

| Código | Criterio de evaluación | Peso en el RA | Peso global en el módulo |
| :---: | :--- | :---: | :---: |
| **CE4a** | Se han descrito las características, tipos y funciones de los cortafuegos. | 10 % | 1,50 % |
| **CE4b** | Se han clasificado los niveles en los que se realiza el filtrado de tráfico. | 10 % | 1,50 % |
| **CE4c** | Se ha planificado la instalación de cortafuegos para limitar los accesos a determinadas zonas de la red. | 14 % | 2,10 % |
| **CE4d** | Se han configurado filtros en un cortafuegos a partir de un listado de reglas de filtrado. | 20 % | 3,00 % |
| **CE4e** | Se han revisado los registros de sucesos de cortafuegos, para verificar que las reglas se aplican correctamente. | 12 % | 1,80 % |
| **CE4f** | Se han probado distintas opciones para implementar cortafuegos, tanto software como hardware. | 12 % | 1,80 % |
| **CE4g** | Se han diagnosticado problemas de conectividad en los clientes provocados por los cortafuegos. | 12 % | 1,80 % |
| **CE4h** | Se ha elaborado documentación relativa a la instalación, configuración y uso de cortafuegos. | 10 % | 1,50 % |
| **Total** | **8 criterios de evaluación** | **100 %** | **15,00 %** |

---

## Rúbrica de evaluación (UD4 · Cortafuegos y filtrado de tráfico en red)

!!! info "Escala de consecución"
    Cada criterio se valora en 5 niveles progresivos aplicados al diseño perimetral y configuración de **`nftables`**, **`ufw`** y **`OPNsense`/`pfSense`** trabajados en el [Boletín UD4](../../ejercicios/ud04.md).

<div class="rubric-wrap" markdown>

| Criterio (Peso) | Nivel 1 · Insuficiente (0–2) | Nivel 2 · En proceso (3–4) | Nivel 3 · Suficiente (5–6) | Nivel 4 · Notable (7–8) | Nivel 5 · Excelente (9–10) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CE4a** *(10 %)*<br>Tipos y funciones | No explica qué hace un cortafuegos ni sus tipos. | Identifica solo filtrado simple por puerto/IP. | Describe cortafuegos *stateless*, *stateful* (`conntrack`), de aplicación/WAF y NGFW, así como NAT y registro. | Compara cortafuegos de host frente a perimetrales y evalúa el impacto de ordenación de reglas y política por defecto. | Selecciona la arquitectura de cortafuegos óptima según rendimiento, inspección profunda y topología empresarial. |
| **CE4b** *(10 %)*<br>Niveles de filtrado | Confunde capas de red, transporte y aplicación. | Asocia IP y TCP sin distinguir inspección de estado ni L7. | Clasifica filtrado L2/L3 (MAC/IP), L4 (TCP/UDP/ICMP y estado de conexión) y L7 (HTTP/DNS/TLS). | Explica el flujo de paquetes por los *hooks* de `netfilter`/`nftables` (`prerouting`, `input`, `forward`, `output`, `postrouting`). | Diseña controles complementarios combinando filtrado L3/L4 en núcleo y L7 en proxy/WAF. |
| **CE4c** *(14 %)*<br>Planificación por zonas | Aplica política permisiva (`accept`) sin matriz de flujos. | Redacta reglas sueltas sin planificar zonas ni excepciones. | Planifica ubicación del cortafuegos y matriz de reglas *default-deny* entre WAN, DMZ y LAN. | Incluye gestión administrativa aislada, SNAT/DNAT y prevención de bloqueo propio (*anti-lockout*). | Elabora una especificación formal de política de seguridad perimetral validada contra requisitos de negocio. |
| **CE4d** *(20 %)*<br>Configuración de filtros | Las reglas contienen errores de sintaxis o bloquean el servicio requerido. | Configura reglas básicas con fallos de orden o sin persistencia. | Implementa en `/etc/nftables.conf` (o `ufw`) política *drop* por defecto, `ct state established,related`, reglas de entrada/reenvío y NAT persistente. | Utiliza conjuntos (*sets*), mapas, contadores (`counter`), limitación de tasa (`limit rate`) y validación sintáctica (`nft -c -f`). | Despliega un conjunto modular y atómico en `nftables` con protección *anti-spoofing*, DMZ funcional y cero reglas redundantes. |
| **CE4e** *(12 %)*<br>Revisión de registros | No registra tráfico descartado ni consulta logs. | Activa `log` sin límites generando inundación en syslog. | Añade reglas `log prefix` con `limit rate` y verifica en `journalctl`/syslog qué paquetes se permiten o bloquean. | Correlaciona registros del cortafuegos con pruebas de tráfico y sondeos (`nmap`) para confirmar cumplimiento. | Configura envío o rotación estructurada de logs y extrae evidencias claras de intentos de escaneo o intrusión. |
| **CE4f** *(12 %)*<br>Opciones SW y HW | Solo conoce una herramienta sin comparar alternativas. | Nombra `ufw` o `pfSense` sin probar ni contrastar diferencias. | Prueba al menos dos implementaciones (`nftables`/`ufw` en Linux y `OPNsense`/`pfSense` como appliance/VM) comparándolas con appliances hardware. | Evalúa prestaciones, interfaz de gestión, alta disponibilidad (CARP/VRRP), licenciamiento y soporte en cada opción. | Justifica la elección SW vs. appliance dedicado con criterios técnicos y económicos para distintos tamaños de organización. |
| **CE4g** *(12 %)*<br>Diagnóstico de conectividad | Ante un fallo desactiva todo el cortafuegos sin investigar la causa. | Comprueba `ping` sin analizar reglas, rutas ni puertos. | Diagnostica cortes provocados por reglas mal ordenadas, falta de `ct state`, DNS/ICMP bloqueado o NAT incorrecto usando `nft list ruleset`, `tcpdump` y `ss`. | Utiliza contadores de reglas y capturas en interfaz de entrada/salida para aislar el punto exacto de descarte. | Resuelve incidencias complejas (rutas asimétricas, reenvío DMZ, MTU/ICMP) corrigiendo la regla mínima necesaria. |
| **CE4h** *(10 %)*<br>Documentación | No entrega documentación o solo pega comandos sin explicar. | Incluye la configuración sin diagrama ni tabla de reglas. | Documenta instalación, topología, tabla de reglas, persistencia y pruebas de verificación realizadas. | Añade procedimiento de despliegue seguro, reversión (*rollback*) y guía de diagnóstico de incidencias. | Presenta documentación profesional lista para explotación y auditoría periódica de reglas. |

</div>

---

[:lucide-arrow-left: Volver a resultados de aprendizaje](index.md) · [Guía didáctica](../index.md#resultados-de-aprendizaje)
