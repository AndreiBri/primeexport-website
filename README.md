# PrimeExport

Sito vetrina + form di contatto per **PrimeExport**, azienda che esporta prodotti italiani (olio EVO, vino) all'estero.

🔗 **Sito live:** [primeexport.it](https://primeexport.it)

---

## Descrizione

Sito multilingua (IT/EN/FR/DE) con catalogo prodotti dinamico, pannello di amministrazione per la gestione autonoma dei contenuti e form di contatto con notifiche email automatiche.

## Stack tecnologico

- **React 19** + **React Router** — UI e routing
- **Vite** — build tool
- **Tailwind CSS v4** — styling
- **i18next / react-i18next** — internazionalizzazione (IT, EN, FR, DE)
- **Cloudflare Workers** — hosting (frontend + API serverless)
- **Supabase** — database prodotti e autenticazione admin
- **Resend** — invio email transazionali
- **Cloudflare Turnstile** — protezione anti-bot sui form

## Funzionalità principali

- Catalogo prodotti multilingua con gestione contenuti da pannello admin (no codice)
- Traduzione automatica dei testi prodotto tramite integrazione DeepL
- Form di contatto con email di notifica e conferma cliente, tradotte in base alla lingua del sito
- Sito interamente responsive, ottimizzato per performance (Lighthouse)

---

_Progetto realizzato e mantenuto come freelance._
