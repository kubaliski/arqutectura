---
tags:
  - tipo/concepto
  - estado/stub
  - nivel/avanzado
  - dominio/protocolos
  - domino/api-design
aliases: []
creado: 2026-04-18
---

## Definición

**HATEOAS** (_Hypermedia As The Engine Of Application State_) es una de las restricciones de [[REST]] que establece que las respuestas de una API deben incluir **enlaces** que indiquen al cliente qué acciones puede realizar a continuación, permitiéndole navegar la aplicación **sin conocer de antemano la estructura de URLs del servidor**.

Es la restricción que Roy Fielding considera **definitoria** de REST — sin ella, lo que tienes es _nivel 2 de Richardson_, no REST verdadero. La industria mayoritariamente la ha ignorado, y ese desacoplamiento entre teoría y práctica es una de las tensiones fundamentales del diseño de APIs modernas.

## Por qué existe

La web HTML funciona así desde siempre y ha escalado sin coordinación entre servidores y clientes durante décadas. Piénsalo:

- Abres una página web.
- No sabes qué URLs internas tiene el sitio.
- La página te muestra enlaces (`<a href>`) y formularios (`<form action>`).
- Pulsas un enlace, el navegador te lleva sin que nadie programara nada específico.
- El servidor puede **reorganizar sus URLs** mañana y los navegadores seguirán funcionando, porque no las tenían hardcodeadas.

HATEOAS propone que las APIs funcionen igual: el cliente descubre qué puede hacer **leyendo la respuesta**, no consultando documentación externa. El servidor es la única fuente de verdad sobre sus propias URLs y sus propias acciones disponibles.

## El problema que resuelve

En una API **sin HATEOAS** (la típica hoy), el cliente:

1. Lee la documentación de la API.
2. Hardcodea las URLs: `GET /orders/{id}`, `POST /orders/{id}/cancel`.
3. Hardcodea también la **lógica de qué es posible**: "si `status === 'pending'` puedo cancelar".
4. Si el servidor cambia URL o renombra `pending` a `draft`, el cliente se rompe.
5. Si se añade una nueva acción (`expedite`), el cliente no se entera hasta que se actualice.

En una API **con HATEOAS**, el cliente:

1. Recibe una respuesta que incluye **qué acciones son posibles ahora** para este recurso.
2. Sigue los enlaces que el servidor le ofrece.
3. No conoce las URLs de antemano ni decide qué es posible — lo decide el servidor.
4. Si el servidor cambia URLs o reglas, el cliente sigue funcionando.

## Ejemplo mínimo

**Sin HATEOAS** — el cliente debe saber todo de antemano:

```json
GET /orders/42
→ 200 OK
{
  "id": 42,
  "status": "pending",
  "total": 99.99
}
```

El cliente asume: "si status es 'pending' puedo llamar a `POST /orders/42/cancel`". Lo sabe por documentación.

**Con HATEOAS** — la respuesta le dice qué puede hacer:

```json
GET /orders/42
→ 200 OK
{
  "id": 42,
  "status": "pending",
  "total": 99.99,
  "_links": {
    "self":   { "href": "/orders/42" },
    "cancel": { "href": "/orders/42/cancel", "method": "POST" },
    "pay":    { "href": "/orders/42/pay",    "method": "POST" }
  }
}
```

Si más tarde el pedido pasa a `paid`, el servidor simplemente deja de incluir `cancel` y `pay`, y añade `refund`. El cliente **no cambia**. Solo sigue los enlaces que ve.

## Formatos canónicos

HATEOAS es un concepto; para implementarlo hacen falta convenciones concretas. Los más usados:

### HAL (_Hypertext Application Language_)

```json
{
  "id": 42,
  "_links": {
    "self":   { "href": "/orders/42" },
    "cancel": { "href": "/orders/42/cancel" }
  },
  "_embedded": {
    "items": [...]
  }
}
```

Sencillo, pragmático, media type `application/hal+json`. Probablemente el más común cuando se aplica HATEOAS en la industria.

### JSON:API

Estándar más rico, con `links`, `relationships`, `meta`. Más verboso pero más completo.

```json
{
  "data": {
    "type": "order",
    "id": "42",
    "attributes": { ... },
    "links": { "self": "/orders/42" },
    "relationships": { ... }
  }
}
```

### Siren

Añade el concepto de **actions** distintas de **links**: los links son navegación (`GET`), las actions son operaciones (`POST`, `PUT`, `DELETE`) con su método y parámetros esperados.

### Collection+JSON

Orientado a colecciones con queries.

La existencia de **cuatro estándares competidores** es, paradójicamente, uno de los argumentos contra HATEOAS — no hay un ganador claro que adoptar sin pensarlo.

## Los niveles de sofisticación

HATEOAS admite grados:

- **Nivel mínimo:** `self` link y algún `next` para paginación. Casi todas las APIs "REST" de la industria llegan a esto.
- **Nivel medio:** links contextuales según estado del recurso (`cancel` si aplica, `refund` si aplica).
- **Nivel máximo:** acciones completas con método, headers esperados, schema del body, reglas de validación. El cliente puede construir la petición sin conocer la API previamente.

El nivel máximo es al que apunta Fielding, pero casi nadie lo implementa porque el coste es enorme y los clientes reales no lo aprovechan.

## Propiedades clave

- **Descubribilidad:** el cliente descubre capacidades sin documentación externa.
- **Evolución:** el servidor puede renombrar URLs, añadir acciones, reorganizar endpoints **sin versionar la API**, siempre que los clientes sigan enlaces y no los hardcodeen.
- **Estado de aplicación en el recurso:** qué acciones son válidas depende del estado actual del recurso, y el servidor codifica eso en la respuesta — no en la lógica del cliente.
- **Desacoplamiento temporal:** cliente y servidor no necesitan versionarse en lockstep.

## Cuándo aplicarlo / cuándo no

**Aplica cuando:**

- Tu API es **pública y longeva**, con clientes que no controlas y que podrían no actualizarse.
- El dominio tiene **transiciones de estado complejas** (máquinas de estado tipo pedido, ticket, workflow de aprobación).
- Hay **real posibilidad de que aparezcan nuevas acciones** futuro sin que puedas coordinar actualizaciones.
- Tu cliente está diseñado para **navegar** (crawlers, agentes autónomos, navegadores genéricos).

**Evita cuando:**

- Tu API es **interna** con clientes que controlas — el coste no compensa.
- Los clientes son **apps móviles compiladas** que hardcodean URLs en cualquier caso — no aprovechan los links.
- La experiencia del desarrollador (DX) es más importante que la pureza arquitectónica — HAL y similares añaden ruido al payload.
- No vas a invertir en hacerlo bien del todo — un HATEOAS a medias aporta los costes sin los beneficios.

## Trade-offs

- **Payload más pesado.** Cada respuesta incluye estructura de links. En APIs de alta frecuencia se nota.
- **Los clientes reales no lo aprovechan.** Aunque el servidor implemente HATEOAS, el 95% de clientes hardcodea URLs porque es más simple. Inviertes en una capacidad que nadie usa.
- **Complejidad del servidor.** Generar enlaces contextuales según estado, permisos, configuración — no es trivial. Suele acabar en repetición o en un framework ad-hoc.
- **Tooling inmaduro.** Generación de SDKs, OpenAPI, clientes auto-generados — la mayoría asume APIs nivel 2, no HATEOAS puro.
- **Desacoplamiento real cuestionable.** En la práctica los clientes acaban conociendo la estructura de links (qué rel name buscar, qué método usar) — el acoplamiento se mueve pero no desaparece.

## El debate Fielding vs industria

Este es el aspecto cultural más importante de HATEOAS y conviene tenerlo claro:

- **Postura de Fielding:** sin HATEOAS no es REST. En 2008 publicó un post célebre (_"REST APIs must be hypertext-driven"_) criticando explícitamente a todos los que llamaban REST a APIs nivel 2. La posición académica es inequívoca.
- **Postura de la industria:** el modelo de Richardson nivel 2 (verbos HTTP + recursos + códigos de estado) es suficiente para llamarlo "REST" en términos prácticos. HATEOAS es purismo académico cuyo ROI no está demostrado.

Ambas posturas son defendibles en sus marcos. El problema es cuando se mezclan: discutir si tal API "es REST" sin especificar qué definición de REST se usa lleva a debates estériles.

**Postura pragmática común:** aplicar HATEOAS parcialmente cuando aporta (links `self`, `next`, `prev`, navegación de colecciones), y no forzarlo donde no aporta (acciones complejas con schemas completos).

## Errores típicos

- **Links sin rel names claros.** `"links": ["/orders/42", "/orders/42/cancel"]` — sin nombre, el cliente tiene que adivinar cuál es cuál. Usar siempre objetos con rel.
- **Inventar un formato propio de links.** Ya existen HAL, JSON:API, Siren. Si no vas a usar uno, al menos toma su convención.
- **HATEOAS sin reglas de estado.** Incluir siempre los mismos links ignorando el estado del recurso anula el valor del patrón. Si `cancel` siempre aparece aunque el pedido esté cancelado, el cliente tiene que seguir implementando la lógica de si "se puede cancelar".
- **Mezclar `links` con datos.** `{"id": 42, "self_link": "/orders/42"}` es feo y difícil de parsear genéricamente. Separa los links en una estructura dedicada (`_links`, `links`).
- **Versionar la API "porque se cambió una URL"** — si estás en HATEOAS puro, cambiar URLs no debería requerir versionado. Si lo requiere, tu HATEOAS es más decorativo que funcional.

## Relacionado

- [[REST]]
- [[Response Envelope]]
- [[HTTP headers]]
- [[HTTP verbs]]
- Contrasta con `[[Cliente con URLs hardcodeadas]]` — _pendiente_.
- Véase también `[[Richardson Maturity Model]]` — _pendiente_, `[[HAL - Hypertext Application Language]]` — _pendiente_, `[[JSON API specification]]` — _pendiente_, `[[Versionado de APIs]]` — _pendiente_.

## Fuentes

- Fielding, Roy T. (2000). _Architectural Styles and the Design of Network-based Software Architectures_. Capítulo 5, sección 5.1.5.
- Fielding, Roy T. (2008). _REST APIs must be hypertext-driven_ (post de blog).
- Richardson, Leonard (2008). _Justice Will Take Us Millions Of Intricate Moves_ — modelo de madurez.
- HAL specification — _stateless.group/hal_specification.html_.
- JSON:API specification — _jsonapi.org_.
- Siren specification — _github.com/kevinswiber/siren_.