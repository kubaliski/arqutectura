---
tags:
  - tipo/ejercicio
  - dominio/arquitectura
  - estado/completado
creado: 2026-04-18
completado:
tiempo_estimado: "60"
tiempo_real: "120"
dificultad:
  - media
---

## Objetivo

Profundizar en el diseño RESTful aplicando todo lo consolidado hasta ahora (verbos, status codes, headers, cacheabilidad, idempotencia, envelope, HATEOAS) en un dominio con **estados y transiciones**, donde la semántica importa más que en un CRUD plano. Entrenar el criterio arquitectónico: cuándo aplicar qué patrón y por qué.

**Sin escribir código.** Solo decisiones de diseño justificadas.

## Enunciado

Diseña la API REST (nivel 2 de Richardson) para el **sistema de reservas de una biblioteca universitaria**.

### Contexto del dominio

- La biblioteca tiene **libros** (catálogo). Un libro puede tener varias **copias físicas**.
- Los **usuarios** (estudiantes y profesores) pueden **reservar** una copia disponible.
- Una reserva pasa por estados: `pendiente` → `confirmada` → `recogida` → `devuelta`. O alternativamente: `pendiente` → `cancelada`, o `confirmada` → `expirada` (si no se recoge en 48h).
- Los **profesores** tienen prioridad: pueden reservar una copia aunque un estudiante la tenga ya reservada en estado `pendiente` (no en `confirmada`).
- El catálogo de libros es público y muy consultado.
- Las reservas son privadas (cada usuario ve solo las suyas, salvo el bibliotecario que las ve todas).

### Requisitos funcionales

1. **Consultar el catálogo de libros** (listado, con búsqueda por título/autor).
2. **Ver el detalle de un libro** incluyendo copias disponibles en este momento.
3. **Crear una reserva** sobre una copia concreta.
4. **Ver las reservas propias** del usuario autenticado.
5. **Cancelar una reserva propia** (solo si está `pendiente` o `confirmada`).
6. **Confirmar la recogida** de una reserva (acción del bibliotecario).
7. **Consultar el historial de reservas** de cualquier usuario (acción del bibliotecario).

### Requisitos no funcionales / restricciones

- **Caché agresiva** en el catálogo. Los libros cambian rara vez.
- **Caché privada y corta** en consultas personales (mis reservas). Nunca en caches compartidas.
- **Idempotencia** en la creación de reservas (reintentos no deben crear múltiples).
- **Control de concurrencia** al crear reserva: si dos usuarios compiten por la misma copia, solo uno gana. El perdedor debe recibir un código de estado que indique el conflicto de forma clara (no genérico).
- **Envelope uniforme** en todas las respuestas.
- **HATEOAS parcial** al menos en el detalle de reserva: debe exponer las acciones disponibles según su estado actual (ej: `cancel` si está `pendiente`, pero no si está `recogida`).
- **Autenticación** vía `Authorization: Bearer <token>`. Distingue rol estudiante, profesor, bibliotecario.

### Lo que tienes que entregar

Para **cada uno de los endpoints**, define:

| Elemento                         | Ejercicio |
| -------------------------------- | --------- |
| Verbo HTTP                       |           |
| URL                              |           |
| Headers de petición relevantes   |           |
| Cuerpo de petición (si aplica)   |           |
| Códigos de respuesta esperados   |           |
| Headers de respuesta relevantes  |           |
| Cuerpo de respuesta (estructura) |           |
| Query params (si aplica)         |           |

Y una explicación breve de las decisiones clave por endpoint.

### Preguntas de reflexión

Responde brevemente al final:

- **A.** ¿Por qué es importante que la creación de reserva sea idempotente, si ya tiene control de concurrencia? ¿No es redundante?
- **B.** Al cancelar una reserva, ¿usarías `DELETE /reservas/{id}` o `PATCH /reservas/{id} {"status":"cancelled"}`? Justifica.
- **C.** ¿Qué código de estado devuelves cuando un estudiante intenta reservar una copia que ya tiene reservada otro profesor en estado `confirmada`? ¿Y si el conflicto es con otro estudiante en `pendiente`?
- **D.** ¿Cachearías la respuesta de "copias disponibles de un libro"? Si sí, ¿cuánto tiempo? Si no, ¿por qué?
- **E.** ¿Dónde pondrías el enlace HATEOAS `cancel` en la estructura de la respuesta y cómo indicarías al cliente qué método HTTP usar?

## Mi Solución

### ENDPOINTS

#### 1. Consultar catálogo de libros

| Elemento                         | Ejercicio                                                                                                                                                                                                                                                                                                        |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Verbo HTTP                       | GET                                                                                                                                                                                                                                                                                                              |
| URL                              | /catalog                                                                                                                                                                                                                                                                                                         |
| Headers de petición relevantes   | `Accept: application/json`                                                                                                                                                                                                                                                                                       |
| Cuerpo de petición               | No aplica a un get                                                                                                                                                                                                                                                                                               |
| Códigos de respuesta esperados   | `200 OK`                                                                                                                                                                                                                                                                                                         |
| Headers de respuesta relevantes  | `Cache-Control: public, max-age=86400, s-maxage=31536000                                                                                                                                                                                                                                                         |
| Cuerpo de respuesta (estructura) | {"data":[{"id":1,"author":"J.R.R. Tolkien","title":"El Hobbit"},{"id":2,"author":"George Orwell","title":"1984"}],"meta":{"timestamp":"2026-04-20T10:00:00Z","pagination":{"page":1,"size":20,"total":2,"totalPages":1}},"\_links":{"self":{"href":"/catalog?page=1&size=20"},"collection":{"href":"/catalog"}}} |
| Query params                     | `?author=Author ` `?title=Title`                                                                                                                                                                                                                                                                                 |

**Decisiones clave:**

- Usamos el verbo get , idempotente
- Usamos una caché agresiva en el CDN de 1 año por definición de ejercicio.
- No incluimos en esta respuesta el estado de las copias porque es una info más mutable que el catálogo
- Un catalogo vacío devolvería un 200 con una data vacía

---

#### 2. Ver detalle de libro + copias disponibles

| Elemento                         | Ejercicio                                                                                                                                                                                                                                                |
| -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Verbo HTTP                       | GET                                                                                                                                                                                                                                                      |
| URL                              | /catalog/{id}                                                                                                                                                                                                                                            |
| Headers de petición relevantes   | `Accept: application/json`                                                                                                                                                                                                                               |
| Cuerpo de petición               | No aplica en un Get                                                                                                                                                                                                                                      |
| Códigos de respuesta esperados   | `200 OK`, `404 Not Found` , `410 gone`                                                                                                                                                                                                                   |
| Headers de respuesta relevantes  | `Cache-Control: public, max-age=180, s-maxage=300`                                                                                                                                                                                                       |
| Cuerpo de respuesta (estructura) | {"data":{"id":1,"author":"J.R.R. Tolkien","title":"El Hobbit","totalCopies":5,"availableCopies":2},"meta":{"timestamp":"2026-04-20T10:05:00Z"},"\_links":{"self":{"href":"/catalog/1"},"collection":{"href":"/catalog"},"author":{"href":"/authors/1"}}} |

**Decisiones clave:**

- Get idempotente para obtener recurso
- Diferenciamos de 404 y 410 por si se buscan recursos con ids inexistentes o recursos que han sido descatalogados
- se añade \_links con referencias al registro.

---

#### 3. Crear reserva

| Elemento                         | Ejercicio                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Verbo HTTP                       | POST                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| URL                              | /catalog/{id}/bookings                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Headers de petición relevantes   | `Content-Type: application/json`, `Idempotency-Key: <uuid> Authorization: Bearer <token>`                                                                                                                                                                                                                                                                                                                                                     |
| Cuerpo de petición               | {"copyId":7}                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| Códigos de respuesta esperados   | 201 Created, 400 Bad Request, 401 Unauthorized, 403 Forbidden,404 Not Found, 409 Conflict (copia ya ocupada), 422 Unprocessable Entity (reglas de negocio)Gone                                                                                                                                                                                                                                                                                |
| Headers de respuesta relevantes  | Location:/catalog/{id}/bookings/{bookingId}, Cache-Control:no-store                                                                                                                                                                                                                                                                                                                                                                           |
| Cuerpo de respuesta (estructura) |  {"data":{"id":101,"catalogItemId":1,"title":"El Hobbit","bookingDate":"2026-04-20T10:10:00Z","status":"pending","startDate":"2026-04-21T00:00:00Z","endDate":"2026-04-28T00:00:00Z"},"meta":{"timestamp":"2026-04-20T10:10:00Z","requestId":"550e8400-e29b-41d4-a716-446655440000"},"\_links":{"self":{"href":"/catalog/1/bookings/101"},"collection":{"href":"/me/bookings"},"cancel":{"href":"/catalog/1/bookings/101","method":"PATCH"}}} |

**Decisiones clave:**

- usamos verbo post con idempotencia forzada con key para controlar condiciones de carrera
- mandamos el usuario al back , el back debe de comprobar si el user es profesor para prioridad en reserva
- 201 para la reserva creada, 409 para copia ya usada
- Esta petición no debe ser cacheada
- en la respuesta mandamos la información y status de la reserva y su timestamp y un request id por auditoria

---

#### 4. Ver mis reservas

| Elemento                         | Ejemplo                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Verbo HTTP                       | GET                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| URL                              | /me/bookings                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Headers de petición relevantes   | `Accept: application/`Authorization: Bearer <token>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| Cuerpo de petición               | No aplica en un get                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| Códigos de respuesta esperados   | `200 OK`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Headers de respuesta relevantes  | `Cache-Control: private max-age=N                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Cuerpo de respuesta (estructura) | {"data":[{"id":101,"catalogItemId":1,"title":"El Hobbit","bookingDate":"2026-04-20T10:10:00Z","status":"pending","startDate":"2026-04-21T00:00:00Z","endDate":"2026-04-28T00:00:00Z"},{"id":102,"catalogItemId":2,"title":"1984","bookingDate":"2026-04-19T09:00:00Z","status":"confirmed","startDate":"2026-04-20T00:00:00Z","endDate":"2026-04-27T00:00:00Z"}],"meta":{"timestamp":"2026-04-20T10:15:00Z","pagination":{"page":1,"size":10,"total":2,"totalPages":1}},"\_links":{"self":{"href":"/me/bookings?page=1&size=10"},"collection":{"href":"/me/bookings"}}} |

#### **Decisiones clave:**

- el endpoing está en el domino me
- para el manejo de user usamos la cabecera de auth en este caso bearer token
- Si el servidor está vivo ( no error 5XX), siempre vamos a recibir un 200 ya sea con data poblado o vacío
- Cache control: private , esta petición no será cacheada por intermediaros por diseño

---

#### 5. Cancelar reserva propia

| Elemento                         | Ejercicio                                                                                                                                                                                                                                                                                                                                                           |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Verbo HTTP                       | Patch                                                                                                                                                                                                                                                                                                                                                               |
| URL                              | /catalog/{id}/bookigs/{bookingId}                                                                                                                                                                                                                                                                                                                                   |
| Headers de petición relevantes   | Authorization: Bearer <token> Content-type: application/merge-patch+json                                                                                                                                                                                                                                                                                            |
| Cuerpo de petición               | { "status": "cancelled"}                                                                                                                                                                                                                                                                                                                                            |
| Códigos de respuesta esperados   | 200 OK , 401 Unauthorized, 403 Forbidden, 404 Not Found                                                                                                                                                                                                                                                                                                             |
| Headers de respuesta relevantes  | Location:/catalog/{id}/bookings/{bookingId}, Cache-Control:no-store                                                                                                                                                                                                                                                                                                 |
| Cuerpo de respuesta (estructura) | {"data":{"id":101,"catalogItemId":1,"title":"El Hobbit","bookingDate":"2026-04-20T10:10:00Z","status":"cancelled","cancelledAt":"2026-04-20T10:20:00Z","startDate":"2026-04-21T00:00:00Z","endDate":"2026-04-28T00:00:00Z"},"meta":{"timestamp":"2026-04-20T10:20:00Z"},"\_links":{"self":{"href":"/catalog/1/bookings/101"},"collection":{"href":"/me/bookings"}}} |

#### **Decisiones clave:**

- El patch se hace sobre el recurso de ahí usar la ruta bajo catalog, comprobamos si el user de la reserva mediante auth method en este caso Bearer Token
- Mandamos el cambio de status ya que estamos haciendo un patch y no tenemos que mandar el booking completo
- La respuesta esperada seria 200 si el proceso es sincrono y simple si requrimos de llamar a otros servicos y el procesamiento se está llevando aun acabo usarimos 202
- 401 en el caso de que falte el token, 403 en el caso de que el token no sea válido y 404 si intenamos actualizar un booking que no existe

---

#### 6. Confirmar recogida (bibliotecario)

| Elemento                         | Ejercicio                                                                                                                                                                                                                                                                                                                                                                                                                   |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Verbo HTTP                       | Patch                                                                                                                                                                                                                                                                                                                                                                                                                       |
| URL                              | /catalog/{id}/bookings/{bookingId}                                                                                                                                                                                                                                                                                                                                                                                          |
| Cuerpo de petición               | { "status": "recogida" }                                                                                                                                                                                                                                                                                                                                                                                                    |
| Headers de petición relevantes   | Authorization: Bearer <token> Content-Type: application/merge-patch+json Cuerpo de petición                                                                                                                                                                                                                                                                                                                                 |
| Códigos de respuesta esperados   | 200 OK , 401 Unauthorized, 403 Forbidden, 404 Not Found                                                                                                                                                                                                                                                                                                                                                                     |
| Headers de respuesta relevantes  | Location: /catalog/{id}/bookings/{bookingId} Cache-Control: no-store                                                                                                                                                                                                                                                                                                                                                        |
| Cuerpo de respuesta (estructura) | {"data":{"id":102,"catalogItemId":2,"title":"1984","bookingDate":"2026-04-19T09:00:00Z","status":"collected","collectedAt":"2026-04-20T09:30:00Z","startDate":"2026-04-20T00:00:00Z","endDate":"2026-04-27T00:00:00Z"},"meta":{"timestamp":"2026-04-20T09:30:00Z"},"\_links":{"self":{"href":"/catalog/2/bookings/102"},"collection":{"href":"/me/bookings"},"return":{"href":"/catalog/2/bookings/102","method":"PATCH"}}} |

**Decisiones clave:**

- usamos un patch sobre el endpoint /catalog/{id}/bookings/{bookingId} , esto quizas esté mal porque queramos crear un endpoing solo para bibliotecario o que el back maneje como se comporta segun el rol

---

#### 7. Historial de reservas de un usuario (bibliotecario)

| Elemento                         | Ejercicio                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Verbo HTTP                       | GET                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| URL                              | /users/{userId}/bookings                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| Headers de petición relevantes   | Authorization: Bearer <token>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Cuerpo de petición               | No Aplica a Get                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| Códigos de respuesta esperados   | 200 OK , 401 Unauthorized, 403 Forbidden, 404 Not Found                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Headers de respuesta relevantes  | Cache-Control: no-store                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Cuerpo de respuesta (estructura) | {"data":[{"id":101,"catalogItemId":1,"title":"El Hobbit","bookingDate":"2026-04-20T10:10:00Z","status":"cancelled","cancelledAt":"2026-04-20T10:20:00Z"},{"id":102,"catalogItemId":2,"title":"1984","bookingDate":"2026-04-19T09:00:00Z","status":"collected","collectedAt":"2026-04-20T09:30:00Z","returnedAt":null}],"meta":{"timestamp":"2026-04-20T10:25:00Z","pagination":{"page":1,"size":10,"total":2,"totalPages":1}},"\_links":{"self":{"href":"/users/42/bookings?page=1&size=10"},"collection":{"href":"/users/42/bookings"}}} |

**Decisiones clave:**

- endpoint bajo users , tiene que ser un biblitecario quien acceda (comprobación mediante token)
- vamos a recibir una data con pagicación con toda la respuesta de ese users con params podriamos filtrar , ej: ?status=cancelled
- no-store por si hay datos sensibles.

---

### Respuestas a preguntas de reflexión

**A.** Idempotencia vs control de concurrencia:
Si un cliente envía POST de reserva y la respuesta se pierde, reintentará. Sin Idempotency-Key, el backend creará una segunda reserva aunque no haya conflicto con otros usuarios. El control de concurrencia no protege contra eso porque es el mismo usuario compitiendo consigo mismo.

**B.** DELETE vs PATCH para cancelar:
No queremos eliminar un recurso , queremos hacer un "soft-delete" cambiado el estado. mantenemos el recurso de reserva por auditoria y control de las reservas canceladas si eliminamos ese recurso de la base de datos perdemos trazas de como se comporta durante el teimpo

**C.** Códigos en conflictos de reserva:
Creo que lo ideal seria usar un 409 para estos casos representa un conflicto que se puede explicar en un mensaje

**D.** Caché de "copias disponibles":
Creo que copias disponibles no debería ser cacheado , es un elemento que el usuario necesita una veracidad real y si hay alta demanda por un libro está bien observar un estado real. aunque en usa solucion real pondria una caché publica de 3 min por estabilidad del servicio

**E.** HATEOAS `cancel` en la respuesta:
No lo indique en los envelops creados pero si tenemos que idicar el método tendria que tener una estructura tal que así:

```json
"_links": {
  "self": { "href": "/catalog/{id}/bookings/{bookingId}" },
  "cancel": { "href": "/catalog/{id}/bookings/{bookingId}", "method": "PATCH" }
}
```

---

## Notas de la Bóveda Consultadas

- [[HTTP verbs]]
- [[HTTP status codes]]
- [[HTTP headers]]
- [[Cacheabilidad HTTP]]
- [[Idempotencia]]
- [[Idempotency Keys]]
- [[Response Envelope]]
- [[HATEOAS]]
- [[REST]]

## Reflexión Post-Mortem _(completar después de terminar)_

### ¿Qué ha ido bien?

### ¿Qué me ha atascado?

### ¿Qué haría diferente la próxima vez?

### ¿Qué concepto me queda más claro ahora?

## Checklist de Cierre

- [x] He diseñado los 7 endpoints
- [x] He respondido las 5 preguntas de reflexión
- [x] He enlazado al menos una nota atómica de la bóveda
- [ ] He completado el post-mortem
- [ ] He actualizado el frontmatter (completado, tiempo_real)

---

**Nota para el futuro:** Cuando termines, cambia el tag `estado/en-progreso` por `estado/completado` en el frontmatter.
