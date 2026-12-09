# Construir el agente

Construye solo después del "sí" de la persona al resumen.

## 1. Plantillas a usar

Todas están en `plantillas/` de esta skill. Cópialas a la carpeta del agente y llénalas ahí; nunca modifiques las originales.

| Archivo en la plantilla | Destino en el agente | Cuándo |
|---|---|---|
| `agente-unico/AGENTS.md` | `AGENTS.md` | Forma: agente único |
| `familia/AGENTS.md` | `AGENTS.md` | Forma: familia |
| `coordinador/AGENTS.md` | `AGENTS.md` | Forma: coordinador |
| `comun/CLAUDE.md` | `CLAUDE.md` | Siempre |
| `comun/Contexto/LEEME.md` | `Contexto/LEEME.md` | Siempre |
| `comun/Memoria/MEMORIA.md` | `Memoria/MEMORIA.md` | Siempre |
| `comun/Memoria personal.md` | `Documentos/Mis agentes/Memoria personal/<Nombre>.md` | Solo agentes de equipo |
| `Ayudantes/ayudante.md` | `Ayudantes/<tarea>.md` (uno por ayudante) | Familia y coordinador |
| `Ayudantes/revisor.md` | `Ayudantes/revisor.md` o `Ayudantes/revisor-<tarea>.md` | Si hay revisión independiente |
| `Recetas/receta/SKILL.plantilla.md` | `Recetas/<nombre>/SKILL.md` | Si hay formato fijo |
| `Registros/Procesados.md` | `Registros/Procesados.md` | Solo agentes programados |
| `Registros/Bitacora de ejecuciones.md` | `Registros/Bitacora de ejecuciones.md` | Solo agentes programados |
| `comun/Contexto/Guia de documento.md` | `Contexto/Guia - <documento>.md` (una por documento largo) | Si hay documentos largos (ver `09-documentos-grandes.md`) |
| `comun/Instalacion para el equipo.md` | `Contexto/Instalacion para el equipo.md` | Equipo + conectores |
| `_Creador/Ficha del agente.md` | `_Creador/Ficha del agente.md` | Siempre |
| `_Creador/Historial de cambios.md` | `_Creador/Historial de cambios.md` | Siempre |
| `_Creador/Revision de conectores.md` | `_Creador/Revision de conectores.md` | Si hay conectores |
| `Mis agentes.md` | `Documentos/Mis agentes/Mis agentes.md` | Si el índice no existe |

Antes de crear nada, verifica que en el destino no exista ya una carpeta con el nombre del agente. Si existe, no la sobrescribas: pregunta si es el mismo agente (entonces es modo Ampliar o Mejorar) o si se usa otro nombre.

Crea también la carpeta de resultados con el nombre acordado (por ejemplo `Periodos/`, `Clientes/`, `Proyectos/`) y, en familias, `Contexto/Comun/` y `Contexto/<tarea>/`.

## 2. Convenciones dentro de las plantillas

- `[COMPLETAR: …]`: reemplázalo con lo que dijo la persona. Si no aplica, borra la línea entera.
- `<!-- GUÍA: … -->`: instrucciones para ti. Léelas y bórralas.
- Bloques condicionales:
  - `<!-- SI EQUIPO -->` … `<!-- FIN SI EQUIPO -->`
  - `<!-- SI PERIODICO -->` … `<!-- FIN SI PERIODICO -->`
  - `<!-- SI CONECTORES -->` … `<!-- FIN SI CONECTORES -->`
  - `<!-- SI RECETAS -->` … `<!-- FIN SI RECETAS -->`
  - `<!-- SI REVISION -->` … `<!-- FIN SI REVISION -->`
  - `<!-- SI GUIAS -->` … `<!-- FIN SI GUIAS -->` (hay documentos largos con guía)

  Si la condición se cumple, deja el contenido y borra solo las marcas. Si no, borra todo el bloque, marcas incluidas. Algunas marcas están dentro de una misma línea: aplica la misma regla dentro de esa línea. Al terminar, renumera las listas que hayan quedado con saltos.
- `<Resultados>`: reemplázalo en **todos** los archivos por el nombre real de la carpeta de resultados. Si el agente es de equipo y cada persona guarda sus propios resultados, reemplázalo por `Documentos/Mis agentes/<Nombre> - Resultados` y, en el árbol de carpetas de `AGENTS.md`, quita esa línea y agrega una nota debajo del árbol: «Los resultados no están en esta carpeta: cada persona los guarda en `Documentos/Mis agentes/<Nombre> - Resultados/` de su computadora».
- `<Nombre>`: nombre del agente.

## 3. Cómo llenar

1. Escribe en imperativo y con frases comprobables ("Redondea a dos decimales", no "intenta ser preciso").
2. Usa las palabras de la persona para las reglas del negocio. No inventes reglas: si falta una, pregunta o anótala como supuesto en la ficha.
3. Mantén `AGENTS.md` por debajo de 150 líneas y cada ayudante por debajo de 60. El detalle largo va en `Contexto/`.
4. No copies datos reales de clientes o personas en las instrucciones.
5. Si la persona entregó documentos de referencia durante la entrevista, cópialos a `Contexto/` (en familias, a la subcarpeta correcta) y nómbralos en la sección de fuentes de verdad.

## 4. Registrar

1. **Ficha:** llena todas las secciones con las respuestas, decisiones y supuestos. Versión del creador = contenido de `VERSION`.
2. **Historial:** primera entrada "Creación" con la fecha y un resumen de una línea.
3. **Índice** `Documentos/Mis agentes/Mis agentes.md`: crea el archivo si no existe y agrega una fila (nombre, ruta, forma, uso, versión del creador, fecha). Si la persona es de un equipo, cada miembro tendrá su propio índice; el creador lo agrega cuando ese miembro lo llame por primera vez.

## 5. Lista de verificación (pásala completa antes de la prueba)

Revisa con búsqueda en los archivos, no de memoria:

- [ ] No queda ningún `[COMPLETAR`, `<!-- GUÍA`, `<!-- SI ` ni `<!-- FIN SI` en ningún archivo del agente.
- [ ] No queda ningún `<Resultados>` ni `<Nombre>` sin reemplazar. (`<caso>` y `<nombre>` sí pueden quedar: son nombres genéricos que el agente entiende.)
- [ ] En familias, cada ayudante tiene su subcarpeta en `Contexto/` y su propio archivo de pendientes.
- [ ] Todas las carpetas que menciona `AGENTS.md` existen, y todas las carpetas que existen están explicadas en `AGENTS.md`.
- [ ] Cada ayudante de `Ayudantes/` aparece en `AGENTS.md`, y cada ayudante que nombra `AGENTS.md` existe.
- [ ] Cada receta tiene `name` igual al nombre de su carpeta y una `description`.
- [ ] `CLAUDE.md` existe y apunta a `AGENTS.md`.
- [ ] Las frases de órdenes rápidas son las que dio la persona.
- [ ] No hay contraseñas, claves ni datos reales de clientes en las instrucciones.
- [ ] La ficha, el historial y el índice están actualizados.
- [ ] Si es de equipo: la memoria personal está fuera de la carpeta compartida y `AGENTS.md` indica su ruta.
- [ ] Si es programado: existen `Registros/`, el bloque "Modo sin supervisión" está activo y la ficha tiene el mensaje fijo de arranque.
- [ ] Si hay conectores: `_Creador/Revision de conectores.md` está lleno.
- [ ] Si hay documentos largos: cada uno tiene su texto de trabajo con marcas de página y su guía; el bloque de guías de `AGENTS.md` está activo; las recetas que salen de un documento tienen el campo Fuente con páginas y se verificaron contra esas páginas.

Si algo falla, corrígelo y vuelve a pasar la lista.
