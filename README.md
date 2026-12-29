# ACCESS-AGE TN – Workshop online di co-design

Pagina dei due workshop online con il Tavolo provinciale per l'age management e l'invecchiamento attivo (14–22 dicembre 2026) e del webinar finale (28–30 dicembre). Studio dell'Università di Saragozza per la Provincia autonoma di Trento, Ufficio coesione territoriale. CUP C49I25003260003 · codice OTRI 2026/0336.

## Pubblicare

1. Creare un repository pubblico e caricare tutto il contenuto di questa cartella.
2. «Settings» → «Pages» → «Deploy from a branch» → ramo «main», cartella «/ (root)» → «Save».
3. Dopo un paio di minuti la pagina risponde all'indirizzo `https://UTENTE.github.io/NOME-DEL-REPOSITORY/`.

## Aggiornare

Tutto si regola nel blocco `CONFIG` in cima a `index.html` (icona della matita → modificare → «Commit changes»). Un link lasciato vuoto compare come «Disponibile a breve».

| Quando | Che cosa fare |
|---|---|
| Prima di lunedì 14 | Incollare il link in `formulario1` (il video del workshop 1 è già nella cartella `materiali`) |
| Giovedì 17, a fine giornata | `workshop1Chiuso: true` |
| Venerdì 18 | Caricare `materiali/video-workshop-2.mp4`, `materiali/video-workshop-2.jpg`, `materiali/video-workshop-2.txt` (testo del video) e `materiali/scheda-lettura-workshop-2.pdf`; scrivere `video2: "materiali/video-workshop-2.mp4"`; incollare `formulario2`; `workshop2Aperto: true` |
| Martedì 22, a fine giornata | `workshop2Chiuso: true` |
| Tra il 28 e il 30 (webinar finale) | Caricare `materiali/video-webinar-finale.mp4`, `materiali/video-webinar-finale.jpg`, `materiali/video-webinar-finale.txt` e `materiali/scheda-lettura-webinar-finale.pdf`; scrivere `video3: "materiali/video-webinar-finale.mp4"`; `webinarPronto: true` |

## Contatori

Dal 29 dicembre 2026 la pagina mostra il numero delle visite (in fondo alla testata) e le visualizzazioni di ciascun video (sotto il lettore).

- **Che cosa si conta.** Visita: un'apertura della pagina (ricaricarla o tornare indietro non ne aggiunge altre). Visualizzazione: almeno dieci secondi di video guardati, una sola volta per ogni apertura della pagina. Chi scarica il video non viene contato.
- **Guardare la pagina senza essere contati.** Aggiungere `?prova` alla fine dell'indirizzo: `https://activeageing25.github.io/ACCESS-AGE-TN/?prova`.
- **Togliere i contatori.** `contatori: false` nel blocco `CONFIG`: cambia anche il testo a piè di pagina.
- **Servizio.** I numeri sono conservati da Abacus (https://abacus.jasoncameron.dev), servizio gratuito e senza garanzie. Se non risponde, i contatori restano nascosti e la pagina funziona lo stesso. Un contatore si azzera se nessuno apre la pagina per più di cinque mesi: per una relazione conviene annotare i numeri.
- **Nuovo indirizzo.** Se la pagina si sposta, sostituire `activeageing25.github.io` nella riga `SOLO_LETTURA` in fondo a `index.html`: si conta solo da quell'indirizzo.

## Contenuto

- `index.html`: la pagina, in un solo file (stile e script inclusi).
- `materiali/`: programma, scheda di lettura del workshop 1 (PDF) e video del workshop 1 (MP4, con copertina in JPG e testo in TXT). Venerdì 18 si aggiungono video e scheda di lettura del workshop 2; per il webinar finale, il video e la scheda di lettura del webinar.
- Un link che finisce in `.mp4` diventa un lettore video sulla pagina, con la copertina che ha lo stesso nome in `.jpg` e il testo del video che ha lo stesso nome in `.txt` (sotto il lettore, «Leggi il testo del video»); un altro link (per esempio YouTube) resta un pulsante.
- `LICENZA-FONT.txt`: licenza del carattere Atkinson Hyperlegible (SIL Open Font License 1.1), incorporato nella pagina.

## Dati personali

La pagina non usa cookie, non salva nulla sul dispositivo e non riconosce chi la visita. I contatori registrano solo numeri complessivi attraverso Abacus, un servizio esterno con server fuori dall'Unione europea, che come ogni sito riceve l'indirizzo IP di chi si collega. I video sono letti da una voce sintetica (Piper, voce «serena», dati di addestramento con licenza CC BY 4.0), dichiarata nei video e a piè di pagina. GitHub Pages registra l'indirizzo IP dei visitatori per ragioni di sicurezza. Il repository è pubblico: non caricare file con nomi di persone o con le risposte ai formulari di consultazione.
