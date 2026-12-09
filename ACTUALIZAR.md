# Actualizar el creador de agentes

Cuando se publique una versión nueva, el administrador avisa al equipo y le manda el mensaje de abajo.

## Para la persona

1. Abre Claude Code o Codex, en el mismo lugar donde lo instalaste:
   - En la app de escritorio de ChatGPT: elige **Codex** en el menú de arriba a la izquierda.
   - En la app de escritorio de Claude: usa la pestaña **Code**.
2. Copia y pega el mensaje de abajo, completo.
3. Cuando la IA termine, cierra y vuelve a abrir Claude Code o Codex para que tome la versión nueva.

---

## Mensaje para pegar

```
Actualiza el plugin «creador-de-agentes» que instalé desde el repositorio privado de GitHub Ronald1125/creador-de-agentes. Guíame en lenguaje sencillo y pídeme permiso antes de instalar cualquier programa.

1. Averigua si estás en Claude Code o en Codex.
2. Anota la versión instalada ahora («claude plugin list» o «codex plugin list»).
3. Actualiza:
   - En Claude Code: ejecuta «claude plugin marketplace update agentes-ronald» y después «claude plugin update creador-de-agentes@agentes-ronald». Si el comando claude no existe en la terminal, pídeme que escriba yo «/plugin» en el chat y guíame paso a paso para actualizar el catálogo «agentes-ronald» y después el plugin «creador-de-agentes».
   - En Codex: ejecuta «codex plugin marketplace upgrade» y después «codex plugin add creador-de-agentes@agentes-ronald».
   - Si falla porque no encuentra el plugin o el catálogo, es que no está instalado: dímelo y sigue las instrucciones de instalación del mismo repositorio (archivo INSTALAR.md).
   - Si falla al descargar o pide iniciar sesión, dime que inicie sesión en GitHub en el navegador y espera a que te confirme. Si dice que no hay acceso, dime que hable con el administrador.
4. Comprueba la versión nueva y dime de cuál a cuál se actualizó. Si ya estaba en la última, dímelo.
5. Lee el archivo NOVEDADES.md del plugin instalado y explícame en tres o cuatro líneas sencillas qué cambió desde mi versión anterior.
6. Recuérdame cerrar y volver a abrir Claude Code o Codex. Dime también que, la próxima vez que trabaje sobre un agente que ya tengo, el creador me va a ofrecer las mejoras que apliquen a ese agente.

No uses contraseñas ni claves: el inicio de sesión lo hago yo en el navegador.
```

---

## Para el administrador

Cada vez que publiques una versión nueva:

1. Sube el número en `VERSION`, en los dos `plugin.json` y en `.claude-plugin/marketplace.json`, y agrega la sección en `NOVEDADES.md`. El plugin solo se actualiza si cambia el número de versión.
2. Sube los cambios a GitHub.
3. Avisa al equipo y mándales el mensaje de arriba. Puedes incluir dos o tres líneas de lo nuevo, tomadas de `NOVEDADES.md`.
