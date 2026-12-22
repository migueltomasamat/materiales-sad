---
hide:
  - navigation
---

# RA2. Implanta mecanismos de seguridad activa, seleccionando y ejecutando contramedidas ante amenazas o ataques al sistema.

| Propiedad | Valor |
| :--- | :--- |
| **Código** | `RA2` |
| **Peso en el módulo** | **15 %** |
| **Unidad didáctica asociada** | [UD2. Mecanismos de seguridad activa, PKI y detección de intrusiones](../../temario/ud02/index.md) |
| **Boletín de prácticas** | [Boletín UD2](../../ejercicios/ud02.md) |
| **Número de criterios** | 9 |

## Criterios de evaluación

| Código | Criterio de evaluación | Peso en el RA | Peso global en el módulo |
| :---: | :--- | :---: | :---: |
| **CE2a** | Se han clasificado los principales tipos de amenazas lógicas contra un sistema informático. | 10 % | 1,50 % |
| **CE2b** | Se ha verificado el origen y la autenticidad de las aplicaciones instaladas en un equipo, así como el estado de actualización del sistema operativo. | 10 % | 1,50 % |
| **CE2c** | Se han identificado la anatomía de los ataques más habituales, así como las medidas preventivas y paliativas disponibles. | 12 % | 1,80 % |
| **CE2d** | Se han analizado diversos tipos de amenazas, ataques y software malicioso, en entornos de ejecución controlados. | 10 % | 1,50 % |
| **CE2e** | Se han implantado aplicaciones específicas para la detección de amenazas y la eliminación de software malicioso. | 12 % | 1,80 % |
| **CE2f** | Se han utilizado técnicas de cifrado, firmas y certificados digitales en un entorno de trabajo basado en el uso de redes públicas. | 16 % | 2,40 % |
| **CE2g** | Se han evaluado las medidas de seguridad de los protocolos usados en redes inalámbricas. | 10 % | 1,50 % |
| **CE2h** | Se ha reconocido la necesidad de inventariar y controlar los servicios de red que se ejecutan en un sistema. | 10 % | 1,50 % |
| **CE2i** | Se han descrito los tipos y características de los sistemas de detección de intrusiones. | 10 % | 1,50 % |
| **Total** | **9 criterios de evaluación** | **100 %** | **15,00 %** |

---

## Rúbrica de evaluación (UD2 · Mecanismos de seguridad activa, PKI y detección de intrusiones)

!!! info "Escala de consecución"
    Cada criterio se valora en 5 niveles progresivos aplicados al hardening Linux, verificación de software, despliegue de PKI X.509/TLS, seguridad Wi-Fi y detección con `Fail2ban`, `Suricata` y `Wazuh` trabajados en el [Boletín UD2](../../ejercicios/ud02.md).

<div class="rubric-wrap" markdown>

| Criterio (Peso) | Nivel 1 · Insuficiente (0–2) | Nivel 2 · En proceso (3–4) | Nivel 3 · Suficiente (5–6) | Nivel 4 · Notable (7–8) | Nivel 5 · Excelente (9–10) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CE2a** *(10 %)*<br>Amenazas lógicas | No distingue tipos básicos de malware ni ataques lógicos. | Cita virus y troyanos sin diferenciar mecanismos de propagación. | Clasifica *ransomware*, gusanos, troyanos, *rootkits*, *spyware*, *botnets* y ataques de red/aplicación. | Relaciona cada amenaza con sus vectores de entrada, persistencia y técnicas MITRE ATT&CK básicas. | Elabora una matriz de amenazas priorizada para servidores Linux/Windows con controles específicos. |
| **CE2b** *(10 %)*<br>Autenticidad y parches | Instala binarios de origen no fiable sin comprobar firmas ni parches. | Actualiza paquetes manualmente sin verificar firmas ni repositorios. | Verifica hashes `SHA-256`, firmas GPG/APT, estado de paquetes y actualizaciones automáticas (`unattended-upgrades`). | Audita repositorios confiables, integridad de binarios (`debsums`/`AIDE`) y política de parcheo priorizado. | Automatiza verificación de integridad, control de cambios y gestión continua de actualizaciones seguras. |
| **CE2c** *(12 %)*<br>Anatomía de ataques | Desconoce las fases de un ataque informático. | Describe ataques de forma vaga sin distinguir prevención de contención. | Identifica fases de reconocimiento, explotación, persistencia y exfiltración, y medidas preventivas/paliativas. | Analiza casos reales (fuerza bruta SSH, MitM, DDoS, *ransomware*) proponiendo mitigaciones en cada fase. | Diseña un *playbook* operativo de prevención, detección temprana y contención ante incidentes habituales. |
| **CE2d** *(10 %)*<br>Análisis controlado | Ejecuta muestras o pruebas en equipos de producción sin aislamiento. | Usa una VM sin desactivar red ni crear instantáneas. | Configura un laboratorio aislado (*host-only*/sin Internet, *snapshots*) para analizar muestras inocuas (EICAR) y simulaciones. | Realiza análisis estático/dinámico básico (cadenas, hashes, tráfico, procesos) documentando IoC. | Extrae indicadores de compromiso reproducibles y valida reglas de detección sin riesgo de fuga del entorno. |
| **CE2e** *(12 %)*<br>Detección y antimalware | No instala ni configura herramientas de detección o respuesta. | Instala un antivirus o `Fail2ban` sin activar ni probar reglas. | Implanta `ClamAV` (firmas actualizadas y escaneo programado) y `Fail2ban` protegiendo SSH/web. | Combina `ClamAV`, `Fail2ban` y auditoría de *hardening* (`Lynis`/`rkhunter`) validando alertas y bloqueos. | Despliega defensa multicapa automatizada con cuarentena, alertas centralizadas y verificación de falsos positivos. |
| **CE2f** *(16 %)*<br>PKI y certificados | Confunde certificado, clave privada y autoridad certificadora. | Genera un certificado autofirmado sin cadena de confianza ni SAN. | Crea una CA privada con `OpenSSL`, firma certificados X.509 con SAN y comprende la emisión automática con `Let's Encrypt`. | Configura TLS 1.3 en servidor web, verifica cadena con `openssl s_client` y gestiona revocación (CRL/OCSP). | Implementa ciclo de vida completo PKI (CA raíz/intermedia, renovación ACME, firma de documentos y verificación rigurosa). |
| **CE2g** *(10 %)*<br>Redes inalámbricas | Considera seguro WEP/WPA o contraseñas compartidas débiles. | Recomienda WPA2 sin valorar vulnerabilidades ni entorno empresarial. | Evalúa WEP, WPA, WPA2-PSK, **WPA3-SAE** y **WPA2/WPA3-Enterprise (802.1X/RADIUS)**. | Analiza ataques comunes (*Evil Twin*, deautenticación, diccionario) y contramedidas (PMF/802.11w, segmentación VLAN). | Diseña un esquema inalámbrico corporativo seguro (SSID invitados aislado + Enterprise 802.1X con certificados). |
| **CE2h** *(10 %)*<br>Servicios de red | Desconoce qué puertos y demonios escuchan en sus servidores. | Lista puertos sin relacionarlos con procesos ni superficie de ataque. | Inventaria puertos y servicios locales/remotos (`ss -tulnp`, `nmap`), deshabilita servicios innecesarios y restringe `bind`. | Contrastando estado esperado vs. real, elimina exposición innecesaria y aplica principio de mínima superficie. | Automatiza auditorías periódicas de puertos abiertos y mantiene un inventario vivo de servicios autorizados. |
| **CE2i** *(10 %)*<br>Sistemas IDS/IPS | No distingue IDS de IPS ni NIDS de HIDS. | Define IDS de forma genérica sin citar métodos de detección. | Clasifica HIDS/NIDS, IDS/IPS, detección por firmas vs. anomalías, y describe `Suricata` y `Wazuh`. | Analiza alertas reales o reglas de `Suricata`/FIM en `Wazuh` interpretando severidad y contexto de red. | Integra detección NIDS/HIDS con respuesta activa y correlación SIEM minimizando falsos positivos. |

</div>

---

[:lucide-arrow-left: Volver a resultados de aprendizaje](index.md) · [Guía didáctica](../index.md#resultados-de-aprendizaje)
