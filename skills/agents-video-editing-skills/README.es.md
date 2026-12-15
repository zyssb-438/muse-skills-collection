# Agent Video Editing Skills: skills de edición de video con IA y Remotion para Claude, Codex, Kiro y más

[English](README.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | **Español**

[![validate](https://github.com/iamaanahmad/agents-video-editing-skills/actions/workflows/validate.yml/badge.svg)](https://github.com/iamaanahmad/agents-video-editing-skills/actions/workflows/validate.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**agents-video-editing-skills** es una colección de código abierto de skills de edición de video para agentes de programación con IA. Funciona como skill de edición de video para Claude Code y como skill de edición de video con IA para OpenAI Codex, Kiro, GitHub Copilot, Antigravity, Windsurf, Cursor, Gemini CLI, Cline, OpenCode y Zed.

Cada skill es una carpeta `SKILL.md` de estándar abierto. Un solo instalador las coloca donde cada agente las busca. Tu agente recibe así guías prácticas de FFmpeg, Remotion, moviepy, subtítulos, locución, mezcla de audio, grabaciones de pantalla, videos verticales cortos, exportación por plataforma y control de calidad.

**Ir a:** [Inicio rápido](#inicio-rápido) · [Skills](#skills) · [Dónde lee cada agente](#dónde-lee-cada-agente) · [Preguntas frecuentes](#preguntas-frecuentes)

## Qué puedes pedirle a tu agente

- "Corta los primeros 10 segundos, añade subtítulos y exporta para LinkedIn."
- "Convierte esta grabación 16:9 en un Short 9:16 con subtítulos incrustados palabra por palabra."
- "Crea un explicativo de 30 segundos en Remotion a partir de este guion, sincronizado con la locución."
- "Mezcla música por debajo de la narración y normaliza el volumen a -14 LUFS."
- "Graba una demo guionizada de mi aplicación web y elimina los tiempos muertos."
- "Revisa este render antes de enviarlo: resolución, audio, fotogramas negros."

## Inicio rápido

### Con npx (sin clonar, sin Python)

Requiere Node.js 18.3 o superior.

```bash
# Instalar en el proyecto actual, para los agentes que uses
npx agents-video-editing-skills --agent claude,kiro,codex --rules

# Vista previa primero
npx agents-video-editing-skills --agent all --rules --dry-run

# Instalar para todos los proyectos de tu equipo
npx agents-video-editing-skills --agent claude,kiro --scope user

# Listar skills y destinos de agentes
npx agents-video-editing-skills list
```

### Desde un clon (Python 3.9+, solo biblioteca estándar)

Ambos instaladores leen el mismo `agents.json` y escriben archivos idénticos. Las skills usan FFmpeg, y algunas usan Node.js o paquetes de Python. Cada skill indica cuáles.

```bash
git clone https://github.com/iamaanahmad/agents-video-editing-skills
cd agents-video-editing-skills

# Ver qué se escribirá, sin escribir nada
python scripts/install.py --agent claude,kiro,codex --project /path/to/your/project --dry-run

# Instalar en un proyecto (skills + archivos de instrucciones)
python scripts/install.py --agent claude,kiro,codex,copilot --rules --project /path/to/your/project

# Instalar para todos los proyectos de tu equipo
python scripts/install.py --agent claude,kiro --scope user

# Todo, sincronizado con este repositorio mediante enlaces simbólicos
python scripts/install.py --agent all --rules --symlink --project /path/to/your/project
```

Después reinicia el agente o recarga la ventana y pide una tarea de video, por ejemplo: "Corta los primeros 10 segundos de `demo.mp4`, añade subtítulos y exporta para LinkedIn."

Windows PowerShell funciona igual; usa `python` y rutas con barras normales o entre comillas, por ejemplo `--project "C:\work\my-app"`.

Para verificar la instalación, revisa la carpeta de destino (por ejemplo, debe existir `.claude/skills/ffmpeg-essentials/SKILL.md`), reinicia el agente y pide una tarea de video.

## Skills

| Skill | Qué cubre |
|---|---|
| `video-editing-router` | Empieza aquí. Elige la ruta y las skills complementarias |
| `video-planning` | Brief, guion, lista de escenas, cálculo de fotogramas |
| `ffmpeg-essentials` | Recortar, unir, redimensionar, comprimir, velocidad, fundidos, GIF, solución de problemas |
| `platform-export` | YouTube, X, LinkedIn, Instagram, TikTok, web. Incluye `export_platforms.py` |
| `remotion-programmatic-video` | Videos como código React, escenas sincronizadas con la narración |
| `moviepy-python-video` | Composición en Python (moviepy 2.x), superposición de texto |
| `captions-subtitles` | Whisper, SRT/ASS, subtítulos incrustados y con resaltado por palabra |
| `voiceover-tts` | Motores TTS, audio por escena, ritmo, limpieza |
| `audio-mixing` | Ducking, volumen (LUFS), reducción de ruido, música |
| `screen-recording-demos` | Grabaciones guionizadas con Playwright, pulido, sincronización |
| `vertical-shorts` | Reencuadre 9:16, zonas seguras, ganchos |
| `motion-design-craft` | Tiempos, easing, resortes, jerarquía, reglas contra el "aspecto IA" |
| `thumbnails` | Elección de fotogramas, hojas de contacto, texto sobre imagen |
| `video-qa` | Sondeo, detectores, criterios de aprobación. Incluye `probe.py` |

## Dónde lee cada agente

| Agente | Skills (proyecto) | Archivo de instrucciones escrito por `--rules` |
|---|---|---|
| Claude Code | `.claude/skills/` | `CLAUDE.md` |
| OpenAI Codex | `.agents/skills/` | `AGENTS.md` |
| Kiro | `.kiro/skills/` | `.kiro/steering/video-editing-skills.md` |
| GitHub Copilot | `.github/skills/` | `.github/copilot-instructions.md` |
| Antigravity | `.agents/skills/` | `AGENTS.md`, `GEMINI.md` |
| Windsurf | `.windsurf/skills/` | `.windsurf/rules/video-editing-skills.md` |
| Cursor | `.cursor/skills/` | `AGENTS.md` |
| Gemini CLI | `.gemini/skills/` | `GEMINI.md` |
| Cline | `.cline/skills/` | `AGENTS.md` |
| OpenCode | `.opencode/skills/` | `AGENTS.md` |
| Zed | `.agents/skills/` | `AGENTS.md` (Zed no tiene carpetas de skills; las reglas apuntan a ellas) |

Las herramientas cambian sus rutas. `python scripts/install.py --list` muestra las que usará el instalador. Consulta [docs/compatibility.md](docs/compatibility.md) para más detalles.

## Requisitos

| Herramienta | Necesaria para |
|---|---|
| Python 3.9+ | instalador, validador, scripts auxiliares (solo biblioteca estándar) |
| FFmpeg y ffprobe | la mayoría de las skills |
| Node.js (LTS actual) | Remotion |
| `moviepy>=2`, `pillow` | skill de moviepy |
| `openai-whisper` o `faster-whisper` | transcripción en la skill de subtítulos |
| `playwright` | grabaciones de pantalla guionizadas |

Las skills comprueban lo que necesitan y lo avisan antes de ejecutar.

## Preguntas frecuentes

### ¿Qué es una skill de edición de video para agentes?

Una skill es una carpeta con un archivo `SKILL.md`: un nombre, una descripción de cuándo usarla y una guía paso a paso. El agente solo lee el nombre y la descripción al iniciar, carga las instrucciones completas cuando tu petición coincide y abre los scripts incluidos solo cuando hace falta. Una skill de edición de video le da al agente comandos de FFmpeg probados, ajustes de render y comprobaciones, en lugar de dejar que adivine.

### ¿Edita el video por sí misma?

No. Da instrucciones a tu agente, que ejecuta FFmpeg, Remotion, moviepy o Playwright en tu equipo. Este proyecto no sube nada.

### ¿Hay servicios de pago?

No. Las skills de locución y música listan opciones en la nube (como ElevenLabs) y locales (Kokoro, Piper). Los servicios en la nube son opcionales y requieren tus propias claves de API.

### ¿Cómo añado otro agente u otra skill?

Consulta [docs/compatibility.md](docs/compatibility.md) y [CONTRIBUTING.md](CONTRIBUTING.md).

> Los archivos de las skills (`SKILL.md`) permanecen en inglés para que los agentes las encuentren por su descripción y los comandos sigan siendo idénticos. Si hay diferencias, prevalece el [README.md](README.md) en inglés.

## Star History

<a href="https://www.star-history.com/?repos=iamaanahmad%2Fagents-video-editing-skills&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=iamaanahmad/agents-video-editing-skills&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=iamaanahmad/agents-video-editing-skills&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=iamaanahmad/agents-video-editing-skills&type=date&legend=top-left" />
 </picture>
</a>

## Contribuir

Consulta [CONTRIBUTING.md](CONTRIBUTING.md). Ejecuta `python scripts/validate.py` antes de abrir un pull request. Las estrellas y los issues ayudan a que otros encuentren el proyecto.

## Licencia y créditos

MIT.