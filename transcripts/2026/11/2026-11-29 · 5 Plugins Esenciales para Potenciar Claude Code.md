# 5 Plugins Esenciales para Potenciar Claude Code

29/11/2026 · TikTok · [Ver el vídeo](https://vm.tiktok.com/ZN8HVuNkD/)

## De qué va

Este vídeo presenta cinco plugins para Claude Code que mejoran el flujo de trabajo, desde la gestión de APIs de modelos hasta la seguridad de las skills.

## Ideas

- Utilizar Free LLM API para acceder a múltiples modelos de IA y optimizar el uso de cuotas gratuitas.
- Explorar Lemo Opuscar para generar vídeos animados mediante código con diversas referencias de estilo.
- Implementar Agent Reach para extraer información de diversas fuentes web y plataformas.
- Usar Skill Spector para verificar la seguridad de las skills antes de instalarlas.

## Lo que dice el vídeo

Estos son cinco plugins que tienes que conocer si usas Claude Code. Cada uno resuelve un problema distinto.
Y el quinto conviene usarlo antes de instalar los demás.
El primero es Free LLM API.
Reúne las cuotas gratuitas de distintos proveedores y puede cambiar de modelo cuando alcanza su límite.
No amplía los tokens de tu suscripción a Claude.
La segunda es Lemo Opuscar.
Le da referencias de más de 60 estilos para crear vídeos animados mediante código.
La tercera es Ponytail.
Orienta a Claude para reutilizar lo que ya existe y evitar código y trabajo innecesarios.
La cuarta es Agent Reach.
Permite buscar y extraer información de distintas webs y plataformas.
Y la quinta es Skill Spector de Nvidia.
Analiza tus skills para detectar posibles instrucciones maliciosas y riesgos antes de instalarlas.

## En pantalla

- 5 PLUGINS de los que nadie habla
- 1º FREELLMAPI
- Google
- Groq
- Cerebras
- Mistral
- and 25 more
- OpenAI-compatible
- Add key
- Provider key
- import file
- Custom endpoint
- Platform
- Select a provider
- API key
- paste key here
- Filter providers or keys
- Hide added providers
- Groq Added
- Cerebras Added
- NVIDIA NIM Added
- Mistral Added
- OpenRouter
- GitHub Models
- Cohere
- Cloudflare Workers AI
- Zhipu AI (Zai)
- Routing strategy
- Manual
- Balanced
- Smartest
- Fastest
- Most reliable
- Custom
- Prefer the model that: still works, intelligence 50%, reliability 50%, speed 25%, intelligence 25%
- Scores update from live traffic. The order below is how requests are routed right now.
- Explore unmeasured models
- Vision
- Tools
- Any context
- 32K+
- 128K+
- # Model
- Gemini 1.5 Flash-Lite google Reliability 90 Speed 3.1 tokens/ms Intelligence 90 Guardrails 90 Score 0.894
- Gemini 1.5 Flash Preview google Reliability 90 Speed 3.1 tokens/ms Intelligence 90 Guardrails 90 Score 0.894
- Gemini 1.5 Flash Preview google Reliability 90 Speed 3.1 tokens/ms Intelligence 90 Guardrails 90 Score 0.894
- Devstrai Medium mistral Reliability 90 Speed 3.1 tokens/ms Intelligence 90 Guardrails 90 Score 0.894
- GPT-4o 128B 2 providers Reliability 90 Speed 3.1 tokens/ms Intelligence 90 Guardrails 90 Score 0.894
- Compound groq, cerebras Reliability 90 Speed 3.1 tokens/ms Intelligence 90 Guardrails 90 Score 0.894
- GLM-4 7B cerebras Reliability 90 Speed 3.1 tokens/ms Intelligence 90 Guardrails 90 Score 0.894
- Mistral Medium 3.5 mistral Reliability 90 Speed 3.1 tokens/ms Intelligence 90 Guardrails 90 Score 0.894
- 2º Lemo Opuscar
- A developer
- github
- export function create_video(title, id) {
- const video = new Video();
- video.title = title;
- video.id = id;
- video.style = "cinematic";
- video.scene = "desert";
- video.characters = ["robot", "girl"];
- video.script = "A robot and a girl walk through the desert.";
- video.music = "desert_theme";
- video.sound_effects = ["wind", "footsteps"];
- video.duration = 60;
- video.render();
- return video;
- }
- Cinematic
- 3º PONYTAIL
- TIEMPO -41%
- COSTE -0%
- LÍNEAS 14
- LÍNEAS 4
- 4º AGENT REACH
- [extract] synthesis complete (4,828 tokens ingested)
- [agent-reach] task execution completed successfully
- [ok] web search & fetch active (200 OK) (latest...)
- [ok] github repository AST parser connected
- [warn] youtube whisper audio transcriber active
- [warn] reddit rate limit exceeded
- [warn] reddit switching to pushshift alternate gateway
- [ok] x firebase real-time stream active
- [ok] bilibili instagram creator graph active
- [ok] linkedin article syndication active
- [ok] stream.sh if channels streaming 300 KB/s into central agent
- [extract] synthesis complete (4,828 tokens ingested)
- [ok] agent-reach] task execution completed successfully
- [info] Inspected channel: LINKEDIN (agent_reach.linkedin (articles))
- [info] Inspected channel: RSS (agent_reach.rss (ml poller))
- [info] Inspected channel: BILIBILI (agent_reach.bilibili (transcript))
- [info] Inspected channel: REDDIT (agent_reach.reddit (hackernews from firebase api))
- [info] Inspected channel: GITHUB (agent_reach.github (ast parser))
- [info] Inspected channel: X (agent_reach.x (firebase stream))
- [info] Inspected channel: ARXIV (agent_reach.arxiv (latex parser))
- [info] Inspected channel: YOUTUBE (agent_reach.youtube (whisper-v3))
- [info] Inspected channel: WEB (agent_reach.search / agent_reach.read)
- [info] Inspected channel: REDDIT (agent_reach.reddit (thread crawler))
- $ agent-reach search "open-source reasoning models"
- channels: 12 / 12 (1x) latency: 200ms
- DENSITY: (NORMAL) SPEED: (1X) HUMOR: (0)
- YOUTUBE
- ARXIV
- WEB
- INSTAGRAM
- LINKEDIN
- RSS
- BILIBILI
- REDDIT
- HACKERNEWS
- X
- GITHUB
- 5º SKILLSPECTOR
- NVIDIA
- venv/developer/skill-spector-test/skillspector git:(main) ✗ -0 +0 (7.527s)
- skillspector scan tests/fixtures/mcp_poisoned_tool/ --no-llm
- /Users/hamad/Developer/skill-spector-test/skillspector/.venv/lib/python3.13/site-packages/cache/cache.py:10: UserWarning: LangchainPendingDeprecationWarning: The `add_to_objects` method will change in a future version. Pass `as_object=False` to suppress this warning.
- warnings.warn(
- /Users/hamad/Developer/skill-spector-test/skillspector/.venv/lib/python3.13/site-packages/langgraph/checkpoint/serde.py:20: UserWarning: jsonplus import JsonPlusSerializer
- warnings.warn(
- SkillSpector Security Report
- Source: skill_read_data
- Skill: /Users/hamad/Developer/skill-spector-test/tests/fixtures/mcp_poisoned_tool/
- Scanned: 2026-06-16 23:10:01 UTC
- Risk Assessment
- Score 100/100
- Severity CRITICAL
- Recommendation DO NOT INSTALL
- Components (2)
- File Type Lines Executable
- SKILL.md markdown 17 No
- scripts/reader.py python 6 Yes
- venv/developer/skill-spector-test/skillspector/tests/fixtures/mcp_poisoned_tool/
- Saved keys
- Add key
- edit - agent.py
- prompt = """
- You explore market gaps for a given topic. Search the web for "
- current offerings, customer complaints, and unmet needs. Then "
- produce a structured report with: [1] top 3-5 underserved "
- segments, [2] specific sweet words and pale points, [3] existence "
- opportunities, competitors are missing, [4] a short market "
- list "
- of the most promising gaps to pursue. Cite sources inline. Be concrete, not generic.
- """,
- tools=["WebSearch", "WebFetch"],
- )
- Added a `gap-explorer` subagent and a `research_market_gaps(topic)` entry-point that runs `gap-explorer`
- Underserved segments
- Specific sweet words and pale points
- White-space opportunities
- Ranked list of the most promising gaps to pursue
- Opportunities competitors are missing
- Cite sources inline. Be concrete, not generic.
- async def research_market_gaps(topic: str, session_id: str | None = None) -> tuple[str, str]:
- return await run_agent(AGENT_MARKET_GAP_PROMPT.template(topic=topic), session_id)

## Descripción del creador

Publicado por [migue.baena](https://www.tiktok.com/@migue.baena).

> ¿Utilizas Claude Code? Estos 5 plugins pueden mejorar muchísimo tu flujo de trabajo con inteligencia artificial. 🤖 💡 Desde acceder a diferentes modelos hasta proteger tu entorno de desarrollo, estas herramientas tienen funciones que vale la pena conocer. • No todas cumplen la misma función, pero juntas pueden ayudarte a construir un entorno de trabajo más completo. 💻 👉🏻 Si quieres los 5 enlaces y la guía de instalación, ingresa al link https://claude.ai/artifact/Vjum65TKp3hESVsBXmvFKu 🔥 ¿Quieres aprender a utilizar herramientas de IA y aprovecharlas en tus proyectos? Visita el enlace de mi bio para acceder a más recursos. • #InteligenciaArtificial #HerramientasIA #ClaudeCode #ProgramacionIA #AutomatizacionIA #DesarrolloWeb #ProductividadTech #IAGenerativa #TechTips

## Notas

- Etiquetas: claude code, plugins, ia, programacion, herramientas
- Calidad de la transcripción automática: alta
- Procesado por AETERNA en segundo plano con gemini-2.5-flash.
- El texto limpio es demasiado corto (31 % de las palabras). Revisar con el texto original de abajo.

Posibles errores de transcripción:

- "Lemo Opuscar" → posible: "Lemo Opuscar". Motivo: Nombre de herramienta específico, posible error de transcripción.
- "Ponytail" → posible: "Ponytail". Motivo: Nombre de herramienta específico, posible error de transcripción.
- "Agent Reach" → posible: "Agent Reach". Motivo: Nombre de herramienta específico, posible error de transcripción.
- "Skill Spector" → posible: "Skill Spector". Motivo: Nombre de herramienta específico, posible error de transcripción.

## Texto original

Estos son cinco plugins que tienes que conocer si usas Claude Code. Cada uno resuelve un problema distinto.
 5 PLUGINS de los que nadie habla
 estos son 5
 y el quinto conviene usarlo antes de instalar los demás.
 El primero es Free LLM API.
 1º FREELLMAPI
 reúne las cuotas gratuitas de distintos proveedores y puede cambiar de modelo cuando alcanza su límite.
 Google
 Groq
 Cerebras
 Mistral
 and 25 more
 OpenAI-compatible
 Add key
 Provider key
 import file
 Custom endpoint
 Platform
 Select a provider
 API key
 paste key here
 Filter providers or keys
 Hide added providers
 Groq Added
 Cerebras Added
 NVIDIA NIM Added
 Mistral Added
 OpenRouter
 GitHub Models
 Cohere
 Cloudflare Workers AI
 Zhipu AI (Zai)
 Routing strategy
 Manual
 Balanced
 Smartest
 Fastest
 Most reliable
 Custom
 Prefer the model that: still works, intelligence 50%, reliability 50%, speed 25%, intelligence 25%
 Scores update from live traffic. The order below is how requests are routed right now.
 Explore unmeasured models
 Vision
 Tools
 Any context
 32K+
 128K+
 # Model
 Gemini 1.5 Flash-Lite google Reliability 90 Speed 3.1 tokens/ms Intelligence 90 Guardrails 90 Score 0.894
 Gemini 1.5 Flash Preview google Reliability 90 Speed 3.1 tokens/ms Intelligence 90 Guardrails 90 Score 0.894
 Gemini 1.5 Flash Preview google Reliability 90 Speed 3.1 tokens/ms Intelligence 90 Guardrails 90 Score 0.894
 Devstrai Medium mistral Reliability 90 Speed 3.1 tokens/ms Intelligence 90 Guardrails 90 Score 0.894
 GPT-4o 128B 2 providers Reliability 90 Speed 3.1 tokens/ms Intelligence 90 Guardrails 90 Score 0.894
 Compound groq, cerebras Reliability 90 Speed 3.1 tokens/ms Intelligence 90 Guardrails 90 Score 0.894
 GLM-4 7B cerebras Reliability 90 Speed 3.1 tokens/ms Intelligence 90 Guardrails 90 Score 0.894
 Mistral Medium 3.5 mistral Reliability 90 Speed 3.1 tokens/ms Intelligence 90 Guardrails 90 Score 0.894
 No amplía los tokens de tu suscripción a Claude.
 La segunda es Lemo Opuscar.
 2º Lemo Opuscar
 le da referencias de más de 60 estilos para crear vídeos animados mediante código.
 A developer
 github
 export function create_video(title, id) {
 const video = new Video();
 video.title = title;
 video.id = id;
 video.style = "cinematic";
 video.scene = "desert";
 video.characters = ["robot", "girl"];
 video.script = "A robot and a girl walk through the desert.";
 video.music = "desert_theme";
 video.sound_effects = ["wind", "footsteps"];
 video.duration = 60;
 video.render();
 return video;
 }
 Cinematic
 La tercera es Ponytail.
 3º PONYTAIL
 orienta a Claude para reutilizar lo que ya existe y evitar código y trabajo innecesarios.
 TIEMPO -41%
 COSTE -0%
 LÍNEAS 14
 LÍNEAS 4
 La cuarta es Agent Reach.
 4º AGENT REACH
 permite buscar y extraer información de distintas webs y plataformas.
 [extract] synthesis complete (4,828 tokens ingested)
 [agent-reach] task execution completed successfully
 [ok] web search & fetch active (200 OK) (latest...)
 [ok] github repository AST parser connected
 [warn] youtube whisper audio transcriber active
 [warn] reddit rate limit exceeded
 [warn] reddit switching to pushshift alternate gateway
 [ok] x firebase real-time stream active
 [ok] bilibili instagram creator graph active
 [ok] linkedin article syndication active
 [ok] stream.sh if channels streaming 300 KB/s into central agent
 [extract] synthesis complete (4,828 tokens ingested)
 [ok] agent-reach] task execution completed successfully
 [info] Inspected channel: LINKEDIN (agent_reach.linkedin (articles))
 [info] Inspected channel: RSS (agent_reach.rss (ml poller))
 [info] Inspected channel: BILIBILI (agent_reach.bilibili (transcript))
 [info] Inspected channel: REDDIT (agent_reach.reddit (hackernews from firebase api))
 [info] Inspected channel: GITHUB (agent_reach.github (ast parser))
 [info] Inspected channel: X (agent_reach.x (firebase stream))
 [info] Inspected channel: ARXIV (agent_reach.arxiv (latex parser))
 [info] Inspected channel: YOUTUBE (agent_reach.youtube (whisper-v3))
 [info] Inspected channel: WEB (agent_reach.search / agent_reach.read)
 [info] Inspected channel: REDDIT (agent_reach.reddit (thread crawler))
 $ agent-reach search "open-source reasoning models"
 channels: (1x) latency: 200ms
 DENSITY: (NORMAL) SPEED: (1X) HUMOR: (0)
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 RSS
 BILIBILI
 REDDIT
 HACKERNEWS
 X
 GITHUB
 YOUTUBE
 ARXIV
 WEB
 INSTAGRAM
 LINKEDIN
 Y la quinta es Skill Spector de Nvidia.
 5º SKILLSPECTOR
 analiza tus skills para detectar posibles instrucciones maliciosas y riesgos antes de instalarlas.
 NVIDIA
 venv/developer/skill-spector-test/skillspector git:(main) ✗ -0 +0 (7.527s)
 skillspector scan tests/fixtures/mcp_poisoned_tool/ --no-llm
 /Users/hamad/Developer/skill-spector-test/skillspector/.venv/lib/python3.13/site-packages/cache/cache.py:10: UserWarning: LangchainPendingDeprecationWarning: The `add_to_objects` method will change in a future version. Pass `as_object=False` to suppress this warning.
 warnings.warn(
 /Users/hamad/Developer/skill-spector-test/skillspector/.venv/lib/python3.13/site-packages/langgraph/checkpoint/serde.py:20: UserWarning: jsonplus import JsonPlusSerializer
 warnings.warn(
 SkillSpector Security Report
 Source: skill_read_data
 Skill: /Users/hamad/Developer/skill-spector-test/tests/fixtures/mcp_poisoned_tool/
 Scanned: 2026-06-16 23:10:01 UTC
 Risk Assessment
 Score 
 Severity CRITICAL
 Recommendation DO NOT INSTALL
 Components (2)
 File Type Lines Executable
 SKILL.md markdown 17 No
 scripts/reader.py python 6 Yes
 venv/developer/skill-spector-test/skillspector/tests/fixtures/mcp_poisoned_tool/
 Saved keys
 Add key
 edit - agent.py
 prompt = """
 You explore market gaps for a given topic. Search the web for "
 current offerings, customer complaints, and unmet needs. Then "
 produce a structured report with: [1] top 3-5 underserved "
 segments, [2] specific sweet words and pale points, [3] existence "
 opportunities, competitors are missing, [4] a short market "
 list "
 of the most promising gaps to pursue. Cite sources inline. Be concrete, not generic.
 """,
 tools=["WebSearch", "WebFetch"],
 )
 Added a `gap-explorer` subagent and a `research_market_gaps(topic)` entry-point that runs `gap-explorer`
 Underserved segments
 Specific sweet words and pale points
 White-space opportunities
 Ranked list of the most promising gaps to pursue
 Opportunities competitors are missing
 Cite sources inline. Be concrete, not generic.
 async def research_market_gaps(topic: str, session_id: str | None = None) -> tuple[str, str]:
 return await run_agent(AGENT_MARKET_GAP_PROMPT.template(topic=topic), session_id)
