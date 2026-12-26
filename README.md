# Scena — disegna, spiega, mima

Gioco a squadre in un solo `index.html`, installabile come PWA. Nessuna build.

## Pubblicare su GitHub Pages
1. Su github.com: **New repository** → nome `scena` → **Public** → Create.
2. Nella pagina del repo: **uploading an existing file** → trascina il **contenuto** di questa cartella (compresa `icons/`) → **Commit changes**.
3. **Settings → Pages** → Source: *Deploy from a branch* → Branch `main`, cartella `/ (root)` → **Save**.
4. Dopo 1-2 minuti il sito è su `https://TUO-UTENTE.github.io/scena/`.

## Installare su iPhone / iPad
Apri il link in Safari → Condividi → **Aggiungi alla schermata Home**.

## Modalità
- **Tabellone** (percorso corto, medio o lungo) oppure **Punti**.

## Modifiche
- Parole: oggetto `WORDS` in `index.html`, formato `"italiano|english"`.
- Dopo aver cambiato i file in cache, aumenta `CACHE` in `sw.js`.
