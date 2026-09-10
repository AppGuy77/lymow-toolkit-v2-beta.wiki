🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · **🇮🇹 Italiano** · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt)

# Protezioni di sicurezza e ripristino automatico

🧰 **Solo Toolkit.** Gira in sottofondo, osserva sia lo **stato** del robot sia i suoi
**codici di errore e di avviso**, e interviene da solo — mettendo in pausa il taglio quando le condizioni
peggiorano, e cancellando gli errori e riprendendo quando si tratta dei soliti falsi allarmi di tutti i giorni.

Configuri tutto in **[Impostazioni](Settings-Tab-it)**. Ogni opzione ha un **?** al passaggio del mouse che la spiega
in parole semplici, e ogni parte può essere attivata o disattivata in modo indipendente.

> ### ⚠️ Leggi questo prima di fare affidamento su una qualsiasi di queste funzioni
> - **Funziona solo mentre il Toolkit è in esecuzione.** Ecco perché il servizio in sottofondo
>   sempre attivo è importante. Toolkit spento = nessuna protezione.
> - **Non sostituisce la supervisione.** Nulla di tutto questo rende il robot sicuro da lasciare
>   vicino a persone, animali o mani. Vedi **[Sicurezza e responsabilità](Safety-and-Disclaimer-it)**.
> - **Il firmware del robot ha comunque l'ultima parola.** Si rifiuterà di muoversi finché un pericolo
>   reale — come essere sollevato o inclinato — persiste, qualunque cosa chieda il Toolkit. Ed è
>   esattamente così che deve essere.

---

## Ogni errore ha la sua impostazione di riavvio

*(v1.46)* In **Impostazioni → Avvisi ed errori**, gli errori e gli avvisi che il robot può segnalare sono
raggruppati per la parte della macchina da cui provengono — **Lame e taglio, Trazione e ruote, Bloccato /
slittamento / ostacoli, Rientro / ricarica / batteria, Navigazione e percorso, Sensori e telecamera, Interno**.
Apri una categoria per vedere cosa significa ogni errore e scegliere due cose: se il Toolkit riavvia il
taglio per quell'errore, e **quante volte**.

Questo significa che un urto del paraurti può essere ritentato una dozzina di volte mentre una telecamera morta non viene ritentata affatto. Prima
della v1.46 un solo interruttore e una sola casella «tentativi massimi di riavvio» coprivano tutti gli errori insieme.

**Un errore DISATTIVATO non viene ignorato.** Il robot si ferma comunque, tu vieni comunque avvisato, e
finisce comunque nel Registro eventi. Il Toolkit semplicemente non lo riavvia al posto tuo — che è esattamente come si
comporta il robot senza il Toolkit installato.

### Attivi per impostazione predefinita

Gli inceppamenti e gli intoppi per cui riavviare sul posto funziona davvero: **Robot bloccato (#21, #66), Lame
inceppate (#45), Paraurti bloccato (#44), Slittamento (#19, #84), Slittamento nel corridoio (#83), Ostacolo nel
corridoio (#74, #75), Ostacolo sul perimetro (#76, #77), Il robot si sta liberando (W#24), Slittamento ruote (W#30), Lame
bloccate (W#32), Sovracorrente lame (W#12)**, e lo stato «bloccato — si sta liberando» del robot stesso.

Tutto il resto è **disattivato** finché non lo attivi tu.

### Errori che hanno sempre bisogno di te

**Sollevato, sollevamento bloccato, caduta pericolosa, inclinazione eccessiva e fuori dai confini.** Mentre uno di questi è attivo
il Toolkit non invia al robot **assolutamente nulla** — non cancellerà l'errore e non lo riavvierà.
Il firmware si è fermato per un motivo, e un robot sollevato che riparte significa lame che girano dove ci sono
le mani. Non compaiono nelle categorie, perché non c'è nulla da configurare.

### Come funziona un riavvio

Il Toolkit **cancella l'errore**, aspetta il conto alla rovescia di **Attesa prima del riavvio**, invia **Riprendi**, e
ripete fino al numero di tentativi di quell'errore prima di arrendersi e avvisarti. Gli avvisi indicano l'errore effettivo —
es. *«Segnale telecamera perso (#32)»*.

Un riavvio non può far sparire per forza un errore reale. Se la causa è ancora lì il robot si ferma semplicemente di nuovo,
ed è a questo che serve il numero di tentativi.

**La ripresa viene confermata, non data per scontata** (v1.45.0). Inviare il comando e dichiarare successo non
è la stessa cosa del robot che si muove — prima della v1.45.0 il Toolkit faceva la prima cosa, e dopo un
piatto di taglio alzato solo circa un robot su quattro ripartiva davvero. Ora osserva lo
stato del robot stesso e **continua a reinviare finché il robot non sta davvero lavorando**, poi registra
l'esito nel registro eventi: **`resume_confirmed`** con il numero di tentativi che ci sono voluti, oppure
**`resume_not_confirmed`** con lo stato in cui il robot è rimasto bloccato. Se il tuo robot non riparte,
quella seconda voce è quella da cercare — e vale la pena includerla se lo segnali.

### Cosa è cambiato di posto nella v1.46

Queste avevano le proprie caselle e ora sono l'impostazione sulla riga del rispettivo errore. Le tue scelte esistenti
sono state conservate.

| Prima | Ora |
|---|---|
| Includi gli avvisi delle lame nel monitoraggio | Le righe W#11 / W#12 / W#13 / W#32 sotto **Lame e taglio** |
| Cancella automaticamente paraurti bloccato (E44) + Tentativi massimi di cancellazione E44 | La riga **Paraurti bloccato (#44)** sotto Ostacoli e paraurti |
| Tentativi massimi di riavvio (un unico limite per tutto) | Il numero di tentativi di ogni singolo errore |
| Con batteria scarica (#31), torna alla base | La riga **Batteria scarica (#31)** — torna a ricaricarsi, quindi non ha un numero di tentativi |

**Motore surriscaldato (#2)** e **Surriscaldamento lame (W#11)** prima della v1.46 venivano ritentati come qualsiasi altro errore
e ora aspettano te, a meno che tu non li attivi.

### Ripristino dopo errore RTK

Gli **errori** di RTK e posizionamento del firmware sono ora righe ordinarie nell'elenco dei guasti, sotto **RTK e posizionamento**, riavviati a meno che non li escludi — non c'è più un interruttore separato nella scheda Mappa. Ciò che hanno di speciale non cambia: un fix scadente è una **condizione, non un evento**, quindi cancellarne uno mentre il fix è ancora scadente lo fa solo riapparire. Il Toolkit attende perciò che il fix torni e **resti** prima di ogni tentativo, e un tentativo trattenuto non costa nulla. È una cosa diversa dalle guardie di precisione e di collegamento qui sotto — quelle sorvegliano la qualità misurata e aspettano che si **riprenda**, senza contare.

## 🛟 Alza il piatto per liberarsi

Un robot impantanato nell'erba folta di solito segnala **lame inceppate**; uno che tocca terra su un terreno irregolare
segnala **bloccato** o uno **slittamento ruote**. In entrambi i casi alzare il piatto di taglio normalmente è tutto quello che serve
per lasciarlo uscire.

Con questa opzione attiva, il ripristino diventa: **cancella l'errore → alza il piatto al massimo → riprendi**.
Poi torna alla tua altezza normale una volta che il robot ha tagliato **senza intoppi** per il tempo che hai
impostato — ogni nuovo errore fa ripartire quel conteggio, così il piatto non viene mai riabbassato direttamente nel punto
che l'aveva inceppato.

| Impostazione | |
|---|---|
| **Alza il piatto per liberarsi** | On/Off — **disattivo per impostazione predefinita**, perché cambia l'altezza di taglio sul tuo prato |
| **Tentativi con piatto alzato** | 1–5, predefinito **2** |
| **Torna all'altezza normale dopo** | Secondi di taglio senza intoppi, predefinito **90** |

- Usato **solo** per errori di inceppamento / blocco / slittamento. Un errore di paraurti, batteria, GPS o telecamera non alza mai il
  piatto — un piatto più alto non risolve nessuno di quelli.
- **Limitato di proposito.** Esauriti i tentativi il Toolkit si ferma, lascia il robot in pausa e
  ti avvisa. Una lama davvero inceppata, o un robot davvero bloccato anche alla massima altezza, non
  deve essere ritentato all'infinito.
- L'altezza viene **sempre rimessa a posto** — anche se il taglio finisce, se annulli, o se il Toolkit si riavvia
  a metà del salvataggio. Non viene mai lasciata alzata.
- Ogni alzata e ogni ritorno finiscono nel **Registro eventi** con le altezze e il numero del tentativo.

## Resistenza delle lame — inceppamento, blocco, sovracorrente, surriscaldamento

Rileva una lama in difficoltà o ferma **anche quando il robot segnala ancora di essere «In taglio»**.
Mette in pausa il robot e ripristina con le stesse impostazioni di cui sopra.

È questa che salva un motore delle lame dal cuocersi nell'erba bagnata e fitta.

## Paraurti bloccato (errore 44 / «E44»)

Il **falso allarme** più comune su queste macchine. Quando è attivo, il Toolkit **lo cancella e
riprende**, ritentando ogni pochi secondi — decidi tu quanti tentativi, oppure illimitati.

Dalla v1.45.0 aspetta prima il tempo di **Attesa prima del riavvio (secondi)**, come ogni altro errore. Prima
cancellava all'istante qualunque cosa avessi impostato lì, il che faceva sembrare rotta l'impostazione.

## Bloccato / resistenza («Si sta liberando»)

«Bloccato: si libera» è la **manovra propria** del robot: ha urtato qualcosa, indietreggia, gira e riprova — di solito libero in pochi secondi. **Ferma il robot quando incontra resistenza** gli concede prima **30 secondi** per liberarsi da solo, come fa l'app ufficiale, e lo mette in pausa solo se dopo è ancora bloccato. Tutte le versioni precedenti alla v2.2.3 lo mettevano in pausa nell'istante in cui compariva quello stato. Un codice di blocco lama (lama inceppata) viene comunque trattato subito. Il riavvio successivo lo decide la riga «Robot bloccato: sta cercando di liberarsi» in Blocchi, slittamenti e ostacoli.

Il registro eventi annota il momento in cui inizia: **Il robot ha incontrato resistenza — lo si lascia liberare**. Se lo vedi più volte al giorno nello stesso punto, quel punto ha un ostacolo o un bordo in cui il robot continua a impigliarsi.

## 🛰 Protezione precisione RTK

Mette in pausa il taglio quando **la qualità della posizione peggiora** — cielo poco visibile, posizione che deriva — e riprende
quando si ripristina, così non taglia mentre non è sicuro di dove si trova.

La protezione funziona da sola: nulla nelle Impostazioni deve essere attivo. Scegli tu gli inneschi:

- un cursore **«precisione peggiore di»**
- **pausa su fix Float** (la lettura Float del robot, circa 40 cm)
- **pausa su Nessuna posizione** (nessuna posizione satellitare, o solo GPS semplice preciso al metro). Giudicata da due letture: l'indicatore di posizionamento del robot e lo stato del ricevitore RTK stesso, richiesto dalla protezione ogni pochi secondi — una lettura recente Fisso o Float del ricevitore conta come posizione, perché l'indicatore da solo mostra Solo GPS per 5-30 secondi dopo ogni partenza dalla base mentre il ricevitore resta Fisso con precisione centimetrica (v2.2.2)

Le due regole aggiuntive sono in grigio finché la protezione stessa non è attiva — un’opzione non è mai attivabile
senza l’interruttore di cui ha bisogno, e un tocco su un’opzione in grigio nomina quell’interruttore. La finestra
mostra dal vivo cosa la protezione vede e farebbe, ogni pausa è confermata dallo stato In pausa del robot stesso, e una
pausa che la protezione ha trattenuto (nel raggio di esclusione della base, durante l’aggancio) o non ha potuto
confermare viene scritta nel registro eventi.

Le soglie possono essere impostate **per zona o per corridoio** — severe accanto a una strada, permissive in campo aperto —
con un **raggio di tolleranza attorno alla base** dove il controllo viene saltato (la posizione è normalmente scadente
proprio alla base, e senza la tolleranza il robot non potrebbe mai uscire). Vedi
**[Mappe di calore RTK e collegamento](RTK-and-Link-Heat-Maps-it)**.

Ogni pausa e ogni ripresa vengono **registrate con la posizione e la precisione** di quel momento.

## 📡 Protezione collegamento RTK

Una protezione **separata e indipendente** che mette in pausa il taglio nel momento in cui **il collegamento radio tra la
stazione base RTK e il robot cade**.

È il caso in cui un robot smette di ricevere le correzioni e **deriva fuori dai confini**,
ed è un problema diverso da una posizione satellitare scadente — ecco perché è una protezione diversa.

- **Si ferma sul posto**, aspetta, e **riprende da sola** una volta che il collegamento è tornato stabile.
- Di proposito **non rientra alla base da sola**, perché anche il rientro ha bisogno del collegamento.
- Opzionale: *pausa anche quando il collegamento è solo debole*, non solo quando è caduto del tutto.
- **Per zona e per corridoio:** le zone d'ombra LoRa seguono il terreno, e in molte di esse il robot
  si orienta bene con la telecamera — quindi ogni zona o corridoio può essere impostato su **Pausa normale**, **Solo con
  perdita totale** (ignora lì un collegamento debole), oppure **Non mettere mai in pausa qui**. Dove si sovrappongono vince
  la più severa, e un'impostazione per zona può solo essere più permissiva di quella globale.
- **Salta vicino alla base:** una base in un garage o in un fienile è una zona d'ombra permanente; puoi dire alla
  protezione di lasciare in pace il robot entro una certa distanza da lei, così smette di restare bloccato proprio
  nell'unico posto da cui deve poter uscire.

Entrambe si impostano nella 📡 **Mappa di calore collegamento ⚙️** della mappa — vedi
**[Mappe di calore RTK e collegamento](RTK-and-Link-Heat-Maps-it)**.

Usala insieme alla protezione precisione, da sola, oppure nessuna delle due — collaborano, quindi non si
contendono mai il momento in cui riprendere. Ogni pausa e ogni ripresa vengono registrate con la posizione e
i valori del collegamento.

## Batteria scarica (#31) → torna alla base

Un errore di batteria scarica manda il robot a **ricaricarsi e poi riprendere da solo**, invece di lasciarlo
abbandonato da qualche parte nel giardino.

---

## 🏠 Il «torna alla base in caso di errore» del robot stesso

Il tuo robot ha una **sua** impostazione che lo manda a casa nel momento in cui incontra un errore qualsiasi. È la stessa
impostazione dell'app ufficiale Lymow, e ora il Toolkit la mostra e la imposta (**Impostazioni → Sicurezza**)
così le due non possono mai essere in disaccordo.

**Ha la precedenza sulla ripresa automatica, e vince sempre.** Il robot agisce entro pochi secondi da un errore, mentre
la ripresa automatica aspetta di proposito (15 secondi per impostazione predefinita) prima di cancellare e riprendere. Quindi con questa
attiva, il risultato abituale è un robot trovato **in carica sulla base con un taglio incompiuto** invece di
uno che è ripartito da solo.

- Lasciala **attiva** se preferisci che un robot in difficoltà si parcheggi al sicuro a casa.
- **Disattivala** se vuoi che la ripresa automatica lo faccia ripartire dove si è fermato.

Dato che le due non possono funzionare insieme, **attivare Attiva pausa automatica di sicurezza la disattiva sul
robot** — lo invia davvero, e mostra l'interruttore bloccato su Off con il motivo. Prima della v1.45.0 il
Toolkit diceva di averlo fatto ma non inviava nulla, così il robot continuava a tornare a casa da solo mentre
lo schermo diceva il contrario.

In entrambi i casi, il Toolkit registra il passaggio di consegne nel registro eventi.

**Se poi rimandare fuori il robot è una decisione tua, non del Toolkit.** Dalla v1.46.2, un
taglio incompiuto viene ripreso dopo la ricarica solo quando **Attiva ricarica automatica e riprendi** è attivo
(**Impostazioni → Ricarica automatica**, memorizzato sul robot) — ed esce al **tuo** livello di «Riprendi dopo la
ricarica al». Con quell'impostazione disattivata, il taglio resta parcheggiato finché non lo riprendi tu.

**Il rientro è un'istruzione.** Se mandi il robot a casa con il pulsante Base, resta a casa anche
con ricarica automatica e riprendi attivo. Solo **Riprendi**, o l'avvio di un nuovo taglio, lo manda di nuovo
fuori. Prima della v1.46.2 il Toolkit poteva farlo uscire di nuovo da solo una volta ricaricato — anche
quando l'avevi fatto rientrare di proposito, per toglierlo dalla pioggia.

## 📡 Segnale RTK debole (#15)

Il segnale RTK debole è una **condizione, non un evento isolato**. Cancellare l'errore mentre il segnale è ancora
debole lo fa semplicemente ricomparire, quindi dalla v1.46.2 il ripristino **aspetta che la posizione torni e resti
stabile** prima di cancellare. I tentativi trattenuti durante l'attesa **non contano nel tuo limite di tentativi**, così un
robot che perde la posizione sotto un albero per qualche minuto non viene dato per perso dopo tre tentativi.

Il suo interruttore e il numero di tentativi stanno con gli altri controlli RTK, in **Mappa di calore precisione** sulla Mappa — non
nell'elenco Avvisi ed errori.

## Cosa viene registrato

Ogni pausa di sicurezza, ripresa automatica e tentativo finisce nel **Registro eventi** in
**[Dati avanzati](Advanced-Data-Tab-it)**, con data e ora, la posizione e le letture che
l'hanno attivato. Le azioni di sicurezza vengono **sempre** registrate, anche se hai disattivato il flusso
generale di errori/avvisi.

**Il registro viene conservato su disco.** Sopravvive a riavvii, aggiornamenti e alla chiusura del browser — così «cosa ha
fatto il Toolkit alle 3 di notte?» è una domanda a cui puoi davvero rispondere la mattina dopo.

**📋 Copia** su quel registro è ciò da allegare a una segnalazione di bug.

## Configurazione iniziale consigliata

| Protezione | Consigliato |
|---|---|
| Cancellazione automatica paraurti bloccato (E44) | **On** — è quasi sempre un falso allarme |
| Riavvii dei guasti | Ora tutto si riavvia per impostazione predefinita — disattiva i guasti che preferisci esaminare tu stesso, e mantieni i **Tentativi** globali modesti (una manciata, non decine) |
| Resistenza delle lame | **On** |
| Protezione precisione RTK | **On**, permissiva a livello globale, severa nelle zone vicino a strade o dislivelli |
| Protezione collegamento RTK | **On** se ti è mai capitato che il robot andasse offline a metà taglio — poi escludi le zone d'ombra specifiche che hai confermato sulla mappa di calore collegamento |
| Batteria scarica → base | **On** |
| Alza il piatto per liberarsi | **On** se tagli erba alta o terreno irregolare — 2 tentativi, ritorno dopo 90 s |

Inizia in modo prudente, poi guarda il **Registro eventi** dopo una settimana. Se una protezione mette in pausa
di continuo, il problema non è la protezione — ti sta dicendo qualcosa di vero su quel punto.

---

## ⚠️ Aiuta a migliorarlo

Il ripristino dagli errori ha bisogno di **riscontri dal mondo reale** — là fuori ci sono più codici di errore di quanti
un singolo prato ne produrrà mai. Se il tuo robot dà un codice e il Toolkit lo gestisce bene, o
lo gestisce male, per favore dillo:

- **Quale codice** era (il Registro eventi lo indica)
- **Cosa è successo** — si è ripristinato, è andato in loop, o si è arreso?
- **Cosa ti aspettavi**

Pubblicalo nel [gruppo Facebook](https://www.facebook.com/share/g/1Jc7YfPStf/) o apri una
[segnalazione](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose). È
davvero così che la logica di ripristino migliora.
