# Diretta TV: grafica in sovraimpressione per OBS

L'app invia punteggio, tempo, falli, timeout e statistiche a un link privato; la pagina `overlay.html` li legge e disegna la grafica (tabellone, tabella dei 5 in campo, giocatore in evidenza, "+3 ROSSI / assist Bianchi"). In OBS la usi come **Sorgente Browser** con sfondo trasparente, sopra il video.

## 1. Regole di Firestore (una volta sola)
Nella console Firebase → Firestore → **Regole**, aggiungi dentro `match /databases/{database}/documents { ... }` questo blocco, accanto alle regole già presenti, e premi **Pubblica**:

```
match /live/{code} {
  allow get: if true;   // chi ha il link può leggere
  allow create: if request.auth != null && request.resource.data.owner == request.auth.uid;
  allow update: if request.auth != null && resource.data.owner == request.auth.uid
                && request.resource.data.owner == request.auth.uid;
  allow delete: if request.auth != null && resource.data.owner == request.auth.uid;
}
```
Non c'è `list`, quindi nessuno può elencare le dirette: serve il codice di 10 caratteri. Solo chi l'ha creata può modificarla.

## 2. Sul tablet/PC dell'app
Menu → scheda **Diretta TV** (serve aver fatto l'accesso all'account) → spunta **Trasmetti la partita in diretta** → **Copia link**.
Il link ha la forma `https://…/overlay.html?c=CODICE`. Se lo vedi in giro e non vuoi più condividerlo: **Nuovo link**.

## 3. In OBS
1. Sorgenti → **+** → **Browser**.
2. URL: il link copiato. Larghezza **1920**, altezza **1080**.
3. Lascia vuoto il CSS personalizzato (lo sfondo è già trasparente). Metti la sorgente sopra il video.
4. Se non vedi nulla: apri il link in un browser; deve scrivere "In attesa della partita…" finché non avvii una partita.

Parametri opzionali da aggiungere al link: `&nobug=1` (niente tabellone), `&nobox=1` (niente tabella), `&nolt=1` (niente giocatore in evidenza), `&notoast=1` (niente "+3"). Per provare la grafica senza partita: `overlay.html?demo=1`.

## 4. Durante la partita
- Il **giocatore in evidenza** compare per 12 secondi per chi ha appena fatto un'azione (canestro, rimbalzo, fallo…). 
- Per fissarlo: seleziona il giocatore → **📺 Mostra in diretta** (di nuovo per toglierlo).
- Il tempo scorre in modo fluido da solo; l'app lo riallinea a ogni azione.
- A fine partita la grafica si svuota da sola. Il tablet deve restare online durante la diretta.
