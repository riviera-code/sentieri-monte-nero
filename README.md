# Sentieri Monte Nero

Mappa da portare in giro dei sentieri e-bike/MTB di Monte Nero e dintorni (Bordighera, Sasso, Seborga, Ospedaletti, Sanremo).

**Apri la mappa:** https://riviera-code.github.io/sentieri-monte-nero/

## Cosa fa

- **41 sentieri** sulla vista satellite (di partenza; topografica e stradale dal pulsante dei livelli), con inizio (pallino pieno) e fine (pallino vuoto).
- **La tua posizione** (pulsante in alto a destra): punto blu con precisione e direzione di marcia.
  - Primo tocco: ti trova e ti segue. Se sposti la mappa a mano smette di seguirti; tocca di nuovo per ricentrare. Terzo tocco: spegne il GPS.
  - In alto ti dice su quale sentiero sei, quanto hai fatto e quanto manca, oppure qual è il sentiero più vicino e a che distanza.
  - Lo schermo resta acceso mentre il GPS è attivo, dove il telefono lo permette.
  - La posizione resta sul telefono, non viene inviata a nessuno.
- **Elenco sentieri** (pannello in basso): ordinati dal più vicino quando il GPS è attivo. Tocca un sentiero per inquadrarlo; l'occhio lo mostra o nasconde.
- **Confini comunali** (linea grigia tratto-punto, con il nome del comune al centro e, avvicinando la mappa, in piccolo lungo il confine da entrambi i lati): si accendono e spengono dal pulsante dei livelli in basso a destra. Fonte: OpenStreetMap.
- **Ipotesi di tracciato** (linee sottili a puntini con una lettera; all'apertura sono spente, si accendono dal pulsante dei livelli o con l'occhio in fondo alla scheda Sentieri): 4 discese possibili sul versante tra la dorsale di Colla di Montenero e il giro del 01.12.26, calcolate dal modello del terreno della Regione Liguria (DTM 5 m, ed. 2023). Non sono sentieri esistenti: vanno verificate sul posto.
- **Nascondi** dal fumetto di ogni sentiero, giro o ipotesi; si rimostra dall'elenco con l'occhio.
- **Coordinate**: tasto destro sul computer, o pressione lunga sul telefono, su un punto della mappa: compaiono latitudine e longitudine con il pulsante **Copia** e il link a Google Maps.
- **+ e −** in basso a sinistra per ingrandire e rimpicciolire.
- **Scarica GPX** e **Apri su komoot** dal fumetto di ogni sentiero.
- **Funziona senza segnale**: il pulsante con la freccia in giù salva sul telefono la mappa topografica della zona (circa 30 MB, meglio col Wi-Fi). Anche i riquadri già visti restano salvati.

## Giri completati

Scheda **Giri** nel pannello in basso: le uscite registrate, con data, orari, km, dislivello e tempo in movimento. Sulla mappa sono tratteggiate e stanno sotto i sentieri. All'apertura sono nascoste: le accendi con l'occhio. Non contano per "Sei su…".

- 01.12.26 · **Ospedaletti - Monte Nero - Vallebona**: 33,9 km, ↑ 1146 m.
- 23.11.26 · **Monte Carparo - Bordighera**: 40,9 km, ↑ 1499 m.
- 21.11.26 · **Monte Nero - Giro del Sabato**: 24,8 km, ↑ 840 m ([komoot](https://www.komoot.com/tour/3401889958)).

## Note e foto dei sopralluoghi

Sono **pubbliche**: chiunque apre la mappa le vede (segnaposto con icona, scheda *Note* nel pannello in basso). Solo chi ha collegato una chiave GitHub può aggiungerle.

- **Pulsante verde con la fotocamera**: nuova nota nel punto in cui sei (posizione GPS). Oppure tieni premuto un punto della mappa (o tasto destro) e scegli **Nuova nota qui**.
- Tipo (Nota, Problema, Bivio, Acqua, Panorama, Da sistemare), testo e foto (scattate al momento o dalla galleria). Le foto vengono ridimensionate (max 1600 px) prima del caricamento.
- **Senza segnale**: la nota si salva sul telefono e si carica da sola sul sito appena torna la rete (⏳ = da caricare).
- Dal fumetto: **Modifica**, **Sposta** (trascina il segnaposto), **Portami qui** (navigazione con Google Maps).
- **Esporta punti GPX**: tutte le note come waypoint, per altre app.

### Collegare GitHub (una volta per telefono)

1. Su GitHub: *Settings → Developer settings → Fine-grained tokens → Generate new token*.
2. *Repository access* → solo **sentieri-monte-nero**; *Permissions* → **Contents: Read and write**.
3. Nell'app: scheda *Note* → **Collega GitHub** → incolla la chiave. Resta salvata solo su quel telefono; *Scollega* la toglie.

Ogni caricamento è un commit nella cartella `sopralluoghi/` (`notes.json` + `foto/`). Il sito pubblico si aggiorna dopo circa un minuto.

## Installarla sul telefono

- **iPhone (Safari):** Condividi → *Aggiungi alla schermata Home*.
- **Android (Chrome):** menu ⋮ → *Installa app* / *Aggiungi a schermata Home*.

Si apre a tutto schermo come un'app e funziona anche offline.

## File

- `index.html`, `app.js`, `notes.js`, `style.css`: l'app (Leaflet 1.9.4 in `vendor/`).
- `sopralluoghi/`: note e foto caricate dall'app (si crea al primo caricamento).
- `tracks.json`: le tracce usate dalla mappa.
- `ipotesi.json`, `gpx/ipotesi/`: ipotesi di tracciato dallo studio del terreno.
- `confini.json`: confini dei comuni della zona (OpenStreetMap, semplificati).
- `rides.json`: i giri completati (traccia semplificata e statistiche).
- `gpx/`: le tracce in GPX; `gpx/giri/` i giri completi.
- `sw.js`, `manifest.webmanifest`: funzionamento offline e installazione.

Mappe: © OpenTopoMap, © OpenStreetMap, © Esri. Confini comunali: © OpenStreetMap (ODbL). Modello del terreno: Regione Liguria (CC BY 4.0). Tracce: rilievi personali, komoot, Trailforks e Rete Escursionistica Ligure (Regione Liguria).
