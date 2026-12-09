# Trabajo que se hace solo cada cierto tiempo

Lee esto si la persona respondió que el trabajo debe hacerse solo (por ejemplo, cada mañana o cada lunes). Si el agente trabaja solo cuando la persona se lo pide, no lo leas: nada de esto aplica.

## La pregunta clave: ¿quién hace el trabajo de rutina?

No basta con saber cuándo. Hay que decidir **quién** lo hace, porque cambia todo lo demás. Explica las tres opciones en palabras sencillas y deja que la persona elija:

| Opción | Cómo funciona | Sirve para | Limitaciones |
|---|---|---|---|
| **1. La IA trabaja sola** | Una tarea programada de Claude o Codex abre el agente y hace el trabajo con sus instrucciones | Trabajo que necesita criterio: leer PDF, casos variados, redactar | Si corre en tu computadora, debe estar encendida a esa hora. Consume uso de tu plan de IA |
| **2. Una automatización sin IA** | Un flujo (Power Automate u otro) hace el trabajo con reglas fijas | Trabajo repetitivo y predecible: mover archivos, datos con formato fijo como XML | No entiende casos raros ni documentos sin formato fijo. **No lee la carpeta del agente**: las reglas se copian al flujo |
| **3. Mixto** | La automatización hace la rutina y, unas horas después, la IA revisa lo que quedó dudoso o sin resolver | Cuando la mayoría es predecible pero siempre hay excepciones | Hay dos partes que mantener; hay que dejar escrito qué regla vive en cada una |

Cómo sugerir:
- Si todo el trabajo necesita criterio → opción 1.
- Si todo es predecible y con formato fijo → opción 2, y di claramente qué queda sin cubrir.
- Si hay una parte predecible y otra que no (por ejemplo, XML y PDF) → opción 3.

Después de elegir, anota en el plano (ver `10-plano.md`) qué hace cada parte y qué no puede hacer.

## Preguntas que siempre aplican al trabajo programado

1. **Frecuencia y hora:** "¿Cada cuánto y a qué hora?"
2. **Qué hacer con una duda:** "Como nadie le puede preguntar en ese momento, ¿qué hace con un caso que no tiene claro?" Sugiere: apartarlo, anotarlo y seguir.
3. **Cómo te enteras:** "¿Cómo te avisa? Por correo, por Teams o dejando el resultado en una carpeta." Si es correo o Teams, necesita el conector correspondiente y solo se envía a destinatarios fijos que la persona definió.
4. **Dónde corre** (solo si interviene la IA): "¿El agente necesita algo de tu computadora, como un programa o archivos locales?" Si es así, la computadora debe estar encendida a esa hora.

## Opción 1: la IA trabaja sola

El creador agrega:
- `Registros/Procesados.md`: lo que ya procesó, para no repetir.
- `Registros/Bitacora de ejecuciones.md`: una entrada por ejecución.
- El bloque «Modo sin supervisión» de `AGENTS.md` (condición `PERIODICO`).
- Un mensaje fijo de arranque, guardado en la ficha.
- Permisos limitados a lo que el agente necesita; nunca modos que aprueban todo.

## Opción 2: automatización sin IA

- La carpeta del agente pasa a ser **el manual y el banco de pruebas** del flujo: instrucciones, reglas y memoria, para hacer pruebas y cambios con Claude o Codex. Díselo así a la persona.
- **No crees `Registros/Procesados.md` ni `Bitacora de ejecuciones.md`**: el flujo no los va a escribir. Su historial está en la herramienta de automatización.
- Activa el bloque `EXTERNO` de `AGENTS.md` y llena en la ficha la tabla «Dónde vive cada parte» (ver abajo).

## Opción 3: mixto, con revisión programada de la IA

### Cómo se reparte el trabajo

- **La automatización** hace la rutina a su hora (por ejemplo, 8:00). Lo que no puede resolver no lo descarta: lo deja en un lugar de **pendientes** que la IA pueda leer (una carpeta de SharePoint u OneDrive, o una lista).
- **La automatización deja un registro propio** de cada ejecución en un archivo o lista que la IA pueda leer: fecha y hora, cuántos procesó y cuántos dejó pendientes. Es el puente entre las dos partes. Sin ese registro la IA no puede saber si el flujo corrió.
- **La IA revisa** a una hora posterior (sugiere dos horas después de la automatización) con una tarea programada de Claude o Codex.

### Qué hace la revisión de la IA

1. Lee su **punto de control** (`Registros/Punto de control.md`): la fecha y hora hasta donde ya revisó.
2. Revisa **todo lo ocurrido desde ese punto**, no solo lo del día. Si la IA no corrió el fin de semana pero la automatización sí, la revisión del lunes cubre sábado, domingo y lunes.
3. Compara las ejecuciones esperadas de la automatización con su registro. Si falta alguna (por ejemplo, no hay registro del martes), lo anota y avisa: puede que el flujo esté apagado o fallando.
4. Revisa los pendientes y lo que la automatización hizo:
   - Lo que puede resolver con las reglas, lo resuelve y lo anota.
   - Lo que necesita una decisión de la persona, lo anota en `Registros/Decisiones pendientes.md` con lo necesario para decidir rápido, y no actúa.
5. Escribe una entrada en `Registros/Bitacora de ejecuciones.md`: periodo revisado, ejecuciones encontradas y faltantes, resueltos, decisiones pendientes y errores.
6. **Actualiza el punto de control solo si la revisión terminó bien.** Si falló a medias, deja el punto como estaba para que la próxima revisión repita ese periodo.
7. Avisa por el medio acordado solo si hay decisiones pendientes, ejecuciones faltantes o errores.

### Qué crea el creador en el caso mixto

- `Registros/Punto de control.md`, `Registros/Decisiones pendientes.md` y `Registros/Bitacora de ejecuciones.md`.
- Los bloques `EXTERNO` y `MIXTO` de `AGENTS.md`.
- En la ficha, la tabla «Dónde vive cada parte».

## Dónde vive cada parte (opciones 2 y 3)

Cuando una parte de la lógica vive fuera de la carpeta del agente, la ficha lleva una tabla así:

| Regla o parte | Dónde está | Si se cambia, cambiar también |
|---|---|---|
| Clasificar Gastos o Ingresos | Flujo «Facturas personales» (Power Automate) y `Recetas/archivar-facturas/` | Los dos |
| Revisar PDF y casos dudosos | Carpeta del agente (revisión programada) | — |

Y `AGENTS.md` avisa: si se cambia una regla de esa tabla, hay que cambiarla en todos los lugares indicados. El modo Mejorar revisa esta tabla antes de cualquier cambio.

## Cómo programar la IA

Las opciones cambian con el tiempo. **Verifica con búsqueda web cuál está disponible hoy** en la herramienta de la persona y explícale la más sencilla:

- **Tareas programadas o automatizaciones de la aplicación** (Claude o la app de Codex), si existen en su versión.
- **Programador de tareas de Windows** (o `cron`/`launchd` en Mac): ejecuta Claude Code o Codex en modo no interactivo dentro de la carpeta del agente, con el mensaje fijo de arranque y solo los permisos necesarios. Verifica la sintaxis actual antes de escribir el comando.

Programar es parte de la **puesta en marcha** (ver `10-plano.md`): se hace después de aprobar el plano, se confirma por separado y se prueba primero sin esperar a la hora programada.

## Registrar

En la ficha: opción elegida y por qué, frecuencia y hora de cada parte, dónde corre, cómo avisa, regla de dudas, mensaje fijo de arranque, método de programación y la tabla «Dónde vive cada parte» si aplica.
