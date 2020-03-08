Abbandoniamo un momento la programmazione C# e ci dedichiamo alla programmazione JavaScript (JS).
Esistono diversi tutorial sul linguaggio, per il momento ci dedichiamo a quanto segue:
* creazione di app mobile ibrida con framework Onsen e IDE Monaca
* approccio "frontend - backend" con framework dedicati: caso Vue

### Informazioni fondamentali su JavaScript e strumenti di sviluppo
Per essere sicuri di essere allineati riporto di seguito alcuni aspetti del linguaggio e della programmazione JS che dobbiamo condividere per lavorare:
1. scegliere un editor di testo (es. VSCode)
2. creare un file HTML5 di base (es. emmet con V SCode: https://docs.emmet.io/cheat-sheet/)
3. utilizzare un contenitore div
4. inserire codice JS e legarne l'esecuzione al verificarsi di un evento del ciclo di vita della pagina HTML
4. utilizzandpo JS:
   * accedere a un elemento del DOM (Documenti Object Model)
   * modificare alcune proprietà dell'elemento selezionato
   * accedere a una proprietà di un gruppo di tag (uso di forEach)
6. minimo accesso alla console e al debugger del browser (F12) e controllo elementi del DOM 

Questi elementi sono contenuti nel video **js1.mp4** allegato al repository (pagina principale degli appunti).

Inoltre servirà anche conoscere:
1. uso delle variabili e ambito di visibilità
2. uso degli oggetti JSON
3. array di oggetti JSON:
   * creazione
   * lettura
   * aggiornamento
   * cancellazione

Questo secondo gruppo di elementi è contenuto nel seguente video:


## Creazione di app mobile ibrida con framework Onsen e IDE Monaca
Lo scopo è creare una applicazione ibrida utilizzando HTML5, CSS e JS. Esistono ovviamente diverse soluzioni (una rapida ricerca su Internet darà la dimensione delle alternative che abbiamo). La ragione della scelta fatta  dovuta a quanto segue:
1. non è necessario installare nulla
2. abbiamo un ambiente online che permette, partendo dal file che possiamo sviluppare in locale, di generare un APK che può essere installato e scaricato sul proprio smartphone.

Nel seguito consideriamo (per il momento) solo il caso di Android, appena possibile vedremo anche come risolvere lo sviluppo di app iOS.
Utilizzando il browser Chrome collegarsi al portale monaca.io.
Creare una account gratuito (non prova di 14 giorni) e creare un nuovo progetto JavaScript vuoto (useremo i web component). Selezionato il progetto selezionare la voce "Open in Cloud IDE". Ci troveremo di fronte al file index.html. Tutto lo sviluppo può essere fatto in questa posizione (a destra dell'editor avremo una anteprima della app che stiamo sviluppando) oppure utilizzare VS2019/VScode o altro editor che soddisfi le nostre preferenze.
Suggerisco di usare il seguente contenuto del file index.html per partire:
```
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" href="https://unpkg.com/onsenui/css/onsenui.css">
  <link rel="stylesheet" href="https://unpkg.com/onsenui/css/onsen-css-components.min.css">
  <script src="https://unpkg.com/onsenui/js/onsenui.min.js"></script>

</head>
<body>
  
<script>
  ons.notification.alert("Funziona!");
</script>
</body>
</html>
```

Vedremo i seguenti aspetti:
1. il ciclo di vita della pagina
2. menu
3. definizione di pagine (su singolo e file multipli)
4. come interagire con alcune risorse hardware del device di destinazione utilizzando i plugin Cordova

### Il ciclo di vita della pagina
Per il momento possiamo collegarci a https://onsen.io/ e navigare nella sezione API->JavaScript (Web Components) che raccoglie i controlli che possono essere usati e testati sia online che nella applicazione di esempio indicata prima, utilizzando ad esempio VSCode e il proprio browser predefinito.
Ad esempio, il codice seguente:

```
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" href="https://unpkg.com/onsenui/css/onsenui.css">
  <link rel="stylesheet" href="https://unpkg.com/onsenui/css/onsen-css-components.min.css">
  <script src="https://unpkg.com/onsenui/js/onsenui.min.js"></script>

</head>
<body>
<img src = "prova.png">
<a href="https://www.google.com"/>clicca</a>
<ons-list-title>Nome lista</ons-list-title>
<ons-list>
  <ons-list-item>Elemento 1</ons-list-item>
  <ons-list-item>Elemento 2</ons-list-item>
  <ons-list-item>Elemento 3</ons-list-item>
</ons-list>
<script>
  document.addEventListener('DOMContentLoaded', function() {
    console.log("DOMContentLoaded");
  });
  window.addEventListener('load', function() {
    console.log("load");
  });
  window.addEventListener('unload', function() {
    console.log("unload");
  });
  
</script>
</body>
</html>
```
Il realtà l'unico elemento proprio di Onsen in questo esempio è:
```
<ons-list-title>Nome lista</ons-list-title>
<ons-list>
  <ons-list-item>Elemento 1</ons-list-item>
  <ons-list-item>Elemento 2</ons-list-item>
  <ons-list-item>Elemento 3</ons-list-item>
</ons-list>
```
L'inserimento dell'immagine (`<img>`) e del link (`<a>`) servono per mettere in evidenza il funzionamento degli eventi legati al ciclo di vita della pagina HTML  e agli eventi che JS permette di intercettare.
Esistono molti più eventi di quelli indicati e alcuni sono propri di un browser, ma almeno per iniziare possiamo considerare quelli indicati:
* `DOMContentLoaded`: attivato quando il DOM è completo (ad esempio le immagini caricate nei tag img non sono state ancora caricate). Diciamo che sono caricati i "contenitori" delle risorse che poi dovranno ancora essere caricate (ecco perchè se la connessione è lenta si vede caricare "lo spazio" che poi occuperà l'immagine e solo in un secondo momento si vedrà l'immagine)
* `load`: attivato quando le risorse sono state caricate (i tag erano già presenti ma le immagini e le altre risorse non erano ancora caricate)
* `unload`: attivato quando esco dalla pagina (ad esempio utilizzando un link). Questo evento non può bloccare la navigazione ma se vogliamo chiedere "sei sicuro di uscire" o simili possiamo utilizzare l'evento `beforeunload`

### Menu
### Definizione di pagine (su singolo e file multipli)
### Come interagire con alcune risorse hardware del device di destinazione utilizzando i plugin Cordova
## Approccio "frontend - backend" con framework dedicati: caso Vue