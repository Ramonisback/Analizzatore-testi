# 🚀 Analizzatore di Testi AI — Guida al Deploy

## Struttura del progetto

```
analizzatore-testi/
├── api/
│   └── analizza.js       ← Backend sicuro (nasconde la chiave API)
├── src/
│   ├── main.jsx          ← Entry point React
│   └── App.jsx           ← App principale
├── index.html
├── package.json
├── vite.config.js
└── vercel.json
```

---

## Passo 1 — Carica il progetto su GitHub

1. Vai su **github.com** e fai login
2. Clicca il **+** in alto a destra → **"New repository"**
3. Dai un nome es. `analizzatore-testi`
4. Lascia tutto di default e clicca **"Create repository"**
5. Nella pagina successiva clicca **"uploading an existing file"**
6. Trascina TUTTI i file e le cartelle del progetto
7. Clicca **"Commit changes"**

---

## Passo 2 — Collega a Vercel

1. Vai su **vercel.com** e fai login con GitHub
2. Clicca **"Add New Project"**
3. Trovi il tuo repository `analizzatore-testi` → clicca **"Import"**
4. Lascia tutto di default → clicca **"Deploy"**
5. Aspetta 1-2 minuti ⏳

---

## Passo 3 — Aggiungi la chiave API (IMPORTANTE!)

Senza questo passo l'app non funziona.

1. Nel tuo progetto su Vercel vai su **"Settings"**
2. Nel menu a sinistra clicca **"Environment Variables"**
3. Aggiungi:
   - **Name:** `ANTHROPIC_API_KEY`
   - **Value:** la tua chiave API (inizia con `sk-ant-...`)
4. Clicca **"Save"**
5. Vai su **"Deployments"** → clicca i tre puntini sull'ultimo deploy → **"Redeploy"**

---

## ✅ Fatto!

Vercel ti darà un link tipo `https://analizzatore-testi.vercel.app` — condividilo con chi vuoi!

---

## 💡 Consigli

- Ogni volta che modifichi i file su GitHub, Vercel aggiorna l'app automaticamente
- Puoi vedere i log degli errori su Vercel → "Functions" → "analizza"
- Il piano gratuito di Vercel è più che sufficiente per uso personale
