---
hide:
  - navigation
---

# Chuleta práctica: OpenSSL, PKI X.509, OpenSSH y WireGuard

Referencia rápida de comandos seguros y modernos (2026) utilizados en las unidades `UD1`, `UD2`, `UD3` y `UD5`.

---

## 1. Cifrado simétrico, hashes y firmas con OpenSSL 3.x

```bash
# Hash criptográfico SHA-256 de un fichero o imagen forense
sha256sum evidencia.img > evidencia.img.sha256
sha256sum -c evidencia.img.sha256

# Cifrado simétrico con AES-256-CBC + PBKDF2 (OpenSSL CLI)
openssl enc -aes-256-cbc -pbkdf2 -iter 600000 -salt \
  -in informe.pdf -out informe.pdf.enc

# Descifrado
openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 \
  -in informe.pdf.enc -out informe_recuperado.pdf

# Par de claves Ed25519 y firma digital de un fichero
openssl genpkey -algorithm ED25519 -out privada_ed25519.pem
openssl pkey -in privada_ed25519.pem -pubout -out publica_ed25519.pem
openssl pkeyutl -sign -inkey privada_ed25519.pem -rawin -in contrato.txt -out contrato.sig
openssl pkeyutl -verify -pubin -inkey publica_ed25519.pem -rawin -in contrato.txt -sigfile contrato.sig
```

---

## 2. Creación de una CA interna y certificado servidor con SAN

Los navegadores modernos exigen siempre la extensión **Subject Alternative Name (SAN)**; el campo `CN` por sí solo no basta:

```bash
# 1. Clave y certificado de la CA raíz privada (ECDSA P-256)
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:prime256v1 -out ca.key
chmod 600 ca.key
openssl req -x509 -new -key ca.key -sha256 -days 1825 \
  -subj "/C=ES/O=IES Poeta Paco Molla/CN=ASIR Lab Root CA" \
  -out ca.crt

# 2. Clave y CSR del servidor web
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:prime256v1 -out web.key
chmod 600 web.key
openssl req -new -key web.key \
  -subj "/C=ES/O=ASIR Lab/CN=portal.sad.local" \
  -out web.csr

# 3. Fichero de extensiones SAN
cat <<'EOF' > web.ext
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage = digitalSignature
extendedKeyUsage = serverAuth
subjectAltName = @alt_names

[alt_names]
DNS.1 = portal.sad.local
IP.1 = 172.16.10.20
EOF

# 4. Firma del certificado por la CA interna
openssl x509 -req -in web.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out web.crt -days 365 -sha256 -extfile web.ext

# 5. Verificación de la cadena
openssl verify -CAfile ca.crt web.crt
```

---

## 3. OpenSSH endurecido con Ed25519 y `ProxyJump`

```bash
# Generar llave Ed25519 protegida con frase de paso robusta
ssh-keygen -t ed25519 -a 100 -C "admin@sad-lab" -f ~/.ssh/id_ed25519_sad

# Copiar clave pública al bastión
ssh-copy-id -i ~/.ssh/id_ed25519_sad.pub admin@198.51.100.10

# Saltar hacia un servidor interno en LAN a través del bastión
ssh -J admin@198.51.100.10 admin@10.20.0.50
```

Directivas mínimas en `/etc/ssh/sshd_config.d/99-hardening.conf`:

```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
KbdInteractiveAuthentication yes
AuthenticationMethods publickey,keyboard-interactive
MaxAuthTries 3
AllowUsers admin
X11Forwarding no
```

---

## 4. Claves y despliegue rápido de WireGuard

```bash
# Generar par de claves con permisos estrictos
umask 077
wg genkey | tee /etc/wireguard/server.key | wg pubkey > /etc/wireguard/server.pub
wg genpsk > /etc/wireguard/preshared.key

# Levantar interfaz y comprobar estado de handshakes
sudo wg-quick up wg0
sudo systemctl enable wg-quick@wg0
sudo wg show
```

---

[:lucide-arrow-left: Volver a Manuales adicionales](index.md)
