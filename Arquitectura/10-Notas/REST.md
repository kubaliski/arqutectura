---
tags:
  - tipo/concepto
  - nivel/basico
  - domino/api-design
  - estado/consolidada
aliases: []
creado: 2026-04-18
---
## Definición

**REST** (_Representational State Transfer_) es un **estilo arquitectónico** para sistemas distribuidos, definido por Roy Fielding en su tesis doctoral del 2000. Propone un conjunto de restricciones que, si se respetan, producen sistemas escalables, evolucionables y desacoplados — los mismos principios que hicieron escalar la web.

REST **no es un protocolo, no es un estándar, no es HTTP**. Es una forma de diseñar interfaces. Se suele implementar **sobre** HTTP, pero eso es una decisión, no una definición.

## Por qué existe

A finales de los 90 las aplicaciones distribuidas se construían con RPC (CORBA, SOAP, DCOM): invocar funciones remotas como si fueran locales. Esto funciona mal a escala web: fuerte acoplamiento cliente-servidor, difícil de cachear, difícil de evolucionar, depende de estado de sesión.

Fielding observó **por qué la web sí escalaba** (millones de clientes, servidores independientes, evolución sin coordinación) y destiló sus principios en un estilo arquitectónico. REST es la formalización de "haz las cosas como las hace la web".

## Las seis restricciones

Para que un sistema sea `RESTful` debe cumplir **todas** estas restricciones. Saltarse una y seguir llamándolo REST es lo que provoca la mitad de los malentendidos del sector.

### 1. Cliente-servidor

Separación clara de responsabilidades: el cliente se ocupa de la UI/experiencia, el servidor de los datos y la lógica. Pueden evolucionar independientemente.

### 2. Stateless (sin estado)

Cada petición contiene **toda la información necesaria** para ser procesada. El servidor no guarda contexto de sesión entre peticiones. Si el cliente necesita identidad, la manda en cada petición (token, cookie con toda la info, etc.).

Beneficio: escalabilidad horizontal trivial — cualquier servidor puede atender cualquier petición. Coste: payloads más grandes (autenticación repetida en cada llamada).

### 3. Cacheable

Las respuestas deben declarar explícitamente si son cacheables. Esto permite a intermediarios (CDNs, proxies, navegadores) reutilizar respuestas y reducir carga. Ver [[Cacheabilidad HTTP]].

### 4. Sistema en capas (_layered system_)

El cliente no sabe si habla con el servidor final o con un intermediario (load balancer, proxy, gateway). Cada capa solo conoce la inmediata. Permite insertar caches, seguridad, balanceo sin que cliente ni servidor se enteren.

### 5. Interfaz uniforme

La restricción **central** y la más malinterpretada. Tiene cuatro sub-restricciones:

- **Identificación de recursos:** cada recurso tiene una URI estable.
- **Manipulación vía representaciones:** el cliente no modifica el recurso directamente, sino una representación (JSON, XML...) que manda al servidor.
- **Mensajes autodescriptivos:** cada mensaje lleva los metadatos necesarios para ser entendido (`Content-Type`, `Cache-Control`, etc.).
- **HATEOAS** (_Hypermedia as the Engine of Application State_): la respuesta incluye enlaces que le dicen al cliente qué puede hacer a continuación. Es lo que hace la web con los enlaces `<a href>`.

### 6. Código bajo demanda (opcional)

El servidor puede enviar código ejecutable al cliente (JavaScript en una página web). Es la única restricción opcional.

## El Modelo de Madurez de Richardson

Un mapa muy útil para entender **cuánto REST es tu API**. Leonard Richardson propuso cuatro niveles:

- **Nivel 0 — El pantano del POX.** Un único endpoint, todo por POST, el cuerpo dice qué hacer. Es RPC disfrazado. (SOAP es nivel 0.)
- **Nivel 1 — Recursos.** URLs separadas por recurso: `/users`, `/orders`. Pero todavía un solo verbo (normalmente POST).
- **Nivel 2 — Verbos HTTP.** Usas `[[GET]]`, `[[POST]]`, `[[PUT]]`, `[[DELETE]]` con su semántica correcta. **Aquí está el 90% de las APIs "REST" del mundo real.**
- **Nivel 3 — HATEOAS.** Las respuestas incluyen enlaces que el cliente sigue para descubrir acciones. Cumple la restricción de hypermedia completa.

Fielding ha dicho explícitamente que **sin HATEOAS no es REST**. La industria, mayoritariamente, decidió ignorarle. Lo que se llama "API REST" hoy suele ser nivel 2.

## REST ≠ HTTP ≠ CRUD ≠ JSON

Tres confusiones habituales que conviene tener claras:

- **REST no es HTTP.** HTTP es el protocolo más usado para implementar REST, pero REST es agnóstico al transporte.
- **REST no es CRUD.** CRUD (Create/Read/Update/Delete) es un patrón de acceso a datos. REST puede exponer acciones no-CRUD (`POST /orders/42/cancel`) y sigue siendo REST.
- **REST no implica JSON.** REST es agnóstico al formato de representación. XML, Protobuf, YAML, lo que sea. La mayoría eligió JSON por pragmatismo.

## Anti-patrones típicos

- **REST-RPC híbrido.** URLs tipo `POST /getUserById`. Es RPC con estética REST. Si usas verbos en la URL en vez de los verbos HTTP, no es REST.
- **Ignorar los códigos de estado.** Devolver siempre `200 OK` con un campo `{"status": "error"}` en el cuerpo. Rompe la interfaz uniforme y la cacheabilidad.
- **Stateful con tokens de sesión opacos.** Si el servidor guarda sesión server-side y el token solo es un identificador, no eres stateless.
- **Ignorar hypermedia y quejarse del acoplamiento.** Si el cliente hardcodea URLs y luego os quejáis de que cambiar el esquema rompe clientes, bienvenido al nivel 2.

## Cuándo usarlo / cuándo no

**Usa REST cuando:**

- Expones recursos con operaciones CRUD-like.
- Tienes muchos clientes heterogéneos (web, móvil, terceros) y necesitas un contrato estable.
- Quieres aprovechar la infraestructura HTTP (caches, CDNs, proxies).
- Evolución del servidor debe ser independiente de los clientes.

**Evita REST cuando:**

- Necesitas baja latencia y payloads compactos entre servicios internos → [[gRPC]] es mejor.
- El cliente necesita **exactamente** los datos que pide, ni más ni menos (problema del _over/under-fetching_) → [[GraphQL]].
- La comunicación es inherentemente stream o bidireccional → [[WebSockets]], [[Server-Sent Events]].
- El dominio es conversacional/event-driven, no recursocéntrico → mensajería asíncrona.

## Trade-offs

- **Simplicidad conceptual** a costa de **verbosidad en dominios complejos**. Mapear todo a recursos funciona bien para entidades; se vuelve forzado para operaciones de negocio complejas.
- **Stateless** da escalabilidad gratis pero obliga a repetir autenticación/contexto en cada petición.
- **HATEOAS** desacopla al máximo pero casi nadie lo implementa porque **los clientes reales hardcodean URLs de todos modos** — el coste de implementarlo no da retorno si los consumidores no lo aprovechan.
- **Sobre HTTP** hereda los límites de HTTP: un `GET` no debería tener cuerpo, las URLs tienen límite práctico de longitud, etc.

## El debate "Fielding vs la industria"

Conviene saberlo para no caer en discusiones circulares:

- **REST estricto (Fielding):** sin HATEOAS no es REST. La mayoría de APIs "REST" del mercado no son REST.
- **REST pragmático (industria):** nivel 2 del modelo de Richardson + JSON + convenciones de URLs = REST para todos los efectos prácticos.

Cuando alguien dice "API REST" en 2026 casi siempre se refiere a lo segundo. No es mentira, es convención. Sé consciente de la diferencia para no confundirte leyendo papers de Fielding vs documentación de una startup.

## Relacionado

- [[HTTP verbs]]
- [[HTTP status codes]]
- [[Cacheabilidad HTTP]]
- [[Idempotencia]]
- [[HATEOAS]]
- [[API design]]
- Contrasta con [[RPC]], [[gRPC]], [[GraphQL]], [[SOAP]]
- Véase también [[Stateless]], [[Richardson Maturity Model]], [[Roy Fielding Dissertation]]

## Fuentes

- Fielding, Roy T. (2000). _Architectural Styles and the Design of Network-based Software Architectures_. UC Irvine, PhD dissertation — capítulo 5.
- Richardson, Leonard & Ruby, Sam. _RESTful Web Services_.
- Martin Fowler, _Richardson Maturity Model_ (artículo web).
- Fielding, _REST APIs must be hypertext-driven_ (post de blog, 2008).
