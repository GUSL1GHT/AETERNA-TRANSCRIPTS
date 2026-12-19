# Optimiza Windows para Máximo Rendimiento en Juegos con Regedit

19/12/2026 · TikTok · [Ver el vídeo](https://vm.tiktok.com/ZN8439X1y/)

## De qué va

Este vídeo muestra cómo ajustar la clave de registro SystemResponsiveness en Windows 10 y 11 para mejorar el rendimiento en juegos y otras tareas, siguiendo las recomendaciones de Microsoft.

## Ideas

- Ajustar SystemResponsiveness en el registro para optimizar el rendimiento de juegos.
- Evitar poner SystemResponsiveness en 0, ya que puede reducir el rendimiento.
- Establecer el valor de SystemResponsiveness en 10 para obtener el máximo rendimiento.

## Lo que dice el vídeo

Pues hoy os voy a enseñar a configurar correctamente, según las nuevas guías de Microsoft, eh la clave del registro SystemResponsiveness para obtener el máximo rendimiento en juegos y en cualquier tarea en vuestro PC con Windows 10 o Windows 11. Entonces, vamos al lío.
Lo que tenéis que hacer es abrir el editor del registro.
os pedirá que lo abráis como administrador.
Tenéis que entrar en la siguiente ruta, que la dejaré en la descripción del vídeo como siempre,
y una vez en la ruta, os encontraréis el SystemResponsiveness famoso.
Este, normalmente, yo, lo reconozco, recomendaba ponerlo en cero,
pero Microsoft ya ha dicho que eso lo único que hace es deshabilitarlo pero no aplicar la mejora, con lo cual incluso quita rendimiento.
Entonces, el valor por defecto siempre se ha dicho que se puede ser entre múltiplos de 10.
Para ir al lío, lo que tenéis que hacer es desde 10 hasta 20 poner esto en decimal,
esto que estoy señalando aquí, y ponerle 10. De 10 no lo bajéis, no lo bajéis ni a 8, ni a 9, ni a 7 porque lo único que vais a hacer es empeorarlo.
10 es el valor máximo y óptimo para daros el máximo rendimiento.
No tenéis que reiniciar, aunque algunos digan que sí.
Simplemente, con que aceptéis y ya cerréis esto,
vais a notar ya esa fluidez y esa mejora considerablemente, ya no solo abriendo y cerrando ventanas, sino en en los juegos y y en programas.
Así que nada, sígueme para más tutoriales óptimos, reales y que funcionan en mis redes sociales.

## En pantalla

- 1 ABRE EL REGEIDIT BUSCA EN EL MENÚ INICIO regedit Editor del Registro Aplicación EJECUTAR COMO ADMINISTRADOR
- 2 VE A ESTA RUTA EQUIPO\HKEY_LOCAL_MACHINE\SOFTWARE\MICROSOFT\WINDOWS NT\CURRENT VERSION\MULTIMEDIA\SYSTEMPROFILE RUTA - LA TIENES EN LA DESCRIPCIÓN HKEY_LOCAL_MACHINE\SOFTWARE\MICROSOFT\WINDOWS NT\CurrentVersion\Multimedia\SystemProfile
- 3 DOBLE CLIC EN LA CLAVE SystemResponsiveness
- ! ¡OJO CON EL 0! ANTES YO RECOMENDABA... 0 PONERLO EN 0 X
- MICROSOFT LO ACLARA PONERLO EN 0... SOLO LO DESACTIVA NO APLICA LA MEJORA (por debajo de 10, Windows lo deja en 20) ! ¡INCLUSO QUITA RENDIMIENTO!
- VALORES EN MÚLTIPLOS DE 10 10 20 30 40 ... POR DEFECTO
- 4 CAMBIA A DECIMAL Editar valor de DWORD (32 bits) Nombre de valor: SystemResponsiveness Información del valor: 20 Base Hexadecimal Decimal Aceptar Cancelar HEX 14 = DECIMAL 20
- 5 PON EL VALOR EN 10 Editar valor de DWORD (32 bits) 10 Aceptar NO LO BAJES A: 8 9 7 SOLO LO EMPEORAS X X X
- 10 = VALOR ÓPTIMO MÁXIMO Editar valor de DWORD (32 bits) 10 Aceptar
- 6 ACEPTAR Y LISTO NO HACE FALTA REINICIAR GUARDADO EN 10

## Descripción del creador

Publicado por [hardwarejavix028](https://www.tiktok.com/@hardwarejavix028).

> Aumentar rendimiento juegos cualquier PC Laptop con Windows Sígueme para no perderte tutoriales, en este en concreto actualizamos el valor que recomienda Microsoft para el máximo rendimiento en Juegos etc Ruta Regedit: HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Multimedia\SystemProfile #hardwarejavix #optimizacionpc

## Notas

- Etiquetas: windows, rendimiento, juegos, regedit, optimizar pc
- Calidad de la transcripción automática: alta
- Procesado por AETERNA en segundo plano con gemini-2.5-flash.
