---
tags:
  - tipo/concepto
  - nivel/basico
  - dominio/
  - dominio/protocolos
  - estado/en-progreso
aliases: []
creado: 2026-04-18
---
## Definición

Los **códigos de estado HTTP** son enteros de tres dígitos que el servidor devuelve en la línea de estado de cada respuesta para indicar **el resultado** del procesamiento de una petición. Son el canal primario por el que el servidor comunica éxito, fallo o necesidad de acción adicional al cliente.

## Por qué existen

HTTP separa deliberadamente **el resultado** (código de estado) del **contenido** (cuerpo). Esto permite a intermediarios (proxies, caches, balanceadores) tomar decisiones sin inspeccionar el cuerpo: un `404` no se cachea, un `301` se sigue, un `5xx` puede reintentarse. Son información estructurada y estandarizada — eso es lo que los hace útiles más allá del debugging humano.

## Las cinco clases

La primera cifra determina la categoría:

|Rango|Clase|Significado general|
|---|---|---|
|**1xx**|Informacional|Recibido, continuando|
|**2xx**|Éxito|La petición se procesó correctamente|
|**3xx**|Redirección|Hace falta acción adicional|
|**4xx**|Error cliente|La petición es incorrecta|
|**5xx**|Error servidor|El servidor falló procesando|

Esta clasificación por decenas es lo suficientemente estable como para que un cliente pueda tomar decisiones genéricas sin conocer el código exacto: "cualquier 2xx es éxito", "cualquier 5xx puede reintentarse".

## Los códigos que usaremos en el 95% de los casos

No hace falta memorizar los ~70 códigos existentes. Estos son los que deberías reconocer sin pensar:

### Éxito (2xx)

- **200 OK** — petición exitosa, respuesta con cuerpo. El default de `GET` exitoso.
- **201 Created** — recurso creado. Respuesta típica de `POST` exitoso. Debe incluir header `Location` apuntando al recurso nuevo.
- **202 Accepted** — petición aceptada pero procesamiento aún no terminado (asincrónico). El cliente suele recibir una URL para consultar el estado.
- **204 No Content** — éxito pero sin cuerpo de respuesta. Típico de `DELETE` o `PUT` que no devuelve el recurso.

### Redirección (3xx)

- **301 Moved Permanently** — el recurso está en otra URL para siempre. Los clientes y caches deben actualizar referencias.
- **302 Found** / **307 Temporary Redirect** — redirección temporal. Diferencia clave: **307 conserva el método HTTP** (un POST sigue siendo POST). 302 históricamente no lo conservaba, aunque hoy lo respetan muchos clientes. Usa 307 si quieres garantías.
- **304 Not Modified** — respuesta a petición condicional (con `If-None-Match` o `If-Modified-Since`). El recurso no ha cambiado, usa tu copia cacheada. Crucial para [[Cacheabilidad HTTP]].
- **308 Permanent Redirect** — como 301 pero conserva el método HTTP (equivalente permanente de 307).

### Error cliente (4xx)

- **400 Bad Request** — la petición está mal formada (JSON inválido, campos faltantes, tipos incorrectos). **Úsalo con criterio**: no es "todo lo que falla por culpa del cliente", sino específicamente "no puedo ni parsear esto".
- **401 Unauthorized** — no hay credenciales o son inválidas. El nombre engaña: es "no autenticado", no "no autorizado". Ver [[Autenticación vs Autorización]].
- **403 Forbidden** — estás autenticado pero no tienes permiso. Este sí es "autorizado → no".
- **404 Not Found** — el recurso no existe. También se usa defensivamente para no revelar existencia de recursos privados (preferible a 403 en algunos casos).
- **405 Method Not Allowed** — el recurso existe pero no acepta ese verbo. Ej: `DELETE /users` cuando solo se permite en `/users/{id}`. La respuesta debe incluir header `Allow` listando los métodos válidos.
- **409 Conflict** — la petición choca con el estado actual. Ejemplos típicos: crear algo que ya existe, modificar algo que ha cambiado desde que lo leíste. Es la base del control de concurrencia optimista.
- **410 Gone** — como 404 pero explícitamente permanente. Señal de "esto existió, ya no, no vuelvas a buscarlo".
- **422 Unprocessable Entity** — la petición está bien formada sintácticamente pero tiene errores semánticos (email con formato inválido, fecha imposible). Muy popular en APIs REST modernas para separar "no puedo parsear" (400) de "no valida las reglas de negocio" (422).
- **429 Too Many Requests** — has superado un rate limit. La respuesta debería incluir `Retry-After` indicando cuándo reintentar.

### Error servidor (5xx)

- **500 Internal Server Error** — fallo genérico del servidor. El código "algo ha explotado y no sé qué decirte". Úsalo cuando realmente no tengas un código más específico.
- **502 Bad Gateway** — el servidor actuando como proxy recibió una respuesta inválida del servidor upstream. Síntoma típico: tu load balancer no puede contactar con la app.
- **503 Service Unavailable** — el servidor no puede atender ahora (sobrecarga, mantenimiento). Debería incluir `Retry-After`.
- **504 Gateway Timeout** — el proxy no obtuvo respuesta del upstream a tiempo. Distingue esto de 502: 502 = respuesta inválida; 504 = no hubo respuesta.

## Decisiones de diseño importantes

### 4xx vs 5xx: de quién es la culpa

Regla simple pero crítica: **4xx = culpa del cliente, 5xx = culpa del servidor**. Esto no es estético, tiene consecuencias operacionales:

- Los 5xx **activan alertas** y cuentan para SLOs de disponibilidad.
- Los 5xx **son reintentables** para clientes y proxies (asumiendo idempotencia).
- Los 4xx **no se reintentan**: si reintento con el mismo payload inválido voy a obtener el mismo 400.

Confundirlos contamina métricas y despierta a gente de madrugada sin motivo.

### 400 vs 422

El estándar original admite ambos para errores de validación. La convención moderna:

- **400** → problemas sintácticos ("esto no es JSON válido").
- **422** → problemas semánticos ("el email no tiene arroba", "la fecha es futura").

No todo el mundo lo respeta. Elige una convención en tu API y documéntala.

### 401 vs 403

La confusión más común:

- **401** → _no sé quién eres_. Falta auth o está rota.
- **403** → _sé quién eres, pero no puedes hacer esto_.

Si un usuario sin login intenta acceder a un recurso privado → 401. Si un usuario con login intenta borrar algo que no es suyo → 403.

### 404 vs 403 defensivo

Revelar que un recurso existe pero no puedes acceder (403) filtra información. En sistemas con requisitos de seguridad estrictos se devuelve 404 incluso cuando técnicamente es 403, para no confirmar la existencia del recurso.

### Nunca devuelvas 200 para errores

Anti-patrón clásico: APIs que devuelven `200 OK` siempre y ponen `{"success": false, "error": "..."}` en el cuerpo. Rompe:

- Caches (cachean un error como éxito).
- Métricas (tu dashboard dice "100% uptime" mientras todo falla).
- Reintentos automáticos (nadie reintenta un 200).
- El principio de mensajes autodescriptivos de [[REST]].

Los códigos de estado existen por algo. Úsalos.

## Trade-offs

- **Granularidad vs compatibilidad:** usar 422 es más expresivo que 400, pero algunos clientes antiguos solo entienden la clase (4xx) y tratan cualquier 4xx igual. Siempre puedes refinar en el cuerpo.
- **Ser específico sangra información:** devolver distintos 4xx según la causa puede ayudar a atacantes a enumerar recursos o validar credenciales. En endpoints sensibles (login), usar códigos homogéneos es defensivo.
- **No todos los intermediarios entienden códigos nuevos.** Usa los canónicos del RFC 9110 salvo caso de fuerza mayor.

## Errores típicos

- **Devolver 500 cuando la culpa es del cliente.** "Me mandó un ID que no existe, ¿por qué falla?" → eso es 404, no 500.
- **200 con `success: false`.** Ya comentado. No lo hagas.
- **301 vs 302 a la ligera.** 301 es cacheado agresivamente: si te equivocas y cambias de opinión, tus clientes seguirán yendo a la URL vieja durante meses.
- **No incluir headers complementarios.** `201 Created` sin `Location`, `405` sin `Allow`, `429`/`503` sin `Retry-After`. El código sin el header auxiliar pierde la mitad de su utilidad.
- **Sobre-específico con códigos exóticos.** Usar 418 (I'm a teapot) o 451 (Unavailable for Legal Reasons) cuando no aplican literalmente. Graciosos no, consistentes sí.

## Relacionado

- [[HTTP verbs]]
- [[REST]]
- [[Cacheabilidad HTTP]]
- [[Idempotencia]]
- [[Rate Limiting]]
- [[Autenticación vs Autorización]]
- [[Control de concurrencia optimista]]
- Véase también [[RFC 9110]], [[Observabilidad]], [[SLI SLO SLA]]

## Fuentes

- RFC 9110 §15 — _HTTP Semantics: Status Codes_ (fuente canónica actualizada).
- MDN Web Docs — _HTTP response status codes_.
- IANA HTTP Status Code Registry — lista oficial completa.