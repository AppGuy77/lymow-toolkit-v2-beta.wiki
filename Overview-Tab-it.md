🌐 [🇬🇧 English](Overview-Tab) · [🇳🇱 Nederlands](Overview-Tab-nl) · [🇩🇪 Deutsch](Overview-Tab-de) · [🇫🇷 Français](Overview-Tab-fr) · [🇪🇸 Español](Overview-Tab-es) · [🇩🇰 Dansk](Overview-Tab-da) · [🇫🇮 Suomi](Overview-Tab-fi) · [🇸🇪 Svenska](Overview-Tab-sv) · [🇨🇿 Čeština](Overview-Tab-cs) · [🇸🇰 Slovenčina](Overview-Tab-sk) · [🇭🇺 Magyar](Overview-Tab-hu) · [🇪🇪 Eesti](Overview-Tab-et) · [🇱🇻 Latviešu](Overview-Tab-lv) · [🇱🇹 Lietuvių](Overview-Tab-lt) · **🇮🇹 Italiano** · [🇵🇹 Português](Overview-Tab-pt)

# 📊 Scheda Panoramica

La tua schermata principale: stato in tempo reale, la mappa e i comandi che muovono davvero il robot.

> **Due etichette usate in tutto questo wiki**
> ✅ **Anche nell'app ufficiale** — modifica un'impostazione reale sul robot o sul tuo account, quindi
> anche l'app ufficiale Lymow la vede.
> 🧰 **Solo Toolkit** — l'app ufficiale non può farlo. Agisce comunque sul tuo robot vero, ma
> solo mentre il Toolkit è in esecuzione.

## Barra di stato 🧰

Una barra compatta in alto, che compare anche sopra la telecamera a schermo intero e sopra la mappa:

- **Segnaposto di precisione RTK** — verde = Fisso (precisione centimetrica), arancione = Float (approssimata), rosso = nessuna posizione — con il valore dal vivo, per es. ±0,02 m. Il colore è il verdetto del Toolkit da due letture, l'indicatore di posizionamento del robot e lo stato recente del ricevitore RTK stesso; quando non concordano, il testo al passaggio del mouse sul segnaposto dice quale ha deciso.
- Indicatore e percentuale della **batteria**.
- Parola di **stato** — In taglio, In pausa, Rientro alla base, In carica, Errore e così via.
- Icone **Wi-Fi** e **4G** — quale collegamento sta usando davvero il robot.

Le schede di stato sotto la mappa mostrano le stesse cose per esteso. La scheda **Stato** contiene il
pulsante rotondo 💡 della luce, lo stesso della telecamera (acceso = luce accesa, scuro = spenta, tratteggiato = il robot
non ha ancora riferito lo stato della luce); toccalo per cambiare la luce, e vedi la **[scheda Controllo remoto](Remote-Tab-it)**
per come il Toolkit la conferma con il robot. **WiFi / 4G** è una sola scheda: prima la riga WiFi,
sotto quella 4G.
- **% di avanzamento** del taglio in corso.
- **📡 velocità del collegamento** — bit al secondo in tempo reale sul collegamento radio RTK.

Se la connessione al cloud Lymow non è in salute, l'intestazione lo dice con onestà —
«riconnessione in corso…», oppure «un'altra app sta usando questo account» quando qualcos'altro si è preso
l'unica connessione consentita al tuo account (vedi **[Risoluzione dei problemi](Troubleshooting-it)**).

## La mappa 🧰

Le tue zone RTK reali, disegnate sopra le immagini satellitari o la mappa stradale.

- **Satellite** e **Mappa stradale** si attivano in modo indipendente. Spegnili **entrambi** per nascondere
  del tutto lo sfondo e mostrare solo le tue zone — completamente offline, e molto più pulito su una
  connessione lenta. La stessa scelta vale per la mini-mappa nelle viste della telecamera.
- **🔓 Blocca / allinea immagini** — le foto satellitari sono di solito spostate di qualche metro. Sblocca,
  **trascina la foto** finché non coincide con le tue zone reali, poi bloccala di nuovo. **Le tue zone
  non si spostano mai — solo l'immagine di sfondo**. L'allineamento è **un'unica impostazione per posizione**:
  tutti i robot di quel giardino, ogni browser, le mini-mappe delle telecamere e il link per il telefono usano lo stesso
  (un robot senza posizione assegnata condivide un allineamento per l'intero account).
- Il robot, la base e la stazione base RTK sono disegnati **in dimensione reale** (il robot è largo
  56 cm) e restano correttamente proporzionati mentre ingrandisci. Il robot scivola in modo fluido tra un
  aggiornamento GPS e l'altro invece di saltare.
- **📷 Icona telecamera** (in alto a destra) apre la vista dal vivo senza uscire dalla mappa. La telecamera non è più solo di visualizzazione: **Riprendi / Pausa**, **Alla base** (che diventa **⚠ Cancella errore** in caso di errore) e **Annulla attività** si trovano proprio sull'immagine, così puoi agire su ciò che vedi — cancellare un errore, mandare alla base, annullare — senza chiudere la telecamera. Un banner ti avvisa se il robot si è fermato per un errore. Un interruttore **Tieni la telecamera accesa** (nella finestra pop-up e nella sua schermata a schermo intero) mantiene attiva la vista dal vivo quando fai clic su un'altra finestra o la riduci a icona, invece di fermarsi per risparmiare dati — riguarda solo questa telecamera, mai il controllo remoto, e con il 4G continua a usare dati cellulari mentre la finestra è nascosta.
- **🎯 Centra sul robot** (subito sotto l'icona della telecamera) porta la mappa sul robot e ingrandisce
  su di lui — per quando ti sei spostato a guardare tutta la proprietà, o sei dentro una zona
  e non trovi la macchina. In modalità flotta, con più robot sulla stessa mappa, apre un elenco per farti scegliere su quale robot centrare; un robot che non ha ancora comunicato una posizione in tempo reale viene mostrato ma in grigio. Muove solo la mappa: il robot non viene toccato, e i tuoi overlay e
  l'allineamento delle immagini restano com'erano. Ingrandisce **soltanto**, quindi toccarlo quando sei già
  vicino ricentra senza riportarti indietro, e dopo non continua a seguirlo.

### Overlay della mappa

### Il selettore del robot

Il menu a tendina in alto sceglie quale robot sta controllando il Toolkit — ogni scheda lo segue. La
parola dopo il nome è la raggiungibilità di quel robot. Dalla **v1.48.2** viene ricontrollata mentre usi il
Toolkit, e finché sei connesso deriva dai dati che arrivano davvero da quel robot; prima
veniva letta una sola volta all'avvio e mai più, quindi un robot che in quel momento dormiva poteva
risultare **(offline)** per tutta la durata del Toolkit, con i suoi dati in tempo reale sullo schermo. Se lo stato
non può essere confermato, viene mostrato solo il nome anziché una parola che non si può garantire.

Una fila di interruttori controlla cosa viene disegnato sopra. Ognuno ricorda se l'hai lasciato attivo.

| Overlay | Cosa mostra |
|---|---|
| **Tagliato** | L'area effettivamente tagliata, così come la riporta il robot stesso — tratti mancati inclusi |
| **🛰 Mappa di calore precisione** | Quanto è buona la posizione GPS/RTK sulla tua proprietà |
| **📡 Mappa di calore collegamento** | Quanto è sano il collegamento radio stazione base RTK ↔ robot in ogni punto |
| **🌱 Freschezza** | Ogni zona colorata in base a quanto tempo è passato dall'ultimo taglio completo |
| **📍 Marcatura su errore** | Colloca un marcatore nel punto in cui un robot ha incontrato un codice di guasto da lei scelto — nell'intera flotta |

**Mappa di calore precisione** e **Mappa di calore collegamento** hanno una pagina tutta loro:
**[Mappe di calore RTK e collegamento](RTK-and-Link-Heat-Maps-it)**. La **Freschezza** è spiegata in
**[Calendario e programmazione](Calendar-and-Scheduling-it)**.

### L'overlay Tagliato nel dettaglio

È quello che ti mostra **le strisce saltate e le sovrapposizioni**.

- Colora **il terreno che il robot dichiara di aver tagliato** — non una stima, e non una sottile scia di
  punti campionati. Usa il resoconto dell'area tagliata fatto dal robot stesso, la stessa cosa che disegna l'app
  Lymow, e include le **chiazze non tagliate rimaste dentro una zona**, che restano visibili
  così vedi esattamente cosa è stato saltato.
- **Si aggiorna mentre il taglio è ancora in corso**, così puoi guardare il prato riempirsi invece di
  aspettare la fine del taglio.
- Solo dove il robot taglia davvero (dentro le tue zone), in **blu** dove sta attraversando un
  corridoio, e **mai** dentro le aree vietate o in campo aperto.
- **La colorazione mostra solo ciò che il tuo robot ha riportato di aver tagliato.** Fino alla v1.48.1 una zona veniva
  riempita per intero nel momento in cui il robot diceva di averla finita — il che copriva terreno che il robot non aveva mai raggiunto:
  attorno agli ostacoli, strisce saltate, angoli in cui non riusciva a entrare. Dalla **v1.48.2** quel
  riempimento dell'intera zona non c'è più, quindi una zona finita può mostrare buchi reali. È voluto: un buco sulla
  mappa è un buco sul prato. Vale allo stesso modo per i tagli normali e per quelli incrociati.
- Mostra la **sessione di taglio in corso**, e sopravvive a pause e ricariche a metà taglio.
- **Dalla v1.47 un nuovo taglio cancella la colorazione solo per le zone che quel taglio taglierà davvero** —
  che venga dal Toolkit, dall'app ufficiale o da una programmazione. Taglia il davanti e il retro
  resta esattamente come l'hai lasciato. Prima della v1.47, qualsiasi taglio cancellava l'intera mappa di quel robot.
- **La passata incrociata di un taglio incrociato viene colorata con un colore tutto suo** (arancione per impostazione predefinita), sopra la
  prima passata, così una striscia che non ha ancora raggiunto risulta comunque tagliata sotto e si distingue.
  Il colore e la sua trasparenza si impostano accanto alla casella **Taglio incrociato** — vedi
  [Impostazioni di taglio](Cutting-Settings-Explained-it). Entrambi i colori restano sulla mappa dopo il taglio,
  anche dopo un annullamento e un rientro alla base.
- Il **campione di colore** accanto all'interruttore è il quadratino che mostra il colore scelto per la colorazione;
  cliccalo per cambiarlo. La tua scelta viene salvata per tutti i browser.
- Il **pulsante 🗑️** cancella la colorazione a mano. Quella cancellazione è **permanente** — non
  ricompare più tardi, e sopravvive ai riavvii — finché non tagli di nuovo.
- Spegnere l'interruttore **nasconde soltanto** la colorazione. La registrazione continua in sottofondo.
- Conservata **per ogni robot**, e sopravvive a spostamenti, zoom, riconnessioni, riavvii dell'app e cambio
  di robot.

**Tagli avviati dall'app ufficiale Lymow.** Quando un taglio viene avviato dall'app ufficiale — o da una
programmazione impostata al suo interno — il robot non dice mai al Toolkit quali zone coprirà quel taglio; riporta
solo le zone man mano che le finisce. I tagli avviati dal Toolkit non ne risentono. In pratica: se un
taglio avviato dall'app viene annullato a metà, il Toolkit non può sapere a quale zona appartiene quella colorazione
parziale, quindi viene cancellata all'avvio del taglio successivo invece di essere conservata. Le zone che vengono finite sono registrate
correttamente in entrambi i casi.

### Marcatura su errore in dettaglio 🧰

L'interruttore **📍 Marcatura su errore** colloca un **marcatore colorato e toccabile sulla mappa nel punto esatto in cui un robot ha incontrato un guasto** — così può recarsi direttamente nel punto problematico del suo prato invece di indovinare dove si è verificato un errore.

- Apra il suo **⚙️** e scelga i **codici di errore o di avviso** che le interessano (per esempio *E44 — Paraurti bloccato*). L'elenco è lo stesso catalogo di guasti che il robot segnala, quindi non diverge mai. Prema **＋** per aggiungere un codice, **✕** per rimuoverne uno, poi **Salva**.
- I codici e il colore del marcatore sono **globali — si applicano a ogni robot**. Questa è la Modalità flotta: i guasti di ogni robot compaiono **in tempo reale** sull'unica mappa condivisa, e ogni marcatore è **etichettato con il robot** che lo ha generato (passi il puntatore su un marcatore, o lo tocchi, per vedere quale sia), così i marcatori sovrapposti non sono mai ambigui.
- Vengono marcati solo i guasti che si verificano **dopo aver attivato l'overlay** — non c'è marcatura retroattiva dei guasti più vecchi. Disattivarlo e riattivarlo azzera il conteggio.
- Se un robot **non ha una posizione satellitare attiva** nel momento in cui si verifica il guasto — inattivo, alla base o proprio mentre si è fermato —, il marcatore usa l'**ultima posizione nota** di quel robot ed è contrassegnato come **approssimativo** (un contorno tratteggiato e una `~` sull'etichetta). Non inventa mai una posizione.
- Ogni guasto marcato viene anche registrato nel **Registro eventi** con la sua latitudine e longitudine, così i marcatori **ricompaiono dopo un ricaricamento**.
- Un unico **colore del marcatore** per tutti i guasti, impostato nel ⚙️ come gli altri colori della mappa, e salvato tra i browser. Tocchi un marcatore per vedere il robot, il codice, l'ora e la posizione esatta.

### La mappa ricorda dove l'hai lasciata *(v1.47)*

Spostamento e zoom vengono conservati **per ogni robot**, quindi aprire il Toolkit ti riporta dov'eri
invece di allargare a tutto il giardino. Il **pulsante 🔄️**, subito sotto il pulsante schermo intero,
riporta la vista a tutto il giardino.

### Anteprima dell'angolo di taglio ✔️

Quando selezioni più zone insieme, le anteprime dell'angolo di taglio e del taglio incrociato disegnano **l'angolo
proprio di ogni zona** invece di forzare un unico angolo condiviso su tutte — così un'anteprima a scacchiera
su più zone è davvero accurata.

### Selezionare le zone da tagliare ✅

Tocca le zone sulla mappa per selezionarle.

- **Nessun limite artificiale.** Il Toolkit ti lascia selezionare e tagliare **qualsiasi** zona — comprese zone
  su più di una mappa, e zone che hai appena unito nell'app ufficiale e che non hanno ancora
  un nome. Non disattiva né blocca zone come «non raggiungibili». Una zona si può tagliare ogni volta che
  il **robot** la ha abilitata, che è la stessa regola usata dall'app ufficiale. Se il robot
  davvero non riesce ad arrivare da qualche parte, è *lui* a segnalare «Zone not reachable» — quella decisione spetta al
  firmware Lymow, non al Toolkit.
- **Rinomina una zona — senza bisogno del Bluetooth.** Seleziona una zona e premi **Rinomina…**. Il nuovo nome
  arriva al robot tramite il cloud (lo stesso canale usato dall'app ufficiale), e il Toolkit
  **rilegge la mappa** per confermare che sia stato applicato prima di dire fatto. Comodo per dare un nome a una zona appena
  unita. La rinomina compare anche nell'app ufficiale.

Altro: **[Mappe, zone e backup](Maps-Zones-and-Backups-it)**.

## Barra dei comandi flottante 🧰 — questa muove il robot vero

Tre grandi pulsanti ancorati in fondo allo schermo, così restano fermi mentre scorri:

- **Taglia / Pausa / Riprendi** — un unico pulsante che segue lo stato del robot. Se un taglio **si è interrotto
  a metà** — è tornato a ricaricarsi, oppure il suo rientro automatico in caso di errore l'ha riportato a casa — qui si legge
  **Riprendi**, non Avvia taglio, perché il lavoro non è finito. (Avvia taglio in quel caso comincerebbe un
  taglio tutto nuovo e butterebbe via il resto del lavoro.) Mentre il robot **sta guidando verso la base**
  l'unica scelta è **Pausa**.
- **🏠 Base** — lo manda a casa, proponendo *ricarica e riprendi* oppure *base e annulla*.
  Diventa automaticamente **⚠ Cancella errore** quando il robot ha un errore, così puoi cancellarlo
  dallo stesso punto.
- **Annulla attività** — ferma il taglio dov'è, senza rientrare alla base. Resta disponibile per un
  taglio non finito fermo sulla base, così puoi buttarlo via invece di riprenderlo.

Un taglio non finito compare anche come **Taglio in attesa** con quanto è avanzato, al posto del risultato del
taglio precedente.

**Gli avvisi in questa pagina riguardano solo gli errori** — errori e avvisi del robot, e i tentativi del Toolkit
di cancellarli e riprendere. Gli eventi di routine (taglio avviato, rientrato alla base, impostazioni scritte) finiscono
nel **[Registro eventi](Advanced-Data-Tab-it)** senza interromperti.

Ogni azione che conta (Avvia, Annulla, Base) chiede prima una rapida conferma, e le
conferme compaiono al **centro dello schermo** così non possono nascondersi dietro nulla.

## Impostazioni di taglio ✂️

Il pulsante **Impostazioni di taglio** sulla mappa apre tutto ciò che riguarda *come* taglia — altezza,
velocità, distanza tra le passate, velocità delle lame, motivo, angolo, ordine di taglio, giri perimetrali, comportamento con gli ostacoli —
con un'anteprima in tempo reale delle strisce di taglio mentre trascini i cursori. Un unico pulsante **Salva tutte le impostazioni**
conserva tutto, e il robot le usa dal tuo prossimo taglio.

C'è una regola che decide se un'impostazione viene salvata su zone specifiche o su tutto, e
vale la pena capirla prima di cambiare qualsiasi cosa:

👉 **[Impostazioni di taglio spiegate](Cutting-Settings-Explained-it)**

## Taglio multipassata (recupero) ⧉ 🧰

Per erba alta o trascurata: taglia le zone selezionate **più volte in un'unica sessione**, ogni passata alla
**propria altezza di taglio**, così abbassi l'erba gradualmente invece di scalparla.

- Attiva **⧉ Multipassata (recupero)** sotto i comandi della mappa.
- Trascina **Numero di passate** (1–9) — compaiono altrettante barre di altezza di taglio, una per passata.
- Se vuoi, spunta **Taglia ogni passata con un angolo diverso** per una finitura incrociata più pulita.
- **Perimetro (bordo)** decide quando viene tagliato il bordo: **Ogni passata** (predefinito),
  **Solo prima passata** oppure **Solo ultima passata**.
- Ogni passata può avere anche la propria **distanza tra le passate**, **velocità di taglio**, **velocità delle lame** e
  **motivo** — non solo l'altezza. Ogni passata viene impostata sul robot e confermata prima che inizi a
  tagliare, e se una passata non può essere impostata la sessione **si ferma e ti dice quale impostazione non è riuscita**
  invece di tagliare con le impostazioni della passata precedente.
- Premi **Avvia taglio**. Gira **sul tuo computer** — puoi chiudere la pagina. La scheda di avanzamento
  mostra **Passata X/N** e la percentuale complessiva.
- **Non torna a casa tra una passata e l'altra.** Normalmente il robot rientra alla base nel momento in cui un taglio
  finisce; tra le passate quel viaggio non taglia nulla, quindi il Toolkit fa ripartire la passata successiva da dove
  si trova il robot. Se la batteria è davvero scarica, gli è permesso andare a ricaricarsi come al solito.
- L'altezza di taglio e l'angolo salvati vengono **ripristinati automaticamente** quando la sessione finisce o viene
  annullata.

## Usa più mappe 🧩 🧰

Sovrapponi le zone di un'altra mappa salvata a quella attuale, tocca le zone su **entrambe** le mappe
nell'ordine che vuoi, e tagliale tutte in un'unica sessione. Entrambe le mappe devono usare la stessa base e la stessa stazione base RTK
perché coincidano. L'app ufficiale non può affatto tagliare su più mappe.
Vedi **[Mappe, zone e backup](Maps-Zones-and-Backups-it)**.

## Sicurezza con più robot 🔒 🧰

Se hai più di un robot, la mappa di ciascuno è tenuta isolata. Cambiando robot compare
**«Caricamento della mappa attuale di questo robot…»** finché non è arrivata la mappa in tempo reale di quel robot, così un
comando non può mai essere inviato sulla mappa di un altro robot — cosa che potrebbe far perdere la
posizione a un robot.

## Completamento, storico e notifiche 🧰

- **Completamento accurato.** Quando un taglio finisce, il Toolkit legge il **rapporto di fine lavoro del robot
  stesso** — così ottieni l'esatta percentuale di completamento e se è **Completato** o
  **Annullato**, non una stima. Ogni taglio finito (percentuale, area, durata) viene salvato nel
  tuo storico.
- **Notifiche** nel momento in cui il robot inizia a tagliare, va in pausa, riprende, torna verso la
  base o inizia a caricarsi — più gli avvisi del robot stesso, come pioggia rilevata → rientro alla
  base, problemi di ricarica e nuovo firmware disponibile.

## Diagnostica in tempo reale 🧰

Sotto la mappa: **stato di motore e lame** (surriscaldamento, inceppamento/resistenza, sovracorrente, bloccato,
sollevamento/inclinazione) in parole semplici, più le letture **RTK/GPS** e **rete/cellulare**. Il set completo
è in **[Dati avanzati](Advanced-Data-Tab-it)**.
