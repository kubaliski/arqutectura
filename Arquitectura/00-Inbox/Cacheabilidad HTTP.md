---
tags:
  - tipo/concepto
  - nivel/basico
  - dominio/protocolos
  - estado/en-progreso
aliases: []
creado: 2026-04-18
---
## Descripción 

**Cacheabilidad HTTP** es el conjunto de mecanismos del protocolo que permiten a clientes e intermediarios (navegadores, proxies, CDNs) **almacenar y reutilizar respuestas** en lugar de pedirlas de nuevo al servidor, bajo reglas explícitas declaradas por headers HTTP.

Es una de las razones fundamentales por las que la web escala: la mayor parte del tráfico nunca llega al origen.

## Por qué existe

Sin caché, cada vista de una página dispararía peticiones a los servidores origen por cada recurso (HTML, CSS, imágenes, APIs). La web no aguantaría. La cacheabilidad traslada esta carga a:

- **Caches privadas** del cliente (navegador).
- **Caches compartidas** en intermediarios (proxies corporativos, CDNs).

HTTP define **un contrato claro** sobre qué se puede cachear, durante cuánto tiempo, y cómo revalidar. No es una optimización opcional — es parte del estilo arquitectónico de [[REST]] (restricción "cacheable").

## Los dos modelos: freshness y validation

Toda la cacheabilidad HTTP gira alrededor de dos mecanismos complementarios:

### 1. Freshness (frescura)

El servidor declara **cuánto tiempo** la respuesta es válida. Durante ese periodo la caché la sirve sin consultar al origen. Cero latencia, cero tráfico.

Controlado por `Cache-Control: max-age=N` o el header legacy `Expires`.

### 2. Validation (revalidación)

Cuando la respuesta **expira** (o cuando se pide explícitamente validar), la caché consulta al origen preguntando "¿ha cambiado?". Si no ha cambiado, el servidor responde `304 Not Modified` sin cuerpo. La caché actualiza su copia y la sirve.

Controlado por `ETag` (identificador de versión) o `Last-Modified` (fecha).

La caché **no tiene que elegir uno**: la estrategia óptima combina ambos — frescura para la ventana "rápida", validación para después.

## Los headers que importan

### `Cache-Control` (el header central)

Contrato moderno y principal. Puede llevar múltiples directivas separadas por comas:

**Para el servidor:**

- `public` — cacheable por cualquier intermediario (compartido).
- `private` — solo caches privadas (el navegador del usuario). Típico de respuestas personalizadas.
- `no-cache` — **nombre engañoso**: sí se cachea, pero **obliga a revalidar** siempre antes de servir. Equivale a `max-age=0, must-revalidate`.
- `no-store` — **no se cachea**, ni siquiera en disco del cliente. Este sí es "no caches". Típico de datos sensibles.
- `max-age=N` — frescura en segundos.
- `s-maxage=N` — frescura solo para caches compartidas (sobreescribe `max-age`). Útil para CDNs con TTL distinto al del navegador.
- `must-revalidate` — cuando expire, obligatorio revalidar. Sin esto, una caché podría servir copias expiradas en modo "stale" si el origen es inalcanzable.
- `immutable` — promete que el contenido **nunca cambiará**. El cliente puede saltarse revalidaciones incluso si el usuario pulsa F5. Típico de assets con hash en el nombre (`app.a3f9b2.js`).
- `stale-while-revalidate=N` — sirve la copia obsoleta mientras revalidas en segundo plano. UX excelente.
- `stale-if-error=N` — si el origen falla, sirve copia obsoleta durante N segundos.

**Para el cliente (en peticiones):**

- `no-cache` — pide revalidación al origen (equivale a recarga con Shift+F5 en muchos navegadores).
- `no-store` — pide no cachear la respuesta.
- `max-age=0` — equivalente práctico a no-cache.

### `ETag`

Identificador opaco de versión del recurso — típicamente un hash del contenido o un ID de revisión en DB.

```
→ GET /users/42
← 200 OK
  ETag: "v3-a8f9c2"
  { ... }

[tiempo después]

→ GET /users/42
  If-None-Match: "v3-a8f9c2"

← 304 Not Modified   (sin cuerpo)
```

Dos tipos:

- **Strong ETag** (`"abc"`) — byte-por-byte idéntico.
- **Weak ETag** (`W/"abc"`) — equivalente semánticamente, no necesariamente idéntico.

### `Last-Modified` / `If-Modified-Since`

Versión basada en fecha. Menos preciso que ETag (granularidad de 1s, problemas si cambian dos veces en un segundo) y sujeto a problemas de reloj entre servidores. **Si puedes usar ETag, úsalo.**

### `Vary`

Header crítico y a menudo olvidado. Le dice a la caché qué **dimensiones adicionales** afectan la respuesta además de la URL.

```
Vary: Accept-Language, Authorization
```

Sin `Vary: Authorization`, una caché compartida podría servir datos privados del usuario A al usuario B si ambos piden la misma URL. Problema de seguridad grave.

Con `Vary: Accept-Language`, la caché mantiene variantes separadas para `es`, `en`, `fr` de la misma URL.

## Qué se cachea por defecto

Depende del código HTTP y del verbo:

- **GET y HEAD** — cacheable por defecto si la respuesta es `200`, `203`, `204`, `206`, `300`, `301`, `308`, `404`, `405`, `410`, `414`, `501`. Sí, los errores también: un `404` se puede cachear para no bombardear el origen.
- **POST, PUT, DELETE, PATCH** — no cacheable (salvo que el servidor lo indique explícitamente con `Cache-Control`).

En la práctica, si no envías ningún header, un proxy **puede** cachear tu respuesta basándose en heurísticas. Para eliminar ambigüedad: **siempre envía `Cache-Control` explícito**. "Explicit is better than implicit."

## Caches privadas vs compartidas

Distinción esencial, sobre todo para seguridad:

- **Caches privadas** (navegador) — sirven a **un** usuario.
- **Caches compartidas** (proxies corporativos, CDNs) — sirven a **muchos**.

Datos personalizados jamás deben llegar a una caché compartida. La regla mínima:

- Respuestas personalizadas → `Cache-Control: private`.
- Respuestas con datos sensibles → `Cache-Control: no-store`.
- Si pueden variar por usuario pero son cacheables por usuario → `Cache-Control: private, max-age=N`.

Olvidarse de `private` en una API que devuelve `/me` puede acabar con el nombre de usuario A visible para el usuario B desde el proxy corporativo. Es un clásico error histórico.

## Estrategias típicas

### Assets inmutables con hash (el patrón ideal)

Archivos estáticos con nombre versionado: `app.a3f9b2.js`, `styles.7c8d1e.css`. Al cambiar el contenido cambia el nombre.

```
Cache-Control: public, max-age=31536000, immutable
```

Un año de caché, sin revalidación. Cuando cambias el código cambia el hash, cambia la URL, y los clientes piden el nuevo archivo.

### HTML con revalidación rápida

El HTML referencia los assets con hash. No se debe cachear mucho tiempo, o los usuarios verían hashes viejos.

```
Cache-Control: public, max-age=0, must-revalidate
ETag: "deploy-42"
```

Revalida en cada navegación (coste bajo: `304` sin cuerpo) pero se sirve rápido si no hay cambios.

### API de datos cambiantes con stale-while-revalidate

```
Cache-Control: public, max-age=60, stale-while-revalidate=300
```

Caché fresca 60 segundos. Después, durante 5 minutos, sirve la copia vieja **inmediatamente** mientras refresca en segundo plano. El usuario ve latencia baja casi siempre; en el peor caso ve datos unos minutos desfasados.

### Datos privados

```
Cache-Control: private, max-age=60
Vary: Authorization
```

Cada usuario tiene su propia caché local. Los CDNs no cachean esto.

### No cachear (sensible)

```
Cache-Control: no-store
```

Pagos, info médica, cualquier cosa que no debe quedar en disco.

## Trade-offs

- **Frescura vs exactitud.** Más caché = menos carga, más riesgo de servir datos obsoletos. El TTL es una política de negocio, no solo técnica.
- **Revalidación vs latencia.** `no-cache` da siempre lo último pero añade un round-trip. `max-age` es rápido pero puede dar desfase.
- **Caché compartida vs privacidad.** Cuanto más cacheas en CDN, más escalas; pero un bug de `Vary` o un `public` mal puesto filtra datos entre usuarios.
- **Invalidación es el problema difícil.** "Hay dos problemas difíciles en informática: naming, y cache invalidation" (Phil Karlton). Purging de CDN, versionado de URLs, _cache busting_ — todo nace de la imposibilidad práctica de invalidar caches distribuidas a tiempo.

## Errores típicos

- **Confundir `no-cache` con `no-store`.** `no-cache` sí cachea, solo obliga a revalidar. Si quieres "no cachees nada", es `no-store`.
- **Olvidar `Vary: Authorization` en respuestas personalizadas.** Filtración entre usuarios.
- **Cachear `POST`** sin entenderlo. Técnicamente posible con `Cache-Control` explícito, operacionalmente suele romper cosas.
- **Usar `Last-Modified` con relojes desincronizados** entre servidores de un cluster — respuestas con fechas inconsistentes confunden a la caché.
- **Depender de invalidación manual en CDN.** Funciona para incidentes, no para el día a día. Para el día a día: hashes en la URL.
- **Cachear errores transitorios** (`503`) con TTL largo. Amplificas el problema: mientras el origen se recupera, tu CDN sigue sirviendo el error.

## Cuándo importa más

- **APIs públicas con alto tráfico** — la diferencia entre `Cache-Control` bien y mal es factor 10-100 en coste de infra.
- **Assets estáticos de frontend** — el patrón immutable + hash es estándar de industria.
- **APIs `GET` con datos mayormente estables** — catálogos, configuración, datos de referencia.
- **SPA con _stale-while-revalidate_** — UX percibida mejora enormemente.

## Relacionado

- [[HTTP verbs]]
- [[HTTP status codes]]
- [[GET]]
- [[HEAD]]
- [[REST]]
- [[ETag]]
- Contrasta con `[[Invalidación de caché]]` — _pendiente_.
- Véase también `[[CDN]]` — _pendiente_, `[[Service Worker Cache]]` — _pendiente_.

## Fuentes

- RFC 9111 — _HTTP Caching_ (el documento canónico moderno, separado de RFC 9110).
- MDN Web Docs — _HTTP caching_.
- Mark Nottingham — _Caching Tutorial_ (referencia clásica en la web).
- Fastly / Cloudflare docs — guías prácticas sobre `stale-while-revalidate` y patrones de CDN.