---
hide:
  - navigation
---

# UD1. Seguridad física, lógica, criptografía y análisis forense

| Propiedad | Detalle |
| :--- | :--- |
| **Resultado de aprendizaje** | [RA1. Adopta pautas y prácticas de tratamiento seguro de la información, reconociendo las vulnerabilidades de un sistema informático y la necesidad de asegurarlo.](../../guia/resultados-aprendizaje/ra1.md) |
| **Peso en el módulo** | **15 %** (`CE1a`–`CE1i`) |
| **Temas clave** | Tríada **CIA**, seguridad física/ambiental (CPD, SAI, control físico), seguridad lógica y respaldos **`3-2-1-1-0`** (`BorgBackup`/`Restic`), vulnerabilidades (CVE/CVSS), ingeniería social, contraseñas (NIST SP 800-63B, `PAM`, `Argon2id`), biometría/FIDO2, criptografía moderna (**AES-256-GCM**, **SHA-256/SHA-3**, **Ed25519**, OpenSSL, LUKS), protección perimetral y análisis forense (RFC 3227) |
| **Boletín práctico** | [Boletín UD1 — Actividades y casos prácticos](../../ejercicios/ud01.md) |

---

## 1. Tríada CIA, seguridad física y seguridad lógica

Todo sistema de información debe proteger tres propiedades fundamentales (**tríada CIA**), complementadas por la **autenticidad** y la **trazabilidad**:

- **Confidencialidad:** solo las personas o procesos autorizados acceden a la información (cifrado, RBAC, control físico).
- **Integridad:** los datos permanecen íntegros y sin alteraciones no autorizadas (hashes `SHA-256`, firmas digitales, permisos).
- **Disponibilidad:** los sistemas y datos están accesibles cuando el negocio los necesita (SAI, RAID, copias `3-2-1-1-0`, alta disponibilidad).

### Seguridad física frente a seguridad lógica

| Dimensión | Seguridad física y ambiental | Seguridad lógica |
| :--- | :--- | :--- |
| **Objetivo** | Proteger el hardware, el CPD y el entorno físico | Proteger el sistema operativo, servicios, red y datos |
| **Controles habituales** | Control de acceso físico, CCTV, SAI (*UPS on-line*), climatización, detección/extinción de incendios, cerraduras en racks | Principio de mínimo privilegio, cifrado en reposo (LUKS) y tránsito (TLS), contraseñas + MFA, cortafuegos, backups cifrados |
| **Resiliencia ante desastres** | Generador eléctrico, doble acometida, CPD secundario | Regla **`3-2-1-1-0`**: 3 copias, 2 soportes, 1 externa, 1 inmutable/*air-gapped*, 0 errores al verificar restauración |

<iframe class="anatomy-embed" src="../../assets/ud01/triada-cia-backup-32110.html" loading="lazy"></iframe>

### Copias cifradas y deduplicadas con `Restic` o `BorgBackup`

```bash
# Inicializar repositorio cifrado en almacenamiento externo (Restic)
restic -r sftp:backup@10.50.0.20:/srv/backups/repo-asir init

# Ejecutar copia incremental deduplicada y cifrada
restic -r sftp:backup@10.50.0.20:/srv/backups/repo-asir backup /etc /srv/datos

# Verificar integridad y retención (0 errores en la regla 3-2-1-1-0)
restic -r sftp:backup@10.50.0.20:/srv/backups/repo-asir check --read-data-subset=10%
restic -r sftp:backup@10.50.0.20:/srv/backups/repo-asir forget --keep-daily 7 --keep-weekly 4 --prune
```

---

## 2. Vulnerabilidades, amenazas e ingeniería social

Es esencial diferenciar tres conceptos clave en el análisis de riesgos:

- **Vulnerabilidad:** debilidad técnica, de configuración u organizativa (identificada públicamente mediante **CVE** y puntuada con **CVSS v3.1/v4.0** de 0 a 10).
- **Amenaza:** evento o actor capaz de explotar una vulnerabilidad (fallo hardware, *ransomware*, error humano, atacante externo).
- **Riesgo:** probabilidad de materialización × impacto sobre el negocio.

### Ingeniería social

La mayoría de brechas corporativas comienzan explotando el factor humano:

- ***Phishing* / *Spear phishing* / *Whaling*:** correos fraudulentos masivos o altamente dirigidos (suplantando directivos — *BEC*).
- ***Vishing* y *Smishing*:** engaños telefónicos o por SMS suplantando soporte técnico o entidades bancarias.
- ***Pretexting* y *Baiting*:** invención de escenarios urgentes o abandono de dispositivos USB manipulados.
- **Mitigación técnica:** SPF + DKIM + DMARC en modo `reject`, autenticación **FIDO2/WebAuthn** (resistente a *phishing* por vínculo criptográfico al dominio) y concienciación continua.

---

## 3. Políticas de contraseñas modernas y biometría

Siguiendo las recomendaciones actuales del **NIST SP 800-63B** y del **CCN-CERT**:

- Priorizar **longitud (frases de paso ≥ 12–16 caracteres)** sobre reglas arbitrarias de rotación periódica sin indicio de compromiso.
- Comprobar contraseñas contra listas de credenciales filtradas y utilizar un **gestor de contraseñas** (KeePassXC, Bitwarden/Vaultwarden).
- Almacenar credenciales siempre con funciones de derivación resistentes a GPU (**`Argon2id`** o `yescrypt` en `/etc/shadow`, nunca MD5 ni SHA-1).
- Reforzar en Linux con **`pam_pwquality`** y bloqueo ante fuerza bruta con **`pam_faillock`**.

### Sistemas biométricos

Los sistemas biométricos (huella, reconocimiento facial, iris, venas o comportamiento) se evalúan mediante **FAR** (*False Acceptance Rate*), **FRR** (*False Rejection Rate*) y su punto de equilibrio **EER** (*Equal Error Rate*). Dado que un rasgo biométrico **no se puede revocar** y constituye un dato de categoría especial (art. 9 RGPD), la práctica recomendada es utilizarlo como **desbloqueo local de una clave criptográfica** (p. ej. **FIDO2 / Passkeys** en el enclave seguro del dispositivo) en lugar de enviar plantillas biométricas a servidores remotos.

---

## 4. Criptografía aplicada con OpenSSL y GPG

| Primitiva | Algoritmos recomendados (2026) | Evitar / obsoletos | Propiedad que garantiza |
| :--- | :--- | :--- | :--- |
| **Cifrado simétrico** | **AES-256-GCM**, ChaCha20-Poly1305 | DES, 3DES, RC4, AES-ECB | Confidencialidad + integridad autenticada (AEAD) |
| **Función hash** | **SHA-256**, SHA-384, **SHA-3 / BLAKE3** | MD5, SHA-1 | Integridad y huellas digitales |
| **Derivación / contraseñas** | **Argon2id**, scrypt, PBKDF2-HMAC-SHA256 | MD5-crypt, SHA-1 sin sal | Protección de contraseñas frente a fuerza bruta |
| **Cifrado y firma asimétrica** | **Ed25519**, ECDSA (P-256/P-384), RSA ≥ 3072 bits | RSA 1024, DSA | Autenticidad, no repudio e intercambio de claves |

<iframe class="anatomy-embed" src="../../assets/ud01/criptografia-moderna-flujo.html" loading="lazy"></iframe>

```bash
# 1. Cifrado simétrico AES-256 con derivación PBKDF2 en OpenSSL
openssl enc -aes-256-cbc -pbkdf2 -iter 600000 -salt -in informe.pdf -out informe.pdf.enc
openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 -in informe.pdf.enc -out informe_rec.pdf

# 2. Huella de integridad SHA-256
sha256sum informe.pdf > informe.pdf.sha256
sha256sum -c informe.pdf.sha256

# 3. Generación de par de claves Ed25519 y firma digital verificable
openssl genpkey -algorithm ED25519 -out clave_privada.pem
chmod 600 clave_privada.pem
openssl pkey -in clave_privada.pem -pubout -out clave_publica.pem
openssl pkeyutl -sign -inkey clave_privada.pem -rawin -in informe.pdf -out informe.sig
openssl pkeyutl -verify -pubin -inkey clave_publica.pem -rawin -in informe.pdf -sigfile informe.sig
```

---

## 5. Protección perimetral y fases del análisis forense

Un servidor conectado a redes públicas nunca debe depender de un único control: aplicamos **defensa en profundidad** (cortafuegos perimetral + DMZ + bastión + cifrado + monitorización + backups inmutables).

Cuando a pesar de todo ocurre un incidente, el **análisis forense digital** sigue seis fases estrictas para preservar el valor probatorio (**cadena de custodia**):

1. **Identificación:** detectar el incidente, aislar el sistema de red (sin apagarlo de golpe si hay evidencias en RAM) y definir alcance.
2. **Preservación:** documentar fecha/hora UTC, responsables y precintar evidencias.
3. **Adquisición respetando el orden de volatilidad (`RFC 3227`):** registros CPU/RAM (`LiME`/`avml`) → conexiones y procesos activos (`ss`, `ps`, `lsof`) → archivos temporales y logs → imagen bit a bit de disco (`dd`/`dc3dd`) calculando su hash `SHA-256` inmediato.
4. **Análisis:** examinar siempre **copias de trabajo** (nunca el disco original) buscando líneas de tiempo, binarios modificados e indicadores de compromiso (IoC).
5. **Documentación y presentación:** informe técnico reproducible y comprensible con anexos de hashes y trazabilidad.

---

## 6. Actividades de la unidad

| Actividad | Enfoque | Criterios | Enlace |
| :---: | :--- | :---: | :---: |
| **Act. 1** | Análisis CIA, seguridad física/lógica y plan de copias `3-2-1-1-0` con `Restic` | `CE1a`, `CE1b`, `CE1h` | [Ir a Act. 1](../../ejercicios/ud01.md#act-1-cia-fisica-backup) |
| **Act. 2** | Clasificación de vulnerabilidades (CVE/CVSS) y estudio de casos de ingeniería social | `CE1c`, `CE1d` | [Ir a Act. 2](../../ejercicios/ud01.md#act-2-vulnerabilidades-ingenieria-social) |
| **Act. 3** | Política de contraseñas Linux (`PAM`), `Argon2id` y evaluación de biometría/FIDO2 | `CE1e`, `CE1f` | [Ir a Act. 3](../../ejercicios/ud01.md#act-3-contrasenas-biometria) |
| **Act. 4** | Laboratorio criptográfico con OpenSSL: AES-256, `SHA-256`, firma `Ed25519` y LUKS | `CE1g` | [Ir a Act. 4](../../ejercicios/ud01.md#act-4-criptografia-openssl) |
| **Act. 5** | Protocolo de respuesta y adquisición forense respetando RFC 3227 y cadena de custodia | `CE1i` | [Ir a Act. 5](../../ejercicios/ud01.md#act-5-analisis-forense-rfc3227) |

---

## 7. Recursos y lecturas complementarias

- [NIST SP 800-63B — Digital Identity Guidelines (Authentication)](https://pages.nist.gov/800-63-3/sp800-63b.html)
- [RFC 3227 — Guidelines for Evidence Collection and Archiving](https://datatracker.ietf.org/doc/html/rfc3227)
- [Manual de OpenSSL, PKI y WireGuard del módulo](../../recursos/manuales/openssl-pki-wireguard.md)
- [Vídeos explicativos de la UD1](../../recursos/videos.md#ud1-seguridad-fisica-logica-criptografia-y-analisis-forense)
