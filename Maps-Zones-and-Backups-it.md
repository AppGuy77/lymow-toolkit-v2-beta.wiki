🌐 [🇬🇧 English](Maps-Zones-and-Backups) · [🇳🇱 Nederlands](Maps-Zones-and-Backups-nl) · [🇩🇪 Deutsch](Maps-Zones-and-Backups-de) · [🇫🇷 Français](Maps-Zones-and-Backups-fr) · [🇪🇸 Español](Maps-Zones-and-Backups-es) · [🇩🇰 Dansk](Maps-Zones-and-Backups-da) · [🇫🇮 Suomi](Maps-Zones-and-Backups-fi) · [🇸🇪 Svenska](Maps-Zones-and-Backups-sv) · [🇨🇿 Čeština](Maps-Zones-and-Backups-cs) · [🇸🇰 Slovenčina](Maps-Zones-and-Backups-sk) · [🇭🇺 Magyar](Maps-Zones-and-Backups-hu) · [🇪🇪 Eesti](Maps-Zones-and-Backups-et) · [🇱🇻 Latviešu](Maps-Zones-and-Backups-lv) · [🇱🇹 Lietuvių](Maps-Zones-and-Backups-lt) · **🇮🇹 Italiano** · [🇵🇹 Português](Maps-Zones-and-Backups-pt)

# Mappe, zone e backup

La tua mappa — zone, corridoi, aree vietate, la base e la stazione base RTK — vive sul robot e nel tuo
account Lymow. Il Toolkit la legge dal vivo, la disegna con precisione e ti dà strumenti di backup e
ripristino che l'app ufficiale non ha.

> **Il Toolkit non crea né modifica la geometria della mappa.** Disegnare le zone, dividerle e unirle
> e impostare le aree vietate si fa ancora nell'app ufficiale Lymow (è un lavoro di mappatura via
> Bluetooth). Quello che il Toolkit aggiunge è tutto ciò che sta *attorno* alla mappa: dare nomi, fare backup,
> ripristinare, copiare tra robot e tagliare su più mappe.

## Selezionare e tagliare le zone ✅

Tocca le zone sulla mappa per selezionarle, poi usa il pulsante flottante **Taglia**.

**Non ci sono limiti artificiali.** Il Toolkit ti lascia selezionare e tagliare **qualsiasi** zona — comprese
zone su più di una mappa e zone che hai appena unito nell'app ufficiale e che non hanno ancora un
nome. Le zone non vengono mai disabilitate come «irraggiungibili». Una zona si può tagliare ogni volta che il **robot**
la ha abilitata, la stessa regola che usa l'app ufficiale. Se il robot davvero non riesce a raggiungere
un punto, è *lui* a riportare «Zona non raggiungibile» — quella decisione spetta al firmware
Lymow, non al Toolkit.

**La tua selezione sopravvive alla chiusura dell'app.** Dalla v1.46.2, se scegli le zone, avvii il taglio e poi
chiudi il Toolkit, riaprendolo le zone selezionate tornano **con i loro numeri di ordine di taglio**, per
tutto il tempo in cui il taglio è in corso. Vengono ripristinate solo le zone che esistono sulla mappa attualmente caricata, e un
taglio avviato dall'app ufficiale viene ripristinato dall'elenco zone del robot stesso. Una volta finito il taglio,
non viene ripristinato nulla — un'attività conclusa non ridisegna mai la sua selezione.

## Rinominare una zona ✅ — senza Bluetooth

Seleziona **una** zona e premi **Rinomina…**. Il nome viene inviato al robot tramite il cloud — lo
stesso canale che usa l'app ufficiale — e il Toolkit poi **rilegge la mappa** e conferma
che il nuovo nome è stato davvero applicato prima di dirti che ha funzionato.

È utile soprattutto per una zona appena unita che non ha ancora un nome, così potrai sceglierla
facilmente in seguito. La rinomina compare anche nell'app ufficiale.

## 🧩 Usa più mappe — taglia su più di una mappa 🧰

Il robot tiene **una sola mappa attiva alla volta**, ed è per questo che l'app ufficiale non può affatto tagliare su più
mappe. Il Toolkit aggira il problema:

1. Attiva **Usa più mappe** e sovrapponi le zone di un'altra mappa salvata a quella attuale.
2. Tocca le zone su **entrambe** le mappe, nell'ordine in cui vuoi che vengano tagliate.
3. Avvia il taglio — viene eseguito come **un unico lavoro**.

Dietro le quinte il Toolkit raggruppa le zone per mappa e le mette in sequenza: rientro alla base (un punto sicuro
comune a tutte le mappe), cambio della mappa attiva, taglio di quel gruppo, e avanti con il successivo.

> **Requisito:** entrambe le mappe devono usare la **stessa base di ricarica**. Possono usare **basi RTK diverse**
> *(v2.6-beta)*: ogni mappa salvata registra la base con cui è stata creata, e quando la sessione passa a una mappa
> creata con un'altra base, il Toolkit associa il robot a quella base, aspetta che il robot lo confermi
> e poi aspetta il collegamento RTK prima di tagliare. Se il robot rifiuta l'associazione, la sessione si ferma e
> ne spiega il motivo. Una proprietà grande con più basi può essere tagliata in un'unica sessione.

Dato che è il Toolkit a orchestrare tutto, deve restare in esecuzione per l'intera durata. C'è
un controllo **Interrompi** se hai bisogno di fermarlo a metà.

## 💾 Backup della mappa ✅

In **[Impostazioni](Settings-Tab-it)** → Mappe:

| Azione | Cosa fa |
|---|---|
| **Fai il backup della mappa attuale** | Salva una copia della mappa attuale del robot |
| **Dai un nome a un backup** | Scegline uno significativo — «Primavera, prima dell'unione» |
| **Ripristina** | Rimanda una mappa salvata sul robot — e associa la base RTK con cui è stata creata, se è diversa da quella associata adesso |
| **Copia tra robot** | Sposta una mappa su un secondo robot che condivide la stessa stazione base RTK |

Puoi anche scegliere quale **corridoio** usa un backup al momento del ripristino.

### Quando fare il backup

- **Prima di rimappare o unire le zone** nell'app ufficiale. Gli errori di mappatura sono dolorosi da
  annullare, mentre un backup richiede pochi secondi.
- **Prima di un aggiornamento firmware.**
- **Prima di disinstallare il Toolkit**, se vuoi conservarne delle copie (vedi
  **[Disinstallazione](Uninstalling-it)**).
- Ogni tanto, così, per sicurezza. La tua mappa rappresenta ore vere passate a camminare lungo il confine.

### Ripristino

Il ripristino sostituisce la mappa attuale del robot. Il robot dovrebbe essere **inattivo e alla base** quando lo
fai. Dopo un ripristino, lascia che il Toolkit rilegga la mappa — vedrai le zone ridisegnarsi — prima di
avviare un taglio.

Ogni backup nell'elenco mostra la **base RTK** con cui è stato creato e se è la base a cui il
robot è associato adesso *(v2.6-beta)*. Ripristinare una mappa creata con una base diversa associa quella base
automaticamente, con lo stesso comando che invia l'app Lymow quando abbini una base; il Toolkit aspetta che
il robot lo confermi e ti comunica il risultato. Se il robot rifiuta, resta sulla sua base
attuale.

> ⚠️ **Copiare una mappa su un altro robot funziona solo se entrambi i robot usano la stessa stazione base RTK**, perché
> le coordinate della mappa sono relative alla posizione reale di quella stazione base. Copia una mappa su un robot
> con una stazione base diversa e le zone finiranno nel posto sbagliato sul terreno.

## Dove risiedono i dati della tua mappa, e perché sono sensibili

La tua mappa è il **confine GPS della tua proprietà**. Il Toolkit la conserva sul tuo computer:

| Piattaforma | Posizione |
|---|---|
| Windows | `C:\ProgramData\Lymow` |
| macOS / Linux | dentro la cartella di installazione |
| Docker | la cartella `./data` accanto a `docker-compose.yml` |
| Home Assistant | la cartella dati persistente dell'add-on |

> 🔒 **Non incollare mai dati grezzi della mappa o GPS in una segnalazione pubblica, un post su un forum o un commento su Facebook.**
> È la posizione di casa tua. Vedi
> **[Segnalare bug e problemi di sicurezza](Reporting-Bugs-and-Security-it)**.

## Allineare la foto satellitare 🧰

Le immagini satellitari sono di solito spostate di qualche metro, e questo fa sembrare sbagliate le tue zone anche
quando sono perfette. Sulla mappa, clicca **🔓 Blocca / allinea immagini**, trascina la **foto** finché
non coincide con le tue zone reali, poi bloccala di nuovo.

**Le tue zone non si spostano mai — si muove solo l'immagine di sfondo.** L'allineamento viene ricordato per ogni
robot.


### 🗺️ Nomi delle strade sulla mappa satellitare *(v1.46)*

Con **Satellite** e **Mappa stradale** entrambi attivi ottieni una vista ibrida: strade e nomi dei luoghi
disegnati sopra la foto aerea, così vedi il prato e capisci comunque quale strada è quale. Con
il satellite disattivato, la Mappa stradale fa da sfondo come prima. Con entrambi disattivati hai uno sfondo semplice che
funziona completamente offline.

Le etichette non vengono mai spostate dall'**🔓 allineamento delle immagini** — quello sposta la *foto* per farla coincidere con le tue
zone, e le etichette sono già al posto giusto.


## Sicurezza con più robot 🔒

La mappa di ogni robot è tenuta rigorosamente separata. **Nessuna modifica alla mappa, e nessun taglio, può essere inviato finché non è arrivata
la mappa dal vivo di quel robot** — così un comando non può mai agire sulla mappa di un altro robot, cosa che potrebbe
far perdere la posizione a un robot.

Dalla v1.46.2 l'area della mappa non resta più vuota nel frattempo. La tua **ultima mappa salvata per questo
robot** viene disegnata subito, con l'etichetta *«Mostro la tua ultima mappa salvata — in attesa della mappa attuale del robot prima di qualsiasi modifica…»*, e viene sostituita nel momento in cui arriva quella dal vivo. Ogni azione sulla mappa
resta bloccata fino ad allora, esattamente come prima — puoi guardare, ma non puoi cambiare nulla né
avviare un taglio su una mappa che il robot non ha confermato.

Se quel flusso si interrompe, il Toolkit ora **richiede di nuovo la mappa da solo** invece di restare su
«Caricamento della mappa attuale di questo robot…» all'infinito. Quello stato era più frequente subito dopo
un aggiornamento, e per sbloccarlo bisognava aprire l'app ufficiale.
