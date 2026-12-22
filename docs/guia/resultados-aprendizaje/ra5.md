---
hide:
  - navigation
---

# RA5. Implanta servidores «proxy», aplicando criterios de configuración que garanticen el funcionamiento seguro del servicio.

| Propiedad | Valor |
| :--- | :--- |
| **Código** | `RA5` |
| **Peso en el módulo** | **15 %** |
| **Unidad didáctica asociada** | [UD5. Servidores proxy directos, transparentes e inversos](../../temario/ud05/index.md) |
| **Boletín de prácticas** | [Boletín UD5](../../ejercicios/ud05.md) |
| **Número de criterios** | 9 |

## Criterios de evaluación

| Código | Criterio de evaluación | Peso en el RA | Peso global en el módulo |
| :---: | :--- | :---: | :---: |
| **CE5a** | Se han identificado los tipos de «proxy», sus características y funciones principales. | 10 % | 1,50 % |
| **CE5b** | Se ha instalado y configurado un servidor «proxy-cache». | 14 % | 2,10 % |
| **CE5c** | Se han configurado los métodos de autenticación en el «proxy». | 12 % | 1,80 % |
| **CE5d** | Se ha configurado un «proxy» en modo transparente. | 12 % | 1,80 % |
| **CE5e** | Se ha utilizado el servidor «proxy» para establecer restricciones de acceso Web. | 12 % | 1,80 % |
| **CE5f** | Se han solucionado problemas de acceso desde los clientes al «proxy». | 10 % | 1,50 % |
| **CE5g** | Se han realizado pruebas de funcionamiento del «proxy», monitorizando su actividad con herramientas gráficas. | 10 % | 1,50 % |
| **CE5h** | Se ha configurado un servidor «proxy» en modo inverso. | 12 % | 1,80 % |
| **CE5i** | Se ha elaborado documentación relativa a la instalación, configuración y uso de servidores «proxy». | 8 % | 1,20 % |
| **Total** | **9 criterios de evaluación** | **100 %** | **15,00 %** |

---

## Rúbrica de evaluación (UD5 · Servidores proxy directos, transparentes e inversos)

!!! info "Escala de consecución"
    Cada criterio se valora en 5 niveles progresivos aplicados al despliegue de **Squid** (proxy-caché, autenticación, ACLs, modo transparente y monitorización) y proxy inverso con **Nginx / HAProxy** trabajados en el [Boletín UD5](../../ejercicios/ud05.md).

<div class="rubric-wrap" markdown>

| Criterio (Peso) | Nivel 1 · Insuficiente (0–2) | Nivel 2 · En proceso (3–4) | Nivel 3 · Suficiente (5–6) | Nivel 4 · Notable (7–8) | Nivel 5 · Excelente (9–10) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CE5a** *(10 %)*<br>Tipos de proxy | Confunde proxy directo, transparente e inverso. | Describe el proxy únicamente como filtro de páginas web. | Identifica proxy directo (*forward*), transparente, inverso (*reverse*), SOCKS y proxy-caché con sus funciones. | Contrasta cuándo usar proxy directo frente a proxy inverso y qué implica el método `CONNECT` en tráfico HTTPS. | Diseña una topología que integra proxy directo saliente para LAN y proxy inverso entrante en DMZ. |
| **CE5b** *(14 %)*<br>Proxy-caché | No consigue poner en marcha Squid o lo deja abierto (`open proxy`). | Instala Squid sin configurar caché en disco/RAM ni redes autorizadas. | Instala y configura **Squid** restringido a la LAN, inicializa `cache_dir` (`squid -z`) y verifica aciertos `TCP_HIT`/`TCP_MISS`. | Ajusta `cache_mem`, política de reemplazo, `maximum_object_size` y puertos seguros (`Safe_ports`, `SSL_ports`). | Optimiza parámetros de caché, valida sintaxis con `squid -k parse` y mide la reducción de ancho de banda y latencia. |
| **CE5c** *(12 %)*<br>Autenticación | Permite navegación anónima cuando el escenario exige usuarios. | Activa `auth_param` sin asociarlo correctamente a `http_access`. | Configura autenticación (`basic_ncsa_auth` con `htpasswd` o LDAP) exigiendo credenciales válidas antes de autorizar tráfico. | Diferencia perfiles de usuario (p. ej. `admin` vs. `estandar`) con políticas distintas y gestiona sesiones/caché de credenciales. | Integra autenticación contra directorio externo (LDAP) y documenta las limitaciones de autenticación en modo transparente. |
| **CE5d** *(12 %)*<br>Modo transparente | No redirige el tráfico ni configura el puerto de intercepción. | Añade `intercept` en Squid sin regla NAT en el cortafuegos (o viceversa). | Configura `http_port 3129 intercept` junto con redirección `nftables` (`prerouting redirect`) sin modificar el navegador del cliente. | Asegura que no se puede puentear el proxy desde la LAN y analiza implicaciones de intercepción HTTPS (*SSL Bump* y privacidad). | Implanta proxy transparente seguro en pasarela Linux/OPNsense verificando tráfico en `access.log` y políticas de bypass selectivo. |
| **CE5e** *(12 %)*<br>Restricciones web | No aplica filtros o el orden de `http_access` anula las reglas. | Bloquea una URL aislada sin considerar subdominios ni horarios. | Configura ACLs por red, dominio (`dstdomain`), horario (`time`), expresiones o extensiones (`urlpath_regex`) en el orden correcto. | Usa listas externas de dominios bloqueados, páginas de error personalizadas y perfiles diferenciados por departamento. | Combina filtrado de dominios, control de ancho de banda (`delay_pools`) y verificación exhaustiva de casos permitidos/denegados. |
| **CE5f** *(10 %)*<br>Problemas en clientes | No logra que los clientes naveguen a través del proxy. | Resuelve fallos por ensayo y error sin revisar logs ni códigos HTTP. | Diagnostica y resuelve errores frecuentes (`403 Forbidden`, `407 Proxy Auth Required`, `502/504`, DNS o `no_proxy` para intranet). | Configura correctamente variables de entorno (`http_proxy`/`https_proxy`), navegador y autodetección PAC/WPAD. | Documenta un protocolo de diagnóstico rápido combinando `curl -x`, `access.log`, `cache.log` y `nftables`. |
| **CE5g** *(10 %)*<br>Pruebas y monitorización | No verifica el servicio ni analiza registros de uso. | Consulta solo texto bruto sin métricas agregadas. | Ejecuta pruebas funcionales y monitoriza uso, `HIT/MISS`, tráfico y dominios con herramientas gráficas (`SquidAnalyzer`, `SARG` o `GoAccess`). | Interpreta informes de consumo por usuario/IP, tasa de aciertos de caché y bloqueos `TCP_DENIED`. | Automatiza la generación periódica de informes gráficos y alertas básicas de saturación o uso anómalo. |
| **CE5h** *(12 %)*<br>Proxy inverso | Confunde el proxy inverso con redirección de puertos simple. | Configura `proxy_pass` en claro sin cabeceras ni aislamiento. | Configura un proxy inverso con **Nginx** o **HAProxy** con terminación **TLS 1.3**, enrutamiento por dominio/ruta y ocultación de backends. | Propaga IP real (`X-Forwarded-For`, `X-Forwarded-Proto`), aplica cabeceras de seguridad y límites de tasa (`limit_req`). | Despliega proxy inverso endurecido en DMZ con caché de estáticos, múltiples backends y comprobación con `curl -Ik`. |
| **CE5i** *(8 %)*<br>Documentación | No documenta la instalación ni los ficheros de configuración. | Entrega fragmentos sueltos sin explicar ACLs ni configuración cliente. | Documenta instalación, arquitectura, `squid.conf`/configuración Nginx, ACLs, guía de cliente y pruebas de validación. | Incluye política de uso aceptable, rotación de logs y resolución de códigos de error habituales. | Entrega un manual operativo completo y reproducible listo para el equipo de sistemas. |

</div>

---

[:lucide-arrow-left: Volver a resultados de aprendizaje](index.md) · [Guía didáctica](../index.md#resultados-de-aprendizaje)
