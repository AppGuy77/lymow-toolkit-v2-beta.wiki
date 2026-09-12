🌐 [🇬🇧 English](Fleet-Mode) · [🇳🇱 Nederlands](Fleet-Mode-nl) · [🇩🇪 Deutsch](Fleet-Mode-de) · [🇫🇷 Français](Fleet-Mode-fr) · [🇪🇸 Español](Fleet-Mode-es) · [🇩🇰 Dansk](Fleet-Mode-da) · [🇫🇮 Suomi](Fleet-Mode-fi) · [🇸🇪 Svenska](Fleet-Mode-sv) · [🇨🇿 Čeština](Fleet-Mode-cs) · [🇸🇰 Slovenčina](Fleet-Mode-sk) · [🇭🇺 Magyar](Fleet-Mode-hu) · [🇪🇪 Eesti](Fleet-Mode-et) · [🇱🇻 Latviešu](Fleet-Mode-lv) · [🇱🇹 Lietuvių](Fleet-Mode-lt) · **🇮🇹 Italiano** · [🇵🇹 Português](Fleet-Mode-pt)

# Fleet Mode

La Fleet Mode gestisce **due o più robot come uno solo**. È il motivo per cui v2 esiste. Tutto ciò che è descritto qui richiede l'interruttore 🚜
nell'intestazione, che compare solo quando il vostro account Lymow ha più di un robot.

## L'interruttore

🚜 nell'intestazione. **Attivo:** ogni robot della posizione selezionata è mostrato su una sola mappa e i controlli di taglio agiscono sulla
flotta. **Disattivo:** il Toolkit a robot singolo esattamente come prima, con il selettore del robot nell'intestazione. La scelta è
memorizzata sul server, quindi sopravvive a riavvii, altri browser e aggiornamenti.

## Posizioni

**Impostazioni → Posizioni.** Create siti con un nome ("Casa", "Affitto") e assegnate ogni robot a uno di essi. Il selettore del robot
nell'intestazione diventa un **selettore di posizione** in Fleet Mode: la mappa, le telecamere, i selettori di flotta e ogni selettore
di robot mostrano solo i robot di quella posizione. "Tutte le posizioni" mostra ogni robot. Un robot non assegnato è
mostrato solo sotto "Tutte le posizioni".

**Impostazioni → Fuso orario → Fusi orari delle posizioni:** ogni posizione può avere il proprio fuso. I tagli programmati, la luce
notturna e le programmazioni dell'app ufficiale dei robot di quel sito seguono quel fuso. Lasciate una posizione su "Fuso orario del Toolkit"
per usare il fuso indicato sopra; senza alcuna posizione, quell'unico fuso vale per ogni robot.

## La mappa della flotta

Le zone di ogni robot su una sola mappa, il contorno di ogni robot nel **proprio colore**, più la sua posizione in tempo reale mentre taglia o
la sua base quando è fermo. La mappa si adatta alla posizione quando la aprite. Gli overlay che attivate — area tagliata,
freschezza, calore di precisione, calore del collegamento — sono disegnati per ogni robot. Area tagliata e freschezza provengono dalla cronologia cloud
di ciascun robot, quindi ogni installazione mostra la stessa immagine.

**Colori dei robot:** il punto accanto al nome di un robot nel riepilogo è un selettore di colore. Un colore già usato da un altro
robot viene rifiutato. Il colore è salvato sul server e usato sulla mappa, nella legenda, nel calendario e nella griglia
delle telecamere.

**La pillola di stato** sopra la mappa conta la flotta: "1 In taglio · 1 In carica · 0 In pausa", più In attesa, Rientro alla base,
Errore o Remoto quando un robot è in quello stato.

## Controlli di taglio in Fleet Mode

La barra flottante resta. Ciò che cambia è dove va un comando:

- **Avvia taglio:** il pulsante Taglia è sempre nella barra, anche mentre un altro robot è fuori o in pausa, così potete far uscire i robot uno alla volta. Scegliete le zone sulla mappa della flotta — di qualsiasi robot — e ogni zona viene inviata al robot che la possiede. Nessuna selezione = scegliete voi quali robot tagliano tutte le loro zone. In entrambi i casi il selettore propone solo i robot che possono partire ora — uno che sta già tagliando, in rientro alla base o con un taglio incompiuto da riprendere non viene elencato.
- **Pausa, Riprendi, Alla base, Annulla attività, Cancella errore:** si apre un selettore che elenca **solo i robot a cui l'azione si applica
  in questo momento** — i robot in taglio per Pausa, quelli in pausa per Riprendi, quelli in errore per Cancella errore. Toccate per scegliere,
  confermate. Un robot in pausa ha sempre un pulsante **Riprendi**, in ogni pagina, anche mentre un altro robot sta tagliando.
- A un robot in carica con un **taglio non terminato** viene offerto **Riprendi**, mai Avvia taglio (Avvia butterebbe via
  il resto del taglio). Alla base è nascosto mentre un robot rientra, è in carica o è carico.
- **Passaggi multipli** in Fleet Mode: scegliete le zone, impostate i passaggi, Avvia — ogni robot esegue i propri passaggi multipli con le sue
  zone.

Ogni comando inviato dalla flotta è registrato nel registro eventi di quel robot: "Comando inviato: Cancella errore (selettore flotta)".

## Schede per robot

In Fleet Mode **Remoto**, **Dati avanzati** e **Impostazioni** hanno in alto un selettore **Robot**, che elenca i
robot della posizione selezionata. Scegliete un robot e tutto nella scheda si ricarica per lui: Remoto riconnette il suo
socket e la telecamera, Dati avanzati ricarica ogni registro e pannello, Impostazioni ricarica le sue sezioni per robot (Avvisi ed
errori, Ricarica automatica, Parametri, Mappe). Cambiando la posizione nell'intestazione, i selettori vengono rielencati e ogni scheda passa
a un robot di quella posizione.

## Il Calendario

Il Calendario elenca le zone di ogni robot. Scegliete zone di qualsiasi robot — ognuno esegue le proprie — oppure programmate "tutte le
zone" per ogni robot della posizione. La programmazione è memorizzata per robot (una copia ciascuno, collegate tra loro), quindi
Abilita, Esegui ora, Salta ed Elimina agiscono sulla copia di ogni robot. Anche le selezioni multi-mappa sono raggruppate per robot.

## Telecamere

- **Selettore telecamera:** la telecamera della mappa ha un menu a tendina dei robot — puntatela su qualsiasi robot.
- **Griglia telecamere:** 📷 sulla mappa in Fleet Mode apre la telecamera di ogni robot contemporaneamente. Toccate un'immagine per vedere solo
  quella telecamera a schermo intero (gli altri flussi si fermano); ⊞ Griglia riporta la griglia e li riavvia. Ogni riquadro ha il proprio
  collegamento **Auto / WiFi / 4G** (un'impostazione per robot, condivisa con la scheda Controllo remoto e la telecamera della Panoramica, salvata sul server), una **✕** rossa per chiudere un flusso, un interruttore **Mantieni attiva** (quella
  telecamera resta attiva quando la pagina è in background; le altre si fermano e ripartono al vostro ritorno), il pulsante
  della luce, la pillola della telemetria e i pulsanti attività del robot stesso.
- **Da fuori casa** (il collegamento da fuori casa, Nabu Casa) ogni riquadro usa subito il relay del Toolkit invece di tentare un
  collegamento diretto che non può attraversare il tunnel (v2.1.8) — le immagini arrivano in pochi secondi, non dopo mezzo minuto.
- **Telefoni:** la griglia è a una colonna in verticale e a due colonne in orizzontale; scorrete per il resto. Lo schermo intero è
  **solo orizzontale**: toccate ⛶ in verticale e l'immagine viene presentata ruotata finché non girate il telefono; tornando
  in verticale lo schermo intero termina.
- I flussi 4G usano il piano dati del robot. Non c'è alcun limite lato Toolkit — ogni riquadro decide da sé.

## Trasmettere i parametri di taglio

**Impostazioni → Trasmetti** (o un Salva globale nel pannello di taglio senza zone selezionate): i parametri di taglio
globali vanno ai robot che scegliete — all'inizio sono selezionati tutti. **Mantieni personalizzate** lascia intatte le zone
personalizzate di ogni robot; **Sovrascrivi zone** elimina ogni impostazione di zona personalizzata sui robot scelti. La scrittura di ogni
robot viene riletta e confermata nel suo registro eventi. Le impostazioni per zona non vengono mai trasmesse: ogni robot ha
le proprie zone sulla propria mappa.

## Avvisi ed errori (per robot)

**Ripresa automatica dopo un arresto** ora funziona da sola. Un errore ferma il robot, il Toolkit attende il ritardo impostato, cancella
l'errore e invia Riprendi, fino a **Tentativi per errore** volte. L'elenco degli errori è dove potete **disattivare un errore**
(il robot allora vi aspetta) o assegnargli un proprio numero di tentativi. **Abilita pausa automatica di sicurezza** governa solo
se il Toolkit ferma il robot da sé quando un errore o una resistenza compare durante il taglio. Ogni errore è registrato per
nome qualunque sia lo stato degli interruttori, con ciò che il Toolkit ha fatto al riguardo.
