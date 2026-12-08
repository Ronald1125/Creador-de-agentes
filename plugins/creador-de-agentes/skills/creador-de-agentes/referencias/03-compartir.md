# Agentes de equipo: carpeta compartida

Lee esto si la persona respondió que el agente lo usará también su equipo.

## La idea

- El agente vive en una **carpeta compartida de SharePoint o OneDrive**.
- Cada miembro del equipo **sincroniza** esa carpeta en su computadora. Claude Code o Codex trabajan sobre la copia local, y OneDrive sube y baja los cambios solo.
- La conexión con Microsoft 365 (el conector o MCP de Microsoft 365 / SharePoint) se usa **para crear la carpeta en la nube y subir la estructura**, no para el trabajo diario. Trabajar archivo por archivo a través del conector es lento y caro.

## Qué va en la nube y qué queda en local

| En la carpeta compartida | Solo en la computadora de cada persona |
|---|---|
| `AGENTS.md`, `CLAUDE.md`, `Ayudantes/` | Memoria personal de cada usuario |
| `Contexto/` | Archivos temporales |
| `Recetas/` | |
| `Memoria/MEMORIA.md` (memoria compartida: lo que el agente aprende para todos) | |
| `_Creador/` | |
| Carpeta de resultados, **si el equipo debe verlos** | Resultados, si cada quien guarda los suyos |

**Memoria personal:** va en `Documentos/Mis agentes/Memoria personal/<Nombre del agente>.md` de cada persona, fuera de la carpeta compartida, para que no se sincronice. Ahí van preferencias de esa persona. La memoria compartida solo guarda reglas y correcciones que valen para todos.

**Pregunta para los resultados:** "¿Los resultados los tiene que ver todo tu equipo, o cada quien guarda los suyos?"
- Todo el equipo → la carpeta de resultados va dentro de la carpeta compartida.
- Cada quien → la carpeta de resultados va en `Documentos/Mis agentes/<Nombre del agente> - Resultados/` de cada persona, y `AGENTS.md` lo indica.

## Pasos

1. **Preguntar dónde comparte archivos el equipo:** "¿Dónde guarda tu equipo los archivos compartidos? Por ejemplo: un sitio de SharePoint, un canal de Teams o una carpeta de OneDrive." Pide el nombre del sitio o carpeta.
2. **Revisar si esa ubicación ya está sincronizada en esta computadora.** En Windows suele aparecer como una carpeta con el nombre de la empresa en el perfil del usuario (por ejemplo `C:\Users\<usuario>\<Empresa>\<Sitio> - Documentos`) o `OneDrive - <Empresa>`. Si está, crea el agente directamente ahí: OneDrive lo sube solo y no hace falta el conector.
3. **Si no está sincronizada, usar el conector de Microsoft 365:**
   - Verifica si está disponible en esta sesión (busca herramientas de SharePoint u OneDrive).
   - Si no está, explica en pasos sencillos cómo conectarlo en la herramienta que usa la persona (verifica la ruta de menú actual con búsqueda web) y espera.
   - Crea la carpeta del agente y sus subcarpetas en la ubicación indicada y sube los archivos del agente.
   - Después guía a la persona para sincronizarla: en SharePoint, abrir la carpeta y usar "Sincronizar" o "Agregar acceso directo a Mis archivos".
4. **Si no hay conector ni forma de crearla:** construye el agente en `Documentos/Mis agentes/<Nombre>` y da instrucciones sencillas para subir esa carpeta a SharePoint y sincronizarla.
5. **Compartir:** no compartas ni cambies permisos. Dile a la persona: "Para que tu equipo lo use, comparte la carpeta «<Nombre>» desde SharePoint con las personas que quieras. Cada una debe sincronizarla en su computadora."
6. **Conectores:** si el agente usa conexiones con programas, cada miembro debe instalarlas en su computadora. Deja la guía en `Contexto/Instalacion para el equipo.md` (ver `04-conectores.md`).

## Reglas extra en el AGENTS.md de un agente de equipo

Agrega a las reglas del agente (las plantillas ya tienen el bloque, actívalo):
- Antes de escribir en `Memoria/MEMORIA.md`, vuelve a leerla: otra persona pudo cambiarla.
- No guardes preferencias personales en la memoria compartida; van en la memoria personal.
- No modifiques `AGENTS.md`, `Ayudantes/`, `Contexto/` ni `Recetas/`; los cambios se hacen con el creador de agentes.
- Si ves un archivo con "(conflicto)" o el nombre de una computadora agregado, avisa a la persona: es un choque de sincronización.

## Registrar

En la ficha: uso "equipo", ubicación en la nube, si los resultados son compartidos o personales, y la fecha en que se creó la carpeta.
