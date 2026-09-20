🌐 [🇬🇧 English](Settings-Tab) · [🇳🇱 Nederlands](Settings-Tab-nl) · [🇩🇪 Deutsch](Settings-Tab-de) · [🇫🇷 Français](Settings-Tab-fr) · [🇪🇸 Español](Settings-Tab-es) · [🇩🇰 Dansk](Settings-Tab-da) · [🇫🇮 Suomi](Settings-Tab-fi) · [🇸🇪 Svenska](Settings-Tab-sv) · [🇨🇿 Čeština](Settings-Tab-cs) · [🇸🇰 Slovenčina](Settings-Tab-sk) · [🇭🇺 Magyar](Settings-Tab-hu) · [🇪🇪 Eesti](Settings-Tab-et) · [🇱🇻 Latviešu](Settings-Tab-lv) · [🇱🇹 Lietuvių](Settings-Tab-lt) · **🇮🇹 Italiano** · [🇵🇹 Português](Settings-Tab-pt)

# ⚙️ Scheda Impostazioni

Tutto ciò che configuri. Ogni controllo qui ha accanto un hover **?** che spiega, in parole semplici,
esattamente cosa fa — se un valore si può cambiare, ha la sua guida.

> **Le impostazioni si applicano man mano che le cambi**, quindi l'anteprima della mappa si aggiorna mentre trascini. Questo vuol dire che
> non devi cercare un pulsante Salva — ma vuol dire anche che aprire una finestra solo per dare un'occhiata cambierebbe
> qualcosa. Per questo ogni finestra delle impostazioni ha un pulsante **Annulla** che rimette tutto esattamente
> com'era, colori della mappa e interruttori delle sovrapposizioni compresi. **Fatto** conserva ciò che hai cambiato.

Dalla **v1.44.0** le Impostazioni sono divise in **sezioni lungo il lato sinistro** invece di un'unica lunga pagina da scorrere —
clicca una sezione per saltarci direttamente. Sul telefono le sezioni diventano una riga di etichette in alto.
Il Toolkit ricorda in quale eri l'ultima volta.

## 🚜 Copia impostazioni su altri robot 🧰

Copia le impostazioni del Toolkit di questo robot su **un altro robot o su tutti in una volta** — per far lavorare
più macchine sulla stessa mappa: ne configuri una e la copi, invece di ripetere il lavoro.

Spunta cosa copiare:

| | |
|---|---|
| **Impostazioni zone e taglio** | limiti di precisione per zona, modalità della protezione collegamento e impostazioni di taglio (altezza, velocità di taglio, lame, motivo, distanza, perimetro), più le tue impostazioni di taglio globali |
| **Sicurezza, protezioni, fasce di calore e freschezza** | l'intero pannello Sicurezza, più le soglie delle fasce delle mappe di calore e le soglie in giorni della freschezza |
| **Impostazioni corridoi** | modalità ostacoli, altezza del piatto nei corridoi, sollevamento ruote |
| **Allineamento immagine satellitare** | lo spostamento dell'immagine che hai trascinato al suo posto |

**Controlla cosa verrà copiato** mostra il piano prima di confermare. Nulla viene inviato ad alcun robot — un robot
non connesso riceve le impostazioni alla prossima connessione. Stazione di ricarica, collegamento remoto, accesso,
storico dei tagli e copertura non vengono mai copiati, e nemmeno il calore registrato o la colorazione delle aree tagliate: quelli sono
ciò che ogni macchina ha effettivamente misurato.

Le impostazioni delle zone vengono abbinate per zona, quindi i robot devono essere sulla stessa mappa.

## 🩹 Avvisi ed errori 🧰

La funzione più importante, e il motivo per cui molti installano il Toolkit. Tiene d'occhio in background lo stato del robot
*e* i suoi codici di errore e interviene da sola — cancella gli errori, mette in pausa
con un GPS scadente, riprende quando le cose si sistemano. Non cambia mai ciò che il robot *rileva*; decide
cosa succede dopo.

*(v1.46)* **Ogni errore ha il proprio interruttore e il proprio numero di tentativi di riavvio**, raggruppati per la
parte della macchina da cui proviene. Apri una categoria per vedere cosa significa ogni errore e scegliere cosa deve fare
il Toolkit. Un errore **disattivato** non viene ignorato — il robot si ferma comunque e tu vieni
comunque avvisato; semplicemente non viene riavviato al posto tuo.

**Alcuni errori hanno sempre bisogno di te** — sollevato, inclinato, caduta pericolosa, fuori dai confini. Mentre uno di questi è attivo
il Toolkit non invia proprio nulla al robot.

Funziona solo mentre il Toolkit è in esecuzione: ecco perché il servizio sempre attivo è importante.

Qui si trova anche **🛟 Alza il piatto per liberarsi** — in caso di lame bloccate, robot bloccato o slittamento delle ruote
solleva il piatto, riprende e torna alla tua altezza dopo un tratto senza problemi, con un limite ai tentativi.

Anche **🏠 Il robot torna alla base in caso di errore** è qui. Quella è un'impostazione **del robot stesso** —
la stessa che ha l'app ufficiale Lymow — mostrata e impostata qui perché le due app siano sempre d'accordo. In pratica ha la precedenza
sulla ripresa automatica: il robot torna alla base pochi secondi dopo un errore, molto prima che scada l'attesa
della ripresa automatica. Disattivala se preferisci che sia il Toolkit a rimettere in moto un robot fermo lì dove si trova.

👉 Tutti i dettagli, ogni opzione e cosa deliberatamente non fa:
**[Protezioni di sicurezza e ripristino automatico](Safety-Guards-and-Auto-Recovery-it)**

## 💾 Mappe — backup e ripristino ✅

Fai il backup della mappa attuale, **dai un nome** ai backup, **ripristina** una mappa salvata e **copia una mappa
tra due robot** che condividono la stessa base RTK. I backup sono punti di ripristino nel cloud, così puoi
ripristinarli sullo stesso robot o su un altro che possiedi.

👉 **[Mappe, zone e backup](Maps-Zones-and-Backups-it)**

## 📷 Fotocamera — livelli di segnale 🧰

Quando la fotocamera in diretta perde l'immagine si riconnette da sola, e Auto passa da sé tra Wi-Fi e 4G. I livelli che guidano entrambi si impostano qui, **per tosaerba**, e sono salvati sul Toolkit stesso, così ogni browser e dispositivo da cui accedete usa gli stessi livelli e un aggiornamento li conserva. I valori predefiniti sono esattamente ciò che il Toolkit faceva prima di questi controlli.

- **Solo Wi-Fi — riconnetti quando il segnale Wi-Fi è almeno** (predefinito -70 dBm). Abbassatelo verso -95 dBm se il vostro tosaerba lavora con segnale debole in una parte del giardino e lì la fotocamera non tornava mai da sola.
- **Attendi un segnale 4G minimo prima di ogni tentativo 4G** (spento per impostazione predefinita: un'immagine 4G persa viene ritentata ogni 5 secondi). Accendetelo per far attendere a ogni tentativo il livello 4G del cursore che appare.
- **Auto — lascia il Wi-Fi per il 4G in base a**: **Fotogrammi persi** (predefinito, 5 al secondo rispetto alla frequenza normale dell'immagine) o **Segnale Wi-Fi (dBm)**. Ogni scelta mostra il proprio cursore. Un'immagine sotto i 3 fotogrammi al secondo è sempre un motivo per passare.
- **Auto — torna al Wi-Fi quando il segnale Wi-Fi è almeno** (predefinito -70 dBm). Resta sempre almeno 5 dBm sopra il livello di uscita, così Auto non può oscillare; il Toolkit lo dice quando ne sposta uno per mantenere la distanza.

Una riga in tempo reale sopra i cursori mostra il segnale Wi-Fi e 4G attuale del tosaerba e, mentre gira un'immagine Wi-Fi Auto, la sua frequenza e i fotogrammi persi, così scegliete un livello con il numero reale davanti. **Ripristina predefiniti** riporta un tosaerba al comportamento precedente alla 2.1.5. dBm è l'intensità del segnale: più vicino a 0 è più forte, -65 dBm forte, -95 dBm molto debole.

## 🌍 Account ✅

Accedi da **qualsiasi regione** — Stati Uniti, Europa, Sydney, Hong Kong — e nell'intestazione c'è un pulsante **Esci**
per cambiare regione o account. Se il tuo robot non compare nell'elenco, quasi sempre
il motivo è la regione. Vedi **[Primo avvio e accesso](First-Run-and-Sign-In-it)**.

## 🌙 Di notte guida con le luci 🧰

Questa è la **modalità Fari** propria del robot (la stessa impostazione dell'app Lymow), impostata da qui.
Il Toolkit scrive la finestra **sul robot**, verifica che il robot l'abbia accettata, e da quel momento il robot
la esegue da solo — con il Toolkit aperto o no. *(v2.6-beta)*

Scegli una **Modalità**:

- **Orari fissi** — gli orari Da e A che imposti.
- **Dal tramonto all'alba** — calcolata ogni giorno dalla posizione del robot stesso (l'origine della sua mappa o
  l'ultima posizione GPS), perché il robot non ha un sensore di luce diurna. **Margine** aggiunge minuti di buio su
  ciascun lato: la finestra si apre quel numero di minuti prima del tramonto e si chiude quel numero di minuti dopo
  l'alba (20–30 copre il crepuscolo serale e quello mattutino). Il pannello mostra tramonto, alba e finestra calcolati per oggi.

In entrambi i casi le luci si accendono **solo mentre il robot sta davvero tagliando o guidando** dentro la
finestra — mai mentre aspetta, è in carica o è fermo sulla base. **Il rientro alla base conta come
guida**: il robot si illumina per tutto il viaggio di ritorno, perché è proprio allora che deve vedere
il codice QR della base, e la luce si spegne una volta arrivato.

Il robot conserva la sua finestra sull'orologio UTC; il Toolkit la converte dal **fuso orario** del Toolkit
(sezione successiva) il giorno in cui la scrive, e la riscrive quando l'ora legale la cambia. La riga
**Memorizzata sul robot** sotto la programmazione mostra ciò che il robot ha davvero in memoria, nel tuo orario, e
dice quando una scrittura non è stata confermata. Spegnere la programmazione cancella solo una finestra scritta dal
Toolkit; una finestra impostata nell'app Lymow viene lasciata com'è.

Un tocco **manuale** della luce la cambia subito, sulla telecamera o nella **[Panoramica](Overview-Tab-it)**.

## 🕐 Fuso orario 🧰

**Impostalo subito — influisce su molto più di quanto sembri.** Un unico fuso governa ogni orario
che il Toolkit ti *mostra* e ogni orario in cui *agisce*:

- le date e ore nei registri e negli eventi
- il **[calendario dei tagli](Calendar-and-Scheduling-it)** — compreso il giorno in cui cade ogni taglio
- gli orari in cui scattano le tue **programmazioni**
- la fascia Da/A della luce notturna qui sopra
- l'ora in cui si installano gli **[aggiornamenti](Updating-it)** automatici

Impostalo sul fuso in cui si trova il **robot**. Non è sempre il fuso del telefono o del computer
su cui stai guardando il Toolkit in quel momento, e non è il fuso della macchina che lo esegue —
un NAS o un server è molto spesso impostato su UTC.

**Adatta all’ora legale** — lascialo **attivo** e l'orologio si sposta con le stagioni come
fa la tua regione, così le 20:00 restano le 20:00 in estate e in inverno. Disattivalo e il
Toolkit mantiene un unico scostamento da UTC tutto l'anno: New York resta su UTC−05:00 anche a luglio. Il
pannello mostra lo scostamento in uso in questo momento e ti avvisa quando uno scostamento fisso si è allontanato di un'ora
dagli orologi della tua regione.

## 🔋 Ricarica automatica ✅

Torna alla base con la batteria scarica, poi riprende il taglio una volta ricaricato. È una vera impostazione del robot, quindi
la vede anche l'app ufficiale.

## 🌐 Lingua 🧰

**Mostra il Toolkit in** una di 17 lingue: inglese (USA), inglese (Regno Unito), olandese, tedesco, francese,
spagnolo, danese, finlandese, svedese, ceco, slovacco, ungherese, estone, lettone, lituano, italiano
e portoghese. Ogni scheda, hover di aiuto, messaggio e i link alla wiki la seguono, e date e ore sono
scritte come le scrive la tua lingua.

La scelta è **salvata sul server**, quindi vale per l'intera installazione — ogni
browser, telefono e pannello di Home Assistant che apre il Toolkit mostra la stessa lingua. Puoi
sceglierla anche nella schermata di accesso prima di aver effettuato l'accesso. Cambiarla ricarica la pagina.

Le traduzioni sono riviste dai proprietari della community. Se una frase suona male, usa **Suggerisci una
formulazione migliore** nel pannello Lingua — apre una segnalazione precompilata con il testo in questione.

## 📏 Unità ✅

**Imperiale o Metrico** per tutto ciò che viene mostrato — precisione in iarde o metri, area, altezza
di taglio e così via.

## ⚙️ Opzioni di taglio ✅

Tre vere impostazioni del robot, ognuna con **il valore attualmente impostato sul tuo robot**, così puoi confrontarle
con l'app ufficiale.

| Impostazione | Cosa fa |
|---|---|
| **Taglio con la pioggia** | Se il robot taglia quando piove. Quando è disattivato e viene rilevata la pioggia, il robot torna alla base e ricevi una notifica — e una programmazione che scatta mentre piove non avvia il taglio. |
| **Freno di stazionamento in carica** | Un freno di stazionamento per la base: **On** blocca le ruote del robot mentre è in carica, così non può rotolare né essere spinto via dai contatti di ricarica. **Off** le lascia libere. *(Si chiamava «Blocco in carica» prima della v1.48.1.)* |
| **Percorso di rientro alla base** | La strada di casa. **Percorso diretto** attraversa il prato in linea retta; **Segui il perimetro** costeggia invece il bordo della zona — più lungo, ma resta lungo il confine. *(Novità della v1.48.1.)* |

Tutte e tre sono memorizzate **sul robot**, quindi valgono anche per i tagli programmati e per quelli avviati
dall'app ufficiale. Quando ne cambi una, il Toolkit la rilegge dal robot e la segnala come
salvata solo quando il robot la conferma.

> **Corretto nella v1.48.1:** ognuna di queste impostazioni il cui valore è uno «zero» — **Taglio con la pioggia → Off**, il
> **Freno di stazionamento in carica** e **Segui il perimetro** — veniva persa lungo la strada verso il robot, che
> quindi manteneva ciò che aveva già. Sceglierle sembrava funzionare e non cambiava nulla. Ora si applicano
> correttamente.

I menu a tendina non mostrano più «Seleziona…» — ognuno parte dall'impostazione reale del tuo robot. Finché il robot
non ne ha riportata una, il controllo aspetta invece di mostrare un valore che non ha confermato.

## 📱 Telefono e accesso remoto 🧰

Un collegamento sicuro e gratuito per raggiungere il Toolkit da ovunque — **nessun account da creare, nessuna configurazione del router,
nessun port forwarding** — più un **codice QR** per aggiungerlo alla schermata iniziale del telefono come
un'app.

L'indirizzo è **permanente**: resta lo stesso dopo un riavvio del robot o del Toolkit, ed
è **verificato che si colleghi davvero prima che il QR venga mostrato**, così non inquadri mai un link morto.

👉 **[Accesso remoto e il tuo telefono](Remote-Access-and-Phone-it)** — compreso cosa comporta per
la sicurezza e come disattivarlo.

## 🌱 Soglie di freschezza 🧰

Dopo quanti giorni una zona diventa arancione e dopo quanti diventa rossa. Spiegato in
**[Calendario e programmazione](Calendar-and-Scheduling-it)**.

## 🛰 Precisione RTK e limiti del collegamento 🧰

Quanto deve essere precisa la posizione GPS prima che il Toolkit metta in pausa il robot, e cosa fa un collegamento radio
caduto — entrambi impostabili **per zona o corridoio**, non solo globalmente, più una distanza «salta vicino alla base»
per ciascuno. Questi controlli si trovano nelle impostazioni **Mappa di calore precisione (🛰)** e **Mappa di calore collegamento (📡)**
della mappa, dove puoi vedere e selezionare le zone.

👉 **[Mappe di calore RTK e collegamento](RTK-and-Link-Heat-Maps-it)**

## 🔑 Password della dashboard

La password che protegge la pagina web stessa — separata dal tuo account Lymow. È ciò che
impedisce a chiunque altro sulla tua rete (o su internet, se hai attivato il collegamento remoto) di
guidare il tuo robot. Scegline una robusta.

## 🔔 Aggiornamenti ✅

Novità della **v1.44.0**. Ti dice quando esce una nuova versione e, su Windows, macOS e Linux, può
installarla per te.

| Controllo | Cosa fa |
|---|---|
| **Cerca aggiornamenti** | Controlla adesso invece di aspettare il prossimo controllo programmato |
| **Ogni quanto** | Ore, giorni, ogni settimana, ogni mese — oppure mai |
| **Installa aggiornamenti automaticamente** | Disattivato per impostazione predefinita. Installa all'ora che imposti qui sotto |
| **Installa alle** | Ora del giorno per le installazioni automatiche — scegline una in cui il robot è normalmente sulla base |
| **Versione a cui tornare** | Torna a una versione precedente (solo v1.44.0 e successive) |

**Non installa mai mentre il robot sta lavorando** — se sta tagliando, è in pausa, sta rientrando o
tornando alla base, l'aggiornamento aspetta che sia sulla base o inattivo invece di saltare il giorno.

**Installa alle** segue la sezione **Fuso orario** qui sopra, non
l'orologio della macchina che lo ospita — un NAS o un server è molto spesso impostato su UTC. Corretto nella v1.45.0.

Su **Docker** e **Home Assistant** il Toolkit non può sostituire se stesso, quindi lì i controlli
dell'installazione automatica sono nascosti invece di essere mostrati senza fare nulla: Docker si aggiorna con
`docker compose pull`, e l'add-on si aggiorna dalla propria pagina in Home Assistant.

Vengono proposte solo le versioni ufficiali; le build di prova non vengono mai annunciate. Il controllo chiede alla pagina pubblica
delle release di GitHub qual è la versione più recente — nulla su di te o sul tuo robot viene inviato, e puoi
disattivarlo del tutto.

Docker e Home Assistant mostrano l'avviso ma si aggiornano a modo loro — vedi
**[Aggiornamento](Updating-it)**.

## Non trovi un'impostazione?

Alcune cose si trovano dove le usi, non nelle Impostazioni:

| Cerchi | È qui |
|---|---|
| Altezza di taglio, velocità, motivo, angolo, distanza, ordine di taglio | **Impostazioni di taglio** sulla mappa — **[Impostazioni di taglio](Cutting-Settings-Explained-it)** |
| Velocità delle lame per zona, limiti RTK per zona | Impostazioni delle sovrapposizioni della mappa — **[Mappe di calore RTK](RTK-and-Link-Heat-Maps-it)** |
| Colore della colorazione delle aree tagliate e cancellazione | La riga delle sovrapposizioni sulla mappa — **[Panoramica](Overview-Tab-it)** |
| Scelta Wi-Fi/4G della telecamera | **[Scheda Controllo remoto](Remote-Tab-it)** |
| Livelli di segnale della fotocamera — livello di riconnessione, 4G minimo, quando Auto esce e torna | Sezione **Fotocamera** qui sopra |
| Programmazioni | **[Calendario](Calendar-and-Scheduling-it)** |
