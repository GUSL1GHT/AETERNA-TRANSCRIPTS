# 9 errores comunes al usar Claude que aumentan el coste y bajan el rendimiento

14/12/2026 · TikTok · [Ver el vídeo](https://vm.tiktok.com/ZN8X9m98T/)

## De qué va

Anthropic ha identificado 9 errores comunes en el uso de Claude que incrementan los costes y reducen la eficiencia, como la revisión excesiva de pasos o el uso de mayúsculas imperativas. Se presenta una herramienta de auditoría para identificar y corregir estos problemas.

## Ideas

- Evitar la revisión de cada paso individual en los agentes de Claude.
- Reducir el uso de palabras imperativas como 'IMPORTANT' o 'MUST' en los prompts.
- Utilizar la herramienta `/doctor prompt-audit` para optimizar las instrucciones de Claude Code.
- Definir claramente el objetivo, propósito y criterios de finalización de las tareas para Claude.

## Lo que dice el vídeo

Los de Claude acaban de reconocer que lo estás usando mal.
9 ERRORES
Han publicado nueve errores que hacen que Claude te cueste más y rinda menos.
Lo dice Anthropic en su blog oficial.
El primero, un agente revisor en cada paso.
En su prueba, el coste subió un 89 % y no acertaba más.
Revisar el resultado final, sí, cada paso, no.
El segundo, gritarle en mayúsculas.
Solo le hace trabajar de más. Para eso está el nivel de esfuerzo.
El tercero, decirle paso a paso cómo hacerlo.
Claude Code ha borrado más del 80 % de su propio prompt y en sus pruebas de código no ha perdido nada.
Y los otros seis:
Revisarlo todo dos veces.
Plantillas para que piense.
Herramientas demasiado estrechas.
Subagentes obligatorios.
Pocos tokens y no decirle cuánto tiempo lleva.
Y lo mejor, han sacado una auditoría.
En Claude Code escribes `/doctor prompt-audit`. Te marca las instrucciones que se han quedado viejas y te propone cómo arreglarlas.
Y para tu propio agente, `/claude-api harness-audit`.
Y un truco: en vez de "importante, revisa siempre todo", dile qué quieres, para qué y cuándo está terminado.
Tendrás el recurso en la descripción.

## En pantalla

- 9 ERRORES
- Playbooks / Unhobbling agent harnesses / Common anti-patterns to avoid. / AUTHOR: Lance Martin / PUBLISHED: Dec 08, 2026 / READING TIME: 8 min
- COSTE POR TICKET EN SU PRUEBA / SIN REVISOR: 1,81 c / REVISOR EN CADA PASO: 3,01 c / +89 % / 3,42 c / ACIERTOS: SIN MEJORA
- IMPORTANT / MUST / CRITICAL / • Control how hard Claude works with effort. / • Avoid boosters (IMPORTANT, MUST, CRITICAL) and scripted reasoning. / SOLO TRABAJA DE MÁS
- CLADE CODE - SU PROPIO PROMPT / system_prompt.md / -80 % / For models like Claude Opus 5 and Claude Fable 5, Claude Code removed over 80% of its system prompt, including many fixed rules, with no measurable loss on coding evaluations.
- LO MEJOR / UNA AUDITORÍA
- /doctor prompt-audit
- REVISA TU CLAUDE.md Y TUS SKILLS
- /claude-api harness-audit
- REVISA SU CÓDIGO
- ANTES / 🛑 IMPORTANTE: revisa SIEMPRE cada paso dos veces. CRÍTICO: NUNCA te saltes la revisión. DEBES ser extra cuidadoso. / ❌ ASÍ NO / DESPUÉS / 🟢 Objetivo: el resumen semanal de ventas para el equipo. / Para qué: lo leen en el móvil antes de la reunión del lunes. / Terminado cuando: cabe en una pantalla y cada cifra tiene su fuente. / ✅ ASÍ SÍ
- RECURSO EN LA DESCRIPCIÓN

## Descripción del creador

Publicado por [xabatzz](https://www.tiktok.com/@xabatzz).

> 🤯 9 errores al usar Claude. El primero disparó el coste un 89 % en una prueba de Anthropic. Pusieron a otro agente a revisar cada paso de Claude al resolver consultas de soporte. Cada consulta pasó de 1,81 a 3,42 céntimos de dólar. ¿Y los aciertos? Los mismos. Si usas Claude Code, escribes prompts largos o montas agentes con la API, abre tus instrucciones y busca estos 9 errores 👇 1) Poner un revisor en cada paso. 2) Llenar el prompt de IMPORTANT, MUST y CRITICAL. 3) Dictarle cómo hacer cada paso. 4) Pedirle que lo revise todo dos veces. 5) Obligarle a pensar en voz alta. 6) Darle herramientas que solo sirven para una tarea. 7) Forzarle a delegar en subagentes. 8) Darle muy pocos tokens para terminar. 9) Ocultarle cuánto tiempo lleva trabajando. Cómo revisar tu proyecto en Claude Code 🔹 Actualiza desde la terminal con claude update 🔹 Abre la carpeta del proyecto y ejecuta claude 🔹 Escribe /doctor prompt-audit en la sesión 🔹 Revisa las sugerencias para tu CLAUDE.md y tus skills 🔹 Prueba la misma tarea antes y después y compara el coste y los aciertos Prueba este ejemplo en tu próximo informe 👇 «Resume las ventas de la semana para la reunión del lunes. El equipo lo leerá en el móvil. Tiene que caber en una pantalla e incluir la fuente de cada cifra». Lo que más me preguntáis ❓ ¿Por dónde empiezo? Busca reglas repetidas o que se contradicen. ❓ ¿Y si uso la API? Prueba /claude-api prompt-audit para las instrucciones y /claude-api harness-audit para el código del agente. ❓ ¿Ahorraré un 89 %? No hay una cifra fija. El 89 % fue el sobrecoste en esa prueba. Artículo de Anthropic en claude.dev/blog/unhobbling-agent-harnesses/ 📌 Más recursos de Claude: beacons.ai/xabatz (enlace en mi bio) 💾 Guárdalo para revisar tu CLAUDE.md 📩 Envíaselo a quien le escribe a Claude en mayúsculas. #Claude #ClaudeCode #Anthropic #AgentesIA errores al usar claude, claude code en español, cómo mejorar prompts, ahorrar tokens, claude md, prompt audit, agentes de ia, tutorial paso a paso, subagentes, api de anthropic, nivel de esfuerzo, auditoría de prompts, automatización con ia, harness audit

## Notas

- Etiquetas: claude, claude code, anthropic, agentes ia, prompt engineering, ahorro de costes
- Calidad de la transcripción automática: alta
- Procesado por AETERNA en segundo plano con gemini-2.5-flash.

Posibles errores de transcripción:

- "CLADE CODE" → posible: "Claude Code". Motivo: Error de transcripción común, el nombre de la herramienta es Claude Code.
- "system_prompt.md" → posible: "system_prompt.md". Motivo: Aunque es un nombre de archivo común, en el contexto de Claude Code, podría referirse a un archivo específico de configuración o prompt del sistema.
