<%*
// ============================================================
// PROCESAR DESDE INBOX
// Mueve la nota actual de 00-Inbox a su destino según el tipo.
// Uso: abrir una nota del Inbox, ejecutar esta plantilla.
// Vinculable a un hotkey para acceso rápido.
// ============================================================

const file = tp.file.find_tfile(tp.file.path(true));
if (!file) {
  new Notice("No se encontró el archivo actual.");
  return;
}

// Solo procesar si está en el Inbox
if (!file.path.startsWith("00-Inbox/")) {
  new Notice("Esta nota no está en 00-Inbox/. Nada que mover.");
  return;
}

// Leer el frontmatter para decidir destino
const cache = app.metadataCache.getFileCache(file);
const tags = cache?.frontmatter?.tags ?? [];

// Los tags pueden venir como array o como string
const tagsNorm = Array.isArray(tags) ? tags : [tags].filter(Boolean);
const tagStr = tagsNorm.join(" ").toLowerCase();

let destino = "10-Notes";
if (tagStr.includes("tipo/adr")) {
  destino = "30-ADRs";
} else if (tagStr.includes("tipo/moc")) {
  destino = "20-MOCs";
} else if (tagStr.includes("tipo/pregunta")) {
  destino = "40-Questions";
}

const nuevaRuta = `${destino}/${file.basename}`;
await tp.file.move(nuevaRuta);
new Notice(`Movida a ${destino}/`);
%>