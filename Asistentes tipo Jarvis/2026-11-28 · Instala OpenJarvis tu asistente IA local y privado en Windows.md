# Instala OpenJarvis tu asistente IA local y privado en Windows

28/11/2026 · YouTube · [Ver el vídeo](https://www.youtube.com/watch?v=558WxuSk8Ek)

## De qué va

Este vídeo explica cómo instalar y configurar OpenJarvis, un asistente de IA de código abierto que funciona localmente en tu computadora, priorizando la privacidad y el control.

## Ideas

- Utiliza un agente de IA para solicitar la instalación de OpenJarvis, pidiendo que revise la compatibilidad de tu sistema antes de proceder.
- Ten en cuenta las trampas comunes en Windows, como el antivirus, las Build Tools de Visual Studio y puertos ocupados, y considera WSL2 para la instalación.
- Empieza otorgando permisos limitados al asistente y aumenta gradualmente su acceso a medida que ganas confianza.
- Ajusta tus expectativas sobre el rendimiento de los modelos locales en comparación con los de la nube.

## Lo que dice el vídeo

Buenos días. Hoy tienes tres correos importantes, una reunión a las diez y va a llover por la tarde. No te lo dice tu mamá, te lo puede decir tu propio Jarvis cada mañana.

Se llama OpenJarvis, es gratis, es de código abierto, lo crearon investigadores de la Universidad de Stanford y funciona dentro de tu computadora. Hoy te enseño a tenerlo y también lo que nadie te cuenta antes de instalarlo. Porque seamos sinceros, todos vimos las películas y pensamos: Yo quiero uno. Un asistente que te resuma el día, que lea tus correos, que haga cosas en tu computadora y que no le cuente tu vida a nadie.

Pues existe.

Pero no es una app de un clic y si no sabes dónde te metes, terminas con la laptop sonando como turbina de avión y cero Jarvis.

Al final te dejo gratis la petición exacta para que tu agente lo instale. Todos los comandos en orden y una lista para saber si tu computadora aguanta. Y fíjate en el paso tres.

Ahí es donde se queda casi todo el mundo que lo instala en Windows.

Primero, ¿qué es exactamente? OpenJarvis no es un solo asistente, es una plataforma para tener asistentes de inteligencia artificial que viven en tu computadora. La idea es muy simple.

El cerebro está en tu máquina, no en la nube. Es como cocinar en casa en vez de pedir delivery.

Tardas un poco más en prepararlo, pero sabes exactamente qué hay en la olla y nadie más ve lo que comes.

¿Y eso de qué te sirve? De tres cosas.

Privacidad. Tus correos, tus notas y tus documentos no salen de tu computadora.

Costo. Si usas un modelo local, no pagas por cada pregunta.

Y control. Tú decides qué puede tocar y qué no.

¿Y qué puede hacer? Bastante. Trae asistentes listos para usar.

Uno te prepara un resumen de la mañana con tu correo, tu calendario, el clima y las noticias, y te lo puede leer en voz alta.

Otro investiga un tema y te responde con sus fuentes.

Otro es un asistente que ejecuta comandos y maneja archivos en tu computadora. Ese es el que lo hace sentir de película.

Y puedes programar tareas para que trabaje solo, por ejemplo, cada mañana a las siete. Se conecta con Gmail, Google Calendar, Notion, Obsidian o Slack.

Y lo usas desde la terminal, desde el navegador o desde su app de escritorio.

Ahora, lo que no es, para que no te ilusiones de más.

No es el Jarvis de la película. No viene en español de fábrica, porque casi todo está en inglés.

No trae una palabra mágica lista para despertarlo con tu voz.

Y es un proyecto joven. Se actualiza muchísimo y a veces algo se rompe.

Es más un taller que un producto terminado.

Y ahora, lo que más te importa. ¿Tu computadora aguanta?

Error número uno, instalarlo sin mirar tu máquina. Lo que más manda aquí es la memoria. El propio proyecto lo dice. Con 4 GB de RAM o menos, no te recomienda ningún modelo local.

Con unos 8 o 16 GB, te recomienda un modelo pequeño, que responde rápido, pero no es tan listo.

Para modelos más inteligentes necesitas 25 GB o más o una buena tarjeta gráfica.

Y aparte necesitas varios GB libres en disco para los modelos. Para saberlo en 10 segundos, aprieta Control, Shift y Escape.

Entra en rendimiento y mira tu memoria y tu tarjeta gráfica.

Si tu laptop ya sufre abriendo 20 pestañas del navegador, imagínate cargando un cerebro entero.

¿Y si mi compu no da? Hay otra opción.

Conectarlo a un modelo en la nube, con una clave de OpenAI, de Anthropic o de Google. Así tu computadora casi no trabaja.

Pero ojo, dos cosas.

Esas claves se pagan por uso.

Y tus datos sí salen de tu computadora.

O sea, pierdes justo lo que hacía especial a OpenJarvis. Es como pedir delivery con la receta de tu abuela. Funciona, pero ya no es tu cocina. Si llegaste hasta aquí, ya sabes más de Open AI que mucha gente que lo instala a ciegas.

Y si te gusta ver herramientas de inteligencia artificial probadas con honestidad, con lo bueno y lo malo, quédate cerca, porque de eso va este canal.

Del flujo real.

Paso uno, la petición correcta.

Hoy casi nadie instala estas cosas a mano. Se lo pides a tu agente, que puede ser Claude Code, Codex o el que uses. Pero no le digas solo instálame OpenJarvis.

Error número dos, dejar que instale sin preguntar.

Pega esto a tu agente: "Quiero instalar OpenJarvis desde github.com/open-jarvis/OpenJarvis en mi Windows, siguiendo su guía oficial. Antes de instalar nada, revisa mi memoria, mi tarjeta gráfica y mi espacio libre, dime si mi computadora aguanta y qué modelo me recomiendas, y explícame cada cosa que vas a instalar y para qué sirve. No desactives el antivirus ni cambies nada importante sin preguntarme."

Paso dos, lo que hace por dentro. Tu agente va a usar el instalador oficial para Windows, que es un solo comando de PowerShell.

Ese instalador revisa que tengas Python, entre la versión 3.11 y la 3.13 y Git.

Instala UV, que es el que maneja las piezas de Python.

Descarga el proyecto.

Instala Ollama, que es el programa que hace funcionar los modelos en tu computadora y descarga un primer modelo, de más o menos 1,5 GB.

Al final te deja un comando. Jarvis. Con buena conexión, el instalador dice que son unos minutos.

En la vida real, ve preparando un café.

Paso tres, el que te prometí: las trampas de Windows.

La primera. El antivirus o el control inteligente de aplicaciones de Windows pueden bloquear el instalador, porque todavía no viene firmado. No lo desactives a lo loco. Pídele a tu agente que te explique qué se bloqueó y por qué.

La segunda. Una parte de OpenJarvis está hecha en Rust y para prepararla, Windows necesita las herramientas de compilación de Microsoft, las Build Tools de Visual Studio. Son varios GB y te piden permiso de administrador. Cuando revisé el instalador para mi laptop, me faltaba justo eso.

Y la tercera, si otro programa ya usa el mismo puerto, la app no conecta.

Mi consejo: si es tu primera vez, pídele a tu agente que lo instale dentro de WSL2, que es un Linux que vive dentro de tu Windows. Es donde el proyecto lleva más tiempo funcionando, porque el soporte directo para Windows es más nuevo y te ahorra varios dolores de cabeza.

Paso cuatro, las primeras pruebas.

Primero, Jarvis doctor. Revisa que todo esté en su sitio y te dice qué falta.

Después, Jarvis init: detecta tu memoria y tu tarjeta gráfica y escribe la configuración con el modelo que mejor le va a tu máquina. Y la prueba de fuego. Jarvis ask y entre comillas una pregunta.

Si te responde, felicidades. Tienes una inteligencia artificial funcionando dentro de tu computadora, sin internet de por medio. Para conversar, Jarvis chat. Y si prefieres algo más bonito que la terminal, Jarvis GUI te abre su interfaz en el navegador.

Paso cinco, hacerlo tuyo. OpenJarvis trae modos listos que se activan con un comando.

El resumen de la mañana. Conectas tu correo y tu calendario, eliges a qué hora quieres el resumen, por ejemplo, a las siete de lunes a viernes, y cada día lo tienes listo.

Para que te lo lea en voz alta necesitas un servicio de voz con su propia clave. Si no, te lo da en texto.

El modo investigación busca y te responde con fuentes.

Y el modo memoria. Le das una carpeta con tus notas o documentos y después le preguntas sobre ellos como si fuera su libro de texto.

Ahora, lo de controlar tu computadora. El asistente de código puede ejecutar comandos, leer y escribir archivos.

Error número tres: darle control total desde el primer día. Es como darle las llaves de tu casa a alguien que conociste ayer. Puede ser buenísimo, pero mejor empieza por la sala.

Créale una carpeta de pruebas y que trabaje solo ahí hasta que confíes en él.

Ojo con conectar tus cuentas. La conexión con Gmail pide una contraseña de aplicación y la de Google Calendar te pide crear credenciales en la consola de Google.

Aquí se pone técnico y es justo donde tu agente te ahorra una tarde.

Pídele que te guíe pantalla por pantalla. Y todo lo que conectas se guarda en tu propia computadora.

Error número cuatro: esperar la película.

Los modelos que caben en una laptop normal son más pequeños que los de la nube.

Responden bien a cosas sencillas, pero en tareas largas o complicadas se pierden más.

Ajusta tus expectativas y lo vas a disfrutar mucho más.

Entonces, ¿vale la pena? Te lo resumo.

A favor: es gratis, de código abierto, tus datos se quedan contigo, no pagas por cada pregunta en local y puedes construir encima casi lo que quieras.

En contra: es pesado, la instalación en Windows tiene trampas, casi todo está en inglés, la voz necesita servicios aparte y es un proyecto que todavía está madurando.

Si tienes una buena computadora, te importa tu privacidad y te gusta trastear, es una joya.

Si tu laptop es justa y lo que quieres es que funcione ya, mejor espera unos meses o usa un asistente en la nube, sabiendo lo que eso significa.

En una frase: mira tu memoria antes de nada, pídele a tu agente que lo instale explicándote cada paso, cuidado con las trampas de Windows, pruébalo con Jarvis doctor y dale permisos poco a poco.

Y lo que te prometí.

En la descripción tienes gratis la petición para tu agente, todos los comandos en orden y la lista para saber si tu computadora aguanta.

Cuéntame en los comentarios, ¿lo instalarías en tu computadora o prefieres un asistente en la nube? Leo cada comentario. Gracias por estar aquí, de verdad.

## En pantalla

- github.com/open-jarvis/OpenJarvis
- YO QUIERO UNO
- LAPTOP-TURBINA... Y CERO JARVIS
- GRATIS EN LA DESCRIPCIÓN
- La petición para tu agente
- Todos los comandos en orden
- ¿Tu computadora aguanta?
- PASO TRES: TRAMPAS
- EL CEREBRO, EN TU MÁQUINA
- EL CEREBRO ESTÁ EN TU MÁQUINA NO EN LA NUBE
- Delivery (la nube) vs Cocinar en casa (local)
- NADIE MÁS VE LO QUE COMES
- ¿Y ESO DE QUÉ TE SIRVE?
- PRIVACIDAD Tus correos y notas no salen
- COSTO En local, no pagas por pregunta
- CONTROL Tú decides qué toca
- ¿QUÉ PUEDE HACER?
- RESUMEN DE LA MAÑANA correo · calendario · clima · noticias, en voz alta
- INVESTIGACIÓN te responde con sus fuentes
- >_ COMANDOS Y ARCHIVOS el que lo hace sentir de película
- TAREAS PROGRAMADAS cada mañana a las siete
- M GMAIL, CALENDARIO, NOTION, + OBSIDIAN, SLACK
- TERMINAL · NAVEGADOR · APP
- LO QUE NO ES
- El Jarvis de la película
- CASI TODO EN INGLÉS
- SIN PALABRA MÁGICA DE FÁBRICA
- PROYECTO JOVEN
- Un taller, no un producto terminado
- ERROR 1 DE 4 INSTALAR SIN MIRAR TU MÁQUINA
- LA MEMORIA MANDA
- 4 GB o menos: Ningún modelo local
- 8 - 16 GB: Modelo pequeño: rápido, menos listo
- 25 GB o más: Modelos más inteligentes
- + varios GB libres en disco para los modelos
- Ctrl + Shift + Esc → Rendimiento
- Memoria (RAM): lo que más manda
- GPU: la ayuda extra
- ¿Sufre con 20 pestañas? Ojo
- ¿Y SI MI COMPU NO DA?
- MODELO EN LA NUBE Clave de OpenAI, Anthropic o Google
- Tu compu casi no trabaja
- ✕ Se paga por uso
- ✕ Tus datos salen de tu compu
- PIERDES JUSTO LO QUE HACÍA ESPECIAL A OPENJARVIS
- Sabes más que quien lo instala a ciegas
- IA probada con honestidad: lo bueno y lo malo
- EL FLUJO REAL
- TU JARVIS
- PASO UNO: LA PETICIÓN
- Claude Code, Codex o el agente que uses
- ERROR 2 DE 4 DEJAR QUE INSTALE SIN PREGUNTAR
- PAUSA - HAZLO TÚ
- Quiero instalar OpenJarvis desde github.com/open-jarvis/OpenJarvis en mi Windows, siguiendo su guía oficial. Antes de instalar nada, revisa mi memoria, mi tarjeta gráfica y mi espacio libre, dime si mi computadora aguanta y qué modelo me recomiendas, y explícame cada cosa que vas a instalar y para qué sirve. No desactives el antivirus ni cambies nada importante sin preguntarme.
- GITHUB.COM/OPEN-JARVIS/OPENJARVIS
- PASO DOS: EL INSTALADOR
- El instalador oficial para Windows
- COMANDO DE POWERSHELL
- Python 3.11-3.13 + Git
- uv: maneja las piezas de Python
- Ollama: hace funcionar los modelos
- Primer modelo: ~1,5 GB
- Comando nuevo: Jarvis
- «Unos minutos»... ve por un café
- PASO TRES: TRAMPAS
- 1 - Antivirus / Control inteligente de aplicaciones
- 2 - Faltan las Build Tools de Visual Studio (varios GB, admin)
- 3 - Puerto 8000 ocupado
- Primera vez: instálalo dentro de WSL2
- PASO CUATRO: PRUEBAS
- Jarvis doctor: ¿qué falta?
- Jarvis init: elige el modelo para tu máquina
- DESBLOQUEADO TU IA, DENTRO DE TU COMPU
- TERMINAL, JARVIS GUI TE ABRE SU INTERFAZ EN EL NAVEGADOR
- PASO CINCO: HAZLO TUYO
- * Resumen de la mañana
- Voz: necesita un servicio con su clave (si no, en texto)
- Investigación con fuentes
- Memoria: tus documentos
- EJECUTA COMANDOS Y MANEJA ARCHIVOS el asistente de código
- ERROR 3 DE 4 CONTROL TOTAL DESDE EL PRIMER DÍA
- ¿Toda la casa? Aún no
- Empieza por la sala
- Gmail: verificación en 2 pasos + contraseña de aplicación
- Calendar: credenciales en la consola de Google
- Que tu agente te guíe pantalla por pantalla
- ERROR 4 DE 4 ESPERAR LA PELÍCULA
- Modelo de tu laptop: más pequeño
- Modelos de la nube: más grandes
- ✓ cosas sencillas ✕ tareas largas y complicadas
- AJUSTA TUS EXPECTATIVAS Y LO VAS A DISFRUTAR MUCHO MÁS
- ¿VALE LA PENA?
- A FAVOR
- ✓ Gratis y de código abierto
- ✓ Tus datos se quedan contigo
- ✓ En local, sin pagar por pregunta
- ✓ Puedes construir encima
- EN CONTRA
- ✕ Es pesado
- ✕ Windows tiene trampas
- ✕ Casi todo en inglés
- ✕ La voz va aparte
- ✕ Aún madurando
- BUENA COMPU + PRIVACIDAD + GANAS DE TRASTEAR = ES UNA JOYA
- LAPTOP JUSTA: ESPERA O USA LA NUBE
- EN UNA FRASE
- TÚ: LA PETICIÓN PASO 1
- TÚ: EL INSTALADOR PASO 2
- TÚ: TRAMPAS PASO 3
- TÚ: PRUEBAS PASO 4
- LA META: HAZLO TUYO PASO 5
- LO QUE TE PROMETÍ
- GRATIS, PARA TI
- Descripción
- 🟣 OpenJarvis: petición, comandos y requisitos, aquí mismo (gratis)
- ✓ La petición para tu agente
- ✓ Todos los comandos en orden
- ✓ ¿Tu compu aguanta?
- EL FLUJO REAL

## Notas

- Etiquetas: openjarvis, ia local, asistente personal, windows, privacidad
- Calidad de la transcripción automática: alta
- Procesado por AETERNA en segundo plano con gemini-2.5-flash.
