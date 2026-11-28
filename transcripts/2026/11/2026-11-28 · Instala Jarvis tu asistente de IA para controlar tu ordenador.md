# Instala Jarvis tu asistente de IA para controlar tu ordenador

28/11/2026 · YouTube · [Ver el vídeo](https://www.youtube.com/watch?v=VOmHhN6hBoQ)

## De qué va

Este vídeo muestra cómo instalar y configurar Jarvis, un asistente de IA personal que puede ver tu pantalla, interactuar con aplicaciones y herramientas, y responder a comandos de voz, utilizando Gemini Live para una experiencia conversacional fluida.

## Ideas

- Instalar Jarvis localmente en macOS o Windows usando scripts de instalación.
- Configurar permisos para que Jarvis acceda al micrófono, grabe la pantalla y controle aplicaciones.
- Integrar Jarvis con Gemini Live y obtener una clave API de Google AI Studio para una interacción en tiempo real.
- Personalizar la apariencia, voz y atajos de Jarvis para una experiencia de usuario adaptada.

## Lo que dice el vídeo

Okay, Jarvis, can you see my current webpage right now?
You are currently on the Space X launches webpage, looking at the USS 380 mission.
Okay, awesome. ¿Puedes ver lo que estoy resaltando aquí?
Sí, puedo ver claramente el logo de Space X que has resaltado.
Okay, ¿sabes qué tipografía, qué estilo de fuente es este?
El logo de Space X utiliza un diseño personalizado y propietario, en lugar de una fuente estándar disponible públicamente.
Interesante. Okay, ¿puedes echar un vistazo a mi página actual aquí? ¿Ves el código actual?
Sí, veo el compilador e intérprete de JavaScript en línea en OneCompiler ahora mismo.
Okay, quiero que escribas un código de búsqueda binaria en JavaScript y lo compiles.
Entendido, en OneCompiler.
Los tres ejemplos se ejecutaron en OneCompiler. La búsqueda encontró el ocho en el índice tres y devolvió menos uno tanto para el valor que faltaba como para el array vacío.
Okay, ¿puedes dibujar un diagrama que me muestre exactamente cómo funciona la búsqueda binaria?
El array está ordenado, por lo que el valor central te indica si debes detenerte, ir a la izquierda o ir a la derecha. Seis es demasiado pequeño. Así que mantenemos el ocho y el diez. El siguiente valor central es el ocho, en el índice tres.
Okay, Jarvis, ¿puedes responder a este comentario de aquí?
YouTube confirmó la respuesta al primer comentario de @nagappanm: "Gracias por ver".
Jarvis, ¿puedes responder a esta pregunta de aquí en mi Google Doc, de lo que estamos viendo ahora mismo?
Rellené el primer espacio en blanco con Eric W.
Okay, lo que estás viendo aquí es Jarvis, que es tu asistente de voz de IA que he construido.
Y este Jarvis es diferente en comparación con cualquier Jarvis que hayas visto porque puede abrir tu navegador, puede tener acceso a tus notas, así como usar cualquier herramienta, habilidad o flujo de trabajo que hayas construido en tu máquina local.
Y la experiencia que obtienes al hablar con este Jarvis es realmente diferente porque debajo de él estamos usando dos variaciones diferentes.
Y una de las variaciones es algo que probablemente hayas visto en todo Internet, que son las opciones clásicas que van en una dirección.
Significa que una vez que le dices algo a Jarvis, tiene que esperar a que termine antes de que digas lo siguiente.
Y con el modo en vivo aquí, que es Gemini Live, en realidad puede detenerse en cualquier momento.
Así, la experiencia de hablar con nuestro agente de voz es mucho más fluida.
Así que, por eso, en este vídeo te voy a mostrar exactamente cómo puedes instalar este Jarvis en tu máquina local.
Cómo puedes usar Gemini Live con una experiencia de conversación mucho mejor,
así como memorias para saber quién eres,
así como controlar tus ordenadores para automatizar muchas de esas tareas.
Así que, esas son las cosas que vamos a cubrir en este vídeo, dicho esto, ¡vamos a ello!
Muy bien, para empezar, lo primero que vamos a hacer aquí es instalar Jarvis en nuestro ordenador local.
Y me aseguraré de poner el repositorio aquí en la descripción de abajo para que puedas tener acceso a él.
Así que, aquí puedes ver, si bajas, tenemos la sección de instalación.
Tenemos dos opciones. Si estás usando Mac OS, simplemente copia este comando.
O si estás usando Windows, puedes usar el siguiente comando para instalarlo.
Así que, como estoy usando Mac, voy a copiar el comando de Mac OS.
Y simplemente voy a abrir una nueva terminal y pegar este comando en ella.
Así que, aquí puedes ver que lo va a instalar en mi máquina.
Y una vez que esté completamente instalado, aquí puedes ver que Jarvis está apareciendo.
Ahora, lo primero que voy a hacer aquí es seleccionar el aspecto de Jarvis. Así que, puedes ver que por defecto tenemos este aspecto de aquí.
También podemos elegir un aspecto completamente diferente si quieres. Voy a ir con las opciones predeterminadas.
En cuanto al tamaño, podemos elegir pequeño, cursor o también podemos ir con la opción predeterminada.
Así que voy a copiar y voy a ir con la opción predeterminada aquí. Y lo siguiente que voy a hacer aquí es seleccionar el permiso.
Así que vamos a darle a Jarvis la capacidad de escuchar mi micrófono para ver lo que estamos diciendo aquí.
También vamos a darle la opción de grabar la pantalla para que pueda ver exactamente lo que ocurre en mi pantalla.
Así que, en este caso, voy a añadir Jarvis como permiso.
Haz clic en el signo más y voy a añadir Jarvis.
Así que tenemos nuestro Java, haz clic en abrir y vamos a darle a Java la capacidad de ver nuestra pantalla y la grabación de audio.
Y lo siguiente que tenemos aquí es que tenemos nuestras aplicaciones controladas. Así que vamos a hacer que Java controle las aplicaciones que tenemos en nuestro ordenador.
Así que, en este caso, vamos a arrastrar Jarvis a nuestro permiso aquí y vamos a hacer clic en permitir y ahora puedes ver que tenemos Jarvis controlando las aplicaciones que tenemos.
Muy bien, una vez hecho esto, lo siguiente que vamos a hacer aquí es hacer que Java acceda a nuestros archivos.
Así que, en este caso, voy a hacer clic en tus archivos, hacer clic en permitir y simplemente vamos a hacer que acceda a nuestros directorios de archivos.
¿De acuerdo? Así que cosas como nuestras carpetas de escritorio, documentos, así que digamos que tienes tus contactos, esto va a ser muy importante para que Java acceda a eso.
Ahora, lo que vamos a hacer aquí es darle a Java el cerebro, así que tenemos la opción de clásico o podemos ir con la opción en vivo.
Así que, clásico y eligiendo cualquier modelo que te guste, GCC o Gemini, y la opción en vivo aquí vamos a usar Gemini Live.
Ahora, muy rápidamente, un repaso rápido de la diferencia entre clásico y en vivo.
Clásico es una opción unidireccional, así que tienes que esperar a que genere la respuesta antes de decir lo siguiente.
Pero para la opción en vivo aquí es completamente diferente porque es bidireccional.
No tienes que esperar a que el habla se convierta en texto.
El modelo aquí puede tomar el habla como entrada y también generar el habla como salida.
Y la parte más importante aquí es que no tiene que esperar a que termine antes de generar lo siguiente.
Así que puedes pausarlo en cualquier momento que quieras, lo que hace que la experiencia en vivo sea realmente natural.
Así que para esta demostración, vamos a ir con la opción en vivo.
Y ahora vamos a ver cómo podemos obtener nuestra clave API de JMA.
Así que, simplemente, todo lo que tenemos que hacer aquí es ir a Google A Studio y aquí puedes ver en la parte superior derecha, tenemos nuestra clave API de creación.
Así que aquí vamos a seleccionar nuestros proyectos. Si no tienes un proyecto, simplemente crea un proyecto y vamos a darle a nuestra clave aquí, la vamos a llamar Javas y vamos a crear nuestra clave.
Ahora, una vez que tengamos nuestra clave aquí, simplemente vamos a copiar esa clave y la vamos a poner dentro de nuestro Javas.
Impresionante. Así que una vez que tengamos nuestra clave lista, lo siguiente que vamos a hacer aquí es controlar cómo sonará el controlador.
O bien puede ser solo salida de texto, o también podemos controlar cómo suena aquí.
Así que, o bien puedes usar Gemini aquí o otros proveedores. Simplemente vamos a ir con la opción de Gemini aquí.
Así que, en este caso, vamos a seleccionar la voz.
Así que aquí puedes ver que para la voz podemos seleccionar diferentes opciones.
Así que, adelante y prueba cuál suena mejor y simplemente elige la voz correcta para la voz de Gemini.
¿De acuerdo? Así que voy a ir con este de aquí, suena más a Jarvis. Voy a ir con esa opción.
Y lo siguiente que vamos a hacer aquí, puedes ver que te da una visión general de lo que realmente puede hacer, como buscar en la web, dibujar líneas, modelos 3D y mucho más.
Así que, en este caso, simplemente vamos a hacer clic en continuar aquí y ahora llegamos a las teclas de acceso directo.
Así que, muy rápidamente, para los atajos, puedes ver que tenemos la opción de controlar la tecla.
Así que aquí puedes ver que por defecto estamos seleccionando el control y las opciones. Así que si mantienes esa tecla y o simplemente haces clic en esa tecla, simplemente activará Java.
Muy bien, una vez que tengamos eso configurado, lo siguiente que vamos a hacer es ver cómo podemos usarlo.
Así que, en este caso, voy a hacer clic en la opción de control y puedes ver que tenemos nuestro Java abierto.
Así que, hola Java, ¿cómo va hoy?
está funcionando sin problemas y estoy a tu servicio hoy.
Impresionante. Así que, Jarvis, ¿puedes mirar mi pantalla actual? ¿Ves que tenemos un pop-up de Moto y estas son mis tarjetas de información?
Entendido, revisando tu pantalla.
Sí, veo el modal de tarjetas de información abierto y listo para que selecciones un tipo.
Impresionante. Así que, quiero que añadas los siguientes vídeos y si echas un vistazo a mi otra pestaña, que es mi Google Doc,
y tengo un montón de tarjetas de información aquí, que puedes ver que tenemos el nombre del vídeo, el enlace, así como cuándo y también el teaser.
Así que, ¿crees que podrías añadir esas cinco tarjetas aquí en mi modo para el estudio de YouTube?
Déjame buscar esos detalles.
Sí.
Por favor, ve al Google Doc para obtener los vídeos y añadir esos vídeos uno por uno aquí en mi modo de tarjeta de información.
Me encargaré de eso con mi operador y te actualizaré en breve.
Impresionante. Así que aquí puedes ver que Gemini ha delegado completamente la tarea a un subagente y básicamente ha intentado navegar entre diferentes pestañas aquí y añadir todas las tarjetas de información a estos vídeos.
Así que puedes ver la hora exacta, así como el teaser, que es el texto que tenemos para cada una de esas tarjetas de información,
se ha añadido correctamente a los detalles del vídeo. ¿De acuerdo? Y también lo ha guardado, así que todo parece bastante bien.
¿De acuerdo? Así que así es como puedes hacer que Gemini controle tu ordenador en tu escritorio y también interrumpirlo en cualquier momento.
¿De acuerdo? Así que toda la experiencia aquí es realmente en vivo, como tener una conversación con otra persona.
Y además, también puedo probarlo haciendo una tarea sencilla como: "Oye, Jarvis, ¿puedes abrir una nueva pestaña y mostrarme cómo será el tiempo mañana?"
La página del tiempo de Vancouver ya está abierta en tu navegador.
Y además, también puedes abrir la parte superior aquí para acceder a la aplicación y puedes ver que tenemos la página de inicio, ¿verdad?
Podemos ver las memorias, así como las habilidades, ¿verdad?
Así que estas son todas las habilidades que tenemos de nuestros directorios actuales de nuestro segundo cerebro.
Así que todas las habilidades como las habilidades de Mappogo, las
habilidades de notas de reuniones están todas ahí dentro.
Conexiones, si quieres conectarte a alguna aplicación, rutinas que estarán programadas.
Modelo aquí, puedes ver que podemos cambiarlo a cualquier modelo que nos guste, así como los esfuerzos.
La apariencia aquí, puedes cambiarla a cualquier avatar que te guste, hablando.
Así que, como dije antes, puedes usar la opción clásica o también puedes ir con la opción en vivo de Gemini, ¿de acuerdo?
Si vas con la opción de Gemini aquí, probablemente usarás la voz de Gemini.
Así que haces clic en eso, puedes elegir cualquier voz que te guste.
¿De acuerdo? Y luego, además, para escuchar, puedes ver que tenemos diferentes para la fuente.
Atajos, generales,
segundo cerebro, ¿verdad? Aquí es donde puedes cambiar los directorios para las raíces, para el crudo, para el contexto, que es la única wiki.
Y luego las carpetas de investigación, proyectos, así como las carpetas de agentes. Así que todas estas pueden ser, ya sabes, ubicadas dentro de la configuración.
Así que digamos que tienes varios proyectos diferentes, eso se pondrá en la carpeta del proyecto. Si tienes una carpeta de investigación, eso también será una ubicación donde podrás echar un vistazo.
Así que una vez que tengas esos directorios, ya sabes, puedes buscar en el lugar correcto el contenido.
Así que eso es todo, ¿verdad? Para cómo puedes usar Jarvis y me aseguraré de poner el enlace en la descripción de abajo para que puedas acceder a los repositorios.
Y si realmente quieres ir un paso más allá, también tenemos una comunidad escolar aquí donde puedes obtener ayuda de inmediato.
Así que si eso te suena bien, quieres dar un paso más.
Asegúrate de echar un vistazo a nuestra comunidad escolar y te veré en otro vídeo.

## En pantalla

- Live - listening. Tap Control-Option or Esc to hang up.
- You are currently on the SpaceX Launches webpage, looking at the USSF-380 Mission.
- T-2D 00:03:59 USSF-380 MISSION
- Yes, I can clearly see the SpaceX logo you have highlighted.
- The SpaceX logo uses a custom, proprietary design rather than a publicly available standard font.
- Yes, I see the JavaScript Online Compiler and Interpreter on OneCompiler right now.
- OneCompiler
- JS index.js
- Console I/O AI Agent
- 3 -1
- On it, in OneCompiler.
- // Search a numeric array sorted in ascending order. function binarySearch(nums, target) { let lo = 0, hi = nums.length - 1; while (lo <= hi) { const mid = Math.floor((lo + hi) / 2); if (nums[mid] === target) return mid; if (nums[mid] < target) lo = mid + 1; else hi = mid - 1; } return -1; } const nums = [2, 4, 6, 8, 10]; console.log('Find 8:', binarySearch(nums, 8)); // 3 console.log('Find 5:', binarySearch(nums, 5)); // -1 console.log('Empty array:', binarySearch([], 8)); // -1
- Console Find 8: 3 Find 5: -1 Empty array: -1
- All three examples ran in OneCompiler. The search found eight at index three and returned minus one for both the missing value and the empty array.
- binary search: halve the range Start: lo = 0, hi = nums.len - 1 Is lo <= hi? No: Range empty: return -1 Yes: mid = Math.floor((lo + hi) / 2) Compare nums[mid] with target Match: Return mid (the index) Too small: Keep right: lo = mid + 1 Too big: Keep left: hi = mid - 1 Repeat
- 2, 4, 6, 8, 10 lo = 0, hi = 4 middle is 6 at index 2 6 < 8, so keep right 8, 10 lo = 3, hi = 4 middle is 8 at index 3 8 matches the target Return 3
- YouTube confirmed the reply to @nagappanm's 'First' comment: 'Thank you for watching.'
- Comments Viewer posts Mentions
- Published Most relevant Search Response status: Unresponded
- Comment type: Videos, Shorts, +1 more
- Comment Content
- n @nagappanm 3 hours ago Neutral Other First Reply 0 replies
- Eric W Tech 0 seconds ago 96.4K subscribers Reply Add a reply...
- Eric W Tech Thank you for watching.
- 1. What is my name? - Eric W
- 2. What is my YouTube Channel Name? Eric W
- 3. What's today's date?
- I filled in the first blank with Eric W.
- README Contributing AGPL-3.0 license Security
- Jarvis Talk to your computer like Jarvis. It sees your screen, points, draws, clicks and calls tools, all grounded in your second brain.
- WHAT IT DOES A video call with AI
- Hi Chelsea, here's your daily rundown Submit your $1,000,000 security deposit for the best flat apartment by the end of the day, April 25. To secure the lease. Reminder Browse deposit
- What are the best running shoes for my type of stride and training needs?
- Video call Talk to it Share your screen Cut in
- Eric Tech
- THE CATCH It can't touch your stuff
- Open your browser Read your notes Control your computer
- LEVEL 1 - TWO WAYS TO TALK TO AI Most AI voice reads. Gemini Live hears. CLASSIC - ONE WAY You Speech->text Gemini Text->speech It LIVE - BOTH WAYS you Gemini Live it It hears tone, pauses, energy.
- Eric Tech
- LEVEL 1 - HOW IT FEELS Takes turns, or cut in anytime CLASSIC You talk thinking... It talks you wait LIVE You talk It talks You cut in it stops Jarvis now does both.
- Jarvis Talk to your computer like Jarvis. It sees your screen, points, draws, clicks and calls tools, all grounded in your second brain.
- Brain, memory, hands Memory _context/ projects/ notes/ skills/ reads Brain • Gemini Live acts Hands
- Eric Tech
- EricTech / jarvis Public Code Issues Pull requests Actions Projects Security and quality Insights
- main [feat] jarvis: initial build 84ad690 39 minutes ago
- .githubhooks [feat] jarvis: initial build 39 minutes ago
- .github [feat] jarvis: initial build 39 minutes ago
- About Talk to your computer like Jarvis. It sees your screen, points, draws, clicks and calls tools, all grounded in your second brain. ai-assistant computer-use
- README Contributing AGPL-3.0 license Security
- Jarvis Talk to your computer like Jarvis. It sees your screen, points, draws, clicks and calls tools, all grounded in your second brain. macOS Windows Linux desktop Gemini Claude ChatGPT local models license AGPL-3.0
- Star it Join the community
- Install How it works Second brain Models Safety
- Install macOS and Linux: curl -fsSL https://raw.githubusercontent.com/EricTechPro/jarvis/main/get.sh | bash
- Windows (PowerShell): curl.exe -fsSL https://raw.githubusercontent.com/EricTechPro/jarvis/main/get.ps1 | powershell.exe
- Build from source instead: git clone https://github.com/EricTechPro/jarvis.git cd jarvis/showcase/tauri
- Copied!
- ~ curl -fsSL https://raw.githubusercontent.com/EricTechPro/jarvis/main/get.sh | bash Jarvis installer -> downloading https://github.com/EricTechPro/jarvis/releases/latest/download/Jarvis-macos-arm64.dmg ######################################################################## 100.0%
- Hi, I'm JARVIS. I live on your screen, help with your work and keep you on track. Setup takes about a minute. My look Each has its own voice. Change it in Settings. JARVIS GlayOS Ultren Sarah Adrian Rita X My size Cursor is a little pointer. Default Small Cursor LET'S GO
- OH, GOOD, A NEW TEST.
- AT YOUR SERVICE.
- FUN SIZE!
- TINY POINTER ME!
- FULL SIZE!
- Let me help Only used when you ask me something. Microphone So you can talk to me. ALLOW Screen recording So I can see your screen. ALLOW Control apps Fill in forms and click for you. ALLOW Your files Desktop, Documents, Downloads. ALLOW Edit files and run commands Off: I can look, never change. Open at login Start with your computer. CONTINUE
- CLICK ALLOW WHEN IT ASKS!
- Allow "Jarvis" to access your microphone? Jarvis listens while you hold your talk shortcut. Don't Allow Allow
- YES!
- SETTINGS REOPEN
- Screen & System Audio Recording Allow the applications below to record the content of your screen and audio, even while using other applications. Borunni Arc ChatGPT Claude Codex Computer Use CuaDriver Discord Firefox Google Chrome python3.11 ScreenBrush Visual Studio Code
- Eric Wu Apple Account Suggestions Wi-Fi Bluetooth VPN Battery General Desktop & Dock Displays Menu Bar Siri Spotlight Accessibility App Store
- Privacy & Security is trying to modify your system settings. Touch ID or enter your password to continue with Privacy & Security. Use Password... Cancel
- Applications Jarvis 182 MB Application Today at 5:30 PM
- Jarvis may not be able to record the contents of your screen until it is quit. You can choose to quit "Jarvis" now, or do it on your own later. Quit & Reopen Later
- Jarvis is requesting to bypass the system private window picker and directly access your screen and audio. This will allow Jarvis to record your screen and system audio, including personal or sensitive information that may be visible or directly accessible to you. Allow Open System Settings
- Screen & System Audio Recording Allow the applications below to record the content of your screen and audio, even while using other applications. Borunni Arc ChatGPT Claude Codex Computer Use CuaDriver Discord Firefox Google Chrome Jarvis python3.11 ScreenBrush Visual Studio Code
- Drag me into the list above. Already there? Just switch me on.
- Jarvis
- Let me help Only used when you ask me something. Microphone ALREADY ALLOWED Screen recording ALREADY ALLOWED Control apps ALLOWED Your files Desktop, Documents, Downloads. ALLOW Edit files and run commands Off: I can look, never change. Open at login Start with your computer. CONTINUE
- CLICK OK WHEN IT ASKS!
- Device Control and Data Access Apps with this access can view and send email, edit contacts and photos, monitor your keyboard, track app on your Mac, and more. Borunni Arc ChatGPT Claude Codex Computer Use CuaDriver Discord Firefox Google Chrome Jarvis python3.11 ScreenBrush Visual Studio Code
- Jarvis would like to access files in your Desktop folder. Jarvis reads files in Documents when you ask it to. Don't Allow Allow
- GOT IT!
- Give me a brain Classic Type or talk, any AI you have Live Talk out loud in real time, uses Gemini Sign in with an AI account you have. Using GG Coder? You're already in. Claude Anthropic ChatGPT OpenAI Gemini Google Use an API key instead Your messages, and screenshots when you ask about the screen, go to the AI provider you pick, under its privacy policy. Skip for now CONTINUE
- CON. REAL-TIME TALK!
- LEVEL 1 - TWO WAYS TO TALK TO AI Most AI voice reads. Gemini Live hears. CLASSIC - ONE WAY You Speech->text Gemini Text->speech It LIVE - BOTH WAYS you Gemini Live it It hears tone, pauses, energy.
- Eric Tech
- Give me a brain Classic Type or talk, any AI you have Live Talk out loud in real time, uses Gemini Live talks through Gemini. Paste a Gemini API key. It is free to go. Paste your Gemini API key Get a free key Paste API key SAVE Your messages, and screenshots when you ask about the screen, go to the AI provider you pick, under its privacy policy. Skip for now CONTINUE
- Google AI Studio API Keys Key Project Created Billing Tier Gemini API Key Nov 15, 2026 My Billing Account Tier 2
- Create API key
- Create a new key Name your key Gemini API Key Choose an imported project BookKeepersAI Import project Create project BookKeepersAI BookKeepersAI-App BookZero-AI-API EricTech Cancel Create key
- Create a new key
- How should I reply? Text shows in my bubbles. Voice also says it out loud. Change it any time in the Jarvis panel. Text only Answers in my bubbles Voice + text Voice is on Spoken by Fish Audio Gemini VoiceStudio Voice Charon - Informative Using your Gemini AI key. Use a different one Auto-listen Mic opens when I ask you something. Make word Say "Hey Jarvis" to talk. Mic stays on. CONTINUE
- THIS IS HOW I SOUND.
- Speaking Voice mode How I talk with you. Classic Live Spoken replies Hear me as well as read me. Text only Voice and text VOICE PROVIDER Fish Audio Gemini VoiceStudio VOICE FOR JARVIS Charon - Informative VOICE MODEL Flash Lite Flash Quick. Costs less.
- This is how I sound.
- Here's what I can do Watch me draw on your desktop. TRY ME OUT Search the web Answers, with where they came from. Graphs Numbers turned into charts. Timelines Events in order, at a glance. Science Molecules drawn from their formula. 3D models Little models that turn. Plans and lists To-dos that keep you on track. CONTINUE
- WANT TO SEE?
- Your shortcuts These work from anywhere. Change them if you like. Talk to me Hold to talk. Tap to listen hands-free. Hold and circle something to mark it. Try it: hold ^ and say hi Type to me Tap, then type. Show or hide me Bring me back any time. Ask about an area Drag a box, then ask. CONTINUE
- TRY TALKING TO ME!
- QUESTION 1 OF 4 Getting to know you THINKING Type your answer... Or hold and talk Skip these questions SEND
- Channel content - YouTube Studio Cards Select a type of card to begin: Video Playlist Channel Link
- removing the mutator.js mutant proper description assessment for image editor. Excellent! The skill passes validation. Now for's package is to upload the zip file. Packaging the image editor skill into a zip file. Process of the image editor skill is complete and ready to use. Files in /tmp/image-editor.zip. Image Editor Multi Complete
- 04:03:17 Undo Redo
- Live - listening. Tap Control-Option or Esc to hang up.
- is running smoothly and I am at your service today.
- On it, checking your screen.
- Yes, I see the info cards modal open and ready for you to select a type.
- ## Info Cards CARD 1 Card: I Built a Self-Improving Software Factory Link: https://www.youtube.com/watch?v=aggJvNlZXFA Time: 1:22 Teaser: One agent Cue: "So one good agent, like Claude Code, can already do lots of jobs." CARD 2 Card: Claude Skills Explained: 4 Skills to 10x Your Coding Workflow Link: https://www.youtube.com/watch?v=qPC1GQQGgS0 Time: 1:40 Teaser: Skills 101 Cue: "So what is a skill? Essentially, it's just a folder." CARD 3 Card: Matt Pocock's Claude Code Skills Best Superpowers New Link: https://www.youtube.com/watch?v=B03wM8JjFPM Time: 5:51 Teaser: Matt's skills Cue: "and some are one line, like Grill Me by Matt Pocock." CARD 4 Card: Karpathy's Skill Just Fixed Claude Code's Biggest Problem Link: https://www.youtube.com/watch?v=EngjFrewVSA Time: 8:15 Teaser: Free skill Cue: "Level 5 is using skills other people made, because a lot of them are free." CARD 5 Card: Anthropic's New Rules Break Most Claude Code Setups Link: https://www.youtube.com/watch?v=rb_cljx-Fe Time: 9:10 Teaser: New rules Cue: "And rules written for older models get in the way."
- Channel content - YouTube Studio Cards Select a type of card to begin: Video Playlist Channel Link
- Video card Video: I Built a Self-Improving Software Factory Custom message (optional) Teaser text (optional) One agent Video card 01:40:00
- ## Info Cards CARD 1 Card: I Built a Self-Improving Software Factory Link: https://www.youtube.com/watch?v=aggJvNlZXFA Time: 1:22 Teaser: One agent Cue: "So one good agent, like Claude Code, can already do lots of jobs." CARD 2 Card: Claude Skills Explained: 4 Skills to 10x Your Coding Workflow Link: https://www.youtube.com/watch?v=qPC1GQQGgS0 Time: 1:40 Teaser: Skills 101 Cue: "So what is a skill? Essentially, it's just a folder." CARD 3 Card: Matt Pocock's Claude Code Skills Best Superpowers New Link: https://www.youtube.com/watch?v=B03wM8JjFPM Time: 5:51 Teaser: Matt's skills Cue: "and some are one line, like Grill Me by Matt Pocock." CARD 4 Card: Karpathy's Skill Just Fixed Claude Code's Biggest Problem Link: https://www.youtube.com/watch?v=EngjFrewVSA Time: 8:15 Teaser: Free skill Cue: "Level 5 is using skills other people made, because a lot of them are free." CARD 5 Card: Anthropic's New Rules Break Most Claude Code Setups Link: https://www.youtube.com/watch?v=rb_cljx-Fe Time: 9:10 Teaser: New rules Cue: "And rules written for older models get in the way."
- Video card Video: I Built a Self-Improving Software Factory Custom message (optional) Teaser text (optional) One agent Video card 01:40:00
- ## Info Cards CARD 1 Card: I Built a Self-Improving Software Factory Link: https://www.youtube.com/watch?v=aggJvNlZXFA Time: 1:22 Teaser: One agent Cue: "So one good agent, like Claude Code, can already do lots of jobs." CARD 2 Card: Claude Skills Explained: 4 Skills to 10x Your Coding Workflow Link: https://www.youtube.com/watch?v=qPC1GQQGgS0 Time: 1:40 Teaser: Skills 101 Cue: "So what is a skill? Essentially, it's just a folder." CARD 3 Card: Matt Pocock's Claude Code Skills Best Superpowers New Link: https://www.youtube.com/watch?v=B03wM8JjFPM Time: 5:51 Teaser: Matt's skills Cue: "and some are one line, like Grill Me by Matt Pocock." CARD 4 Card: Karpathy's Skill Just Fixed Claude Code's Biggest Problem Link: https://www.youtube.com/watch?v=EngjFrewVSA Time: 8:15 Teaser: Free skill Cue: "Level 5 is using skills other people made, because a lot of them are free." CARD 5 Card: Anthropic's New Rules Break Most Claude Code Setups Link: https://www.youtube.com/watch?v=rb_cljx-Fe Time: 9:10 Teaser: New rules Cue: "And rules written for older models get in the way."
- Video card Video: I Built a Self-Improving Software Factory Custom message (optional) Teaser text (optional) One agent Video card 01:40:00
- To fetch full content, press and hold
- Video card Video: I Built a Self-Improving Software Factory Custom message (optional) Teaser text (optional) One agent Video card 01:40:00
- Live - listening. Tap Control-Option or Esc to hang up.
- The Weather Network weather.com/vancouverbc
- Orange Warning: Coastal Flooding
- Popular Hourly 13°C Partly cloudy High 13°C Low 9°C High-level cloud continue Thursday
- Today's Conditions November 22, 2023
- 7 Days Afternoon Overnight
- Featured Videos
- Outdoor Wellbeing
- Your Weather, Your Way - Powered By IBM
- BLACK FRIDAY IS ON Don't miss savings on phones and plans. Shop Now
- The weather page for Vancouver is now open in your browser.
- Jarvis v0.2.11 UPDATES OFF Quit
- Home Memory Abilities Model Appearance Speaking Listening Shortcuts General Second brain What's new
- What's new v0.2.11 The lit 4 are what's new in this update. No more "sent" that wasn't FIXED Nov 27, 2026 • v0.2.11 When I can't confirm typing landed, I check the screen before saying a reply was sent. Diagrams get drawn FIXED Nov 27, 2026 • v0.2.11 Asking me to draw a diagram now draws it, instead of starting a skill first. Effort warns when it's slow IMPROVED Picking Max or Ultra effort now says answers can take a minute. Reply boxes found by name FIXED Nov 27, 2026 • v0.2.11 A field shown as "Add a reply..." now matches when I'm asked for "Add a reply..." 1 / 49
- Home ASK SHOW LIST ASK ABOUT AN AREA NEW CHAT Recent Nothing yet...
- Memory What I remember Commitments Got to know me EricTech prefers the assistant to respond 1 EricTech maintains a "second brain" / LLM w... Forget everything
- Abilities Skills Connections Routines add-and-screen Add Eric's animated YouTube end screen (SUBSCRI... View add-lead-magnet Register a free.erictech.ca MagnetGate lead ma... View add-meeting The one door into the meeting corpus. Save, it... View add-ticket Create, revise, or comment on tickets on the e... View ailabs Turn Eric's voiceover or recording into a full... View ask-matt Ask which skill or flow fits your situation. A... View ask-the-board Use when the user says /ask-the-board, ask the... View bookzero-riso-ledger Use when making any BookZero blog cover, balan... View 150 skills 1 / 2M
- Abilities Skills Connections Routines add-and-screen Add Eric's animated YouTube end screen (SUBSCRI... View add-lead-magnet Register a free.erictech.ca MagnetGate lead ma... View add-meeting The one door into the meeting corpus. Save, it... View add-ticket Create, revise, or comment on tickets on the e... View ailabs Turn Eric's voiceover or recording into a full... View ask-matt Ask which skill or flow fits your situation. A... View ask-the-board Use when the user says /ask-the-board, ask the... View bookzero-riso-ledger Use when making any BookZero blog cover, balan... View 150 skills 1 / 2M
- Abilities Skills Connections Routines Connections Apps like Linear and Notion I can use for you. No apps connected yet. CONNECT AN APP
- Abilities Skills Connections Routines Routines Things I do on my own through the day. Morning briefing The first time you talk to me each day, I start with what's due. Focus distractions Say "focus for 30 minutes". I watch for: Say "focus for 30 minutes". I watch for: reddit.com, x.com... Edit Scheduled jobs Work an agent does for you at set times. Ask me to schedule one. No scheduled jobs yet.
- Model Default Hybrid Subagents Backups Accounts Which AI answers you. GPT-4.2 Sol EFFORT Off Low Medium High Extra Max Ultra Higher is smarter but slower. Lite mode For small or local models. Fewer features.
- Appearance Look Size Each look has its own name and voice. JARVIS GlayOS Ultren Sarah Adrian Rita X
- Speaking Voice mode How I talk with you. Classic Live Spoken replies Hear me as well as read me. Text only Voice and text VOICE PROVIDER Fish Audio Gemini VoiceStudio VOICE MODEL Drama 3 S2.1 Pro No credit left, so it's on Fish's free tier Fish Audio key Saved in your keychain Change Remove
- This is how I sound.
- Speaking Voice mode How I talk with you. Classic Live Spoken replies Hear me as well as read me. Text only Voice and text VOICE FOR JARVIS Charon - Informative VOICE MODEL Flash Lite Flash Quick. Costs less.
- Listening Talking Hands-Free Speak instead of typing. Voice control Hold ^ to talk MICROPHONE Automatic (MacBook Pro Microphone) Mute Mac while talking Other sounds go quiet while you talk SPEAK IN The language you talk to me in. Automatic (my Mac's languages)
- Shortcuts Talk to me Hold to talk. Tap to listen hands-free. Hold and circle something to mark it. Try it: hold ^ and say hi Type to me Tap, then type. Show or hide me Bring me back any time. Ask about an area Drag a box, then ask.
- General Sound effects Where I appear Beside your cursor, or from the top of the screen. Beside the cursor Capsule Notch Game mode In a fullscreen game, I move to a panel at the edge of the screen. Allow file edits and commands Change files and run commands Skip Allow prompts Go ahead without asking first. Blocked steps stay blocked. Learn skills After a long task that worked, I keep the how-to for next time. Open at login
- Second brain A folder of your notes I work from: its rules, files and skills. In use /Users/erictech/Desktop/EricOS Found: raw, context (wiki), research, projects, skills Use an existing folder Create a new one Locations Outside the root is fine while it is in your home folder. Root /Users/erictech/Desktop/EricOS Found Choose folder... Raw evidence /Users/erictech/Desktop/EricOS/_r... Found Choose folder... Context (wiki) /Users/erictech/Desktop/EricOS/_c... Found Choose folder... Research /Users/erictech/Desktop/EricOS/_r... Found Choose folder... Projects /Users/erictech/Desktop/EricOS/_p... Found Choose folder... Agents folder /Users/erictech/Desktop/EricOS/_a... Found Choose folder...
- Second brain A folder of your notes I work from: its rules, files and skills. In use /Users/erictech/Desktop/EricOS Found: raw, context (wiki), research, projects, skills Use an existing folder Create a new one Locations Outside the root is fine while it is in your home folder. Root /Users/erictech/Desktop/EricOS Found Choose folder... Raw evidence /Users/erictech/Desktop/EricOS/_r... Found Choose folder... Context (wiki) /Users/erictech/Desktop/EricOS/_c... Found Choose folder... Research /Users/erictech/Desktop/EricOS/_r... Found Choose folder... Projects /Users/erictech/Desktop/EricOS/_p... Found Choose folder... Agents folder /Users/erictech/Desktop/EricOS/_a... Found Choose folder...
- What's new v0.2.11 The lit 4 are what's new in this update. No more "sent" that wasn't FIXED Nov 27, 2026 • v0.2.11 When I can't confirm typing landed, I check the screen before saying a reply was sent. Diagrams get drawn FIXED Nov 27, 2026 • v0.2.11 Asking me to draw a diagram now draws it, instead of starting a skill first. Effort warns when it's slow IMPROVED Picking Max or Ultra effort now says answers can take a minute. Reply boxes found by name FIXED Nov 27, 2026 • v0.2.11 A field shown as "Add a reply..." now matches when I'm asked for "Add a reply..." 1 / 49
- Jarvis Talk to your computer like Jarvis. It sees your screen, points, draws, clicks and calls tools, all grounded in your second brain.
- Jarvis Talk to your computer like Jarvis. It sees your screen, points, draws, clicks and calls tools, all grounded in your second brain. macOS Windows Linux desktop Gemini Claude ChatGPT local models license AGPL-3.0
- Star it Join the community
- Install How it works Second brain Models Safety
- README Contributing AGPL-3.0 license Security
- Jarvis Talk to your computer like Jarvis. It sees your screen, points, draws, clicks and calls tools, all grounded in your second brain. macOS Windows Linux desktop Gemini Claude ChatGPT local models license AGPL-3.0
- Star it Join the community
- Install How it works Second brain Models Safety
- Star it Join the community

## Notas

- Etiquetas: jarvis, ia, asistente personal, gemini live, control de ordenador
- Calidad de la transcripción automática: alta
- Procesado por AETERNA en segundo plano con gemini-2.5-flash.
- El texto limpio no conserva estas fichas del original: 12, 16, 19, 31, 32, 33, 34, 35, 41, 42, 43, 44, 54, 55, 24, 47, 52, 57, 14, 28. Revisar con el texto original de abajo.

Posibles errores de transcripción:

- "USS 380" → posible: "USSF-380". Motivo: La transcripción inicial dice 'USS 380', pero la pantalla muestra 'USSF-380 MISSION' y 'USSF-380 Mission'.
- "Javas" → posible: "Jarvis". Motivo: El usuario está hablando de 'Jarvis' y luego se refiere a la clave API como 'Javas', lo cual es probablemente un error de transcripción.
- "JMA" → posible: "Gemini". Motivo: El contexto habla de obtener una clave API de Google AI Studio para Gemini, por lo que 'JMA' es probablemente un error de transcripción de 'Gemini'.
- "Mappogo" → posible: "Matt Pocock". Motivo: El contexto menciona 'Matt Pocock's Claude Code Skills' y luego 'habilidades de Mappogo', lo que sugiere un error de transcripción.

## Texto original

[ 0m0s ] Okay, Jarvis, can you see my current webpage right now?
[ 0m2s ] You are currently on the Space X launches webpage, looking at the USS 380 mission.
[ 0m3s ] [en pantalla] Live - listening. Tap Control-Option or Esc to hang up.
[ 0m4s ] [en pantalla] You are currently on the SpaceX Launches webpage, looking at the USSF-380 Mission.
[ 0m7s ] [en pantalla] T-2D 00:03:59 USSF-380 MISSION
[ 0m8s ] Okay, awesome. ¿Puedes ver lo que estoy resaltando aquí?
[ 0m12s ] Sí, puedo ver claramente el logo de Space X que has resaltado.
[ 0m13s ] [en pantalla] Yes, I can clearly see the SpaceX logo you have highlighted.
[ 0m16s ] Okay, ¿sabes qué tipografía, qué estilo de fuente es este?
[ 0m19s ] El logo de Space X utiliza un diseño personalizado y propietario, en lugar de una fuente estándar disponible públicamente.
[ 0m20s ] [en pantalla] The SpaceX logo uses a custom, proprietary design rather than a publicly available standard font.
[ 0m25s ] Interesante. Okay, ¿puedes echar un vistazo a mi página actual aquí? ¿Ves el código actual?
[ 0m30s ] Sí, veo el compilador e intérprete de JavaScript en línea en OneCompiler ahora mismo.
[ 0m31s ] [en pantalla] Yes, I see the JavaScript Online Compiler and Interpreter on OneCompiler right now.
[ 0m32s ] [en pantalla] OneCompiler
[ 0m33s ] [en pantalla] JS index.js
[ 0m34s ] [en pantalla] Console I/O AI Agent
[ 0m35s ] [en pantalla] 3 -1
[ 0m35s ] Okay, quiero que escribas un código de búsqueda binaria en JavaScript y lo compiles.
[ 0m39s ] Entendido, en OneCompiler.
[ 0m41s ] [en pantalla] On it, in OneCompiler.
[ 0m42s ] Los tres ejemplos se ejecutaron en OneCompiler. La búsqueda encontró el ocho en el índice tres y devolvió menos uno tanto para el valor que faltaba como para el array vacío.
[ 0m42s ] [en pantalla] // Search a numeric array sorted in ascending order. function binarySearch(nums, target) { let lo = 0, hi = nums.length - 1; while (lo <= hi) { const mid = Math.floor((lo + hi) / 2); if (nums[mid] === target) return mid; if (nums[mid] < target) lo = mid + 1; else hi = mid - 1; } return -1; } const nums = [2, 4, 6, 8, 10]; console.log('Find 8:', binarySearch(nums, 8)); // 3 console.log('Find 5:', binarySearch(nums, 5)); // -1 console.log('Empty array:', binarySearch([], 8)); // -1
[ 0m43s ] [en pantalla] Console Find 8: 3 Find 5: -1 Empty array: -1
[ 0m44s ] [en pantalla] All three examples ran in OneCompiler. The search found eight at index three and returned minus one for both the missing value and the empty array.
[ 0m50s ] Okay, ¿puedes dibujar un diagrama que me muestre exactamente cómo funciona la búsqueda binaria?
[ 0m54s ] El array está ordenado, por lo que el valor central te indica si debes detenerte, ir a la izquierda o ir a la derecha. Seis es demasiado pequeño. Así que mantenemos el ocho y el diez. El siguiente valor central es el ocho, en el índice tres.
[ 0m55s ] [en pantalla] binary search: halve the range Start: lo = 0, hi = nums.len - 1 Is lo <= hi? No: Range empty: return -1 Yes: mid = Math.floor((lo + hi) / 2) Compare nums[mid] with target Match: Return mid (the index) Too small: Keep right: lo = mid + 1 Too big: Keep left: hi = mid - 1 Repeat
[ 1m0s ] [en pantalla] 2, 4, 6, 8, 10 lo = 0, hi = 4 middle is 6 at index 2 6 < 8, so keep right 8, 10 lo = 3, hi = 4 middle is 8 at index 3 8 matches the target Return 3
[ 1m4s ] Okay, Jarvis, ¿puedes responder a este comentario de aquí?
[ 1m7s ] YouTube confirmó la respuesta al primer comentario de @nagappanm: "Gracias por ver".
[ 1m7s ] [en pantalla] YouTube confirmed the reply to @nagappanm's 'First' comment: 'Thank you for watching.'
[ 1m8s ] [en pantalla] Comments Viewer posts Mentions
[ 1m8s ] [en pantalla] Published Most relevant Search Response status: Unresponded
[ 1m9s ] [en pantalla] Comment type: Videos, Shorts, +1 more
[ 1m9s ] [en pantalla] Comment Content
[ 1m10s ] [en pantalla] n @nagappanm 3 hours ago Neutral Other First Reply 0 replies
[ 1m10s ] [en pantalla] Eric W Tech 0 seconds ago 96.4K subscribers Reply Add a reply...
[ 1m11s ] [en pantalla] Eric W Tech Thank you for watching.
[ 1m11s ] Jarvis, ¿puedes responder a esta pregunta de aquí en mi Google Doc, de lo que estamos viendo ahora mismo?
[ 1m15s ] Rellené el primer espacio en blanco con Eric W.
[ 1m15s ] [en pantalla] 1. What is my name? - Eric W
[ 1m16s ] [en pantalla] 2. What is my YouTube Channel Name? Eric W
[ 1m16s ] [en pantalla] 3. What's today's date?
[ 1m17s ] [en pantalla] I filled in the first blank with Eric W.
[ 1m18s ] Okay, lo que estás viendo aquí es Jarvis, que es tu asistente de voz de IA que he construido.
[ 1m19s ] [en pantalla] README Contributing AGPL-3.0 license Security
[ 1m20s ] [en pantalla] Jarvis Talk to your computer like Jarvis. It sees your screen, points, draws, clicks and calls tools, all grounded in your second brain.
[ 1m23s ] [en pantalla] WHAT IT DOES A video call with AI
[ 1m23s ] [en pantalla] Hi Chelsea, here's your daily rundown Submit your $1,000,000 security deposit for the best flat apartment by the end of the day, April 25. To secure the lease. Reminder Browse deposit
[ 1m24s ] [en pantalla] What are the best running shoes for my type of stride and training needs?
[ 1m25s ] [en pantalla] Video call Talk to it Share your screen Cut in
[ 1m25s ] [en pantalla] Eric Tech
[ 1m25s ] Y este Jarvis es diferente en comparación con cualquier Jarvis que hayas visto porque puede abrir tu navegador, puede tener acceso a tus notas,
[ 1m26s ] [en pantalla] THE CATCH It can't touch your stuff
[ 1m27s ] [en pantalla] Open your browser Read your notes Control your computer
[ 1m30s ] así como usar cualquier herramienta, habilidad o flujo de trabajo que hayas construido en tu máquina local.
[ 1m34s ] Y la experiencia que obtienes al hablar con este Jarvis es realmente diferente porque debajo de él estamos usando dos variaciones diferentes.
[ 1m34s ] [en pantalla] LEVEL 1 - TWO WAYS TO TALK TO AI Most AI voice reads. Gemini Live hears. CLASSIC - ONE WAY You Speech->text Gemini Text->speech It LIVE - BOTH WAYS you Gemini Live it It hears tone, pauses, energy.
[ 1m41s ] Y una de las variaciones es algo que probablemente hayas visto en todo Internet, que son las opciones clásicas que van en una dirección.
[ 1m44s ] [en pantalla] Eric Tech
[ 1m47s ] Significa que una vez que le dices algo a Jarvis, tiene que esperar a que termine antes de que digas lo siguiente.
[ 1m52s ] Y con el modo en vivo aquí, que es Gemini Live, en realidad puede detenerse en cualquier momento.
[ 1m57s ] [en pantalla] LEVEL 1 - HOW IT FEELS Takes turns, or cut in anytime CLASSIC You talk thinking... It talks you wait LIVE You talk It talks You cut in it stops Jarvis now does both.
[ 1m57s ] Así, la experiencia de hablar con nuestro agente de voz es mucho más fluida.
[ 2m1s ] Así que, por eso, en este vídeo te voy a mostrar exactamente cómo puedes instalar este Jarvis en tu máquina local.
[ 2m2s ] [en pantalla] Jarvis Talk to your computer like Jarvis. It sees your screen, points, draws, clicks and calls tools, all grounded in your second brain.
[ 2m5s ] Cómo puedes usar Gemini Live con una experiencia de conversación mucho mejor,
[ 2m5s ] [en pantalla] Brain, memory, hands Memory _context/ projects/ notes/ skills/ reads Brain • Gemini Live acts Hands
[ 2m9s ] así como memorias para saber quién eres,
[ 2m10s ] [en pantalla] Eric Tech
[ 2m10s ] así como controlar tus ordenadores para automatizar muchas de esas tareas.
[ 2m14s ] Así que, esas son las cosas que vamos a cubrir en este vídeo, dicho esto, ¡vamos a ello!
[ 2m17s ] [en pantalla] EricTechPro / jarvis Public Code Issues Pull requests Actions Projects Security and quality Insights
[ 2m17s ] Muy bien, para empezar, lo primero que vamos a hacer aquí es instalar Jarvis en nuestro ordenador local.
[ 2m18s ] [en pantalla] main [feat] jarvis: initial build 84ad690 39 minutes ago
[ 2m19s ] [en pantalla] .githubhooks [feat] jarvis: initial build 39 minutes ago
[ 2m19s ] [en pantalla] .github [feat] jarvis: initial build 39 minutes ago
[ 2m20s ] [en pantalla] About Talk to your computer like Jarvis. It sees your screen, points, draws, clicks and calls tools, all grounded in your second brain. ai-assistant computer-use
[ 2m22s ] Y me aseguraré de poner el repositorio aquí en la descripción de abajo para que puedas tener acceso a él.
[ 2m27s ] [en pantalla] README Contributing AGPL-3.0 license Security
[ 2m27s ] Así que, aquí puedes ver, si bajas, tenemos la sección de instalación.
[ 2m28s ] [en pantalla] Jarvis Talk to your computer like Jarvis. It sees your screen, points, draws, clicks and calls tools, all grounded in your second brain. macOS Windows Linux desktop Gemini Claude ChatGPT local models license AGPL-3.0
[ 2m30s ] [en pantalla] Star it Join the community
[ 2m30s ] [en pantalla] Install How it works Second brain Models Safety
[ 2m30s ] [en pantalla] Install macOS and Linux: curl -fsSL https://raw.githubusercontent.com/EricTechPro/jarvis/main/get.sh | bash
[ 2m31s ] Tenemos dos opciones. Si estás usando Mac OS, simplemente copia este comando.
[ 2m33s ] [en pantalla] Windows (PowerShell): curl.exe -fsSL https://raw.githubusercontent.com/EricTechPro/jarvis/main/get.ps1 | powershell.exe
[ 2m34s ] O si estás usando Windows, puedes usar el siguiente comando para instalarlo.
[ 2m37s ] [en pantalla] Build from source instead: git clone https://github.com/EricTechPro/jarvis.git cd jarvis/showcase/tauri
[ 2m38s ] Así que, como estoy usando Mac, voy a copiar el comando de Mac OS.
[ 2m39s ] [en pantalla] Copied!
[ 2m41s ] Y simplemente voy a abrir una nueva terminal y pegar este comando en ella.
[ 2m45s ] [en pantalla] ~ curl -fsSL https://raw.githubusercontent.com/EricTechPro/jarvis/main/get.sh | bash Jarvis installer -> downloading https://github.com/EricTechPro/jarvis/releases/latest/download/Jarvis-macos-arm64.dmg ######################################################################## 100.0%
[ 2m46s ] Así que, aquí puedes ver que lo va a instalar en mi máquina.
[ 2m49s ] Y una vez que esté completamente instalado, aquí puedes ver que Jarvis está apareciendo.
[ 2m50s ] [en pantalla] Hi, I'm JARVIS. I live on your screen, help with your work and keep you on track. Setup takes about a minute. My look Each has its own voice. Change it in Settings. JARVIS GlayOS Ultren Sarah Adrian Rita X My size Cursor is a little pointer. Default Small Cursor LET'S GO
[ 2m53s ] Ahora, lo primero que voy a hacer aquí es seleccionar el aspecto de Jarvis. Así que, puedes ver que por defecto tenemos este aspecto de aquí.
[ 2m58s ] [en pantalla] OH, GOOD, A NEW TEST.
[ 2m58s ] También podemos elegir un aspecto completamente diferente si quieres. Voy a ir con las opciones predeterminadas.
[ 3m0s ] [en pantalla] AT YOUR SERVICE.
[ 3m1s ] [en pantalla] FUN SIZE!
[ 3m2s ] [en pantalla] TINY POINTER ME!
[ 3m3s ] [en pantalla] FULL SIZE!
[ 3m4s ] En cuanto al tamaño, podemos elegir pequeño, cursor o también podemos ir con la opción predeterminada.
[ 3m9s ] Así que voy a copiar y voy a ir con la opción predeterminada aquí. Y lo siguiente que voy a hacer aquí es seleccionar el permiso.
[ 3m10s ] [en pantalla] Let me help Only used when you ask me something. Microphone So you can talk to me. ALLOW Screen recording So I can see your screen. ALLOW Control apps Fill in forms and click for you. ALLOW Your files Desktop, Documents, Downloads. ALLOW Edit files and run commands Off: I can look, never change. Open at login Start with your computer. CONTINUE
[ 3m12s ] [en pantalla] CLICK ALLOW WHEN IT ASKS!
[ 3m12s ] Así que vamos a darle a Jarvis la capacidad de escuchar mi micrófono para ver lo que estamos diciendo aquí.
[ 3m14s ] [en pantalla] Allow "Jarvis" to access your microphone? Jarvis listens while you hold your talk shortcut. Don't Allow Allow
[ 3m15s ] [en pantalla] YES!
[ 3m16s ] [en pantalla] SETTINGS REOPEN
[ 3m17s ] También vamos a darle la opción de grabar la pantalla para que pueda ver exactamente lo que ocurre en mi pantalla.
[ 3m18s ] [en pantalla] Screen & System Audio Recording Allow the applications below to record the content of your screen and audio, even while using other applications. Borunni Arc ChatGPT Claude Codex Computer Use CuaDriver Discord Firefox Google Chrome python3.11 ScreenBrush Visual Studio Code
[ 3m24s ] Así que, en este caso, voy a añadir Jarvis como permiso.
[ 3m25s ] [en pantalla] Eric Wu Apple Account Suggestions Wi-Fi Bluetooth VPN Battery General Desktop & Dock Displays Menu Bar Siri Spotlight Accessibility App Store
[ 3m26s ] Haz clic en el signo más y voy a añadir Jarvis.
[ 3m27s ] [en pantalla] Privacy & Security is trying to modify your system settings. Touch ID or enter your password to continue with Privacy & Security. Use Password... Cancel
[ 3m29s ] [en pantalla] Applications Jarvis 182 MB Application Today at 5:30 PM
[ 3m30s ] Así que tenemos nuestro Java, haz clic en abrir y vamos a darle a Java la capacidad de ver nuestra pantalla y la grabación de audio.
[ 3m32s ] [en pantalla] Jarvis may not be able to record the contents of your screen until it is quit. You can choose to quit "Jarvis" now, or do it on your own later. Quit & Reopen Later
[ 3m33s ] [en pantalla] Jarvis is requesting to bypass the system private window picker and directly access your screen and audio. This will allow Jarvis to record your screen and system audio, including personal or sensitive information that may be visible or directly accessible to you. Allow Open System Settings
[ 3m34s ] [en pantalla] Screen & System Audio Recording Allow the applications below to record the content of your screen and audio, even while using other applications. Borunni Arc ChatGPT Claude Codex Computer Use CuaDriver Discord Firefox Google Chrome Jarvis python3.11 ScreenBrush Visual Studio Code
[ 3m38s ] Y lo siguiente que tenemos aquí es que tenemos nuestras aplicaciones controladas. Así que vamos a hacer que Java controle las aplicaciones que tenemos en nuestro ordenador.
[ 3m43s ] [en pantalla] Drag me into the list above. Already there? Just switch me on.
[ 3m44s ] [en pantalla] Jarvis
[ 3m45s ] Así que, en este caso, vamos a arrastrar Jarvis a nuestro permiso aquí y vamos a hacer clic en permitir y ahora puedes ver que tenemos Jarvis controlando las aplicaciones que tenemos.
[ 3m54s ] Muy bien, una vez hecho esto, lo siguiente que vamos a hacer aquí es hacer que Java acceda a nuestros archivos.
[ 3m55s ] [en pantalla] Let me help Only used when you ask me something. Microphone ALREADY ALLOWED Screen recording ALREADY ALLOWED Control apps ALLOWED Your files Desktop, Documents, Downloads. ALLOW Edit files and run commands Off: I can look, never change. Open at login Start with your computer. CONTINUE
[ 3m58s ] [en pantalla] CLICK OK WHEN IT ASKS!
[ 3m58s ] Así que, en este caso, voy a hacer clic en tus archivos, hacer clic en permitir y simplemente vamos a hacer que acceda a nuestros directorios de archivos.
[ 4m0s ] [en pantalla] Device Control and Data Access Apps with this access can view and send email, edit contacts and photos, monitor your keyboard, track app on your Mac, and more. Borunni Arc ChatGPT Claude Codex Computer Use CuaDriver Discord Firefox Google Chrome Jarvis python3.11 ScreenBrush Visual Studio Code
[ 4m1s ] [en pantalla] Jarvis would like to access files in your Desktop folder. Jarvis reads files in Documents when you ask it to. Don't Allow Allow
[ 4m4s ] ¿De acuerdo? Así que cosas como nuestras carpetas de escritorio, documentos, así que digamos que tienes tus contactos, esto va a ser muy importante para que Java acceda a eso.
[ 4m10s ] [en pantalla] GOT IT!
[ 4m10s ] Ahora, lo que vamos a hacer aquí es darle a Java el cerebro, así que tenemos la opción de clásico o podemos ir con la opción en vivo.
[ 4m11s ] [en pantalla] Give me a brain Classic Type or talk, any AI you have Live Talk out loud in real time, uses Gemini Sign in with an AI account you have. Using GG Coder? You're already in. Claude Anthropic ChatGPT OpenAI Gemini Google Use an API key instead Your messages, and screenshots when you ask about the screen, go to the AI provider you pick, under its privacy policy. Skip for now CONTINUE
[ 4m19s ] Así que, clásico y eligiendo cualquier modelo que te guste, GCC o Gemini, y la opción en vivo aquí vamos a usar Gemini Live.
[ 4m25s ] [en pantalla] CON. REAL-TIME TALK!
[ 4m25s ] Ahora, muy rápidamente, un repaso rápido de la diferencia entre clásico y en vivo.
[ 4m26s ] [en pantalla] LEVEL 1 - TWO WAYS TO TALK TO AI Most AI voice reads. Gemini Live hears. CLASSIC - ONE WAY You Speech->text Gemini Text->speech It LIVE - BOTH WAYS you Gemini Live it It hears tone, pauses, energy.
[ 4m29s ] Clásico es una opción unidireccional, así que tienes que esperar a que genere la respuesta antes de decir lo siguiente.
[ 4m39s ] Pero para la opción en vivo aquí es completamente diferente porque es bidireccional.
[ 4m39s ] [en pantalla] Eric Tech
[ 4m39s ] No tienes que esperar a que el habla se convierta en texto.
[ 4m42s ] El modelo aquí puede tomar el habla como entrada y también generar el habla como salida.
[ 4m47s ] Y la parte más importante aquí es que no tiene que esperar a que termine antes de generar lo siguiente.
[ 4m53s ] Así que puedes pausarlo en cualquier momento que quieras, lo que hace que la experiencia en vivo sea realmente natural.
[ 4m57s ] Así que para esta demostración, vamos a ir con la opción en vivo.
[ 4m58s ] [en pantalla] Give me a brain Classic Type or talk, any AI you have Live Talk out loud in real time, uses Gemini Live talks through Gemini. Paste a Gemini API key. It is free to go. Paste your Gemini API key Get a free key Paste API key SAVE Your messages, and screenshots when you ask about the screen, go to the AI provider you pick, under its privacy policy. Skip for now CONTINUE
[ 5m0s ] Y ahora vamos a ver cómo podemos obtener nuestra clave API de JMA.
[ 5m2s ] [en pantalla] Google AI Studio API Keys Key Project Created Billing Tier Gemini API Key Nov 15, 2026 My Billing Account Tier 2
[ 5m2s ] Así que, simplemente, todo lo que tenemos que hacer aquí es ir a Google A Studio y aquí puedes ver en la parte superior derecha, tenemos nuestra clave API de creación.
[ 5m8s ] [en pantalla] Create API key
[ 5m9s ] [en pantalla] Create a new key Name your key Gemini API Key Choose an imported project BookKeepersAI Import project Create project BookKeepersAI BookKeepersAI-App BookZero-AI-API EricTech Cancel Create key
[ 5m9s ] Así que aquí vamos a seleccionar nuestros proyectos. Si no tienes un proyecto, simplemente crea un proyecto y vamos a darle a nuestra clave aquí, la vamos a llamar Javas y vamos a crear nuestra clave.
[ 5m17s ] [en pantalla] Create a new key
[ 5m19s ] Ahora, una vez que tengamos nuestra clave aquí, simplemente vamos a copiar esa clave y la vamos a poner dentro de nuestro Javas.
[ 5m23s ] [en pantalla] How should I reply? Text shows in my bubbles. Voice also says it out loud. Change it any time in the Jarvis panel. Text only Answers in my bubbles Voice + text Voice is on Spoken by Fish Audio Gemini VoiceStudio Voice Charon - Informative Using your Gemini AI key. Use a different one Auto-listen Mic opens when I ask you something. Make word Say "Hey Jarvis" to talk. Mic stays on. CONTINUE
[ 5m24s ] Impresionante. Así que una vez que tengamos nuestra clave lista, lo siguiente que vamos a hacer aquí es controlar cómo sonará el controlador.
[ 5m28s ] O bien puede ser solo salida de texto, o también podemos controlar cómo suena aquí.
[ 5m32s ] Así que, o bien puedes usar Gemini aquí o otros proveedores. Simplemente vamos a ir con la opción de Gemini aquí.
[ 5m36s ] Así que, en este caso, vamos a seleccionar la voz.
[ 5m38s ] [en pantalla] THIS IS HOW I SOUND.
[ 5m38s ] Así que aquí puedes ver que para la voz podemos seleccionar diferentes opciones.
[ 5m42s ] Así que, adelante y prueba cuál suena mejor y simplemente elige la voz correcta para la voz de Gemini.
[ 5m47s ] [en pantalla] Speaking Voice mode How I talk with you. Classic Live Spoken replies Hear me as well as read me. Text only Voice and text VOICE PROVIDER Fish Audio Gemini VoiceStudio VOICE FOR JARVIS Charon - Informative VOICE MODEL Flash Lite Flash Quick. Costs less.
[ 5m49s ] [en pantalla] This is how I sound.
[ 5m50s ] ¿De acuerdo? Así que voy a ir con este de aquí, suena más a Jarvis. Voy a ir con esa opción.
[ 5m54s ] [en pantalla] Here's what I can do Watch me draw on your desktop. TRY ME OUT Search the web Answers, with where they came from. Graphs Numbers turned into charts. Timelines Events in order, at a glance. Science Molecules drawn from their formula. 3D models Little models that turn. Plans and lists To-dos that keep you on track. CONTINUE
[ 5m55s ] Y lo siguiente que vamos a hacer aquí, puedes ver que te da una visión general de lo que realmente puede hacer, como buscar en la web, dibujar líneas, modelos 3D y mucho más.
[ 6m4s ] [en pantalla] WANT TO SEE?
[ 6m4s ] Así que, en este caso, simplemente vamos a hacer clic en continuar aquí y ahora llegamos a las teclas de acceso directo.
[ 6m5s ] [en pantalla] Your shortcuts These work from anywhere. Change them if you like. Talk to me Hold to talk. Tap to listen hands-free. Hold and circle something to mark it. Try it: hold ^ and say hi Type to me Tap, then type. Show or hide me Bring me back any time. Ask about an area Drag a box, then ask. CONTINUE
[ 6m8s ] Así que, muy rápidamente, para los atajos, puedes ver que tenemos la opción de controlar la tecla.
[ 6m13s ] [en pantalla] TRY TALKING TO ME!
[ 6m13s ] Así que aquí puedes ver que por defecto estamos seleccionando el control y las opciones. Así que si mantienes esa tecla y o simplemente haces clic en esa tecla, simplemente activará Java.
[ 6m20s ] [en pantalla] QUESTION 1 OF 4 Getting to know you THINKING Type your answer... Or hold and talk Skip these questions SEND
[ 6m21s ] Muy bien, una vez que tengamos eso configurado, lo siguiente que vamos a hacer es ver cómo podemos usarlo.
[ 6m22s ] [en pantalla] Channel content - YouTube Studio Cards Select a type of card to begin: Video Playlist Channel Link
[ 6m25s ] [en pantalla] removing the mutator.js mutant proper description assessment for image editor. Excellent! The skill passes validation. Now for's package is to upload the zip file. Packaging the image editor skill into a zip file. Process of the image editor skill is complete and ready to use. Files in /tmp/image-editor.zip. Image Editor Multi Complete
[ 6m26s ] [en pantalla] 04:03:17 Undo Redo
[ 6m26s ] Así que, en este caso, voy a hacer clic en la opción de control y puedes ver que tenemos nuestro Java abierto.
[ 6m29s ] [en pantalla] Live - listening. Tap Control-Option or Esc to hang up.
[ 6m29s ] Así que, hola Java, ¿cómo va hoy?
[ 6m31s ] está funcionando sin problemas y estoy a tu servicio hoy.
[ 6m32s ] [en pantalla] is running smoothly and I am at your service today.
[ 6m34s ] Impresionante. Así que, Jarvis, ¿puedes mirar mi pantalla actual? ¿Ves que tenemos un pop-up de Moto y estas son mis tarjetas de información?
[ 6m41s ] [en pantalla] On it, checking your screen.
[ 6m41s ] Entendido, revisando tu pantalla.
[ 6m43s ] Sí, veo el modal de tarjetas de información abierto y listo para que selecciones un tipo.
[ 6m44s ] [en pantalla] Yes, I see the info cards modal open and ready for you to select a type.
[ 6m48s ] Impresionante. Así que, quiero que añadas los siguientes vídeos y si echas un vistazo a mi otra pestaña, que es mi Google Doc,
[ 6m51s ] [en pantalla] ## Info Cards CARD 1 Card: I Built a Self-Improving Software Factory Link: https://www.youtube.com/watch?v=aggJvNlZXFA Time: 1:22 Teaser: One agent Cue: "So one good agent, like Claude Code, can already do lots of jobs." CARD 2 Card: Claude Skills Explained: 4 Skills to 10x Your Coding Workflow Link: https://www.youtube.com/watch?v=qPC1GQQGgS0 Time: 1:40 Teaser: Skills 101 Cue: "So what is a skill? Essentially, it's just a folder." CARD 3 Card: Matt Pocock's Claude Code Skills Best Superpowers New Link: https://www.youtube.com/watch?v=B03wM8JjFPM Time: 5:51 Teaser: Matt's skills Cue: "and some are one line, like Grill Me by Matt Pocock." CARD 4 Card: Karpathy's Skill Just Fixed Claude Code's Biggest Problem Link: https://www.youtube.com/watch?v=EngjFrewVSA Time: 8:15 Teaser: Free skill Cue: "Level 5 is using skills other people made, because a lot of them are free." CARD 5 Card: Anthropic's New Rules Break Most Claude Code Setups Link: https://www.youtube.com/watch?v=rb_cljx-Fe Time: 9:10 Teaser: New rules Cue: "And rules written for older models get in the way."
[ 6m53s ] y tengo un montón de tarjetas de información aquí, que puedes ver que tenemos el nombre del vídeo, el enlace, así como cuándo y también el teaser.
[ 7m1s ] Así que, ¿crees que podrías añadir esas cinco tarjetas aquí en mi modo para el estudio de YouTube?
[ 7m8s ] [en pantalla] Channel content - YouTube Studio Cards Select a type of card to begin: Video Playlist Channel Link
[ 7m9s ] Déjame buscar esos detalles.
[ 7m12s ] Sí.
[ 7m12s ] Por favor, ve al Google Doc para obtener los vídeos y añadir esos vídeos uno por uno aquí en mi modo de tarjeta de información.
[ 7m20s ] Me encargaré de eso con mi operador y te actualizaré en breve.
[ 7m24s ] [en pantalla] To fetch full content, press and hold
[ 7m24s ] Impresionante. Así que aquí puedes ver que Gemini ha delegado completamente la tarea a un subagente y básicamente ha intentado navegar entre diferentes pestañas aquí y añadir todas las tarjetas de información a estos vídeos.
[ 7m25s ] [en pantalla] Video card Video: I Built a Self-Improving Software Factory Custom message (optional) Teaser text (optional) One agent Video card 01:40:00
[ 7m31s ] [en pantalla] ## Info Cards CARD 1 Card: I Built a Self-Improving Software Factory Link: https://www.youtube.com/watch?v=aggJvNlZXFA Time: 1:22 Teaser: One agent Cue: "So one good agent, like Claude Code, can already do lots of jobs." CARD 2 Card: Claude Skills Explained: 4 Skills to 10x Your Coding Workflow Link: https://www.youtube.com/watch?v=qPC1GQQGgS0 Time: 1:40 Teaser: Skills 101 Cue: "So what is a skill? Essentially, it's just a folder." CARD 3 Card: Matt Pocock's Claude Code Skills Best Superpowers New Link: https://www.youtube.com/watch?v=B03wM8JjFPM Time: 5:51 Teaser: Matt's skills Cue: "and some are one line, like Grill Me by Matt Pocock." CARD 4 Card: Karpathy's Skill Just Fixed Claude Code's Biggest Problem Link: https://www.youtube.com/watch?v=EngjFrewVSA Time: 8:15 Teaser: Free skill Cue: "Level 5 is using skills other people made, because a lot of them are free." CARD 5 Card: Anthropic's New Rules Break Most Claude Code Setups Link: https://www.youtube.com/watch?v=rb_cljx-Fe Time: 9:10 Teaser: New rules Cue: "And rules written for older models get in the way."
[ 7m32s ] [en pantalla] Video card Video: I Built a Self-Improving Software Factory Custom message (optional) Teaser text (optional) One agent Video card 01:40:00
[ 7m33s ] Así que puedes ver la hora exacta, así como el teaser, que es el texto que tenemos para cada una de esas tarjetas de información,
[ 7m39s ] [en pantalla] ## Info Cards CARD 1 Card: I Built a Self-Improving Software Factory Link: https://www.youtube.com/watch?v=aggJvNlZXFA Time: 1:22 Teaser: One agent Cue: "So one good agent, like Claude Code, can already do lots of jobs." CARD 2 Card: Claude Skills Explained: 4 Skills to 10x Your Coding Workflow Link: https://www.youtube.com/watch?v=qPC1GQQGgS0 Time: 1:40 Teaser: Skills 101 Cue: "So what is a skill? Essentially, it's just a folder." CARD 3 Card: Matt Pocock's Claude Code Skills Best Superpowers New Link: https://www.youtube.com/watch?v=B03wM8JjFPM Time: 5:51 Teaser: Matt's skills Cue: "and some are one line, like Grill Me by Matt Pocock." CARD 4 Card: Karpathy's Skill Just Fixed Claude Code's Biggest Problem Link: https://www.youtube.com/watch?v=EngjFrewVSA Time: 8:15 Teaser: Free skill Cue: "Level 5 is using skills other people made, because a lot of them are free." CARD 5 Card: Anthropic's New Rules Break Most Claude Code Setups Link: https://www.youtube.com/watch?v=rb_cljx-Fe Time: 9:10 Teaser: New rules Cue: "And rules written for older models get in the way."
[ 7m43s ] [en pantalla] Video card Video: I Built a Self-Improving Software Factory Custom message (optional) Teaser text (optional) One agent Video card 01:40:00
[ 7m43s ] se ha añadido correctamente a los detalles del vídeo. ¿De acuerdo? Y también lo ha guardado, así que todo parece bastante bien.
[ 7m48s ] ¿De acuerdo? Así que así es como puedes hacer que Gemini controle tu ordenador en tu escritorio y también interrumpirlo en cualquier momento.
[ 7m55s ] ¿De acuerdo? Así que toda la experiencia aquí es realmente en vivo, como tener una conversación con otra persona.
[ 8m0s ] Y además, también puedo probarlo haciendo una tarea sencilla como: "Oye, Jarvis, ¿puedes abrir una nueva pestaña y mostrarme cómo será el tiempo mañana?"
[ 8m3s ] [en pantalla] Live - listening. Tap Control-Option or Esc to hang up.
[ 8m7s ] Por supuesto, abriendo esa pestaña para ti ahora.
[ 8m7s ] [en pantalla] The Weather Network weather.com/vancouverbc
[ 8m8s ] [en pantalla] Orange Warning: Coastal Flooding
[ 8m9s ] [en pantalla] Popular Hourly 13°C Partly cloudy High 13°C Low 9°C High-level cloud continue Thursday
[ 8m10s ] [en pantalla] Today's Conditions November 22, 2023
[ 8m10s ] [en pantalla] 7 Days Afternoon Overnight
[ 8m11s ] [en pantalla] Featured Videos
[ 8m11s ] [en pantalla] Outdoor Wellbeing
[ 8m12s ] [en pantalla] Your Weather, Your Way - Powered By IBM
[ 8m12s ] [en pantalla] BLACK FRIDAY IS ON Don't miss savings on phones and plans. Shop Now
[ 8m12s ] La página del tiempo de Vancouver ya está abierta en tu navegador.
[ 8m13s ] [en pantalla] The weather page for Vancouver is now open in your browser.
[ 8m13s ] Y además, también puedes abrir la parte superior aquí para acceder a la aplicación y puedes ver que tenemos la página de inicio, ¿verdad?
[ 8m15s ] [en pantalla] Jarvis v0.2.11 UPDATES OFF Quit
[ 8m16s ] [en pantalla] Home Memory Abilities Model Appearance Speaking Listening Shortcuts General Second brain What's new
[ 8m17s ] [en pantalla] What's new v0.2.11 The lit 4 are what's new in this update. No more "sent" that wasn't FIXED Nov 27, 2026 • v0.2.11 When I can't confirm typing landed, I check the screen before saying a reply was sent. Diagrams get drawn FIXED Nov 27, 2026 • v0.2.11 Asking me to draw a diagram now draws it, instead of starting a skill first. Effort warns when it's slow IMPROVED Picking Max or Ultra effort now says answers can take a minute. Reply boxes found by name FIXED Nov 27, 2026 • v0.2.11 A field shown as "Add a reply..." now matches when I'm asked for "Add a reply..." 
[ 8m18s ] [en pantalla] Home ASK SHOW LIST ASK ABOUT AN AREA NEW CHAT Recent Nothing yet...
[ 8m19s ] Podemos ver las memorias, así como las habilidades, ¿verdad?
[ 8m20s ] [en pantalla] Memory What I remember Commitments Got to know me EricTech prefers the assistant to respond 1 EricTech maintains a "second brain" / LLM w... Forget everything
[ 8m22s ] [en pantalla] Abilities Skills Connections Routines add-and-screen Add Eric's animated YouTube end screen (SUBSCRI... View add-lead-magnet Register a free.erictech.ca MagnetGate lead ma... View add-meeting The one door into the meeting corpus. Save, it... View add-ticket Create, revise, or comment on tickets on the e... View ailabs Turn Eric's voiceover or recording into a full... View ask-matt Ask which skill or flow fits your situation. A... View ask-the-board Use when the user says /ask-the-board, ask the... View bookzero-riso-ledger Use when making any BookZero blog cover, balan... View 150 skills 1 / 2M
[ 8m22s ] Así que estas son todas las habilidades que tenemos de nuestros directorios actuales de nuestro segundo cerebro.
[ 8m24s ] [en pantalla] Abilities Skills Connections Routines add-and-screen Add Eric's animated YouTube end screen (SUBSCRI... View add-lead-magnet Register a free.erictech.ca MagnetGate lead ma... View add-meeting The one door into the meeting corpus. Save, it... View add-ticket Create, revise, or comment on tickets on the e... View ailabs Turn Eric's voiceover or recording into a full... View ask-matt Ask which skill or flow fits your situation. A... View ask-the-board Use when the user says /ask-the-board, ask the... View bookzero-riso-ledger Use when making any BookZero blog cover, balan... View 150 skills 1 / 2M
[ 8m27s ] Así que todas las habilidades como las habilidades de Mappogo, las
[ 8m30s ] [en pantalla] Abilities Skills Connections Routines add-and-screen Add Eric's animated YouTube end screen (SUBSCRI... View add-lead-magnet Register a free.erictech.ca MagnetGate lead ma... View add-meeting The one door into the meeting corpus. Save, it... View add-ticket Create, revise, or comment on tickets on the e... View ailabs Turn Eric's voiceover or recording into a full... View ask-matt Ask which skill or flow fits your situation. A... View ask-the-board Use when the user says /ask-the-board, ask the... View bookzero-riso-ledger Use when making any BookZero blog cover, balan... View 150 skills 1 / 2M
[ 8m31s ] habilidades de notas de reuniones están todas ahí dentro.
[ 8m32s ] [en pantalla] Abilities Skills Connections Routines Connections Apps like Linear and Notion I can use for you. No apps connected yet. CONNECT AN APP
[ 8m33s ] Conexiones, si quieres conectarte a alguna aplicación, rutinas que estarán programadas.
[ 8m35s ] [en pantalla] Abilities Skills Connections Routines Routines Things I do on my own through the day. Morning briefing The first time you talk to me each day, I start with what's due. Focus distractions Say "focus for 30 minutes". I watch for: Say "focus for 30 minutes". I watch for: reddit.com, x.com... Edit Scheduled jobs Work an agent does for you at set times. Ask me to schedule one. No scheduled jobs yet.
[ 8m37s ] Modelo aquí, puedes ver que podemos cambiarlo a cualquier modelo que nos guste, así como los esfuerzos.
[ 8m38s ] [en pantalla] Model Default Hybrid Subagents Backups Accounts Which AI answers you. GPT-4.2 Sol EFFORT Off Low Medium High Extra Max Ultra Higher is smarter but slower. Lite mode For small or local models. Fewer features.
[ 8m41s ] La apariencia aquí, puedes cambiarla a cualquier avatar que te guste, hablando.
[ 8m42s ] [en pantalla] Appearance Look Size Each look has its own name and voice. JARVIS GlayOS Ultren Sarah Adrian Rita X
[ 8m44s ] [en pantalla] Speaking Voice mode How I talk with you. Classic Live Spoken replies Hear me as well as read me. Text only Voice and text VOICE PROVIDER Fish Audio Gemini VoiceStudio VOICE MODEL Drama 3 S2.1 Pro No credit left, so it's on Fish's free tier Fish Audio key Saved in your keychain Change Remove
[ 8m45s ] Así que, como dije antes, puedes usar la opción clásica o también puedes ir con la opción en vivo de Gemini, ¿de acuerdo?
[ 8m50s ] Si vas con la opción de Gemini aquí, probablemente usarás la voz de Gemini.
[ 8m52s ] [en pantalla] Speaking Voice mode How I talk with you. Classic Live Spoken replies Hear me as well as read me. Text only Voice and text VOICE FOR JARVIS Charon - Informative VOICE MODEL Flash Lite Flash Quick. Costs less.
[ 8m53s ] Así que haces clic en eso, puedes elegir cualquier voz que te guste.
[ 8m56s ] [en pantalla] This is how I sound.
[ 8m57s ] ¿De acuerdo? Y luego, además, para escuchar, puedes ver que tenemos diferentes para la fuente.
[ 8m58s ] [en pantalla] Listening Talking Hands-Free Speak instead of typing. Voice control Hold ^ to talk MICROPHONE Automatic (MacBook Pro Microphone) Mute Mac while talking Other sounds go quiet while you talk SPEAK IN The language you talk to me in. Automatic (my Mac's languages)
[ 9m1s ] [en pantalla] Shortcuts Talk to me Hold to talk. Tap to listen hands-free. Hold and circle something to mark it. Try it: hold ^ and say hi Type to me Tap, then type. Show or hide me Bring me back any time. Ask about an area Drag a box, then ask.
[ 9m2s ] Atajos, generales,
[ 9m3s ] [en pantalla] General Sound effects Where I appear Beside your cursor, or from the top of the screen. Beside the cursor Capsule Notch Game mode In a fullscreen game, I move to a panel at the edge of the screen. Allow file edits and commands Change files and run commands Skip Allow prompts Go ahead without asking first. Blocked steps stay blocked. Learn skills After a long task that worked, I keep the how-to for next time. Open at login
[ 9m4s ] segundo cerebro, ¿verdad? Aquí es donde puedes cambiar los directorios para las raíces, para el crudo, para el contexto, que es la única wiki.
[ 9m5s ] [en pantalla] Second brain A folder of your notes I work from: its rules, files and skills. In use /Users/erictech/Desktop/EricOS Found: raw, context (wiki), research, projects, skills Use an existing folder Create a new one Locations Outside the root is fine while it is in your home folder. Root /Users/erictech/Desktop/EricOS Found Choose folder... Raw evidence /Users/erictech/Desktop/EricOS/_r... Found Choose folder... Context (wiki) /Users/erictech/Desktop/EricOS/_c... Found Choose folder... Research /Users/erictech/Desktop/EricOS/_r... Found Choose folder... Projects /Users/erictech/Desktop/EricOS/_p... Found Choose folder... Agents folder /Users/erictech/Desktop/EricOS/_a... Found Choose folder...
[ 9m11s ] Y luego las carpetas de investigación, proyectos, así como las carpetas de agentes. Así que todas estas pueden ser, ya sabes, ubicadas dentro de la configuración.
[ 9m19s ] Así que digamos que tienes varios proyectos diferentes, eso se pondrá en la carpeta del proyecto. Si tienes una carpeta de investigación, eso también será una ubicación donde podrás echar un vistazo.
[ 9m26s ] [en pantalla] Second brain A folder of your notes I work from: its rules, files and skills. In use /Users/erictech/Desktop/EricOS Found: raw, context (wiki), research, projects, skills Use an existing folder Create a new one Locations Outside the root is fine while it is in your home folder. Root /Users/erictech/Desktop/EricOS Found Choose folder... Raw evidence /Users/erictech/Desktop/EricOS/_r... Found Choose folder... Context (wiki) /Users/erictech/Desktop/EricOS/_c... Found Choose folder... Research /Users/erictech/Desktop/EricOS/_r... Found Choose folder... Projects /Users/erictech/Desktop/EricOS/_p... Found Choose folder... Agents folder /Users/erictech/Desktop/EricOS/_a... Found Choose folder...
[ 9m27s ] Así que una vez que tengas esos directorios, ya sabes, puedes buscar en el lugar correcto el contenido.
[ 9m32s ] [en pantalla] What's new v0.2.11 The lit 4 are what's new in this update. No more "sent" that wasn't FIXED Nov 27, 2026 • v0.2.11 When I can't confirm typing landed, I check the screen before saying a reply was sent. Diagrams get drawn FIXED Nov 27, 2026 • v0.2.11 Asking me to draw a diagram now draws it, instead of starting a skill first. Effort warns when it's slow IMPROVED Picking Max or Ultra effort now says answers can take a minute. Reply boxes found by name FIXED Nov 27, 2026 • v0.2.11 A field shown as "Add a reply..." now matches when I'm asked for "Add a reply..." 
[ 9m32s ] Así que eso es todo, ¿verdad? Para cómo puedes usar Jarvis y me aseguraré de poner el enlace en la descripción de abajo para que puedas acceder a los repositorios.
[ 9m35s ] [en pantalla] Jarvis Talk to your computer like Jarvis. It sees your screen, points, draws, clicks and calls tools, all grounded in your second brain.
[ 9m37s ] [en pantalla] Jarvis Talk to your computer like Jarvis. It sees your screen, points, draws, clicks and calls tools, all grounded in your second brain. macOS Windows Linux desktop Gemini Claude ChatGPT local models license AGPL-3.0
[ 9m38s ] [en pantalla] Star it Join the community
[ 9m38s ] [en pantalla] Install How it works Second brain Models Safety
[ 9m38s ] [en pantalla] README Contributing AGPL-3.0 license Security
[ 9m39s ] Y si realmente quieres ir un paso más allá, también tenemos una comunidad escolar aquí donde puedes obtener ayuda de inmediato.
[ 9m40s ] [en pantalla] README Contributing AGPL-3.0 license Security
[ 9m40s ] [en pantalla] Jarvis Talk to your computer like Jarvis. It sees your screen, points, draws, clicks and calls tools, all grounded in your second brain. macOS Windows Linux desktop Gemini Claude ChatGPT local models license AGPL-3.0
[ 9m43s ] [en pantalla] Star it Join the community
[ 9m43s ] [en pantalla] Install How it works Second brain Models Safety
[ 9m44s ] Así que si eso te suena bien, quieres dar un paso más.
[ 9m46s ] Asegúrate de echar un vistazo a nuestra comunidad escolar y te veré en otro vídeo.
[ 9m48s ] [en pantalla] Star it Join the community
