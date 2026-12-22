---
hide:
  - navigation
---

# UD7. Legislación y normativa sobre seguridad y protección de datos

| Propiedad | Detalle |
| :--- | :--- |
| **Resultado de aprendizaje** | [RA7. Reconoce la legislación y normativa sobre seguridad y protección de datos valorando su importancia.](../../guia/resultados-aprendizaje/ra7.md) |
| **Peso en el módulo** | **10 %** (`CE7a`–`CE7g`) |
| **Temas clave** | **RGPD (UE 2016/679)** y **LOPDGDD (LO 3/2018)**, principios y bases legitimadoras, roles legales (Interesado, Responsable, Encargado, **DPD/DPO**, **AEPD**), derechos **ARSULIPO**, notificación de brechas (**72 h**), **LSSI-CE (Ley 34/2002)** y cookies, **ENS (RD 311/2022)**, **ISO/IEC 27001:2022**, **Directiva NIS2** y responsabilidad ética/penal |
| **Boletín práctico** | [Boletín UD7 — Actividades y casos prácticos](../../ejercicios/ud07.md) |

---

## 1. Protección de datos personales: **RGPD** y **LOPDGDD**

En España y la Unión Europea, el tratamiento de cualquier dato que identifique o haga identificable a una persona física (nombre, DNI, correo corporativo nominal, dirección IP, huella biométrica) está regulado por el **Reglamento (UE) 2016/679 (RGPD)** y la **Ley Orgánica 3/2018 (LOPDGDD)** (la antigua LOPD de 1999 está derogada).

### Principios esenciales (art. 5 RGPD) y responsabilidad proactiva (*accountability*)

- **Licitud, lealtad y transparencia:** todo tratamiento exige una **base legitimadora** (consentimiento inequívoco, ejecución de contrato, obligación legal, interés vital, misión de interés público o interés legítimo).
- **Limitación de la finalidad y minimización de datos:** recoger únicamente los datos estrictamente necesarios y conservarlos el plazo imprescindible.
- **Exactitud, integridad y confidencialidad (art. 32):** exige al administrador de sistemas implantar medidas técnicas verificables: **control de acceso RBAC, cifrado, seudonimización, copias de seguridad probadas y auditoría**.
- **Privacidad desde el diseño y por defecto**, **Registro de Actividades de Tratamiento (RAT)** y **Evaluación de Impacto (EIPD)** cuando exista alto riesgo (p. ej. biometría, videovigilancia masiva o perfilado automatizado).
- **Brechas de seguridad:** obligación de notificar a la **AEPD** en un plazo máximo de **72 horas** desde que se tiene constancia (salvo que sea improbable un riesgo para los derechos y libertades) y a los afectados si el riesgo es alto.

### Figuras legales y derechos **ARSULIPO**

<iframe class="anatomy-embed" src="../../assets/ud07/roles-derechos-rgpd.html" loading="lazy"></iframe>

| Figura legal | Papel y obligaciones principales |
| :--- | :--- |
| **Interesado** | Persona física titular de los datos personales |
| **Responsable del tratamiento** | Entidad que decide fines y medios (p. ej. centro educativo, empresa, hospital) |
| **Encargado del tratamiento** | Proveedor que trata datos por cuenta del responsable (p. ej. proveedor *cloud*, hosting, gestoría); exige **contrato del art. 28 RGPD** |
| **DPD / DPO** | Delegado de Protección de Datos: supervisa cumplimiento y asesora (obligatorio en AA. PP., centros docentes, sanidad y tratamientos masivos) |
| **AEPD** | Agencia Española de Protección de Datos: autoridad estatal de control y potestad sancionadora |

Los interesados pueden ejercer en el plazo de respuesta máximo de **1 mes** los derechos **ARSULIPO**: **A**cceso, **R**ectificación, **S**upresión (derecho al olvido), **L**imitación del tratamiento, **P**ortabilidad (en formato estructurado legible por máquina como JSON/CSV) y **O**posición (incluido no ser objeto de decisiones únicamente automatizadas).

---

## 2. Servicios de la Sociedad de la Información y Comercio Electrónico (**LSSI-CE**)

La **Ley 34/2002 (LSSI-CE)** regula sitios web corporativos, tiendas *online*, plataformas y servicios digitales que constituyan una actividad económica:

1. **Aviso legal (art. 10):** denominación social, NIF, domicilio, correo electrónico de contacto, datos registrales y códigos de conducta.
2. **Comunicaciones comerciales (*antispam*, art. 21):** prohibido enviar publicidad por correo o SMS sin autorización previa expresa (salvo relación contractual previa sobre productos similares y ofreciendo siempre baja sencilla gratuita).
3. **Contratación electrónica:** información clara previa a la compra, confirmación de pedido y derecho de desistimiento conforme a consumo.
4. **Política de *cookies* (art. 22.2 y Guía AEPD):** las *cookies* **técnicas** (sesión, carrito, seguridad) están exentas; las **analíticas, de personalización o publicitarias** exigen **consentimiento informado previo**, con botón de **Rechazar** al mismo nivel visual que **Aceptar** (sin casillas premarcadas ni «seguir navegando»).

---

## 3. Estándares y marcos de ciberseguridad: **ENS**, **ISO 27001** y **NIS2**

<iframe class="anatomy-embed" src="../../assets/ud07/marco-cumplimiento-ens-nis2.html" loading="lazy"></iframe>

| Marco / Norma | Naturaleza y ámbito | Estructura y exigencias clave |
| :--- | :--- | :--- |
| **ENS (RD 311/2022)** | **Obligatorio** para Administraciones Públicas españolas y proveedores privados que les presten servicios | Categorías **Básica, Media y Alta** según 5 dimensiones (C, I, D, Autenticidad, Trazabilidad). Medidas en 3 marcos: organizativo (`org`), operacional (`op`) y protección (`mp`). Auditoría bienal |
| **ISO/IEC 27001:2022** | Estándar internacional **certificable** (voluntario, muy exigido en licitaciones y clientes) | Implanta un **SGSI** basado en mejora continua (**PDCA**) y **93 controles** del Anexo A agrupados en 4 bloques (Organizativos, Personas, Físicos y Tecnológicos) |
| **Directiva (UE) 2022/2555 (NIS2)** | **Obligatoria** en la UE para entidades esenciales e importantes (energía, transporte, salud, infraestructura digital, MSP/cloud) | Gestión de riesgos en cadena de suministro, responsabilidad directa de la dirección y notificación escalonada de incidentes significativos (**alerta temprana 24 h**, notificación **72 h**, informe final **1 mes**) |

---

## 4. Responsabilidad profesional, ética y límites legales del administrador

El administrador de sistemas maneja privilegios máximos sobre datos personales y secretos empresariales. El **Código Penal español** tipifica como delitos el acceso ilícito a sistemas (`art. 197 bis`), el descubrimiento y revelación de secretos (`art. 197`) y los daños informáticos (`art. 264`). Por ello:

- **Nunca** ejecutes escaneos (`nmap`), pruebas de intrusión ni capturas de tráfico sobre sistemas ajenos sin **autorización expresa por escrito** que delimite el alcance.
- Respeta siempre el **secreto profesional**, aplica el principio de **mínimo privilegio** incluso para tus propias cuentas y documenta cada intervención técnica de forma auditable.

---

## 5. Actividades de la unidad

| Actividad | Enfoque | Criterios | Enlace |
| :---: | :--- | :---: | :---: |
| **Act. 1** | Auditoría RGPD/LOPDGDD: principios, roles (art. 28), control técnico de acceso y brecha 72 h | `CE7a`, `CE7b`, `CE7c` | [Ir a Act. 1](../../ejercicios/ud07.md#act-1-auditoria-rgpd-roles-brecha) |
| **Act. 2** | Diseño del flujo técnico-administrativo para atender solicitudes **ARSULIPO** en 1 mes | `CE7d` | [Ir a Act. 2](../../ejercicios/ud07.md#act-2-flujo-derechos-arsulipo) |
| **Act. 3** | Auditoría **LSSI-CE** de un sitio web real (aviso legal, cookies y comunicaciones comerciales) | `CE7e` | [Ir a Act. 3](../../ejercicios/ud07.md#act-3-auditoria-lssi-cookies) |
| **Act. 4** | Mapeo de controles técnicos (UD1–UD6) frente a **ENS (RD 311/2022)**, **ISO 27001** y **NIS2** | `CE7f`, `CE7g` | [Ir a Act. 4](../../ejercicios/ud07.md#act-4-ens-iso27001-nis2-etica) |

---

## 6. Recursos y lecturas complementarias

- [AEPD — Agencia Española de Protección de Datos (Guías RGPD, Cookies y Brechas)](https://www.aepd.es/)
- [BOE — Real Decreto 311/2022, Esquema Nacional de Seguridad (ENS)](https://www.boe.es/eli/es/rd/2022/05/03/311)
- [CCN-CERT — Guías de Seguridad de las TIC (serie CCN-STIC 800)](https://www.ccn-cert.cni.es/es/guias.html)
- [Vídeos explicativos de la UD7](../../recursos/videos.md#ud7-legislacion-y-normativa-rgpd-lopdgdd-lssi-ce-ens-y-nis2)
