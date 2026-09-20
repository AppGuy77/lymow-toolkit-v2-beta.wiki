🌐 [🇬🇧 English](Remote-Tab) · [🇳🇱 Nederlands](Remote-Tab-nl) · [🇩🇪 Deutsch](Remote-Tab-de) · [🇫🇷 Français](Remote-Tab-fr) · [🇪🇸 Español](Remote-Tab-es) · [🇩🇰 Dansk](Remote-Tab-da) · [🇫🇮 Suomi](Remote-Tab-fi) · [🇸🇪 Svenska](Remote-Tab-sv) · [🇨🇿 Čeština](Remote-Tab-cs) · [🇸🇰 Slovenčina](Remote-Tab-sk) · [🇭🇺 Magyar](Remote-Tab-hu) · [🇪🇪 Eesti](Remote-Tab-et) · [🇱🇻 Latviešu](Remote-Tab-lv) · [🇱🇹 Lietuvių](Remote-Tab-lt) · **🇮🇹 Italiano** · [🇵🇹 Português](Remote-Tab-pt)

# 📷 Scheda Controllo remoto

Guarda attraverso la telecamera del robot e guidalo tu stesso.

> ⚠️ **Lame.** L'avvio manuale delle lame fa girare lame vere. Tieni lontani persone, animali e mani, e
> non farlo mai con il robot capovolto o sollevato. Vedi
> **[Sicurezza e responsabilità](Safety-and-Disclaimer-it)**.

## Telecamera dal vivo e guida 🧰

Guarda la telecamera dal vivo e guida con un joystick sullo schermo. Le **frecce si sbloccano solo quando
la telecamera è davvero attiva**, così vedi sempre dove lo stai mandando. Ruota il telefono —
oppure clicca il pulsante **⛶** sull'immagine da computer — per una vista a schermo intero con una
mini-mappa della posizione. Sul telefono è il **vero schermo intero** del telefono (le barre del browser
scompaiono; l'iPhone potrebbe chiedere un tocco). Se il telefono esce dallo schermo intero — tastiera, notifica, uno
scorrimento accidentale — un pulsante **⛶** centrato sull'immagine ti riporta subito dentro. Premendo
**✕ Esci** resti fuori finché non ruoti di nuovo o tocchi **⛶** tu stesso.

La **velocità di guida** si regola direttamente lì, nella scheda Controllo remoto.

> **Nota sulla «velocità di movimento»:** la velocità di *taglio* del robot si imposta all'inizio di un taglio, non
> dal vivo. Non esiste un comando cloud per cambiare quanto veloce avanza a metà taglio — quello è
> solo Bluetooth nell'app ufficiale — quindi il Toolkit non finge di offrirlo. La velocità di guida
> della scheda Controllo remoto controlla la guida manuale, e la velocità di taglio sta in
> **[Impostazioni di taglio](Cutting-Settings-Explained-it)**.

## Wi-Fi vs 4G — e la tua bolletta dati

La telecamera trasmette sia quando il robot è sul **Wi-Fi** di casa sia quando è fuori in **4G/rete cellulare**.

- **Usa prima il Wi-Fi** (nessun dato cellulare) e passa al 4G da solo, tornando
  al Wi-Fi nel momento in cui il robot è di nuovo raggiungibile lì.
- Lo stato **ti dice sempre su quale dei due sei**, così sai quando stai consumando
  dati cellulare.
- **Da fuori casa, o quando il collegamento diretto non si forma, l'immagine arriva «tramite Toolkit»** (v2.1.8): il
  Toolkit preleva la telecamera del robot sulla tua rete di casa e te la ritrasmette sulla propria connessione
  già autenticata — attraverso il collegamento da fuori casa, Home Assistant e Nabu Casa. Le pagine sicure la
  decodificano via software, gli iPhone la riproducono come Apple HLS, e un PC Windows su una pagina `http://`
  semplice (Home Assistant sulla LAN, `http://<address>:8787`) la riproduce via WebRTC attraverso la porta
  **8788** (UDP + TCP) del computer del Toolkit, che l'installer per Windows apre. Quando il relay non riesce a
  mostrare un'immagine, lo stato dice esattamente perché.
- Un controllo **Collegamento telecamera** (**Auto / Wi-Fi / 4G**) ti permette di forzarlo. Lascialo su **Auto**,
  oppure scegli **4G** se il tuo robot funziona sempre e solo in rete cellulare. È presente su entrambe le viste
  della telecamera, a schermo intero e su ogni telecamera della griglia — un'impostazione per robot, salvata sul
  server, quindi uguale su ogni dispositivo da cui accedi, e torna sempre alla tua ultima scelta. Un robot mai
  impostato usa Auto.
- **I livelli di segnale sono vostri** (v2.1.5). Per impostazione predefinita l'immagine si riconnette quando il Wi-Fi del tosaerba segna -70 dBm o meglio, e Auto lascia il Wi-Fi quando l'immagine perde circa metà dei suoi fotogrammi. Se il vostro tosaerba lavora con un segnale più debole in una parte del giardino, aprite **Impostazioni → Fotocamera** e spostate i cursori: il livello di riconnessione Wi-Fi (da -95 a -65 dBm), un segnale 4G minimo opzionale prima di ogni tentativo 4G, la regola con cui Auto lascia il Wi-Fi (fotogrammi persi al secondo, o un livello di segnale Wi-Fi) e il livello a cui Auto torna. Impostati per tosaerba e salvati sul Toolkit, così ogni dispositivo da cui accedete usa gli stessi livelli e un aggiornamento li conserva. Una riga in tempo reale mostra il segnale attuale del tosaerba mentre scegliete.

> ### 📍 Dove installi il Toolkit conta — solo per la telecamera
> Tutto il resto passa dal cloud, quindi il Toolkit può stare su **qualsiasi computer sempre acceso
> con internet**. L'unica eccezione è il **percorso gratuito della telecamera via Wi-Fi**, che funziona solo quando
> il Toolkit è sulla **stessa rete del robot**. Installalo altrove e la telecamera
> **userà sempre il 4G — cioè dati cellulare sulla SIM del tuo robot**. Per la maggior parte delle persone, farlo girare
> a casa accanto al robot è la scelta migliore: telecamera Wi-Fi gratuita a casa, 4G solo quando il robot
> esce dalla portata del Wi-Fi.

### Se la telecamera non parte

- **La telecamera Wi-Fi passa sempre al 4G? Controlla prima le impostazioni multicast del router.** L'immagine
  Wi-Fi è un collegamento diretto tra il tuo telefono/PC e il robot, e i due si trovano
  tramite multicast. Attiva **multicast routing** (LAN → IPTV) *e* **IGMP Snooping**
  (Wireless → Professional). Con anche uno solo dei due disattivato, la telecamera Wi-Fi non potrà mai connettersi — nel
  Toolkit *o* nell'app ufficiale Lymow — mentre il 4G continua a funzionare. Vedi
  **[Risoluzione dei problemi](Troubleshooting-it)** per un esempio che funziona.
- Il robot deve essere **sveglio**. Una telecamera che riporta «avvio in corso…» e non arriva mai è quasi
  sempre un robot addormentato o sulla base con la telecamera non alimentata — sveglialo e prova con il
  robot fuori dalla base.
- L'avvio in 4G è sorvegliato: se non arriva alcun video, riprova **una volta** in automatico e poi
  ti dice chiaramente che non è riuscito a partire, invece di girare a vuoto per sempre.
- Un flusso che cade a metà dice **«connessione persa»** invece di sembrare ancora in fase
  di avvio.

Altro in **[Risoluzione dei problemi](Troubleshooting-it)**.

## Puoi comunque vedere cosa sta facendo il robot 🧰

Il robot riporta **un solo** stato alla volta, quindi nel momento in cui prendi il controllo remoto riporta
«Controllo remoto» e nient'altro — questo prima nascondeva se era in carica, o se un taglio era
fermo in attesa di te.

Il Toolkit ora mostra lo stato **reale** mentre guidi:

- **In carica** o **Carico** quando è fermo sulla base a caricarsi.
- **Rientro alla base** quando sta tornando a casa per ricaricarsi.
- **Taglio in attesa** quando sotto c'è un taglio non finito — con **Riprendi** ancora disponibile.
- **In attesa** quando davvero non c'è nient'altro in corso.

Il codice di stato grezzo è comunque mostrato sotto, così non ti viene nascosto nulla.

Un **⚡ fulmine di ricarica** compare anche accanto alla batteria ovunque la batteria sia mostrata. Il robot riporta
la ricarica separatamente dal suo stato, quindi il fulmine resta corretto in controllo remoto, sulla via verso la
base e a metà di un taglio — non può essere mascherato dalla modalità in cui ti trovi.

---

## Avvio manuale delle lame 🧰

Fai girare le lame a comando alla velocità scelta — **Eco, Standard, Power, Turbo** — utile
per verificare che il motore delle lame sia in salute.

> ### 🛟 Regola di sicurezza integrata
> **Nella scheda Controllo remoto, le lame girano solo mentre arriva un'immagine dal vivo dalla telecamera.** Se il
> video si ferma — connessione caduta, pagina chiusa, guasto della telecamera — le lame si fermano. Questo è
> imposto dal Toolkit stesso, non dal browser, quindi chiudere il portatile o perdere il Wi-Fi
> non può lasciare le lame in rotazione su una macchina che nessuno sta guardando.
>
> Vale solo per l'avvio **manuale** delle lame. Il normale taglio autonomo non viene toccato.

**La velocità delle lame è un livello, non un numero di giri.** Il robot accetta quattro livelli — Eco, Standard,
Power, Turbo — quindi il Toolkit mostra i nomi invece di valori rpm inventati. (I giri
*misurati* a cui la lama sta davvero girando sono visibili nella diagnostica di
**[Dati avanzati](Advanced-Data-Tab-it)**.)

**Quello che vedi è quello che le lame stanno facendo.** L'indicatore della velocità delle lame mostra lo stato reale
del robot, non ciò che è selezionato nel menu a tendina — scegliere Turbo senza premere Applica non
significa che le lame siano a Turbo. Dove la velocità non può davvero essere conosciuta mentre le lame
girano manualmente, il Toolkit **le ferma** invece di mostrarti un valore sconosciuto.

### Comandi sulla telecamera a schermo intero (solo scheda Controllo remoto)

Guidare manualmente non significa più uscire dall'immagine. Nella vista a schermo intero di questa scheda hai:

- **Pulsanti della velocità delle lame** sulla destra, accanto al joystick — Eco, Std, Pwr, Turbo e **Off**.
  Se le lame stanno già girando, toccare una velocità la cambia subito. Se sono ferme,
  toccarne una **le avvia**, quindi chiede prima conferma e richiede comunque la telecamera dal vivo.
- **Velocità di guida** e **altezza di taglio** lungo il fondo. La velocità di guida si applica all'istante (non viene
  inviato nulla al robot finché non lo guidi davvero); l'altezza di taglio viene inviata quando rilasci il cursore.
- **Pulsanti attività** — **Riprendi / Pausa**, **Alla base** e **Annulla attività** — così puoi fermare, mandare alla base o far riprendere il robot senza uscire dal video. Se il robot si è fermato per un errore, un banner ti dice perché e il pulsante Alla base diventa **⚠ Cancella errore**. Questi stessi pulsanti sono presenti anche sulla telecamera a comparsa della pagina Panoramica, che non è più solo di visualizzazione.

**Il controllo remoto cancella un errore al posto tuo.** Un robot fermato da un errore non si muove quando premi il joystick finché l'errore non viene cancellato. Dalla **v1.53.0**, aprire la telecamera per guidare il robot manualmente cancella automaticamente un errore che lo aveva fermato, così si muove non appena lo dirigi — ricevi un messaggio che ti avvisa che è successo.

Dalla **v1.50.2** il cursore dell'altezza di taglio **segue lo stato del robot** — mostra l'altezza di taglio, di corridoio o
sulla base che il robot sta davvero usando, e viene impostata sul robot quando parte la telecamera remota. Un
interruttore opzionale **Ricorda le impostazioni del Controllo remoto** usa invece l'altezza che hai applicato qui l'ultima volta. Il
piatto non viene mai mosso mentre un taglio è in corso.

**Off** ferma le lame ed esce dal controllo remoto — la telecamera continua a trasmettere e il
joystick resta attivo, quindi muovendolo rientri subito.

### Togliere i comandi di mezzo *(v1.49)*

Dopo qualche secondo senza tocchi, gli interruttori della mappa e la barra Guida/Piatto **svaniscono**, così vedi
solo la telecamera. **Usare il joystick li toglie immediatamente** — è il momento in cui hai più bisogno di
vedere dove stai andando. Un tocco sull'immagine li riporta subito, e **Mantieni i comandi visibili**
(con gli interruttori della mappa) disattiva la dissolvenza per sempre.

I **pulsanti delle lame, Esci e la riga di stato dal vivo non svaniscono mai.** Un comando di arresto su una macchina con
le lame in rotazione resta dove puoi raggiungerlo.

Dove il video non riempie lo schermo, gli interruttori della mappa stanno nella barra nera di fianco invece che
sopra l'erba, e la barra Guida/Piatto sta proprio sul bordo inferiore, dove il piatto del robot
già blocca la visuale.

La **Velocità di guida massima** sta con le altre impostazioni del robot, ed è la velocità a cui il robot avanza quando
spingi il joystick. Non è la velocità di taglio — quella si imposta per zona in
**[Impostazioni di taglio](Cutting-Settings-Explained-it)**.

## Connettività ✅

Presenti anche nell'app ufficiale, quindi sono vere impostazioni del robot:

- **Collegamento di riserva 4G / cellulare** — attiva o disattiva il collegamento cellulare del robot.
- **Luce** — il pulsante rotondo 💡 sulla telecamera accende o spegne le luci. Mostra ciò che il
  **robot stesso** riferisce: il tuo tocco viene mantenuto finché il rapporto successivo del robot non lo conferma, e se il
  robot scarta il comando il Toolkit lo reinvia, fino a tre volte, prima di mostrare lo stato del
  robot e dirlo nel registro eventi. Tocchi rapidi finiscono dove li ha lasciati l'ultimo tocco, e il pulsante
  pulsa mentre un comando è in viaggio. Un pulsante tratteggiato significa che il robot non ha ancora riferito lo stato
  della luce e gli viene chiesto. **Mentre il robot è in carica sulla base tiene la sua luce spenta**, quindi un
  tocco in quel momento risponde «Le luci restano spente durante la ricarica» invece di inviare il comando; in Attesa, durante
  il taglio e in controllo remoto la luce funziona. Il robot si illumina da solo a ogni rientro alla
  base; il Toolkit non lo spegne mai — al robot serve per vedere la base. *(v2.6-beta)*

Lo stesso pulsante si trova accanto allo stato del robot nella **[Panoramica](Overview-Tab-it)**. Per le luci
a orario, vedi **Di notte guida con le luci** in **[Impostazioni](Settings-Tab-it)** — quella programmazione è
memorizzata sul robot stesso.
