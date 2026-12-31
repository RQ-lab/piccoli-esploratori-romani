# Piccoli esploratori

Tour interattivi per bambini nelle città d'arte, da usare sul telefono durante la visita.

Sito: https://rq-lab.github.io/piccoli-esploratori-romani/

## Come è organizzato

- `index.html`: pagina principale con la mappa d'Italia, le città, il passaporto con i timbri e il pulsante "Sorprendimi".
- `luoghi.json`: l'elenco delle città e dei tour. La pagina principale lo legge ogni volta che si apre.
- `roma.html`: la pagina con tutti i tour di Roma.
- Una pagina per ogni tour: i tour di Roma (`colosseo.html`, `pantheon.html`, ...), `firenze.html`, `uffizi.html`, `ercolano.html`.
- `lib/tesseract/`: i file per leggere i cartelli con la fotocamera (usati dal tour di Ercolano).
- `foto/`: le foto caricate dal telefono, se si usa la funzione di caricamento.

Tutte le pagine hanno in alto la stessa barra: il pulsante **Inizio** riporta alla pagina principale, al centro c'è il percorso (per esempio Roma › Colosseo, Firenze › Uffizi) e a destra il pulsante **GPS**. Nei tour il GPS mostra il pallino azzurro sulla mappa delle tappe, in cima a ogni tappa; nella pagina principale e in quella di Roma indica la città o il tour più vicino.

## Aggiungere una nuova città

1. Pubblicare la pagina del nuovo tour (per esempio `pompei.html`).
2. In `luoghi.json` aggiungere un elemento alla lista `luoghi` con:
   - `id`, `nome`, `regione`
   - `lat` e `lon` della città, per il segnaposto sulla mappa
   - `colore` della città, `pagina` da aprire e testo del pulsante `entra`
   - `mascotte` con `nome`, `chi` e il disegno `svg`
   - `teaser`, una frase di presentazione
   - `tour`: un elenco con `titolo`, `pagina`, `chiave` (la chiave dei progressi salvati dal tour) e numero di `tappe`

La pagina principale mostrerà da sola il nuovo segnaposto, la scheda della città e il nuovo timbro nel passaporto.

Figurine, medaglie e foto restano salvate solo sul telefono che le ha conquistate.
