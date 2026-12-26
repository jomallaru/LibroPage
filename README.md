# LibroPage (LectorFlow)

Aplicación web autocontenida (un solo archivo `index.html`, sin dependencias externas) para gestionar tu biblioteca personal y leer libros a tu ritmo con **lectura rápida RSVP tipo karaoke** y **visor editorial paginado**.

## Características principales

- **Soporte nativo 100% local (sin subir archivos a servidores):**
  - **PDF:** extracción nativa en JavaScript puro (`FlateDecode`, `ObjStm`, `TJ` kerning y tablas `ToUnicode CMap` para acentos y `ñ`).
  - **EPUB:** descompresión ZIP y lectura ordenada de capítulos XHTML desde el manifiesto OPF.
  - **TXT y Markdown:** detección automática UTF-8 / Windows-1252 y paginación que preserva saltos de párrafo.
- **Modo Lectura Rápida Karaoke (RSVP):**
  - Alineación **ORP** (Optimal Recognition Point) fija en el centro exacto sin saltos horizontales.
  - Control de velocidad de **60 a 1000 PPM**, arranque progresivo, pausas inteligentes por puntuación/párrafo y modo de **1, 2 o 3 palabras por destello**.
  - **Modo Enfoque** (`F`), ventana emergente sincronizada y atajos de teclado (`Espacio`, `←/→`, `↑/↓`, `R`, `F`, `Esc`).
- **Visor Editorial Paginado:**
  - Temas de lectura (*Papel*, *Blanco*, *Sepia*, *Noche*) y ajuste de tamaño de fuente (`A− / A+`).
  - Haz clic en cualquier párrafo para saltar directamente al modo Karaoke desde esa frase exacta.
- **Almacenamiento persistente en `IndexedDB`:**
  - Sin el límite de 5 MB de `localStorage`, con búsqueda, filtros, eliminación con botón **Deshacer** y exportación/importación de respaldos JSON.

## Uso

Abre [index.html](./index.html) directamente en cualquier navegador moderno o publícalo con **GitHub Pages** desde la rama `main`.
