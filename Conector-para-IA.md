# Conector para IA

Pinocchio trae un **conector MCP**: una puerta por la que cualquier IA compatible con MCP (Claude Code, Claude Desktop, Cursor, Gemini CLI, Codex, LM Studio…) puede usar la app. La IA ve una lista de herramientas («crear sketch», «extruir», «revisar para imprimir», «laminar»…), las llama una por una y recibe el resultado, a veces con una imagen.

No hace falta instalar nada aparte: **la misma app es el conector**. Se arranca con `Pinocchio --mcp` (o el AppImage con `--mcp`).

---

## Conectarlo

### Con un botón (lo normal)

1. Abre Pinocchio.
2. Ve a **Configuración ▸ Conector para IA**.
3. Pulsa el botón del programa que usas: Claude Code, Claude Desktop, Cursor, Gemini CLI o Codex.

La app agrega el conector a la configuración de ese programa. Antes de cambiar nada guarda una copia del archivo original (`<archivo>.pinocchio.bak`). Si el archivo no se puede leer, no lo toca. Si quedó registrada una versión vieja de la app, te avisa.

En esa misma pantalla puedes descargar:

- `mcp.json`, la configuración lista para pegar.
- La **guía** para la IA, en Markdown (es la misma que da `Pinocchio --mcp --guide`).
- La **skill de Claude Code** (se instala en `~/.claude/skills/pinocchio`).

### A mano

Claude Code:

```sh
claude mcp add pinocchio -- /ruta/Pinocchio.AppImage --mcp
```

Claude Desktop, Cursor y Gemini CLI (`claude_desktop_config.json`, `~/.cursor/mcp.json`, `~/.gemini/settings.json`):

```json
{ "mcpServers": { "pinocchio": { "command": "/ruta/Pinocchio.AppImage", "args": ["--mcp"] } } }
```

Codex (`~/.codex/config.toml`):

```toml
[mcp_servers.pinocchio]
command = "/ruta/Pinocchio.AppImage"
args = ["--mcp"]
```

---

## Dos formas de trabajar

### Sin ventana

La IA trabaja con su propio motor, sin abrir la app. Abre y guarda proyectos `.pinocchio` que después abres en Pinocchio igual que los tuyos. Sirve para pedir cosas desde la terminal o dejar que la IA trabaje sola.

### En vivo

Con **«Permitir que una IA maneje esta ventana»** prendido (en Configuración ▸ Conector para IA), la IA trabaja en la app que tienes abierta y **ves cada cambio en el momento**.

- **Va por turnos.** Si estás editando un sketch o tienes un diálogo abierto, la IA espera.
- **Cada cambio suyo es un paso de Ctrl+Z.** Deshacer de la IA solo deshace lo suyo, nunca lo tuyo.
- **Se puede pausar** desde el indicador de IA arriba en la ventana.
- **Ve lo que seleccionas.** Si le dices «redondea esta arista», mira lo que marcaste con el mouse.
- **Tus archivos son tuyos.** En vivo no puede crear, abrir ni guardar proyectos; sí puede exportar.
- **Solo escucha en tu propio PC** (127.0.0.1), con clave.

---

## Chat dentro de la app

No hace falta salir de Pinocchio para hablar con la IA. El panel **«Chat con IA»** (botón de varita en la cabecera) se acopla a la izquierda del visor, y la IA trabaja en vivo sobre lo que tienes abierto.

Tiene dos motores:

- **Claude Code instalado.** Usa tu cuenta de Claude, sin clave de API. Puedes elegir el modelo (Fable, Opus, Sonnet, Haiku) y cuánto piensa (de bajo a máximo). Corre aparte, sin tus hooks ni tus otros servidores MCP: solo puede usar las herramientas de Pinocchio.
- **Cualquier API compatible con OpenAI**: DeepSeek, OpenAI, OpenRouter, o modelos locales con Ollama o LM Studio. Se agregan en **Configuración ▸ Conector para IA ▸ Proveedores para el chat** (el botón **Probar** revisa que la dirección, la clave y el modelo funcionen). La clave queda en tu carpeta de datos, legible solo por ti.

Arriba del chat está el **plan del proyecto**: un objetivo y una lista de pasos con casillas. Lo puedes escribir tú, o lo arma la IA al empezar un trabajo largo y va marcando lo que termina. Se puede editar, ordenar y borrar, y la IA lo recibe con cada mensaje, así no lo pierde aunque la conversación se resuma.

Cuando la IA necesita decisiones (medidas, materiales, cuál opción prefieres) te manda una **encuesta**: el chat se abre con todas sus preguntas, con opciones o con espacio para escribir, y **«Enviar respuestas» queda apagado hasta contestarlas todas**. Las preguntas y tus respuestas quedan escritas en el chat.

**Cada proyecto tiene su propio chat y su propio plan**, guardados dentro del archivo `.pinocchio`. Un proyecto nuevo empieza sin chat; al abrir uno vuelve su conversación. Si la IA no la recuerda (un servicio por API, o cambiaste de motor), con tu próximo mensaje le llega un resumen de lo conversado para que siga desde ahí.

Lo que trae el chat:

- Muestra cada herramienta que usa la IA, sus resultados y las imágenes que mira.
- Tokens y costo por respuesta y en total.
- Adjuntar o pegar imágenes (por ejemplo, la foto de una prueba de impresión).
- Copiar mensajes, descargar imágenes y guardar la conversación en Markdown.
- **Resumir la conversación** cuando se alarga, para que no ocupe tanto contexto (también lo hace solo).
- La conversación sigue donde quedó al volver a abrir el chat.

---

## Cuidados que trae

- **Todo se deshace.** Cada cambio de la IA tiene su `undo`; una herramienta que falla no cambia nada.
- **No escribe en el disco** salvo que se le pida guardar o exportar a una ruta, y no pisa un archivo que ya existe sin `overwrite: true`.
- **Las impresoras se tocan con permiso.** La IA puede leer el estado de una impresora libremente, pero mover, calentar, subir un archivo o imprimir **siempre** lo apruebas tú en la app (o, sin la app, la IA tiene que preguntarte antes).
- **Errores repetidos a la vista.** Si la IA falla seguido en la misma herramienta, queda anotado y se lista en Configuración ▸ Conector para IA. Sirve para mejorar las descripciones.

---

## Lo que recibe la IA al conectarse

- **Instrucciones iniciales:** medidas en milímetros, ángulos en grados, Z hacia arriba, todo se deshace, empezar con `status`.
- **73 herramientas**, cada una con una descripción, sus unidades, un ejemplo y un esquema estricto. Ver [Herramientas del conector](Herramientas-del-conector).
- **La guía** como recurso (`pinocchio://guide` y un tema por página: `overview`, `conventions`, `cad`, `assembly`, `sketch`, `features`, `mesh`, `print`, `calibration`, `projects`). También la puede leer con la herramienta `help`.
- **Dos pedidos listos** (prompts): `get_started` (mira lo que hay abierto y explica qué se puede hacer) y `tune_printer` (guía la calibración de una impresora paso a paso).

---

## Para desarrolladores

- El código del conector vive en `apps/desktop/src/mcp/`; las herramientas están en `apps/desktop/src/mcp/tools/`.
- `apps/mcp` es el binario suelto `pinocchio-mcp` (para desarrollo) y sus pruebas: `cargo test -p pinocchio-mcp`.
- Plan y avance: `apps/PLAN_MCP.md`.
