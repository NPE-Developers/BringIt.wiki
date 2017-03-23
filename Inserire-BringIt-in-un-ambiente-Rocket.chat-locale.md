# Come inserire BringIt in un ambiente Rocket.chat locale
**1.** Creare una struttura delle cartelle come segue
```
|- Rocket.chat
|    |- Codice sorgente Rocket.chat, clonato dalla repo
|- BringIt
     |- Codice sorgente BringIt, clonato dalla repo 
```
N.B. Le cartelle devono essere esattamente figlie della stessa cartella, e in particolare la cartella che contiene il codice sorgente di bringit deve chiamarsi **esattamente** `bringit` (_case insensitive_).

**2.** Creare una variabile d'ambiente dal nome `METEOR_PACKAGE_DIRS` che punta alla cartella che contiene le cartelle sopra citate (`BringIt`e `Rocket.chat`).

**3.** Recarsi nella cartella di Rocket.chat, aprire un terminale e digitare `meteor add bringit`.
**4.** Una volta aggiunto il pacchetto, se tutto funziona correttamente, apparirà la scritta: 
```
Changes to your project's package version selections:

bringit  added, version x.y.z
```
**4.** Per avviare Rocket.chat eseguire i comandi `meteor reset` e dunque `meteor`