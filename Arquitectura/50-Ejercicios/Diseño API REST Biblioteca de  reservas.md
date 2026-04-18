---
tags:
  - tipo/ejercicio
  - estado/en-progreso
  - dominio/arquitectura
creado: 2026-04-18
completado:
tiempo_estimado: "60"
tiempo_real:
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

| Elemento                         | Ejercicio                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Verbo HTTP                       | GET                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| URL                              | /catalog                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Headers de petición relevantes   | `Accept: application/json`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Cuerpo de petición               | No aplica a un get                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Códigos de respuesta esperados   | `200 OK`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Headers de respuesta relevantes  | `Cache-Control: public, max-age=86400, s-maxage=31536000                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Cuerpo de respuesta (estructura) | ```json<br>{<br><br>  "data": { [<br><br>              {<br><br>                "id":id,<br><br>                "author":"author",<br><br>                "title":"title",<br><br>                "totalCopies":N,<br><br>                "availableCopies":C,<br><br>                ....<br><br>              }<br><br>            ]<br><br>           },          <br><br>  "meta": {                  <br><br>    "timestamp": "2026-04-18T10:00:00Z",<br><br>    "pagination": { "page": 1, "size": 1, "total": 1, "totalPages": 1  }<br><br>  },<br><br>  ]<br><br>}<br>``` |
| Query params                     | `?author=Author `?title=Title`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |

**Decisiones clave:**
- Usamos el verbo get , idempotente
- Usamos una caché agresiva en el CDN de 1 año por definición de ejercicio.
- No incluimos en esta respuesta el estado de las copias porque es una info más mutable que el catálogo
- Un catalogo vacío devolvería un 200 con una data vacía 
---

#### 2. Ver detalle de libro + copias disponibles

| Elemento                         | Ejercicio                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Verbo HTTP                       | GET                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| URL                              | /catalog/{id}                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Headers de petición relevantes   | `Accept: application/json`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Cuerpo de petición               | No aplica en un Get                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Códigos de respuesta esperados   | `200 OK`, `404 Not Found` , `410 gone`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Headers de respuesta relevantes  | `Cache-Control: public, max-age=180, s-maxage=300                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Cuerpo de respuesta (estructura) | ```json{<br><br>  "data": { [<br><br>              {<br><br>                "id":id,<br><br>                "author":"author",<br><br>                "title":"title",<br><br>                "totalCopies":N,<br><br>                "availableCopies":C,<br><br>                ....<br><br>              }<br><br>            ]<br><br>           },          <br><br>  "meta": {                  <br><br>    "timestamp": "2026-04-18T10:00:00Z",<br>  }"_links": { "self": { "href": "/posts/42" }, "collection": { "href": "/posts" },,<br><br>  ]``` |

**Decisiones clave:**
- Get idempotente para obtener recurso
- Diferenciamos de 404 y 410 por si se buscan recursos con ids inexistentes o recursos que han sido descatalogados
- Mantenemos paginación por consistencia del envelope 
- se añade _links con referencias al registro.
---

#### 3. Crear reserva

| Elemento                         | Ejercicio             |
| -------------------------------- | --------------------- |
| Verbo HTTP                       | POST                  |
| URL                              | /catalog/{id}/booking |
| Headers de petición relevantes   |                       |
| Cuerpo de petición               |                       |
| Códigos de respuesta esperados   |                       |
| Headers de respuesta relevantes  |                       |
| Cuerpo de respuesta (estructura) |                       |

**Decisiones clave:**

---

#### 4. Ver mis reservas

|Elemento|
|---|
|Verbo HTTP|
|URL|
|Headers de petición relevantes|
|Cuerpo de petición|
|Códigos de respuesta esperados|
|Headers de respuesta relevantes|
|Cuerpo de respuesta (estructura)|

**Decisiones clave:**

---

#### 5. Cancelar reserva propia

|Elemento|
|---|
|Verbo HTTP|
|URL|
|Headers de petición relevantes|
|Cuerpo de petición|
|Códigos de respuesta esperados|
|Headers de respuesta relevantes|
|Cuerpo de respuesta (estructura)|

**Decisiones clave:**

---

#### 6. Confirmar recogida (bibliotecario)

|Elemento|
|---|
|Verbo HTTP|
|URL|
|Headers de petición relevantes|
|Cuerpo de petición|
|Códigos de respuesta esperados|
|Headers de respuesta relevantes|
|Cuerpo de respuesta (estructura)|

**Decisiones clave:**

---

#### 7. Historial de reservas de un usuario (bibliotecario)

|Elemento|
|---|
|Verbo HTTP|
|URL|
|Headers de petición relevantes|
|Cuerpo de petición|
|Códigos de respuesta esperados|
|Headers de respuesta relevantes|
|Cuerpo de respuesta (estructura)|

**Decisiones clave:**

---

### Respuestas a preguntas de reflexión

**A.** Idempotencia vs control de concurrencia:

**B.** DELETE vs PATCH para cancelar:

**C.** Códigos en conflictos de reserva:

**D.** Caché de "copias disponibles":

**E.** HATEOAS `cancel` en la respuesta:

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

- [ ] He diseñado los 7 endpoints
- [ ] He respondido las 5 preguntas de reflexión
- [ ] He enlazado al menos una nota atómica de la bóveda
- [ ] He completado el post-mortem
- [ ] He actualizado el frontmatter (completado, tiempo_real)

---

**Nota para el futuro:** Cuando termines, cambia el tag `estado/en-progreso` por `estado/completado` en el frontmatter.