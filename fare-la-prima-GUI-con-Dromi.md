# fare la prima GUI con Dromi

>Assicurati di aver installato Dromi

Crea un file `test.dr` e mettici dentro:
```dromi
set_window_size(600,400)
set_window_title("Prova Interfaccia")
h1("Benvenuto in Dromi GUI")
h2("Test sottotitolo")
p("Questa è una label normale")
button("Cliccami")
dr.init()
```
dopodiché, apri il terminale nella cartella di `test.dr`, e digita:

```bash
dromi.exe test.dr
```

> È possibile configurare Windows in modo che apra sempre i file `.dr` con Dromi.  
> Cliccate sul file, premete il tasto destro, poi **Apri con > Scegli un'altra app > Scegli un'app nel PC**.  
> Selezionate il percorso `C:\Users\<tuoutente>\AppData\Local\Dromi\<versione-installata>`, quindi scegliete `dromi.exe` e impostate **Sempre**.  
>
> Nel percorso `C:\Users\<tuoutente>\AppData\Local\Dromi\<versione-installata>` sostituite:
> - `<tuoutente>` con il nome della vostra cartella utente  
> - `<versione-installata>` con la versione installata  
>
> Se la patch è `0`, non viene inclusa nella cartella: ad esempio `1.0.0` diventa `1.0`.  
> *(Dromi segue lo standard MAJOR.MINOR.PATCH)*


Dovreste vedere la GUI:

<img width="748" height="535" alt="image" src="https://github.com/user-attachments/assets/2a51d998-ee04-4329-a463-cc39acc52d5b" />


