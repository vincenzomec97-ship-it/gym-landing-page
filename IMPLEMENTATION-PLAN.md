# Implementation Plan — FitZone

## Stato

Questo documento descrive il lavoro futuro. La fase corrente è esclusivamente di pianificazione: non modificare ancora il Figma e non implementare il sito.

## Tecnologia

- HTML5 semantico.
- CSS moderno senza framework obbligatori.
- JavaScript puro e progressivo.
- Asset locali ottimizzati.
- Nessun backend nella prima versione.

## Fase 1 — Approvazione e preparazione

1. Approvare brief, struttura e contenuti.
2. Confermare quali asset Figma possono essere esportati e utilizzati.
3. Creare il logo completo FitZone con monogramma FZ.
4. Definire favicon e varianti del logo per sfondi chiari e scuri.
5. Elencare chiaramente tutti i dati facsimile sostituibili.

## Fase 2 — Fondazioni frontend

1. Organizzare HTML, CSS, JavaScript e cartelle asset.
2. Definire token CSS per colori, tipografia, spaziature, raggi e durate delle animazioni.
3. Costruire una struttura HTML semantica con landmark e heading ordinati.
4. Impostare contenitore, griglia e breakpoint responsive.
5. Preparare stili di focus, stati hover e supporto a `prefers-reduced-motion`.

## Fase 3 — Hero fedele al Figma

1. Ricostruire navbar, contenuti, CTA, recensioni e immagine dell’atleta.
2. Mantenere palette, identità e composizione del Figma.
3. Migliorare soltanto responsività, leggibilità, spaziature e accessibilità.
4. Integrare il nuovo logo FZ senza perdere l’equilibrio della navbar.
5. Implementare il menu hamburger su mobile.
6. Verificare che testo e CTA precedano l’immagine nella hero mobile.

## Fase 4 — Sezioni complete

1. Presentazione FitZone.
2. Griglia dei sei corsi.
3. Profili dei tre coach.
4. Tre piani di prezzo con selezione dell’abbonamento.
5. Blocco apertura 24/7.
6. Tre testimonianze facsimile.
7. Form d’iscrizione.
8. Contatti, social e footer.
9. FAQ a fisarmonica.

## Fase 5 — Funzioni JavaScript

### Menu mobile

- Apertura e chiusura hamburger.
- Aggiornamento di `aria-expanded`.
- Chiusura dopo selezione, clic esterno ed Escape.
- Gestione del focus quando necessaria.

### Validazione form

- Controlli su campi obbligatori e formato email/telefono.
- Errori associati ai singoli campi e annunciabili da screen reader.
- Nessun invio reale finché manca l’integrazione esterna.
- Architettura predisposta per aggiungere in futuro un endpoint o servizio form.

### Selezione abbonamento

- Il pulsante di ogni piano raggiunge il form.
- Il piano selezionato viene precompilato.
- La selezione resta modificabile dall’utente.

### FAQ

- Componente a fisarmonica navigabile da tastiera.
- Stato aperto/chiuso comunicato tramite ARIA.

### Video

- Apertura di una modale accessibile.
- Placeholder elegante nella versione demo.
- Predisposizione futura per YouTube, Vimeo o video ospitato localmente.
- Ripristino del focus alla chiusura.

### Animazioni

- Entrate energiche durante lo scorrimento mediante Intersection Observer.
- Microinterazioni su CTA, card e piani.
- Attivazione una sola volta quando opportuno.
- Variante ridotta o disattivata per `prefers-reduced-motion`.

## Fase 6 — Contenuti e dati

1. Inserire i contenuti di `CONTENT.md`.
2. Centralizzare recapiti e social facsimile per sostituzione rapida.
3. Segnalare nel README e nel portfolio che il progetto è dimostrativo.
4. Non mostrare il disclaimer direttamente nella landing, come richiesto.
5. Prima di un uso reale, sostituire coach, testimonianze, recapiti, condizioni commerciali e regolamento.

## Fase 7 — Verifica

### Visuale

- Confronto con il Figma alla viewport desktop di riferimento.
- Verifica a mobile, tablet e desktop.
- Controllo di wrapping, overflow, ritagli delle immagini e gerarchia.

### Funzionale

- Menu hamburger.
- Navigazione ad ancora.
- Modale video.
- Selezione del piano.
- Validazione del form.
- FAQ.
- Animazioni e modalità movimento ridotto.

### Accessibilità

- Navigazione completa da tastiera.
- Focus visibile.
- Contrasto verificato.
- Testi alternativi appropriati.
- Label e messaggi di errore del form.
- Ordine logico del contenuto su mobile.

### Qualità

- HTML validato.
- JavaScript senza errori in console.
- Asset compressi e dimensionati correttamente.
- Buone prestazioni e assenza di layout shift evitabili.
- Metadati SEO e social di base.

## Fase 8 — Preparazione futura all’invio dati

1. Scegliere il servizio esterno o backend.
2. Creare informativa privacy e gestione consensi reali.
3. Aggiungere protezione antispam e validazione server-side.
4. Configurare destinazione, notifiche ed eventuale CRM.
5. Testare l’intero flusso prima di attivare l’invio.

## Definition of Done

- Tutte le sezioni approvate sono presenti.
- La hero è riconoscibilmente derivata dal Figma.
- Il sito è responsive e accessibile.
- Le quattro funzioni JavaScript richieste sono operative.
- Il placeholder video è pronto per un contenuto futuro.
- Il form è predisposto ma non finge invii reali.
- Tutti i dati facsimile sono documentati e sostituibili.
- Nessun cambiamento viene apportato al file Figma.
