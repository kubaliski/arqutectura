---
tags:
  - tipo/ejercicio
  - dominio/http-rest
  - estado/completado
creado: 2026-04-18
completado:
tiempo_estimado: "60"
tiempo_real: "60"
dificultad:
  - facil
---

## Objetivo

Practicar el diseño de una API RESTful completa aplicando los conceptos de verbos HTTP, códigos de estado, cabeceras de caché, idempotencia y estructura de respuestas, **sin escribir una sola línea de código**. El foco está en tomar decisiones de diseño justificadas usando el conocimiento ya consolidado en la bóveda.

## Enunciado

Diseña la API REST (nivel 2 del Modelo de Richardson) para un **blog personal** con las siguientes funcionalidades:

### Requisitos Funcionales

1. **Listar posts publicados**
      - Debe soportar paginación.
      - Los posts deben ser cacheables por CDN durante 5 minutos.
2. **Obtener un post individual con sus comentarios**
      - El post debe ser cacheable por navegador durante 1 minuto.
      - Si el post no existe, debe devolver el código adecuado.
3. **Publicar un comentario en un post**
      - El comentario requiere nombre de autor, email y contenido.
      - **Importante:** Debe evitarse la duplicación de comentarios por reintentos de red.
4. **Subir una imagen de cabecera para un post (borrador)**
      - Solo el autor del blog puede hacerlo (simula autenticación).
      - La imagen se envía como archivo binario.

### Requisitos No Funcionales / Restricciones

- **Formato de respuesta uniforme:** Usa un envelope (`data`, `meta`, `errors`) para todas las respuestas.
- **HATEOAS:** Incluye enlaces de navegación en la respuesta de "Obtener un post" para que el cliente sepa cómo volver al listado y cómo publicar un comentario.
- **Idempotencia:** Para la publicación de comentarios, usa el patrón `Idempotency-Key`.

### Lo que Tienes que Entregar

Para **cada uno de los endpoints**, define:

| Elemento                             | Ejemplo                                            |
| ------------------------------------ | -------------------------------------------------- |
| **Verbo HTTP**                       | `GET`                                              |
| **URL**                              | `/posts/{id}`                                      |
| **Headers de petición relevantes**   | `Accept: application/json`, `Idempotency-Key: ...` |
| **Cuerpo de petición (si aplica)**   | `{ "title": "..." }` o `multipart/form-data`       |
| **Código de respuesta esperado**     | `200 OK`                                           |
| **Headers de respuesta relevantes**  | `Cache-Control: ...`, `Location: ...`              |
| **Cuerpo de respuesta (estructura)** | `{ "data": { ... }, "meta": { ... } }`             |

Además, responde brevemente a estas preguntas:

- **A.** ¿Por qué has elegido `POST` y no `PUT` para publicar un comentario?
- **B.** ¿Qué directiva de `Cache-Control` usarías para la imagen de cabecera asumiendo que el nombre del archivo incluye un hash (`header-a3f9b2.jpg`)?
- **C.** ¿Qué código de estado devolverías si alguien intenta comentar en un post que ha sido eliminado (soft-delete)?

## Mi Solución

### ENDPOINTS

#### Listar posts publicados

| Elemento                             | Ejemplo                                                                                                                                                                                                                                     |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Verbo HTTP**                       | `GET`                                                                                                                                                                                                                                       |
| **URL**                              | `/posts`                                                                                                                                                                                                                                    |
| **Headers de petición relevantes**   | `Accept: application/json`                                                                                                                                                                                                                  |
| **Cuerpo de petición (si aplica)**   | No aplica en un Get                                                                                                                                                                                                                         |
| **Código de respuesta esperado**     | `200 OK`                                                                                                                                                                                                                                    |
| **Código de respuesta inexistente**  | `200 OK` `{ "data": [], "meta": { "pagination": { "total": 0 } } }`                                                                                                                                                                         |
| **Headers de respuesta relevantes**  | `Cache-Control: public, max-age=60, s-maxage=300`                                                                                                                                                                                           |
| **Cuerpo de respuesta (estructura)** | `{ "data": [ { "id": 1, "title": "...", "excerpt": "..." } ], "meta": { "pagination": { "page": 1, "size": 20, "total": 143, "totalPages": 8 } }, "links": { "self": "/posts?page=1", "next": "/posts?page=2", "last": "/posts?page=8" } }` |
| **Query Params**                     | `page=1` `size=N`                                                                                                                                                                                                                           |

#### Explicación de decisiones clave de listar post publicados

- Usamos el verbo `GET` porque se nos pide lectura(seguro e idempotente).
- La paginación la enviamos como query params `?page=1&size=20`
- `s-maxage` para establecer la cache publica de CDN
- El envelope cuenta con data , metadata y links para `HATEOAS`

#### Obtener un post individual con sus comentarios

| Elemento                             | Ejemplo                                                                                                                                                                                                                                                                                   |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Verbo HTTP**                       | `GET`                                                                                                                                                                                                                                                                                     |
| **URL**                              | `/posts/{id}`                                                                                                                                                                                                                                                                             |
| **Headers de petición relevantes**   | `Accept: application/json`                                                                                                                                                                                                                                                                |
| **Cuerpo de petición (si aplica)**   | No aplica en un Get                                                                                                                                                                                                                                                                       |
| **Código de respuesta esperado**     | `200 OK`                                                                                                                                                                                                                                                                                  |
| Código de respuesta (no existente)   | `404 not found`                                                                                                                                                                                                                                                                           |
| **Headers de respuesta relevantes**  | `Cache-Control: private, max-age=60 , Vary: Authorization`                                                                                                                                                                                                                                |
| **Cuerpo de respuesta (estructura)** | `{ "data": { "id": 42, "title": "...", "content": "...", "author": "...", "comments": [ ... ] }, "meta": { "requestId": "..." }, "_links": { "self": { "href": "/posts/42" }, "collection": { "href": "/posts" }, "post-comment": { "href": "/posts/42/comments", "method": "POST" } } }` |

#### Explicación de decisiones clave de listar post publicados

- Usamos el verbo `GET` porque se nos pide lectura(seguro e idempotente).
- `Cache-Control: private` porque el recurso puede incluir comentarios recientes que varían por usuario (si hay personalización futura). `max-age=60` (1 minuto).
-  HATEOAS con `_links`: `self`, `collection` (volver al listado) y `post-comment` (acción disponible).
- `requestId` en `meta` para trazabilidad.

#### Publicar un comentario en un post

| Elemento                                      | Ejemplo                                                                                                                                        |
| --------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **Verbo HTTP**                                | `POST`                                                                                                                                         |
| **URL**                                       | `/posts/{id}/comments`                                                                                                                         |
| **Headers de petición relevantes**            | `Content-Type: application/json`, `Idempotency-Key: <uuid>`                                                                                    |
| **Cuerpo de petición (si aplica)**            | `{ "author": "Angel", "email": "angel@example.com", "content": "¡Gran post!" }`                                                                |
| **Código de respuesta esperado**              | `201 Created`                                                                                                                                  |
| **Código de respuesta post eliminado**        | `410 Gone `                                                                                                                                    |
| **Código de respuesta (error validación)**    | `422 Unprocessable Entity`                                                                                                                     |
| **Código de respuesta usuario no reconocido** | `401 Unauthorized`                                                                                                                             |
| **Headers de respuesta relevantes**           | `Location: /comments/789`, `Cache-Control: no-store`                                                                                           |
| **Cuerpo de respuesta (estructura)**          |  `{ "data": { "id": 789, "author": "Angel", "content": "¡Gran post!", "createdAt": "2026-04-18T10:00:00Z" }, "meta": { "requestId": "..." } }` |

#### Explicación de decisiones clave de publicar comentario

- `POST` porque el servidor asigna el ID del comentario (URL no conocida de antemano) y la operación no es idempotente por naturaleza.
- `Idempotency-Key` para evitar comentarios duplicados por reintentos.
- `201 Created` con header `Location` apuntando al nuevo recurso.
- `410 Gone` si el post está eliminado (soft-delete). Es más específico que `404` porque indica que el recurso padre existió pero ya no acepta comentarios.
- `422` para errores de validación (email inválido, contenido vacío).
- - `401` para intento de publicación sin credenciales.
- `Cache-Control: no-store` porque la respuesta no debe cachearse (operación no segura).

#### Subir una imagen de cabecera para un post

| Elemento                                 | Valor                                                                                       |
| ---------------------------------------- | ------------------------------------------------------------------------------------------- |
| **Verbo HTTP**                           | `POST`                                                                                      |
| **URL**                                  | `/posts/{id}/header-image`                                                                  |
| **Headers de petición**                  | `Authorization: Bearer <token>`, `Content-Type: multipart/form-data`                        |
| **Cuerpo de petición**                   | Form data con campo `image` (archivo binario)                                               |
| **Código de respuesta (éxito)**          | `201 Created`                                                                               |
| **Código de respuesta (no autenticado)** | `401 Unauthorized`                                                                          |
| **Código de respuesta (no autorizado)**  | `403 Forbidden`                                                                             |
| **Headers de respuesta**                 | `Location: /images/header-a3f9b2.jpg`, `Cache-Control: public, max-age=31536000, immutable` |
| **Cuerpo de respuesta**                  | `{ "data": { "url": "/images/header-a3f9b2.jpg" }, "meta": { "requestId": "..." } }`        |

#### Explicación de decisiones clave de subir imaagen a post

- `POST` porque es una operación de creación (subir un recurso nuevo).
- Autenticación simulada con `Authorization: Bearer <token>`.
- `401` si falta token, `403` si el token no pertenece al autor del post.
- `Cache-Control` agresivo con `immutable` porque el nombre del archivo incluye hash. Un año de caché.
- Respuesta con la URL pública del recurso creado.

## Notas de la Bóveda Consultadas

- [[HTTP verbs]]
- [[HTTP status codes]]
- [[HATEOAS]]
- [[HTTP headers]]

#### A. ¿Por qué `POST` y no `PUT` para publicar un comentario?

Porque la URL del recurso comentario no se conoce de antemano — el servidor asigna el `id`. Con `POST /posts/42/comments` el servidor decide `/comments/789`. Si usara `PUT` tendría que ser `PUT /posts/42/comments/{id}` donde el cliente elige el id, lo cual es inusual para comentarios públicos. Además, la operación no es idempotente por naturaleza (cada comentario es una entidad nueva), cosa que `POST` refleja correctamente.

#### B. Cache-Control para imagen con hash

`Cache-Control: public, max-age=31536000, immutable`. Un año de caché, inmutable porque el nombre del archivo incluye hash — si cambia el contenido, cambia el nombre, cambia la URL, y los clientes piden la nueva. No hay que revalidar nunca.

#### C. Código si se intenta comentar en post soft-deleted

**`410 Gone`**. Es más preciso que `404 Not Found` porque comunica al cliente que el recurso existió pero ha desaparecido permanentemente — y por tanto no debe reintentarse. Algunos optan por `404` por defensivo (no revelar que existió), pero si el soft-delete es público (el post era público antes de borrarse), `410` es correcto.
