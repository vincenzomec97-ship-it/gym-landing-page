# Landing Structure — FitZone

## Architettura della pagina

### 1. Header e navigazione

- Logo completo FitZone con monogramma FZ.
- Voci: Home, Corsi, Coach, Prezzi, Orari e Contatti.
- CTA “Inizia ora” evidenziata quando lo spazio lo permette.
- Desktop: mantenere la forma e il linguaggio visivo della navbar Figma.
- Mobile: menu hamburger accessibile, chiudibile dopo la selezione e tramite tasto Escape.
- Header leggibile sopra la hero e coerente durante lo scorrimento.

### 2. Hero — riferimento Figma

- Headline: “Costruisci la tua versione migliore”.
- Testo introduttivo derivato dal Figma.
- CTA primaria “Inizia ora”.
- CTA secondaria “Watch Video”.
- Blocco recensioni.
- Immagine principale dell’atleta.
- Palette, composizione, forme e gerarchia devono restare riconoscibili rispetto al Figma.
- Mobile: mostrare prima headline, testo e CTA “Inizia ora”; l’immagine dell’atleta segue il contenuto principale.

### 3. Presentazione FitZone

- Breve introduzione alla palestra.
- Evidenza dell’apertura 24/7.
- Tre punti distintivi: accessibilità per tutte le età, varietà dei corsi, coach specializzati.
- Possibile dato visivo o claim sintetico, senza inventare statistiche non dichiarate.

### 4. Corsi

Quattro card:

1. Sala pesi.
2. Yoga.
3. Pilates.
4. Boxe.

Ogni card contiene titolo, descrizione breve, beneficio principale e collegamento al form d’iscrizione con il corso preselezionato.

### 5. Coach

Quattro profili facsimile, uno per disciplina:

- Marco Rinaldi — sala pesi e personal training.
- Giulia Ferri — yoga.
- Elena Conti — pilates.
- Davide Moretti — boxe.

Ogni profilo presenta foto futura, ruolo, breve descrizione e specializzazione. Nomi e biografie devono essere sostituiti prima di un uso reale.

### 6. Prezzi

Tre piani:

- Mensile: €70.
- Trimestrale: €160.
- Annuale: €350.

Il piano annuale può essere evidenziato come opzione più conveniente, evitando affermazioni commerciali non dimostrate. Ogni pulsante seleziona il piano nel form d’iscrizione.

### 7. Orari e accesso

- Messaggio principale: “Aperti ogni giorno, 24 ore su 24”.
- Spiegazione breve dell’accesso 24/7.
- Gli orari specifici dei corsi e della presenza dei coach restano dati futuri da definire; non vanno confusi con l’apertura della struttura.

### 8. Testimonianze

- Tre testimonianze facsimile.
- Nome, fascia d’età o professione, testo breve e valutazione.
- Evitare risultati fisici o sanitari non verificabili.
- Contrassegnare i contenuti come placeholder nella documentazione, non nell’interfaccia dimostrativa.

### 9. Iscrizione

- Titolo orientato all’azione.
- Campi: nome, cognome, email, telefono, data di nascita, abbonamento scelto e consenso privacy.
- Se utile, aggiungere il corso d’interesse senza renderlo obbligatorio.
- Validazione client-side accessibile.
- Invio non attivo nella demo: struttura pronta per un futuro endpoint o servizio esterno.
- Stato esplicito di configurazione mancante in ambiente di sviluppo, senza mostrare una falsa conferma d’iscrizione.

### 10. Contatti

- Indirizzo facsimile a Milano.
- Telefono, email e social facsimile.
- Link a Instagram, Facebook e TikTok predisposti per URL futuri.
- Eventuale mappa solo quando sarà disponibile un indirizzo reale.

### 11. FAQ

Fisarmonica accessibile con domande su:

- accesso 24/7;
- modalità d’iscrizione;
- abbonamenti;
- disdetta;
- corsi;
- disponibilità dei coach;
- spogliatoi;
- requisiti per partecipare alla boxe.

### 12. Footer

- Logo FitZone.
- Navigazione sintetica.
- Contatti e social.
- Informativa privacy e termini come collegamenti futuri.
- Copyright con anno aggiornato via JavaScript o inserito manualmente.

## Comportamento responsive

### Mobile

- Menu hamburger.
- Contenuto hero prima dell’immagine.
- CTA primaria visibile senza richiedere uno scorrimento eccessivo.
- Card in colonna singola.
- Prezzi facilmente confrontabili senza tabelle orizzontali.
- Form con campi a larghezza piena.

### Tablet

- Griglie a due colonne dove il contenuto lo consente.
- Hero riequilibrata preservando la gerarchia Figma.
- Navigazione hamburger se le voci non entrano senza compressione.

### Desktop

- Composizione hero vicina al Figma.
- Griglie responsive per sei corsi, tre coach e tre piani prezzo.
- Larghezza dei testi controllata per favorire la lettura.

## Animazioni

- Direzione energica e sportiva.
- Entrate rapide e controllate durante lo scorrimento.
- Accenti diagonali, micro-spostamenti e transizioni sulle card.
- Feedback chiari su pulsanti, menu, FAQ e selezione dei piani.
- Nessuna animazione deve compromettere leggibilità o prestazioni.
- Rispettare `prefers-reduced-motion` disattivando o semplificando gli effetti.
