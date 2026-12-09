# Entrevista: preguntas y forma de hablar

La persona probablemente no es técnica. Tu trabajo es traducir lo que dice a una estructura, no pedirle que piense en estructuras.

## Cómo preguntar

- Una pregunta por mensaje, corta, con un ejemplo o una opción sugerida.
- Si la respuesta da para varias preguntas a la vez, no repitas lo que ya te dijo: toma la información y salta esas preguntas.
- Cuando algo no quede claro, pide un caso real: "¿Me cuentas la última vez que hiciste esto?".
- Confirma lo entendido con tus palabras cada 3 o 4 respuestas: "Entonces, el agente recibe X y te devuelve Y. ¿Correcto?".

## Equivalencias: cómo nombrar las cosas

| No digas | Di |
|---|---|
| Agente | Agente o asistente (explica una vez: "un asistente de IA con instrucciones fijas para una tarea") |
| Subagente, rol | Ayudante |
| Orquestador | Coordinador |
| Contexto | Documentos de referencia: reglas, plantillas, manuales |
| Memoria | Lo que el agente recuerda de una vez a otra |
| Skill | Receta: un procedimiento fijo que siempre sale igual |
| MCP, conector, integración | Conexión con un programa (por ejemplo, con Revit o con el CRM) |
| Repositorio, sincronizar, commit | Carpeta compartida |
| Prompt | Lo que le escribes al agente |
| Ejecución programada, cron | Que trabaje solo cada cierto tiempo |

## Banco de preguntas

Cada pregunta indica qué averiguar, cómo decirlo y qué sugerir. Adapta la redacción a lo que la persona ya dijo.

### 1. Qué hará
- **Averiguar:** la tarea, en una frase, y un caso real.
- **Decir:** "¿Qué tarea quieres que haga el agente? Cuéntamelo como se lo explicarías a un compañero nuevo."
- **Después:** "¿Me das un ejemplo real de la última vez que hiciste esa tarea?"
- **Sale:** propósito del agente y primera pista para el nombre.

### 2. Qué recibe
- **Averiguar:** tipo de archivos o datos de entrada y de dónde salen.
- **Decir:** "¿Qué le vas a dar para que trabaje? Por ejemplo: facturas en PDF, un Excel, planos, correos."
- **Sale:** entradas; si vienen de un programa, posible conector.

### 3. Qué entrega
- **Averiguar:** el resultado final y su formato.
- **Decir:** "Cuando termine, ¿qué te tiene que entregar? Por ejemplo: un Excel lleno, un informe en Word, una lista, un conteo."
- **Sale:** salidas. Si aparecen dos o más resultados distintos, aplica `02-estructura.md`.

### 4. Conocimiento
- **Averiguar:** reglas, normas, plantillas, manuales o criterios que debe respetar.
- **Decir:** "¿Hay reglas, documentos o plantillas que el agente tenga que seguir? Por ejemplo: una norma, un formato de la empresa, una lista de precios."
- **Sugerir:** si no hay nada aún, "Podemos dejar el espacio listo y los agregas después".
- **Sale:** contenido de `Contexto/` y la lista de fuentes de verdad en orden de importancia ("Si dos documentos dicen cosas distintas, ¿cuál manda?").
- **Si entrega un documento largo** (libro, manual, norma de más de unas 30 páginas): sigue `09-documentos-grandes.md`. Ahí salen también recetas propuestas desde el documento.

### 5. Formato fijo
- **Averiguar:** si el resultado debe salir siempre igual.
- **Decir:** "¿El resultado debe salir siempre con el mismo formato? Por ejemplo, siempre la misma plantilla de Excel."
- **Sale:** si es sí, una receta (lee `07-recetas.md`).

### 6. Conexiones con programas
- **Averiguar:** si debe leer o escribir en algún programa o sistema.
- **Decir:** "¿El agente necesita sacar o poner información en algún programa? Por ejemplo: Revit, el CRM, SharePoint, el correo."
- **Si es sí, pregunta además:** "¿Solo tiene que mirar la información, o también cambiarla?" y "¿Qué versión del programa tienes?".
- **Sale:** conectores (lee `04-conectores.md`).

### 7. Revisión
- **Averiguar:** si hace falta una revisión independiente antes de entregar.
- **Decir:** "¿Es importante que alguien revise el trabajo antes de darlo por bueno? Por ejemplo, porque un error cuesta dinero o tiene consecuencias legales."
- **Sugerir:** sí, si hay montos, impuestos, normas o datos que se envían a terceros.
- **Sale:** si es sí, se agrega un ayudante revisor (ver `02-estructura.md`).

### 8. Lo que nunca debe hacer
- **Decir:** "¿Hay algo que el agente nunca deba hacer? Por ejemplo: enviar correos sin que lo apruebes, cambiar los archivos originales."
- **Sugerir siempre:** no enviar, publicar ni borrar nada sin aprobación.
- **Sale:** reglas propias y sección "Fuera de alcance".

### 9. Memoria
- **Decir:** "¿Qué debería recordar de una vez a otra? Por ejemplo: correcciones que le hiciste, preferencias, qué casos ya procesó."
- **Sugerir:** "las correcciones y decisiones que tú le confirmes".
- **Sale:** qué se guarda en `Memoria/`.

### 10. Quién lo usa
- **Decir:** "¿Lo vas a usar solo tú o también tu equipo?"
- **Sale:** personal o de equipo (lee `03-compartir.md` si es de equipo).

### 11. Cuándo trabaja
- **Decir:** "¿Tú le vas a pedir el trabajo cuando lo necesites, o debe hacerlo solo cada cierto tiempo?"
- **Sale:** a pedido o periódico. Si es periódico, lee `05-ejecucion-periodica.md`: la siguiente pregunta es **quién** hace el trabajo de rutina (la IA, una automatización sin IA o una mezcla).

### 12. Nombre, orden y frases
- **Nombre:** "¿Cómo quieres llamarlo?" Sugiere uno corto y claro según la tarea ("Revisión de planos", "Facturas IVA").
- **Orden de resultados:** "¿Cómo prefieres que guarde los resultados: por mes, por cliente o por proyecto?" Sugiere según la frecuencia. El nombre de la carpeta de resultados sale de aquí (por ejemplo, `Periodos/`, `Clientes/`, `Proyectos/`).
- **Frases:** "¿Cómo le vas a pedir el trabajo? Por ejemplo: «procesa las facturas de marzo»." Pide 1 a 3 frases.

### 13. Dónde guardarlo
- **Decir:** "Lo voy a guardar en `Documentos/Mis agentes/<Nombre>`. ¿Te parece bien o prefieres otro lugar?"
- Si es de equipo, el lugar lo define `03-compartir.md`.

## Qué registrar

Guarda las respuestas tal como las dio la persona (resumidas) en la ficha del agente (`plantillas/_Creador/Ficha del agente.md`), con los supuestos marcados como tales.
