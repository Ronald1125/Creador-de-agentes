# Recetas: cuando el resultado debe salir siempre igual

Una receta es un procedimiento fijo guardado dentro del agente, para que un trabajo repetitivo salga idéntico cada vez en lugar de que la IA lo improvise. Técnicamente es una skill (`SKILL.md`) dentro de la carpeta `Recetas/` del agente.

## Cuándo crear una receta

Crea una si se cumple al menos una de estas condiciones:
- El resultado debe salir siempre con el mismo formato o plantilla (un Excel con columnas fijas, una propuesta con el diseño de la empresa).
- Hay cálculos o transformaciones que deben hacerse exactamente igual (totales, impuestos, conversiones).
- La persona dice "siempre lo hago así, paso por paso".

No crees recetas para tareas que cambian cada vez o que requieren criterio.

Si la persona todavía no tiene claro el procedimiento, no la inventes: deja anotado en la ficha "receta pendiente" y explica que se crea después, cuando el agente haya hecho el trabajo un par de veces y la persona apruebe cómo quedó.

## Recetas sacadas de un documento

Si la persona entregó un libro, manual o norma, el creador puede proponer recetas a partir de sus procedimientos. Sigue el paso 5 de `09-documentos-grandes.md`: se proponen, la persona elige, cada receta cita documento y páginas, y se verifica contra esas páginas antes de darla por buena.

## Qué preguntar

1. "¿Tienes la plantilla o un ejemplo de cómo debe quedar el resultado?" Si la tiene, va a `Contexto/` (o a la carpeta de la receta si solo la usa ella).
2. "¿Cuáles son los pasos que haces siempre, en orden?"
3. "¿Hay cálculos o datos que siempre se revisan antes de entregar?"

## Cómo crearla

Usa `plantillas/Recetas/receta/SKILL.plantilla.md` y guárdala con el nombre `SKILL.md`. Crea una carpeta por receta: `Recetas/<nombre-de-la-receta>/SKILL.md` (nombre en minúsculas con guiones).

- `name`: el mismo nombre de la carpeta.
- `description`: qué hace y cuándo usarla, en una o dos frases.
- Pasos numerados, concretos y comprobables.
- Reglas con su motivo ("Redondea a dos decimales porque así lo exige la plantilla del Ministerio").
- Sin datos de un caso concreto: la receta sirve para todos los casos.
- `Fuente`: de dónde sale el procedimiento (la persona, o un documento con capítulo y páginas).
- Si se necesita un script para que el resultado sea exacto (por ejemplo, llenar un Excel), créalo en `Recetas/<nombre>/scripts/`, explícale a la persona qué hace y pruébalo con el caso real.

En el `AGENTS.md` del agente, la tabla de recetas debe indicar cuándo usar cada una.
