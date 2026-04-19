---
tags:
  - tipo/concepto
  - nivel/intermedio
  - estado/en-progreso
  - dominio/protocolos
aliases: []
creado: 2026-04-19
---
## Definición

Un **ETag** (_Entity Tag_) es un **identificador opaco de versión** que el servidor asigna a una representación concreta de un recurso. Cambia cuando el recurso cambia. Se transporta en el header `ETag` de la respuesta y permite al cliente hacer dos cosas fundamentales:

1. **Revalidar caché** eficientemente (cache validation con `If-None-Match`).
2. **Detectar conflictos de concurrencia** al modificar (control optimista con `If-Match`).

Es uno de los mecanismos más infrautilizados de HTTP. Dominarlo separa una API competente de una profesional.

## Por qué existe

HTTP necesita responder a dos preguntas recurrentes sin transferir el cuerpo completo del recurso:

- **"¿Ha cambiado desde la última vez?"** — si no, sirve la copia cacheada, devuelve `304 Not Modified`.
- **"¿Sigue en la misma versión en la que yo la leí?"** — si no, el cliente está intentando pisar un cambio ajeno, devuelve `412 Precondition Failed`.

Ambas preguntas necesitan un **identificador estable de versión**. `Last-Modified` con fecha lo intentó primero pero tiene limitaciones (granularidad de 1s, relojes desincronizados en clusters). ETag lo hace mejor: un identificador arbitrario bajo control del servidor.

## Estructura

El valor es una cadena opaca entre comillas. El cliente **no debe interpretarla**, solo compararla. Ejemplos válidos:

```
ETag: "33a64df551425fcc55e4d42a148795d9f25f89d4"    ← hash SHA
ETag: "v7-abc123"                                    ← versión semántica
ETag: "1710000000-42"                                ← timestamp+id
ETag: "7"                                            ← contador simple
```

El servidor decide el formato. El cliente solo verifica igualdad o desigualdad.

## Weak vs strong ETags

Hay dos variantes, diferenciadas por el prefijo `W/`:

```
ETag: "abc123"      ← strong
ETag: W/"abc123"    ← weak
```

### Strong ETag

Garantiza **equivalencia byte-a-byte**. Si dos respuestas tienen el mismo strong ETag, son idénticas hasta el último byte. Puede usarse para _range requests_ (`Range: bytes=100-200`) porque el cliente puede confiar en que los bytes del rango corresponden a la misma versión exacta.

### Weak ETag

Garantiza **equivalencia semántica**. Las respuestas pueden diferir en bytes pero representan la misma información. Útil cuando:

- El cuerpo se comprime con distintos algoritmos según cliente.
- Hay metadatos que cambian sin afectar al contenido (`requestId`, timestamps en meta).
- Se sirve la misma info en formatos ligeramente distintos.

**Regla práctica:**

- Si generas el ETag a partir de un hash del cuerpo exacto → strong.
- Si lo generas a partir de un número de versión de la entidad en DB → weak (porque el cuerpo serializado podría variar en bytes por razones no-semánticas).

La mayoría de implementaciones usan weak por defecto. Es seguro y suficiente para los dos casos de uso principales.

## Caso de uso 1 — Cache validation

Flujo:

```http
→ GET /users/42
← 200 OK
  ETag: "v7-abc"
  { "id": 42, "name": "Ange", ... }

[cliente guarda la respuesta con su ETag]

[tiempo después, la caché expira o se fuerza revalidación]

→ GET /users/42
  If-None-Match: "v7-abc"

← 304 Not Modified        ← si no ha cambiado, sin cuerpo
  [respuesta sin body, usa la cache local]

  -- o bien --

← 200 OK                   ← si sí ha cambiado
  ETag: "v8-def"
  { "id": 42, "name": "Angela", ... }
```

**Beneficio:** el `304` es minúsculo (sin cuerpo), así que revalidar es casi gratis. Mantienes datos frescos sin tráfico innecesario. Es la base del funcionamiento eficiente de caches de navegador y CDN.

Combinar con `Cache-Control` es ortogonal y recomendable:

```
Cache-Control: private, max-age=60, must-revalidate
ETag: "v7-abc"
```

60s de frescura gratis. Después, revalidar con ETag. Patrón estándar de APIs modernas.

## Caso de uso 2 — Control de concurrencia optimista

El segundo uso es menos conocido pero crítico en dominios con escrituras concurrentes. Evita el problema del **lost update**:

1. Usuario A lee `/users/42` → versión "v7".
2. Usuario B lee `/users/42` → versión "v7".
3. Usuario A envía `PUT /users/42` con cambios → versión pasa a "v8".
4. Usuario B envía `PUT /users/42` con SUS cambios → **pisa los cambios de A sin enterarse**.

Flujo corregido con `If-Match`:

```http
→ GET /users/42
← 200 OK
  ETag: "v7-abc"
  { "name": "Ange", "email": "x@y.com" }

[usuario edita localmente]

→ PUT /users/42
  If-Match: "v7-abc"
  { "name": "Ange", "email": "nuevo@y.com" }

← 200 OK                           ← éxito, el recurso estaba en v7
  ETag: "v8-def"

  -- o bien --

← 412 Precondition Failed          ← alguien cambió entretanto
  [el cliente debe leer v8, resolver y reintentar]
```

La frase mágica **"optimista"** viene de aquí: el cliente **asume** que no habrá conflicto y solo se entera si lo hay. No bloquea nada preventivamente (eso sería pesimista). Si hay conflicto, paga el coste; si no, avanzó sin fricción.

### Compararlo con concurrencia pesimista

- **Optimista (ETag + If-Match):** nadie bloquea, el conflicto se detecta al escribir. Barato cuando hay poca contención.
- **Pesimista (locks):** bloquear el recurso al leer. Otros esperan. Costoso, no escala bien.

Los dominios web/REST típicos favorecen optimista porque:

- Las colisiones reales son poco frecuentes.
- Las conexiones HTTP son transitorias — mantener locks entre peticiones es complejo y frágil.

## Precondiciones: `If-Match` vs `If-None-Match`

Dos headers de precondición que usan ETags:

|Header|Significado|Fallo devuelve|
|---|---|---|
|`If-Match`|"Solo procesa si el ETag actual coincide con X"|`412 Precondition Failed`|
|`If-None-Match`|"Solo procesa si el ETag actual NO coincide con X"|`304 Not Modified` (en GET) o `412` (en PUT)|

Casos típicos:

- **`If-None-Match: "abc"` en GET** → revalidación de caché.
- **`If-None-Match: "*"` en PUT** → creación condicional: crea solo si NO existe. Previene sobrescribir accidentalmente.
- **`If-Match: "abc"` en PUT/PATCH/DELETE** → control optimista: modifica solo si sigue en esa versión.
- **`If-Match: "*"` en PUT/PATCH** → modifica solo si el recurso existe (cualquier versión).

## Generación del ETag en el servidor

Tres estrategias habituales, ordenadas por coste y precisión:

### Hash del cuerpo serializado

```
etag = '"' + sha256(responseBody) + '"'
```

Preciso, simple. Coste: hay que serializar y hashear en cada lectura. Para recursos pequeños es trivial, para grandes puede notarse.

### Versión almacenada en la entidad

Añadir un campo `version` entero a la entidad:

```sql
CREATE TABLE users (
  id INT PRIMARY KEY,
  name VARCHAR,
  version INT DEFAULT 1
);
```

Al actualizar, incrementas. El ETag es `W/"<id>-<version>"`. Coste mínimo en lectura. Requiere disciplina en el modelo: nunca olvidar incrementar al escribir.

### Timestamp de última modificación

ETag derivado de `updated_at`. Similar a `Last-Modified` pero con ventajas de ETag (formato libre). Cuidado con relojes en clusters y concurrencia dentro del mismo segundo.

**Recomendación general:** empezar con **versión en entidad** (opción 2). Es la más robusta y barata. El hash del cuerpo solo si el ETag tiene que reflejar diferencias de serialización que la versión no captura.

## Errores típicos

- **ETag no cambia cuando el recurso cambia.** Bug silencioso: clientes con cache obsoleta ven datos viejos. Suele pasar cuando el ETag se genera de un subconjunto de campos que no incluye los que cambiaron.
- **ETag cambia aunque el recurso no haya cambiado.** Igual de malo: las caches no se aprovechan nunca. Suele pasar con hashes de cuerpo que incluyen timestamps en la respuesta (`generatedAt`).
- **Servir mismo ETag desde distintos nodos con contenido distinto.** En clusters mal configurados, dos servidores devuelven la misma versión para contenidos divergentes. Destruye el contrato.
- **Comparar ETags parseándolos.** El cliente no debe interpretar el contenido. Solo comparar igualdad de string.
- **Olvidar las comillas.** `ETag: abc123` es inválido. Debe ser `ETag: "abc123"`.
- **Usar strong ETag con compresión gzip variable.** Si gzip genera bytes distintos en dos peticiones idénticas, un strong ETag miente. Usar weak.
- **Ignorar `412` en el cliente.** Si tu cliente recibe un 412 y no sabe qué hacer (reintentar con datos frescos, avisar al usuario de conflicto), el ETag era decorativo.

## Trade-offs

- **Coste de generación.** Hashear cuerpos en cada lectura tiene coste. Mitigación: cachear el ETag junto a la entidad o generarlo de la versión.
- **Coste cognitivo para el cliente.** El cliente tiene que aprender a guardar ETags y enviarlos. No es complejo pero requiere disciplina.
- **Complejidad de resolución de conflictos.** Cuando llega `412`, ¿qué hace la UI? ¿Fusiona automáticamente? ¿Muestra diff al usuario? ¿Rechaza? Decisión de producto, no técnica.
- **Interacción con payloads dinámicos.** Si tu envelope incluye `requestId` o `timestamp` en meta, el ETag no puede basarse en el cuerpo completo — tienes que generarlo solo del `data` o ignorar meta.

## Cuándo usarlo

**Aplica cuando:**

- APIs con recursos que se leen muchas veces y cambian poco (candidato obvio a cache validation).
- Recursos con escrituras concurrentes potenciales (cualquier cosa editable por varios roles o pestañas).
- Compatibilidad con proxies/CDNs que aprovechan `304`.
- APIs públicas donde la eficiencia de transferencia importa.

**Es opcional cuando:**

- El recurso se escribe desde un único cliente controlado (no hay concurrencia real).
- La lectura es ya muy barata (endpoint simple de DB).
- La API es interna de baja frecuencia.

**Pero incluso así**, añadir ETags es barato y no dañino. Gran ratio coste/beneficio.

## Relacionado

- [[HTTP headers]]
- [[Cacheabilidad HTTP]]
- [[HTTP status codes]]
- [[GET]]
- [[PUT]]
- [[PATCH]]
- [[HEAD]]
- Contrasta con `[[Last-Modified]]` — _pendiente_.
- Contrasta con `[[Control de concurrencia pesimista]]` — _pendiente_.
- Véase también `[[Control de concurrencia optimista]]` — _pendiente_, `[[Peticiones condicionales HTTP]]` — _pendiente_, `[[Lost update problem]]` — _pendiente_.

## Fuentes

- RFC 9110 §8.8.3 — _ETag_.
- RFC 9110 §13 — _Conditional Requests_.
- MDN Web Docs — _ETag_.
- Fielding, Roy T. — _Architectural Styles and the Design of Network-based Software Architectures_ (referencia al origen del concepto en HTTP).