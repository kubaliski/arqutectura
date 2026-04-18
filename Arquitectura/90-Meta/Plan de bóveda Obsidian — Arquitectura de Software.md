> Enfoque Zettelkasten: notas atómicas, pocas carpetas, los enlaces y tags son la estructura real.

---

## 1. Principios de diseño

Antes de la estructura, estos son los principios que guían todo lo demás. Si alguna decisión futura entra en conflicto con uno de estos, gana el principio:

1. **Una nota = una idea.** Si al escribir una nota sientes que estás explicando dos cosas, divide. Mejor diez notas pequeñas bien enlazadas que una mega-nota.
2. **El título es el concepto.** Nada de `2025-11-microservicios-final.md`. El nombre del archivo **es** la idea: `Microservicio.md`, `CQRS.md`, `Idempotencia.md`. Así los `[[wikilinks]]` fluyen naturalmente al escribir prosa.
3. **Los enlaces importan más que las carpetas.** Una carpeta es una decisión de "dónde vive esto". Un enlace es una decisión de "qué tiene que ver esto con aquello". Lo segundo es lo que te hace arquitecto.
4. **Cada nota debe poder vivir sola, pero apuntar hacia fuera.** Al final de cada nota: "relacionado con", "véase también", "contrasta con".
5. **Lo inacabado es normal.** Una nota puede empezar siendo tres líneas. Se marcará como `#stub` y madurará con el tiempo. No esperes a "saberlo bien" para escribirla.

---

## 2. Estructura de carpetas

Zettelkasten puro usa una sola carpeta gigante. Yo te recomiendo una versión mínima con separación por **tipo de nota**, no por temática. La temática la resuelven los enlaces y tags.

```
📁 ArchVault/
├── 📄 README.md                      ← punto de entrada, explica convenciones
├── 📁 00-Inbox/                      ← notas recién capturadas sin pulir
├── 📁 10-Notes/                      ← el corazón: todas las notas atómicas
├── 📁 20-MOCs/                       ← Maps of Content (índices temáticos)
├── 📁 30-ADRs/                       ← decisiones arquitectónicas (formato propio)
├── 📁 40-Questions/                  ← preguntas abiertas, dudas sin resolver
├── 📁 90-Meta/                       ← plantillas, convenciones, este plan
│   ├── 📁 Templates/
│   └── 📁 Attachments/               ← imágenes, diagramas exportados
└── 📁 99-Archive/                    ← notas obsoletas o reemplazadas
```

### ¿Por qué así?

- **Todo lo sustantivo vive en `10-Notes/`** sin subcarpetas. Conceptos, patrones, principios, anti-patrones: todos juntos. El tag y los enlaces los diferencian.
- **Prefijos numéricos** fuerzan orden alfabético estable en la barra lateral de Obsidian.
- **`00-Inbox/`** es tu zona de captura rápida. Cuando se te ocurra algo y no quieras pararte a clasificarlo, va aquí. Revisas el Inbox cada 1–2 semanas.
- **`20-MOCs/`** separa los índices del contenido. Un MOC es una nota cuyo único trabajo es enlazar a otras (ver sección 5).
- **`30-ADRs/`** los separo porque tienen un formato muy distinto y numeración propia (`ADR-001-uso-de-event-sourcing.md`).
- **`99-Archive/`** en vez de borrar. En una "biblia" personal, saber qué creíste antes es valioso.

---

## 3. Tipos de nota y convenciones de nombrado

Todas las notas atómicas van a `10-Notes/` con el nombre del concepto. El **tipo** se distingue por un tag de primera línea y por la plantilla usada.

|Tipo|Ejemplo de nombre|Tag primario|
|---|---|---|
|Concepto|`Microservicio.md`|`#tipo/concepto`|
|Patrón|`CQRS.md`, `Saga.md`|`#tipo/patron`|
|Anti-patrón|`Distributed Monolith.md`|`#tipo/antipatron`|
|Principio|`SOLID.md`, `12-Factor App.md`|`#tipo/principio`|
|Táctica|`Circuit Breaker.md`|`#tipo/tactica`|
|Estilo|`Event-Driven Architecture.md`|`#tipo/estilo`|
|Trade-off|`Consistencia vs Disponibilidad.md`|`#tipo/tradeoff`|
|ADR|`ADR-001-event-sourcing.md`|`#tipo/adr`|
|Pregunta|`¿Cuándo usar saga vs 2PC?.md`|`#tipo/pregunta`|
|MOC|`MOC - Microservicios.md`|`#tipo/moc`|

### Reglas de nombrado

- **Español o inglés, pero consistente.** Mi recomendación: **inglés para términos técnicos establecidos** (`CQRS`, `Saga`, `Circuit Breaker`) y **español para conceptos y explicaciones** (`Consistencia Eventual`, `Idempotencia`). Así hablas el idioma de la industria sin renunciar a pensar en el tuyo.
- Sin fecha en el nombre. Sin versión. Sin guiones bajos si puedes evitarlos. Espacios están bien en Obsidian.
- Si hay ambigüedad, desambigua entre paréntesis: `Proxy (patrón).md` vs `Proxy (red).md`.

---

## 4. Sistema de tags

Los tags son una dimensión ortogonal a los enlaces. Úsalos para **filtrar**, no para navegar.

### Taxonomía propuesta

```
#tipo/         → concepto | patron | antipatron | principio | tactica | estilo | tradeoff | adr | pregunta | moc
#nivel/        → basico | intermedio | avanzado
#dominio/      → microservicios | datos | seguridad | frontend | cloud | integracion | observabilidad
#estado/       → stub | en-progreso | consolidada | revisar
#fuente/       → libro | curso | charla | experiencia-propia | aws-docs
```

**Nota importante:** en Obsidian los tags anidados (`#tipo/concepto`) funcionan jerárquicamente — filtrar por `#tipo` te da todos los hijos.

### Reglas

- Máximo 4-5 tags por nota. Si necesitas más, quizá la nota no sea atómica.
- `#estado/stub` al crear, sube a `#estado/consolidada` cuando la relees y la ves sólida.

---

## 5. MOCs (Maps of Content)

Un MOC es una nota-índice que organiza otras notas por un eje temático. No contiene explicaciones: **solo enlaces con contexto breve**.

### Cuándo crear un MOC

- Cuando tengas **5+ notas** sobre un tema y sientas que cuesta navegarlas.
- Cuando quieras una vista "docente" de un área (lo que le explicarías a alguien que empieza).
- Cuando vayas a estudiar una certificación (`MOC - AWS SAA-C03.md`).

### MOCs de arranque sugeridos

- `MOC - Arquitectura de Software (root)` ← punto de entrada desde README
- `MOC - Microservicios`
- `MOC - Patrones de Integración`
- `MOC - Datos y Persistencia`
- `MOC - Resiliencia y Fallos`
- `MOC - AWS Well-Architected`
- `MOC - DDD`

El `MOC root` enlaza a los demás MOCs y funciona como tu mapa general.

---

## 6. Estrategia de enlaces

Esto es lo que convierte la bóveda en una biblia viva en vez de un wiki muerto.

### Tipos de enlace

1. **Enlaces en el cuerpo (inline).** Cuando menciones un concepto, enlázalo: "El patrón [[CQRS]] se apoya fuertemente en [[Event Sourcing]] aunque no lo requiere."
2. **Sección "Relacionado" al final.** Siempre. Aunque solo tenga un enlace.
3. **Enlaces de contraste.** "Contrasta con [[Monolito]]". Los opuestos enseñan tanto como las similitudes.
4. **Enlaces "véase también".** Para conceptos tangentes que no entran en la definición pero son útiles.

### Backlinks: aprende a leerlos

El panel de **backlinks** de Obsidian (a la derecha) te muestra qué notas apuntan a la actual. Esto es oro: al abrir `Idempotencia.md` verás que te lleva desde `Reintentos`, desde `Saga`, desde `API REST`. Esos backlinks te dicen **en qué contextos importa** el concepto — a veces más útil que la propia definición.

---

## 7. Plantillas

Guárdalas en `90-Meta/Templates/`. Configura el plugin **Templates** (core) o **Templater** (comunidad, más potente) para insertarlas con atajos.

### 7.1 Plantilla — Concepto

```markdown
---
tags: [tipo/concepto, estado/stub, nivel/basico, dominio/]
aliases: []
---

# {{title}}

## Definición
Una o dos frases. Sin ejemplos aquí.

## Por qué existe
Qué problema resuelve, qué dolor motiva su aparición.

## Características clave
- …
- …

## Ejemplo mínimo
Un ejemplo lo más concreto y pequeño posible.

## Cuándo usarlo / cuándo no
**Usa cuando:** …
**Evita cuando:** …

## Trade-offs
…

## Relacionado
- [[...]]
- Contrasta con [[...]]
- Véase también [[...]]

## Fuentes
- …
```

### 7.2 Plantilla — Patrón

```markdown
---
tags: [tipo/patron, estado/stub, dominio/]
aliases: []
categoria: "creacional | estructural | comportamiento | integracion | datos | resiliencia"
---

# {{title}}

## Intención
Una frase: qué resuelve.

## Problema
El contexto donde aparece el dolor.

## Solución
Cómo lo resuelve el patrón, en prosa.

## Estructura
Diagrama o descripción de componentes.

## Consecuencias
**Beneficios:**
- …
**Costes:**
- …

## Cuándo aplicarlo
…

## Anti-patrones adyacentes
- [[...]]

## Implementación (notas prácticas)
…

## Relacionado
- Se combina con [[...]]
- Contrasta con [[...]]

## Fuentes
- …
```

### 7.3 Plantilla — ADR

```markdown
---
tags: [tipo/adr, estado/propuesto]
adr_id: ADR-XXX
fecha: {{date:YYYY-MM-DD}}
estado: "propuesto | aceptado | rechazado | reemplazado"
reemplaza: ""
reemplazado_por: ""
---

# ADR-XXX — {{title}}

## Contexto
Qué situación estamos viviendo. Fuerzas en juego.

## Decisión
Qué decidimos hacer.

## Alternativas consideradas
- **Opción A:** … → descartada porque …
- **Opción B:** … → descartada porque …

## Consecuencias
**Positivas:** …
**Negativas:** …
**Riesgos:** …

## Relacionado
- [[...]]
```

### 7.4 Plantilla — Pregunta abierta

```markdown
---
tags: [tipo/pregunta, estado/abierta]
---

# {{title}}

## Contexto
De dónde surge la pregunta.

## Hipótesis actuales
- …

## Lo que he investigado
- …

## Pendiente
- …

## Relacionado
- [[...]]
```

---

## 8. Flujo de trabajo diario

La bóveda no sirve si no la usas. Este es el ciclo que recomiendo:

1. **Captura (cualquier momento).** Algo te llama la atención en una charla, un PR, un libro. Abres Obsidian, `00-Inbox/`, título tentativo, 2-3 líneas. No pulas.
2. **Procesado (semanal, 20-30 min).** Revisas el Inbox. Cada nota: ¿es un concepto nuevo? ¿Amplía uno existente? La mueves a `10-Notes/`, le pones plantilla, tags, al menos 2 enlaces salientes.
3. **Consolidación (mensual).** Filtras por `#estado/stub`. Eliges 3-5 y las haces crecer hasta `#estado/consolidada`. Añades ejemplos propios.
4. **Mapeo (trimestral).** ¿Qué MOCs faltan? ¿Qué temas están huérfanos? Actualiza el MOC root.

---

## 9. Plan de arranque (primeras 2 semanas)

Para que no te bloquees con el síndrome de la página en blanco:

**Día 1 — Crear estructura de carpetas, plantillas y README.**

**Semana 1 — Notas de arranque (≈15 notas stub):**

Conceptos núcleo:

- `Microservicio`, `Monolito`, `Monolito Modular`, `API`, `Escalabilidad`, `Acoplamiento`, `Cohesión`, `Idempotencia`, `Consistencia Eventual`, `CAP Theorem`

Patrones núcleo:

- `CQRS`, `Event Sourcing`, `Saga`, `Circuit Breaker`, `API Gateway`

No hace falta que estén completos. Título + 2 frases + 2 enlaces + tag `#estado/stub`.

**Semana 2 — Primer MOC + primer ADR.**

- `MOC - Microservicios` enlazando lo anterior.
- Un ADR real de tu trabajo actual (ej: la decisión de algún patrón en el pipeline de migración GitHub→Bitbucket). Los ADRs retrospectivos de proyectos reales son los más formativos.

---

## 10. Plugins recomendados

De los que realmente mueven la aguja para este caso de uso:

- **Templater** — plantillas dinámicas con fecha, título, prompts.
- **Dataview** — queries sobre frontmatter. Ej: `lista de todas las notas con #estado/stub ordenadas por fecha`. Clave para el procesado semanal.
- **Excalidraw** — diagramas a mano alzada. Imprescindible para arquitectura.
- **Git** — versiona la bóveda. En tu caso, perfecto para empujarla a tu Bitbucket personal o a un repo privado.
- **Obsidian Sync** (de pago) o **Syncthing** (gratis) — si quieres sincronizar entre equipos.

---

## 11. Errores típicos a evitar

- **Sobrecategorizar.** Crear 15 subcarpetas el día 1. No. Una carpeta de notas, los enlaces hacen el trabajo.
- **Notas-biblia.** Una nota de 4000 palabras sobre "Microservicios" que lo cubre todo. Rompe la atomicidad y nadie la mantiene. Divide.
- **Copiar-pegar sin procesar.** Si traes texto de un libro literal, es un extracto, no una nota. Escribe **con tus palabras**. Esa es toda la magia del método.
- **Perfeccionismo.** Publicar un stub de 3 líneas es mejor que no publicar nada. Ya madurará.
- **Olvidar los backlinks.** Revisa el panel cada vez que abras una nota. Ahí vive la mitad del conocimiento.

---

## 12. Cómo evoluciona esto

En 6 meses tendrás quizá 150-300 notas. En ese punto:

- El MOC root se convertirá en tu "tabla de contenidos" mental.
- Empezarás a ver que ciertas notas se citan desde muchos sitios: esas son tus **conceptos-ancla**. Inviértelas especialmente bien.
- Podrás escribir artículos, preparar charlas o estudiar certificaciones **a partir de la bóveda**, no al margen. Eso es cuando deja de ser un archivo y se vuelve infraestructura de pensamiento.

---

_Documento vivo. Este plan también debería vivir en `90-Meta/` y actualizarse cuando tu uso evolucione._