---
hide:
  - navigation
---

# RA1. Adopta pautas y prácticas de tratamiento seguro de la información, reconociendo las vulnerabilidades de un sistema informático y la necesidad de asegurarlo.

| Propiedad | Valor |
| :--- | :--- |
| **Código** | `RA1` |
| **Peso en el módulo** | **15 %** |
| **Unidad didáctica asociada** | [UD1. Seguridad física, lógica, criptografía y análisis forense](../../temario/ud01/index.md) |
| **Boletín de prácticas** | [Boletín UD1](../../ejercicios/ud01.md) |
| **Número de criterios** | 9 |

## Criterios de evaluación

| Código | Criterio de evaluación | Peso en el RA | Peso global en el módulo |
| :---: | :--- | :---: | :---: |
| **CE1a** | Se ha valorado la importancia de asegurar la privacidad, coherencia y disponibilidad de la información en los sistemas informáticos. | 10 % | 1,50 % |
| **CE1b** | Se han descrito las diferencias entre seguridad física y lógica. | 10 % | 1,50 % |
| **CE1c** | Se han clasificado las principales vulnerabilidades de un sistema informático, según su tipología y origen. | 12 % | 1,80 % |
| **CE1d** | Se ha contrastado la incidencia de las técnicas de ingeniería social en los fraudes informáticos. | 10 % | 1,50 % |
| **CE1e** | Se han adoptado políticas de contraseñas. | 12 % | 1,80 % |
| **CE1f** | Se han valorado las ventajas que supone la utilización de sistemas biométricos. | 8 % | 1,20 % |
| **CE1g** | Se han aplicado técnicas criptográficas en el almacenamiento y transmisión de la información. | 16 % | 2,40 % |
| **CE1h** | Se ha reconocido la necesidad de establecer un plan integral de protección perimetral, especialmente en sistemas conectados a redes públicas. | 12 % | 1,80 % |
| **CE1i** | Se han identificado las fases del análisis forense ante ataques a un sistema. | 10 % | 1,50 % |
| **Total** | **9 criterios de evaluación** | **100 %** | **15,00 %** |

---

## Rúbrica de evaluación (UD1 · Seguridad física, lógica, criptografía y análisis forense)

!!! info "Escala de consecución"
    Cada criterio se valora en 5 niveles progresivos aplicados al análisis de riesgos, protección física/lógica, respaldos `3-2-1-1-0`, criptografía moderna y respuesta forense trabajados en el [Boletín UD1](../../ejercicios/ud01.md).

<div class="rubric-wrap" markdown>

| Criterio (Peso) | Nivel 1 · Insuficiente (0–2) | Nivel 2 · En proceso (3–4) | Nivel 3 · Suficiente (5–6) | Nivel 4 · Notable (7–8) | Nivel 5 · Excelente (9–10) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CE1a** *(10 %)*<br>Tríada CIA | No identifica confidencialidad, integridad ni disponibilidad. | Cita las siglas CIA sin relacionarlas con incidentes reales. | Explica confidencialidad, integridad, disponibilidad y autenticidad sobre activos concretos. | Analiza incidentes de seguridad determinando qué pilares se ven afectados y su impacto en negocio. | Diseña una matriz de valoración de activos CIA con controles preventivos, detectivos y correctivos. |
| **CE1b** *(10 %)*<br>Seguridad física y lógica | Confunde controles físicos con mecanismos lógicos. | Enumera ejemplos aislados sin criterios de clasificación. | Diferencia medidas físicas/ambientales (CPD, SAI, control físico) y lógicas (permisos, cifrado, backups). | Dimensiona SAI, climatización, redundancia eléctrica y política de copias `3-2-1-1-0` (`BorgBackup`/`Restic`). | Integra un plan coherente de continuidad que articula protección física, inmutabilidad de backups y pruebas de restauración. |
| **CE1c** *(12 %)*<br>Vulnerabilidades | No distingue vulnerabilidad, amenaza ni riesgo. | Nombra algunos fallos sin clasificarlos por origen ni tipología. | Clasifica vulnerabilidades de hardware, software, red y humanas vinculándolas a CVE/CVSS. | Prioriza vulnerabilidades reales según vector de ataque, criticidad y exposición del servicio. | Propone un plan de remediación basado en análisis de riesgos y fuentes oficiales (INCIBE/CCN-CERT/NVD). |
| **CE1d** *(10 %)*<br>Ingeniería social | Desconoce qué es la ingeniería social. | Menciona el *phishing* de forma genérica sin diferenciar variantes. | Contrasta *phishing*, *spear phishing*, *vishing*, *smishing*, *pretexting* y *baiting* con casos reales. | Identifica indicadores técnicos (SPF/DKIM/DMARC, dominios *typosquatting*) y sesgos explotados. | Diseña controles técnicos y protocolos de concienciación para mitigar fraudes (BEC, robo de credenciales). |
| **CE1e** *(12 %)*<br>Políticas de contraseñas | Propone claves débiles o reglas obsoletas sin fundamento. | Exige solo complejidad básica sin gestor ni MFA. | Configura políticas PAM (`pam_pwquality`, `pam_faillock`), frases de paso largas y gestores de contraseñas. | Alinea la política con NIST SP 800-63B (entropía, listas de brechas, `Argon2id` y autenticación multifactor). | Implanta y valida técnicamente políticas de autenticación resistentes a fuerza bruta y *credential stuffing*. |
| **CE1f** *(8 %)*<br>Sistemas biométricos | Desconoce cómo opera la autenticación biométrica. | Cita huella o rostro sin evaluar limitaciones ni privacidad. | Valora ventajas, tipos (fisiológica y conductual) y métricas (FAR, FRR, EER) de la biometría. | Contrasta biometría como factor de desbloqueo local (FIDO2/WebAuthn) frente a almacenamiento centralizado. | Evalúa riesgos de revocación, suplantación (*spoofing*) e implicaciones legales como dato de categoría especial. |
| **CE1g** *(16 %)*<br>Criptografía | No distingue cifrado simétrico, asimétrico ni hash. | Ejecuta algún comando criptográfico con algoritmos débiles o sin verificar. | Aplica cifrado simétrico (`AES-256-GCM`), hash (`SHA-256`) y firma/cifrado asimétrico (`Ed25519`/`GPG`) con `OpenSSL`. | Gestiona cifrado en reposo (LUKS/backups cifrados) y en tránsito protegiendo claves y *nonces*. | Combina criptografía híbrida, derivación robusta (`Argon2id`), verificación de integridad y rotación de claves. |
| **CE1h** *(12 %)*<br>Protección perimetral | Conecta servidores directamente a Internet sin segmentación. | Menciona el cortafuegos como única medida aislada. | Justifica un plan integral de defensa en profundidad y protección perimetral en sistemas conectados a redes públicas. | Diseña capas coordinadas (perímetro, DMZ, filtrado, bastión y monitorización) para una pyme. | Documenta una arquitectura perimetral completa con matriz de flujos y principios de confianza cero (*Zero Trust*). |
| **CE1i** *(10 %)*<br>Análisis forense | Desconoce cómo actuar tras un incidente de seguridad. | Apaga o modifica el equipo destruyendo evidencias volátiles. | Identifica las fases forenses (identificación, preservación, adquisición, análisis, documentación y presentación). | Aplica orden de volatilidad (RFC 3227), imágenes bit a bit (`dd`/`dc3dd`) y hashes `SHA-256` en cadena de custodia. | Ejecuta una recopilación forense reproducible de evidencias y redacta un informe pericial técnico riguroso. |

</div>

---

[:lucide-arrow-left: Volver a resultados de aprendizaje](index.md) · [Guía didáctica](../index.md#resultados-de-aprendizaje)
