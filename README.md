# Caccia al Tesoro SAM

App Android per organizzare e giocare a una caccia al tesoro di gruppo, realizzata come progetto
d'esame per il corso di Sviluppo Applicazioni Mobili (V. Gervasi, a.a. 2025/26).

[![Architecture diagram of tzsquared/cacciaaltesorosam](https://gitdiagram.com/tzsquared/cacciaaltesorosam/diagram.png)](https://gitdiagram.com/tzsquared/cacciaaltesorosam?utm_source=readme&utm_medium=picture)## Idea del gioco

Un giocatore assume il ruolo di **master**: prepara una caccia visitando fisicamente dei luoghi in
un certo ordine, registrando per ciascuno un indizio vocale la cui soluzione è il luogo successivo.
L'ultimo luogo è il tesoro.

Al momento del gioco, il master condivide la caccia localmente (Bluetooth) con i **player**
fisicamente presenti. Ogni player riceve il primo indizio e si muove per conto proprio: l'app non dà
indicazioni finché non ci si avvicina al luogo giusto, poi fornisce un segnale generico di
prossimità, e infine conferma l'arrivo sbloccando l'indizio successivo. Il gioco termina quando
tutti i player trovano il tesoro o abbandonano.

## Come funziona

![Diagramma del funzionamento di Caccia al Tesoro SAM](docs/diagramma-funzionamento.svg)

1. **Preparazione** — il master crea la caccia: per ogni luogo registra un indizio vocale
   (MediaRecorder, file `.m4a`) e fissa la posizione GPS; spuntando «Tesoro» la caccia si chiude
   e viene salvata in Room (tabelle `caccia` e `luogo`). Da «Le mie partite» si può rigiocare una
   caccia già salvata.
2. **Condivisione** — il telefono del master apre un server Bluetooth RFCOMM e resta visibile per
   120 s; il player sceglie il master dalla lista dei dispositivi trovati e riceve prima il JSON
   della caccia, poi i file audio degli indizi.
3. **Gioco** — per ogni tappa vengono registrati due proximity alert: entro 25 m lo stato passa a
   *VICINO*, entro 10 m il punto è trovato e si sblocca l'indizio successivo.
4. **Risultati** — quando il player trova il tesoro o il tempo scade, invia via Bluetooth nome,
   colore, tempo ed esito; il master li vede in classifica ordinati per tempo.

## Framework Android utilizzati

- **Jetpack Compose** — interfaccia utente
- **Room** — persistenza locale di cacce, luoghi e indizi
- **MediaRecorder / MediaPlayer** — registrazione e riproduzione degli indizi vocali
- **FusedLocationProviderClient** — geolocalizzazione dei luoghi e rilevamento di prossimità
- **Bluetooth (BluetoothAdapter, discovery, socket RFCOMM)** — condivisione locale della caccia tra
  master e player
- **Navigation Compose** — navigazione tra le schermate

## Struttura del progetto

```
app/src/main/java/com/example/cacciaaltesorosam/
├── data/            Entità Room (Game, Location) e modelli di supporto (PuntoTemp)
├── media/            Wrapper per registrazione (record/) e riproduzione (playback/) audio
├── ui/
│   ├── screen/
│   │   ├── master/  Flusso di preparazione caccia (nome, impostazioni, punti, riepilogo, Bluetooth)
│   │   ├── player/   Flusso di gioco lato player
│   │   └── common/   Componenti riusabili (bottoni, top bar, campo di testo, geolocalizzazione)
│   └── theme/        Palette, font e tema visivo 8-bit
└── MainActivity.kt
```

## APP FINITA

## License

Copyright © 2026 Mattia Mazza.

This repository is publicly available for viewing and educational,
academic, and portfolio purposes.

The source code may not be copied, modified, redistributed,
sublicensed, or incorporated into other projects without prior
written permission.

Third-party libraries and dependencies remain subject to their
respective licenses.
