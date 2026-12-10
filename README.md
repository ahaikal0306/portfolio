# Ahmad Haikal — Portfolio

A multi-page portfolio site covering four production platforms built at 5StepAds:

| Project | What it is | Live |
|---|---|---|
| **5StepAds Learning Platform** (`ad-lms`) | End-to-end course commerce & learning ecosystem | [5stepads.com](https://5stepads.com) |
| **Lentur** (`ad-lentur`) | Multi-tenant online-course marketplace | [app.lentur.my](https://app.lentur.my) |
| **ad-monitor** | One dashboard + an AI-callable MCP tool for ad performance | [ads.5stepads.com](https://ads.5stepads.com) |
| **ad-chat** | Shared WhatsApp team inbox on Meta's official Cloud API | [chat.5stepads.com](https://chat.5stepads.com) |

## Structure

```
index.html          Landing page with the four project cards
ad-lms.html         Project detail pages
ad-lentur.html
ad-monitor.html
ad-chat.html
styles.css          Shared design system (per-project accent theming)
assets/img/         Screenshots
assets/pdf/         Downloadable one-page portfolio PDF per project
```

Plain static HTML/CSS — no build step. Open `index.html` directly, serve the folder with any static host, or deploy to GitHub Pages.

## Running locally

```bash
# any static server works, e.g.
python -m http.server 8000
# then open http://localhost:8000
```

---

Ahmad Haikal · 5StepAds · Kuala Lumpur
