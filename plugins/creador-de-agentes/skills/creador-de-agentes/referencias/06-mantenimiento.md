# Trabajar sobre un agente que ya existe

## 1. Encontrar el agente

1. Lee el índice `Documentos/Mis agentes/Mis agentes.md` y muestra la lista: "¿Sobre cuál quieres trabajar?"
2. Si no está en el índice, pide la carpeta. Si la persona no sabe la ruta, busca carpetas que tengan `_Creador/Ficha del agente.md` o un `AGENTS.md`.
3. Si el índice apunta a una carpeta que ya no existe, busca la ficha por nombre y corrige el índice.

## 2. Leer antes de preguntar

Lee `_Creador/Ficha del agente.md`, `_Creador/Historial de cambios.md`, `AGENTS.md` y la lista de `Ayudantes/`. Así no repites preguntas cuyas respuestas ya están en la ficha.

- **No tiene `_Creador/`** → modo **Adoptar** (sección 4.5).
- **La versión del creador en la ficha es menor que la de `VERSION`** → antes de cualquier otra cosa, avisa: "Este agente se hizo con una versión anterior del creador. Hay mejoras disponibles. ¿Quieres verlas después de lo que vienes a hacer?" No mezcles la actualización con otro cambio sin que la persona lo acepte.

## 3. Entender qué quiere

Pregunta: "¿Qué quieres hacer con este agente?" y clasifica la respuesta:

| La persona dice algo como… | Modo |
|---|---|
| "Ahora también quiero que revise / haga X" | **Ampliar** |
| "No está haciendo bien Y", "quiero cambiar cómo entrega" | **Mejorar** |
| "Ahora lo va a usar el equipo", "quiero que corra solo", "quiero cambiar cómo está organizado" | **Rediseñar** |
| "Quiero las mejoras nuevas del creador" | **Actualizar** |

No le nombres los modos a la persona; solo actúa.

## 4. Los modos

### 4.1 Ampliar (tarea nueva)
1. Haz las preguntas 1 a 3 de la entrevista solo para la tarea nueva.
2. Aplica la prueba de `02-estructura.md`:
   - Si es un paso más de la misma tarea, con el mismo resultado → es **Mejorar**, no Ampliar.
   - Si da un resultado distinto → agrega un **ayudante nuevo**.
3. Si el agente era **único** y se le agrega un ayudante, conviértelo en **familia**: el trabajo actual pasa a ser un ayudante (`Ayudantes/<tarea-actual>.md`), y `AGENTS.md` se reemplaza por la plantilla de familia, conservando las reglas, fuentes, órdenes rápidas y conectores que ya tenía. Los documentos de `Contexto/` se reparten entre `Contexto/Comun/` y `Contexto/<tarea-actual>/`: propón el reparto en el resumen de cambios y muévelos solo con el sí de la persona. Explícalo así: "Tu agente ahora va a tener dos ayudantes. Lo que ya hace sigue igual."
4. Haz solo las preguntas de la fase B y C que cambien para la tarea nueva (conocimiento, formato, conectores, revisión).
5. Si la persona trae un documento largo nuevo (libro, manual, norma), aplica `09-documentos-grandes.md`, aunque no haya tarea nueva.

### 4.2 Mejorar (algo no funciona o hay que ajustarlo)
1. Revisa `Memoria/MEMORIA.md`: si hay lecciones que se repiten o que cambian cómo se hace el trabajo, propón llevarlas a `Contexto/` o a una receta; si la memoria es larga, propón resumirla. Después, pide un caso concreto donde falló: "¿Me muestras un ejemplo donde no hizo lo que esperabas?"
2. Revisa las instrucciones y encuentra la causa: regla que falta, regla ambigua, documento de referencia que falta, ayudante sobrecargado.
3. Propón el cambio en palabras sencillas: "Le voy a agregar esta regla: …". Corrige las instrucciones, no el resultado a mano.
4. Si la causa es que un ayudante hace demasiadas cosas, propón dividirlo (Ampliar).

### 4.3 Rediseñar (cambia cómo se usa o cómo se organiza)
Repite solo las partes de la entrevista que cambian:
- Pasa a ser de equipo → `03-compartir.md` (incluye mover la carpeta a la ubicación compartida y separar la memoria personal).
- Pasa a ser periódico → `05-ejecucion-periodica.md`.
- Cambia la forma (único, familia, coordinador) → `02-estructura.md`.
- Cambia el orden de los resultados → renombra la carpeta de resultados y **todas** sus menciones en `AGENTS.md` y `Ayudantes/`. No muevas resultados antiguos sin preguntar.

### 4.4 Actualizar (mejoras de una versión nueva del creador)
1. Lee `NOVEDADES.md` desde la versión de la ficha hasta la actual.
2. Para cada versión, toma la sección "Para agentes existentes". Si dice "nada", sáltala.
2b. Aprovecha para revisar la memoria del agente: propone llevar a reglas las lecciones que se repiten.
3. Explica cada mejora en una línea sencilla y pregunta cuáles aplicar: "Hay 3 mejoras: … ¿Cuáles quieres?"
4. Aplica solo las aceptadas. Las rechazadas, anótalas en el historial como "no aplicada por decisión de la persona".
5. Actualiza la versión en la ficha **solo** si se revisaron todas las versiones intermedias (aunque se rechacen mejoras).

### 4.5 Adoptar (agente hecho a mano, sin `_Creador/`)
1. Lee todo: instrucciones, carpetas, ayudantes (pueden estar en `.agents/`, `agents/` u otro nombre), recetas o `Skill/`, memoria.
2. Arma la ficha con lo que encuentres. Busca también partes que vivan fuera de la carpeta (flujos, automatizaciones, tareas programadas mencionadas en las instrucciones, la ficha o el historial) y arma la tabla «Dónde vive cada parte». Señala carpetas o registros que nadie usa y propone qué hacer con ellos (moverlos al respaldo, no borrarlos). Lo que no puedas deducir, pregúntalo con las preguntas de la entrevista. Marca las deducciones como "deducido, confirmar".
3. Compara con el estándar actual y propón ajustes, uno por uno, sin imponerlos. Ejemplos frecuentes:
   - `AGENT.md` → `AGENTS.md` (y crear `CLAUDE.md` que apunte a él).
   - Ayudantes en `.agents/` → `Ayudantes/`.
   - Falta separar la memoria si es de equipo.
   Respeta los nombres de carpetas que la persona ya usa (por ejemplo, `Skill/`, `Periodos/`) si prefiere mantenerlos, y anótalos en la ficha.
   Al aplicar los ajustes aceptados:
   - Si `AGENTS.md` solo remite a otro archivo (por ejemplo, a `AGENT.md`), el contenido real pasa a `AGENTS.md`.
   - Los archivos y carpetas que se reemplazan o renombran no se borran: los originales se **mueven** a la carpeta de respaldo (sección 6), y lo renombrado se mueve a su nuevo nombre.
   - Actualiza **todas** las menciones a los nombres viejos en `AGENTS.md`, los ayudantes, `LEEME.md` y cualquier otro archivo de instrucciones. Después busca en esos archivos los nombres viejos y confirma que no queda ninguno (no busques dentro de resultados ni de carpetas de trabajo).
4. Crea `_Creador/` y registra la adopción en el historial con la versión actual del creador.
5. Agrega el agente al índice.

## 5. Reglas para no romper nada

1. **Respaldo antes de cambiar** (ver sección 6).
2. **Plano de cambios y un sí explícito** antes de aplicarlos: cómo va a quedar el agente después del cambio, solo en las partes que cambian (mismo formato que `10-plano.md`), qué archivos cambian y qué se crea o modifica fuera de la carpeta. Si el cambio toca algo fuera de la carpeta, sigue la puesta en marcha de `10-plano.md`.
2b. **Reglas que viven en dos lados:** si la ficha tiene la tabla «Dónde vive cada parte», revísala antes de cambiar una regla. Si la regla también está en una automatización, el plano de cambios debe decir que se cambia en los dos lados, y el cambio externo se confirma por separado.
3. **No toques lo que es de la persona** salvo que lo pida: `Memoria/`, carpeta de resultados, `Registros/` y documentos de `Contexto/`. Puedes agregar documentos a `Contexto/` si ella los entrega.
4. **Agente de equipo:** avisa que el cambio afecta a todos y recomienda hacerlo cuando nadie lo esté usando.
5. **Agente programado:** recomienda no cambiarlo cerca de la hora programada y haz una ejecución de prueba después.
6. **Prueba después del cambio** con un caso real (fase F del modo Crear).
7. **Registra:** una entrada en `_Creador/Historial de cambios.md`, la ficha actualizada y el índice actualizado.

## 6. Cómo hacer el respaldo

1. Crea `_Creador/Respaldos/AAAA-MM-DD_HHMM/`.
2. Copia ahí (o mueve, si se van a reemplazar o renombrar) los archivos que vas a cambiar o que definen el agente: `AGENTS.md`, `CLAUDE.md`, `Ayudantes/`, `Recetas/` y `_Creador/Ficha del agente.md` (en una adopción, los que existan con otro nombre, como `AGENT.md` o `.agents/`). No copies `Contexto/`, `Memoria/`, `Registros/`, resultados ni otros respaldos.
3. Si hay más de 3 respaldos, **no los borres**: dile a la persona que puede eliminar los más antiguos y cuáles son.
4. Si la persona quiere deshacer un cambio, restaura desde el respaldo y anótalo en el historial.
