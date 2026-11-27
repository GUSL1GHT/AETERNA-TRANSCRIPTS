# Claude Code Mode Optimiza tus tokens y contexto en programación con IA

27/11/2026 · TikTok · [Ver el vídeo](https://vm.tiktok.com/ZN8HRVaRe/)

## De qué va

Claude Code introduce Code Mode, una función experimental que permite a Claude escribir pequeños programas en JavaScript para optimizar el uso de tokens y el espacio de contexto al investigar y modificar código en proyectos.

## Ideas

- Utilizar Code Mode para reducir el consumo de tokens en tareas de investigación de código.
- Aprovechar el mayor espacio de contexto para desarrollar proyectos más complejos con Claude.
- Explorar la guía paso a paso para configurar Code Mode en proyectos personales.

## Lo que dice el vídeo

Claude Code tiene una nueva función experimental que ha conseguido reducir el consumo de tokens de 250.000 a unos 93.000 en una prueba publicada.
Y lo interesante es que no tenemos que utilizar un modelo diferente para conseguirlo. Esta función se llama Code Mode.
Y básicamente cambia la forma en la que Claude utiliza sus herramientas para investigar proyectos, modificar código y realizar las diferentes operaciones que necesita durante el desarrollo de nuestras aplicaciones.
Porque normalmente, cuando Claude necesita investigar un proyecto, tiene que recorrer muchos archivos y procesar toda la información que recibe de las diferentes herramientas, lo que hace que nuestra ventana de contexto se vaya llenando progresivamente con todos esos resultados.
Mientras que con Code Mode puede escribir pequeños programas en JavaScript que se encargan de ejecutar diferentes operaciones, procesar toda esa información y devolver únicamente los datos que necesita para continuar trabajando.
Y lo interesante es que nosotros podemos seguir utilizando Claude Code exactamente igual, porque no necesitamos escribir nada en JavaScript ni aprender nuevas herramientas para poder aprovechar este modo.
De hecho, existe una prueba bastante interesante realizada con Fast API y un repositorio de código abierto con más de 1.200 archivos, donde se le pidió a Claude que identificara las funciones que no incluían documentación.
Y aquí es donde encontramos las primeras diferencias, porque, mientras que el modo tradicional necesitó procesar aproximadamente 250.000 tokens, con Code Mode activo, solamente se necesitaron aproximadamente 93.000.
Además, la ventana de contexto terminó ocupando un 37% de espacio, mientras que el tiempo de ejecución pasó de 25 segundos a solamente 21.
Ahora bien, esto no significa que Code Mode vaya a ser siempre más rápido y mejor, porque dependiendo del trabajo que estemos realizando, preparar y ejecutar estos programas también puede introducir operaciones adicionales.
Por tanto, lo realmente interesante de Code Mode es que podemos conseguir que Claude aproveche mucho mejor sus herramientas, reduzca la información innecesaria y conserve más espacio de contexto para desarrollar nuestros proyectos.
Por cierto, si quieres montar este sistema tú mismo, te he preparado una guía paso a paso para que lo puedas configurar igual que yo.
La tienes totalmente gratis en mi comunidad, en el enlace de mi perfil.

## En pantalla

- Claude Code
- Menos Tokens
- Más de 250.000
- Unos 93.000
- Prueba Publicada
- Mismo Modelo
- Code Mode
- Run tool calls from code with Code Mode
- Try Code Claude, an experimental feature in which Claude writes JavaScript that makes several tool calls in one step.
- Sus Herramientas
- Sin Code Mode
- > Read every Markdown file...
- `find . -iname '*.md'`
- Read(README.md)
- Read(docs/api.md)
- Read(docs/errors.md)
- Read(docs/setup.md)
- Toda la Información
- Ventana de Contexto
- Pequeños Programas
- const files = await $`rg -l "function retryPolicy" src`.text();
- const target = files.trim().split("\n")[0];
- await edit(target, "maxAttempts: 3", "maxAttempts: 5");
- ({ edited: target, tests: $`npm test - retryPolicy`.nothrow() });
- Solo lo Necesario
- Exactamente Igual
- In a Code Mode session, you still describe your task in a prompt, and Claude writes JavaScript to carry it out.
- Code Mode (experimental) is on
- > Read every Markdown file in this project and list the links that point to local files that don't exist.
- Prueba Publicada
- FastAPI
- Repositorio de Código Abierto
- Más de 1.200 Archivos
- Funciones sin Documentación
- Tokens Procesados
- Modo Tradicional
- Unos 250.000
- Code Mode
- Unos 93.000
- Ventana de Contexto
- 37 % Menos
- Tiempo de Ejecución
- 25 s
- 21 s
- Depende de la Tarea
- Preparar
- Ejecutar
- Más Operaciones
- Code Mode
- Aprovecha sus Herramientas
- Menos Información
- Más Espacio de Contexto
- Guía Paso a Paso
- Totalmente Gratis
- En Mi Comunidad
- Enlace de Mi Perfil

## Descripción del creador

Publicado por [pauberenguer.ai](https://www.tiktok.com/@pauberenguer.ai).

> 🎁 Consigue GRATIS la guía paso a paso para activar Code Mode en Claude Code, con las pruebas publicadas y prompts para probarlo en tu proyecto, en mi comunidad (enlace en mi perfil) 🧠 Code Mode de Claude Code EXPLICADO (Menos Tokens, Mismo Modelo) Code Mode es una función experimental de Claude Code en la que Claude escribe pequeños programas en JavaScript que usan sus herramientas y le devuelven solo los datos que necesita. Normalmente, al investigar un proyecto, Claude recorre muchos archivos y mete cada resultado en la ventana de contexto. Con Code Mode lo procesa aparte y tú sigues usando Claude Code igual. En una prueba publicada con FastAPI, un repositorio de más de 1.200 archivos, Claude leyó unos 93.000 tokens en lugar de más de 250.000, y el contexto acabó ocupando un 37 % menos. Su ventaja está en el contexto más que en la velocidad, porque preparar cada programa lleva su trabajo. Así Claude aprovecha mejor sus herramientas y guarda más espacio para tu proyecto. #ClaudeCode #CodeMode #Anthropic #ProgramarConIA #IA

## Notas

- Etiquetas: claude code, code mode, ia, programacion, tokens, contexto
- Calidad de la transcripción automática: alta
- Procesado por AETERNA en segundo plano con gemini-2.5-flash.
