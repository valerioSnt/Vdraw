# Vdraw

App web per ricalcare: sovrappone un'immagine al foglio inquadrato dalla fotocamera.
Funziona come una vera app: si installa sulla schermata Home, si apre a tutto schermo e va anche offline.

## Pubblicare su GitHub Pages

1. Crea un repository su GitHub (ad esempio `vdraw`), pubblico.
2. Carica **tutti** i file di questa cartella nella radice del repository (`index.html`, `sw.js`, `manifest.webmanifest`, `.nojekyll` e la cartella `icons`).
   Da browser: **Add file → Upload files**, trascina il contenuto della cartella e conferma con **Commit changes**.
3. Vai in **Settings → Pages**. In *Build and deployment* scegli **Deploy from a branch**, branch **main**, cartella **/ (root)**, poi **Save**.
4. Dopo uno o due minuti l'app è online su `https://TUO-UTENTE.github.io/vdraw/`.

La fotocamera funziona solo su HTTPS, che GitHub Pages fornisce di serie.

## Installarla come app

- **Android (Chrome):** apri il link, tocca il pulsante ⤓ in alto oppure il menu ⋮ → *Installa app*.
- **iPhone/iPad (Safari):** apri il link, tocca **Condividi** → **Aggiungi alla schermata Home**.
- **Computer (Chrome/Edge):** icona di installazione nella barra degli indirizzi.

## Aggiornare l'app

Dopo aver modificato un file, apri `sw.js` e cambia `const VERSION = 'v1';` in `'v2'` (poi `'v3'`, ecc.).
Alla riapertura successiva gli utenti ricevono la nuova versione.

## Struttura

```
index.html              app (interfaccia e logica)
manifest.webmanifest    nome, colori e icone per l'installazione
sw.js                   cache per uso offline
.nojekyll               dice a GitHub Pages di servire i file così come sono
icons/                  icone dell'app
```

## Note

- Immagine e impostazioni restano sul dispositivo (IndexedDB e localStorage), niente viene inviato altrove.
- Per provarla in locale: `python3 -m http.server 8000` nella cartella, poi apri `http://localhost:8000`.
