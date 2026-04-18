
Bóveda personal de arquitectura de software. Biblia de referencia construida de forma progresiva a partir de estudio, trabajo diario y lecturas.

Este documento es el punto de entrada. Describe la filosofía, la estructura, las convenciones y el flujo de trabajo. Si algo de lo que hay en la bóveda contradice este README, probablemente el README está desactualizado o la nota necesita revisión.

---

## Filosofía

La bóveda sigue un enfoque **Zettelkasten**: notas atómicas (una idea por nota), nombradas por el concepto, conectadas por enlaces. La organización emerge de los enlaces y tags, no de la jerarquía de carpetas.

Principios rectores:

1. **Una nota, una idea.** Si una nota explica dos cosas, se divide.
2. **El nombre del archivo es el concepto.** `CQRS.md`, no `2025-11-cqrs.md`.
3. **Los enlaces importan más que las carpetas.** Las carpetas solo separan por tipo de nota; las conexiones semánticas viven en los `[[wikilinks]]`.
4. **Cada nota puede vivir sola, pero apunta hacia fuera.** Siempre hay una sección `Relacionado` con enlaces a conceptos hermanos, opuestos o tangentes.
5. **Lo inacabado es normal.** Una nota de tres frases marcada como `stub` es válida. Madurará con el tiempo.

---

## Estructura de carpetas

```
ArchVault/
  README.md                      este documento
  00-Inbox/                      notas capturadas sin procesar
  10-Notes/                      notas atómicas consolidadas (concepto, patrón, principio...)
  20-MOCs/                       maps of content (índices temáticos)
  30-ADRs/                       architecture decision records
  40-Questions/                  preguntas abiertas, dudas sin resolver
  90-Meta/                       plantillas, dashboard, convenciones
    Templates/
    Attachments/
    Dashboard.md
  99-Archive/                    notas obsoletas o reemplazadas
```

Los prefijos numéricos fuerzan orden estable en la barra lateral. No significan nada más.

### Por qué no hay subcarpetas temáticas

Las subcarpetas por tema (`10-Notes/microservicios/`, `10-Notes/datos/`) crean un problema: cada nota pertenece en varios sitios a la vez. `Idempotencia` es de protocolos, de datos, de integración... Ponerla solo en uno miente. La taxonomía va por tags (`dominio/protocolos`, `dominio/datos`), no por carpetas.

---

## Tipos de nota

Todas las notas sustantivas viven en `10-Notes/`, excepto MOCs, ADRs y preguntas (que tienen carpeta propia por tener formato distinto). El tipo se distingue por el tag `tipo/` del frontmatter.

|Tipo|Tag|Ejemplo|
|---|---|---|
|Concepto|`tipo/concepto`|`Microservicio.md`|
|Patrón|`tipo/patron`|`CQRS.md`, `Saga.md`|
|Anti-patrón|`tipo/antipatron`|`Distributed Monolith.md`|
|Principio|`tipo/principio`|`SOLID.md`|
|Táctica|`tipo/tactica`|`Circuit Breaker.md`|
|Estilo|`tipo/estilo`|`Event-Driven Architecture.md`|
|Trade-off|`tipo/tradeoff`|`Consistencia vs Disponibilidad.md`|
|ADR|`tipo/adr`|`ADR-001 - Event Sourcing.md`|
|Pregunta|`tipo/pregunta`|`¿Cuándo saga vs 2PC?.md`|
|MOC|`tipo/moc`|`MOC - Microservicios.md`|

---

## Convenciones de nombrado

- **Inglés para términos técnicos establecidos** (`CQRS`, `Saga`, `Circuit Breaker`, `Event Sourcing`).
- **Español para conceptos explicativos** (`Idempotencia`, `Consistencia Eventual`, `Acoplamiento`).
- Sin fecha en el nombre. Sin versión. Sin guiones bajos si se pueden evitar (espacios funcionan bien en Obsidian).
- Si hay ambigüedad, desambiguar con paréntesis: `Proxy (patrón).md` vs `Proxy (red).md`.

---

## Sistema de tags

Los tags son una dimensión ortogonal a los enlaces. Sirven para filtrar, no para navegar (para navegar están los MOCs y el grafo).

Taxonomía:

```
tipo/         concepto | patron | antipatron | principio | tactica | estilo | tradeoff | adr | pregunta | moc
nivel/        basico | intermedio | avanzado
dominio/      fundamentos | protocolos | api-design | microservicios | datos | integracion |
              resiliencia | seguridad | observabilidad | cloud | frontend
estado/       stub | en-progreso | consolidada | revisar | abierta (para preguntas)
fuente/       libro | curso | charla | experiencia-propia | aws-docs
```

Reglas:

- Máximo 4-5 tags por nota. Más suele ser síntoma de falta de atomicidad.
- Los tags se ponen **en el frontmatter YAML**, no como `#tags` inline en el cuerpo. Los queries de Dataview asumen frontmatter.
- Un dominio primario, máximo dos secundarios. Los fundamentos transversales van a `dominio/fundamentos`.

---

## Ciclo de vida de una nota

```
stub  →  en-progreso  →  consolidada  →  revisar
                              |
                              └→  archivada (si queda obsoleta)
```

- **stub** — recién creada, tiene título, 1-2 frases, 1-2 enlaces. Válida, no es basura, está en su infancia.
- **en-progreso** — la estás trabajando activamente en esta sesión o sesiones cercanas.
- **consolidada** — ha pasado el ritual de formalización. Es citable, fiable, remisible a otros.
- **revisar** — es consolidada pero han pasado ~4 meses o se ha aprendido algo que probablemente la afecta.
- **archivada** — queda obsoleta o reemplazada. Se mueve a `99-Archive/`.

### Ritual de formalización (de stub a consolidada)

1. Relectura en frío. No formalizar el mismo día que se escribió.
2. Pasar el filtro de atomicidad. ¿Una sola idea?
3. Comprobar las cuatro preguntas: qué es, por qué existe, cuándo aplicar, con qué contrasta.
4. Mínimo 3 enlaces salientes, idealmente 5-8.
5. Revisar backlinks. ¿Qué contexto revelan?
6. Revisar enlaces salientes rotos: crear stubs mínimos o eliminar.
7. Ajustar tags y cambiar `estado/stub` a `estado/consolidada`.
8. Añadir `fecha_consolidada: YYYY-MM-DD` al frontmatter.
9. Commit en git.

---

## Flujo de trabajo

### Captura rápida

Algo aparece en la cabeza durante el día (un término en una charla, una idea leyendo, una decisión del trabajo).

1. `Ctrl+N` sobre `00-Inbox/`.
2. Nombre del archivo = concepto. Enter.
3. Templater lanza prompt **"¿Qué tipo de nota?"**, se elige.
4. Se rellena estructura automáticamente.
5. Se escriben 2-3 frases y 1-2 enlaces. Se marca `estado/stub`.
6. Guardar. Seguir con la vida.

Coste: 30-60 segundos.

### Procesado del Inbox (semanal)

Una vez por semana, revisar el Inbox:

1. Abrir cada nota del Inbox.
2. Releer. ¿Tiene sentido? ¿Falta algo crítico?
3. Añadir 1-2 enlaces salientes adicionales si han surgido desde entonces.
4. Revisar tag `dominio/` y ajustarlo.
5. Si ya es sólida, cambiar a `estado/consolidada`.
6. Ejecutar hotkey `tpl-procesar-inbox` → la nota se mueve a su carpeta destino según el tag `tipo/`.

### Consolidación (quincenal)

Una vez cada dos semanas:

1. Abrir Dashboard (`90-Meta/Dashboard.md`).
2. Ver lista de notas en `stub`.
3. Escoger 2-3 y aplicar el ritual de formalización completo.

### Mapeo (trimestral)

Una vez cada tres meses:

1. Revisar los MOCs existentes. ¿Algún área ha crecido hasta pedir subdivisión?
2. Filtrar `estado/consolidada` con `fecha_consolidada` de hace más de 4 meses. Marcar las dudosas como `estado/revisar`.
3. Ver el grafo global. Detectar clusters huérfanos o conexiones débiles.

---

## Plantillas (Templater)

Las plantillas viven en `90-Meta/Templates/`. Están configuradas para dispararse automáticamente al crear notas en las carpetas de contenido.

- **tpl-nueva-nota** — plantilla maestra. Pregunta el tipo de nota y rellena estructura específica. Para ADRs, autonumera (`ADR-001`, `ADR-002`...) y renombra el archivo.
- **tpl-procesar-inbox** — script ejecutable con hotkey. Lee el tag `tipo/` de la nota actual y la mueve a su carpeta final.

Configuración en `90-Meta/Templates/README-templater.md`.

---

## Enlaces

### Regla general

- **Enlaces inline** en la prosa cuando se menciona el concepto: `El método [[POST]] no es idempotente por defecto.`
- **Sección `Relacionado`** al final de cada nota, siempre, aunque solo tenga un enlace.
- **Contrastes explícitos**: `Contrasta con [[Monolito]]`.
- **Véase también** para tangentes útiles.

### Sobre enlaces a secciones

Evitar `[[Nota#Sección|alias]]` salvo casos justificados (MOCs largos, resúmenes de libros). En una bóveda Zettelkasten, si un concepto es lo suficientemente importante para enlazarse, merece su propia nota atómica.

### Sobre enlaces rotos

Los `[[wikilinks]]` a notas inexistentes aparecen en gris. **Es deseable**: son la lista de notas pendientes de crear gratis. No se borran por pulcritud — se resuelven creando la nota o, si se decide no crearla, eliminando el enlace.

---

## MOCs (Maps of Content)

Un MOC es una nota-índice que agrupa enlaces a otras notas por un eje temático. **No explica, solo enlaza con contexto breve**.

Crear un MOC cuando:

- Hay 5+ notas sobre un tema y cuesta navegarlas.
- Se quiere una vista "docente" del área (para explicársela a alguien que empieza o para uno mismo al repasar).
- Se estudia una certificación o se prepara una charla.

Un MOC incluye siempre:

- Introducción breve y orden sugerido de lectura.
- Enlaces agrupados por sub-tema.
- Sección `Huecos detectados` con notas pendientes priorizadas.
- Sección `MOCs relacionados`.

---

## Dashboard

`90-Meta/Dashboard.md` — panel con queries Dataview que muestran el estado de la bóveda: resúmenes por tipo/dominio/estado, notas en `stub` esperando consolidar, conceptos-ancla, notas huérfanas, inbox pendiente, etc.

Revisar al menos una vez por semana antes del procesado.

---

## Errores a evitar

- **Sobrecategorizar desde el día uno.** Crear 15 subcarpetas antes de tener 20 notas. No.
- **Notas-biblia.** Una nota de 4000 palabras sobre "Microservicios" que lo cubre todo. Rompe atomicidad y nadie la mantiene. Dividir.
- **Copiar-pegar sin procesar.** Si se trae texto literal de un libro, es un extracto, no una nota. Escribir con palabras propias. Eso es toda la magia del método.
- **Perfeccionismo.** Un stub de tres líneas es mejor que nada escrito. Madurará.
- **Olvidar los backlinks.** Revisar el panel cada vez que se abra una nota consolidada. Ahí vive la mitad del conocimiento.
- **Acumular sin consolidar.** Crear notas es satisfactorio; consolidar es lo que convierte la bóveda en biblia. Ratio recomendado: cada 10 notas nuevas, 2 consolidaciones.
- **Etiquetar tags en el cuerpo en vez de en frontmatter.** Las queries de Dataview asumen frontmatter. Ser consistente.

---

## Stack técnico

- **Obsidian** como editor.
- **Templater** (community plugin) para plantillas dinámicas con lógica.
- **Dataview** (community plugin) para queries sobre frontmatter.
- **Git** para versionado (repositorio privado).
- **Excalidraw** (community plugin) para diagramas a mano alzada cuando se necesiten.

---

## Notas finales

Esta bóveda es un documento vivo. Las convenciones aquí descritas pueden y deben evolucionar con el uso. Si una regla deja de tener sentido, se actualiza este README antes de romperla en silencio.

La bóveda no sirve si no se usa. No hay métricas de éxito externas — el único criterio válido es si ayuda a pensar mejor, recordar lo que importa y tomar decisiones arquitectónicas con más contexto.