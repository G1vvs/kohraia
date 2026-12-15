<p align="center">
  <img src="img/logo.png" width="96" alt="KohraIA">
</p>

<h1 align="center">KohraIA</h1>

<p align="center"><b>Todos tus agentes de IA trabajando en un mismo lugar.</b><br>
App de escritorio para Windows y Linux con agentes de IA, chat dividido y un editor de código completo.</p>

<p align="center">
  <a href="https://g1vvs.github.io/kohraia/"><b>⬇ Descargar</b></a> ·
  <a href="https://github.com/G1vvs/kohraia/releases/latest">Última versión</a> ·
  <a href="img/demo.mp4">Ver demo (1:40)</a>
</p>

<p align="center"><img src="img/split.jpg" alt="Dos agentes trabajando lado a lado" width="900"></p>

## ¿Por qué?

KohraIA nace de las ganas de tener a todos los agentes de IA trabajando en un mismo entorno, para una misma app, sin cambiar de aplicación a cada rato. Claude, ChatGPT, Gemini, modelos locales con Ollama y más, juntos y con tu código al lado.

## Qué hace

- **Agentes con personalidad y proyecto.** Cada agente tiene su IA, su modelo, sus instrucciones y la carpeta del proyecto en que trabaja.
- **Usa tus suscripciones o tus API keys.** Claude y ChatGPT con tu propia cuenta, Gemini, OpenRouter, DeepSeek, Mistral, xAI, Groq, Together, o IA gratis en tu equipo con Ollama y LM Studio.
- **Chat dividido.** Dos agentes a la vez, lado a lado; arrastra uno al panel para abrirlo.
- **Contexto con `@archivo`** y una barra que muestra el proyecto, si es local, SSH o WSL, y la rama de git.
- **Tú decides qué pueden hacer.** Los agentes piden permiso para escribir o ejecutar, y puedes **revisar por bloques** lo que cambiaron y revertir solo lo que no te guste.
- **Editor de código** con pestañas, terminal, Git, depuración, vista previa, **autocompletado con IA** y **Ctrl+I** para pedir cambios.
- **Pull requests** de todos tus repos en un solo lugar, con un agente que los revisa por ti.
- **Biblioteca de skills**: instala skills públicas con un clic y conéctalas a tus agentes.
- **Programadas**: tareas que tus agentes hacen solos a la hora que digas.
- **Conectores (MCP)**: GitHub, Notion, Linear, MongoDB, Supabase, navegador, búsqueda web y las apps de Google (Gmail, Calendar, Drive…).
- **Tu PC y tu notebook sincronizados** a través de un repositorio privado en tu GitHub.
- **Kohrita**, una nubecita dormilona que te ayuda con dudas sobre la app.

| | |
|---|---|
| <img src="img/editor.jpg" alt="Editor con IA"> | <img src="img/review.jpg" alt="Revisión por bloques"> |
| **Editor con autocompletado y Ctrl+I** | **Revisión por bloques de lo que hizo el agente** |
| <img src="img/prs.jpg" alt="Pull requests"> | <img src="img/skills.jpg" alt="Biblioteca de skills"> |
| **Pull requests de todos tus repos** | **Biblioteca de skills** |
| <img src="img/schedules.jpg" alt="Programadas"> | <img src="img/kohrita.jpg" alt="Kohrita"> |
| **Tareas programadas** | **Kohrita, la asistente** |

## Cómo está construido

El código de KohraIA no es público porque es un producto que vendo, pero sí puedo contar cómo está hecho y qué decisiones tomé.

**Stack:** Rust (Tauri 2) para el núcleo de la app y JavaScript sin frameworks para la interfaz, con Monaco como editor y xterm.js para la terminal. Son unas 10.000 líneas de Rust y 10.000 de JavaScript. Los instaladores para Windows y Linux se compilan y publican con GitHub Actions.

**Algunos problemas que tuve que resolver:**

- **Una sola conversación para IAs que hablan distinto.** Cada proveedor tiene su formato para mensajes, herramientas, imágenes y respuestas en streaming. La app guarda la conversación en un formato propio y la traduce al de cada API. Con las suscripciones lee la salida en JSON de cada CLI y, para Gemini, usa ACP (Agent Client Protocol), que es la vía que Google documenta para otras apps.
- **Que el agente pida permiso antes de tocar tu PC.** Las CLI tienen sus propios permisos, así que KohraIA levanta un pequeño servidor MCP local, protegido con un token, que hace de intermediario: cuando el agente quiere escribir o ejecutar algo, la app te pregunta. La misma pregunta puede llegar al celular con botones de Permitir o Rechazar.
- **Revisar por bloques lo que cambió un agente.** Antes de que el agente modifique un archivo, la app guarda una copia. Al terminar compara las dos versiones y separa los cambios en bloques que puedes aceptar o revertir uno por uno.
- **Memoria separada por proyecto.** Un mismo agente puede estar en varios proyectos con un chat distinto en cada uno, sin que se mezcle la información. Hubo que migrar los datos de las versiones anteriores sin perder chats.
- **Sincronizar sin un servidor propio.** Agentes, proyectos y chats viajan entre tus equipos por un repositorio privado de tu GitHub. Las claves y tokens nunca se sincronizan: se guardan en el llavero del sistema operativo.
- **Voz sin pagar.** La transcripción puede correr en tu equipo con Whisper (whisper.cpp), compilado con optimizaciones de CPU; si tienes una API key, usa la de OpenAI, Groq o Gemini.
- **Documentos para cualquier IA.** De Word, Excel y PowerPoint (que por dentro son XML) y de los PDF se saca el texto, así se le pueden pasar incluso a las IAs que no aceptan archivos.
- **Cobros y licencias sin backend.** Las compras y las licencias las maneja Polar; la app valida la clave directamente.
- **Actualizaciones seguras.** Cada versión se compila en GitHub Actions para Windows y Linux, se firma, y la app solo instala actualizaciones con esa firma.

## Descarga

| Sistema | Archivo |
|---|---|
| Windows 10/11 | `KohraIA_x.y.z_x64-setup.exe` |
| Linux (cualquier distribución) | `KohraIA_x.y.z_amd64.AppImage` |
| Debian / Ubuntu | `.deb` · Fedora / openSUSE: `.rpm` |

Todo está en la [página de descargas](https://g1vvs.github.io/kohraia/) y en [Releases](https://github.com/G1vvs/kohraia/releases/latest). La app se actualiza sola cuando sale una versión nueva.

> En Windows, si aparece "Windows protegió tu PC", elige **Más información → Ejecutar de todas formas** (el instalador todavía no está firmado).

## Planes

KohraIA es **gratis** para empezar (hasta 3 IAs y 2 agentes por IA). Un plan **Pro** sin límites llegará pronto.

## Privacidad

Tus chats, agentes y proyectos se guardan en tu equipo. KohraIA no tiene servidores que reciban tus conversaciones: tus mensajes van directo a la IA que elijas. Más detalles en la [política de privacidad](https://g1vvs.github.io/kohraia/privacidad.html) y los [términos](https://g1vvs.github.io/kohraia/terminos.html).

## Problemas o ideas

Abre un [issue](https://github.com/G1vvs/kohraia/issues) con lo que pasó, tu sistema operativo y la versión de KohraIA (menú → Acerca de).

---

<p align="center">Hecho en Chile por <a href="https://github.com/G1vvs">Giovanni Sanhueza</a> · <i>by dev G1vvs</i></p>
