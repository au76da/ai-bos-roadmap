# AI-BOS Roadmap

## Fase 1: Landing Page (Settimana 1)
- Titolo: "Il tuo CTO AI personale"
- Campo di testo grande per prompt
- Bottone verde "Genera"
- Quando clicca, manda il testo al backend (Fase 2)

## Fase 2: Backend API (Settimana 1)
- Riceve il prompt
- Manda a Groq API (modello llama-3.3-70b-versatile)
- Chiede: "Analizza questo progetto. Tipo, stack, cosa manca."
- Restituisce JSON alla pagina

## Fase 3: Inferencer (Settimana 2)
- Aggiunge requisiti impliciti: auth, GDPR, mobile, rate limiting
- Regole in JSON

## Fase 4: Scout (Settimana 2)
- Cerca repo GitHub utili
- Filtra per stelle e attività

## Fase 5: Generator (Settimana 3)
- Scrive codice con Aider
- Struttura cartelle e file

## Fase 6: Reviewer + Fixer (Settimana 3)
- Trova bug con Alibaba OCR
- Sistema con Aider

## Fase 7: Guardian + Auto-Tester (Settimana 4)
- Sicurezza base
- Test build su GitHub Actions

## Fase 8: Packager (Settimana 4)
- Crea ZIP + README

## Stack
- Frontend: Next.js su Vercel (gratis)
- Backend: FastAPI su Render (gratis)
- LLM: Groq API (gratis, 20 req/min)
- Database: Supabase (gratis, 500MB)
