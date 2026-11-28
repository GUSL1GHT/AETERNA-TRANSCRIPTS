# Instala tu propio Jarvis con Claude Code paso a paso

28/11/2026 · YouTube · [Ver el vídeo](https://www.youtube.com/watch?v=jLe2NujMjnU)

## De qué va

Este vídeo muestra la instalación completa de un asistente tipo Jarvis utilizando Claude Code, detallando los requisitos, costos y posibles errores para que el usuario pueda replicarlo en su propia computadora.

## Ideas

- Instalar Node.js y Chrome como requisitos previos.
- Configurar Claude Code y la carpeta de Jarvis.
- Entender los costos de uso de la API y suscripción.
- Solucionar errores comunes como la 'burbuja vacía'.

## Lo que dice el vídeo

Todos los que vieron mi vídeo de Jarvis me pidieron lo mismo: enséñame a instalarlo.
Esto es mi Jarvis.
Jarvis, lanza un agente que cuente cuántos archivos hay en la carpeta de arriba y dime el número.
El agente terminó. En la carpeta Jarvis hay 12 archivos sueltos. Si cuentas también las subcarpetas, son 28 en total, sin node_modules, .git ni entornos virtuales.
61 CENTAVOS
MEDIDO EN EL REGISTRO DE SESIONES
Hace dos semanas te conté los nueve pasos, pero uno de ustedes me escribió algo que dolió y tenía razón. Quería ver el paso a paso, no solo palabras.
NUEVE PASOS EN TEORÍA
LA INSTALACIÓN EN PANTALLA
Así que hoy no hay teoría.
PASO A PASO
EN PANTALLA
Hoy lo instalas conmigo, desde una carpeta vacía, con cada comando en pantalla. Mira lo que pasa aquí.
Le pido que cuente los archivos de su carpeta.
UN CEREBRO DECIDE
LOS AGENTES EJECUTAN
El cerebro que decide no lo hace él mismo. Lanza un agente más económico, que aparece en el panel de la derecha con su cronómetro.
El agente termina, el cerebro me resume el resultado en una frase y abajo queda lo que costó y lo que tardó. Eso es un Jarvis de verdad. La diferencia con un chat, un chat responde. Esto delega, ejecuta y te rinde cuentas.
En lo que dura este vídeo pasan tres cosas.
TRES COSAS
QUÉ DESCARGAS
CUÁNTO CUESTA
INSTALACIÓN + 4 ERRORES
Primero, ¿qué descargas?
LO QUE DESCARGAS
NODE • GRATIS
CHROME • GRATIS
CLAUDE CODE • TU PLAN
LA CARPETA • DESCRIPCIÓN
Son cuatro cosas y dos son gratis. Segundo, ¿cuánto cuesta de verdad? Con números medidos, no inventados. Y tercero, la instalación completa, más los cuatro errores que rompen este sistema. Uno de ellos me pasó grabando este mismo vídeo y te lo voy a enseñar tal cual salió.
Paso uno. ¿Qué descargas? Son cuatro cosas. La primera es Node, lo que hace correr el servidor de Jarvis. Entras a la página oficial de Node y bajas la versión LTS, gratis. La segunda es Chrome, porque el micrófono y la voz de Jarvis usan el reconocimiento de voz del navegador, también gratis. La tercera es Claude Code. Según la documentación oficial de Claude Code, en Mac y en Linux es una sola línea que pegas en la terminal y en Windows hay otra para PowerShell. Y la cuarta es la carpeta de Jarvis que te dejo en la descripción. Pesa lo que pesa una foto.
COMENTA
INSTALAR
Y si me ves en Instagram, comenta "instalar" y te la mando por privado, con esta guía paso a paso.
Antes de seguir, comprueba que todo quedó instalado. Abres la terminal y escribes `node --version`. Si te devuelve un número, listo. Lo mismo con `npm` y con `claude`. Y aquí va algo que casi nadie te dice.
ANTES DE JARVIS
ABRE CLAUDE
E INICIA SESIÓN
La primera vez tienes que abrir Claude Code a mano, escribiendo `claude` para iniciar sesión con tu cuenta. Jarvis usa esa misma sesión por debajo. Si no inicias sesión antes, Jarvis no tiene con qué pensar.
Ahora, la pregunta que más me hicieron en el vídeo anterior: ¿cuánto me cuesta esto al mes si lo uso dos horas al día?
Te voy a dar el número, pero primero tienes que entender que hay dos formas de pagar y son muy distintas.
CÓMO PAGAS
API • POR TOKEN
SUSCRIPCIÓN • PRO / MAX
La primera forma es la suscripción.
FORMA 1 • LA SUSCRIPCIÓN
Pagas el mes, no el turno
CLAUDE PRO
$20 / mes
$17 al mes si pagas el año
CLAUDE MAX
$100 / mes • 5x
$200 / mes en la versión 20x
CLAUDE CODE INCLUIDO • TU JARVIS DESCUENTA DE TU PLAN
Claude Pro vale 20 $ al mes o 17 $ si eliges el plan anual. Claude Max vale 100 $ o 200 $ en su versión más grande. Con cualquiera de las dos, Claude Code viene incluido y tu Jarvis no te cobra por turno, descuenta de los límites de tu plan.
La mayoría cree que suscripción y API son lo mismo. En realidad no se parecen en nada.
FORMA 2 • LA API
Pagas por cada millón de tokens
MODELO
LEE
ESCRIBE
Fable
$10
$50
Opus
$4
$20
Sonnet
$2
$10
5x entre el más caro y el más económico
¿Ves la distancia? Entre el más caro y el más económico hay cinco veces de diferencia.
Y ojo con esto, porque casi nadie lo cuenta. En el plan Pro, Fable no viene incluido. Lo cubres aparte con créditos de uso. En Max sí viene, pero solo hasta la mitad de tu límite semanal. Si estás en Pro, tu cerebro es Opus o Sonnet.
Ahora el recibo. Jarvis anota cada turno en un archivo de registro con lo que valió y lo que tardó. Mira los dos turnos de este vídeo. El primero, una pregunta simple, 37 centavos. El segundo, con un agente de por medio, 61 centavos. Ese es el precio a tarifa de API.
LO QUE COSTÓ CADA TURNO • MEDIDO
$0.37 pregunta simple • 10 s
$0.61 con un agente • 26 s
¿Cuánto es al mes?
20 turnos al día, a tarifa de API
$7 - $12 al día
$220 - $365 al mes
CON SUSCRIPCIÓN, NO PAGAS POR TURNO: SE DESCUENTA DE TU LÍMITE
Entonces, ¿cuánto es al mes? Si haces 20 turnos al día por API, son entre 7 y 12 $ diarios, de 220 a 365 $ al mes. Con suscripción, ese mismo uso no se factura por turno. Cada turno queda anotado y se descuenta de tu límite.
MI CONSEJO
¿Lo vas a usar a diario? Suscripción
¿Solo quieres probarlo? Pro + Sonnet
Mi consejo: si lo vas a usar a diario, suscripción. Si solo quieres probarlo, Pro y un cerebro más económico.
Ya sabes qué bajar y cuánto te va a costar. Ahora sí, lo instalamos tú y yo, juntos, comando por comando.
la carpeta • 12 archivos
Si todavía no bajaste la carpeta, está en la descripción. Descárgala ahora y sigue conmigo. Quédate, porque lo que viene es lo que nadie te enseña en un vídeo de 30 segundos.
Siguiente paso, descomprimes la carpeta. Adentro hay muy poco: un servidor, una página web, un archivo de configuración, el lanzador y una carpeta de trabajo vacía. Entras a la carpeta y escribes `npm install`. Tarda menos de un segundo porque el servidor tiene una sola dependencia, una librería que se llama WS y que conecta la página con el cerebro.
EL SERVIDOR
NODE + 1 DEPENDENCIA
(WS)
Cero vulnerabilidades. Si esto te sale bien, ya hiciste la mitad.
Ahora abre el archivo de configuración, el que se llama `config`, porque ahí está todo lo que importa. El puerto, que es por donde lo abres en el navegador, el cerebro, que es el modelo que decide. La carpeta de trabajo, que es donde Jarvis puede leer y escribir. La lista de herramientas que le permite usar y su personalidad, escrita en español normal. Si quieres que te hable distinto, cambias ese texto y listo. No hay que programar nada.
Paso tres, lo enciendes. Ejecutas el lanzador, el archivo Jarvis que viene en la carpeta y en menos de un segundo te dice que Jarvis está vivo en tu propia computadora, en el puerto 4747.
TU PUERTO
LOCALHOST:4747
El navegador se abre solo. La página vive en tu máquina, no en un servidor ajeno. Y para apagarlo escribes el mismo lanzador con la palabra `stop`.
Y ahora el primer comando. Puedes mantener apretado el micrófono y hablarle o escribirle, que es lo que hago aquí. Le pido que se presente en dos frases. Mira cómo va saliendo la respuesta palabra por palabra y cómo al final te marca lo que costó.
PRIMER TURNO
$0.37 • 10 S
37 centavos, 10 segundos. Y si tienes la voz activada, te lo lee en voz alta. El micrófono funciona en Chrome. Si tú usas otro navegador, escríbele y listo.
Ahora lo interesante. Le pido algo que requiere trabajo, contar archivos en una carpeta. Mira el panel de la derecha. Aparece una tarjeta azul que dice Sonnet. Es un agente que el cerebro acaba de lanzar. Tiene su cronómetro,
EL AGENTE
SONNET • 14 S
14 segundos. Cuando termina, sale la palomita y el cerebro me da el resultado.
QUIÉN HACE QUÉ
1
TÚ: DAS LA ORDEN
2
EL CEREBRO: DECIDE
3
EL AGENTE: EJECUTA
Son tres niveles. Tú das la orden, el cerebro decide y resume y el agente ejecuta. Así tienes un cerebro potente pensando y agentes económicos haciendo el trabajo pesado.
Y ahora la parte que me prometí enseñarte, porque la primera vez que encendí este Jarvis para grabar este vídeo, no funcionó. ¿Sabes qué salió? Nada.
mi jarvis • grabación real
Mira, le escribo y me devuelve una burbuja vacía, 0 $, segundo y medio, sin error, sin aviso. Parece que el sistema está roto.
ERROR 1
JARVIS ESTÁ ROTO
EL CEREBRO NO ESTÁ EN TU PLAN
Pero no estaba roto. Le pregunté directo a Claude Code, a mano, con el mismo modelo y ahí sí me dijo la verdad: te quedaste sin créditos de uso. El cerebro estaba configurado en Fable y en mi plan Fable ya había llegado a su tope de la semana.
EL ARREGLO
BRAINMODEL:
OPUS O
SONNET
El arreglo es una línea. En el archivo de configuración cambias el cerebro a Opus o a Sonnet si estás en Pro. Apagas, enciendes y vuelve a contestar. Si te sale la burbuja vacía, es esto casi siempre.
LOS 4 ERRORES
BURBUJA VACÍA → CAMBIA EL CEREBRO
NUNCA BYPASS PERMISSIONS
NO CAMBIES LA CARPETA
HERRAMIENTA → A LA LISTA
Los otros errores están en las instrucciones y te ahorran una tarde entera.
Número dos.
ERROR 2
NUNCA BYPASS
PERMISSIONS
SE CUELGA SIN TERMINAL
Nunca uses el modo que se salta los permisos. Suena más cómodo, ¿verdad? Pero sin una terminal delante, Claude se queda esperando una confirmación que nadie le va a dar y tu Jarvis se queda colgado. Por eso el servidor usa el modo que no pregunta, más una lista cerrada de herramientas permitidas.
Número tres.
ERROR 3
LA MEMORIA VIVE
EN LA CARPETA
Si tu Jarvis se olvida de lo que le dijiste, es porque la memoria de la conversación depende de la carpeta desde la que arranca. El servidor siempre arranca desde la carpeta de trabajo. No la cambies a mitad de una conversación.
Y número cuatro.
ERROR 4
AGRÉGALA
A LA LISTA
Si te dice que no puede usar una herramienta, no está fallando. Esa herramienta no está en su lista. La agregas en el archivo de configuración, reinicias y listo.
Y con eso ya tienes tu Jarvis corriendo en tu computadora, sabiendo lo que cuesta cada turno y cómo arreglarlo si se rompe.
flota de agentes • real
Pero un Jarvis es una sola pieza. Lo que yo uso todos los días es la fábrica.
mi jarvis • real
El sistema donde mi contenido del día sale hecho con una orden, con mi cara y con mi voz. Y la comunidad donde lo instalamos juntos, paso a paso como hoy. El enlace está en la descripción.
La carpeta de Jarvis y esta guía también están ahí. Y en Instagram, comenta "instalar".
Escríbelo
¿Y tú? ¿Qué es lo primero que le vas a pedir a tu Jarvis?
la carpeta • 12 archivos
Escríbelo abajo. En el próximo vídeo tomo la orden más pedida y la conecto en vivo de principio a fin para que la copies tal cual.
mi jarvis • real
Y ya vas a ver lo que pasa cuando tu Jarvis ya no solo te contesta, sino que trabaja por ti.
MÁQUINA IA
INSTALA
EL TUYO
COMENTA INSTALAR
SIGUIENTE VIDEO
SUSCRÍBETE

## En pantalla

- 61 CENTAVOS
- MEDIDO EN EL REGISTRO DE SESIONES
- NUEVE PASOS EN TEORÍA
- LA INSTALACIÓN EN PANTALLA
- PASO A PASO
- EN PANTALLA
- CÓMO FUNCIONA
- UN CEREBRO DECIDE
- LOS AGENTES EJECUTAN
- TRES COSAS
- QUÉ DESCARGAS
- CUÁNTO CUESTA
- INSTALACIÓN + 4 ERRORES
- LO QUE DESCARGAS
- NODE • GRATIS
- CHROME • GRATIS
- CLAUDE CODE • TU PLAN
- LA CARPETA • DESCRIPCIÓN
- COMENTA
- INSTALAR
- ANTES DE JARVIS
- ABRE CLAUDE
- E INICIA SESIÓN
- claude.com/precios
- CÓMO PAGAS
- API • POR TOKEN
- SUSCRIPCIÓN • PRO / MAX
- FORMA 1 • LA SUSCRIPCIÓN
- Pagas el mes, no el turno
- CLAUDE PRO
- $20 / mes
- $17 al mes si pagas el año
- CLAUDE MAX
- $100 / mes • 5x
- $200 / mes en la versión 20x
- CLAUDE CODE INCLUIDO • TU JARVIS DESCUENTA DE TU PLAN
- FORMA 2 • LA API
- Pagas por cada millón de tokens
- MODELO
- LEE
- ESCRIBE
- Fable
- $10
- $50
- Opus
- $4
- $20
- Sonnet
- $2
- $10
- 5x entre el más caro y el más económico
- LO QUE COSTÓ CADA TURNO • MEDIDO
- $0.37 pregunta simple • 10 s
- $0.61 con un agente • 26 s
- 20 turnos al día, a tarifa de API
- $7 - $12 al día
- $220 - $365 al mes
- CON SUSCRIPCIÓN, NO PAGAS POR TURNO: SE DESCUENTA DE TU LÍMITE
- MI CONSEJO
- ¿Lo vas a usar a diario? Suscripción
- ¿Solo quieres probarlo? Pro + Sonnet
- la carpeta • 12 archivos
- EL SERVIDOR
- NODE + 1 DEPENDENCIA
- (WS)
- config
- TU PUERTO
- LOCALHOST:4747
- PRIMER TURNO
- $0.37 • 10 S
- EL AGENTE
- SONNET • 14 S
- QUIÉN HACE QUÉ
- 1
- TÚ: DAS LA ORDEN
- 2
- EL CEREBRO: DECIDE
- 3
- EL AGENTE: EJECUTA
- mi jarvis • grabación real
- ERROR 1
- JARVIS ESTÁ ROTO
- EL CEREBRO NO ESTÁ EN TU PLAN
- EL ARREGLO
- BRAINMODEL:
- OPUS O
- SONNET
- LOS 4 ERRORES
- BURBUJA VACÍA → CAMBIA EL CEREBRO
- NUNCA BYPASS PERMISSIONS
- NO CAMBIES LA CARPETA
- HERRAMIENTA → A LA LISTA
- ERROR 2
- NUNCA BYPASS
- PERMISSIONS
- SE CUELGA SIN TERMINAL
- ERROR 3
- LA MEMORIA VIVE
- EN LA CARPETA
- ERROR 4
- AGRÉGALA
- A LA LISTA
- flota de agentes • real
- mi jarvis • real
- claude.com/precios
- Escríbelo
- la carpeta • 12 archivos
- mi jarvis • real
- MÁQUINA IA
- INSTALA
- EL TUYO
- COMENTA INSTALAR
- SIGUIENTE VIDEO
- SUSCRÍBETE

## Notas

- Etiquetas: jarvis, claude code, ia, asistente personal, instalación
- Calidad de la transcripción automática: alta
- Procesado por AETERNA en segundo plano con gemini-2.5-flash.
- Rótulos en mayúsculas no encontrados en el texto limpio: PEDISTE.

Posibles errores de transcripción:

- "Claude Code" → posible: "Claude Code". Motivo: Nombre de herramienta específico, transcrito correctamente.
- "Node" → posible: "Node.js". Motivo: Se refiere a Node.js, un entorno de ejecución de JavaScript.
- "npm" → posible: "npm". Motivo: Nombre de gestor de paquetes, transcrito correctamente.
- "WS" → posible: "WS". Motivo: Nombre de librería, transcrito correctamente.
- "Fable" → posible: "Fable". Motivo: Nombre de modelo de IA, transcrito correctamente.
- "Opus" → posible: "Opus". Motivo: Nombre de modelo de IA, transcrito correctamente.
- "Sonnet" → posible: "Sonnet". Motivo: Nombre de modelo de IA, transcrito correctamente.
