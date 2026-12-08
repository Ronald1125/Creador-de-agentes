# Agentes que trabajan solos cada cierto tiempo

Lee esto si la persona respondió que el agente debe trabajar solo (por ejemplo, un informe cada lunes).

Un agente programado se diseña distinto: **nadie está ahí para responderle**. Todo lo que normalmente preguntaría debe estar resuelto en sus instrucciones.

## Preguntas extra

1. **Frecuencia y hora:** "¿Cada cuánto y a qué hora? Por ejemplo: todos los lunes a las 7 de la mañana."
2. **Qué hace si tiene una duda:** "Como no te puede preguntar, ¿qué hace con un caso que no tiene claro?" Sugiere: apartarlo, anotarlo y seguir con lo demás.
3. **Cómo avisa que terminó:** "¿Cómo te enteras de que terminó? Por correo, por Teams o dejando el resultado en la carpeta." Si es correo o Teams, necesita el conector correspondiente (ver `04-conectores.md`) y el envío debe ser **solo a la persona o a destinatarios fijos que ella definió**.
4. **Dónde corre:** "¿El agente necesita algo instalado en tu computadora, como un programa o archivos locales?"
   - Sí → la computadora debe estar encendida y con sesión iniciada a esa hora. Díselo claramente.
   - No (solo usa conectores en la nube) → puede correr en la nube si la herramienta lo permite.

## Qué agrega el creador a un agente programado

1. **`Registros/Procesados.md`**: lista de lo que ya procesó (por ejemplo, número de factura y fecha). El agente lo lee al empezar para no repetir trabajo.
2. **`Registros/Bitacora de ejecuciones.md`**: una entrada por ejecución con fecha y hora, qué hizo, qué apartó y por qué, errores y dónde dejó el resultado.
3. **Bloque "Modo sin supervisión"** en `AGENTS.md` (las plantillas lo traen; actívalo):
   - No preguntes: aplica la regla de dudas acordada.
   - No envíes, publiques ni borres nada fuera de lo definido.
   - Si falta algo indispensable (un conector no responde, no hay archivos), registra el problema en la bitácora, avisa por el medio acordado y termina sin inventar.
4. **Permisos limitados:** al programar la tarea, permite solo las herramientas que el agente necesita. Nunca uses modos que aprueban todo sin límite.
5. **Un mensaje fijo de arranque** guardado en la ficha, por ejemplo: "Ejecuta la orden «informe semanal» según AGENTS.md en modo sin supervisión."

## Cómo programarlo

Las opciones cambian con el tiempo. **Verifica con búsqueda web cuál está disponible hoy** en la herramienta de la persona y explícale la más sencilla:

- **Tareas programadas o automatizaciones de la aplicación** (Claude o la app de Codex), si existen en su versión. Es lo más fácil para alguien no técnico.
- **Programador de tareas de Windows** (o `cron`/`launchd` en Mac): ejecuta Claude Code o Codex en modo no interactivo dentro de la carpeta del agente, con el mensaje fijo de arranque y solo los permisos necesarios. Verifica la sintaxis actual del modo no interactivo antes de escribir el comando.

Haz una ejecución de prueba completa (sin esperar a la hora programada) y revisa la bitácora con la persona.

## Registrar

En la ficha: frecuencia, hora, dónde corre, cómo avisa, regla de dudas, mensaje fijo de arranque y método de programación usado.
