# Novedades del creador de agentes

Cada versión explica qué trae y qué se puede aplicar a los agentes ya creados. El modo Actualizar lee este archivo.

Para quien mantiene el creador: al publicar una versión nueva, agrega una sección arriba con el mismo formato, cambia el número en `VERSION` y en los archivos `plugin.json` y `marketplace.json`. En «Para agentes existentes», escribe cada mejora como una instrucción que la IA pueda aplicar, con su explicación sencilla para la persona.

---

## 1.0.1 — 2026-12-08

Correcciones encontradas en las primeras pruebas (crear una familia de agentes y adoptar un agente hecho a mano).

- Familias: el árbol de carpetas lista la subcarpeta de `Contexto/` de cada ayudante y la carpeta de revisiones.
- Cada ayudante usa su propio archivo de pendientes, para que no se pisen.
- Nombre genérico unificado para la subcarpeta de trabajo: `<caso>`.
- Adoptar: el contenido real pasa a `AGENTS.md`, los originales se mueven al respaldo en vez de borrarse y se actualizan todas las menciones a nombres viejos.

### Para agentes existentes

- Si el agente es una familia y sus ayudantes comparten un solo `pendientes.md`: cambia en cada ayudante la ruta a `pendientes-<nombre-del-ayudante>.md`. Explicación para la persona: «Cada ayudante va a anotar sus dudas en su propio archivo, para que no se mezclen».

## 1.0.0 — 2026-12-08

Primera versión.

- Entrevista paso a paso en lenguaje sencillo.
- Tres formas de agente: único, familia y coordinador con ayudantes.
- Agentes de equipo en carpeta compartida de SharePoint u OneDrive.
- Conexiones con programas: búsqueda de conector oficial, revisión de código y aviso para los no oficiales.
- Agentes que trabajan solos cada cierto tiempo.
- Modos para agentes existentes: ampliar, mejorar, rediseñar, actualizar y adoptar.
- Ficha, historial, respaldos e índice «Mis agentes».

### Para agentes existentes

Nada: es la primera versión.
