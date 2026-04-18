---
tags:
  - tipo/concepto
  - nivel/basico
  - dominio/protocolos
  - estado/en-progreso
aliases: []
creado: 2026-04-18
---
## Definición

Los **headers HTTP** son pares clave-valor que acompañan a cada petición y respuesta HTTP, transportando **metainformación** sobre el mensaje: qué formato tiene el cuerpo, quién lo envía, cómo debe cachearse, con qué credenciales, en qué idioma, con qué tamaño.

No son el contenido principal (eso es el cuerpo) ni la acción (eso son el verbo y la URL). Son el contexto que hace interpretable el mensaje.

## Por qué existen

HTTP separa deliberadamente **datos de metadatos**. Un cuerpo JSON no explica por sí mismo cómo debe tratarse — podría ser cacheable o no, podría requerir auth, podría venir comprimido. Los headers resuelven esto sin contaminar el cuerpo.

Esto permite algo crucial: que **intermediarios** (proxies, caches, load balancers) tomen decisiones leyendo solo los headers, sin inspeccionar ni entender el cuerpo. Por eso la web escala: tu CDN decide si cachea una respuesta mirando `Cache-Control`, sin necesidad de saber nada sobre el negocio que la generó.

## Anatomía

En el formato textual de HTTP/1.1, los headers son líneas `Clave: Valor` entre la línea de estado y el cuerpo:

```http
POST /users HTTP/1.1
Host: api.example.com
Content-Type: application/json
Content-Length: 42
Authorization: Bearer eyJhbGc...
Idempotency-Key: abc-123

{ "name": "Angel", "email": "ange@ex.com" }
```

La línea en blanco separa headers de cuerpo.

En HTTP/2 y HTTP/3 la representación binaria es distinta (usan HPACK/QPACK para comprimir), pero la **semántica** es la misma. Cuando se habla de "headers" se habla del concepto, no del formato.

## Propiedades importantes

### Nombres insensibles a mayúsculas

`Content-Type`, `content-type` y `CONTENT-TYPE` son el mismo header. Convención de estilo: `Title-Case` con guiones. No afecta al funcionamiento, ayuda a la legibilidad.

### Valores tipados informalmente

El estándar es texto, pero cada header tiene su propia gramática:

- Enteros: `Content-Length: 42`.
- Fechas en formato HTTP: `Date: Sat, 18 Apr 2026 12:00:00 GMT`.
- Listas separadas por comas: `Accept: text/html, application/json`.
- Directivas con parámetros: `Cache-Control: public, max-age=3600`.

Respetar las gramáticas definidas en los RFCs evita incompatibilidades.

### Múltiples valores para el mismo nombre

Algunos headers pueden aparecer varias veces o con lista separada por comas. Ambas formas son equivalentes:

```http
Accept-Encoding: gzip
Accept-Encoding: br
```

```http
Accept-Encoding: gzip, br
```

Otros headers (`Content-Type`, `Content-Length`) solo pueden aparecer una vez.

### Tamaño

No hay un límite oficial, pero en la práctica los servidores imponen 8-16 KB por petición total de headers. Superarlo devuelve `431 Request Header Fields Too Large`. Fuente típica de problemas con cookies grandes o tokens JWT gordos.

## Tipos según a qué afectan

### Generales (request y response)

- `Date` — fecha del mensaje.
- `Connection` — control de la conexión (keep-alive, close).
- `Cache-Control` — directivas de caché (ver [[Cacheabilidad HTTP]]).

### Request headers

Información sobre el cliente o la petición:

- `Host` — dominio solicitado (obligatorio en HTTP/1.1).
- `User-Agent` — identidad del cliente.
- `Accept`, `Accept-Language`, `Accept-Encoding` — qué acepta de vuelta el cliente.
- `Authorization` — credenciales.
- `Cookie` — cookies del dominio.
- `Referer` — URL de origen (sí, mal escrito, error histórico del RFC original).
- `If-None-Match`, `If-Modified-Since` — para peticiones condicionales (cache validation).
- `Idempotency-Key` — para [[Idempotency Keys]].

### Response headers

Información sobre el servidor o la respuesta:

- `Server` — software del servidor.
- `Set-Cookie` — fija cookies en el cliente.
- `Location` — URL de redirección o recurso creado (con `201 Created`).
- `ETag` — identificador de versión del recurso.
- `Last-Modified` — fecha de última modificación.
- `WWW-Authenticate` — qué tipo de auth se necesita (acompaña a `401`).
- `Allow` — métodos permitidos (acompaña a `405`).
- `Retry-After` — cuándo reintentar (acompaña a `429`, `503`).

### Entity headers (cuerpo)

Describen el cuerpo, tanto en request como en response:

- `Content-Type` — media type (`application/json`, `text/html`, `image/png`).
- `Content-Length` — tamaño en bytes.
- `Content-Encoding` — compresión aplicada (`gzip`, `br`).
- `Content-Language` — idioma.
- `Content-Disposition` — sugerencia para el cliente (ej. `attachment; filename="report.pdf"` para descargas).

### Seguridad

Una familia entera dedicada a política de seguridad del navegador:

- `Strict-Transport-Security` (HSTS) — fuerza HTTPS.
- `Content-Security-Policy` (CSP) — restricciones sobre qué recursos puede cargar una página.
- `X-Frame-Options` — protección contra clickjacking.
- `X-Content-Type-Options: nosniff` — impide MIME sniffing.
- `Access-Control-Allow-*` — política CORS (ver [[OPTIONS]]).

## Headers estándar vs personalizados

### Estándar

Definidos en los RFCs (9110 es el principal). Deberían usarse siempre que exista uno que cubra el caso.

### Custom / de aplicación

Cualquier servicio puede definir headers propios:

- `X-Request-Id: r-abc123` — tracing.
- `X-Rate-Limit-Remaining: 42` — cuántas peticiones quedan.
- `X-API-Version: 2` — versión de API.

**Nota histórica sobre `X-`:** durante años la convención era prefijar los headers personalizados con `X-`. El RFC 6648 (2012) **desaconsejó esta práctica** porque muchos `X-` acababan estandarizándose y quedaban para siempre con el prefijo incongruente (`X-Forwarded-For`). Recomendación actual: nombres sin prefijo, descriptivos. Pero la industria sigue usando `X-` ampliamente por inercia.

## Headers y privacidad

Los headers son **texto plano sobre TLS**. Van cifrados entre cliente y servidor, pero:

- Cualquier intermediario en la cadena (proxy corporativo con intercepción SSL, load balancer propio) los ve en claro.
- Se logean por defecto en muchos sistemas. Incluir tokens JWT largos en headers significa que esos tokens viven en logs.
- **No pongas información sensible en headers personalizados** si puedes evitarlo. Contraseñas, secretos, PII — nunca.
- `Authorization` es necesariamente sensible; otros headers deben serlo solo si hay motivo.

## Errores típicos

- **No enviar `Content-Type` en POST/PUT con cuerpo.** El servidor lo interpreta como `application/octet-stream` o falla. Siempre declarar el media type del cuerpo.
- **`Host` incorrecto en HTTP/1.1.** Algunos servidores multi-dominio responden 400 o 404.
- **Confundir `Accept` con `Content-Type`.** `Accept` dice "qué acepto recibir", `Content-Type` dice "qué estoy enviando". Son distintos.
- **Olvidar `Vary` en respuestas personalizadas.** Un proxy puede servir datos de un usuario a otro. Ver [[Cacheabilidad HTTP]].
- **Headers gigantes.** Cookies acumuladas o JWTs densos pueden superar el límite del servidor.
- **Rely en `User-Agent` para lógica crítica.** Es falseable y cambia de formato. Solo para analytics, nunca para auth.

## El `Host` y el virtual hosting

Un detalle histórico que vale la pena tener claro: en HTTP/1.0 `Host` no existía. Cada IP servía un solo dominio. HTTP/1.1 lo añadió como **obligatorio** precisamente para permitir que un mismo servidor alojase múltiples dominios en la misma IP (virtual hosting). Es la razón por la que tu hosting compartido puede tener 100 webs en la misma máquina.

## Relacionado

- [[HTTP verbs]]
- [[HTTP status codes]]
- [[Cacheabilidad HTTP]]
- [[HEAD]]
- [[OPTIONS]]
- [[Idempotency Keys]]
- [[REST]]
- [[Response Envelope]]
- Véase también `[[CORS]]` — _pendiente_, `[[ETag]]` — _pendiente_, `[[Content negotiation]]` — _pendiente_.

## Fuentes

- RFC 9110 — _HTTP Semantics_, capítulo sobre Fields (nombre actual de los headers).
- RFC 6648 — _Deprecating the "X-" Prefix_.
- MDN Web Docs — _HTTP headers_ (referencia práctica por nombre).
- IANA Message Headers Registry — listado oficial completo.