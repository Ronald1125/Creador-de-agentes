# Novedades del creador de agentes

Cada versión explica qué trae y qué se puede aplicar a los agentes ya creados. El modo Actualizar lee este archivo.

Para quien mantiene el creador: al publicar una versión nueva, agrega una sección arriba con el mismo formato, cambia el número en `VERSION` y en los archivos `plugin.json` y `marketplace.json`. En «Para agentes existentes», escribe cada mejora como una instrucción que la IA pueda aplicar, con su explicación sencilla para la persona.

---

## 1.2.1 — 2026-12-09

- **Memoria más clara:** el agente propone qué anotar y lo guarda solo con el sí de la persona; anota sobre todo correcciones y decisiones que sirven para casos parecidos; no borra lo viejo cuando algo lo contradice, lo marca como reemplazado; sugiere convertir en reglas las lecciones que se repiten; propone resumir la memoria cuando crece; y cuando trabaja sin supervisión no escribe en ella, solo deja propuestas.
- **Autoría y licencia:** se agregan `LICENCIA.md` y `ACERCA_DE.md`. El creador se presenta como herramienta de PlannerApp y la ficha de cada agente indica con qué versión se creó.
- En los modos Mejorar y Actualizar, el creador revisa la memoria del agente y propone llevar a reglas las lecciones que se repiten.

### Para agentes existentes

- Reemplazar la sección «Memoria» de `AGENTS.md` por la versión nueva de la plantilla que corresponda (único, familia o coordinador), y el paso del flujo que dice «Anota en la memoria…» por «propón anotarlas». Explicación para la persona: «Desde ahora tu agente te va a preguntar antes de anotar algo en su memoria, y te va a sugerir convertir en reglas lo que se repite».
- Revisar la memoria actual: si hay lecciones repetidas, proponer llevarlas a `Contexto/` o a una receta.

## 1.2.0 — 2026-12-08

Lecciones del primer agente real creado con Codex («Facturas personales»), donde el trabajo diario quedó en un flujo de Power Automate que no lee la carpeta del agente.

- **Plano del agente antes de crear:** en lugar de repetir las respuestas, el creador muestra cómo va a funcionar el agente, quién hace cada parte, qué no puede hacer, qué se crea dentro y fuera de la computadora y qué queda sin resolver. No crea nada hasta que la persona lo aprueba; si pide cambios, ajusta y vuelve a mostrar el plano.
- **Proporcionalidad:** un agente sencillo, de una tarea y a pedido, sigue igual de simple. Las preguntas y piezas nuevas solo aparecen cuando aplican, y no se crean carpetas que nadie va a usar.
- **Quién hace el trabajo de rutina:** si algo debe correr solo, la persona elige entre la IA programada, una automatización sin IA o una mezcla, con lo que puede y no puede cada una.
- **Modo mixto con revisión programada:** la automatización hace la rutina y deja pendientes y un registro de cada ejecución; la IA revisa más tarde todo lo ocurrido desde su último punto de control (aunque haya pasado un fin de semana), detecta si la automatización no corrió, resuelve lo que puede y deja anotadas las decisiones que necesitan a la persona.
- **Puesta en marcha separada:** primero se crea solo la carpeta del agente; cada cosa externa (flujo, carpeta en la nube, tarea programada) se confirma por separado; la primera ejecución es de prueba y la primera ejecución real se pide aparte.
- **Dónde vive cada parte:** si una regla está copiada en una automatización, la ficha lo registra y el agente avisa que hay que cambiarla en los dos lados.
- **Cierre más claro:** qué quedó funcionando, qué falta y cómo se usa en el día a día.

### Para agentes existentes

- Si el agente tiene partes fuera de la carpeta (flujos, automatizaciones, tareas programadas) y la ficha no tiene la tabla «Dónde vive cada parte»: armarla con la persona y activar en `AGENTS.md` el bloque «Partes que viven fuera de esta carpeta». Explicación: «Tu agente tiene una parte que vive fuera de esta carpeta y no lee sus instrucciones. Voy a dejar anotado qué reglas están en cada lado para que no se desordenen».
- Si una automatización sin IA hace el trabajo de rutina y hay casos que no resuelve (por ejemplo, documentos sin formato fijo): ofrecer el modo mixto con revisión programada. Si la persona acepta, es un cambio en la automatización y se confirma por separado.
- Si hay carpetas o registros que nadie lee ni escribe: proponer moverlos al respaldo (no borrarlos).

## 1.1.0 — 2026-12-08

Documentos grandes: libros, manuales y normas.

- Detecta si un PDF tiene texto o es escaneado y, si hace falta, lo pasa por reconocimiento de texto (con permiso para instalar la herramienta).
- Guarda un texto de trabajo con marcas de página y crea una guía de consulta por documento: qué capítulo sirve para qué, dónde buscar cada tema y advertencias.
- Propone recetas a partir de los procedimientos del documento; solo se crean las que la persona aprueba, con su fuente (documento y páginas).
- Los números que salen de un documento escaneado se verifican contra la imagen de la página, no contra el texto reconocido.
- El agente lee primero la guía y luego solo las páginas que necesita, y cita documento y página.
- Pregunta si un documento con licencia se puede compartir con el equipo.

### Para agentes existentes

- Si el agente tiene en `Contexto/` documentos de más de unas 30 páginas sin guía: ofrece crear su guía y su texto de trabajo siguiendo `referencias/09-documentos-grandes.md` (pasos 2 a 7), y activar en `AGENTS.md` el bloque de guías. Explicación para la persona: «Tu agente tiene documentos largos. Puedo hacerle un índice para que vaya directo a las páginas que necesita, sin leer todo cada vez».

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
