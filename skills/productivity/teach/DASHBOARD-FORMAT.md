# Dashboard Format

`index.html` lives at the workspace root. It is the **mobile-first dashboard**: the single entry point to the whole course. Learners often review on a phone, so this is the first thing they open — it ties together every lesson, reference document, the mission, and the key resources.

## When to create and update it

- Create it once the first lesson exists.
- Update it every time you add or rename a lesson or a reference document, so it never goes stale. It is the living index of the workspace.

## What it contains (in priority order)

1. **Header** — the topic, a one-line distillation of the mission, and a simple progress indicator (e.g. "Lesson 3 of 3 · start here").
2. **Lessons** — the core. Every lesson as a large, tappable card, in order, each with a one-line description and a status hint (_start here_ / _done_ / _up next_). This is what the learner comes for.
3. **Reference** — quick links to the reference documents (cheat sheets, glossary).
4. **Mission** — a short summary inline, or a link, so the learner can re-ground in _why_.
5. **Resources** — a few of the highest-trust links from `RESOURCES.md`.
6. **A reminder** that the agent is their teacher and can answer follow-up questions.

## Rules

- **Mobile-first.** Single column; constrain the width (~600px) so it also reads well on desktop. Tap targets at least ~44px tall, with generous spacing.
- **Phone-ready viewport.** Include `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">` and respect safe-area insets, so it looks right on a phone with a notch.
- **Self-contained.** Inline the CSS; no build step. One HTML file that opens anywhere.
- **Visually consistent with the lessons.** Reuse the same palette and typography so the course feels like one product, not a pile of pages. It should also print cleanly.
- **Link to HTML, not raw Markdown.** A phone browser renders a `.md` file as plain text. If the mission or glossary should be viewable on mobile, surface them as HTML (e.g. a glossary reference document) or inline their essence in the dashboard — don't link `MISSION.md` / `GLOSSARY.md` directly from something a learner opens on a phone.
- **Keep it fast.** Prefer system fonts, or a single webfont with a system fallback; avoid heavy assets.
- **One dashboard per workspace.** It is the root `index.html`; every other artifact hangs off it.

## Serving it to a phone

The dashboard and lessons are plain HTML, so they open directly in any browser. To read them on a phone, serve the workspace directory with any static file server — for example:

```
python -m http.server 8000
```

— and open it from the phone over the local network, or, for access from anywhere, through a secure tunnel such as [Tailscale](https://tailscale.com/) or Cloudflare Tunnel. Always point the learner at the dashboard (`index.html`) as the home page.
