# Riordina e Ricrea v2 · VeravoxAi

App AI empatica per analisi e decluttering degli spazi, progettata per menti ADHD.

## Miglioramenti rispetto alla v1

- 🔒 **API key sicura** — la chiave Gemini resta lato server (Vercel Edge Functions), mai esposta nel frontend
- 🎨 **Design migliorato** — estetica editoriale calda con font Lora + DM Sans
- 🧹 **Codice pulito** — TypeScript rigoroso, nessuna dipendenza da `@google/genai` nel frontend
- ⚡ **Edge Functions** — latenza ridotta grazie alle Vercel Edge Functions
- 🌍 **Bilingue** — italiano e inglese completi

## Setup locale

```bash
# 1. Installa le dipendenze
npm install

# 2. Crea il file .env.local con la tua API key
echo "GEMINI_API_KEY=la_tua_chiave_qui" > .env.local

# 3. Avvia in sviluppo
npm run dev
```

> **Nota locale**: Per testare le API routes in locale, installa Vercel CLI:
> ```bash
> npm install -g vercel
> vercel dev
> ```

## Deploy su Vercel

### Metodo 1 — Drag & drop
1. Vai su [vercel.com/new](https://vercel.com/new)
2. Carica questa cartella
3. Aggiungi la variabile d'ambiente `GEMINI_API_KEY`
4. Deploy!

### Metodo 2 — GitHub
1. Pusha su un repo GitHub
2. Collega il repo a Vercel
3. Aggiungi `GEMINI_API_KEY` in **Settings → Environment Variables**
4. Ogni push fa un nuovo deploy automatico

## Variabili d'ambiente richieste

| Variabile | Descrizione |
|-----------|-------------|
| `GEMINI_API_KEY` | La tua Google Gemini API key (da [aistudio.google.com](https://aistudio.google.com)) |

## Modelli Gemini utilizzati

| Funzione | Modello |
|----------|---------|
| Analisi testuale | `gemini-2.5-pro-preview-05-06` |
| Generazione immagine | `gemini-2.0-flash-preview-image-generation` |
| Text-to-Speech | `gemini-2.5-flash-preview-tts` |

> Se un modello non è disponibile nella tua regione/piano, aggiornalo nei file `/api/*.js`.

## Struttura del progetto

```
├── api/                    # Vercel Edge Functions (server-side)
│   ├── analyze.js          # Analisi stanza con visione AI
│   ├── generate-image.js   # Generazione immagine ordinata
│   └── tts.js              # Text-to-Speech
├── src/
│   ├── App.tsx             # App principale + routing
│   ├── components/         # ImageUploader, AudioPlayer, SocialShare
│   ├── pages/              # InfoPage, ProfilePage
│   ├── services/           # apiService.ts (chiama le Edge Functions)
│   └── types.ts            # TypeScript types
├── vercel.json             # Config Vercel
└── package.json
```

---

Creato con cura da **VeravoxAi** · Powered by Google Gemini
