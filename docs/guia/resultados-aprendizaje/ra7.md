---
hide:
  - navigation
---

# RA7. Reconoce la legislación y normativa sobre seguridad y protección de datos valorando su importancia.

| Propiedad | Valor |
| :--- | :--- |
| **Código** | `RA7` |
| **Peso en el módulo** | **10 %** |
| **Unidad didáctica asociada** | [UD7. Legislación y normativa sobre seguridad y protección de datos](../../temario/ud07/index.md) |
| **Boletín de prácticas** | [Boletín UD7](../../ejercicios/ud07.md) |
| **Número de criterios** | 7 |

## Criterios de evaluación

| Código | Criterio de evaluación | Peso en el RA | Peso global en el módulo |
| :---: | :--- | :---: | :---: |
| **CE7a** | Se ha descrito la legislación sobre protección de datos de carácter personal. | 18 % | 1,80 % |
| **CE7b** | Se ha determinado la necesidad de controlar el acceso a la información personal almacenada. | 14 % | 1,40 % |
| **CE7c** | Se han identificado las figuras legales que intervienen en el tratamiento y mantenimiento de los ficheros de datos. | 14 % | 1,40 % |
| **CE7d** | Se ha contrastado el deber de poner a disposición de las personas los datos personales que les conciernen. | 14 % | 1,40 % |
| **CE7e** | Se ha descrito la legislación actual sobre los servicios de la sociedad de la información y comercio electrónico. | 14 % | 1,40 % |
| **CE7f** | Se han contrastado las normas sobre gestión de seguridad de la información. | 16 % | 1,60 % |
| **CE7g** | Se ha comprendido la necesidad de conocer y respetar la normativa legal aplicable. | 10 % | 1,00 % |
| **Total** | **7 criterios de evaluación** | **100 %** | **10,00 %** |

---

## Rúbrica de evaluación (UD7 · Legislación y normativa sobre seguridad y protección de datos)

!!! info "Escala de consecución"
    Cada criterio se valora en 5 niveles progresivos aplicados al cumplimiento del **RGPD**, **LOPDGDD**, **LSSI-CE**, **ENS (RD 311/2022)**, **ISO/IEC 27001** y **Directiva NIS2** trabajados en el [Boletín UD7](../../ejercicios/ud07.md).

<div class="rubric-wrap" markdown>

| Criterio (Peso) | Nivel 1 · Insuficiente (0–2) | Nivel 2 · En proceso (3–4) | Nivel 3 · Suficiente (5–6) | Nivel 4 · Notable (7–8) | Nivel 5 · Excelente (9–10) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CE7a** *(18 %)*<br>Protección de datos | Desconoce el RGPD y la LOPDGDD o cita normativa derogada (LOPD 1999). | Menciona el RGPD sin detallar principios ni bases legitimadoras. | Describe el **RGPD (UE 2016/679)** y la **LOPDGDD (LO 3/2018)**: principios, bases legitimadoras, datos especiales y Registro de Actividades de Tratamiento (RAT). | Analiza responsabilidad proactiva (*accountability*), privacidad desde el diseño y por defecto y Evaluaciones de Impacto (EIPD). | Aplica el marco RGPD/LOPDGDD a un sistema real diagnosticando incumplimientos y medidas técnicas/organizativas exactas. |
| **CE7b** *(14 %)*<br>Control de acceso | No relaciona la normativa con medidas técnicas de acceso a los datos. | Cita contraseñas sin mínimo privilegio, cifrado ni trazabilidad. | Justifica control de accesos por roles (RBAC), cifrado en reposo/tránsito, seudonimización, registros de acceso y plazos de conservación. | Vincula el control de acceso técnico con el art. 32 del RGPD y la gestión de brechas de seguridad (notificación a la AEPD en **72 horas**). | Diseña un procedimiento técnico completo de control de acceso, auditoría y respuesta ante brecha de datos personales. |
| **CE7c** *(14 %)*<br>Figuras legales | Confunde responsable, encargado y autoridad de control. | Nombra alguna figura sin definir sus obligaciones contractuales. | Identifica **Interesado**, **Responsable del tratamiento**, **Encargado del tratamiento**, **Delegado de Protección de Datos (DPD/DPO)** y **AEPD**. | Explica cuándo es obligatorio designar DPD y qué cláusulas exige el contrato de encargo (art. 28 RGPD, p. ej. *cloud*/hosting). | Determina con precisión los roles legales en arquitecturas multi-proveedor (SaaS, *cloud*, subencargados y transferencias internacionales). |
| **CE7d** *(14 %)*<br>Derechos de las personas | Desconoce los derechos de los interesados sobre sus datos. | Cita derechos ARCO antiguos omitiendo portabilidad, limitación o supresión. | Contrasta los derechos **ARSULIPO** (Acceso, Rectificación, Supresión/olvido, Limitación, Portabilidad, Oposición y decisiones automatizadas) y el plazo de respuesta (**1 mes**). | Detalla el deber de información transparente por capas (arts. 13–14 RGPD) y cómo verificar la identidad del solicitante. | Diseña un flujo operativo y técnico para atender solicitudes ARSULIPO (exportación portable, borrado seguro y bloqueo legal). |
| **CE7e** *(14 %)*<br>LSSI-CE y comercio electrónico | Desconoce qué regula la LSSI-CE. | Menciona el aviso de cookies sin el resto de obligaciones legales. | Describe la **LSSI-CE (Ley 34/2002)**: aviso legal (art. 10), comunicaciones comerciales (antispam), contratación electrónica y política de cookies (consentimiento informado). | Audita un sitio web real verificando cumplimiento de información previa, rechazo fácil de cookies no técnicas y desistimiento. | Propone un informe de adecuación LSSI-CE completo separando cookies técnicas exentas de analíticas/publicitarias. |
| **CE7f** *(16 %)*<br>Normas de gestión SGSI | No distingue legislación obligatoria de estándares certificables. | Cita ISO 27001 o ENS sin explicar su estructura ni ámbito. | Contrasta **ENS (RD 311/2022)** (ámbito público y proveedores, categorías Básica/Media/Alta), **ISO/IEC 27001:2022** (SGSI/PDCA) y **Directiva NIS2** (entidades esenciales/importantes y notificación 24 h/72 h). | Relaciona medidas técnicas de UD1–UD6 (cifrado, backups, IDS, cortafuegos, HA) con controles concretos del ENS e ISO 27001. | Elabora una hoja de ruta de adecuación ENS/ISO 27001/NIS2 priorizando controles obligatorios y evidencias de auditoría. |
| **CE7g** *(10 %)*<br>Respeto normativo y ética | Desestima las consecuencias legales del mal uso de sistemas o datos. | Menciona multas de forma genérica sin vincularlo al rol del administrador. | Comprende responsabilidades administrativas (sanciones RGPD/LSSI-CE), civiles y penales (delitos informáticos del Código Penal) y límites de las pruebas autorizadas. | Aplica código deontológico del administrador de sistemas: confidencialidad, autorización escrita para auditorías y proporcionalidad. | Argumenta decisiones técnicas equilibrando operatividad, privacidad, seguridad jurídica y ética profesional. |

</div>

---

[:lucide-arrow-left: Volver a resultados de aprendizaje](index.md) · [Guía didáctica](../index.md#resultados-de-aprendizaje)
