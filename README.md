# Cranky Stacks

Gioco per cellulare: una gru pazza fa dondolare un container con la faccia, tu tocchi lo schermo per sganciarlo e costruisci la torre più alta possibile senza farla crollare. Un solo container perso e il turno finisce.

Funziona come **app installabile (PWA)**: si apre a schermo intero con la schermata di avvio, ha la sua icona e dopo il primo avvio gira anche senza internet.

**Gioca:** https://fedepi8.github.io/GRU/

## File

Tutti i file stanno nella cartella principale (niente sottocartelle), così si caricano facilmente anche dal telefono.

| File | A cosa serve |
|---|---|
| `index.html` | Tutto il gioco: schermata di avvio, grafica, fisica, musica e suoni |
| `manifest.webmanifest` | Nome, icone e colori dell’app installata |
| `sw.js` | Service worker: installazione e gioco offline |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` | Icone dell’app |
| `lilita-one.woff2`, `fredoka.woff2` | Caratteri (licenza SIL Open Font, vedi `FONTS-LICENSE.txt`) |

## Installarlo sul telefono come app

- **iPhone (Safari):** apri il link, tocca **Condividi** e poi **Aggiungi alla schermata Home**.
- **Android (Chrome):** apri il link, tocca **⋮** e poi **Installa app** (o **Aggiungi a schermata Home**).

## Aggiornare il gioco

Se modifichi i file, cambia anche il numero in `sw.js` (`const CACHE = 'cranky-v8'` → `'cranky-v9'`), così i telefoni scaricano la nuova versione invece di quella salvata.

## Come si gioca

- Tocca lo schermo per sganciare il container.
- Se il baricentro esce dall’appoggio la torre crolla; se un container cade, il turno finisce.
- **Perfetto** quando lo centri (il container sorride!): 3 di fila rallentano la gru, 5 di fila stabilizzano la torre.
- **Eventi casuali:** raffica, pioggia o bufera, nebbia, gru difettosa.
- **Container d’oro:** ogni 12 piani; appoggialo per avere 3 container di quiete.
- **Scenari:** Porto al tramonto, Metropoli neon, Porto artico.
- **Lingue:** italiano, inglese, francese, tedesco, spagnolo, cinese e arabo.
