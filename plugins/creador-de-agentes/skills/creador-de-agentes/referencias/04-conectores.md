# Conexiones con programas (conectores MCP)

Lee esto si el agente debe sacar o poner información en un programa o sistema (Revit, AutoCAD, un ERP, el CRM, SharePoint, el correo, una base de datos, etc.).

## Datos que necesitas antes de buscar

1. Qué programa y **qué versión** tiene la persona. Si no sabe, dile dónde verla (normalmente en el menú Ayuda → Acerca de).
2. Si el agente **solo mira** la información o **también la cambia**. Si solo mira, todo se instala en modo solo lectura cuando el conector lo permite.
3. En qué herramienta va a usar el agente: Claude Code, Codex o ambas.

## Orden de búsqueda

Busca en este orden y detente en el primero que sirva. Usa búsqueda web.

1. **Conector oficial del fabricante.** Busca en la documentación oficial del programa ("<programa> MCP server") y en el registro oficial de MCP. Comprueba que sea compatible con la versión que tiene la persona: los oficiales a veces solo funcionan en versiones recientes.
2. **Conector del directorio de Claude o de ChatGPT.** Muchos sistemas se conectan con unos clics desde la aplicación, sin instalar nada. Si la persona usa una de esas apps, revisa ahí.
3. **Conector de la comunidad** (normalmente en GitHub). Solo si no hay ninguno de los anteriores para su versión. Pasa obligatoriamente por la revisión y el aviso de abajo. Presenta como máximo tres opciones.
4. **Sin conector.** Propón otra salida, en palabras sencillas:
   - Exportar los datos del programa (Excel, CSV, PDF, IFC) y que el agente trabaje con esos archivos.
   - Usar la API del programa con un script, si la tiene y la persona o su equipo pueden configurarla.

## Revisión de un conector de la comunidad

Antes de proponerlo, revisa el código fuente. No lo ejecutes para revisarlo.

| Revisar | Qué buscar | Gravedad |
|---|---|---|
| Scripts de instalación (`install.ps1`, `setup.py`, `package.json` con `postinstall`, instaladores) | Descargas desde sitios distintos al repositorio, permisos de administrador, cambios en el registro o en el sistema que no hacen falta | Rojo si descarga o ejecuta cosas de otros sitios sin explicarlo |
| Conexiones a internet | Envío de datos a servidores externos, telemetría, direcciones fijas en el código. Un conector de un programa de escritorio debería trabajar solo en la computadora | Rojo si envía datos afuera sin razón clara |
| Archivos que toca | Lectura o escritura fuera de las carpetas del programa y del proyecto (documentos, contraseñas, carpetas del navegador) | Rojo |
| Código escondido | Código ofuscado, cifrado, en base64 o ilegible sin justificación | Rojo |
| Dependencias | Paquetes poco conocidos o con nombres parecidos a paquetes famosos | Amarillo o rojo |
| Programas ya compilados | `.exe`, `.dll` o binarios descargables. No se pueden revisar por dentro | Amarillo siempre: dilo |
| Mantenimiento | Última actualización, cantidad de usuarios, problemas abiertos de seguridad, licencia | Amarillo si está abandonado o sin licencia |
| Permisos | Si tiene modo solo lectura y si se puede limitar lo que hace | Preferir los que lo permiten |

Clasifica cada opción:
- **Verde:** sin hallazgos rojos, mantenido, licencia clara, compatible, con modo solo lectura si el agente solo mira.
- **Amarillo:** funciona, pero tiene puntos de atención (binarios, poco uso, sin solo lectura).
- **Rojo:** cualquier hallazgo rojo. **No lo ofrezcas.** Explica que encontraste una opción pero no es segura.

## Aviso obligatorio antes de instalar un conector no oficial

Muestra este aviso, completando los corchetes, y espera un sí o no explícito:

> **Antes de continuar, lee esto**
>
> Este conector no es oficial. Lo hizo otra persona y está publicado en internet. Revisé su código y esto encontré:
> - [resumen en palabras sencillas de lo que hace y lo que encontraste]
> - [puntos en amarillo, si los hay]
>
> Mi revisión reduce el riesgo, pero **no garantiza que sea seguro**. Hay partes que no puedo revisar, como los programas que vienen ya compilados, y el autor podría cambiar el código en el futuro.
>
> Te recomiendo:
> - Probarlo primero con una copia de un archivo o modelo, no con el original.
> - Si es para tu empresa, consultarlo con quien maneje sistemas.
>
> **La decisión de instalarlo es tuya.** ¿Quieres continuar? (sí / no)

Si dice que no, ofrece la alternativa sin conector.

## Instalar

1. Verifica con búsqueda web el procedimiento actual para agregar un conector en la herramienta de la persona (Claude Code y Codex tienen comandos y archivos de configuración propios que cambian con el tiempo).
2. Instala **una versión fija** (una versión publicada o un commit concreto), nunca "la última" sin fijar.
3. Si el programa debe estar cerrado para instalar un complemento (Revit, por ejemplo), pídelo antes.
4. Configura el modo solo lectura si el agente solo mira.
5. Si el conector pide claves o contraseñas, guía a la persona para que las ingrese ella donde el conector indique. Nunca las escribas tú en archivos ni las pidas en el chat.
6. Prueba con algo simple y que solo lea (por ejemplo, "¿cuántos niveles tiene este modelo?").

## Registrar

- En `_Creador/Revision de conectores.md`: fecha, programa y versión, conector elegido, enlace, versión instalada, oficial o no, resultado de la revisión, aviso aceptado (sí/no) y modo (solo lectura o lectura y escritura).
- En el `AGENTS.md` del agente: qué conector usa, para qué, y que si no responde debe avisar a la persona en lugar de buscar otra forma.
- Si el agente es de equipo: en `Contexto/Instalacion para el equipo.md`, pasos sencillos para que cada miembro instale el mismo conector, en la misma versión.
