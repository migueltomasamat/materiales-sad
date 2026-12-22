---
hide:
  - navigation
---

# Guía didáctica

## Presentación

El Módulo Profesional de **Seguridad y Alta Disponibilidad (SAD)** proporciona al alumnado del Ciclo Formativo de Grado Superior en **Administración de Sistemas Informáticos en Red (2.º ASIR)** las competencias técnicas y normativas necesarias para proteger sistemas informáticos, diseñar arquitecturas de seguridad perimetral y acceso remoto, desplegar infraestructuras resilientes con alta disponibilidad y garantizar el cumplimiento legal vigente.

Con un enfoque eminentemente práctico y actualizado al panorama de ciberseguridad e infraestructura de **2026**, el módulo abarca desde la tríada CIA, las copias de seguridad inmutables (`3-2-1-1-0`) y la criptografía moderna (`AES-256-GCM`, `Argon2id`, `Ed25519`, PKI X.509), hasta el endurecimiento Linux con detección de intrusiones (`Fail2ban`, `Suricata`, `Wazuh`), túneles seguros (`OpenSSH` con MFA y `WireGuard`), cortafuegos *stateful* (`nftables`, `OPNsense`), proxies directos e inversos (`Squid`, `Nginx`, `HAProxy`), clústeres con **Keepalived (VRRP) + Proxmox VE/Docker** y cumplimiento de **RGPD, LOPDGDD, LSSI-CE, ENS (RD 311/2022) y Directiva NIS2**.

Las capacidades adquiridas conectan directamente con *Servicios de Red e Internet*, *Administración de Sistemas Operativos*, *Implantación de Aplicaciones Web*, el **Proyecto de ASIR** y la **Formación en Centros de Trabajo (FCT)**.

## Características del módulo profesional

| Característica | Detalle |
| :--- | :--- |
| **Código oficial** | `0378` — Seguridad y alta disponibilidad |
| **Normativa de referencia** | Real Decreto 1629/2009 (estatal) · Orden 36/2012 (Comunitat Valenciana) |
| **Duración curricular** | 100 horas en el currículo de la Comunitat Valenciana |
| **Distribución semanal** | 5 sesiones de 55 minutos en 2.º curso (modalidad presencial) |
| **Unidad de competencia asociada** | *UC0486_3 — Asegurar equipos informáticos* |

Quien complete con aprovechamiento el módulo profesional podrá acreditar la unidad de competencia **UC0486_3** dentro de la cualificación profesional *Gestión de sistemas informáticos*.

## Metodología y entregas

La metodología del módulo combina fundamentos técnicos breves con laboratorios reales de administración segura y alta disponibilidad, priorizando el principio de **defensa en profundidad, verificación con evidencias y documentación técnica reproducible**:

- **Bloque de fundamentos, criptografía y seguridad activa (`UD1`–`UD2`):** análisis de vulnerabilidades, políticas de contraseñas y respaldos `3-2-1-1-0` (`BorgBackup`/`Restic`), cifrado simétrico/asimétrico, creación de una PKI con `OpenSSL` y emisión TLS con `Let's Encrypt`, hardening Linux, verificación de integridad, análisis controlado de malware y despliegue de `Fail2ban`, `Suricata` y `Wazuh`.
- **Bloque de acceso remoto, perímetro, cortafuegos y proxy (`UD3`–`UD5`):** segmentación en zonas (WAN/DMZ/LAN), fortificación de `OpenSSH` (llaves Ed25519 + MFA), túneles **WireGuard** y pasarelas integradas con **FreeRADIUS/LDAP**, políticas de filtrado *stateful* en **`nftables`/`ufw`/`OPNsense`**, y despliegue de **Squid** (proxy-caché, autenticación, modo transparente) junto a **Nginx/HAProxy** como proxy inverso.
- **Bloque de alta disponibilidad y cumplimiento normativo (`UD6`–`UD7`):** diseño de arquitecturas sin punto único de fallo con **Keepalived (VRRP)**, balanceadores **HAProxy**, almacenamiento redundante (**RAID/ZFS/Ceph**), clústeres **Proxmox VE / KVM / Docker**, y resolución de casos prácticos reales bajo **RGPD, LOPDGDD, LSSI-CE, ENS (RD 311/2022) y Directiva NIS2**.

!!! info "Gestión de entregas, plazos y avisos de grupo"
    - Las entregas evaluables, plazos concretos, horarios de tutorías y fechas de pruebas de cada grupo se gestionan a través de la plataforma **Aules**.
    - Todas las pruebas de escaneo, filtrado y simulación de ataques se realizan **exclusivamente en redes de laboratorio aisladas**. Los ficheros de configuración (`nftables.conf`, `squid.conf`, `haproxy.cfg`, `keepalived.conf`) se documentan y versionan sin incluir nunca claves privadas ni contraseñas reales.

## Contenidos del módulo profesional

| Unidad | Título | RA asociado | Peso del RA | Boletín |
| :---: | :--- | :---: | :---: | :---: |
| **UD1** | [Seguridad física, lógica, criptografía y análisis forense](../temario/ud01/index.md) | [RA1](resultados-aprendizaje/ra1.md) | 15 % | [Boletín UD1](../ejercicios/ud01.md) |
| **UD2** | [Mecanismos de seguridad activa, PKI y detección de intrusiones](../temario/ud02/index.md) | [RA2](resultados-aprendizaje/ra2.md) | 15 % | [Boletín UD2](../ejercicios/ud02.md) |
| **UD3** | [Acceso remoto seguro, VPN y seguridad perimetral](../temario/ud03/index.md) | [RA3](resultados-aprendizaje/ra3.md) | 15 % | [Boletín UD3](../ejercicios/ud03.md) |
| **UD4** | [Cortafuegos y filtrado de tráfico en red](../temario/ud04/index.md) | [RA4](resultados-aprendizaje/ra4.md) | 15 % | [Boletín UD4](../ejercicios/ud04.md) |
| **UD5** | [Servidores proxy directos, transparentes e inversos](../temario/ud05/index.md) | [RA5](resultados-aprendizaje/ra5.md) | 15 % | [Boletín UD5](../ejercicios/ud05.md) |
| **UD6** | [Soluciones de alta disponibilidad y virtualización](../temario/ud06/index.md) | [RA6](resultados-aprendizaje/ra6.md) | 15 % | [Boletín UD6](../ejercicios/ud06.md) |
| **UD7** | [Legislación y normativa sobre seguridad y protección de datos](../temario/ud07/index.md) | [RA7](resultados-aprendizaje/ra7.md) | 10 % | [Boletín UD7](../ejercicios/ud07.md) |

## Contenidos mínimos

Para superar el módulo profesional, el alumnado deberá demostrar el dominio práctico de los siguientes contenidos mínimos (correspondientes al **Nivel 3 · Suficiente** de las [rúbricas de evaluación](resultados-aprendizaje/index.md)):

| Unidad / RA | Contenidos mínimos exigibles |
| :---: | :--- |
| **UD1 · [RA1](resultados-aprendizaje/ra1.md)** *(15 %)* | Aplicar la tríada **CIA**, diferenciar seguridad física (CPD, SAI, RAID) y lógica, diseñar políticas de contraseñas y backups `3-2-1-1-0`, emplear criptografía moderna (`AES-256-GCM`, `SHA-256`, `Ed25519`) y describir las fases del análisis forense. |
| **UD2 · [RA2](resultados-aprendizaje/ra2.md)** *(15 %)* | Clasificar amenazas lógicas y anatomía de ataques, verificar integridad y actualizaciones del sistema, desplegar herramientas preventivas/paliativas (`ClamAV`, `Fail2ban`), gestionar certificados X.509 (`OpenSSL`/TLS), evaluar Wi-Fi (`WPA3`), controlar puertos/servicios y describir IDS/IPS (`Suricata`/`Wazuh`). |
| **UD3 · [RA3](resultados-aprendizaje/ra3.md)** *(15 %)* | Diseñar zonas perimetrales (WAN, DMZ, LAN), seleccionar protocolos seguros (`TLS 1.3`, `SSH`, `WireGuard`, `IPsec`), implantar una pasarela VPN funcional con **WireGuard** u **OpenSSH** endurecido (llaves Ed25519 + MFA) e integrar autenticación centralizada (**RADIUS/LDAP**). |
| **UD4 · [RA4](resultados-aprendizaje/ra4.md)** *(15 %)* | Clasificar tipos y niveles de cortafuegos, planificar políticas *default-deny*, implementar reglas *stateful* en **`nftables`/`ufw`** (o `OPNsense`), revisar logs de filtrado, diagnosticar problemas de conectividad con `tcpdump`/`nmap` y documentar la configuración. |
| **UD5 · [RA5](resultados-aprendizaje/ra5.md)** *(15 %)* | Diferenciar proxies directos, transparentes e inversos, instalar y configurar **Squid** con caché, autenticación y ACLs de restricción web, redirigir tráfico en modo transparente, monitorizar actividad con herramientas gráficas, desplegar un proxy inverso **Nginx/HAProxy** y documentar el servicio. |
| **UD6 · [RA6](resultados-aprendizaje/ra6.md)** *(15 %)* | Evaluar necesidades de HA (SLA, RTO, RPO), hardware redundante y virtualización (**Proxmox VE/KVM/Docker**), configurar un servidor redundante con **Keepalived (VRRP)**, un balanceador **HAProxy**, almacenamiento redundante (**RAID/ZFS**), comprender clústeres/escalabilidad y documentar soluciones HA. |
| **UD7 · [RA7](resultados-aprendizaje/ra7.md)** *(10 %)* | Identificar las obligaciones esenciales del **RGPD** y la **LOPDGDD** (roles, control de accesos, derechos ARSULIPO, notificación de brechas en 72 h), la **LSSI-CE** y las normas de gestión de seguridad (**ENS RD 311/2022**, **ISO/IEC 27001** y **Directiva NIS2**). |

## Bibliografía recomendada

Pulsa en la portada o el título de cada libro para consultar su ficha completa (también disponible desde [Recursos → Bibliografía](../recursos/bibliografia/index.md)).

| Portada | Título | Autor/es | Editorial | Año | ISBN |
| :---: | :--- | :--- | :--- | :---: | :--- |
| [![Portada La seguridad y la alta disponibilidad (Síntesis 2025)](../assets/bibliografia/fernandez-2025.svg){ .book-cover-thumb }](../recursos/bibliografia/fernandez-2025.md) | [**La seguridad y la alta disponibilidad**](../recursos/bibliografia/fernandez-2025.md) | Fernando Fernández Fidalgo | Editorial Síntesis | 2025 | `978-84-1357-437-0` |
| [![Portada Seguridad y alta disponibilidad (Síntesis 2019)](../assets/bibliografia/trivino-2019.svg){ .book-cover-thumb }](../recursos/bibliografia/trivino-2019.md) | [**Seguridad y alta disponibilidad**](../recursos/bibliografia/trivino-2019.md) | Ignacio Triviño Mosquera | Editorial Síntesis | 2019 | `978-84-9171-359-3` |
| [![Portada Seguridad y alta disponibilidad 2.ª ed. (Garceta 2018)](../assets/bibliografia/abad-2018.svg){ .book-cover-thumb }](../recursos/bibliografia/abad-2018.md) | [**Seguridad y alta disponibilidad (2.ª edición)**](../recursos/bibliografia/abad-2018.md) | Alfredo Abad Domingo | Garceta Grupo Editorial | 2018 | `978-84-17289-30-0` |
| [![Portada Seguridad y Alta Disponibilidad - Grado Superior (RA-MA 2011)](../assets/bibliografia/costas-2011.svg){ .book-cover-thumb }](../recursos/bibliografia/costas-2011.md) | [**Seguridad y Alta Disponibilidad (Grado Superior)**](../recursos/bibliografia/costas-2011.md) | Jesús Costas Santos y José Luis Raya Cabrera | RA-MA Editorial | 2011 | `978-84-9964-089-1` |

## Evaluación

### Resultados de aprendizaje

A continuación se recogen los **7 resultados de aprendizaje** oficiales del módulo (`RD 1629/2009`) y su peso orientativo en la calificación global. Pulsa en cualquier **RA** para abrir su ficha completa con criterios y rúbrica, o consulta el [resumen de resultados de aprendizaje](resultados-aprendizaje/index.md).

| RA | Resultado de aprendizaje | Unidad | Peso en el módulo |
| :---: | :--- | :---: | :---: |
| [**RA1**](resultados-aprendizaje/ra1.md) | [Adopta pautas y prácticas de tratamiento seguro de la información, reconociendo las vulnerabilidades de un sistema informático y la necesidad de asegurarlo.](resultados-aprendizaje/ra1.md) | [UD1](../temario/ud01/index.md) | **15 %** |
| [**RA2**](resultados-aprendizaje/ra2.md) | [Implanta mecanismos de seguridad activa, seleccionando y ejecutando contramedidas ante amenazas o ataques al sistema.](resultados-aprendizaje/ra2.md) | [UD2](../temario/ud02/index.md) | **15 %** |
| [**RA3**](resultados-aprendizaje/ra3.md) | [Implanta técnicas seguras de acceso remoto a un sistema informático, interpretando y aplicando el plan de seguridad.](resultados-aprendizaje/ra3.md) | [UD3](../temario/ud03/index.md) | **15 %** |
| [**RA4**](resultados-aprendizaje/ra4.md) | [Implanta cortafuegos para asegurar un sistema informático, analizando sus prestaciones y controlando el tráfico hacia la red interna.](resultados-aprendizaje/ra4.md) | [UD4](../temario/ud04/index.md) | **15 %** |
| [**RA5**](resultados-aprendizaje/ra5.md) | [Implanta servidores «proxy», aplicando criterios de configuración que garanticen el funcionamiento seguro del servicio.](resultados-aprendizaje/ra5.md) | [UD5](../temario/ud05/index.md) | **15 %** |
| [**RA6**](resultados-aprendizaje/ra6.md) | [Implanta soluciones de alta disponibilidad empleando técnicas de virtualización y configurando los entornos de prueba.](resultados-aprendizaje/ra6.md) | [UD6](../temario/ud06/index.md) | **15 %** |
| [**RA7**](resultados-aprendizaje/ra7.md) | [Reconoce la legislación y normativa sobre seguridad y protección de datos valorando su importancia.](resultados-aprendizaje/ra7.md) | [UD7](../temario/ud07/index.md) | **10 %** |
| **Total** | **7 resultados de aprendizaje** | **7 UDs** | **100 %** |

### Criterios de evaluación

Utiliza el filtro por **RA** o el buscador para consultar los **58 criterios de evaluación** oficiales del módulo junto con su peso dentro del resultado de aprendizaje y su peso global.

<div class="ce-filter-widget" data-ce-filter-widget>
  <div class="ce-filter-controls">
    <div class="ce-filter-pills" role="group" aria-label="Filtrar criterios por Resultado de Aprendizaje">
      <button type="button" class="ce-pill is-active" data-ra="ALL" aria-pressed="true">Todos (58)</button>
      <button type="button" class="ce-pill" data-ra="RA1" aria-pressed="false">RA1 (15 %)</button>
      <button type="button" class="ce-pill" data-ra="RA2" aria-pressed="false">RA2 (15 %)</button>
      <button type="button" class="ce-pill" data-ra="RA3" aria-pressed="false">RA3 (15 %)</button>
      <button type="button" class="ce-pill" data-ra="RA4" aria-pressed="false">RA4 (15 %)</button>
      <button type="button" class="ce-pill" data-ra="RA5" aria-pressed="false">RA5 (15 %)</button>
      <button type="button" class="ce-pill" data-ra="RA6" aria-pressed="false">RA6 (15 %)</button>
      <button type="button" class="ce-pill" data-ra="RA7" aria-pressed="false">RA7 (10 %)</button>
    </div>
    <div class="ce-filter-row">
      <input type="search" class="ce-search-input" placeholder="Buscar por código (ej. CE4d) o palabra clave..." aria-label="Buscar criterio de evaluación" />
      <div class="ce-summary" aria-live="polite">
        <span class="ce-badge">Criterios: <strong data-ce-count>58</strong></span>
        <span class="ce-badge">Peso en RA: <strong data-ce-ra-sum>—</strong></span>
        <span class="ce-badge">Peso global: <strong data-ce-global-sum>100,00 %</strong></span>
      </div>
    </div>
  </div>
  <div class="ce-ra-banner" hidden></div>
  <div class="ce-table-wrap">
    <table class="ce-table">
      <thead>
        <tr>
          <th>RA</th>
          <th>Código</th>
          <th>Criterio de evaluación</th>
          <th class="num">Peso en RA</th>
          <th class="num">Peso global</th>
        </tr>
      </thead>
      <tbody>
        <tr data-ra="RA1" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1a</td><td>Se ha valorado la importancia de asegurar la privacidad, coherencia y disponibilidad de la información en los sistemas informáticos.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1b</td><td>Se han descrito las diferencias entre seguridad física y lógica.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1c</td><td>Se han clasificado las principales vulnerabilidades de un sistema informático, según su tipología y origen.</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1d</td><td>Se ha contrastado la incidencia de las técnicas de ingeniería social en los fraudes informáticos.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1e</td><td>Se han adoptado políticas de contraseñas.</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="8.00" data-peso-global="1.20"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1f</td><td>Se han valorado las ventajas que supone la utilización de sistemas biométricos.</td><td class="num">8 %</td><td class="num">1,20 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="16.00" data-peso-global="2.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1g</td><td>Se han aplicado técnicas criptográficas en el almacenamiento y transmisión de la información.</td><td class="num">16 %</td><td class="num">2,40 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1h</td><td>Se ha reconocido la necesidad de establecer un plan integral de protección perimetral, especialmente en sistemas conectados a redes públicas.</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1i</td><td>Se han identificado las fases del análisis forense ante ataques a un sistema.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2a</td><td>Se han clasificado los principales tipos de amenazas lógicas contra un sistema informático.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2b</td><td>Se ha verificado el origen y la autenticidad de las aplicaciones instaladas en un equipo, así como el estado de actualización del sistema operativo.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2c</td><td>Se han identificado la anatomía de los ataques más habituales, así como las medidas preventivas y paliativas disponibles.</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2d</td><td>Se han analizado diversos tipos de amenazas, ataques y software malicioso, en entornos de ejecución controlados.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2e</td><td>Se han implantado aplicaciones específicas para la detección de amenazas y la eliminación de software malicioso.</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="16.00" data-peso-global="2.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2f</td><td>Se han utilizado técnicas de cifrado, firmas y certificados digitales en un entorno de trabajo basado en el uso de redes públicas.</td><td class="num">16 %</td><td class="num">2,40 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2g</td><td>Se han evaluado las medidas de seguridad de los protocolos usados en redes inalámbricas.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2h</td><td>Se ha reconocido la necesidad de inventariar y controlar los servicios de red que se ejecutan en un sistema.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2i</td><td>Se han descrito los tipos y características de los sistemas de detección de intrusiones.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3a</td><td>Se han descrito escenarios típicos de sistemas con conexión a redes públicas en los que se precisa fortificar la red interna.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3b</td><td>Se han clasificado las zonas de riesgo de un sistema, según criterios de seguridad perimetral.</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3c</td><td>Se han identificado los protocolos seguros de comunicación y sus ámbitos de utilización.</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="20.00" data-peso-global="3.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3d</td><td>Se han configurado redes privadas virtuales mediante protocolos seguros a distintos niveles.</td><td class="num">20 %</td><td class="num">3,00 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="16.00" data-peso-global="2.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3e</td><td>Se ha implantado un servidor como pasarela de acceso a la red interna desde ubicaciones remotas.</td><td class="num">16 %</td><td class="num">2,40 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3f</td><td>Se han identificado y configurado los posibles métodos de autenticación en el acceso de usuarios remotos a través de la pasarela.</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3g</td><td>Se ha instalado, configurado e integrado en la pasarela un servidor remoto de autenticación.</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4a</td><td>Se han descrito las características, tipos y funciones de los cortafuegos.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4b</td><td>Se han clasificado los niveles en los que se realiza el filtrado de tráfico.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4c</td><td>Se ha planificado la instalación de cortafuegos para limitar los accesos a determinadas zonas de la red.</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="20.00" data-peso-global="3.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4d</td><td>Se han configurado filtros en un cortafuegos a partir de un listado de reglas de filtrado.</td><td class="num">20 %</td><td class="num">3,00 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4e</td><td>Se han revisado los registros de sucesos de cortafuegos, para verificar que las reglas se aplican correctamente.</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4f</td><td>Se han probado distintas opciones para implementar cortafuegos, tanto software como hardware.</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4g</td><td>Se han diagnosticado problemas de conectividad en los clientes provocados por los cortafuegos.</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4h</td><td>Se ha elaborado documentación relativa a la instalación, configuración y uso de cortafuegos.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5a</td><td>Se han identificado los tipos de «proxy», sus características y funciones principales.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5b</td><td>Se ha instalado y configurado un servidor «proxy-cache».</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5c</td><td>Se han configurado los métodos de autenticación en el «proxy».</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5d</td><td>Se ha configurado un «proxy» en modo transparente.</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5e</td><td>Se ha utilizado el servidor «proxy» para establecer restricciones de acceso Web.</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5f</td><td>Se han solucionado problemas de acceso desde los clientes al «proxy».</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5g</td><td>Se han realizado pruebas de funcionamiento del «proxy», monitorizando su actividad con herramientas gráficas.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5h</td><td>Se ha configurado un servidor «proxy» en modo inverso.</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="8.00" data-peso-global="1.20"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5i</td><td>Se ha elaborado documentación relativa a la instalación, configuración y uso de servidores «proxy».</td><td class="num">8 %</td><td class="num">1,20 %</td></tr>
        <tr data-ra="RA6" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra6/">RA6</a></td><td class="ce-code">CE6a</td><td>Se han analizado supuestos y situaciones en las que se hace necesario implementar soluciones de alta disponibilidad.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA6" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra6/">RA6</a></td><td class="ce-code">CE6b</td><td>Se han identificado soluciones hardware para asegurar la continuidad en el funcionamiento de un sistema.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA6" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra6/">RA6</a></td><td class="ce-code">CE6c</td><td>Se han evaluado las posibilidades de la virtualización de sistemas para implementar soluciones de alta disponibilidad.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA6" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra6/">RA6</a></td><td class="ce-code">CE6d</td><td>Se ha implantado un servidor redundante que garantice la continuidad de servicios en casos de caída del servidor principal.</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA6" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra6/">RA6</a></td><td class="ce-code">CE6e</td><td>Se ha implantado un balanceador de carga a la entrada de la red interna.</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA6" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra6/">RA6</a></td><td class="ce-code">CE6f</td><td>Se han implantado sistemas de almacenamiento redundante sobre servidores y dispositivos específicos.</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA6" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra6/">RA6</a></td><td class="ce-code">CE6g</td><td>Se ha evaluado la utilidad de los sistemas de «clusters» para aumentar la fiabilidad y productividad del sistema.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA6" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra6/">RA6</a></td><td class="ce-code">CE6h</td><td>Se han analizado soluciones de futuro para un sistema con demanda creciente.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA6" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra6/">RA6</a></td><td class="ce-code">CE6i</td><td>Se han esquematizado y documentado soluciones para diferentes supuestos con necesidades de alta disponibilidad.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA7" data-peso-ra="18.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra7/">RA7</a></td><td class="ce-code">CE7a</td><td>Se ha descrito la legislación sobre protección de datos de carácter personal.</td><td class="num">18 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA7" data-peso-ra="14.00" data-peso-global="1.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra7/">RA7</a></td><td class="ce-code">CE7b</td><td>Se ha determinado la necesidad de controlar el acceso a la información personal almacenada.</td><td class="num">14 %</td><td class="num">1,40 %</td></tr>
        <tr data-ra="RA7" data-peso-ra="14.00" data-peso-global="1.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra7/">RA7</a></td><td class="ce-code">CE7c</td><td>Se han identificado las figuras legales que intervienen en el tratamiento y mantenimiento de los ficheros de datos.</td><td class="num">14 %</td><td class="num">1,40 %</td></tr>
        <tr data-ra="RA7" data-peso-ra="14.00" data-peso-global="1.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra7/">RA7</a></td><td class="ce-code">CE7d</td><td>Se ha contrastado el deber de poner a disposición de las personas los datos personales que les conciernen.</td><td class="num">14 %</td><td class="num">1,40 %</td></tr>
        <tr data-ra="RA7" data-peso-ra="14.00" data-peso-global="1.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra7/">RA7</a></td><td class="ce-code">CE7e</td><td>Se ha descrito la legislación actual sobre los servicios de la sociedad de la información y comercio electrónico.</td><td class="num">14 %</td><td class="num">1,40 %</td></tr>
        <tr data-ra="RA7" data-peso-ra="16.00" data-peso-global="1.60"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra7/">RA7</a></td><td class="ce-code">CE7f</td><td>Se han contrastado las normas sobre gestión de seguridad de la información.</td><td class="num">16 %</td><td class="num">1,60 %</td></tr>
        <tr data-ra="RA7" data-peso-ra="10.00" data-peso-global="1.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra7/">RA7</a></td><td class="ce-code">CE7g</td><td>Se ha comprendido la necesidad de conocer y respetar la normativa legal aplicable.</td><td class="num">10 %</td><td class="num">1,00 %</td></tr>
        <tr class="ce-empty-row" hidden>
          <td colspan="5">No hay criterios de evaluación que coincidan con el filtro seleccionado.</td>
        </tr>
      </tbody>
      <tfoot>
        <tr>
          <td colspan="3">Total visible</td>
          <td class="num" data-ce-foot-ra>—</td>
          <td class="num" data-ce-foot-global>100,00 %</td>
        </tr>
      </tfoot>
    </table>
  </div>
</div>

### Instrumentos de evaluación

| Instrumento | Descripción | Ficha |
| :--- | :--- | :---: |
| [**Pruebas objetivas**](instrumentos/pruebas-objetivas.md) | Exámenes teóricos y prácticos individuales sobre criptografía, defensa activa, VPN, cortafuegos, proxies, HA y marco legal | [Ver detalle](instrumentos/pruebas-objetivas.md) |
| [**Actividades entregables**](instrumentos/actividades-entregables.md) | Boletines prácticos, configuraciones (`nftables`, `squid`, `wireguard`, `haproxy`/`keepalived`) e informes entregados en Aules o GitHub | [Ver detalle](instrumentos/actividades-entregables.md) |
| [**Observación directa**](instrumentos/observacion-directa.md) | Seguimiento diario en laboratorio del trabajo técnico, diagnóstico de red, rigor ético y buenas prácticas de seguridad | [Ver detalle](instrumentos/observacion-directa.md) |
| [**Exposiciones y defensa**](instrumentos/exposiciones.md) | Demostración en vivo y defensa técnica de despliegues perimetrales, simulacros de *failover* y auditorías RGPD/ENS | [Ver detalle](instrumentos/exposiciones.md) |

## Contacto del profesor

| Campo | Información |
| :--- | :--- |
| **Docente** | Miguel Ángel Tomás Amat |
| **Centro** | IES Poeta Paco Mollà (Petrer) |
| **Correo electrónico** | `migueltomas.informatica@iespacomolla.es` |
| **GitHub** | [github.com/migueltomasamat](https://github.com/migueltomasamat) |
| **Tutorías y avisos de grupo** | Consultar horarios y convocatorias actualizadas en **Aules** |
