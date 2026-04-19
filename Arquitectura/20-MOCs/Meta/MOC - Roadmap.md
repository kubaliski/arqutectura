---
tags:
  - tipo/moc
creado: 2026-04-18
---
---

> Mapa estratégico de la bóveda. Este MOC no indexa lo que ya hay, sino **lo que la bóveda debe cubrir en el futuro** para alcanzar su objetivo: dominio de arquitectura de software con foco final en DDD y Event-Driven Design, con certificación AWS como hito aplicado en el camino.
> 
> Objetivo final: **poder diseñar, justificar y defender arquitecturas distribuidas orientadas al dominio con calidad de Solution Architect.**

## Cómo usar este documento

Es un **checklist vivo**: a medida que las notas existan, se marcan como `[x]`. Cuando una fase esté cubierta en >80%, se puede avanzar a la siguiente sin esperar al 100%.

No es un plan calendarizado. Es un plan de prioridades. Cuando dudes qué nota crear, mira aquí antes de improvisar.

**Cada entrada tiene un icono:**

- `[ ]` nota aún no creada
- `[~]` nota en stub o en progreso
- `[x]` nota consolidada
- `[!]` nota crítica — un pilar sin el que no se puede avanzar a la siguiente fase

---

## Fase 1 — Fundación (arquitectura general)

El objetivo de esta fase es construir el **vocabulario común** sobre el que se apoyará todo lo posterior. Sin estas notas, los conceptos avanzados no tendrán anclaje.

### Comunicación y protocolos (en progreso)

Núcleo HTTP/REST:

- [x] [[HTTP verbs]]
- [x] [[HTTP status codes]]
- [x] [[HTTP headers]]
- [x] [[REST]]
- [x] [[HATEOAS]]
- [x] [[Cacheabilidad HTTP]]
- [x] [[Idempotencia]]
- [x] [[Idempotency Keys]]
- [x] [[Response Envelope]]
- [x] [[ETag]]
- [ ] `[[Last-Modified]]` (stub breve: contraste con ETag)
- [ ] `[[Peticiones condicionales HTTP]]` — paraguas de `If-Match`, `If-None-Match`, `If-Modified-Since`
- [ ] `[[Invalidación de caché]]`
- [ ] `[[Richardson Maturity Model]]`
- [ ] `[[CORS]]`
- [ ] `[[Content negotiation]]`
- [ ] `[[Versionado de APIs]]`
- [ ] `[[Paginación]]`
- [ ] `[[Rate Limiting]]` [!]

Formatos y patrones de payload:

- [ ] `[[JSON Patch]]` (RFC 6902)
- [ ] `[[JSON Merge Patch]]` (RFC 7396)
- [ ] `[[Problem Details for HTTP APIs]]` (RFC 7807)
- [ ] `[[Formatos de hypermedia]]` — comparación HAL / JSON:API / Siren
- [ ] `[[HAL]]` (stub si se profundiza)

Alternativas a REST:

- [ ] `[[RPC]]` (paraguas)
- [ ] `[[SOAP]]` (stub histórico)
- [ ] `[[gRPC]]`
- [ ] `[[GraphQL]]`
- [ ] `[[WebSockets]]`
- [ ] `[[Server-Sent Events]]`

Documentación:

- [ ] `[[OpenAPI]]` — especificación y herramientas

### Principios y cualidades fundamentales [!]

Son los conceptos más citados desde todos los demás. Merecen estar muy sólidos.

- [ ] `[[Acoplamiento]]` [!]
- [ ] `[[Cohesión]]` [!]
- [ ] `[[Abstracción]]`
- [ ] `[[Encapsulación]]`
- [ ] `[[Separation of Concerns]]`
- [ ] `[[Single Responsibility Principle]]`
- [ ] `[[Open-Closed Principle]]`
- [ ] `[[Liskov Substitution Principle]]`
- [ ] `[[Interface Segregation Principle]]`
- [ ] `[[Dependency Inversion Principle]]`
- [ ] `[[SOLID]]` (MOC/paraguas)
- [ ] `[[DRY]]`
- [ ] `[[KISS]]`
- [ ] `[[YAGNI]]`
- [ ] `[[Composition over Inheritance]]`

### Calidades transversales del sistema

- [ ] `[[Escalabilidad]]` [!]
- [ ] `[[Disponibilidad]]`
- [ ] `[[Consistencia]]`
- [ ] `[[Durabilidad]]`
- [ ] `[[Latencia vs Throughput]]`
- [ ] `[[Rendimiento]]`
- [ ] `[[Mantenibilidad]]`
- [ ] `[[Observabilidad]]` [!]
- [ ] `[[Fiabilidad]]`
- [ ] `[[Stateless]]` [!] — propiedad transversal, clave en REST y serverless

### Estilos arquitectónicos clásicos [!]

- [ ] `[[Monolito]]` [!]
- [ ] `[[Monolito Modular]]`
- [ ] `[[Arquitectura en capas]]`
- [ ] `[[Hexagonal Architecture]]` [!]
- [ ] `[[Clean Architecture]]`
- [ ] `[[Onion Architecture]]`
- [ ] `[[Microservicio]]` [!]
- [ ] `[[Serverless]]`
- [ ] `[[SOA]]`

### Datos — conceptos base (antes de persistencia avanzada)

Primeros patrones de datos que aparecen incluso antes de entrar a Fase 2.

- [ ] `[[Soft delete vs hard delete]]`

### Seguridad (base mínima)

- [ ] `[[Autenticación vs Autorización]]` [!]
- [ ] `[[OAuth 2.0]]`
- [ ] `[[OpenID Connect]]`
- [ ] `[[JWT]]`
- [ ] `[[mTLS]]`
- [ ] `[[Zero Trust]]`

### MOCs estructurales de Fase 1

- [x] [[MOC - APIs y Protocolos]]
- [ ] `[[MOC - Principios SOLID]]`
- [ ] `[[MOC - Estilos Arquitectónicos]]`
- [ ] `[[MOC - Seguridad base]]`

---

## Fase 2 — Intermedio (sistemas distribuidos y datos)

Cubre el terreno donde la mayoría de arquitectos pasan su carrera. Es la base imprescindible para entender DDD y Event-Driven en su salsa real. AWS certificación encaja aquí: la SAA-C03 pide exactamente este conjunto de conceptos.

### Patrones de microservicios [!]

- [ ] `[[API Gateway]]`
- [ ] `[[BFF - Backend for Frontend]]`
- [ ] `[[Service Discovery]]`
- [ ] `[[Service Mesh]]`
- [ ] `[[Sidecar Pattern]]`
- [ ] `[[Ambassador Pattern]]`
- [ ] `[[Strangler Fig Pattern]]`
- [ ] `[[Distributed Monolith]]` (anti-patrón)
- [ ] `[[Shared Database]]` (anti-patrón)
- [ ] `[[Database per Service]]`

### Datos y persistencia [!]

- [ ] `[[Teorema CAP]]` [!]
- [ ] `[[PACELC]]`
- [ ] `[[ACID]]`
- [ ] `[[BASE]]`
- [ ] `[[Consistencia eventual]]` [!]
- [ ] `[[Consistencia fuerte]]`
- [ ] `[[Transacciones distribuidas]]`
- [ ] `[[Two-Phase Commit]]`
- [ ] `[[Saga]]` [!]
- [ ] `[[Outbox Pattern]]` [!]
- [ ] `[[Change Data Capture]]`
- [ ] `[[Event Sourcing]]` [!]
- [ ] `[[CQRS]]` [!]
- [ ] `[[Read models]]`
- [ ] `[[Snapshotting]]`
- [ ] `[[SQL vs NoSQL]]`
- [ ] `[[Tipos de NoSQL]]` (documental, clave-valor, columnar, grafo)
- [ ] `[[Sharding]]`
- [ ] `[[Replicación]]`
- [ ] `[[Particionado]]`
- [ ] `[[Índices]]`
- [ ] `[[OLTP vs OLAP]]`
- [ ] `[[Data Lake vs Data Warehouse]]`

### Resiliencia y fallos [!]

- [ ] `[[Falacias de la computación distribuida]]` [!]
- [ ] `[[Timeouts]]`
- [ ] `[[Reintentos]]` [!]
- [ ] `[[Backoff exponencial]]`
- [ ] `[[Jitter]]`
- [ ] `[[Circuit Breaker]]` [!]
- [ ] `[[Bulkhead]]`
- [ ] `[[Rate Limiting]]`
- [ ] `[[Throttling]]`
- [ ] `[[Dead Letter Queue]]`
- [ ] `[[Graceful Degradation]]`
- [ ] `[[Failover]]`
- [ ] `[[Disaster Recovery]]`
- [ ] `[[RPO vs RTO]]`

### Concurrencia y coordinación

- [ ] `[[Lost update problem]]` — justificación canónica del control optimista
- [ ] `[[Control de concurrencia optimista]]`
- [ ] `[[Control de concurrencia pesimista]]`
- [ ] `[[Leader Election]]`
- [ ] `[[Distributed Lock]]`
- [ ] `[[Consensus]]`
- [ ] `[[Paxos]]`
- [ ] `[[Raft]]`
- [ ] `[[Vector Clocks]]`
- [ ] `[[Lamport Clocks]]`

### Observabilidad

- [ ] `[[Logs estructurados]]`
- [ ] `[[Métricas]]`
- [ ] `[[Distributed Tracing]]`
- [ ] `[[Correlation ID]]`
- [ ] `[[W3C Trace Context]]`
- [ ] `[[OpenTelemetry]]`
- [ ] `[[SLI SLO SLA]]`
- [ ] `[[Error budget]]`

### Infraestructura web

- [ ] `[[CDN]]` — incluye invalidación, edge caching, conexión con `[[Cacheabilidad HTTP]]`

### AWS — camino a certificación SAA-C03

El objetivo es comprender los servicios en términos de los conceptos de arriba, no memorizar tablas. Cada servicio enlaza al concepto que encarna.

- [ ] `[[AWS Regions y AZs]]`
- [ ] `[[AWS VPC]]`
- [ ] `[[AWS EC2]]`
- [ ] `[[AWS S3]]`
- [ ] `[[AWS RDS]]`
- [ ] `[[AWS DynamoDB]]`
- [ ] `[[AWS Lambda]]`
- [ ] `[[AWS SQS]]`
- [ ] `[[AWS SNS]]`
- [ ] `[[AWS EventBridge]]`
- [ ] `[[AWS API Gateway]]`
- [ ] `[[AWS CloudFront]]` — se enlaza con `[[CDN]]`
- [ ] `[[AWS Route 53]]`
- [ ] `[[AWS IAM]]`
- [ ] `[[AWS KMS]]`
- [ ] `[[AWS Well-Architected Framework]]` [!]
- [ ] `[[MOC - AWS SAA-C03]]`

### MOCs estructurales de Fase 2

- [ ] `[[MOC - Microservicios]]`
- [ ] `[[MOC - Datos y Persistencia]]`
- [ ] `[[MOC - Resiliencia y Fallos]]`
- [ ] `[[MOC - Observabilidad]]`
- [ ] `[[MOC - AWS SAA-C03]]`

---

## Fase 3 — Avanzado (DDD y Event-Driven)

Aquí converge todo. DDD sin los fundamentos de Fase 1-2 se queda en teoría académica; con ellos, cobra sentido operativo. Event-Driven es donde CQRS + Event Sourcing + Sagas + microservicios se unen en una arquitectura coherente.

### Domain-Driven Design (DDD)

#### DDD estratégico

- [ ] `[[Domain-Driven Design]]` (paraguas) [!]
- [ ] `[[Ubiquitous Language]]` [!]
- [ ] `[[Bounded Context]]` [!]
- [ ] `[[Core Domain]]`
- [ ] `[[Supporting Domain]]`
- [ ] `[[Generic Domain]]`
- [ ] `[[Context Map]]`
- [ ] `[[Shared Kernel]]`
- [ ] `[[Customer-Supplier]]`
- [ ] `[[Conformist]]`
- [ ] `[[Anti-Corruption Layer]]`
- [ ] `[[Open Host Service]]`
- [ ] `[[Published Language]]`
- [ ] `[[Partnership]]`
- [ ] `[[Separate Ways]]`
- [ ] `[[Subdomain]]`

#### DDD táctico

- [ ] `[[Entity]]`
- [ ] `[[Value Object]]` [!]
- [ ] `[[Aggregate]]` [!]
- [ ] `[[Aggregate Root]]`
- [ ] `[[Domain Event]]` [!]
- [ ] `[[Domain Service]]`
- [ ] `[[Application Service]]`
- [ ] `[[Repository]]` [!]
- [ ] `[[Factory (DDD)]]`
- [ ] `[[Specification Pattern]]`
- [ ] `[[Policy]]`

#### Descubrimiento y modelado

- [ ] `[[Event Storming]]` [!]
- [ ] `[[Event Modeling]]`
- [ ] `[[Domain Storytelling]]`
- [ ] `[[Example Mapping]]`
- [ ] `[[User Story Mapping]]`

#### MOCs de DDD

- [ ] `[[MOC - DDD Estratégico]]`
- [ ] `[[MOC - DDD Táctico]]`
- [ ] `[[MOC - Modelado de Dominio]]`

### Event-Driven Design

#### Fundamentos

- [ ] `[[Event-Driven Architecture]]` (estilo paraguas) [!]
- [ ] `[[Event]]` [!]
- [ ] `[[Command vs Event]]` [!]
- [ ] `[[Integration Event vs Domain Event]]`
- [ ] `[[Event Notification]]`
- [ ] `[[Event-Carried State Transfer]]`
- [ ] `[[Event Stream]]`
- [ ] `[[Choreography vs Orchestration]]` [!]

#### Mensajería y transporte

- [ ] `[[Message Queue]]`
- [ ] `[[Publish-Subscribe]]`
- [ ] `[[Topic]]`
- [ ] `[[Partition]]`
- [ ] `[[Consumer Group]]`
- [ ] `[[At-most-once delivery]]`
- [ ] `[[At-least-once delivery]]`
- [ ] `[[Exactly-once delivery]]` [!] — alias: `Exactly-once semantics`
- [ ] `[[Ordered delivery]]`
- [ ] `[[Event Schema]]`
- [ ] `[[Schema Registry]]`
- [ ] `[[Schema Evolution]]`

#### Patrones Event-Driven

- [ ] `[[Event Sourcing]]` (desde Fase 2, aquí se profundiza)
- [ ] `[[CQRS]]` (desde Fase 2, aquí se profundiza)
- [ ] `[[Saga]]` (desde Fase 2, aquí se profundiza)
- [ ] `[[Outbox Pattern]]` (desde Fase 2, aquí se profundiza)
- [ ] `[[Process Manager]]`
- [ ] `[[Event Collaboration]]`
- [ ] `[[Event-driven Choreography]]`

#### MOCs de Event-Driven

- [ ] `[[MOC - Event-Driven Architecture]]`
- [ ] `[[MOC - Mensajería]]`

### Frontera avanzada (bonus que aparece por el camino)

Conceptos que te vas a encontrar sí o sí cuando estés en Fase 3, aunque no son el core:

- [ ] `[[Reactive Manifesto]]`
- [ ] `[[Reactive Streams]]`
- [ ] `[[Backpressure]]`
- [ ] `[[Eventual Consistency vs Causal Consistency]]`
- [ ] `[[CRDT]]`
- [ ] `[[Saga Compensation]]`
- [ ] `[[Temporal decoupling]]`

---

## MOCs transversales (cualquier fase)

- [ ] `[[MOC - Arquitectura de Software (root)]]` [!] — índice de índices, puerta de entrada principal.
- [ ] `[[MOC - Anti-patrones]]` — reúne todos los `#tipo/antipatron`. Alberga los contrastes menores que no merecen nota propia (respuesta desnuda, 200 OK con errores, URLs hardcodeadas...).
- [ ] `[[MOC - Trade-offs]]` — reúne todos los `#tipo/tradeoff`.

---

## Criterios de salto entre fases

### Para pasar de Fase 1 a Fase 2

- ✅ Todas las notas marcadas `[!]` de Fase 1 están `consolidadas`.
- ✅ Al menos un MOC de Fase 1 completo.
- ✅ Has hecho 3-5 ejercicios aplicados en el área de Fase 1.
- ✅ Puedes explicar verbalmente (sin mirar notas): acoplamiento, cohesión, SOLID, qué es un microservicio y cuándo NO usarlo.

### Para pasar de Fase 2 a Fase 3

- ✅ Todas las notas marcadas `[!]` de Fase 2 están `consolidadas`.
- ✅ `[[MOC - Microservicios]]`, `[[MOC - Datos y Persistencia]]` y `[[MOC - Resiliencia y Fallos]]` existen y son densos.
- ✅ SAA-C03 aprobada **o** en curso avanzado.
- ✅ Has hecho al menos 2-3 ejercicios de diseño de sistemas distribuidos (no solo de APIs).
- ✅ Puedes dibujar de memoria una arquitectura de microservicios con CAP, consistencia eventual y Saga sin consultar.

### Para considerar "dominio alcanzado" en Fase 3

- ✅ Todas las notas `[!]` de DDD y Event-Driven `consolidadas`.
- ✅ Has hecho un **Event Storming** completo de un dominio real (laboral o personal, por ejemplo [[WedPlan]]).
- ✅ Has diseñado y documentado mediante ADRs una arquitectura basada en DDD + Event-Driven.
- ✅ Puedes defender las decisiones en una revisión con otro arquitecto sin retroceder.

---

## Qué NO está en este roadmap

Decisiones conscientes de exclusión para mantener foco:

- **Frameworks específicos** (Spring, NestJS, .NET) — son herramientas, no arquitectura. Se aprenden por necesidad, no por estudio.
- **Lenguajes de programación** — idem.
- **Metodologías ágiles** (Scrum, Kanban) — son gestión, no arquitectura.
- **Frontend en profundidad** — tu trabajo lo cubre. En la bóveda solo lo que toca arquitectura de frontend (BFF, SSR vs CSR si aplica).
- **DevOps operativo** (Kubernetes, Terraform, CI/CD) — son importantes pero otro dominio. Lo que sí entra: Observabilidad (que cruza).
- **Machine Learning / IA** — fuera de alcance.
- **Otras nubes** (GCP, Azure) — una certificación es suficiente para el salto. Evitar dispersión.
- **Anti-patrones menores como notas sueltas** — `Respuesta desnuda`, `200 OK con errores en el cuerpo`, `Cliente con URLs hardcodeadas`, `Clave generada por el servidor`, `Operación no-idempotente`. Viven en `[[MOC - Anti-patrones]]` o dentro de la nota del patrón que los contrasta. No merecen nota propia hasta que haya motivo.
- **RFCs y fuentes como notas** — `RFC 9110`, `Roy Fielding Dissertation`, etc. Son fuentes, viven en el apartado "Fuentes" de las notas que los citan.
- **Siren y JSON:API como notas individuales** — cubiertos por `[[Formatos de hypermedia]]`. Si más adelante profundizas en uno concreto, se crea entonces.
- **Preflight request como nota** — vive dentro de `[[CORS]]` salvo que demuestre sustancia propia.

Si en el futuro decides abrir alguna de estas áreas, se añaden al roadmap. Pero por defecto no están.

---

## Registro de cambios

- **2026-04-18** — creación inicial del roadmap.
- **2026-04-19** — revisión post-cluster HTTP/REST:
    - Añadidas: `[[Last-Modified]]`, `[[Peticiones condicionales HTTP]]`, `[[Invalidación de caché]]`, `[[Richardson Maturity Model]]`, `[[Problem Details for HTTP APIs]]`, `[[JSON Patch]]`, `[[JSON Merge Patch]]`, `[[Formatos de hypermedia]]`, `[[HAL]]`, `[[RPC]]`, `[[SOAP]]`, `[[OpenAPI]]`, `[[Stateless]]`, `[[Soft delete vs hard delete]]`, `[[Lost update problem]]`, `[[CDN]]`.
    - Reorganizada Fase 1 > Comunicación y protocolos en sub-bloques (núcleo HTTP/REST, formatos, alternativas, documentación).
    - Nueva sección Fase 1 > Datos básicos.
    - Nueva sección Fase 2 > Infraestructura web.
    - Alias declarado en `[[Exactly-once delivery]]`.
    - Añadida sección de exclusiones explícitas.

---

## Notas finales

Este roadmap tiene ~205 entradas. Eso NO significa que necesites 205 notas consolidadas para saber arquitectura — muchas serán stubs breves, algunas se fusionarán con otras al madurar.

La meta no es completitud. La meta es que cuando alguien te pregunte sobre cualquiera de estos temas, tengas un lugar en la bóveda al que ir, aunque sea un stub que empezaste hace meses y ahora amplías.

**Si se hace demasiado grande psicológicamente**: empieza por las `[!]` de Fase 1. Son ~18 notas. Con eso ya estás sobradamente por encima del desarrollador medio.

Revisión recomendada de este roadmap: **trimestral**, o antes si se cierra un cluster grande (como acaba de ocurrir con HTTP/REST).

## Relacionado

- [[README]]
- [[MOC - APIs y Protocolos]]