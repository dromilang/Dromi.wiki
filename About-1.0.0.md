# About 1.0.0

Questa è la prima versione di Dromi. Ecco quello da sapere:

## Visualizza i comandi
Digita nel terminale:

```Bash
dromi.exe
```
e dovrebbe apparire:

```Output
Uso:
 dromi.exe file.dr
 dromi.exe --mdl pip install nome_modulo
 dromi.exe --mdl pip list
 dromi.exe --mdl pip remove nome_modulo

Esempi:
 dromi.exe example.dr
 dromi.exe --mdl pip install windawk
```

---

## Eseguire file
Digiate nel terminale:
```Bash
dromi.exe nomefile.dr
```
---

## Pacchetti

###### Installare
Digitate nel terminale:

```Bash
dromi.exe --mdl pip install nomepacchetto
```

###### Visualizzarli tutti

Digitate nel terminale:
```Bash
dromi.exe --mdl pip list
```
###### Disintallare

Digitate nel terminale::
```Bash
dromi.exe --mdl pip remove nomepachetto
```

###### Usare i moduli installati

ad esempio abbiamo installato `windawk`:

```dromi
from mdl import windawk

windawk.windawk()
```

---


## Moduli Preinstalalti

- windawk
- oTst
