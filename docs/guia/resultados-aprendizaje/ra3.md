---
hide:
  - navigation
---

# RA3. Implanta técnicas seguras de acceso remoto a un sistema informático, interpretando y aplicando el plan de seguridad.

| Propiedad | Valor |
| :--- | :--- |
| **Código** | `RA3` |
| **Peso en el módulo** | **15 %** |
| **Unidad didáctica asociada** | [UD3. Acceso remoto seguro, VPN y seguridad perimetral](../../temario/ud03/index.md) |
| **Boletín de prácticas** | [Boletín UD3](../../ejercicios/ud03.md) |
| **Número de criterios** | 7 |

## Criterios de evaluación

| Código | Criterio de evaluación | Peso en el RA | Peso global en el módulo |
| :---: | :--- | :---: | :---: |
| **CE3a** | Se han descrito escenarios típicos de sistemas con conexión a redes públicas en los que se precisa fortificar la red interna. | 10 % | 1,50 % |
| **CE3b** | Se han clasificado las zonas de riesgo de un sistema, según criterios de seguridad perimetral. | 14 % | 2,10 % |
| **CE3c** | Se han identificado los protocolos seguros de comunicación y sus ámbitos de utilización. | 14 % | 2,10 % |
| **CE3d** | Se han configurado redes privadas virtuales mediante protocolos seguros a distintos niveles. | 20 % | 3,00 % |
| **CE3e** | Se ha implantado un servidor como pasarela de acceso a la red interna desde ubicaciones remotas. | 16 % | 2,40 % |
| **CE3f** | Se han identificado y configurado los posibles métodos de autenticación en el acceso de usuarios remotos a través de la pasarela. | 14 % | 2,10 % |
| **CE3g** | Se ha instalado, configurado e integrado en la pasarela un servidor remoto de autenticación. | 12 % | 1,80 % |
| **Total** | **7 criterios de evaluación** | **100 %** | **15,00 %** |

---

## Rúbrica de evaluación (UD3 · Acceso remoto seguro, VPN y seguridad perimetral)

!!! info "Escala de consecución"
    Cada criterio se valora en 5 niveles progresivos aplicados al diseño perimetral, túneles **WireGuard / IPsec / OpenSSH**, pasarelas endurecidas y autenticación centralizada (**RADIUS / LDAP**) trabajados en el [Boletín UD3](../../ejercicios/ud03.md).

<div class="rubric-wrap" markdown>

| Criterio (Peso) | Nivel 1 · Insuficiente (0–2) | Nivel 2 · En proceso (3–4) | Nivel 3 · Suficiente (5–6) | Nivel 4 · Notable (7–8) | Nivel 5 · Excelente (9–10) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CE3a** *(10 %)*<br>Escenarios de fortificación | Expone servicios internos directamente a Internet sin justificación. | Identifica el teletrabajo sin analizar riesgos ni requisitos. | Describe escenarios de sedes remotas, teletrabajo, servicios públicos y administración remota que requieren fortificación. | Contrasta líneas dedicadas frente a VPN sobre Internet evaluando coste, latencia y superficie expuesta. | Justifica la arquitectura de acceso remoto más adecuada según criticidad, número de usuarios y plan de seguridad. |
| **CE3b** *(14 %)*<br>Zonas de riesgo y DMZ | Mezcla servidores públicos, base de datos y equipos de usuario en la misma red. | Dibuja una DMZ sin definir qué servicios van en cada zona. | Clasifica WAN, DMZ y LAN interna, diferenciando subred protegida débil (un cortafuegos) y fuerte (doble cortafuegos). | Define reglas de tráfico permitidas y prohibidas entre zonas (bloqueo DMZ → LAN, publicación controlada). | Diseña segmentación avanzada (DMZ, gestión *out-of-band*, VLANs internas y bastión) con diagrama completo. |
| **CE3c** *(14 %)*<br>Protocolos seguros | Confunde protocolos en claro (Telnet/FTP/HTTP) con variantes seguras. | Menciona SSH o HTTPS sin ubicar su capa ni ámbito de uso. | Identifica TLS 1.3/HTTPS, SSH, SFTP, WireGuard, IPsec (IKEv2) y OpenVPN según capa OSI y caso de uso. | Compara rendimiento, cifrado, complejidad y atravesamiento NAT entre WireGuard, IPsec y OpenVPN. | Selecciona protocolos y suites criptográficas modernas descartando algoritmos y versiones obsoletas (TLS < 1.2, SSHv1). |
| **CE3d** *(20 %)*<br>Configuración de VPN | No logra establecer ningún túnel VPN funcional. | Genera claves pero el túnel no cursa tráfico o falla el enrutamiento. | Configura un túnel VPN de red con **WireGuard** (o OpenVPN/IPsec) y reenvío seguro a nivel de aplicación con **SSH**. | Ajusta `AllowedIPs`, *keepalive*, NAT/reenvío IP y verifica el cifrado del tráfico con `wg show` y `tcpdump`. | Despliega escenarios *road-warrior* y *site-to-site* con mínimo privilegio de rutas, rotación de pares y pruebas completas. |
| **CE3e** *(16 %)*<br>Pasarela de acceso | Deja el servidor de acceso sin enrutamiento ni endurecimiento básico. | Activa SSH o VPN por defecto sin restringir orígenes ni usuarios. | Implanta una pasarela Linux (`OpenSSH` bastión y/o pasarela `WireGuard`) con `ip_forward`, permisos seguros y salto a la red interna. | Endurece `sshd_config` (`PermitRootLogin no`, `PasswordAuthentication no`, `AllowUsers`, `ProxyJump`) y registra accesos. | Construye una pasarela de acceso remoto reproducible, monitorizada, con límites de tasa y pruebas desde red externa simulada. |
| **CE3f** *(14 %)*<br>Métodos de autenticación | Permite acceso remoto con contraseñas simples y cuenta `root`. | Utiliza claves SSH sin frase de paso o sin desactivar contraseña. | Configura autenticación con claves **Ed25519** y segundo factor **MFA (TOTP/PAM)** o certificados cliente. | Combina doble factor (`AuthenticationMethods publickey,keyboard-interactive`) y valida rechazos ante factor faltante. | Aplica políticas de llaves hardware/FIDO2 o certificados SSH de corta duración con trazabilidad individual. |
| **CE3g** *(12 %)*<br>Servidor remoto de autenticación | Solo gestiona cuentas locales aisladas en cada servidor. | Instala FreeRADIUS o LDAP sin integrarlo con la pasarela. | Instala y configura un servidor **FreeRADIUS** (o LDAP/SSSD) e integra la validación remota desde la pasarela. | Protege el intercambio con secretos compartidos robustos / LDAPS y verifica pruebas con `radtest` y logs. | Implementa autenticación y autorización centralizada (grupos/atributos) con tolerancia a fallos y auditoría de accesos. |

</div>

---

[:lucide-arrow-left: Volver a resultados de aprendizaje](index.md) · [Guía didáctica](../index.md#resultados-de-aprendizaje)
