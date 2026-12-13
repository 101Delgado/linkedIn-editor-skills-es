<div align="center">

# LinkedIn Editor Skills (ES)

**Suite modular de skills de IA en español para transformar código, clases técnicas y videos de YouTube en publicaciones de alto impacto para LinkedIn.**

[![Idioma](https://img.shields.io/badge/Idioma-Espa%C3%B1ol-0A66C2?style=for-the-badge)](.)
[![Skills Gratis](https://img.shields.io/badge/Gratis_en_GitHub-2_Skills-2EA043?style=for-the-badge)](#-skills-gratuitas-incluidas-en-este-repositorio)
[![Agensi.io](https://img.shields.io/badge/Suite_Pro-Agensi.io-7C3AED?style=for-the-badge)](#-suite-pro-disponible-en-agensiio)
[![Licencia](https://img.shields.io/badge/Licencia-MIT-informational?style=for-the-badge)](LICENSE)

<br />

<img src="assets/carousel.svg" alt="Carrusel de logos de LinkedIn Editor Skills ES" width="100%" />

</div>

---

## El ecosistema completo (7 Skills Modulares)

Cada skill cumple una etapa específica dentro de un flujo editorial pensado para **desarrolladores, docentes técnicos, ingenieros de datos y creadores educativos en español**:

* **[Brand Voice](skills/brand-voice)** *(Gratis en GitHub)* — Define tu tono editorial, vocabulario técnico, postura y estructura narrativa.
* **[Hook Architect](skills/hook-architect)** *(Gratis en GitHub)* — Genera y evalúa ganchos iniciales optimizados antes del corte de *"ver más"*.
* **[YouTube to Post](URL_AGENSI_YOUTUBE_TO_POST)** *($9.99 en Agensi.io)* — Convierte clases, tutoriales y charlas de YouTube en publicaciones técnicas estructuradas.
* **[Code to Post](URL_AGENSI_CODE_TO_POST)** *($9.99 en Agensi.io)* — Transforma fragmentos de código y casos de estudio reales en lecciones aplicables.
* **[Visual Creator](URL_AGENSI_VISUAL_CREATOR)** *($12.99 en Agensi.io)* — Diseña conceptos visuales y tarjetas técnicas coherentes para acompañar cada publicación.
* **[Editor QA](URL_AGENSI_EDITOR_QA)** *($7.99 en Agensi.io)* — Audita rigor técnico, claridad y ritmo de lectura antes de publicar.
* **[Post Formatter](URL_AGENSI_POST_FORMATTER)** *($5.99 en Agensi.io)* — Da formato limpio para LinkedIn (saltos de línea, jerarquía visual y control de longitud) con Python.

---

## Flujo de trabajo

```mermaid
flowchart LR
    A[Código / Repo / YouTube] --> B(code-to-post / youtube-to-post)
    B --> C[brand-voice - Gratis]
    C --> D[hook-architect - Gratis]
    D --> E(editor-qa)
    E --> F(post-formatter)
    F --> G(visual-creator)
    G --> H[Post listo para LinkedIn]
```

---

## Skills gratuitas (incluidas en este repositorio)

Estas dos skills constituyen la base estratégica del sistema y están disponibles de forma abierta para que pruebes el flujo directamente en tu agente de IA:

| Skill | Carpeta | Qué resuelve |
| :--- | :--- | :--- |
| **LinkedIn Brand Voice** | [`skills/brand-voice`](skills/brand-voice) | Define y estandariza tu tono editorial, vocabulario técnico, postura y estructura narrativa para que tus publicaciones no suenen genéricas. |
| **Hook Architect** | [`skills/hook-architect`](skills/hook-architect) | Genera y evalúa ganchos iniciales optimizados para detener el *scroll* antes del corte de *"ver más"* en LinkedIn, sin caer en *clickbait* vacío. |

### Instalación rápida

1. Clona este repositorio:
   ```bash
   git clone [https://github.com/101Delgado/linkedin-editor-skills-es.git](https://github.com/101Delgado/linkedin-editor-skills-es.git)
   ```
2. Copia las carpetas dentro de `skills/` (`brand-voice` y `hook-architect`) en el directorio de skills de tu agente compatible (Google Antigravity, Claude Code u otros entornos que soporten el formato `SKILL.md`).
3. Invoca primero `brand-voice` para calibrar tu perfil editorial y luego `hook-architect` sobre tu borrador.

---

## Suite Pro (disponible en Agensi.io)

Las 5 skills de automatización, extracción técnica, auditoría de calidad y diseño visual están disponibles de forma individual o en pack completo en **Agensi.io**:

| Skill | Descripción | Precio | Enlace |
| :--- | :--- | :---: | :--- |
| **YouTube to LinkedIn Post Generator** | Extrae transcripciones y convierte clases, tutoriales o charlas técnicas de YouTube en publicaciones estructuradas. | $9.99 | [Ver en Agensi.io](URL_AGENSI_YOUTUBE_TO_POST) |
| **LinkedIn Code to Post** | Analiza fragmentos de código, scripts o casos de estudio reales y los traduce en lecciones técnicas claras y aplicables. | $9.99 | [Ver en Agensi.io](URL_AGENSI_CODE_TO_POST) |
| **LinkedIn Visual Creator** | Genera conceptos visuales, tarjetas técnicas y activos gráficos coherentes para acompañar cada publicación. | $12.99 | [Ver en Agensi.io](URL_AGENSI_VISUAL_CREATOR) |
| **LinkedIn Editor QA** | Audita claridad, rigor técnico, ritmo de lectura y fricción antes de publicar, señalando mejoras puntuales. | $7.99 | [Ver en Agensi.io](URL_AGENSI_EDITOR_QA) |
| **LinkedIn Post Formatter** | Aplica formato limpio para LinkedIn (saltos de línea, jerarquía visual, énfasis Unicode y control de longitud) mediante scripts en Python. | $5.99 | [Ver en Agensi.io](URL_AGENSI_POST_FORMATTER) |

> **Pack Completo Pro — $29.00** *(valor individual: $46.95 — ahorras $17.95 / ~38%)*  
> Incluye las 5 skills de producción con sus scripts de soporte en Python y documentación en español.  
> **[Obtener el Pack Completo en Agensi.io](URL_AGENSI_BUNDLE)**

---

## Próximas actualizaciones (Roadmap)

* **`post-exporter`**: Exportación automatizada de cada publicación aprobada en carpeta dedicada (`post.txt`, imagen final y `metadata.json`).
* **`linkedin-scheduler`**: Gestión de cronograma editorial y publicación automatizada vía API oficial de LinkedIn.

---

## Autor y licencia

Desarrollado por **Danny Delgado** ([@101Delgado](https://github.com/101Delgado)).

Las skills incluidas en este repositorio se distribuyen bajo licencia [MIT](LICENSE). Las skills de la Suite Pro se rigen por la licencia comercial de Agensi.io.