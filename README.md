# ⚡ NAUTILUS LAB · PROMPT FORGE v2.0

> Generador inteligente de prompts para IA — música, video, imagen y arte editorial.

![Nautilus Lab](https://img.shields.io/badge/NAUTILUS_LAB-PROMPT_FORGE-00f5ff?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0iIzAwZjVmZiIgZD0iTTEyIDJDNi40OCAyIDIgNi40OCAyIDEyczQuNDggMTAgMTAgMTAgMTAtNC40OCAxMC0xMFMxNy41MiAyIDEyIDJ6bTAgMThjLTQuNDIgMC04LTMuNTgtOC04czMuNTgtOCA4LTggOCAzLjU4IDggOC0zLjU4IDgtOCA4eiIvPjwvc3ZnPg==)
![Claude AI](https://img.shields.io/badge/Powered_by-Claude_AI-ff00cc?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-39ff14?style=for-the-badge)

---

## 🎯 ¿Qué es?

**Prompt Forge** es una herramienta web que usa Claude AI para generar **3 propuestas de prompt profesional** (con su negative prompt) para generación de contenido con IA. Cada propuesta incluye recomendaciones de qué herramienta de IA usar y por qué.

---

## ✨ Features

- **4 categorías** — Música, Video, Imagen, Libros / Arte editorial
- **+50 géneros y estilos** seleccionables — cyberpunk, anime, ranchero, dubstep, retro 90s, neon, manga y más
- **3 propuestas por generación** — cada una con enfoque diferente (técnico, artístico, experimental)
- **Negative prompt incluido** — específico para cada propuesta
- **Sugerencias de IA** — DALL-E 3, Midjourney, InvokeAI, Pollinations, Stable Diffusion, Suno, Udio, Runway, Pika
- **Copiar con un click** — prompt y negativo por separado
- **Powered by Claude Sonnet** — prompts reales generados por IA, no templates
- **Aesthetic Nautilus Lab** — diseño cyberpunk neon con Orbitron + scanlines

---

## 🎵 Géneros disponibles

| Categoría | Estilos |
|-----------|---------|
| 🎵 Música | Dance, Electronic, Dubstep, Minimal Techno, House, Ranchero, Pop, Rock, Jazz, Reggaeton, Tradicional Mexicano, Cumbia, Synthwave, Lo-Fi, Metal, Banda... |
| 🎬 Video | Anime, Manga, Espacio, Naturaleza, Cyberpunk 2077, Neon V, Retro 90s VHS, Blanco y Negro, Fantasy épico, Horror, Ciudad futurista... |
| 🖼️ Imagen | Cyberpunk, Neon Noir, Voxel, Pixel Art, Acuarela, Pencil Sketch, 3D Render, Glitch Art, Retro 90s rayas, Pop Art... |
| 📚 Libros | Ciencia Ficción, Cyberpunk, Fantasy, Terror, Noir, Manga portada, Arte conceptual editorial, Novela gráfica... |

---

## 🤖 IAs recomendadas

| Badge | IA | Uso ideal |
|-------|----|-----------|
| 🟢 DALL-E 3 | OpenAI | Composición precisa, texto integrado |
| 🔴 Midjourney | Midjourney | Arte artístico, portadas, calidad premium |
| 🟡 Pollinations | Pollinations.ai | Prototipado rápido y gratuito |
| 🟣 InvokeAI LOCAL | kawai server | Control total, sin límites, sin censura |
| 🔵 Stable Diffusion | Stability AI | LoRAs especializados, máximo control |
| 🩷 Suno AI | Suno | Generación de música completa |
| 💜 Udio | Udio | Música, fuerte en géneros latinos |
| 🟩 Runway Gen-3 | Runway | Video cinematográfico text-to-video |
| 🟠 Pika Labs | Pika | Video anime y estilos estilizados |

---

## 🚀 Uso

### Online
👉 **[ferplex.github.io/nautilus_prompt_gen.html](https://ferplex.github.io/nautilus_prompt_gen.html)**

### Local
```bash
git clone https://github.com/ferplex/ferplex.github.io
# Abre nautilus_prompt_gen.html en tu navegador
```

> ⚠️ Requiere conexión a internet para llamar la Claude API.

---

## 🛠️ Stack

- **Frontend** — HTML5 / CSS3 / Vanilla JS
- **IA** — Claude Sonnet 4.6 via Anthropic API
- **Fonts** — Orbitron, Share Tech Mono, Inter
- **Host** — GitHub Pages

---

## 📁 Estructura

```
nautilus_prompt_gen.html   ← app completa en un solo archivo
README.md                  ← este archivo
```

---

## 🔧 Personalización

Para cambiar los géneros disponibles edita el objeto `GENRES` en el JS:

```javascript
const GENRES = {
  music: ['Dance','Electronic','Dubstep',...],
  video: ['Anime','Manga','Cyberpunk 2077',...],
  image: ['Cyberpunk','Neon Noir',...],
  book:  ['Ciencia Ficción','Fantasy',...]
};
```

---

## 👤 Autor

**Luis Fernando Santiesteban González**  
Nautilus Lab — Guadalajara, Jalisco, México  
📧 lsanti64@gmail.com  
🐙 [@ferplex](https://github.com/ferplex)  
🌐 [nautiluslaarhc.blogspot.com](https://nautiluslaarhc.blogspot.com)

---

## 📄 Licencia

MIT — úsalo, modifícalo, compártelo.

---

*NAUTILUS LAB · 2026 · Prompt Forge v2.0*
