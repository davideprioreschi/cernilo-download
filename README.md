<img src="img/logo.svg" width="96" alt="">

# Cernilo

Cernilo mette in ordine una cartella piena di foto, video, musica e documenti accumulati negli anni, e trova i doppioni.

È un programma per Windows fatto di un solo file. Non si installa: lo scarichi, lo apri e funziona, anche da una chiavetta.

**[Scarica Cernilo.exe](https://github.com/davideprioreschi/cernilo-download/releases/latest)**

![La prima schermata](img/benvenuto.png)

## A cosa serve

Le cartelle delle foto finiscono quasi sempre così: la stessa immagine salvata tre volte, la versione ridotta arrivata su WhatsApp, file HEIC del telefono che il computer apre male, video girati di lato, PDF e musica mescolati al resto.

Cernilo crea una cartella per ogni tipo di file (Foto, Video, Musica, Audio, Documenti, Archivi, Programmi, Altro) e ci sposta dentro i file, mantenendo le sottocartelle che avevi. Se avevi `Vacanze al lago` con foto e video, dopo trovi `Foto\Vacanze al lago` e `Video\Vacanze al lago`.

## Il backup

Se lasci acceso il backup (lo è di partenza), prima di toccare qualcosa Cernilo copia l'intera cartella e rilegge ogni copia per controllare che sia identica all'originale. Se anche un solo file non si riesce a copiare, si ferma e non modifica niente. Se non ti serve, o hai già una copia tua, lo puoi spegnere.

Il programma non cancella file. Quelli che elimini finiscono nella sottocartella `Eliminati`, da dove puoi recuperarli, e l'ultimo riordino si può annullare.

![La cartella scelta, con il conteggio dei file](img/cartella.png)

## I doppioni

Le copie identiche vengono riconosciute byte per byte. Le foto e i video vengono confrontati anche per somiglianza, quindi saltano fuori la versione rimpicciolita, quella ricompressa e quella ruotata.

All'inizio sono tutte tenute. Per eliminarne una premi il pulsante col cestino, e con "Riprendi" torni indietro. Toccando una foto la vedi grande, senza cambiare niente. Le copie si aprono affiancate a tutto schermo; "Mostra menu e gruppi" riporta la barra laterale e l'elenco dei gruppi.

![Tre copie della stessa foto a confronto](img/duplicati.png)

Prima di confermare puoi scorrere tutti i file, cercarli per nome, filtrarli per tipo, eliminarli o ruotarli a mano.

![L'elenco di tutti i file](img/tutti-i-file.png)

## Il riordino

Il riepilogo mostra come diventerà la cartella. Finché non premi "Riordina la cartella" non cambia nulla.

![Il riepilogo prima del riordino](img/riepilogo.png)

Durante il riordino Cernilo, se vuoi, converte le foto HEIC in PNG e raddrizza le immagini usando l'orientamento registrato dalla fotocamera. Gli originali restano in `Eliminati`.

## Come si usa

1. Scarica `Cernilo.exe` dall'ultima [release](https://github.com/davideprioreschi/cernilo-download/releases/latest) e mettilo dove vuoi, per esempio sul Desktop.
2. Aprilo e scegli la cartella. La prima volta prova con una cartella piccola.
3. Scegli se fare il backup, poi premi "Fai il backup e analizza" (oppure "Analizza la cartella").
4. Controlla i doppioni, poi il riepilogo.
5. Premi "Riordina la cartella".

Il programma non ha una firma digitale, quindi al primo avvio Windows può mostrare l'avviso di SmartScreen. In quel caso: "Ulteriori informazioni", poi "Esegui comunque".

## La prima volta

Al primo avvio parte una guida di sette schermate. In alcune si prova direttamente: eliminare una copia col cestino, riprenderla, simulare il riordino. La puoi saltare e riaprire quando vuoi da Impostazioni.

![Una schermata della guida](img/tutorial.png)

## Aggiornamenti

A ogni avvio Cernilo controlla se qui c'è una versione più nuova. Se c'è la scarica, verifica che il file sia integro e si riapre aggiornato. Non lo fa mentre stai lavorando su una cartella. Se la versione nuova non parte, per esempio perché la blocca l'antivirus, resta quella di prima. Dopo un aggiornamento ti mostra cosa è cambiato. Il controllo si può avviare anche a mano da Impostazioni.

Se hai una versione fino alla 1.0.4 e il controllo dice "Non riesco a collegarmi", scarica una volta `Cernilo.exe` dall'ultima release e sostituisci il vecchio.

Il tema segue quello di Windows; puoi fissarlo chiaro o scuro, scegliere il colore del programma e ingrandire le scritte.

![Impostazioni con il tema scuro](img/impostazioni-scuro.png)

## Cosa serve

- Windows 10 o 11 con WebView2 (su Windows 11 c'è già).
- Se fai il backup, spazio libero pari alla dimensione della cartella. Può stare anche su un altro disco.

L'analisi avviene sul tuo computer: i file non vengono inviati da nessuna parte. L'unico collegamento a internet è quello verso GitHub per gli aggiornamenti.

## Limiti da conoscere

- Musica, audio, documenti e file RAW sono considerati doppioni solo se identici.
- La somiglianza non è infallibile. Guarda i gruppi prima di confermarli tutti insieme, soprattutto con "Anche simili" e con le foto di documenti.
- Una foto storta che non porta l'informazione sull'orientamento va ruotata a mano.
- Non usarlo su cartelle di programmi o di progetti: separare i file per tipo li romperebbe.
