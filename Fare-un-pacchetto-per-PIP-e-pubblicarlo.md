# Fare un pacchetto per PIP e pubblicarlo

## 1. Scaricare una zip qualunque

Andate nella repository [DromiPip](https://github.com/DeMENIGECO/DromiPip) e scaricate una zip qualunque.

## 2. Estraiamo.

Estraete la zip scaricata e dovreste trovare i files `__init__.py` e, a seconda del pacchetto, o `main.dr` o `index.dr`.

## 3. Modifichiamo il file principale
Che sia `main.dr` o `index.dr`, modifichiamo quello. Non Modifichiamo `__init__.py`, perché, essendo Python, senza quello Dromi non lo riconoscerebbe. Ricordate che potrete usare le cose base di dromi, perché PIP di Dromi non supporta al momento le dipendenze.

## 4. Comprimiamo in .zip
Nella cartella in cui abbiamo mantenuto `__init__.py` e modificato `main.dr` (o `index.dr`), selezionate tutto il contenuto e comprimetelo in una zip.

Poi rinominate la zip come volete. La raccomandazione è di fare nomi semplici e senza spazi.

## 5. Mettiamolo nel repo
Sempre nel repo [DromiPip](https://github.com/DeMENIGECO/DromiPip), fate una pull request e caricate il file zip fatto.

## 6. Aspettiamo
A seconda dell'ora che avete caricato la zip dovrete aspettare. Il consiglio è di aspettare 1-2 giorni e poi provare ad installarlo.

## 7. Installiamo
Digitate nel terminale:

```Bash
dromi.exe --mdl pip install <nome>
```

>Ricordate di modificare `<nome>` con il nome nella zip, ma togliete la parte .zip, quindi solo il nome, altrimenti PIP cercherà `<nome>.zip.zip`.