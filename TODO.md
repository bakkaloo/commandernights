# TODO – Commander Nights

## 1. Bug urgente

- [x] **Tieni premuto sul contavita non si ferma più.** *(corretto)* Dopo un long-press la vita continua a scendere/salire di 10 ogni 0,65 s anche a dito staccato (verificato: 40 → 30 al rilascio → -20 dopo 3 s).
  - Causa: `changeLife` → `refreshUnit` ricostruisce l'HTML del pannello; l'elemento con il `setInterval` viene rimosso, il suo `pointerup` non arriva e `clearInterval(rep)` non viene mai eseguito (`index.html`, `bindHold` / `changeLife`).
  - Ricomparso il 2026-11-21: con due dita (o il palmo) sullo stesso pulsante il secondo `pointerdown` sovrascriveva il timer del primo, che restava orfano e continuava a contare. *(corretto: un solo tieni-premuto attivo, fermato anche su blur/background e dopo 30 ripetizioni)*
  - Fix: aggiornare solo il numero della vita e il delta invece di rifare tutto il pannello, oppure tenere i timer fuori dall'elemento (per unità) e fermarli su qualsiasi `pointerup`/`pointercancel` del documento.

## 2. Partita – funzioni mancanti

Da valutare dopo la 1.0 (in ordine di utilità):

- [x] **Tasto indietro Android**: *(fatto)* integrare la navigazione con la History API (`pushState`/`popstate`) così il tasto indietro chiude il pannello o il foglio aperto (menu della partita, Consulta, dettagli del giocatore…) o torna alla schermata precedente, invece di uscire dall'app.
- [ ] **Annulla ultima modifica**: log delle ultime modifiche (es. "Marco −7, 21:14") con pulsante Annulla.
- [ ] **Proposta di eliminazione**: quando compare "☠ vita a 0" / "16 da comandante" / veleno letale, chiedere "Eliminare X?" invece di farlo a mano dai dettagli del giocatore.
- [ ] **Turni**: indicatore del giocatore di turno + contatore turni, seguendo l'ordine dei posti (anche quello cambiato in "Posti e disposizione").

## 3. Robustezza

- [x] **Cache immagini senza limite** (`sw.js`): *(corretto: solo `art_crop` scaricate in CORS, tetto 300; API solo rulings, tetto 50; `VERSION` → `cn-v3`)* le immagini Scryfall sono risposte opache, Chrome conta circa 7 MB di quota per ognuna → rischio di esaurire lo spazio (incluso il localStorage). Mettere un tetto (es. 200 voci, eliminando le più vecchie) o mettere in cache solo le `art_crop` dei mazzi salvati. Stesso limite per la cache `-api`.
- [x] **Validare i backup importati**: *(corretto: `clean()` in `migrate()`, vale anche per i dati già salvati)* `p.color`, gli id e gli URL delle immagini finiscono nell'HTML senza escape completo → un backup modificato potrebbe eseguire codice. Validare/normalizzare i campi in `migrate()` (colore = hex, id alfanumerici, URL solo `https://cards.scryfall.io/`).
- [x] **`sf()` non controlla `r.ok`**: *(corretto: 404/400 = nessun risultato, 429 e altri errori con messaggio dedicato)* con errori 429 (troppe richieste) o 5xx si vede "Nessuna carta trovata". Distinguere "nessun risultato" (404 di Scryfall) da errore di rete/servizio.

## 4. Esperienza d'uso

- [ ] **Eliminazioni**: sostituire la tripla conferma con una conferma singola + toast "Annulla" di qualche secondo (ripristino da una copia dei dati).
- [x] **Link al judge** (`JUDGE_URL`): *(risolto: link rimosso dalla sezione Regole, che ora non esiste più)* punta a un progetto Claude privato, gli altri del gruppo non riescono ad aprirlo. Renderlo configurabile nelle impostazioni o spiegare che serve l'accesso.
- [ ] **Zoom**: `user-scalable=no` blocca lo zoom ovunque. Ok sul tavolo da gioco, ma andrebbe permesso sulle schede delle carte in "Consulta" (testo Oracle e rulings).

## 5. Idee future

- [x] **Condivisione tra dispositivi**: *(salvataggio condiviso su Firestore con codice del gruppo, vedi `FIREBASE.md`)* esportare/importare una partita o un gruppo con QR code o link, oppure sincronizzazione leggera (oggi solo backup manuale).
- [ ] **Statistiche**: scontri diretti tra giocatori, % vittorie per comandante e per colore, andamento nel tempo.
- [ ] **Struttura del codice**: se l'app cresce, separare CSS e JS da `index.html` (ora circa 160 KB) e aggiungere qualche test per `statsFor`, `slotsFor`, `finishGame` (pari merito) e `migrate`.
