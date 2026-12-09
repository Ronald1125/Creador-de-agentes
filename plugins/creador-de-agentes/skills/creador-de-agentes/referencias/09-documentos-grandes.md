# Documentos grandes: libros, manuales y normas

Lee esto cuando la persona entregue un documento largo para el agente: un libro técnico, un manual, una norma o un reglamento de más de unas 30 páginas, o varios documentos que juntos pasen de unas 100. También aplica en los modos Ampliar y Mejorar cuando llega un documento nuevo.

## La idea

- El **original se guarda intacto** en `Contexto/`.
- El agente **nunca lee el documento completo** para trabajar. Consulta una **guía** que le dice en qué páginas está cada tema, y lee solo esas páginas.
- Los procedimientos del documento que deben seguirse siempre igual se vuelven **recetas**, pero **solo los que la persona apruebe**.
- Las guías y las recetas **resumen y citan** (documento y página). No copian el texto del documento.

## Paso 1: preguntas

Una a la vez, como siempre:

1. "¿Qué es este documento y para qué lo va a usar el agente?" (por ejemplo: "es la norma eléctrica; la usa para revisar alturas").
2. "¿Aplica todo el documento o solo algunas partes?" Si la persona sabe qué capítulos importan, la guía se enfoca en ellos.
3. "Si este documento dice algo distinto de otro, ¿cuál manda?" Con esto se ordena la lista de fuentes de verdad.
4. Solo si el agente es de equipo: "¿Todos los de tu equipo pueden usar este documento? Algunos libros y normas se compran con licencia para una sola persona." Si la respuesta es no, el documento no va a la carpeta compartida: queda en la computadora de la persona, y el agente lo indica.

## Paso 2: revisar si el documento tiene texto

- **PDF:** revisa si tiene texto real, por ejemplo extrayendo el texto de unas páginas de muestra (inicio, medio y final). Si salen pocas o ninguna letra, es un **PDF escaneado** (imágenes de páginas).
- **Word, EPUB u otros formatos:** conviértelos a texto conservando los títulos.
- **PDF protegido** (con contraseña o con copia bloqueada): no intentes quitar la protección. Pide a la persona una versión que se pueda usar.

Si es escaneado, hay que pasarlo por un reconocimiento de texto (OCR):

1. Revisa si hay una herramienta de OCR disponible (por ejemplo, Tesseract u OCRmyPDF).
2. Si no la hay, explica y pide permiso antes de instalar: "Para leer este documento necesito instalar un programa gratuito de reconocimiento de texto. ¿Lo instalo?". Sigue las reglas de instalación de la skill.
3. Usa el idioma del documento (español: `spa`) y una resolución de al menos 300 dpi.
4. **Revisa la calidad:** mira la imagen de al menos 3 páginas con tablas o números y compárala con el texto obtenido. El OCR suele fallar en tablas, fórmulas, unidades y decimales: puede omitir un valor o cambiar «1,10 m» por «110m». Las páginas dudosas se anotan en la guía.
5. **Regla para los números:** todo valor, tabla, fórmula o unidad que pase a una receta o a un criterio del agente se toma de la **imagen de la página**, nunca solo del texto del OCR.

## Paso 3: texto de trabajo

Guarda el texto en `Contexto/_texto/<nombre del documento>.md` (en familias, dentro de la subcarpeta del ayudante que lo usa, o en `Contexto/Comun/_texto/` si lo usan todos). Usa nombres sin caracteres raros.

- Antes del texto de cada página, pon una marca con el número de página del PDF: `=== Página 12 ===`.
- Si el número impreso en la página es distinto del número del PDF, anota la diferencia en la guía ("página impresa = página del PDF − 14").
- No corrijas ni resumas el texto: es una copia de trabajo para buscar. El original sigue siendo la referencia.

## Paso 4: la guía

Crea `Contexto/Guia - <nombre del documento>.md` con la plantilla `plantillas/comun/Contexto/Guia de documento.md`. Para hacerla:

1. Lee primero el índice o la tabla de contenido del documento.
2. Recorre el documento por partes (de 20 a 30 páginas por vez), empezando por los capítulos que la persona dijo que importan, y llena la guía a medida que avanzas. No intentes leerlo todo de una vez.
3. Para cada capítulo útil: páginas, de qué trata en una línea y qué ayudante lo usa.
4. Arma la tabla "Dónde buscar cada tema" con los temas que el agente va a necesitar según su tarea (los que salieron en la entrevista).
5. Señala dónde están las tablas, fórmulas y criterios importantes. No los copies: indica la página.
6. Anota advertencias: páginas con OCR dudoso, partes que contradicen a otro documento, ediciones o fechas que conviene confirmar.

## Paso 5: proponer recetas

Mientras haces la guía, identifica los procedimientos que sirven para la tarea del agente: métodos de cálculo, secuencias de verificación, listas de control, tablas de decisión.

Preséntalos a la persona en una lista corta, en lenguaje sencillo:

> Encontré estos procedimientos en el documento que le pueden servir al agente:
> 1. Cálculo de la carga por circuito (cap. 4, págs. 88-92)
> 2. Verificación de alturas de montaje (cap. 7, págs. 140-143)
> 3. …
>
> ¿Cuáles quieres que el agente siga siempre igual? Los que no elijas igual quedan en la guía para consulta.

Para cada uno que la persona apruebe:

1. Crea la receta con `plantillas/Recetas/receta/SKILL.plantilla.md` (ver `07-recetas.md`), con el campo **Fuente** lleno: documento, capítulo y páginas.
2. Escribe los pasos con tus palabras. No copies párrafos. Una cita textual solo si la redacción exacta importa (por ejemplo, una definición de la norma), corta y con su página.
3. Si el procedimiento usa una tabla grande, no la copies: indica la página y que el agente la consulte en el texto de trabajo. Si solo necesita unos pocos valores, puedes incluirlos citando la página.
4. **Verifica la receta contra las páginas**: vuelve a leer las páginas citadas y comprueba cada paso, valor y unidad. Si el documento pasó por OCR, compara con la **imagen** de cada página citada, no con el texto. Si encuentras diferencias, usa el valor de la imagen y anota en las advertencias de la guía qué leyó mal el OCR y en qué página.
5. Muéstrale a la persona un resumen de la receta y pide confirmación.
6. Anota la receta en la sección "Procedimientos" de la guía.

## Paso 6: instrucciones del agente

- Agrega el documento a la lista de fuentes de verdad de `AGENTS.md` en el orden que dijo la persona.
- Activa el bloque `<!-- SI GUIAS -->` de `AGENTS.md`: el agente lee la guía primero, después solo las páginas indicadas, y cita documento y página en lo que entrega.
- Si el agente es de equipo y el documento no se puede compartir, indica en `AGENTS.md` dónde lo tiene la persona y que, si otro miembro no lo tiene, el agente debe avisar en lugar de trabajar sin él.

## Paso 7: registrar

En la ficha, sección "Documentos grandes": nombre, páginas, si tiene texto o pasó por OCR (y la calidad), ruta de la guía, recetas que salieron de él y si se puede compartir con el equipo.
