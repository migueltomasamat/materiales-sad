# Manuales adicionales

Guías técnicas transversales para dominar el laboratorio de redes y alta disponibilidad, la criptografía/PKI con acceso remoto y el endurecimiento Linux durante todo el curso en **Seguridad y Alta Disponibilidad (2.º ASIR)**.

<div class="grid cards" markdown>

-   :lucide-network:{ .lg .middle } **Laboratorio DMZ y HA con Docker y KVM**

    ---

    Topología reproducible de redes aisladas (`WAN`, `DMZ`, `LAN`), direccionamiento, contenedores para proxy/HAProxy y máquinas virtuales Proxmox/KVM para prácticas de `UD3`–`UD6`.

    [:lucide-arrow-right: Abrir manual](laboratorio-dmz-ha-docker.md)

-   :lucide-key-round:{ .lg .middle } **OpenSSL, PKI X.509, OpenSSH y WireGuard**

    ---

    Chuleta práctica de cifrado `AES-256-GCM`, generación de CA interna y certificados SAN, endurecimiento de `OpenSSH` (`Ed25519` + MFA) y despliegue de túneles **WireGuard**.

    [:lucide-arrow-right: Abrir manual](openssl-pki-wireguard.md)

-   :lucide-shield-alert:{ .lg .middle } **Auditoría y hardening Linux**

    ---

    Checklist operativa para inventariar servicios (`ss`/`nmap`), asegurar `sysctl` y PAM, automatizar parches, desplegar `Fail2ban`/`Lynis` y depurar logs de red.

    [:lucide-arrow-right: Abrir manual](auditoria-hardening-linux.md)

</div>
