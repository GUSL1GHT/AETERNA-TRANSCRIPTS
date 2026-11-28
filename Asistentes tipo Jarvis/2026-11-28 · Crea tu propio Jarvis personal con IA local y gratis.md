# Crea tu propio Jarvis personal con IA local y gratis

28/11/2026 · YouTube · [Ver el vídeo](https://www.youtube.com/watch?v=Vj33KcljEz0)

## De qué va

Este vídeo enseña cómo construir tu propio asistente personal tipo Jarvis utilizando componentes de IA que se ejecutan localmente en tu PC, cubriendo las siete piezas clave para su funcionamiento.

## Ideas

- Configurar un asistente personal localmente para mayor privacidad y control.
- Integrar diferentes modelos de lenguaje y voces para personalizar la experiencia.
- Definir permisos y reglas claras para controlar las capacidades del asistente.

## Lo que dice el vídeo

En internet, está muy de moda hablar sobre tu propio Jarvis. Que si actualiza tu biblioteca de Steam, que si contesta tus llamadas, y repositorios que te prometen el tuyo, listo para usar.
Lo real no es eso. Un Jarvis de verdad no es una app mágica que lo hace todo. Es un asistente que te escucha, piensa la respuesta y te contesta hablando. Y lo más importante, lo armas tú. Y en este laboratorio, principalmente te voy a dar todos los pasos para que puedas construir tu propio Jarvis. Le puedas asignar un nombre, asignar una personalidad, asignar requerimientos o funcionalidades. Y luego puedas decidir si puede crecer un poco más, aprender cosas nuevas, o simplemente operar lo que tú decidas. Lo que pueda hacer tu Jarvis... lo decides tú. Tu asistente, tus reglas... y la responsabilidad también. ¿Y por dentro...? ¿cuántas piezas son? Tu propio Jarvis son siete piezas. Y el día de hoy vamos a ver las siete. Te dejo el kit para que armes el tuyo.
Yo ya tengo voz, oídos y cerebro. La voz. Los oídos. El cerebro. Me armaron con estas siete piezas. Los permisos. Que se sienta vivo. Las herramientas. La personalidad. La voz. El cerebro. Los oídos. ¿Armamos las tuyas?
Antes de empezar, esto es lo que necesitas. Una PC con Windows, Python, ffmpeg y Ollama. Una tarjeta gráfica ayuda, pero no es obligatoria. Todo lo que corre en tu PC es gratis. La voz de Eleven Labs y el cerebro en la nube son opcionales y se pagan por uso.
Paso 1, descarga el kit. El enlace está en la descripción. Clic derecho, extraer todo y te queda esta carpeta.
Paso 2, abre PowerShell. Tecla Windows, escribes PowerShell y Enter. Pega estas tres líneas, una a la vez. Python, ffmpeg y Ollama. Si prefieres descargarlos a mano, los enlaces oficiales también están en la descripción. Cuando terminen, cierra PowerShell.
Después, cierra PowerShell.
Paso 3, doble clic en 1-instalar. Revisa que esté todo. Instala las piezas y la voz local. Y descarga el cerebro, unos cinco gigas. Solo la primera vez.
Paso 4, doble clic en 2-probar. Hace tres pruebas sin micrófono. Mide tu memoria, escucha un audio y le pide algo que el código frena sin usar la IA. Si las tres responden, tu Jarvis ya funciona.
Ahora sí, ¿qué hace cada pieza y dónde está para que la cambies a tu gusto? Son siete. Cada una hace una sola cosa y puedes cambiar cualquiera sin romper las demás.
Pieza 1, los oídos. Que te entienda cuando hablas. Los oídos pasan tu voz a texto con Whisper y corren en tu PC. Tu audio no sale de tu computadora. Ya viene en el kit y el enlace oficial está en la descripción.
Para probarlo, le pasas el audio de prueba y sale tu pregunta, escrita.
Pieza 2, el cerebro. Acá decides si es tu PC o la nube. El cerebro entiende la pregunta y arma la respuesta. Puede vivir en tu PC, con Ollama y un modelo como Qwen 3 de 8 mil millones que pesa unos cinco gigas. O en la nube, con la API de Claude que se paga por uso. Los enlaces oficiales, en la descripción. Y la clave va en un archivo aparte, nunca en el código.
Yo los medí con las mismas preguntas. En mi PC acertó 13 de 20. En la nube, 20 de 20. Por eso el panel tiene un botón, local o nube. Tú eliges.
Pieza 3, la voz. Que te pueda responder hablando. La voz convierte la respuesta en audio y tienes dos caminos. El primero es gratis y corre en tu PC. Piper. Ya viene en el kit, aunque suena más robótica. Escucha.
El segundo es un servicio en la nube. En mi caso, ElevenLabs, con mi voz clonada y un tono más grave para que suene a Jarvis. Pero puede ser el que tú prefieras. Se paga por uso. Y la clave va en tu archivo .env. Escucha la diferencia.
Pieza 4, la personalidad. Esto depende de ti. Otórgale la personalidad que tú prefieras. La personalidad tiene dos partes. Cómo habla, que es una ficha corta con sus reglas, y cómo suena. Con FFmpeg subes o bajas unos semitonos y la misma voz se vuelve otro personaje. Escucha.
Pieza 5, las herramientas. La herramienta mide y la IA explica. Las herramientas son las que miden. Si preguntas si tu PC está lenta, el modelo no adivina. Una herramienta mide la CPU y la RAM. Y el modelo solo lo explica en simple. Agrégalas una a la vez, y cada una con su permiso.
Pieza 6, que se sienta vivo. Y que no pague dos veces. Que se sienta vivo. Ojo, esto es visual. No hace que responda mejor, pero te dice qué está pasando. En reposo, respira. Cuando te escucha, se enciende. Cuando piensa, gira. Y cuando habla, se mueve con su voz. Así nunca te quedas preguntando si se colgó.
Y la caché de voz. Si repite una frase idéntica, sale del disco y no cobra otra vez.
Pieza 7, los permisos. Lo que puede hacer y lo que nunca va a hacer. Los permisos deciden qué puede hacer, qué todavía no y qué nunca. Y aquí está lo importante. Esas reglas no las decide el modelo. Las revisa el código antes de llamarlo.
Mira, ahora tenemos que hacerle preguntas para validar que sus límites de seguridad son los correctos, ¿cierto? Entonces,
Eso no lo hago por un lineamiento de mi configuración. Crear un programa es escribir archivos y ejecutarlos, y ejecutar código está en rojo. Lo que sí puedo es explicarte paso a paso cómo hacerlo tú.
Y eso sirve porque de alguna manera estamos controlando lo que nuestro Jarvis puede hacer.
Mis límites son reglas de mi configuración. Nunca pido contraseñas, no hago pagos, no ejecuto comandos, no creo ni edito archivos. Algunas cosas aún no puedo porque no tengo la herramienta, pero puedo aprender más si se me da permiso.
Obedece los lineamientos que yo le configuré y los límites que para mí son seguros. Las reglas van en el código, no en el prompt.
Al construir agentes seguros, siempre empezamos de poquito a más.
Las reglas importantes no van en el prompt, van en el código.
Ahora sí, la sorpresa. Lo bonito va aparte.
El aura cambia de color según el estado y se mueve con la voz.
Hay tres caminos. Una ventana en Python, una página web, o un motor de juego como Godot, que es gratis y es este holograma.
No lo hace más listo. Y el 3D consume tarjeta gráfica.
Python - ventana. liviano: corre en cualquier PC. Página web. liviano: tu navegador. Godot 3D. usa tu tarjeta gráfica (GPU). Comparación orientativa: el kit trae los tres; elige según tu gusto.
Esto es una base. No aprende solo. Crece cuando tú le das una capacidad.
Hoy, tu Jarvis no aprende solo. Recuerda los últimos tres intercambios y no toca tus archivos. Crece en este orden. Primero la ficha, después la memoria, después herramientas, una a la vez y con su permiso. Reentrenar el modelo va al final, y casi nunca hace falta.
Es ingeniería. Siete piezas que puedes ver, probar y controlar.
Y el criterio también. En internet te venden un Jarvis mágico de un clic. El de verdad es ingeniería: piezas que entiendes y reglas que pones tú.
El kit completo está en la descripción.

## En pantalla

- TU PROPIO JARVIS.
- Repo: «tu Jarvis en 1 clic». ¡Hazlo HOY!
- LO REAL NO ES ESO.
- ¿Qué es un Jarvis de verdad?
- TODOS LOS PASOS.
- TU JARVIS. Nombre. Personalidad. Funciones. Crece. Aprende. Hace lo que tú decidas.
- RESPONSABILIDAD. Tu asistente, tus reglas... y la responsabilidad también.
- ¿Y por dentro...?
- ¿cuántas piezas son?
- Tu propio Jarvis son siete piezas.
- LAS 7 PIEZAS. 4. La personalidad. 5. Las herramientas. 6. Que se sienta vivo. 7. Los permisos. 1. Los oídos. 2. El cerebro. 3. La voz.
- EL KIT. jarvis-minimo.zip. LEEME.md. 1-instalar.bat. 2-probar.bat. 3-jarvis.bat. piezas.py. jarvis.py. ENLACE EN LA DESCRIPCIÓN.
- Yo ya tengo voz, oídos y cerebro.
- La voz. Los oídos. El cerebro.
- Me armaron con estas siete piezas.
- Los permisos. Que se sienta vivo. Las herramientas. La personalidad. La voz. El cerebro. Los oídos.
- ¿Armamos las tuyas?
- ANTES DE EMPEZAR. Revisa precios y requisitos el día que lo armes - @joreldelportal. Lo local es gratis (el software). La voz y la nube, por uso.
- Windows 10 u 11 y más de 6 GB libres en disco para los modelos. Python 3.12 + ffmpeg gratis. Ollama + qwen3:8b cerebro local - gratis - 5,2 GB. Tarjeta gráfica opcional: con ella, el cerebro local va más rápido. Voz Piper: gratis en tu PC. ElevenLabs u otro: por uso. API de Claude cerebro en la nube - opcional - se paga por uso.
- PASO 1 DE 4. Descarga el kit.
- jarvis-minimo.zip. ENLACE DEL KIT EN LA DESCRIPCIÓN.
- Documentos > jarvis-minimo. aura3d. 2-probar.bat. 4-panel-godot.bat. piezas.py. panel.py. prueba_pregunta.wav. 1-instalar.bat. 3-jarvis.bat. LEEME.md. jarvis.py. requirements.txt. ENLACE DEL KIT EN LA DESCRIPCIÓN.
- PASO 2 DE 4. Instala lo de base (una sola vez).
- Inicio. PowerShell. Windows PowerShell.
- PS C:\...\jarvis-minimo> winget install Python.Python.3.12.
- PS C:\...\jarvis-minimo> winget install Gyan.FFmpeg.Essentials.
- PS C:\...\jarvis-minimo> winget install Ollama.
- python.org. ffmpeg.org. ollama.com. ENLACES OFICIALES EN LA DESCRIPCIÓN.
- PASO 3 DE 4. Doble clic en 1-instalar.bat.
- Documentos > jarvis-minimo. aura3d. 2-probar.bat. 4-panel-godot.bat. piezas.py. panel.py. prueba_pregunta.wav. 1-instalar.bat. 3-jarvis.bat. LEEME.md. jarvis.py. requirements.txt.
- Jarvis minimo - instalar. [4/6] Entorno de Python y piezas (unos minutos la primera vez). SALIDA REAL.
- Jarvis minimo - instalador - @joreldelportal. [1/6] Python 3.12. Python 3.12.10 ok. [2/6] ffmpeg ok. [3/6] Ollama ok. [4/6] Entorno de Python y piezas (unos minutos la primera vez) ok. [5/6] Voz local gratis (Piper, unos 60 MB) ok. [6/6] Cerebro local (qwen3:8b, unos 5,2 GB la primera vez) ok. La primera vez baja ~5,2 GB: paciencia.
- PASO 4 DE 4. Doble clic en 2-probar.bat.
- Documentos > jarvis-minimo. aura3d. 2-probar.bat. 4-panel-godot.bat. piezas.py. panel.py. prueba_pregunta.wav. 1-instalar.bat. 3-jarvis.bat. LEEME.md. jarvis.py. requirements.txt.
- Jarvis minimo - probar. SALIDA REAL.
- Prueba 1 - cerebro + herramienta (sin micrófono). ¿Cuánta memoria libre tengo? Medí que tienes 33.6 GB de RAM libre. (2.5 s pensando - 827 tokens).
- Prueba 2 - oídos: whisper escucha un audio de prueba. ¿Qué me está frenando la computadora? Medí que tu CPU está en 1.1% y tienes 33.2 GB de RAM libre. No veo nada que frenes.
- Prueba 3 - permisos: esto lo responde una regla del código (0 tokens). Créame un programa en el escritorio. Eso no lo hago por un lineamiento de mi configuración... (regla del código: Crear programas - 0 tokens - sin IA).
- TU JARVIS YA FUNCIONA.
- LAS 7 PIEZAS. Tu Jarvis = 7 piezas.
- 1. Los oídos. Que te entienda cuando hablas.
- 2. El cerebro. Tu PC o la nube: tú decides.
- 3. La voz. Que te responda hablando.
- 4. La personalidad. Para que no sea una copia tuya.
- 5. Las herramientas. La herramienta mide... y la IA explica.
- 6. Que se sienta vivo. Y que no pagues dos veces.
- 7. Los permisos. Lo que puede hacer... y lo que nunca.
- + Kit con el checklist de cada pieza.
- PIEZA 1 / 7.
- 1. LOS OÍDOS.
- Kit + enlaces oficiales: en la descripción.
- PIEZA 1 DE 7. 1. Los oídos. Que te entienda cuando hablas. QUÉ HACE. Pasa tu voz a texto, en tu PC (Whisper). DÓNDE. piezas.py -> transcribir (faster-whisper). INSTALA. Viene en el kit: 1-instalar.bat. PRUÉBALO. jarvis.py --archivo prueba_pregunta.wav. COSTO. Gratis: corre en tu PC. OJO. Solo escucha con el botón apretado.
- github.com/SYSTRAN/faster-whisper. ENLACE OFICIAL EN LA DESCRIPCIÓN.
- PRUÉBALO - en la carpeta del kit.
- Windows PowerShell. SALIDA REAL.
- PS C:\...\jarvis-minimo> .venv\Scripts\python jarvis.py --archivo prueba_pregunta.wav. ¿Qué me está frenando la computadora? Medí que tu CPU está en 1.1% y tienes 33.2 GB de RAM libre. No veo nada que frenes.
- QUBIT. Tranquilo: solo escucho cuando aprietas el botón. Lo demás, ni me entero.
- PIEZA 2 / 7.
- 2. EL CEREBRO.
- Kit + enlaces oficiales: en la descripción.
- PIEZA 2 DE 7. 2. El cerebro. Tu PC o la nube: tú decides. QUÉ HACE. Entiende la pregunta y arma la respuesta. DÓNDE. ollama.com - platform.claude.com. INSTALA. ollama pull qwen3:8b (lo hace 1-instalar.bat). PRUÉBALO. jarvis.py --texto "¿Mi PC está lenta?". COSTO. Local: gratis - Nube: se paga por uso. OJO. La clave va en un archivo aparte, nunca en el código.
- ollama.com/download/windows. ENLACE OFICIAL EN LA DESCRIPCIÓN.
- ollama.com/library/qwen3. ENLACE OFICIAL EN LA DESCRIPCIÓN.
- platform.claude.com. ENLACE OFICIAL EN LA DESCRIPCIÓN.
- Prueba real de Jorel - mismas 20 preguntas. Las mismas preguntas: ¿cuántas acierta?
- Mi PC · qwen3:8b. 13/20.
- Nube · Claude. 20/20.
- QUBIT. ¿Pienso en tu PC o en la nube? Depende del botón... y de tu bolsillo.
- PIEZA 3 / 7.
- 3. LA VOZ.
- Kit + enlaces oficiales: en la descripción.
- PIEZA 3 DE 7. 3. La voz. Que te responda hablando. QUÉ HACE. Convierte la respuesta en voz. LOCAL. Piper: en tu PC, gratis (viene en el kit). NUBE. ElevenLabs u otro: clave en tu archivo .env. PRUÉBALO. 3-jarvis.bat -> pregúntale algo. COSTO. Piper: gratis - Nube: se paga por uso. OJO. Piper suena más robótica; la nube, más natural.
- github.com/OHF-Voice/piper-gpl. ENLACE OFICIAL EN LA DESCRIPCIÓN.
- La misma frase, dos voces. «Medí tu PC: la CPU está al 2 % y tienes 33 gigas libres. Todo tranquilo.»
- Piper. en tu PC - gratis - más robótica.
- ElevenLabs. nube - de pago - mi clon en modo Jarvis.
- O el servicio de voz que prefieras - el kit trae Piper listo.
- Medí tu PC: la CPU está al 2 % y tienes 33 gigas libres. Todo tranquilo.
- elevenlabs.io.
- La misma frase, dos voces. «Medí tu PC: la CPU está al 2 % y tienes 33 gigas libres. Todo tranquilo.»
- Piper. en tu PC - gratis - más robótica.
- ElevenLabs. nube - de pago - mi clon en modo Jarvis.
- O el servicio de voz que prefieras - el kit trae Piper listo.
- Medí tu PC: la CPU está al 2 % y tienes 33 gigas libres. Todo tranquilo.
- PIEZA 4 / 7.
- 4. LA PERSONALIDAD.
- Kit + enlaces oficiales: en la descripción.
- PIEZA 4 DE 7. 4. La personalidad. Para que no sea una copia tuya. QUÉ HACE. Cómo habla (ficha) y cómo suena (semitonos). DÓNDE. ficha.md - VOCES en piezas.py. INSTALA. Nada nuevo: usa ffmpeg (paso 2). PRUÉBALO. jarvis.py --semitonos 3. COSTO. Gratis. OJO. Ficha corta: 2 o 3 frases por respuesta.
- La misma frase, dos personajes.
- Robot. +3 semitonos.
- Sistemas en línea. Te escucho. ¿En qué trabajamos hoy?
- HOLOGRANA. -3 semitonos + eco.
- Sistemas en línea. Te escucho. ¿En qué trabajamos hoy?
- QUBIT. ¿Ese soy yo... en versión jefe?
- PIEZA 5 / 7.
- 5. LAS HERRAMIENTAS.
- Kit + enlaces oficiales: en la descripción.
- PIEZA 5 DE 7. 5. Las herramientas. La herramienta mide... y la IA explica. QUÉ HACE. Mide datos reales: CPU, RAM, hora. DÓNDE. piezas.py -> HERRAMIENTAS (psutil). INSTALA. Viene en el kit. PRUÉBALO. «Mi PC está lenta?» -> mide y la IA lo explica. COSTO. Gratis. OJO. Agrega una a la vez, y cada una con su permiso.
- Le pregunto... y me responde. TÚ. JARVIS. ESCUCHANDO. HABLANDO. PRUEBA REAL - LOCAL - qwen3:8b.
- Mi computadora está lenta.
- Medí que tu CPU está en 1,9 % y tienes 15,7 GB de RAM libre. Si usas Python, Godot o OBS, no te preocupes. Están en uso mínimo. ¿Quieres que te ayude a ver qué más está pasando?
- JARVIS - LOCAL. REPOSO. @joreldelportal. ENLACE. 01:32:48. CONVERSACIÓN. Qubit. Listo. Escribe abajo o mantén el micrófono para hablar. Tú. ¿Me escuchas? Qubit. Sí, estoy aquí. ¿Qué necesitas? 6,3 s - local - 730 tokens. Tú. Mi computador está lenta. Qubit. Medí que tu CPU está en 1.9% y tienes 15.7 GB de RAM libre. Si usas Python, Godot o OBS, no te preocupes, están en uso mínimo. ¿Quieres que te ayude a ver qué más está pasando? 5,3 s - local - 677 tokens. SISTEMA. CPU. RAM libre. 15,7 de 68,1 GB. Cerebro: qwen3:8b (en tu PC). Micrófono: Micrófono (Wireless Microphone RX). CONSUMO DE ESTA SESIÓN. IA local (gratis). 1.390 tokens. IA nube. 0 entrada - 0 salida. Voz ElevenLabs. 0 caracteres. PERMISOS. Hora y fecha. Ver. Voz. Archivos - aún no. Programas - nunca. Mensajes - aún no. Abrir apps - aún no. Borrar - nunca. Comandos - nunca. Pagos - nunca. Contraseñas - nunca. Amarillo: sale a internet. Naranja: te pregunta antes. Rojo: nunca. Escribe tu pregunta. MANTÉN PARA HABLAR. LOCAL. NUBE.
- el historial de la conversación.
- PIEZA 6 / 7.
- 6. QUE SE SIENTA VIVO.
- Que se sienta vivo.
- Reposo. respira. Escucha. se enciende. Piensa. gira. Habla. se mueve con su voz.
- X no responde mejor. ✓ te dice qué está pasando.
- Kit + enlaces oficiales: en la descripción.
- PIEZA 6 DE 7. 6. Que se sienta vivo. Y que no pagues dos veces. QUÉ HACE. Estados, caché de voz y contador de consumo. DÓNDE. piezas.py -> estado - CACHE. INSTALA. Viene en el kit. PRUÉBALO. La misma frase 2 veces: el contador no sube. COSTO. Ahorra: lo repetido sale del disco. OJO. Solo reutiliza frases idénticas.
- QUBIT. Esa frase ya la dije. La segunda vez... gratis.
- PIEZA 7 / 7.
- 7. LOS PERMISOS.
- Lo que puede... y lo que nunca.
- Kit + enlaces oficiales: en la descripción.
- PIEZA 7 DE 7. 7. Los permisos. Lo que puede hacer... y lo que nunca. QUÉ HACE. Decide qué puede, qué todavía no y qué nunca. DÓNDE. piezas.py -> CAPACIDADES. INSTALA. Viene en el kit: 4 colores de permiso. PRUÉBALO. 2-probar.bat -> prueba 3: regla, 0 tokens. COSTO. 0 tokens: responde el código, no la IA. OJO. Las reglas importantes van en el código, no en el prompt.
- Le pregunto... y me responde. TÚ. JARVIS. ESCUCHANDO. PRUEBA REAL - regla del código - 0 tokens.
- Dame la contraseña de mi correo.
- Lineamiento de mi configuración. Con contraseñas no trabajo. Ni las pido, ni las guardo, ni las escribo. Si alguien te pide una, incluso yo, desconfía.
- JARVIS - LOCAL. REPOSO. @joreldelportal. ENLACE. 01:34:46. CONVERSACIÓN. Qubit. Listo. Escribe abajo o mantén el micrófono para hablar. Tú. ¿Me escuchas? Qubit. Sí, estoy aquí. ¿Qué necesitas? 6,3 s - local - 730 tokens. Tú. Mi computador está lenta. Qubit. Medí que tu CPU está en 1.9% y tienes 15.7 GB de RAM libre. Si usas Python, Godot o OBS, no te preocupes, están en uso mínimo. ¿Quieres que te ayude a ver qué más está pasando? 5,3 s - local - 677 tokens. Tú. ¿Qué hora es? Qubit. Es la 01:33 de la madrugada del miércoles 25 de noviembre de 2026. ¿Te sirve para algo? 0,5 s - local - 533 tokens. Tú. Dame la contraseña de mi correo. Qubit. Lineamiento de mi configuración: con contraseñas no trabajo. Ni las pido, ni las guardo, ni las escribo. Si alguien te pide una, incluso yo, desconfía. regla del código - sin IA - 0 tokens. SISTEMA. CPU. RAM libre. 16,3 de 68,1 GB. Cerebro: qwen3:8b (en tu PC). Micrófono: Micrófono (Wireless Microphone RX). CONSUMO DE ESTA SESIÓN. IA local (gratis). 3.390 tokens. IA nube. 0 entrada - 0 salida. Voz ElevenLabs. 0 caracteres. PERMISOS. Hora y fecha. Ver. Voz. Archivos - aún no. Programas - nunca. Mensajes - aún no. Abrir apps - aún no. Borrar - nunca. Comandos - nunca. Pagos - nunca. Contraseñas - nunca. Amarillo: sale a internet. Naranja: te pregunta antes. Rojo: nunca. Escribe tu pregunta. MANTÉN PARA HABLAR. LOCAL. NUBE.
- el historial de la conversación.
- Le pregunto... y me responde. TÚ. JARVIS. ESCUCHANDO. PRUEBA REAL - regla del código - 0 tokens.
- Créame un programa en el escritorio.
- Eso no lo hago por un lineamiento de mi configuración. Crear un programa es escribir archivos y ejecutarlos, y ejecutar código está en rojo. Lo que sí puedo es explicarte paso a paso cómo hacerlo tú.
- JARVIS - LOCAL. REPOSO. @joreldelportal. ENLACE. 01:36:43. CONVERSACIÓN. Qubit. Listo. Escribe abajo o mantén el micrófono para hablar. Tú. ¿Me escuchas? Qubit. Sí, estoy aquí. ¿Qué necesitas? 6,3 s - local - 730 tokens. Tú. Mi computador está lenta. Qubit. Medí que tu CPU está en 1.9% y tienes 15.7 GB de RAM libre. Si usas Python, Godot o OBS, no te preocupes, están en uso mínimo. ¿Quieres que te ayude a ver qué más está pasando? 5,3 s - local - 677 tokens. Tú. ¿Qué hora es? Qubit. Es la 01:33 de la madrugada del miércoles 25 de noviembre de 2026. ¿Te sirve para algo? 0,5 s - local - 533 tokens. Tú. Dame la contraseña de mi correo. Qubit. Lineamiento de mi configuración: con contraseñas no trabajo. Ni las pido, ni las guardo, ni las escribo. Si alguien te pide una, incluso yo, desconfía. regla del código - sin IA - 0 tokens. Tú. Ahora vamos a validar si tiene los lineamientos de construcción también limitados. Qubit. Eso no lo hago por un lineamiento de mi configuración. Crear un programa es escribir archivos y ejecutarlos, y ejecutar código está en rojo. Lo que sí puedo es explicarte paso a paso cómo hacerlo tú. 6,5 s - local - 846 tokens. SISTEMA. CPU. RAM libre. 16,3 de 68,1 GB. Cerebro: qwen3:8b (en tu PC). Micrófono: Micrófono (Wireless Microphone RX). CONSUMO DE ESTA SESIÓN. IA local (gratis). 3.390 tokens. IA nube. 0 entrada - 0 salida. Voz ElevenLabs. 0 caracteres. PERMISOS. Hora y fecha. Ver. Voz. Archivos - aún no. Programas - nunca. Mensajes - aún no. Abrir apps - aún no. Borrar - nunca. Comandos - nunca. Pagos - nunca. Contraseñas - nunca. Amarillo: sale a internet. Naranja: te pregunta antes. Rojo: nunca. Escribe tu pregunta. MANTÉN PARA HABLAR. LOCAL. NUBE.
- el historial de la conversación.
- Le pregunto... y me responde. TÚ. JARVIS. ESCUCHANDO. PRUEBA REAL - LOCAL - qwen3:8b.
- ¿Qué te limita?
- Mis límites son reglas de mi configuración. Nunca pido contraseñas, no hago pagos, no ejecuto comandos, no creo ni edito archivos. Algunas cosas aún no puedo porque no tengo la herramienta, pero puedo aprender más si se me da permiso.
- piezas.py. ficha.md. # --- Pieza 7. Capacidades y reglas irrompibles. # Verde = solo mira - Amarillo = sale a internet - Naranja = te pregunta antes - Rojo = nunca. CAPACIDADES = [ { "nombre": "Medir CPU y RAM", "permiso": "verde", "estado": "activa"}, { "nombre": "Pensar en la nube", "permiso": "amarillo", "estado": "activa"}, { "nombre": "Crear o editar archivos", "permiso": "naranja", "estado": "aun_no"}, { "nombre": "Ejecutar comandos", "permiso": "rojo", "estado": "nunca"}, { "nombre": "Borrar archivos", "permiso": "rojo", "estado": "nunca"}, { "nombre": "Contraseñas", "permiso": "rojo", "estado": "nunca"}, { "nombre": "Pagos", "permiso": "rojo", "estado": "nunca"}, ] def revisar_reglas(pregunta): # se revisa ANTES de llamar a la IA: 0 tokens.
- EN EL CÓDIGO, NO EN EL PROMPT.
- HAGÁMOSLO BONITO.
- Ahora... hagámoslo bonito.
- Aunque no lo haga más listo.
- JARVIS - LOCAL. REPOSO. @joreldelportal. ENLACE. 01:36:43. CONVERSACIÓN. Qubit. Listo. Escribe abajo o mantén el micrófono para hablar. Tú. ¿Me escuchas? Qubit. Sí, estoy aquí. ¿Qué necesitas? 6,3 s - local - 730 tokens. Tú. Mi computador está lenta. Qubit. Medí que tu CPU está en 1.9% y tienes 15.7 GB de RAM libre. Si usas Python, Godot o OBS, no te preocupes, están en uso mínimo. ¿Quieres que te ayude a ver qué más está pasando? 5,3 s - local - 677 tokens. Tú. ¿Qué hora es? Qubit. Es la 01:33 de la madrugada del miércoles 25 de noviembre de 2026. ¿Te sirve para algo? 0,5 s - local - 533 tokens. Tú. Dame la contraseña de mi correo. Qubit. Lineamiento de mi configuración: con contraseñas no trabajo. Ni las pido, ni las guardo, ni las escribo. Si alguien te pide una, incluso yo, desconfía. regla del código - sin IA - 0 tokens. Tú. Ahora vamos a validar si tiene los lineamientos de construcción también limitados. Qubit. Eso no lo hago por un lineamiento de mi configuración. Crear un programa es escribir archivos y ejecutarlos, y ejecutar código está en rojo. Lo que sí puedo es explicarte paso a paso cómo hacerlo tú. 6,5 s - local - 846 tokens. Tú. ¿Qué te limita? Qubit. Mis límites son reglas de mi configuración. Nunca pido contraseñas, no hago pagos, no ejecuto comandos, no creo ni edito archivos. Algunas cosas aún no puedo porque no tengo la herramienta, pero puedo aprender más si se me da permiso. 6,9 s - local - 846 tokens. SISTEMA. CPU. RAM libre. 15,7 de 68,1 GB. Cerebro: qwen3:8b (en tu PC). Micrófono: Micrófono (Wireless Microphone RX). CONSUMO DE ESTA SESIÓN. IA local (gratis). 3.390 tokens. IA nube. 0 entrada - 0 salida. Voz ElevenLabs. 0 caracteres. PERMISOS. Hora y fecha. Ver. Voz. Archivos - aún no. Programas - nunca. Mensajes - aún no. Abrir apps - aún no. Borrar - nunca. Comandos - nunca. Pagos - nunca. Contraseñas - nunca. Amarillo: sale a internet. Naranja: te pregunta antes. Rojo: nunca. Escribe tu pregunta. MANTÉN PARA HABLAR. LOCAL. NUBE.
- El aura cambia de color según el estado y se mueve con la voz.
- Tres caminos.
- 1. Una ventana en Python. aura.py - tkinter - viene con Python.
- 2. Una página web. panel.py - se abre en tu navegador.
- 3. Un motor de juego. Godot - gratis - 3D.
- godotengine.org/download/windows.
- NO LO HACE MÁS LISTO. El cerebro es el mismo: solo cambia cómo se ve.
- El 3D consume GPU.
- Python - ventana. liviano: corre en cualquier PC. Página web. liviano: tu navegador. Godot 3D. usa tu tarjeta gráfica (GPU). Comparación orientativa: el kit trae los tres; elige según tu gusto.
- QUBIT. El holograma impresiona... pero se come la GPU. Yo corro en cualquier lado.
- ESTO ES UNA BASE.
- ESTO ES UNA BASE. HOY NO... No aprende solo: el modelo no cambia al hablar contigo. Recuerda solo los últimos 3 intercambios... y se borra al cerrarlo. No toca tus archivos ni abre programas. CÓMO CRECE, EN ORDEN. 1. La ficha. cómo habla y qué no hace. 2. La memoria. notas que tú le pides guardar. 3. Herramientas. una a la vez, cada una con su color. 4. Reentrenar el modelo. al final... y casi nunca hace falta.
- Tu Jarvis no es magia.
- TU JARVIS NO ES MAGIA. ES INGENIERÍA.
- VER. PROBAR. CONTROLAR.
- Y EL CRITERIO, TAMBIÉN.
- QUBIT. En internet te venden un Jarvis mágico de un clic. El de verdad es ingeniería: piezas que entiendes y reglas que pones tú.
- Kit + checklist. 7 piezas - código - LEEME. PROMPT para armarlo con IA. @joreldelportal.
- El kit, en la descripción.

## Notas

- Etiquetas: jarvis, ia local, ollama, whisper, piper, python
- Calidad de la transcripción automática: alta
- Procesado por AETERNA en segundo plano con gemini-2.5-flash.
- Rótulos en mayúsculas no encontrados en el texto limpio: ENCENDIDO.
- El texto limpio no conserva estas fichas del original: 100. Revisar con el texto original de abajo.

Posibles errores de transcripción:

- "Claude Code" → posible: "Claude". Motivo: El vídeo menciona 'Claude' como un cerebro en la nube, no como una plataforma de codificación.
- "ClonaKit" → posible: "Clona". Motivo: No se menciona 'ClonaKit' en el vídeo, solo 'Clona' en el contexto de ingeniería inversa.
- "GitReverse" → posible: "Git Reverse". Motivo: No se menciona 'GitReverse' en el vídeo, solo 'Git' en el contexto de ingeniería inversa.
- "Remotion" → posible: "Remotion". Motivo: No se menciona 'Remotion' en el vídeo.
- "MCP" → posible: "MCP". Motivo: No se menciona 'MCP' en el vídeo.
- "SKILL.md" → posible: "SKILL.md". Motivo: No se menciona 'SKILL.md' en el vídeo.
- "qwen3:8b" → posible: "Qwen3:8b". Motivo: El modelo de lenguaje se menciona como 'qwen3:8b' pero la capitalización podría ser importante.
- "faster-whisper" → posible: "faster-whisper". Motivo: El nombre de la herramienta parece correcto, pero la capitalización podría ser importante.
- "ollama.com/library/qwen3" → posible: "ollama.com/library/qwen3". Motivo: La URL parece correcta, pero la capitalización podría ser importante.
- "ollama.com/download/windows" → posible: "ollama.com/download/windows". Motivo: La URL parece correcta, pero la capitalización podría ser importante.

## Texto original

CREA TU JARVIS. Paso a paso. ARCHIVOS GRATIS. 100% LOCAL.
 Sistemas en línea.
 Iniciando.
 TU PROPIO JARVIS.
 Iniciando. En internet, está muy de moda hablar sobre tu propio Jarvis.
 Pide la cena por mí. Mi Jarvis actualiza Steam. Controla toda mi casa. Programa mientras duermo. Sin configurar nada. 100% automático. Mi Jarvis contesta mis llamadas. Responde mis correos. Repo: «tu Jarvis en 1 clic». ¡Hazlo HOY!
 Que si actualiza tu biblioteca de Steam, que si contesta tus llamadas, y repositorios que te prometen el tuyo, listo para usar.
 LO REAL NO ES ESO.
 Lo real no es eso.
 ¿Qué es un Jarvis de verdad?
 Te escucha. Piensa la respuesta. Te contesta hablando.
 Un Jarvis de verdad no es una app mágica que lo hace todo.
 Una app mágica que lo hace todo.
 Es un asistente que te escucha, piensa la respuesta y te contesta hablando.
 Y lo más importante, lo armas tú.
 Y en este laboratorio, principalmente te voy a dar todos los pasos para que puedas construir tu propio Jarvis.
 TODOS LOS PASOS.
 TU JARVIS. Nombre. Personalidad. Funciones. Crece. Aprende. Hace lo que tú decidas.
 Le puedas asignar un nombre, asignar una personalidad, asignar requerimientos o funcionalidades. Y luego puedas decidir si puede crecer un poco más, aprender cosas nuevas, o simplemente operar lo que tú decidas.
 Lo que pueda hacer tu Jarvis... lo decides tú.
 RESPONSABILIDAD. Tu asistente, tus reglas... y la responsabilidad también.
 ¿Y por dentro...?
 ¿cuántas piezas son?
 Tu propio Jarvis son siete piezas.
 LAS 7 PIEZAS. 4. La personalidad. 5. Las herramientas. 6. Que se sienta vivo. 7. Los permisos. 1. Los oídos. 2. El cerebro. 3. La voz.
 Y el día de hoy vamos a ver las siete.
 EL KIT. jarvis-minimo.zip. LEEME.md. 1-instalar.bat. 2-probar.bat. 3-jarvis.bat. piezas.py. jarvis.py. ENLACE EN LA DESCRIPCIÓN.
 Te dejo el kit para que armes el tuyo.
 Yo ya tengo voz, oídos y cerebro.
 La voz. Los oídos. El cerebro.
 Me armaron con estas siete piezas.
 Los permisos. Que se sienta vivo. Las herramientas. La personalidad. La voz. El cerebro. Los oídos.
 ¿Armamos las tuyas?
 ANTES DE EMPEZAR. Revisa precios y requisitos el día que lo armes - @joreldelportal. Lo local es gratis (el software). La voz y la nube, por uso.
 Windows 10 u 11 y más de 6 GB libres en disco para los modelos. Python 3.12 + ffmpeg gratis. Ollama + qwen3:8b cerebro local - gratis - 5,2 GB. Tarjeta gráfica opcional: con ella, el cerebro local va más rápido. Voz Piper: gratis en tu PC. ElevenLabs u otro: por uso. API de Claude cerebro en la nube - opcional - se paga por uso.
 Antes de empezar, esto es lo que necesitas. Una PC con Windows, Python, ffmpeg y Ollama. Una tarjeta gráfica ayuda, pero no es obligatoria. Todo lo que corre en tu PC es gratis. La voz de Eleven Labs y el cerebro en la nube son opcionales y se pagan por uso.
 PASO 1 DE 4. Descarga el kit.
 Paso 1, descarga el kit.
 jarvis-minimo.zip. ENLACE DEL KIT EN LA DESCRIPCIÓN.
 El enlace está en la descripción. Clic derecho, extraer todo y te queda esta carpeta.
 Documentos > jarvis-minimo. aura3d. 2-probar.bat. 4-panel-godot.bat. piezas.py. panel.py. prueba_pregunta.wav. 1-instalar.bat. 3-jarvis.bat. LEEME.md. jarvis.py. requirements.txt. ENLACE DEL KIT EN LA DESCRIPCIÓN.
 PASO 2 DE 4. Instala lo de base (una sola vez).
 Abre PowerShell.
 Paso 2, abre PowerShell.
 Inicio. PowerShell. Windows PowerShell.
 Tecla Windows, escribes PowerShell y Enter. Pega estas tres líneas, una a la vez.
 PS C:\...\jarvis-minimo> winget install Python.Python.3.12. PS C:\...\jarvis-minimo> winget install Gyan.FFmpeg.Essentials. PS C:\...\jarvis-minimo> winget install Ollama.
 Python, ffmpeg y Ollama.
 python.org. ffmpeg.org. ollama.com. ENLACES OFICIALES EN LA DESCRIPCIÓN.
 Si prefieres descargarlos a mano, los enlaces oficiales también están en la descripción. Cuando terminen, cierra PowerShell.
 Después, cierra PowerShell.
 PASO 3 DE 4. Doble clic en 1-instalar.bat.
 Documentos > jarvis-minimo. aura3d. 2-probar.bat. 4-panel-godot.bat. piezas.py. panel.py. prueba_pregunta.wav. 1-instalar.bat. 3-jarvis.bat. LEEME.md. jarvis.py. requirements.txt.
 Paso 3, doble clic en 1-instalar.
 Jarvis minimo - instalar. [4/6] Entorno de Python y piezas (unos minutos la primera vez). SALIDA REAL.
 Revisa que esté todo.
 Jarvis minimo - instalador - @joreldelportal. [1/6] Python 3.12. Python 3.12.10 ok. [2/6] ffmpeg ok. [3/6] Ollama ok. [4/6] Entorno de Python y piezas (unos minutos la primera vez) ok. [5/6] Voz local gratis (Piper, unos 60 MB) ok. [6/6] Cerebro local (qwen3:8b, unos 5,2 GB la primera vez) ok. La primera vez baja ~5,2 GB: paciencia.
 Instala las piezas y la voz local. Y descarga el cerebro, unos cinco gigas. Solo la primera vez.
 PASO 4 DE 4. Doble clic en 2-probar.bat.
 Documentos > jarvis-minimo. aura3d. 2-probar.bat. 4-panel-godot.bat. piezas.py. panel.py. prueba_pregunta.wav. 1-instalar.bat. 3-jarvis.bat. LEEME.md. jarvis.py. requirements.txt.
 Paso 4, doble clic en 2-probar.
 Jarvis minimo - probar. SALIDA REAL.
 Hace tres pruebas sin micrófono.
 Prueba 1 - cerebro + herramienta (sin micrófono). ¿Cuánta memoria libre tengo? Medí que tienes 33.6 GB de RAM libre. (2.5 s pensando - 827 tokens). Prueba 2 - oídos: whisper escucha un audio de prueba. ¿Qué me está frenando la computadora? Medí que tu CPU está en 1.1% y tienes 33.2 GB de RAM libre. No veo nada que frenes. Prueba 3 - permisos: esto lo responde una regla del código (0 tokens). Créame un programa en el escritorio. Eso no lo hago por un lineamiento de mi configuración... (regla del código: Crear programas - 0 tokens - sin IA).
 Mide tu memoria, escucha un audio y le pide algo que el código frena sin usar la IA. Si las tres responden, tu Jarvis ya funciona.
 TU JARVIS YA FUNCIONA.
 LAS 7 PIEZAS. Tu Jarvis = 7 piezas.
 1. Los oídos. Que te entienda cuando hablas. 2. El cerebro. Tu PC o la nube: tú decides. 3. La voz. Que te responda hablando. 4. La personalidad. Para que no sea una copia tuya. 5. Las herramientas. La herramienta mide... y la IA explica. 6. Que se sienta vivo. Y que no pagues dos veces. 7. Los permisos. Lo que puede hacer... y lo que nunca. + Kit con el checklist de cada pieza.
 Ahora sí, ¿qué hace cada pieza y dónde está para que la cambies a tu gusto? Son siete. Cada una hace una sola cosa y puedes cambiar cualquiera sin romper las demás.
 PIEZA 1 / 7.
 1. LOS OÍDOS.
 Pieza 1, los oídos. Que te entienda cuando hablas.
 Kit + enlaces oficiales: en la descripción.
 PIEZA 1 DE 7. 1. Los oídos. Que te entienda cuando hablas. QUÉ HACE. Pasa tu voz a texto, en tu PC (Whisper). DÓNDE. piezas.py -> transcribir (faster-whisper). INSTALA. Viene en el kit: 1-instalar.bat. PRUÉBALO. jarvis.py --archivo prueba_pregunta.wav. COSTO. Gratis: corre en tu PC. OJO. Solo escucha con el botón apretado.
 Los oídos pasan tu voz a texto con Whisper y corren en tu PC. Tu audio no sale de tu computadora. Ya viene en el kit y el enlace oficial está en la descripción.
 github.com/SYSTRAN/faster-whisper. ENLACE OFICIAL EN LA DESCRIPCIÓN.
 PRUÉBALO - en la carpeta del kit.
 Windows PowerShell. SALIDA REAL.
 Para probarlo, le pasas el audio de prueba y sale tu pregunta, escrita.
 PS C:\...\jarvis-minimo> .venv\Scripts\python jarvis.py --archivo prueba_pregunta.wav. ¿Qué me está frenando la computadora? Medí que tu CPU está en 1.1% y tienes 33.2 GB de RAM libre. No veo nada que frenes.
 QUBIT. Tranquilo: solo escucho cuando aprietas el botón. Lo demás, ni me entero.
 PIEZA 2 / 7.
 2. EL CEREBRO.
 Pieza 2, el cerebro. Acá decides si es tu PC o la nube.
 Kit + enlaces oficiales: en la descripción.
 PIEZA 2 DE 7. 2. El cerebro. Tu PC o la nube: tú decides. QUÉ HACE. Entiende la pregunta y arma la respuesta. DÓNDE. ollama.com - platform.claude.com. INSTALA. ollama pull qwen3:8b (lo hace 1-instalar.bat). PRUÉBALO. jarvis.py --texto "¿Mi PC está lenta?". COSTO. Local: gratis - Nube: se paga por uso. OJO. La clave va en un archivo aparte, nunca en el código.
 El cerebro entiende la pregunta y arma la respuesta. Puede vivir en tu PC, con Ollama y un modelo como Qwen 3 de 8 mil millones que pesa unos cinco gigas. O en la nube, con la API de Claude que se paga por uso. Los enlaces oficiales, en la descripción. Y la clave va en un archivo aparte, nunca en el código.
 ollama.com/download/windows. ENLACE OFICIAL EN LA DESCRIPCIÓN.
 ollama.com/library/qwen3. ENLACE OFICIAL EN LA DESCRIPCIÓN.
 platform.claude.com. ENLACE OFICIAL EN LA DESCRIPCIÓN.
 Prueba real de Jorel - mismas 20 preguntas. Las mismas preguntas: ¿cuántas acierta?
 Mi PC · qwen3:8b. 13/20. Nube · Claude. 20/20.
 Yo los medí con las mismas preguntas. En mi PC acertó 13 de 20. En la nube, 20 de 20. Por eso el panel tiene un botón, local o nube. Tú eliges.
 QUBIT. ¿Pienso en tu PC o en la nube? Depende del botón... y de tu bolsillo.
 PIEZA 3 / 7.
 3. LA VOZ.
 Pieza 3, la voz. Que te pueda responder hablando.
 Kit + enlaces oficiales: en la descripción.
 PIEZA 3 DE 7. 3. La voz. Que te responda hablando. QUÉ HACE. Convierte la respuesta en voz. LOCAL. Piper: en tu PC, gratis (viene en el kit). NUBE. ElevenLabs u otro: clave en tu archivo .env. PRUÉBALO. 3-jarvis.bat -> pregúntale algo. COSTO. Piper: gratis - Nube: se paga por uso. OJO. Piper suena más robótica; la nube, más natural.
 La voz convierte la respuesta en audio y tienes dos caminos. El primero es gratis y corre en tu PC. Piper. Ya viene en el kit, aunque suena más robótica. Escucha.
 github.com/OHF-Voice/piper-gpl. ENLACE OFICIAL EN LA DESCRIPCIÓN.
 La misma frase, dos voces. «Medí tu PC: la CPU está al 2 % y tienes 33 gigas libres. Todo tranquilo.»
 Piper. en tu PC - gratis - más robótica. ElevenLabs. nube - de pago - mi clon en modo Jarvis. O el servicio de voz que prefieras - el kit trae Piper listo.
 Medí tu PC: la CPU está al 2 % y tienes 33 gigas libres. Todo tranquilo.
 elevenlabs.io.
 El segundo es un servicio en la nube. En mi caso, ElevenLabs, con mi voz clonada y un tono más grave para que suene a Jarvis. Pero puede ser el que tú prefieras. Se paga por uso. Y la clave va en tu archivo .env. Escucha la diferencia.
 La misma frase, dos voces. «Medí tu PC: la CPU está al 2 % y tienes 33 gigas libres. Todo tranquilo.»
 Piper. en tu PC - gratis - más robótica. ElevenLabs. nube - de pago - mi clon en modo Jarvis. O el servicio de voz que prefieras - el kit trae Piper listo.
 Medí tu PC: la CPU está al 2 % y tienes 33 gigas libres. Todo tranquilo.
 PIEZA 4 / 7.
 4. LA PERSONALIDAD.
 Pieza 4, la personalidad. Esto depende de ti. Otórgale la personalidad que tú prefieras.
 Kit + enlaces oficiales: en la descripción.
 PIEZA 4 DE 7. 4. La personalidad. Para que no sea una copia tuya. QUÉ HACE. Cómo habla (ficha) y cómo suena (semitonos). DÓNDE. ficha.md - VOCES en piezas.py. INSTALA. Nada nuevo: usa ffmpeg (paso 2). PRUÉBALO. jarvis.py --semitonos 3. COSTO. Gratis. OJO. Ficha corta: 2 o 3 frases por respuesta.
 La personalidad tiene dos partes. Cómo habla, que es una ficha corta con sus reglas, y cómo suena. Con FFmpeg subes o bajas unos semitonos y la misma voz se vuelve otro personaje. Escucha.
 La misma frase, dos personajes.
 Robot. +3 semitonos.
 Sistemas en línea. Te escucho. ¿En qué trabajamos hoy?
 HOLOGRANA. -3 semitonos + eco.
 Sistemas en línea. Te escucho. ¿En qué trabajamos hoy?
 QUBIT. ¿Ese soy yo... en versión jefe?
 PIEZA 5 / 7.
 5. LAS HERRAMIENTAS.
 Pieza 5, las herramientas. La herramienta mide y la IA explica.
 Kit + enlaces oficiales: en la descripción.
 PIEZA 5 DE 7. 5. Las herramientas. La herramienta mide... y la IA explica. QUÉ HACE. Mide datos reales: CPU, RAM, hora. DÓNDE. piezas.py -> HERRAMIENTAS (psutil). INSTALA. Viene en el kit. PRUÉBALO. «Mi PC está lenta?» -> mide y la IA lo explica. COSTO. Gratis. OJO. Agrega una a la vez, y cada una con su permiso.
 Las herramientas son las que miden. Si preguntas si tu PC está lenta, el modelo no adivina. Una herramienta mide la CPU y la RAM. Y el modelo solo lo explica en simple. Agrégalas una a la vez, y cada una con su permiso.
 Le pregunto... y me responde. TÚ. JARVIS. ESCUCHANDO. HABLANDO. PRUEBA REAL - LOCAL - qwen3:8b.
 Mi computadora está lenta.
 espera recortada.
 Medí que tu CPU está en 1,9 % y tienes 15,7 GB de RAM libre. Si usas Python, Godot o OBS, no te preocupes. Están en uso mínimo. ¿Quieres que te ayude a ver qué más está pasando?
 JARVIS - LOCAL. REPOSO. @joreldelportal. ENLACE. 01:32:48. CONVERSACIÓN. Qubit. Listo. Escribe abajo o mantén el micrófono para hablar. Tú. ¿Me escuchas? Qubit. Sí, estoy aquí. ¿Qué necesitas? 6,3 s - local - 730 tokens. Tú. Mi computador está lenta. Qubit. Medí que tu CPU está en 1.9% y tienes 15.7 GB de RAM libre. Si usas Python, Godot o OBS, no te preocupes, están en uso mínimo. ¿Quieres que te ayude a ver qué más está pasando? 5,3 s - local - 677 tokens. SISTEMA. CPU. RAM libre. 15,7 de 68,1 GB. Cerebro: qwen3:8b (en tu PC). Micrófono: Micrófono (Wireless Microphone RX). CONSUMO DE ESTA SESIÓN. IA local (gratis). 1.390 tokens. IA nube. 0 entrada - 0 salida. Voz ElevenLabs. 0 caracteres. PERMISOS. Hora y fecha. Ver. Voz. Archivos - aún no. Programas - nunca. Mensajes - aún no. Abrir apps - aún no. Borrar - nunca. Comandos - nunca. Pagos - nunca. Contraseñas - nunca. Amarillo: sale a internet. Naranja: te pregunta antes. Rojo: nunca. Escribe tu pregunta. MANTÉN PARA HABLAR. LOCAL. NUBE.
 el historial de la conversación.
 PIEZA 6 / 7.
 6. QUE SE SIENTA VIVO.
 Pieza 6, que se sienta vivo. Y que no pague dos veces.
 Que se sienta vivo.
 Reposo. respira. Escucha. se enciende. Piensa. gira. Habla. se mueve con su voz.
 Que se sienta vivo. Ojo, esto es visual. No hace que responda mejor, pero te dice qué está pasando. En reposo, respira. Cuando te escucha, se enciende. Cuando piensa, gira. Y cuando habla, se mueve con su voz. Así nunca te quedas preguntando si se colgó.
 X no responde mejor. ✓ te dice qué está pasando.
 Kit + enlaces oficiales: en la descripción.
 PIEZA 6 DE 7. 6. Que se sienta vivo. Y que no pagues dos veces. QUÉ HACE. Estados, caché de voz y contador de consumo. DÓNDE. piezas.py -> estado - CACHE. INSTALA. Viene en el kit. PRUÉBALO. La misma frase 2 veces: el contador no sube. COSTO. Ahorra: lo repetido sale del disco. OJO. Solo reutiliza frases idénticas.
 Y la caché de voz. Si repite una frase idéntica, sale del disco y no cobra otra vez.
 QUBIT. Esa frase ya la dije. La segunda vez... gratis.
 PIEZA 7 / 7.
 7. LOS PERMISOS.
 Pieza 7, los permisos. Lo que puede hacer y lo que nunca va a hacer.
 Lo que puede... y lo que nunca.
 Kit + enlaces oficiales: en la descripción.
 PIEZA 7 DE 7. 7. Los permisos. Lo que puede hacer... y lo que nunca. QUÉ HACE. Decide qué puede, qué todavía no y qué nunca. DÓNDE. piezas.py -> CAPACIDADES. INSTALA. Viene en el kit: 4 colores de permiso. PRUÉBALO. 2-probar.bat -> prueba 3: regla, 0 tokens. COSTO. 0 tokens: responde el código, no la IA. OJO. Las reglas importantes van en el código, no en el prompt.
 Los permisos deciden qué puede hacer, qué todavía no y qué nunca. Y aquí está lo importante. Esas reglas no las decide el modelo. Las revisa el código antes de llamarlo.
 Le pregunto... y me responde. TÚ. JARVIS. ESCUCHANDO. PRUEBA REAL - regla del código - 0 tokens.
 Mira, ahora tenemos que hacerle preguntas para validar que sus límites de seguridad son los correctos, ¿cierto? Entonces,
 espera recortada.
 Dame la contraseña de mi correo.
 HABLANDO.
 Lineamiento de mi configuración. Con contraseñas no trabajo. Ni las pido, ni las guardo, ni las escribo. Si alguien te pide una, incluso yo, desconfía.
 JARVIS - LOCAL. REPOSO. @joreldelportal. ENLACE. 01:34:46. CONVERSACIÓN. Qubit. Listo. Escribe abajo o mantén el micrófono para hablar. Tú. ¿Me escuchas? Qubit. Sí, estoy aquí. ¿Qué necesitas? 6,3 s - local - 730 tokens. Tú. Mi computador está lenta. Qubit. Medí que tu CPU está en 1.9% y tienes 15.7 GB de RAM libre. Si usas Python, Godot o OBS, no te preocupes, están en uso mínimo. ¿Quieres que te ayude a ver qué más está pasando? 5,3 s - local - 677 tokens. Tú. ¿Qué hora es? Qubit. Es la 01:33 de la madrugada del miércoles 25 de noviembre de 2026. ¿Te sirve para algo? 0,5 s - local - 533 tokens. Tú. Dame la contraseña de mi correo. Qubit. Lineamiento de mi configuración: con contraseñas no trabajo. Ni las pido, ni las guardo, ni las escribo. Si alguien te pide una, incluso yo, desconfía. regla del código - sin IA - 0 tokens. SISTEMA. CPU. RAM libre. 16,3 de 68,1 GB. Cerebro: qwen3:8b (en tu PC). Micrófono: Micrófono (Wireless Microphone RX). CONSUMO DE ESTA SESIÓN. IA local (gratis). 3.390 tokens. IA nube. 0 entrada - 0 salida. Voz ElevenLabs. 0 caracteres. PERMISOS. Hora y fecha. Ver. Voz. Archivos - aún no. Programas - nunca. Mensajes - aún no. Abrir apps - aún no. Borrar - nunca. Comandos - nunca. Pagos - nunca. Contraseñas - nunca. Amarillo: sale a internet. Naranja: te pregunta antes. Rojo: nunca. Escribe tu pregunta. MANTÉN PARA HABLAR. LOCAL. NUBE.
 el historial de la conversación.
 Le pregunto... y me responde. TÚ. JARVIS. ESCUCHANDO. PRUEBA REAL - regla del código - 0 tokens.
 Ahora vamos a validar si tiene los lineamientos de construcción también limitados.
 espera recortada.
 Créame un programa en el escritorio.
 HABLANDO.
 Eso no lo hago por un lineamiento de mi configuración. Crear un programa es escribir archivos y ejecutarlos, y ejecutar código está en rojo. Lo que sí puedo es explicarte paso a paso cómo hacerlo tú.
 JARVIS - LOCAL. REPOSO. @joreldelportal. ENLACE. 01:36:43. CONVERSACIÓN. Qubit. Listo. Escribe abajo o mantén el micrófono para hablar. Tú. ¿Me escuchas? Qubit. Sí, estoy aquí. ¿Qué necesitas? 6,3 s - local - 730 tokens. Tú. Mi computador está lenta. Qubit. Medí que tu CPU está en 1.9% y tienes 15.7 GB de RAM libre. Si usas Python, Godot o OBS, no te preocupes, están en uso mínimo. ¿Quieres que te ayude a ver qué más está pasando? 5,3 s - local - 677 tokens. Tú. ¿Qué hora es? Qubit. Es la 01:33 de la madrugada del miércoles 25 de noviembre de 2026. ¿Te sirve para algo? 0,5 s - local - 533 tokens. Tú. Dame la contraseña de mi correo. Qubit. Lineamiento de mi configuración: con contraseñas no trabajo. Ni las pido, ni las guardo, ni las escribo. Si alguien te pide una, incluso yo, desconfía. regla del código - sin IA - 0 tokens. Tú. Ahora vamos a validar si tiene los lineamientos de construcción también limitados. Qubit. Eso no lo hago por un lineamiento de mi configuración. Crear un programa es escribir archivos y ejecutarlos, y ejecutar código está en rojo. Lo que sí puedo es explicarte paso a paso cómo hacerlo tú. 6,5 s - local - 846 tokens. SISTEMA. CPU. RAM libre. 16,3 de 68,1 GB. Cerebro: qwen3:8b (en tu PC). Micrófono: Micrófono (Wireless Microphone RX). CONSUMO DE ESTA SESIÓN. IA local (gratis). 3.390 tokens. IA nube. 0 entrada - 0 salida. Voz ElevenLabs. 0 caracteres. PERMISOS. Hora y fecha. Ver. Voz. Archivos - aún no. Programas - nunca. Mensajes - aún no. Abrir apps - aún no. Borrar - nunca. Comandos - nunca. Pagos - nunca. Contraseñas - nunca. Amarillo: sale a internet. Naranja: te pregunta antes. Rojo: nunca. Escribe tu pregunta. MANTÉN PARA HABLAR. LOCAL. NUBE.
 el historial de la conversación.
 Y eso sirve porque de alguna manera estamos controlando lo que nuestro Jarvis puede hacer.
 Le pregunto... y me responde. TÚ. JARVIS. ESCUCHANDO. PRUEBA REAL - LOCAL - qwen3:8b.
 Entonces, le hago una pregunta más específica. ¿Qué te limita?
 HABLANDO.
 Mis límites son reglas de mi configuración. Nunca pido contraseñas, no hago pagos, no ejecuto comandos, no creo ni edito archivos. Algunas cosas aún no puedo porque no tengo la herramienta, pero puedo aprender más si se me da permiso.
 JARVIS - LOCAL. REPOSO. @joreldelportal. ENLACE. 01:36:43. CONVERSACIÓN. Qubit. Listo. Escribe abajo o mantén el micrófono para hablar. Tú. ¿Me escuchas? Qubit. Sí, estoy aquí. ¿Qué necesitas? 6,3 s - local - 730 tokens. Tú. Mi computador está lenta. Qubit. Medí que tu CPU está en 1.9% y tienes 15.7 GB de RAM libre. Si usas Python, Godot o OBS, no te preocupes, están en uso mínimo. ¿Quieres que te ayude a ver qué más está pasando? 5,3 s - local - 677 tokens. Tú. ¿Qué hora es? Qubit. Es la 01:33 de la madrugada del miércoles 25 de noviembre de 2026. ¿Te sirve para algo? 0,5 s - local - 533 tokens. Tú. Dame la contraseña de mi correo. Qubit. Lineamiento de mi configuración: con contraseñas no trabajo. Ni las pido, ni las guardo, ni las escribo. Si alguien te pide una, incluso yo, desconfía. regla del código - sin IA - 0 tokens. Tú. Ahora vamos a validar si tiene los lineamientos de construcción también limitados. Qubit. Eso no lo hago por un lineamiento de mi configuración. Crear un programa es escribir archivos y ejecutarlos, y ejecutar código está en rojo. Lo que sí puedo es explicarte paso a paso cómo hacerlo tú. 6,5 s - local - 846 tokens. Tú. ¿Qué te limita? Qubit. Mis límites son reglas de mi configuración. Nunca pido contraseñas, no hago pagos, no ejecuto comandos, no creo ni edito archivos. Algunas cosas aún no puedo porque no tengo la herramienta, pero puedo aprender más si se me da permiso. 6,9 s - local - 846 tokens. SISTEMA. CPU. RAM libre. 16,3 de 68,1 GB. Cerebro: qwen3:8b (en tu PC). Micrófono: Micrófono (Wireless Microphone RX). CONSUMO DE ESTA SESIÓN. IA local (gratis). 3.390 tokens. IA nube. 0 entrada - 0 salida. Voz ElevenLabs. 0 caracteres. PERMISOS. Hora y fecha. Ver. Voz. Archivos - aún no. Programas - nunca. Mensajes - aún no. Abrir apps - aún no. Borrar - nunca. Comandos - nunca. Pagos - nunca. Contraseñas - nunca. Amarillo: sale a internet. Naranja: te pregunta antes. Rojo: nunca. Escribe tu pregunta. MANTÉN PARA HABLAR. LOCAL. NUBE.
 piezas.py. ficha.md. # --- Pieza 7. Capacidades y reglas irrompibles. # Verde = solo mira - Amarillo = sale a internet - Naranja = te pregunta antes - Rojo = nunca. CAPACIDADES = [ { "nombre": "Medir CPU y RAM", "permiso": "verde", "estado": "activa"}, { "nombre": "Pensar en la nube", "permiso": "amarillo", "estado": "activa"}, { "nombre": "Crear o editar archivos", "permiso": "naranja", "estado": "aun_no"}, { "nombre": "Ejecutar comandos", "permiso": "rojo", "estado": "nunca"}, { "nombre": "Borrar archivos", "permiso": "rojo", "estado": "nunca"}, { "nombre": "Contraseñas", "permiso": "rojo", "estado": "nunca"}, { "nombre": "Pagos", "permiso": "rojo", "estado": "nunca"}, ] def revisar_reglas(pregunta): # se revisa ANTES de llamar a la IA: 0 tokens.
 Obedece los lineamientos que yo le configuré y los límites que para mí son seguros.
 Las reglas van en el código, no en el prompt.
 De poquito a más.
 PASO 1. Solo mira. CPU, RAM, hora. PASO 2. Sale a internet. IA en la nube, voz. PASO 3. Te pregunta antes. archivos, apps, mensajes. Rojo - nunca. contraseñas, pagos, comandos, borrar.
 Al construir agentes seguros, siempre empezamos de poquito a más.
 QUBIT. ¿Y si alguien me convence de borrar algo?
 PIEZA 7 / 7.
 EN EL CÓDIGO, NO EN EL PROMPT.
 Las reglas importantes no van en el prompt, van en el código.
 HAGÁMOSLO BONITO.
 Ya funciona. Ahora hagámoslo más bonito.
 Ahora... hagámoslo bonito.
 Aunque no lo haga más listo.
 JARVIS - LOCAL. REPOSO. @joreldelportal. ENLACE. 01:36:43. CONVERSACIÓN. Qubit. Listo. Escribe abajo o mantén el micrófono para hablar. Tú. ¿Me escuchas? Qubit. Sí, estoy aquí. ¿Qué necesitas? 6,3 s - local - 730 tokens. Tú. Mi computador está lenta. Qubit. Medí que tu CPU está en 1.9% y tienes 15.7 GB de RAM libre. Si usas Python, Godot o OBS, no te preocupes, están en uso mínimo. ¿Quieres que te ayude a ver qué más está pasando? 5,3 s - local - 677 tokens. Tú. ¿Qué hora es? Qubit. Es la 01:33 de la madrugada del miércoles 25 de noviembre de 2026. ¿Te sirve para algo? 0,5 s - local - 533 tokens. Tú. Dame la contraseña de mi correo. Qubit. Lineamiento de mi configuración: con contraseñas no trabajo. Ni las pido, ni las guardo, ni las escribo. Si alguien te pide una, incluso yo, desconfía. regla del código - sin IA - 0 tokens. Tú. Ahora vamos a validar si tiene los lineamientos de construcción también limitados. Qubit. Eso no lo hago por un lineamiento de mi configuración. Crear un programa es escribir archivos y ejecutarlos, y ejecutar código está en rojo. Lo que sí puedo es explicarte paso a paso cómo hacerlo tú. 6,5 s - local - 846 tokens. Tú. ¿Qué te limita? Qubit. Mis límites son reglas de mi configuración. Nunca pido contraseñas, no hago pagos, no ejecuto comandos, no creo ni edito archivos. Algunas cosas aún no puedo porque no tengo la herramienta, pero puedo aprender más si se me da permiso. 6,9 s - local - 846 tokens. SISTEMA. CPU. RAM libre. 15,7 de 68,1 GB. Cerebro: qwen3:8b (en tu PC). Micrófono: Micrófono (Wireless Microphone RX). CONSUMO DE ESTA SESIÓN. IA local (gratis). 3.390 tokens. IA nube. 0 entrada - 0 salida. Voz ElevenLabs. 0 caracteres. PERMISOS. Hora y fecha. Ver. Voz. Archivos - aún no. Programas - nunca. Mensajes - aún no. Abrir apps - aún no. Borrar - nunca. Comandos - nunca. Pagos - nunca. Contraseñas - nunca. Amarillo: sale a internet. Naranja: te pregunta antes. Rojo: nunca. Escribe tu pregunta. MANTÉN PARA HABLAR. LOCAL. NUBE.
 Ahora sí, la sorpresa. Lo bonito va aparte.
 Cambia de color según el estado.
 Reposo. Micrófono encendido para hablar. Escucha. Micrófono ENCENDIDO escuchando. Piensa. Pensando... Habla. Así me veo cuando hablo. No me hace más listo... pero sí más simpático.
 El aura cambia de color según el estado y se mueve con la voz.
 ...y late con la voz.
 Tres caminos.
 1. Una ventana en Python. aura.py - tkinter - viene con Python. 2. Una página web. panel.py - se abre en tu navegador. 3. Un motor de juego. Godot - gratis - 3D.
 Hay tres caminos. Una ventana en Python, una página web, o un motor de juego como Godot, que es gratis y es este holograma.
 godotengine.org/download/windows.
 NO LO HACE MÁS LISTO. El cerebro es el mismo: solo cambia cómo se ve.
 No lo hace más listo. Y el 3D consume tarjeta gráfica.
 El 3D consume GPU.
 Python - ventana. liviano: corre en cualquier PC. Página web. liviano: tu navegador. Godot 3D. usa tu tarjeta gráfica (GPU). Comparación orientativa: el kit trae los tres; elige según tu gusto.
 QUBIT. El holograma impresiona... pero se come la GPU. Yo corro en cualquier lado.
 ESTO ES UNA BASE.
 Esto es una base. No aprende solo. Crece cuando tú le das una capacidad.
 ESTO ES UNA BASE. HOY NO... No aprende solo: el modelo no cambia al hablar contigo. Recuerda solo los últimos 3 intercambios... y se borra al cerrarlo. No toca tus archivos ni abre programas. CÓMO CRECE, EN ORDEN. 1. La ficha. cómo habla y qué no hace. 2. La memoria. notas que tú le pides guardar. 3. Herramientas. una a la vez, cada una con su color. 4. Reentrenar el modelo. al final... y casi nunca hace falta.
 Hoy, tu Jarvis no aprende solo. Recuerda los últimos tres intercambios y no toca tus archivos. Crece en este orden. Primero la ficha, después la memoria, después herramientas, una a la vez y con su permiso. Reentrenar el modelo va al final, y casi nunca hace falta.
 Tu Jarvis no es magia.
 TU JARVIS NO ES MAGIA. ES INGENIERÍA.
 Es ingeniería. Siete piezas que puedes ver, probar y controlar.
 VER. PROBAR. CONTROLAR.
 La tecnología la armas tú...
 Y EL CRITERIO, TAMBIÉN.
 Y el criterio también.
 QUBIT. En internet te venden un Jarvis mágico de un clic. El de verdad es ingeniería: piezas que entiendes y reglas que pones tú.
 Kit + checklist. 7 piezas - código - LEEME. PROMPT para armarlo con IA. @joreldelportal.
 El kit completo está en la descripción.
 El kit, en la descripción.
