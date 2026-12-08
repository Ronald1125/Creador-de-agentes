# Decidir la estructura: un agente, una familia o un coordinador

## La regla

**Un agente (o un ayudante) hace una tarea con un solo resultado.**

Si la persona describe varias cosas, sepáralas. Ejemplo:
- "Contar los tomacorrientes de un plano" da un resultado: un conteo. Es una tarea.
- "Revisar que las alturas cumplan la norma" da otro resultado, con otras reglas. Es otra tarea, aunque use los mismos planos.

## La prueba

Después de las preguntas 1 a 3 de la entrevista, haz estas preguntas (con tus palabras, solo las que hagan falta):

1. **¿Cuántos resultados distintos hay?** "¿Qué te tiene que entregar al final?" Si hay dos o más resultados de naturaleza distinta (un conteo y un informe de cumplimiento), son tareas separadas.
2. **¿Usan reglas o conocimientos diferentes?** "¿Para cada parte se necesitan reglas distintas?" Si es así, van en ayudantes separados, cada uno con sus reglas.
3. **¿Una parte necesita el resultado de otra para empezar?** "¿Primero hay que hacer A para poder hacer B?" Si es así, van en cadena.
4. **¿Hace falta revisión independiente?** (pregunta 7 de la entrevista). Si es así, se agrega un ayudante revisor que nunca es el mismo que hizo el trabajo.

Señales de que hay más de una tarea: la persona usa "y además", "también", "después", "por otro lado"; describe verbos distintos (contar, revisar, redactar, enviar); o menciona resultados en formatos distintos.

Señales de que es una sola tarea con varios pasos: todos los pasos llevan al mismo resultado y usan las mismas reglas (por ejemplo: leer factura, extraer montos, llenar el Excel). Eso es **un agente**, no varios.

## Las tres formas

| Forma | Cuándo | Cómo se lo explicas a la persona |
|---|---|---|
| **Agente único** | Una tarea, un resultado | "Vamos a crear un asistente que hace X." |
| **Familia de agentes** | Varias tareas independientes sobre el mismo tema o las mismas entradas. Cada pedido de la persona va a una sola tarea | "Vamos a crear una carpeta «Planos» con dos ayudantes: uno que cuenta y otro que revisa alturas. Comparten los planos, pero cada uno hace lo suyo." |
| **Coordinador con ayudantes** | Tareas en cadena (el resultado de una alimenta a la otra) o trabajo que necesita revisión independiente | "Un ayudante hace el trabajo, otro lo revisa, y un coordinador junta todo y te entrega el resultado." |

Una familia y un coordinador pueden combinarse: una familia donde un ayudante necesita revisión. En ese caso usa la plantilla de familia y agrega el revisor solo para esa tarea.

Si dudas entre agente único y familia, empieza con agente único y dile a la persona que, cuando aparezca una tarea distinta, se agrega un ayudante sin rehacer nada.

## Familias que crecen

Cuando la persona vuelva con algo nuevo ("ahora también quiero que revise X en esos planos"), no lo metas dentro de un ayudante existente si da un resultado distinto. Agrega un ayudante nuevo a la familia (modo Ampliar en `06-mantenimiento.md`). Un ayudante sobrecargado con varias tareas es la causa más común de que un agente empiece a fallar.

## Cómo queda en carpetas

**Agente único**
```
<Nombre>/
├── AGENTS.md
├── CLAUDE.md
├── Contexto/
├── Recetas/          (solo si hay formato fijo)
├── Memoria/
├── <Resultados>/
└── _Creador/
```

**Familia de agentes**
```
<Tema>/
├── AGENTS.md         Recibe el pedido y lo pasa al ayudante correcto
├── CLAUDE.md
├── Ayudantes/
│   ├── <tarea-1>.md
│   └── <tarea-2>.md
├── Contexto/
│   ├── Comun/        Lo que usan todos
│   ├── <tarea-1>/    Reglas propias de cada tarea
│   └── <tarea-2>/
├── Recetas/
├── Memoria/
├── <Resultados>/
└── _Creador/
```

**Coordinador con ayudantes**
```
<Nombre>/
├── AGENTS.md         El coordinador: reparte, verifica y entrega
├── CLAUDE.md
├── Ayudantes/
│   ├── <ejecutor>.md
│   └── revisor.md    (si hay revisión)
├── Contexto/
├── Recetas/
├── Memoria/
├── <Resultados>/
└── _Creador/
```

Nombres de archivos de ayudantes: en minúsculas, con guiones, que digan la tarea (`contador-tomacorrientes.md`, `revisor-alturas.md`).

## Registrar la decisión

En la ficha, anota la forma elegida y por qué, en una o dos líneas. Por ejemplo: "Familia: contar tomacorrientes y revisar alturas dan resultados distintos y usan reglas distintas; comparten los planos."
