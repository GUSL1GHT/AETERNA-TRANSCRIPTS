# Instala tu propio Jarvis con Claude Code y agentes

28/11/2026 · YouTube · [Ver el vídeo](https://www.youtube.com/watch?v=jLe2NujMjnU)

## De qué va

Tutorial paso a paso para instalar y configurar un asistente personal tipo Jarvis utilizando Claude Code, explicando los costos, los componentes necesarios y los errores comunes a evitar.

## Ideas

- Instalar Node.js, Chrome y Claude Code.
- Configurar el archivo de configuración de Jarvis (puerto, modelo, carpeta, herramientas, personalidad).
- Entender los costos de suscripción vs. API de Claude.
- Solucionar errores comunes como 'burbuja vacía' o herramientas no permitidas.

## Lo que dice el vídeo

Todos los que vieron mi vídeo de Jarvis me pidieron lo mismo. Enséñame a instalarlo. Esto es mi Jarvis. Jarvis, lanza un agente que cuente cuántos archivos hay en la carpeta de arriba y dime el número. El agente terminó. En la carpeta Jarvis hay 12 archivos sueltos. Si cuentas también las subcarpetas, son 28 en total, sin node_modules, .git ni entornos virtuales. 61 centavos. Medido en el registro de sesiones. Hace dos semanas te conté los nueve pasos, pero uno de ustedes me escribió algo que dolió y tenía razón. Quería ver el paso a paso, no solo palabras. Nueve pasos en teoría. La instalación en pantalla. Así que hoy no hay teoría. En pantalla. Hoy lo instalas conmigo, desde una carpeta vacía, con cada comando en pantalla. Mira lo que pasa aquí. Le pido que cuente los archivos de su carpeta. Un cerebro decide, los agentes ejecutan. El cerebro que decide no lo hace él mismo. Lanza un agente más económico, que aparece en el panel de la derecha con su cronómetro. El agente termina, el cerebro me resume el resultado en una frase y abajo queda lo que costó y lo que tardó. Eso es un Jarvis de verdad. La diferencia con un chat, un chat responde. Esto delega, ejecuta y te rinde cuentas. En lo que dura este vídeo pasan tres cosas. Tres cosas. Primero, ¿qué descargas? Lo que descargas. Son cuatro cosas y dos son gratis. Node - gratis. Chrome - gratis. Claude Code - tu plan. La carpeta - descripción. Segundo, ¿cuánto cuesta de verdad? Con números medidos, no inventados. Y tercero, la instalación completa, más los cuatro errores que rompen este sistema. Uno de ellos me pasó grabando este mismo vídeo y te lo voy a enseñar tal cual salió. Paso uno. ¿Qué descargas? Son cuatro cosas. La primera es Node, lo que hace correr el servidor de Jarvis. Entras a la página oficial de Node y bajas la versión LTS, gratis. La segunda es Chrome, porque el micrófono y la voz de Jarvis usan el reconocimiento de voz del navegador, también gratis. La tercera es Claude Code. Según la documentación oficial de Claude Code, en Mac y en Linux es una sola línea que pegas en la terminal, y en Windows hay otra para PowerShell. Y la cuarta es la carpeta de Jarvis que te dejo en la descripción. Pesa lo que pesa una foto. Comenta. Instalar. Y si me ves en Instagram, comenta "instalar" y te la mando por privado, con esta guía paso a paso. Antes de seguir, comprueba que todo quedó instalado. Abres la terminal y escribes node --version. Si te devuelve un número, listo. Lo mismo con npm y con claude. Y aquí va algo que casi nadie te dice. La primera vez tienes que abrir Claude Code a mano, escribiendo claude para iniciar sesión con tu cuenta. Antes de Jarvis. Abre Claude e inicia sesión. Jarvis usa esa misma sesión por debajo. Si no inicias sesión antes, Jarvis no tiene con qué pensar. Ahora, la pregunta que más me hicieron en el vídeo anterior: ¿cuánto me cuesta esto al mes si lo uso dos horas al día? Te voy a dar el número, pero primero tienes que entender que hay dos formas de pagar y son muy distintas. La primera forma es la suscripción. Claude Pro vale 20 $ al mes, o 17 $ si eliges el plan anual. Claude Max vale 100 $, o 200 $ en su versión 20x. Claude Pro. $20 / mes. $17 al mes si pagas el año. Claude Max. $100 / mes - 5x. $200 / mes en la versión 20x. Claude Code incluido. Tu Jarvis descuenta de tu plan. Con cualquiera de las dos, Claude Code viene incluido y tu Jarvis no te cobra por turno, descuenta de los límites de tu plan. La mayoría cree que suscripción y API son lo mismo. En realidad no se parecen en nada. La API te factura por uso, por cada millón de tokens que lee y escribe, Fable vale 10 y 50 $. Opus 4 y 20. Sonnet 2 y 10. Modelo. Lee. Escribe. Fable $10 - $50. Opus $4 - $20. Sonnet $2 - $10. ¿Ves la distancia? 5x entre el más caro y el más económico. Entre el más caro y el más económico hay cinco veces de diferencia. Y ojo con esto, porque casi nadie lo cuenta. En el plan Pro, Fable no viene incluido, lo cubres aparte con créditos de uso. En Max sí viene, pero solo hasta la mitad de tu límite semanal. Si estás en Pro, tu cerebro es Opus o Sonnet. Ahora, el recibo. Jarvis anota cada turno en un archivo de registro, con lo que valió y lo que tardó. Mira los dos turnos de este vídeo. El primero, una pregunta simple, 37 centavos. El segundo, con un agente de por medio, 61 centavos. Ese es el precio a tarifa de API. Lo que costó cada turno. Medido. $0.37 pregunta simple - 10s. $0.61 con un agente - 26s. ¿Cuánto es al mes? Si haces 20 turnos al día por API, son entre 7 y 12 $ diarios, de 220 a 365 $ al mes. Con suscripción, no pagas por turno: se descuenta de tu límite. Con suscripción, ese mismo uso no se factura por turno. Cada turno queda anotado y se descuenta de tu límite. Mi consejo. ¿Lo vas a usar a diario? Suscripción. ¿Solo quieres probarlo? Pro + Sonnet. Ya sabes qué bajar y cuánto te va a costar. Ahora sí, lo instalamos tú y yo, juntos, comando por comando. Si todavía no bajaste la carpeta, está en la descripción. Descárgala ahora y sigue conmigo. Quédate, porque lo que viene es lo que nadie te enseña en un vídeo de 30 segundos. Siguiente paso, descomprimes la carpeta. Adentro hay muy poco: un servidor, una página web, un archivo de configuración, el lanzador y una carpeta de trabajo vacía. Entras a la carpeta y escribes npm install. Tarda menos de un segundo, porque el servidor tiene una sola dependencia, una librería que se llama WS y que conecta la página con el cerebro. Cero vulnerabilidades. El servidor. Node + 1 dependencia (WS). Si esto te sale bien, ya hiciste la mitad. Ahora abre el archivo de configuración, el que se llama config, porque ahí está todo lo que importa. El puerto, que es por donde lo abres en el navegador. El cerebro, que es el modelo que decide. La carpeta de trabajo, que es donde Jarvis puede leer y escribir. La lista de herramientas que le permites usar. Y su personalidad, escrita en español normal. Si quieres que te hable distinto, cambias ese texto y listo. No hay que programar nada. Paso tres, lo enciendes. Ejecutas el lanzador, el archivo Jarvis que viene en la carpeta, y en menos de un segundo te dice que Jarvis está vivo en tu propia computadora, en el puerto 4747. Tu puerto localhost:4747. El navegador se abre solo. La página vive en tu máquina, no en un servidor ajeno. Y para apagarlo, escribes el mismo lanzador con la palabra stop. Y ahora el primer comando. Puedes mantener apretado el micrófono y hablarle, o escribirle, que es lo que hago aquí. Le pido que se presente en dos frases. Mira cómo va saliendo la respuesta palabra por palabra y cómo al final te marca lo que costó. 37 centavos, 10 segundos. Primer turno. $0.37 - 10s. Y si tienes la voz activada, te lo lee en voz alta. El micrófono funciona en Chrome. Si tú usas otro navegador, escríbele y listo. Ahora lo interesante. Le pido algo que requiere trabajo, contar archivos en una carpeta. Mira el panel de la derecha. Aparece una tarjeta azul que dice Sonnet. Es un agente que el cerebro acaba de lanzar. Tiene su cronómetro, 14 segundos. El agente Sonnet - 14s. Cuando termina, sale la palomita y el cerebro me da el resultado. Son tres niveles. Tú das la orden, el cerebro decide y resume y el agente ejecuta. Así tienes un cerebro potente pensando y agentes económicos haciendo el trabajo pesado. Y ahora la parte que me prometí enseñarte, porque la primera vez que encendí este Jarvis para grabar este vídeo, no funcionó. ¿Sabes qué salió? Nada. Mira, le escribo y me devuelve una burbuja vacía, 0 $, segundo y medio. Sin error, sin aviso. Parece que el sistema está roto. Error 1. Jarvis está roto. El cerebro no está en tu plan. Pero no estaba roto. Le pregunté directo a Claude Code, a mano, con el mismo modelo y ahí sí me dijo la verdad. Te quedaste sin créditos de uso. El cerebro estaba configurado en Fable y en mi plan Fable ya había llegado a su tope de la semana. El arreglo. Brainmodel: Opus o Sonnet. El arreglo es una línea. En el archivo de configuración cambias el cerebro a Opus o a Sonnet si estás en Pro. Apagas, enciendes y vuelve a contestar. Si te sale la burbuja vacía, es esto casi siempre. Los 4 errores. Los otros errores están en las instrucciones y te ahorran una tarde entera. Burbuja vacía. Cambia el cerebro. Nunca bypass permissions. No cambies la carpeta. Herramienta. A la lista. Número dos. Nunca uses el modo que se salta los permisos. Suena más cómodo, ¿verdad? Pero sin una terminal delante, Claude se queda esperando una confirmación que nadie le va a dar y tu Jarvis se queda colgado. Por eso, el servidor usa el modo que no pregunta, más una lista cerrada de herramientas permitidas. Número tres. Si tu Jarvis se olvida de lo que le dijiste, es porque la memoria de la conversación depende de la carpeta desde la que arranca. El servidor siempre arranca desde la carpeta de trabajo. No la cambies a mitad de una conversación. Y número cuatro. Si te dice que no puede usar una herramienta, no está fallando. Esa herramienta no está en su lista. La agregas en el archivo de configuración, reinicias y listo. Y con eso ya tienes tu Jarvis corriendo en tu computadora, sabiendo lo que cuesta cada turno y cómo arreglarlo si se rompe. Pero un Jarvis es una sola pieza. Lo que yo uso todos los días es la fábrica, el sistema donde mi contenido del día sale hecho con una orden, con mi cara y con mi voz. Y la comunidad donde lo instalamos juntos, paso a paso, como hoy. El enlace está en la descripción. La carpeta de Jarvis y esta guía también están ahí. Y en Instagram, comenta "instalar". Y tú, ¿qué es lo primero que le vas a pedir a tu Jarvis? Escríbelo abajo. En el próximo vídeo tomo la orden más pedida y la conecto en vivo, de principio a fin para que la copies tal cual. Y ya vas a ver lo que pasa cuando tu Jarvis ya no solo te contesta, sino que trabaja por ti. Máquina IA. Instala el tuyo. Comenta instalar. Siguiente vídeo. Suscríbete.

## En pantalla

- LO QUE COSTÓ ESE TURNO
- 61 CENTAVOS
- MEDIDO EN EL REGISTRO DE SESIONES
- LO QUE PEDISTE
- NUEVE PASOS EN TEORÍA
- LA INSTALACIÓN EN PANTALLA
- PASO A PASO
- EN PANTALLA
- CÓMO FUNCIONA
- UN CEREBRO DECIDE, LOS AGENTES EJECUTAN
- NODE - GRATIS
- CHROME - GRATIS
- CLAUDE CODE - TU PLAN
- LA CARPETA - DESCRIPCIÓN
- INSTALAR
- node --version
- npm
- claude
- ANTES DE JARVIS
- ABRE CLAUDE E INICIA SESIÓN
- CLAUDE PRO
- $20 / mes
- $17 al mes si pagas el año
- CLAUDE MAX
- $100 / mes - 5x
- $200 / mes en la versión 20x
- CLAUDE CODE INCLUIDO - TU JARVIS DESCUENTA DE TU PLAN
- MODELO
- LEE - ESCRIBE
- Fable $10 - $50
- Opus $4 - $20
- Sonnet $2 - $10
- LO QUE COSTÓ CADA TURNO - MEDIDO
- $0.37 pregunta simple - 10s
- $0.61 con un agente - 26s
- ¿Cuánto es al mes?
- CON SUSCRIPCIÓN, NO PAGAS POR TURNO: SE DESCUENTA DE TU LÍMITE
- MI CONSEJO
- ¿Lo vas a usar a diario?
- Suscripción
- ¿Solo quieres probarlo?
- Pro + Sonnet
- EL SERVIDOR
- NODE + 1 DEPENDENCIA (WS)
- config
- TU PUERTO LOCALHOST:4747
- PRIMER TURNO $0.37 - 10S
- EL AGENTE SONNET - 14S
- ERROR 1
- JARVIS ESTÁ ROTO
- EL CEREBRO NO ESTÁ EN TU PLAN
- EL ARREGLO
- BRAINMODEL: OPUS O SONNET
- LOS 4 ERRORES
- BURBUJA VACÍA -> CAMBIA EL CEREBRO
- NUNCA BYPASS PERMISSIONS
- NO CAMBIES LA CARPETA
- HERRAMIENTA -> A LA LISTA
- MÁQUINA IA
- INSTALA EL TUYO
- COMENTA INSTALAR
- SIGUIENTE VÍDEO
- SUSCRÍBETE

## Notas

- Etiquetas: jarvis, claude code, agentes, ia personal, instalación
- Calidad de la transcripción automática: alta
- Procesado por AETERNA en segundo plano con gemini-2.5-flash.
