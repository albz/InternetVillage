# 🌐🏘️ Internet Village

![Version](https://img.shields.io/badge/version-0.1.0--beta-blue)
![Status](https://img.shields.io/badge/status-beta-orange)
![License](https://img.shields.io/badge/license-MIT-green)
![Maturity](https://img.shields.io/badge/maturity-prototype-yellow)
![Language](https://img.shields.io/badge/language-HTML%2FCSS%2FJS-orange)

> **Internet Village** è un browser personalizzato con interfaccia a villaggio virtuale,
> chat privata peer-to-peer, assistente AI "Beta", e realtà virtuale ambientata a
> Vindoli, Abruzzo.

---

## ✨ Features

| Feature | Status |
|---|---|
| 🔐 Login con password locale | ✅ Stabile |
| 🔍 Village Search | ✅ Stabile |
| 📱 Grid Web App personalizzabile | ✅ Stabile |
| 🎙️ Comando vocale (Speech API) | ✅ Chrome |
| 📰 Feed notizie | ✅ Demo |
| 💬 Chat Privata P2P | 🚧 Beta |
| 🤖 Assistente Beta | 🚧 Beta |
| 🥽 Villaggio VR | 🚧 Beta |
| 👤 Profili Account | ✅ Stabile |

---

## 🚀 Quick Start
```bash
# Clona la repo
git clone https://github.com/TUO_USERNAME/internet-village.git
cd internet-village

# Apri direttamente nel browser (no build richiesto)
open src/index.html

# Oppure usa un server locale
npx serve src/
```

> **Non richiede build** — è vanilla HTML/CSS/JS.
> Per il comando vocale usa **Google Chrome**.

---

## 🏗️ Architettura
```
┌─────────────────────────────────────┐
│           Internet Village          │
│                                     │
│  ┌──────────┐  ┌──────────────────┐ │
│  │  Login   │  │   Browser Chrome │ │
│  │  Screen  │  │  (Tab + Address) │ │
│  └──────────┘  └──────────────────┘ │
│                                     │
│  ┌──────────────┐  ┌─────────────┐  │
│  │  Page Area   │  │ Right Panel │  │
│  │  - Search    │  │ - AI Chat   │  │
│  │  - App Grid  │  │ - News Feed │  │
│  │  - Freq Apps │  │ - Priv Chat │  │
│  └──────────────┘  └─────────────┘  │
│                                     │
│  ┌──────────┐  ┌──────────────────┐ │
│  │ Beta FAB │  │   VR Village     │ │
│  │  (AI)    │  │  Vindoli, AQ     │ │
│  └──────────┘  └──────────────────┘ │
└─────────────────────────────────────┘
```

---

## 📋 Versioning

Questo progetto usa [Semantic Versioning](https://semver.org/).

| Versione | Data | Note |
|---|---|---|
| 0.1.0-beta | 2026-02-22 | Prima release pubblica |

---

## 🤝 Contributing

Vedi [CONTRIBUTING.md](./CONTRIBUTING.md)

---

## 🔒 Security

Vedi [SECURITY.md](./SECURITY.md)

---

## 📄 License

MIT © 2026 Internet Village Contributors