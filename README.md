# FitZone — Landing Page Palestra

Landing page responsive e orientata alla conversione, realizzata come **progetto portfolio per una palestra immaginaria**. FitZone presenta corsi, coach, metodo, prezzi, orari e un flusso dimostrativo per prenotare una prova gratuita.

Il progetto parte da una hero progettata in Figma e ne conserva identità visiva, palette nero–giallo–bianco, tipografia sportiva, texture e immagine principale.

[Demo online](https://vincenzomec97-ship-it.github.io/gym-landing-page/) ·
[Case study](https://vincenzomec97-ship-it.github.io/VinMec-portfolio/projects/fitzone-case-study/) ·
[Portfolio](https://vincenzomec97-ship-it.github.io/VinMec-portfolio/) ·
[Repository](https://github.com/vincenzomec97-ship-it/gym-landing-page)

## Anteprima

### Desktop

![Hero FitZone su desktop](output/playwright/final-desktop-hero.png)

### Mobile

![Metodo FitZone su smartphone](output/playwright/final-mobile-metodo.png)

## Obiettivo

Mostrare come un design Figma possa diventare una landing page completa, accessibile e responsive, capace di guidare un potenziale cliente verso:

- una prova gratuita;
- la richiesta di informazioni;
- la scelta di un corso o abbonamento;
- il contatto con la palestra.

## Funzionalità

- hero fedele al riferimento Figma;
- navigazione ad ancora con stato attivo e offset dell’header;
- menu mobile accessibile, chiudibile con link, clic esterno ed Escape;
- sei corsi e tre profili coach dimostrativi;
- percorso problema, soluzione e metodo in quattro passaggi;
- risultati e recensioni dichiarati come contenuti demo;
- tre piani con preselezione automatica nel modulo;
- tabella orari trasformata in card su smartphone;
- form con validazione accessibile, stato di caricamento e conferma simulata;
- nessun salvataggio o invio di dati personali;
- FAQ accessibili con mouse e tastiera;
- modale video predisposta per un contenuto futuro;
- CTA mobile che si nasconde sopra modulo e footer;
- supporto a `prefers-reduced-motion`;
- metadata SEO, Open Graph, Twitter Card e favicon;
- deploy automatico su GitHub Pages tramite GitHub Actions.

## Tecnologie

- HTML5 semantico;
- CSS3 mobile-first, Grid e Flexbox;
- JavaScript ES6+ senza librerie;
- GitHub Actions e GitHub Pages;

## Ruolo

UI/UX design, implementazione responsive da Figma, sviluppo frontend,
accessibilità, ottimizzazione per GitHub Pages e test manuali a cura di Vincenzo
Meccariello.
- Google Fonts: Piedra e Poppins.

Non sono presenti framework, dipendenze npm, database o servizi esterni.

## Struttura

```text
gym-landing-page/
├── .github/workflows/pages.yml   # deploy GitHub Pages
├── assets/
│   ├── icons/
│   └── images/                   # asset esportati dal design
├── output/playwright/            # screenshot portfolio verificati
├── index.html                    # pagina e metadata
├── style.css                     # componenti e responsive
├── script.js                     # interazioni e validazione
├── PROJECT-BRIEF.md
├── LANDING-STRUCTURE.md
├── CONTENT.md
├── IMPLEMENTATION-PLAN.md
├── CONTEXT.md
├── .gitignore
└── README.md
```

## Avvio locale

Non è richiesta installazione.

```powershell
git clone <url-del-repository>
cd gym-landing-page
python -m http.server 4173
```

Apri `http://localhost:4173`.

In alternativa puoi aprire direttamente `index.html`, ma un server statico riproduce meglio l’ambiente GitHub Pages.

## Build e controlli

Il progetto è statico e non richiede una build di produzione. Il controllo sintattico JavaScript può essere eseguito con:

```powershell
node --check script.js
```

Prima della pubblicazione sono stati verificati caricamento, console, link interni, menu, modale, FAQ, form, immagini e assenza di overflow a 375, 390, 768, 1366 e 1440 px.

## Pubblicazione su GitHub Pages

1. Crea il repository GitHub e configura il remote.
2. Pubblica il branch `main` o `master`.
3. In GitHub apri **Settings → Pages**.
4. Seleziona **GitHub Actions** come sorgente.
5. Il workflow `.github/workflows/pages.yml` pubblicherà la root del progetto.

Tutti i percorsi del sito sono relativi e compatibili con il base path di un repository GitHub Pages.

## Modulo dimostrativo

Il modulo valida i campi nel browser, mantiene i valori in caso di errore, impedisce invii multipli e simula una risposta positiva. Non trasmette dati, non usa `localStorage` e non sostituisce un sistema reale.

Nel JavaScript è indicato il punto per una futura integrazione con Formspree, EmailJS, Supabase o un backend personalizzato. Prima dell’attivazione serviranno validazione server-side, antispam e informativa privacy definitiva.

## Dati e asset dimostrativi

FitZone non rappresenta una palestra reale. Sono facsimile:

- coach e biografie;
- recensioni e fotografie;
- statistiche e prezzi;
- calendario dei corsi;
- indirizzo, telefono, email, WhatsApp e social;
- mappa e condizioni commerciali.

Gli asset grafici derivano dal progetto Figma di riferimento. Non viene aggiunta una licenza al repository perché i diritti di redistribuzione degli asset devono essere verificati prima di un eventuale riuso da parte di terzi.

## Performance e sviluppi futuri

Le immagini composite `courses-grid.png` e `coaches-grid.png` superano 2 MB. La versione attuale le conserva per fedeltà visiva; una futura esportazione WebP/AVIF dal file sorgente ridurrebbe il peso senza cambiare il design.

Altri sviluppi possibili:

- video reale della palestra;
- recapiti, social e mappa definitivi;
- backend sicuro per il modulo;
- privacy e condizioni commerciali reali;
- test Lighthouse e verifica su dispositivi fisici.

## Stato

Versione portfolio completa, pubblicata su GitHub e distribuita tramite GitHub Pages.

## Autore

**Vincenzo Meccariello** — Junior Frontend Developer & UI/UX Designer.

[Portfolio](https://vincenzomec97-ship-it.github.io/VinMec-portfolio/) ·
[LinkedIn](https://www.linkedin.com/in/vincenzo-meccariello-4140b9386/)
