# Architettura Internet Village

## Stack Tecnologico

| Layer | Tecnologia | Note |
|---|---|---|
| UI | HTML5, CSS3 | No framework |
| Logic | Vanilla JavaScript ES6+ | Moduli separati |
| Voice | Web Speech API | Solo Chrome |
| Storage | In-memory (sessione) | No persistenza v0.1 |
| Build | Nessuno | Static files |

## Moduli JavaScript

### app.js — Core
Gestisce: login, browser chrome, routing interno, toast notifications.

### beta.js — Assistente AI
Gestisce: knowledge base, pattern matching, animazione typing, suggerimenti rapidi.

### apps.js — Web App Grid
Gestisce: rendering griglia, aggiunta/rimozione app, modal add-site.

### vr.js — Villaggio VR
Gestisce: rendering case VR, interazioni, roadmap Three.js.

## Roadmap Tecnica
```
v0.1.0-beta  → Vanilla JS, Static, UI completa
v0.2.0       → WebRTC P2P chat reale
v0.3.0       → Three.js VR 3D navigabile
v0.4.0       → Service Worker + PWA offline
v1.0.0       → Produzione stabile
```