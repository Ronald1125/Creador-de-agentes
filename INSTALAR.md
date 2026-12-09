# Instalar el creador de agentes

## Para la persona

1. Acepta la invitación al repositorio que te llegó por correo desde GitHub. Si no tienes cuenta de GitHub, créala con ese mismo correo.
2. Abre Claude Code o Codex (en la app o en la terminal).
   - En la app de escritorio de ChatGPT: elige **Codex** en el menú de arriba a la izquierda (no «Chat» ni «Work») y abre una carpeta de tu computadora.
   - En la app de escritorio de Claude: usa la pestaña **Code**, no una conversación normal.
3. Copia y pega el mensaje de abajo, completo.

Al instalarlo y usarlo aceptas la [licencia de uso](LICENCIA.md) de PlannerApp Technologies SRL. La IA hace el resto y te avisa cuando tengas que hacer algo, por ejemplo iniciar sesión en GitHub en el navegador.

---

## Mensaje para pegar

```
Instala el plugin «creador-de-agentes» del repositorio privado de GitHub Ronald1125/creador-de-agentes. Ya tengo acceso al repositorio. Guíame en lenguaje sencillo, un paso a la vez, y pídeme permiso antes de instalar cualquier programa.

1. Averigua si estás en Claude Code o en Codex, y si la computadora es Windows o Mac.
2. Revisa que Git esté instalado (git --version). Si no está, pídeme permiso y explícame cómo instalarlo (en Windows: winget install --id Git.Git -e). Después revisa de nuevo.
3. Revisa que tengo acceso al repositorio con: git ls-remote https://github.com/Ronald1125/creador-de-agentes
   - Si se abre el navegador o pide iniciar sesión, dime que inicie sesión en GitHub y autorice, y espera a que te confirme.
   - Si responde que no existe o no hay acceso, dime que revise que aceptó la invitación y que inició sesión con la cuenta invitada. No sigas hasta que funcione.
4. Instala el plugin:
   - En Claude Code: ejecuta «claude plugin marketplace add Ronald1125/creador-de-agentes» y después «claude plugin install creador-de-agentes@agentes-ronald». Si el comando claude no existe en la terminal, pídeme que escriba yo en el chat «/plugin marketplace add Ronald1125/creador-de-agentes» y después «/plugin install creador-de-agentes@agentes-ronald», uno por uno.
   - En Codex: ejecuta «codex plugin marketplace add Ronald1125/creador-de-agentes» y después «codex plugin add creador-de-agentes@agentes-ronald».
   - Si falla al descargar por SSH, vuelve a intentarlo con la variable de entorno CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1.
5. Comprueba que quedó instalado («claude plugin list» o «codex plugin list») y dime la versión.
6. Lee el archivo LICENCIA.md del plugin y resúmeme en dos líneas qué puedo y qué no puedo hacer con él.
7. Explícame en dos o tres líneas cómo usarlo: que tengo que cerrar y volver a abrir Claude Code o Codex, y que después basta con escribir «quiero crear un agente nuevo» o «quiero mejorar un agente que ya tengo».

Si algo falla, explícame qué pasó con palabras sencillas y qué tengo que hacer. No uses contraseñas ni claves: el inicio de sesión lo hago yo en el navegador.
```

---

## Para el administrador

- Para actualizar a una versión nueva, se usa el mensaje de `ACTUALIZAR.md`.

- Dar acceso: en GitHub, repositorio → **Settings → Collaborators → Add people**.
- Quitar acceso: en la misma pantalla, quita a la persona. Deja de recibir actualizaciones; lo que ya instaló sigue en su computadora.
- La persona necesita tener instalado Claude Code o Codex antes de empezar.
