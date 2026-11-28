# Instala y usa Jarvis tu asistente de IA para controlar tu ordenador

28/11/2026 · YouTube · [Ver el vídeo](https://www.youtube.com/watch?v=VOmHhN6hBoQ)

## De qué va

Este vídeo muestra cómo instalar y configurar Jarvis, un asistente de IA personal que puede interactuar con tu ordenador, ver tu pantalla y ejecutar comandos. Se detalla la instalación local, la configuración de permisos y la integración con modelos de lenguaje como Gemini Live para una experiencia de conversación fluida.

## Ideas

- Instalar Jarvis localmente para tener un asistente de IA personal.
- Configurar permisos para que Jarvis pueda interactuar con tu pantalla y aplicaciones.
- Utilizar Gemini Live para una experiencia de conversación bidireccional y natural con Jarvis.
- Integrar Jarvis con tu 'segundo cerebro' para acceder a notas, habilidades y flujos de trabajo.

## Lo que dice el vídeo

Vale, Jarvis, ¿puedes ver mi página web actual ahora mismo?
Actualmente estás en la página web de lanzamientos de SpaceX, viendo la misión USSF-380.
LIVE - Escuchando. Pulsa Control-Opción o Esc para colgar.
Vale, genial. ¿Puedes ver lo que estoy resaltando aquí?
Sí, puedo ver claramente el logotipo de SpaceX que has resaltado.
Vale, ¿sabes qué tipografía, qué estilo de fuente es este?
El logotipo de SpaceX utiliza un diseño personalizado y propietario, en lugar de una fuente estándar disponible públicamente.
Interesante. Vale, ¿puedes echar un vistazo a mi página actual? ¿Ves la ruta del código actual?
Sí, veo el compilador e intérprete de JavaScript en línea en OneCompiler ahora mismo.
Vale, quiero que escribas un código de búsqueda binaria en JavaScript y lo compiles.
En ello. En OneCompiler.
// Busca un array numérico ordenado en orden ascendente.
function binarySearch(nums, target) {
let lo = 0, hi = nums.length - 1;
while (lo <= hi) {
const mid = Math.floor((lo + hi) / 2);
if (nums[mid] === target) return mid;
if (nums[mid] < target) lo = mid + 1;
else hi = mid - 1;
}
return -1;
}
const nums = [2, 4, 6, 8, 10];
console.log('Buscar 8:', binarySearch(nums, 8)); // 3
console.log('Buscar 5:', binarySearch(nums, 5)); // -1
console.log('Array vacío:', binarySearch([], 8)); // -1
Los tres ejemplos se ejecutaron en OneCompiler. La búsqueda encontró el ocho en el índice tres y devolvió menos uno tanto para el valor que faltaba como para el array vacío.
Buscar 8: 3
Buscar 5: -1
Array vacío: -1
Vale, ¿puedes dibujar un diagrama para mostrarme exactamente cómo funciona la búsqueda binaria?
El array está ordenado, por lo que el valor central te indica si debes detenerte, ir a la izquierda o ir a la derecha. Seis es demasiado pequeño, así que mantenemos el ocho y el diez. El siguiente valor central es el ocho, en el índice tres.
búsqueda binaria: reduce el rango a la mitad
Inicio: lo = 0, hi = nums.len - 1
¿Es lo <= hi?
No -> Rango vacío: devuelve -1
Sí -> mid = Math.floor((lo + hi) / 2)
Compara nums[mid] con el objetivo
Coincidencia -> Devuelve mid (el índice)
Medio demasiado grande -> Mantén la izquierda: hi = mid - 1
Medio demasiado pequeño -> Mantén la derecha: lo = mid + 1
Repetir
Ejemplo: [2, 4, 6, 8, 10], objetivo = 8
lo = 0, hi = 4, mid = 2 (valor 6)
6 < 8, así que lo = 3
[8, 10], lo = 3, hi = 4, mid = 3 (valor 8)
8 coincide con el objetivo, devuelve 3
Vale, Jarvis, ¿puedes responder a este comentario?
YouTube confirmó la respuesta al primer comentario de @nagappanm: "Gracias por ver".
Comentarios
Publicado Más relevante Buscar Estado de respuesta: Sin responder
Tipo de comentario: Vídeos, Shorts, +1 más
@nagappanm hace 3 horas Neutral Otro
Primero
Responder
0 respuestas
Responder
Añadir una respuesta...
@EricWTech hace 0 segundos 96,4 mil suscriptores
Gracias por ver.
YouTube confirmó la respuesta al primer comentario de @nagappanm: "Gracias por ver".
Jarvis, ¿puedes responder a esta pregunta de mi Google Doc sobre lo que estamos viendo ahora mismo?
Rellené el primer espacio en blanco con Eric W.
1. ¿Cuál es mi nombre?
- Eric W
2. ¿Cuál es el nombre de mi canal de YouTube? Eric W
-
3. ¿Cuál es la fecha de hoy?
-
Vale, lo que estás viendo aquí es Jarvis, que es tu asistente de voz de IA que he creado.
README Contribución Licencia AGPL-3.0 Seguridad
Jarvis
Habla con tu ordenador como Jarvis.
Ve tu pantalla, señala, dibuja, hace clic y llama a herramientas, todo ello basado en tu segundo cerebro.
Y este Jarvis es diferente a cualquier Jarvis que hayas visto porque puede abrir tu navegador, puede tener acceso a tus notas, así como utilizar cualquier herramienta, habilidad o flujo de trabajo que hayas creado en tu máquina local.
QUÉ HACE
Una videollamada con IA
Hola Chelsea, aquí tienes tu resumen diario ⬇️
Toca para descartar
Envía tu depósito de seguridad de 1.000.000 $ 💰 para el mejor apartamento de 5 días antes del final del día, 25 de abril. 🗓️ Asegura el alquiler
Recordarme
Renunciar al depósito
Videollamada
Hablar con él
Compartir pantalla
Interrumpir
EL TRUCO
No puede tocar tus cosas
Abrir tu navegador
Leer tus notas
Controlar tu ordenador
Y la experiencia que obtienes al hablar con este Jarvis es realmente diferente porque, en el fondo, estamos utilizando dos variaciones diferentes. Y una variación es algo que probablemente hayas visto por todo Internet, que son las opciones clásicas que van en un solo sentido. Significa que una vez que le dices algo a Jarvis, tiene que esperar a que termine antes de que digas lo siguiente. Y con el modo en vivo aquí, que es Gemini Live, puede detenerse en cualquier momento. Así, la experiencia de hablar con nuestro agente de voz de IA es mucho más fluida.
NIVEL 1 - DOS FORMAS DE HABLAR CON LA IA
La mayoría de las voces de IA leen. Gemini Live escucha.
CLÁSICO - UN SENTIDO
👤 → Voz→texto → 💎 → Texto→voz → 🔊
EN VIVO - AMBOS SENTIDOS
👤 ↔ tú ↔ 💎 Gemini Live ↔ él ↔ 👤
Escucha el tono, las pausas, la energía.
NIVEL 1 - CÓMO SE SIENTE
Toma turnos, o interrumpe en cualquier momento
CLÁSICO
Tú hablas → pensando... → Él habla → tú esperas
EN VIVO
Tú hablas → Él habla → Tú interrumpes → él se detiene
Jarvis ahora hace ambas cosas.
Así que por eso en este vídeo te voy a mostrar exactamente cómo puedes instalar este Jarvis en tu máquina local, cómo puedes usar Gemini Live con una experiencia de conversación mucho mejor, así como memorias para saber quién eres, así como controlar tus ordenadores para automatizar muchas de esas tareas. Así que esas son las cosas que vamos a cubrir en este vídeo. Dicho esto, ¡vamos a ello!
Jarvis
Habla con tu ordenador como Jarvis.
Ve tu pantalla, señala, dibuja, hace clic y llama a herramientas, todo ello basado en tu segundo cerebro.
Cerebro, memoria, manos
Memoria
_context/
projects/
notes/
skills/
lee
Cerebro · Gemini Live
actúa
Manos
Muy bien, para empezar, lo primero que vamos a hacer es instalar Jarvis en nuestro ordenador local. Y me aseguraré de poner el repositorio aquí en la descripción de abajo para que puedas tener acceso a él. Así que aquí puedes ver que si te desplazas hacia abajo, tenemos la sección de instalación. Tenemos dos opciones. Si estás usando macOS, simplemente copia este comando, o si estás usando Windows, puedes usar el siguiente comando para instalarlo. Como estoy usando Mac, voy a copiar el comando de macOS, y simplemente voy a abrir una nueva terminal y pegar este comando en ella. Así que aquí puedes ver que lo va a instalar en mi máquina. Y una vez que esté completamente instalado, aquí puedes ver que Jarvis está apareciendo.
EricTechPro / jarvis
Código Incidencias Solicitudes de extracción Acciones Proyectos Seguridad y calidad Insights
jarvis Público
main
Ir al archivo
Código
.githubhooks
[feat] jarvis: compilación inicial hace 39 minutos
.github
[feat] jarvis: compilación inicial hace 39 minutos
Acerca de
Habla con tu ordenador como Jarvis. Ve tu pantalla, señala, dibuja, hace clic y llama a herramientas, todo ello basado en tu segundo cerebro.
Versiones 1
Jarvis v0.2.0 Última
hace 16 minutos
Colaboradores 3
EricTechPro Eric Tech
claude Claude
dependabot [bot]
Idiomas
JavaScript 75.2% Rust 8.5% Swift 8.5% CSS 1.6% HTML 0.5% Shell 0.5% PowerShell 0.1%
THIRD_PARTY_NOTICE.txt
get.ps1
get.sh
README Contribución Licencia AGPL-3.0 Seguridad
Instalar Cómo funciona Segundo cerebro Modelos Seguridad
Instalar
macOS y Linux:
curl -fsSL https://raw.githubusercontent.com/EricTechPro/jarvis/main/get.sh | bash
¡Copiado!
Windows (PowerShell):
curl.exe -fsSL https://raw.githubusercontent.com/EricTechPro/jarvis/main/get.ps1 | powershell.exe
Compilar desde el código fuente en su lugar:
git clone https://github.com/EricTechPro/jarvis/showcase/tauri
Instalador de Jarvis
-> descargando https://github.com/EricTechPro/jarvis/releases/latest/download/Jarvis-macos-arm64.dmg
######################################################################## 100.0%
Ahora, lo primero que vamos a hacer es seleccionar el aspecto de Jarvis. Así que puedes ver que por defecto tenemos este aspecto. También podemos elegir un aspecto diferente, completamente diferente si quieres. Voy a ir con las opciones por defecto. Y en cuanto al tamaño, podemos elegir pequeño, cursor, o también podemos ir con la opción por defecto. Así que voy a copiar y voy a ir con la opción por defecto aquí.
Hola, soy JARVIS.
Vivo en tu pantalla, te ayudo con tu trabajo y te mantengo al día. La configuración tarda un minuto.
Mi aspecto
Cada uno tiene su propia voz. Cámbialo en Ajustes.
JARVIS GlayOS Ultren Sarah Adrian Rita X
Mi tamaño
El cursor es un pequeño puntero.
Predeterminado Pequeño Cursor
VAMOS
OH, BIEN, UNA NUEVA PRUEBA.
A TU SERVICIO.
¡TAMAÑO DIVERTIDO!
¡PEQUEÑO PUNTERO YO!
¡TAMAÑO COMPLETO!
Y lo siguiente que vamos a hacer es seleccionar el permiso. Así que vamos a darle a Jarvis la capacidad de escuchar mi micrófono, para ver lo que estamos diciendo. Y también vamos a darle la opción de grabar la pantalla, para que pueda ver exactamente lo que ocurre en mi pantalla. Así que en este caso, voy a añadir Jarvis como permiso. Haz clic en el signo más, y voy a añadir Jarvis. Así que tenemos nuestro Jarvis, haz clic en abrir, y vamos a darle a Jarvis la capacidad de ver nuestra pantalla y la grabación de audio. Y lo siguiente que tenemos aquí son nuestras aplicaciones controladas. Así que vamos a hacer que Jarvis controle las aplicaciones que tenemos en nuestro ordenador. Así que en este caso, vamos a arrastrar Jarvis a nuestro permiso, y vamos a hacer clic en permitir. Y ahora puedes ver que Jarvis está controlando las aplicaciones que tenemos. Muy bien, una vez hecho esto, lo siguiente que vamos a hacer es que Jarvis acceda a nuestros archivos. Así que en este caso, voy a hacer clic en tus archivos, hacer clic en permitir, y vamos a hacer que acceda a nuestros directorios de archivos. Vale, así que cosas como nuestras carpetas de escritorio, documentos, así que digamos que tienes tus contactos, esto va a ser muy importante para que Jarvis acceda a eso.
Déjame ayudarte
Solo se usa cuando me preguntas algo.
Micrófono
Para que puedas hablarme.
PERMITIR
Grabación de pantalla
Para que pueda ver tu pantalla.
PERMITIR
Controlar aplicaciones
Rellena formularios y haz clic por ti.
PERMITIR
Tus archivos
Escritorio, Documentos, Descargas.
PERMITIR
Editar archivos y ejecutar comandos
Desactivado: Puedo mirar, nunca cambiar.
Abrir al iniciar sesión
Iniciar con tu ordenador.
CONTINUAR
ATRÁS
TOCA PERMITIR EN CADA UNO
¿Permitir que "Jarvis" acceda a tu micrófono?
Jarvis escucha mientras mantienes pulsado el atajo de teclado para hablar.
No permitir Permitir
¡SÍ!
ESPERANDO POR TI...
PERMITIDO
AJUSTES REABRIR
Grabación de pantalla y audio del sistema
Permite que las aplicaciones de abajo graben el contenido de tu pantalla y audio, incluso mientras usas otras aplicaciones.
Arc
Borunni
ChatGPT
Claude
Uso del ordenador Codex
CuaDriver
Discord
Firefox
Google Chrome
python3.11
ScreenBrush
Visual Studio Code
Solo grabación de audio del sistema
Permite que las aplicaciones de abajo accedan y graben el audio de tu sistema.
La privacidad y seguridad está intentando modificar la configuración de tu sistema.
Toca ID o introduce tu contraseña para continuar con la privacidad y seguridad.
Usar contraseña... Cancelar
Aplicaciones
Jarvis 182 MB Aplicación Hoy a las 5:20 PM
Salir y reabrir Más tarde
"Jarvis" está solicitando omitir el selector de ventana privada del sistema y acceder directamente a tu pantalla y audio.
Esto permitirá que Jarvis grabe tu pantalla y audio del sistema, incluyendo información personal o sensible que pueda ser visible o audible.
Permitir Abrir configuración del sistema
Arrástrame a la lista de arriba. ¿Ya estás ahí? Solo enciéndeme.
¡Todo listo!
Control de dispositivos y acceso a datos
Las aplicaciones con este acceso pueden ver y enviar correos electrónicos, editar contactos y fotos, monitorizar tu teclado, rastrear aplicaciones en tu Mac y más.
Jarvis lee archivos en Documentos cuando se lo pides.
No permitir Permitir
Jarvis lee archivos en la carpeta Descargas.
No permitir Permitir
¡LO TENGO!
Ahora lo que vamos a hacer es darle un cerebro a Jarvis. Así que tenemos la opción clásica, o podemos ir con la opción en vivo. Así que la clásica, puedes elegir cualquier modelo que te guste, Claude, GPT o Gemini. Y la opción en vivo, vamos a usar Gemini Live.
Dame un cerebro
Clásico
Escribe o habla, cualquier IA que tengas
En vivo
Habla en voz alta en tiempo real, usa Gemini
Inicia sesión con una cuenta de IA que tengas. ¿Usas GG Coder? Ya has iniciado sesión.
Claude Anthropic
ChatGPT OpenAI
Gemini Google
Usar una clave API en su lugar
Tus mensajes y capturas de pantalla cuando preguntas sobre la pantalla, van al proveedor de IA que elijas, bajo su política de privacidad.
Saltar por ahora
CONTINUAR
CON. CONVERSACIÓN EN TIEMPO REAL.
La conversación en vivo se realiza a través de Gemini. Pega una clave API de Gemini, es gratis.
Pega tu clave API de Gemini
Obtener una clave gratuita
Pega la clave API
GUARDAR
Ahora, rápidamente, un breve repaso de la diferencia entre clásico y en vivo. Clásico es una opción unidireccional, así que tienes que esperar a que genere la respuesta antes de decir lo siguiente. Pero para la opción en vivo, que es Gemini Live, es completamente diferente porque es bidireccional. No tienes que esperar a que el habla se convierta en texto. El modelo puede tomar el habla como entrada y también generar el habla como salida. Y lo más importante es que no tiene que esperar a terminar antes de generar lo siguiente. Así que puedes pausarlo en cualquier momento, lo que hace que la experiencia en vivo sea realmente natural.
NIVEL 1 - DOS FORMAS DE HABLAR CON LA IA
La mayoría de las voces de IA leen. Gemini Live escucha.
CLÁSICO - UN SENTIDO
👤 → Voz→texto → 💎 → Texto→voz → 🔊
EN VIVO - AMBOS SENTIDOS
👤 ↔ tú ↔ 💎 Gemini Live ↔ él ↔ 👤
Escucha el tono, las pausas, la energía.
Así que para esta demostración, vamos a ir con la opción en vivo. Y ahora vamos a ver cómo podemos obtener nuestra clave API de Gemini. Así que simplemente todo lo que tienes que hacer es ir a Google AI Studio, y aquí puedes ver que en la parte superior derecha, tenemos nuestra clave API de creación. Así que aquí vamos a seleccionar nuestros proyectos. Si no tienes un proyecto, simplemente crea un proyecto. Y vamos a darle un nombre a nuestra clave, la vamos a llamar Jarvis, y vamos a crear nuestra clave. Ahora, una vez que tengamos nuestra clave, simplemente vamos a copiar esa clave y la vamos a poner dentro de nuestro Jarvis. Genial. Así que una vez que tengamos nuestra clave lista, lo siguiente que vamos a hacer es controlar cómo sonará Jarvis. O bien puede simplemente emitir solo texto, o también podemos controlar cómo suena. Así que o bien puede usar Gemini aquí u otros proveedores. Simplemente vamos a ir con la opción Gemini aquí. Así que en este caso, vamos a seleccionar la voz. Así que aquí puedes ver que para la voz, podemos seleccionar diferentes opciones. Así que adelante y prueba cuál suena mejor, y simplemente elige la voz correcta para la voz en vivo de Gemini. Vale, así que voy a ir con esta de aquí, suena más a Jarvis. Voy a ir con esa opción. Y lo siguiente que vamos a hacer, puedes ver que te da una visión general de lo que realmente puede hacer, como buscar en la web, dibujar líneas de tiempo, modelos 3D, y mucho más. Así que en este caso, simplemente vamos a hacer clic en continuar aquí, y ahora vamos a llegar a las teclas de acceso directo. Así que rápidamente, para los accesos directos, puedes ver que tenemos la opción de controlar las teclas de acceso rápido. Así que aquí puedes ver que por defecto, estamos seleccionando el control y la opción. Así que si mantienes pulsada esa tecla, o simplemente haces clic en esa tecla, se activará Jarvis.
Google AI Studio
Panel de control
Claves API
Proyectos
Uso y facturación
Límite de tarifa
Gasto
Facturación
Observar
Registros
Registro de cambios
Claves API
Agrupar por: Clave API Proyecto
Filtrar por: Todos los proyectos
Clave Proyecto Creado Nivel de facturación
Clave API de Gemini 15 de noviembre de 2026 Mi cuenta de facturación Nivel 2
10 de julio de 2026 Mi cuenta de facturación Nivel 2
27 de abril de 2026 Mi cuenta de facturación Nivel 2
27 de abril de 2026 Mi cuenta de facturación Nivel 2
30 de abril de 2025 Mi cuenta de facturación Nivel 2
¿No encuentras tus claves API aquí?
Esta lista solo muestra las claves API de los proyectos importados en Google AI Studio. Puedes elegir una nueva clave API arriba. Más información
Importar proyectos
Inicio rápido de API
Crear clave API
Crear una nueva clave
Nombre de tu clave
Clave API de Gemini
Elige un proyecto importado
BookKeepersAI
Importar proyecto
Crear proyecto
BookKeepersAI
BookKeepersAI-App
BookZero-AI-API
EricTech
Clave API de Gemini 2
Jarvis
Crear una nueva clave
¿Cómo debo responder?
El texto aparece en mis burbujas. La voz también lo dice en voz alta. Cámbialo en cualquier momento en el panel de Jarvis.
Solo texto
Respuestas en mis burbujas
Voz + texto
La voz está activada
Hablado por
Fish Audio Gemini VoiceStudio
Voz
Charon - Informativo
Auto-escucha
El micrófono se abre cuando te pregunto algo.
Palabra de activación
Di "Hey Jarvis" para hablar. El micrófono permanece encendido.
CONTINUAR
ASÍ ES COMO SUENO.
Zephyr - Brillante
Puck - Animado
Charon - Informativo
Kore - Firme
Calirrhoe - Fácil de llevar
Autonoe - Brillante
Enceladus - Con aliento
Iapetus - Claro
Umbrel - Fácil de llevar
Algeiba - Suave
Despina - Suave
Tritón - Claro
Esto es lo que puedo hacer
Mírame dibujar en tu escritorio.
PRUÉBAME
Buscar en la web
Respuestas, con su origen.
Gráficos
Números convertidos en gráficos.
Líneas de tiempo
Eventos en orden, de un vistazo.
Ciencia
Moléculas dibujadas a partir de su fórmula.
Modelos 3D
Pequeños modelos que giran.
Planes y listas
Tareas pendientes que te mantienen al día.
¿QUIERES VER?
Tus atajos
Funcionan desde cualquier lugar. Cámbialos si quieres.
Háblame
Mantén pulsado para hablar. Toca para escuchar sin manos.
Mantén pulsado y rodea algo para marcarlo.
Pruébalo: mantén pulsado ⌥ y di hola
Escríbeme
Toca, luego escribe.
Mostrar u ocultarme
Tráeme de vuelta en cualquier momento.
Preguntar sobre un área
Arrastra un cuadro, luego pregunta.
Muy bien, una vez que tengamos eso configurado, lo siguiente que vamos a hacer es ver cómo podemos usarlo. Así que en este caso, voy a hacer clic en control opción. Y puedes ver que tenemos nuestro Jarvis abierto. Así que, hola Jarvis, ¿cómo te va hoy?
Todo funciona sin problemas y estoy a tu servicio hoy.
Genial. Así que Jarvis, ¿puedes mirar mi pantalla actual? ¿Ves que tenemos un modal emergente y estas son mis tarjetas de información?
Contenido del canal - YouTube Studio
Tarjetas
Descartar cambios Guardar
Selecciona un tipo de tarjeta para empezar:
Vídeo
Lista de reproducción
Canal
Enlace
Vídeo: Construí una fábrica de software auto-mejorable
Enlace: https://www.youtube.com/watch?v=aggJvNlZXFA
Tiempo: 1:22
Teaser: Un agente
Pista: "Así que un buen agente, como Claude Code, ya puede hacer muchos trabajos."
Tarjeta 2
Tarjeta: Habilidades de Claude explicadas: 4 habilidades para multiplicar por 10 tu flujo de trabajo de codificación
Enlace: https://www.youtube.com/watch?v=qPC1GQQGgS0
Tiempo: 1:40
Teaser: Habilidades 101
Pista: "¿Qué es una habilidad? Esencialmente, es solo una carpeta."
Tarjeta 3
Tarjeta: Las mejores superpoderes de las habilidades de Claude Code de Matt Pocock
Enlace: https://www.youtube.com/watch?v=B03wM8JjFFM
Tiempo: 5:51
Teaser: Las habilidades de Matt
Pista: "y algunas son de una línea, como Grill Me by Matt Pocock."
Tarjeta 4
Tarjeta: La habilidad de Karpathy acaba de solucionar el mayor problema de Claude Code
Enlace: https://www.youtube.com/watch?v=EngjFrewVSA
Tiempo: 8:15
Teaser: Habilidad gratuita
Pista: "El nivel 5 está usando habilidades que otras personas hicieron, porque muchas de ellas son gratuitas."
Tarjeta 5
Tarjeta: Las nuevas reglas de Anthropic rompen la mayoría de las configuraciones de Claude Code
Enlace: https://www.youtube.com/watch?v=rb_cljx-Fe
Tiempo: 9:10
Teaser: Nuevas reglas
Pista: "Y las reglas escritas para modelos más antiguos se interponen."
En ello, comprobando tu pantalla.
Sí, veo el modal de tarjetas de información abierto y listo para que selecciones un tipo.
Genial. Así que quiero que añadas los siguientes vídeos, y si echas un vistazo a mi otra pestaña, que es mi Google Doc, tengo un montón de tarjetas de información aquí, donde puedes ver que tenemos el nombre del vídeo, el enlace, así como cuándo y también el teaser. Así que, ¿crees que puedes añadir esas cinco tarjetas aquí en mi modal para YouTube Studio?
Déjame buscar esos detalles. Necesitaré que confirmes. Me encargaré de eso con mi operador y te actualizaré en breve.
Sí, no dudes en ir al Google Doc para obtener los vídeos y añadir esos vídeos uno por uno aquí en mi modal de tarjetas de información.
Me encargaré de eso con mi operador y te actualizaré en breve.
Genial. Así que aquí puedes ver que Gemini ha delegado completamente la tarea a un subagente y básicamente ha intentado navegar entre diferentes pestañas y añadir todas las tarjetas de información a estos vídeos. Así que puedes ver la hora exacta, así como el teaser, que es el texto que tenemos para cada una de esas tarjetas de información, todo se ha añadido correctamente a los detalles del vídeo. Y también lo ha guardado, así que todo parece bastante bien. Así que así es como puedes hacer que Gemini controle tu ordenador en tu escritorio y también lo interrumpa en cualquier momento. Así que toda la experiencia es realmente en vivo, como tener una conversación con otra persona. Y además, también puedo probarlo haciendo una tarea sencilla como: "Oye, Jarvis, ¿puedes abrir una nueva pestaña y mostrarme cómo será el tiempo mañana?"
Contenido del canal - YouTube Studio
Tarjetas
Descartar cambios Guardar
+ Tarjeta
Tarjeta de vídeo
Vídeo: Construí una fábrica de software auto-mejorable
Mensaje personalizado (opcional)
Texto del teaser (opcional)
Un agente
Tarjeta de vídeo
01:40:00
Deshacer Rehacer
01:40:05
08:15:00
Minutos: Segundos
Por supuesto. Abriendo esa pestaña para ti ahora.
Por supuesto. Abriendo esa pestaña para ti ahora.
La página del tiempo de Vancouver ya está abierta en tu navegador.
Y además, también puedes abrir la parte superior para acceder a la aplicación. Y puedes ver que tenemos la página de inicio, podemos ver las memorias, así como las habilidades, ¿verdad? Así que estas son todas las habilidades que tenemos de nuestros directorios actuales de nuestro segundo cerebro. Así que todas las habilidades como las habilidades de Matt Pocock, las habilidades de notas de reuniones están todas ahí. Conexiones, si quieres conectarte a alguna aplicación, rutinas, eso estará en el horario. Modelo aquí, puedes ver que podemos cambiarlo a cualquier modelo que queramos, así como los esfuerzos. La apariencia aquí, puedes cambiarla a cualquier avatar que te guste. Hablando, como dije antes, puedes usar la opción clásica, o también puedes ir con la opción en vivo de Gemini. ¿De acuerdo? Si vas con la opción Gemini aquí, probablemente usarás la voz de Gemini. Así que haces clic en eso, puedes elegir cualquier voz que te guste. ¿De acuerdo? Y luego, además, para escuchar, puedes ver que tenemos diferentes opciones para la fuente. Atajos, generales, segundos cerebros, ¿verdad? Aquí es donde puedes cambiar los directorios para las raíces, para lo bruto, para el contexto, que es la wiki, y luego la investigación, los proyectos, así como las carpetas de agentes. Así que todo esto puede ser, ya sabes, localizado dentro de la configuración. Así que digamos que tienes varios proyectos diferentes, eso se pondrá en la carpeta del proyecto. Si tienes una carpeta de investigación, eso también será una ubicación donde puedes echar un vistazo. Así que una vez que tengas esos directorios, ya sabes, Jarvis puede buscar en el lugar correcto la información correcta para el contexto. Así que eso es todo, ¿verdad?, para cómo puedes usar Jarvis. Y me aseguraré de poner el enlace en la descripción de abajo para que puedas acceder a los repositorios.
Jarvis v0.2.11 ACTUALIZACIONES DESACTIVADAS Salir
Inicio
Memoria
Habilidades
Modelo
Apariencia
Hablando
Escuchando
Atajos
General
Segundo cerebro
Novedades
Novedades v0.2.11
Las 4 principales novedades de esta actualización.
No más "enviado" que no lo fue
CORREGIDO
27 de noviembre de 2026 v0.2.11
Cuando no puedo confirmar que la escritura ha llegado, compruebo la pantalla antes de enviar una respuesta.
Se dibujan diagramas
CORREGIDO
27 de noviembre de 2026 v0.2.11
Pedirme que dibuje un diagrama ahora lo dibuja, en lugar de iniciar una habilidad primero.
El esfuerzo avisa cuando es lento
MEJORADO
27 de noviembre de 2026 v0.2.11
Elegir Máx o Ultra esfuerzo ahora dice que las respuestas pueden tardar un minuto.
Cuadros de respuesta encontrados por nombre
CORREGIDO
27 de noviembre de 2026 v0.2.11
Un campo que se muestra como "Añadir una respuesta..." ahora coincide cuando se me pide "Añadir una respuesta..."
Lo que recuerdo Compromisos Me conociste
EricTech prefiere que el asistente responda 1 ❌
EricTech mantiene un "segundo cerebro" / LLM con... ❌
Olvidar todo
Habilidades Conexiones Rutinas
añadir-y-pantalla
Añadir la pantalla final animada de YouTube de Eric (SUSCRI... Ver
añadir-imán-de-clientes
Registra un lead magnet gratuito.erictech.ca... Ver
añadir-reunión
La única puerta al corpus de reuniones. Guárdalo, es... Ver
añadir-ticket
Crear, revisar o comentar tickets en el correo electrónico... Ver
ailabs
Convierte la voz en off o la grabación de Eric en un archivo completo... Ver
preguntar-a-matt
Pregunta qué habilidad o flujo se adapta a tu situación. A... Ver
preguntar-al-tablero
Usar cuando el usuario dice /preguntar-al-tablero, preguntar al... Ver
libro-cero-riso-ledger
Usar al hacer cualquier portada de blog de BookZero, equilibrar... Ver
150 habilidades 1 / 2M
Aplicaciones como Linear y Notion que puedo usar por ti.
No hay aplicaciones conectadas todavía.
CONECTAR UNA APLICACIÓN
Cosas que hago por mi cuenta durante el día.
Resumen matutino
La primera vez que me hablas cada día, empiezo con lo que hay que hacer.
Distracciones de enfoque
Di "enfocar durante 30 minutos". Veo: Google, Reddit.com, x.com...
Editar
Trabajos programados
Un agente trabaja para ti en momentos determinados. Pídeme que programe uno.
No hay trabajos programados todavía.
Aspecto Tamaño
Cada uno tiene su propio nombre y voz.
JARVIS GLAYOS ULTREN SARAH ADRIAN RITA X
Modo de voz
Cómo hablo contigo.
Clásico En vivo
Escucho, pienso, luego hablo, una frase a la vez.
Escucho, pienso, luego hablo, una frase a la vez.
Respuestas habladas
Escúchame y léeme.
Solo texto Voz y texto
PROVEEDOR DE VOZ
Fish Audio Gemini VoiceStudio
MODELO DE VOZ
Drama 3 S2.1 Pro
No quedan créditos, así que está en el nivel gratuito de Fish.
Clave de audio de Fish
Guardada en tu llavero
Cambiar Eliminar
VOZ PARA JARVIS
Charon - Informativo
Flash Lite Flash
Rápido. Cuesta menos.
Clave de Gemini
Así es como sueno.
Hablar sin manos
Habla en lugar de escribir.
Control de voz
Mantén pulsado ^ para hablar
MICRÓFONO
Automático (Micrófono de MacBook Pro)
Silenciar Mac mientras hablas
Otros sonidos se silencian mientras hablas
HABLAR EN
El idioma en el que me hablas.
Automático (idiomas de mi Mac)
Control+Opción Opción+Comando Control+Comando Control+Mayús Opción+Mayús
Resaltar
Mantén pulsadas dos teclas y mueve el cursor para mostrarme algo.
Control+Comando
Mantén pulsado Control+Comando y rodea parte de la pantalla.
Escríbeme
Toca dos teclas juntas para abrir un cuadro de texto junto al cursor.
Opción+Comando Control+Comando Control+Mayús Opción+Mayús
Dónde aparezco
Junto a tu cursor, o desde la parte superior de la pantalla.
Junto al cursor Cápsula Muesca
Modo de juego
En un juego a pantalla completa, me muevo a un panel en el borde de la pantalla.
Permitir edición de archivos y comandos
Cambiar archivos y ejecutar comandos
Omitir avisos de permiso
Continúa sin preguntar primero. Los pasos bloqueados permanecen bloqueados.
Aprender habilidades
Después de una tarea larga que funcionó, guardo el "cómo hacerlo" para la próxima vez.
Abrir al iniciar sesión
Segundo cerebro
Una carpeta de tus notas con las que trabajo: sus reglas, archivos y habilidades.
En uso
/Users/erictech/Desktop/EricOS
Encontrado: raw, context (wiki), research, projects, skills
Usar una carpeta existente Crear una nueva
Ubicaciones
Fuera de la raíz está bien mientras esté en tu carpeta de inicio.
Raíz
/Users/erictech/Desktop/EricOS/_r... Elegir carpeta...
Encontrado
Evidencia bruta
/Users/erictech/Desktop/EricOS/_r... Elegir carpeta...
Encontrado
Contexto (wiki)
/Users/erictech/Desktop/EricOS/_c... Elegir carpeta...
Encontrado
Investigación
/Users/erictech/Desktop/EricOS/_r... Elegir carpeta...
Encontrado
Proyectos
/Users/erictech/Desktop/EricOS/_p... Elegir carpeta...
Encontrado
Carpeta de agentes
/Users/erictech/Desktop/EricOS/_a... Elegir carpeta...
Encontrado
Y si realmente quieres ir un paso más allá, también tenemos una comunidad escolar donde puedes obtener ayuda de inmediato. Así que si eso te interesa, si quieres ir un paso más allá, asegúrate de visitar nuestra comunidad escolar y te veré en otro vídeo.
README Contribución Licencia AGPL-3.0 Seguridad
Jarvis
Habla con tu ordenador como Jarvis.
Ve tu pantalla, señala, dibuja, hace clic y llama a herramientas, todo ello basado en tu segundo cerebro.
macOS Windows Linux escritorio Gemini Claude ChatGPT local modelos licencia AGPL-3.0
Destacar Únete a la comunidad →
Instalar Cómo funciona Segundo cerebro Modelos Seguridad
curl -fsSL https://raw.githubusercontent.com/EricTechPro/jarvis/main/get.sh | bash
CONTRIBUTING.md
LICENSE
PRIVACY.md
README.md
Ver todos los archivos
README Contribución Licencia AGPL-3.0 Seguridad

## En pantalla

- LIVE - Escuchando. Pulsa Control-Opción o Esc para colgar.
- // Busca un array numérico ordenado en orden ascendente.
- function binarySearch(nums, target) {
- let lo = 0, hi = nums.length - 1;
- while (lo <= hi) {
- const mid = Math.floor((lo + hi) / 2);
- if (nums[mid] === target) return mid;
- if (nums[mid] < target) lo = mid + 1;
- else hi = mid - 1;
- }
- return -1;
- }
- const nums = [2, 4, 6, 8, 10];
- console.log('Buscar 8:', binarySearch(nums, 8)); // 3
- console.log('Buscar 5:', binarySearch(nums, 5)); // -1
- console.log('Array vacío:', binarySearch([], 8)); // -1
- Buscar 8: 3
- Buscar 5: -1
- Array vacío: -1
- búsqueda binaria: reduce el rango a la mitad
- Inicio: lo = 0, hi = nums.len - 1
- ¿Es lo <= hi?
- No -> Rango vacío: devuelve -1
- Sí -> mid = Math.floor((lo + hi) / 2)
- Compara nums[mid] con el objetivo
- Coincidencia -> Devuelve mid (el índice)
- Medio demasiado grande -> Mantén la izquierda: hi = mid - 1
- Medio demasiado pequeño -> Mantén la derecha: lo = mid + 1
- Repetir
- Ejemplo: [2, 4, 6, 8, 10], objetivo = 8
- lo = 0, hi = 4, mid = 2 (valor 6)
- 6 < 8, así que lo = 3
- [8, 10], lo = 3, hi = 4, mid = 3 (valor 8)
- 8 coincide con el objetivo, devuelve 3
- Comentarios
- Publicado Más relevante Buscar Estado de respuesta: Sin responder
- Tipo de comentario: Vídeos, Shorts, +1 más
- @nagappanm hace 3 horas Neutral Otro
- Primero
- Responder
- 0 respuestas
- Responder
- Añadir una respuesta...
- @EricWTech hace 0 segundos 96,4 mil suscriptores
- Gracias por ver.
- 1. ¿Cuál es mi nombre?
- - Eric W
- 2. ¿Cuál es el nombre de mi canal de YouTube? Eric W
- -
- 3. ¿Cuál es la fecha de hoy?
- -
- README Contribución Licencia AGPL-3.0 Seguridad
- Jarvis
- Habla con tu ordenador como Jarvis.
- Ve tu pantalla, señala, dibuja, hace clic y llama a herramientas, todo ello basado en tu segundo cerebro.
- QUÉ HACE
- Una videollamada con IA
- Hola Chelsea, aquí tienes tu resumen diario ⬇️
- Toca para descartar
- Envía tu depósito de seguridad de 1.000.000 $ 💰 para el mejor apartamento de 5 días antes del final del día, 25 de abril. 🗓️ Asegura el alquiler
- Recordarme
- Renunciar al depósito
- Videollamada
- Hablar con él
- Compartir pantalla
- Interrumpir
- EL TRUCO
- No puede tocar tus cosas
- Abrir tu navegador
- Leer tus notas
- Controlar tu ordenador
- NIVEL 1 - DOS FORMAS DE HABLAR CON LA IA
- La mayoría de las voces de IA leen. Gemini Live escucha.
- CLÁSICO - UN SENTIDO
- 👤 → Voz→texto → 💎 → Texto→voz → 🔊
- EN VIVO - AMBOS SENTIDOS
- 👤 ↔ tú ↔ 💎 Gemini Live ↔ él ↔ 👤
- Escucha el tono, las pausas, la energía.
- NIVEL 1 - CÓMO SE SIENTE
- Toma turnos, o interrumpe en cualquier momento
- CLÁSICO
- Tú hablas → pensando... → Él habla → tú esperas
- EN VIVO
- Tú hablas → Él habla → Tú interrumpes → él se detiene
- Jarvis
- Habla con tu ordenador como Jarvis.
- Ve tu pantalla, señala, dibuja, hace clic y llama a herramientas, todo ello basado en tu segundo cerebro.
- Cerebro, memoria, manos
- Memoria
- _context/
- projects/
- notes/
- skills/
- lee
- Cerebro · Gemini Live
- actúa
- Manos
- EricTechPro / jarvis
- Código Incidencias Solicitudes de extracción Acciones Proyectos Seguridad y calidad Insights
- jarvis Público
- main
- Ir al archivo
- Código
- .githubhooks
- [feat] jarvis: compilación inicial hace 39 minutos
- .github
- [feat] jarvis: compilación inicial hace 39 minutos
- Acerca de
- Habla con tu ordenador como Jarvis. Ve tu pantalla, señala, dibuja, hace clic y llama a herramientas, todo ello basado en tu segundo cerebro.
- Versiones 1
- Jarvis v0.2.0 Última
- hace 16 minutos
- Colaboradores 3
- EricTechPro Eric Tech
- claude Claude
- dependabot [bot]
- Idiomas
- JavaScript 75.2% Rust 8.5% Swift 8.5% CSS 1.6% HTML 0.5% Shell 0.5% PowerShell 0.1%
- THIRD_PARTY_NOTICE.txt
- get.ps1
- get.sh
- README Contribución Licencia AGPL-3.0 Seguridad
- Instalar Cómo funciona Segundo cerebro Modelos Seguridad
- Instalar
- macOS y Linux:
- curl -fsSL https://raw.githubusercontent.com/EricTechPro/jarvis/main/get.sh | bash
- ¡Copiado!
- Windows (PowerShell):
- curl.exe -fsSL https://raw.githubusercontent.com/EricTechPro/jarvis/main/get.ps1 | powershell.exe
- Compilar desde el código fuente en su lugar:
- git clone https://github.com/EricTechPro/jarvis/showcase/tauri
- Instalador de Jarvis
- -> descargando https://github.com/EricTechPro/jarvis/releases/latest/download/Jarvis-macos-arm64.dmg
- ######################################################################## 100.0%
- Hola, soy JARVIS.
- Vivo en tu pantalla, te ayudo con tu trabajo y te mantengo al día. La configuración tarda un minuto.
- Mi aspecto
- Cada uno tiene su propia voz. Cámbialo en Ajustes.
- JARVIS GlayOS Ultren Sarah Adrian Rita X
- Mi tamaño
- El cursor es un pequeño puntero.
- Predeterminado Pequeño Cursor
- VAMOS
- OH, BIEN, UNA NUEVA PRUEBA.
- A TU SERVICIO.
- ¡TAMAÑO DIVERTIDO!
- ¡PEQUEÑO PUNTERO YO!
- ¡TAMAÑO COMPLETO!
- Déjame ayudarte
- Solo se usa cuando me preguntas algo.
- Micrófono
- Para que puedas hablarme.
- PERMITIR
- Grabación de pantalla
- Para que pueda ver tu pantalla.
- PERMITIR
- Controlar aplicaciones
- Rellena formularios y haz clic por ti.
- PERMITIR
- Tus archivos
- Escritorio, Documentos, Descargas.
- PERMITIR
- Editar archivos y ejecutar comandos
- Desactivado: Puedo mirar, nunca cambiar.
- Abrir al iniciar sesión
- Iniciar con tu ordenador.
- CONTINUAR
- ATRÁS
- TOCA PERMITIR EN CADA UNO
- ¿Permitir que "Jarvis" acceda a tu micrófono?
- Jarvis escucha mientras mantienes pulsado el atajo de teclado para hablar.
- No permitir Permitir
- ¡SÍ!
- ESPERANDO POR TI...
- PERMITIDO
- AJUSTES REABRIR
- Grabación de pantalla y audio del sistema
- Permite que las aplicaciones de abajo graben el contenido de tu pantalla y audio, incluso mientras usas otras aplicaciones.
- Arc
- Borunni
- ChatGPT
- Claude
- Uso del ordenador Codex
- CuaDriver
- Discord
- Firefox
- Google Chrome
- python3.11
- ScreenBrush
- Visual Studio Code
- Solo grabación de audio del sistema
- Permite que las aplicaciones de abajo accedan y graben el audio de tu sistema.
- La privacidad y seguridad está intentando modificar la configuración de tu sistema.
- Toca ID o introduce tu contraseña para continuar con la privacidad y seguridad.
- Usar contraseña... Cancelar
- Aplicaciones
- Jarvis 182 MB Aplicación Hoy a las 5:20 PM
- Salir y reabrir Más tarde
- "Jarvis" está solicitando omitir el selector de ventana privada del sistema y acceder directamente a tu pantalla y audio.
- Esto permitirá que Jarvis grabe tu pantalla y audio del sistema, incluyendo información personal o sensible que pueda ser visible o audible.
- Permitir Abrir configuración del sistema
- Arrástrame a la lista de arriba. ¿Ya estás ahí? Solo enciéndeme.
- ¡Todo listo!
- Control de dispositivos y acceso a datos
- Las aplicaciones con este acceso pueden ver y enviar correos electrónicos, editar contactos y fotos, monitorizar tu teclado, rastrear aplicaciones en tu Mac y más.
- Jarvis lee archivos en Documentos cuando se lo pides.
- No permitir Permitir
- Jarvis lee archivos en la carpeta Descargas.
- No permitir Permitir
- ¡LO TENGO!
- Dame un cerebro
- Clásico
- Escribe o habla, cualquier IA que tengas
- En vivo
- Habla en voz alta en tiempo real, usa Gemini
- Inicia sesión con una cuenta de IA que tengas. ¿Usas GG Coder? Ya has iniciado sesión.
- Claude Anthropic
- ChatGPT OpenAI
- Gemini Google
- Usar una clave API en su lugar
- Tus mensajes y capturas de pantalla cuando preguntas sobre la pantalla, van al proveedor de IA que elijas, bajo su política de privacidad.
- Saltar por ahora
- CONTINUAR
- CON. CONVERSACIÓN EN TIEMPO REAL.
- La conversación en vivo se realiza a través de Gemini. Pega una clave API de Gemini, es gratis.
- Pega tu clave API de Gemini
- Obtener una clave gratuita
- Pega la clave API
- GUARDAR
- NIVEL 1 - DOS FORMAS DE HABLAR CON LA IA
- La mayoría de las voces de IA leen. Gemini Live escucha.
- CLÁSICO - UN SENTIDO
- 👤 → Voz→texto → 💎 → Texto→voz → 🔊
- EN VIVO - AMBOS SENTIDOS
- 👤 ↔ tú ↔ 💎 Gemini Live ↔ él ↔ 👤
- Escucha el tono, las pausas, la energía.
- Google AI Studio
- Panel de control
- Claves API
- Proyectos
- Uso y facturación
- Límite de tarifa
- Gasto
- Facturación
- Observar
- Registros
- Registro de cambios
- Claves API
- Agrupar por: Clave API Proyecto
- Filtrar por: Todos los proyectos
- Clave Proyecto Creado Nivel de facturación
- Clave API de Gemini 15 de noviembre de 2026 Mi cuenta de facturación Nivel 2
- 10 de julio de 2026 Mi cuenta de facturación Nivel 2
- 27 de abril de 2026 Mi cuenta de facturación Nivel 2
- 27 de abril de 2026 Mi cuenta de facturación Nivel 2
- 30 de abril de 2025 Mi cuenta de facturación Nivel 2
- ¿No encuentras tus claves API aquí?
- Esta lista solo muestra las claves API de los proyectos importados en Google AI Studio. Puedes elegir una nueva clave API arriba. Más información
- Importar proyectos
- Inicio rápido de API
- Crear clave API
- Crear una nueva clave
- Nombre de tu clave
- Clave API de Gemini
- Elige un proyecto importado
- BookKeepersAI
- Importar proyecto
- Crear proyecto
- BookKeepersAI
- BookKeepersAI-App
- BookZero-AI-API
- EricTech
- Clave API de Gemini 2
- Jarvis
- Crear una nueva clave
- ¿Cómo debo responder?
- El texto aparece en mis burbujas. La voz también lo dice en voz alta. Cámbialo en cualquier momento en el panel de Jarvis.
- Solo texto
- Respuestas en mis burbujas
- Voz + texto
- La voz está activada
- Hablado por
- Fish Audio Gemini VoiceStudio
- Voz
- Charon - Informativo
- Auto-escucha
- El micrófono se abre cuando te pregunto algo.
- Palabra de activación
- Di "Hey Jarvis" para hablar. El micrófono permanece encendido.
- CONTINUAR
- ASÍ ES COMO SUENO.
- Zephyr - Brillante
- Puck - Animado
- Charon - Informativo
- Kore - Firme
- Calirrhoe - Fácil de llevar
- Autonoe - Brillante
- Enceladus - Con aliento
- Iapetus - Claro
- Umbrel - Fácil de llevar
- Algeiba - Suave
- Despina - Suave
- Tritón - Claro
- Esto es lo que puedo hacer
- Mírame dibujar en tu escritorio.
- PRUÉBAME
- Buscar en la web
- Respuestas, con su origen.
- Gráficos
- Números convertidos en gráficos.
- Líneas de tiempo
- Eventos en orden, de un vistazo.
- Ciencia
- Moléculas dibujadas a partir de su fórmula.
- Modelos 3D
- Pequeños modelos que giran.
- Planes y listas
- Tareas pendientes que te mantienen al día.
- ¿QUIERES VER?
- Tus atajos
- Funcionan desde cualquier lugar. Cámbialos si quieres.
- Háblame
- Mantén pulsado para hablar. Toca para escuchar sin manos.
- Mantén pulsado y rodea algo para marcarlo.
- Pruébalo: mantén pulsado ⌥ y di hola
- Escríbeme
- Toca, luego escribe.
- Mostrar u ocultarme
- Tráeme de vuelta en cualquier momento.
- Preguntar sobre un área
- Arrastra un cuadro, luego pregunta.
- Contenido del canal - YouTube Studio
- Tarjetas
- Descartar cambios Guardar
- + Tarjeta
- Tarjeta de vídeo
- Vídeo: Construí una fábrica de software auto-mejorable
- Mensaje personalizado (opcional)
- Texto del teaser (opcional)
- Un agente
- Tarjeta de vídeo
- 01:40:00
- Deshacer Rehacer
- 01:40:05
- 08:15:00
- Minutos: Segundos
- Por supuesto. Abriendo esa pestaña para ti ahora.
- La página del tiempo de Vancouver ya está abierta en tu navegador.
- Jarvis v0.2.11 ACTUALIZACIONES DESACTIVADAS Salir
- Inicio
- Memoria
- Habilidades
- Modelo
- Apariencia
- Hablando
- Escuchando
- Atajos
- General
- Segundo cerebro
- Novedades
- Novedades v0.2.11
- Las 4 principales novedades de esta actualización.
- No más "enviado" que no lo fue
- CORREGIDO
- 27 de noviembre de 2026 v0.2.11
- Cuando no puedo confirmar que la escritura ha llegado, compruebo la pantalla antes de enviar una respuesta.
- Se dibujan diagramas
- CORREGIDO
- 27 de noviembre de 2026 v0.2.11
- Pedirme que dibuje un diagrama ahora lo dibuja, en lugar de iniciar una habilidad primero.
- El esfuerzo avisa cuando es lento
- MEJORADO
- 27 de noviembre de 2026 v0.2.11
- Elegir Máx o Ultra esfuerzo ahora dice que las respuestas pueden tardar un minuto.
- Cuadros de respuesta encontrados por nombre
- CORREGIDO
- 27 de noviembre de 2026 v0.2.11
- Un campo que se muestra como "Añadir una respuesta..." ahora coincide cuando se me pide "Añadir una respuesta..."
- Lo que recuerdo Compromisos Me conociste
- EricTech prefiere que el asistente responda 1 ❌
- EricTech mantiene un "segundo cerebro" / LLM con... ❌
- Olvidar todo
- Habilidades Conexiones Rutinas
- añadir-y-pantalla
- Añadir la pantalla final animada de YouTube de Eric (SUSCRI... Ver
- añadir-imán-de-clientes
- Registra un lead magnet gratuito.erictech.ca... Ver
- añadir-reunión
- La única puerta al corpus de reuniones. Guárdalo, es... Ver
- añadir-ticket
- Crear, revisar o comentar tickets en el correo electrónico... Ver
- ailabs
- Convierte la voz en off o la grabación de Eric en un archivo completo... Ver
- preguntar-a-matt
- Pregunta qué habilidad o flujo se adapta a tu situación. A... Ver
- preguntar-al-tablero
- Usar cuando el usuario dice /preguntar-al-tablero, preguntar al... Ver
- libro-cero-riso-ledger
- Usar al hacer cualquier portada de blog de BookZero, equilibrar... Ver
- 150 habilidades 1 / 2M
- Aplicaciones como Linear y Notion que puedo usar por ti.
- No hay aplicaciones conectadas todavía.
- CONECTAR UNA APLICACIÓN
- Cosas que hago por mi cuenta durante el día.
- Resumen matutino
- La primera vez que me hablas cada día, empiezo con lo que hay que hacer.
- Distracciones de enfoque
- Di "enfocar durante 30 minutos". Veo: Google, Reddit.com, x.com...
- Editar
- Trabajos programados
- Un agente trabaja para ti en momentos determinados. Pídeme que programe uno.
- No hay trabajos programados todavía.
- Aspecto Tamaño
- Cada uno tiene su propio nombre y voz.
- JARVIS GLAYOS ULTREN SARAH ADRIAN RITA X
- Modo de voz
- Cómo hablo contigo.
- Clásico En vivo
- Escucho, pienso, luego hablo, una frase a la vez.
- Escucho, pienso, luego hablo, una frase a la vez.
- Respuestas habladas
- Escúchame y léeme.
- Solo texto Voz y texto
- PROVEEDOR DE VOZ
- Fish Audio Gemini VoiceStudio
- MODELO DE VOZ
- Drama 3 S2.1 Pro
- No quedan créditos, así que está en el nivel gratuito de Fish.
- Clave de audio de Fish
- Guardada en tu llavero
- Cambiar Eliminar
- VOZ PARA JARVIS
- Charon - Informativo
- Flash Lite Flash
- Rápido. Cuesta menos.
- Clave de Gemini
- Así es como sueno.
- Hablar sin manos
- Habla en lugar de escribir.
- Control de voz
- Mantén pulsado ^ para hablar
- MICRÓFONO
- Automático (Micrófono de MacBook Pro)
- Silenciar Mac mientras hablas
- Otros sonidos se silencian mientras hablas
- HABLAR EN
- El idioma en el que me hablas.
- Automático (idiomas de mi Mac)
- Control+Opción Opción+Comando Control+Comando Control+Mayús Opción+Mayús
- Resaltar
- Mantén pulsadas dos teclas y mueve el cursor para mostrarme algo.
- Control+Comando
- Mantén pulsado Control+Comando y rodea parte de la pantalla.
- Escríbeme
- Toca dos teclas juntas para abrir un cuadro de texto junto al cursor.
- Opción+Comando Control+Comando Control+Mayús Opción+Mayús
- Dónde aparezco
- Junto a tu cursor, o desde la parte superior de la pantalla.
- Junto al cursor Cápsula Muesca
- Modo de juego
- En un juego a pantalla completa, me muevo a un panel en el borde de la pantalla.
- Permitir edición de archivos y comandos
- Cambiar archivos y ejecutar comandos
- Omitir avisos de permiso
- Continúa sin preguntar primero. Los pasos bloqueados permanecen bloqueados.
- Aprender habilidades
- Después de una tarea larga que funcionó, guardo el "cómo hacerlo" para la próxima vez.
- Abrir al iniciar sesión
- Segundo cerebro
- Una carpeta de tus notas con las que trabajo: sus reglas, archivos y habilidades.
- En uso
- /Users/erictech/Desktop/EricOS
- Encontrado: raw, context (wiki), research, projects, skills
- Usar una carpeta existente Crear una nueva
- Ubicaciones
- Fuera de la raíz está bien mientras esté en tu carpeta de inicio.
- Raíz
- /Users/erictech/Desktop/EricOS/_r... Elegir carpeta...
- Encontrado
- Evidencia bruta
- /Users/erictech/Desktop/EricOS/_r... Elegir carpeta...
- Encontrado
- Contexto (wiki)
- /Users/erictech/Desktop/EricOS/_c... Elegir carpeta...
- Encontrado
- Investigación
- /Users/erictech/Desktop/EricOS/_r... Elegir carpeta...
- Encontrado
- Proyectos
- /Users/erictech/Desktop/EricOS/_p... Elegir carpeta...
- Encontrado
- Carpeta de agentes
- /Users/erictech/Desktop/EricOS/_a... Elegir carpeta...
- Encontrado
- README Contribución Licencia AGPL-3.0 Seguridad
- Jarvis
- Habla con tu ordenador como Jarvis.
- Ve tu pantalla, señala, dibuja, hace clic y llama a herramientas, todo ello basado en tu segundo cerebro.
- macOS Windows Linux escritorio Gemini Claude ChatGPT local modelos licencia AGPL-3.0
- Destacar Únete a la comunidad →
- Instalar Cómo funciona Segundo cerebro Modelos Seguridad
- curl -fsSL https://raw.githubusercontent.com/EricTechPro/jarvis/main/get.sh | bash
- CONTRIBUTING.md
- LICENSE
- PRIVACY.md
- README.md
- Ver todos los archivos
- README Contribución Licencia AGPL-3.0 Seguridad

## Notas

- Etiquetas: jarvis, ia, asistente personal, gemini live, control de ordenador
- Calidad de la transcripción automática: alta
- Procesado por AETERNA en segundo plano con gemini-2.5-flash.
- Rótulos en mayúsculas no encontrados en el texto limpio: SUBSCRI.
