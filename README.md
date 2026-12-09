# Creador de agentes

Herramienta privada para crear y mantener agentes de IA en Claude Code y en Codex. En lugar de explicarle a alguien cómo estructurar las carpetas de un agente, la IA lo entrevista paso a paso, en lenguaje sencillo, y construye todo: instrucciones, ayudantes, documentos de referencia, memoria, conexiones con programas y, si hace falta, la carpeta compartida para el equipo o la ejecución programada.

Antes de crear nada te muestra el plano del agente (cómo va a funcionar, qué se crea y qué no cubre) para que lo apruebes o pidas cambios. Si algo debe correr solo, te ayuda a elegir entre la IA programada, una automatización sin IA o una mezcla con revisión programada.

Si le das un libro, manual o norma, arma una guía de consulta y propone recetas a partir de sus procedimientos.

También sirve para trabajar sobre agentes que ya existen: ampliarlos con tareas nuevas, mejorarlos, rediseñarlos, actualizarlos a una versión nueva del creador o adoptar agentes hechos a mano.

## Instalación fácil

Acepta la invitación al repositorio y pega en Claude Code o Codex el mensaje de [INSTALAR.md](INSTALAR.md). La IA revisa lo que falta, te guía para iniciar sesión en GitHub e instala el plugin.

La instalación manual de abajo es para quien prefiera hacerlo a mano.

## Autoría y licencia

Creado por el equipo de PlannerApp Technologies SRL. Uso solo para personas autorizadas, según la [licencia de uso](LICENCIA.md): se puede usar para el propio trabajo o el de la propia organización, no para ofrecer servicios a terceros ni compartirlo sin autorización por escrito. Los agentes que crees son tuyos. Más información en [ACERCA_DE.md](ACERCA_DE.md).

## Requisitos

- Cuenta de GitHub con acceso a este repositorio (lo da el administrador).
- Git instalado y la sesión de GitHub iniciada en la computadora. En Windows, lo más simple es instalar Git for Windows y GitHub CLI y ejecutar `gh auth login`.
- Claude Code o Codex.

## Instalación

### Claude Code

En PowerShell o en una terminal:

```
claude plugin marketplace add Ronald1125/creador-de-agentes
claude plugin install creador-de-agentes@agentes-ronald
claude plugin list
```

El último comando debe mostrar `creador-de-agentes@agentes-ronald` activado. Si falla al descargar y no tienes llave SSH de GitHub configurada, define la variable de entorno `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1` y vuelve a intentarlo.

### Codex

En una terminal:

```
codex plugin marketplace add Ronald1125/creador-de-agentes
codex plugin add creador-de-agentes@agentes-ronald
```

También puedes instalarlo desde el directorio de plugins de la app de Codex, después de agregar el marketplace.

## Uso

Abre Claude Code o Codex en cualquier carpeta y escribe algo como:

- «Quiero crear un agente nuevo»
- «Quiero agregarle una tarea a mi agente de planos»
- «Mi agente de facturas no está funcionando bien»

En Claude Code también puedes llamarlo directamente con `/creador-de-agentes:creador-de-agentes`, y en Codex con `$creador-de-agentes`.

Los agentes se guardan por defecto en `Documentos/Mis agentes/`. Ahí también queda el índice `Mis agentes.md`.

## Actualizar el creador

Lo más fácil: pega en Claude Code o Codex el mensaje de [ACTUALIZAR.md](ACTUALIZAR.md). Si prefieres hacerlo a mano:

- Claude Code, en una terminal: `claude plugin marketplace update agentes-ronald` y después `claude plugin update creador-de-agentes@agentes-ronald`.
- Codex: `codex plugin marketplace upgrade`.

Después de actualizar, el creador avisa si tus agentes tienen mejoras disponibles.

## Para quien mantiene el creador

```
.claude-plugin/marketplace.json         Catálogo para Claude Code
.agents/plugins/marketplace.json        Catálogo para Codex
plugins/creador-de-agentes/
├── .claude-plugin/plugin.json          Manifiesto para Claude Code
├── .codex-plugin/plugin.json           Manifiesto para Codex
└── skills/creador-de-agentes/
    ├── SKILL.md                        Flujo principal
    ├── VERSION                         Versión actual
    ├── NOVEDADES.md                    Qué trae cada versión (lo lee el modo Actualizar)
    ├── referencias/                    Reglas detalladas por tema
    └── plantillas/                     Archivos base de los agentes
```

Para publicar una versión nueva:

1. Haz los cambios en `skills/creador-de-agentes/`.
2. Sube el número en `VERSION`, en los dos `plugin.json` y en `.claude-plugin/marketplace.json`.
3. Agrega la sección de la versión en `NOVEDADES.md`, con su apartado «Para agentes existentes».
4. Verifica con `claude plugin validate .` y sube los cambios a GitHub.

Para dar o quitar acceso, agrega o quita colaboradores del repositorio en GitHub.
