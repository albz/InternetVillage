# Contributing a Internet Village

Grazie per voler contribuire! 🏘️

## Come Contribuire

### 1. Fork & Clone
```bash
git fork https://github.com/TUO_USERNAME/internet-village
git clone https://github.com/TUO_USERNAME/internet-village
cd internet-village
```

### 2. Branch naming
```bash
# Feature
git checkout -b feature/nome-feature

# Bug fix
git checkout -b fix/descrizione-bug

# Docs
git checkout -b docs/cosa-documenti
```

### 3. Commit convention (Conventional Commits)
```
feat: aggiunge supporto Three.js per VR 3D
fix: corregge crash su Safari per Speech API
docs: aggiorna README con istruzioni setup
style: formatta CSS con 2-space indent
refactor: estrae modulo beta.js da app.js
test: aggiunge test per getBetaResponse()
chore: aggiorna .gitignore
```

### 4. Pull Request
- Descrivi cosa hai fatto e perché
- Aggiungi screenshot se cambi UI
- Aggiorna CHANGELOG.md
- Assicurati che il codice funzioni su Chrome e Firefox

## Code Style
- **Indentazione**: 2 spazi
- **Nessun framework** (vanilla JS, no npm required)
- **Commenti in italiano** per logica di business
- **Commenti in inglese** per logica tecnica
- Usa `const` e `let`, mai `var`
- Funzioni piccole e con responsabilità singola