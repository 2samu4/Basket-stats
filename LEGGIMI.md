# Basket Stats

App per le statistiche di una partita di basket, per entrambe le squadre. Funziona nel browser, anche senza internet.

## Cosa fa
- Quintetto in campo per la tua squadra, cambi, cronometro per periodo con i decimi di secondo sotto il minuto (modificabile toccando il tempo, anche con i decimi: 0:12.4), falli di squadra e bonus: sotto il punteggio ci sono le lampadine dei falli di squadra del periodo (stile TV), che diventano rosse con la scritta BONUS dal 5°
- Canestri da 1/2/3, tiri sbagliati, rimbalzi (off/dif), assist, recuperi, stoppate, perse, falli
- Minuti giocati e plus/minus calcolati in automatico
- Mappa dei tiri: dopo un tiro tocchi il campo dove è partito (si può disattivare dal Menu); la si rivede in fondo alla scheda Box score: tocca un giocatore nella tabella per vedere solo i suoi tiri (la pagina non si sposta: scorri in basso per vedere la mappa) (tocca di nuovo o "Mostra tutti" per tornare alla squadra intera)
- Box score completo, cronaca, "Annulla" illimitato
- Salvataggio automatico sul dispositivo, archivio partite, export CSV (Excel) e JSON

- **Tema chiaro e scuro**: il pulsante ◐ in alto a destra cambia tra automatico (segue il dispositivo), chiaro e scuro;

## Avvio sul PC
Nella cartella dell'app apri un terminale ed esegui:

    python -m http.server 8000

poi apri http://localhost:8000 in Chrome o Edge. Dal menu del browser scegli "Installa app" e avrai un'icona sul desktop.
(Aprendo direttamente index.html con doppio clic funziona lo stesso, ma senza installazione.)

## Sul tablet
Per installarla e usarla offline serve un indirizzo HTTPS. Il modo più semplice e gratuito:
1. Carica la cartella su Netlify Drop (app.netlify.com/drop) oppure su GitHub Pages
2. Apri il link sul tablet, poi "Aggiungi a schermata Home" (Safari/iPad) o "Installa app" (Chrome/Android)
3. Dopo il primo caricamento funziona senza connessione

In alternativa, sulla stessa rete Wi-Fi puoi aprire http://IP-DEL-PC:8000 dal tablet: funziona, ma senza installazione né uso offline.

## Account e sincronizzazione (facoltativa)
Con un account (email e password) le squadre e le partite archiviate si ritrovano su ogni dispositivo in cui accedi. Serve un progetto Firebase gratuito: la guida passo per passo è in **GUIDA_ACCOUNT.md**. Finché non è configurato l'app funziona normalmente, senza account. Dati e file di squadra/partita via file restano disponibili come alternativa.

Cartella dell'app: `index.html`, `sw.js`, `manifest.json`, le icone, `firebase-config.js` (da compilare) e la cartella `vendor` (da caricare insieme agli altri file).

## Dati
Per portare una squadra su un altro dispositivo: Menu → Le mie squadre → "Esporta squadra (file)" (esporta la squadra selezionata), poi sull'altro dispositivo "Importa squadra da file": viene creata come nuova squadra.

I dati restano nel browser del dispositivo in cui li inserisci. Per spostare una partita da PC a tablet (o viceversa): Box score → "Esporta partita (JSON)", poi sull'altro dispositivo Menu → "Importa partita".

## Uso rapido durante la partita
1. Menu → "Le mie squadre": salva una volta sola i giocatori (numero e cognome). Puoi avere **più squadre** (es. Prima squadra, Under 15): con "+ Nuova squadra" ne crei una, dal menu a tendina "Squadra" passi dall'una all'altra, "Elimina questa squadra" la toglie (le partite già archiviate restano). Ogni squadra ricorda i suoi convocati e il suo quintetto. In "Nuova partita" scegli quale squadra gioca
2. Menu → "Nuova partita": dai un nome alla partita (facoltativo), scrivi il nome degli avversari, scegli In casa/In trasferta e il colore della tua maglia (bianca o blu, gli avversari avranno l'altro), spunta i 12 convocati → Inizia partita
   (a quel punto ti viene chiesto il quintetto iniziale: tocca i 5 che partono e conferma)
3. Avvia il cronometro, tocca il giocatore, poi l'azione. Rimbalzi (off/dif), assist, recuperi, stoppate e perse sono contatori con − e + (il numero è quello del giocatore selezionato); punti, tiri sbagliati e falli restano tasti singoli. Per gli avversari ci sono solo i pulsanti +1, +2, +3 e Fallo, più −1, −2, −3 per correggere un punto dato per errore (si attivano quando il punteggio avversario è pari o maggiore; niente giocatori)
4. Cambi: si fanno nella scheda **Cambi**. Scegli il periodo, il minuto di ingresso (tempo rimasto sul tabellone, di base quello attuale), chi esce (tra i giocatori in campo a quel minuto) e chi entra, poi "Registra cambio". Si possono inserire o eliminare anche cambi di minuti passati: i minuti giocati e il plus/minus si ricalcolano da soli. Per questo tieni il cronometro in uso e aggiornato (toccando il tempo lo modifichi)
   - **Periodi**: in alto, sul tabellone, ci sono i pulsanti Q1, Q2… per tornare a un periodo già giocato e rientrare nel successivo. "Fine periodo" chiude il periodo (anche prima dello zero) e mostra il box score con i parziali; da lì "Inizia Q2" ti chiede il quintetto del nuovo periodo (preselezionato quello con cui hai finito). Quando il tempo arriva a zero succede lo stesso.
   - Sotto i 5 in campo c'è la **Panchina**: toccando un giocatore in panchina puoi registrargli comunque una statistica.
4b. **Assist**: dopo un canestro da 2 o da 3 (non sui tiri liberi) l'app chiede chi ha fatto l'assist, scegliendo tra gli altri giocatori in campo; "Nessun assist" per i canestri senza passaggio. "Annulla" toglie canestro e assist insieme. Si può disattivare dal Menu ("Chiedi chi ha fatto l'assist su ogni canestro")
4c. **Rimbalzo**: dopo un tiro sbagliato (anche libero) l'app chiede chi ha preso il rimbalzo: un compagno in campo (conta come rimbalzo offensivo, anche chi ha tirato), oppure "Avversario" (il conteggio dei rimbalzi avversari è sotto i pulsanti −1/−2/−3 e nel Box score), oppure "Nessuno" (palla fuori, primo libero…). "Annulla" toglie tiro e rimbalzo insieme. Si può disattivare dal Menu. I rimbalzi difensivi dei tuoi giocatori restano da inserire con il contatore Rimb. DIF
5. **Correggere i falli di un giocatore**: nella scheda Partita, seleziona il giocatore e premi "✎ Modifica falli" (oppure tocca il numero dei falli nel Box score). Si apre l'elenco dei suoi falli: puoi cambiare il tipo (P, U2, D1…), eliminare un fallo o aggiungerne uno scegliendo periodo e tipo. I falli di squadra si ricalcolano da soli
   - Selezionando un giocatore, nella colonna centrale, sotto "Modifica falli", compaiono i suoi falli come pallini con il tipo scritto dentro (P, P2, U1…): arancio per i personali, rosso per antisportivi, squalificanti, tecnici e rissa; al 5° fallo compare FUORI. Toccando i pallini si apre la modifica
   - **Giocatore fuori per falli**: con 5 falli, oppure con 2 falli tra antisportivi (U) e squalificanti (D) in qualsiasi combinazione, il giocatore diventa rosso (in campo, in panchina e nei Cambi). Se è in campo l'app chiede subito chi entra al suo posto (solo tra chi non è fuori) e registra il cambio al tempo attuale; con "Più tardi" lo puoi fare dopo: selezionando il giocatore compare il pulsante rosso "Sostituisci…" (oppure dalla scheda Cambi). Ogni nuovo fallo dato a un giocatore già fuori e ancora in campo richiede di nuovo la sostituzione
   - Premendo "Fallo" (tuo o avversario) si apre la finestra con i codici del referto: P, P1-P3 (personale con 1-3 liberi), U1-U3 (antisportivo), D1-D3 (squalificante), T1 (tecnico giocatore), C1 (tecnico allenatore), B1 (tecnico panchina), F (rissa). T1 conta al giocatore ma non alla squadra; C1 e B1 non contano né al giocatore né alla squadra
6. In fondo a ogni squadra ci sono tre pulsanti: Timeout (conta quelli usati nel tempo, es. 1/2 nel primo tempo, x/3 nel secondo, 1 per supplementare; ferma il cronometro), Coach C1 e Panchina B1 (falli tecnici, non contano né al giocatore né alla squadra; hanno i pulsanti − e + per correggere il numero)
7. Per chiudere la partita, anche prima della fine: "Termina partita" (in fondo alla schermata Partita o nel Menu). Viene archiviata; dal Menu puoi rivederla, esportarla in CSV o riprenderla con "Riprendi"
8. **Chiusura dell'app**: se chiudi l'app (o la scheda del browser) la partita in corso termina da sola e viene archiviata; alla riapertura la trovi nel Menu → Partite archiviate (da lì puoi anche riprenderla con "Riprendi"). Un semplice ricaricamento della pagina non la chiude
9. Errore? "Annulla"


## Diretta TV (v1.20.0)
Menu → **Diretta TV**: trasmette in tempo reale punteggio, tempo, falli, timeout e statistiche a un link da usare in OBS (`overlay.html`). Richiede l'account e le nuove regole di Firestore: vedi **GUIDA_LIVE.md**. Sulla schermata Partita il tasto **📺 Mostra in diretta** fissa un giocatore nella grafica.

## Statistiche aggiunte (v1.21.0)
- **Stoppata subita** per ogni giocatore (tasti nella colonna centrale, colonna SUB nel box score, colonna nel CSV).
- **Palle perse dell avversario**: tasto "Palla persa" nella colonna dell avversario (con −1 per correggere), colonna "Perse" nel box score e nel CSV.
