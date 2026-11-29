# Claude convierte tutoriales de YouTube en skills para Claude Code

29/11/2026 · TikTok · [Ver el vídeo](https://vm.tiktok.com/ZN8HVaeug/)

## De qué va

Skill Seekers es una herramienta gratuita y de código abierto que permite a Claude Code procesar tutoriales de YouTube, extrayendo el código y las instrucciones para crear skills.

## Ideas

- Automatizar la creación de skills a partir de tutoriales de YouTube.
- Utilizar el modo visual de Skill Seekers para capturar información de pantalla.
- Integrar Skill Seekers con Claude Code para generar asistentes personalizados.
- Procesar listas de reproducción completas para crear skills más complejas.

## Lo que dice el vídeo

Deja de ver tutoriales de YouTube. Que los vea Claude por ti. Y luego que lo haga él. Se hace con Skill Seekers. Skill Seekers, una herramienta gratis y de código abierto. Le pasas el enlace de un tutorial. Saca todo lo que se dice y con el modo visual va mirando el vídeo casi cada segundo y lee el código que aparece en pantalla. Con todo eso escribe una skill, unas instrucciones que Claude Code carga solo cuando le pides esa tarea. Normalmente te tragas el tutorial de una hora, parándolo para copiar cada comando y a la semana ya no te acuerdas de nada. Y si le pegas la transcripción, Claude se pierde justo lo que solo se enseña en pantalla. Pero el modo visual no viene de serie. Hay que instalarle bastantes más cosas. Y para ordenar lo que saca usa tu propio Claude Code, así que no pagas API. Pero lo que gasta sale de tu plan. Lo bueno es lo que queda. La próxima vez que se lo pidas, Claude lo hace siguiendo los pasos del vídeo sin que le expliques nada. Y si le pasas una lista de reproducción entera, te junta todos los vídeos en una sola skill. Yo entreno así a mi Claude, ya que hay mucho valor en YouTube que Claude no puede ver.

## En pantalla

- DEJA DE VER TUTORIALES
- de YOUTUBE
- QUE LOS VEA CLAUDE
- SKILL SEEKERS
- yusufkaraaslan / Skill_Seekers
- Public
- MIT
- 15.4k
- Python
- GRATIS
- CÓDIGO ABIERTO
- `~/proyectos`
- `skill-seekers create --video-url https://youtu.be/4fK9x2`
- API REST con Python desde cero
- CodeLab
- 1:02:14
- MODO VISUAL
- main.py
- 1 from fastapi import FastAPI
- 2
- 3 app = FastAPI()
- 4
- 5 @app.get("/users")
- 6 def listar():
- 7 return [{"id": 1}]
- 8
- TRANSCRIPCIÓN
- MODO VISUAL
- 1 FOTOGRAMA / 0.7 s
- OCR
- @app.get("/users")
- def listar():
- UNA SKILL
- SKILL.md
- .claude > skills > api-python > SKILL.md
- ---
- name: api-python
- description: Crear APIs REST con FastAPI
- ---
- 1. Instalar fastapi y uvicorn
- 2. Crear app = FastAPI()
- 3. Añadir la ruta /users
- Claude Code
- `~/api-usuarios`
- > hazme una API de usuarios
- NORMALMENTE
- 1 H DE TUTORIAL
- `pip install fastapi uvicorn`
- `uvicorn main:app --reload`
- `curl localhost:8000/users`
- API REST con Python desde cero
- CodeLab
- 1:02:14
- notas.txt
- pip install fastapi uvicorn
- +7 DÍAS
- 1 2 3 4 5 6 7
- ¿?
- SOLO TRANSCRIPCIÓN
- claude
- > [Texto pegado • transcripcion.txt]
- _ahora creamos la ruta de usuarios
- _y así queda el endpoint, probémoslo
- _con curl vemos que responde
- fotograma • 00:12
- @app.get("/users")
- def listar():
- PANTALLA: PERDIDA
- Pero el modo
- VISUAL
- INSTALACIÓN
- MODO VISUAL = EXTRAS
- `~/api-usuarios`
- `pip install "skill-seekers[video-full]"`
- opencv-python
- faster-whisper
- torch
- pytesseract
- yt-dlp
- `skill-seekers create --setup`
- GPU detectada
- + Tesseract (OCR)
- TU PROPIO CLAUDE CODE
- `~/api-usuarios`
- `skill-seekers create --enhance-level 2`
- Claude Code • LOCAL
- Ordenando apuntes
- transcripción
- OCR -> SKILL.md
- API: 0 €
- Uso de la sesión
- 34% antes
- +22% de tu plan
- Lo bueno
- LA PRÓXIMA VEZ
- claude
- > haz la API de usuarios
- Skill(api-python)
- Cargada
- 1 • instalar fastapi
- 2 • crear app
- 3 • ruta /users
- 4 • probar con curl
- PASOS DEL VÍDEO
- 1:02:14
- 0 EXPLICACIONES
- LISTA DE REPRODUCCIÓN
- `skill-seekers create --playlist <lista>`
- Curso API REST con Python
- CodeLab - 6 vídeos
- 1 Instalación y entorno
- 8:41
- CodeLab
- 2 Primera ruta con FastAPI
- 11:07
- CodeLab
- 3 Modelos con Pydantic
- 9:32
- CodeLab
- 4 Base de datos con SQLite
- 14:20
- CodeLab
- 5 Autenticación con JWT
- 10:05
- CodeLab
- 6 Pruebas y despliegue
- 8:29
- CodeLab
- SKILL.md
- 6 VÍDEOS -> 1 SKILL
- ---
- name: api-python-curso
- description: Curso API REST con Python
- ---
- 1. Instalación y entorno
- 2. Primera ruta con FastAPI
- 3. Modelos con Pydantic
- 4. Base de datos con SQLite
- 5. Autenticación con JWT
- Yo
- ENTRENO
- VALOR
- CLAUDE

## Descripción del creador

Publicado por [unfound404.dev](https://www.tiktok.com/@unfound404.dev).

> Skill Seekers: Claude ve un tutorial de YouTube, lee la pantalla y lo convierte en una skill. Gratis. #claudecode #claude #ia #youtube #inteligenciaartificial

## Notas

- Etiquetas: claude code, skill seekers, ia, youtube, programacion, automatizacion
- Calidad de la transcripción automática: alta
- Procesado por AETERNA en segundo plano con gemini-2.5-flash.
