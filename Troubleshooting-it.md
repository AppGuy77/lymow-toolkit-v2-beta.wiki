🌐 [🇬🇧 English](Troubleshooting) · [🇳🇱 Nederlands](Troubleshooting-nl) · [🇩🇪 Deutsch](Troubleshooting-de) · [🇫🇷 Français](Troubleshooting-fr) · [🇪🇸 Español](Troubleshooting-es) · [🇩🇰 Dansk](Troubleshooting-da) · [🇫🇮 Suomi](Troubleshooting-fi) · [🇸🇪 Svenska](Troubleshooting-sv) · [🇨🇿 Čeština](Troubleshooting-cs) · [🇸🇰 Slovenčina](Troubleshooting-sk) · [🇭🇺 Magyar](Troubleshooting-hu) · [🇪🇪 Eesti](Troubleshooting-et) · [🇱🇻 Latviešu](Troubleshooting-lv) · [🇱🇹 Lietuvių](Troubleshooting-lt) · **🇮🇹 Italiano** · [🇵🇹 Português](Troubleshooting-pt)

# Risoluzione dei problemi

Inizia da qui. La maggior parte dei problemi rientra in una di queste categorie.

---

## La mappa sembra sbagliata, o il mio robot non c'è

**Prima della v1.49.1**, se la mappa del tuo robot non era ancora arrivata, il Toolkit poteva disegnare un **backup salvato in precedenza** — a volte vecchio di mesi — senza nulla che lo segnalasse. Non lo fa più: i backup servono solo per il ripristino. Se la mappa non può essere mostrata, ora il Toolkit ti dice perché (in sospensione, riconnessione in corso, un'altra app che tiene la connessione cloud del tuo account, o un accesso scaduto), e quando mostra la copia dal tuo account Lymow dice quanto è vecchia quella copia.

**L'icona del robot mancante** su una mappa altrimenti corretta era un difetto separato, anch'esso risolto nella v1.49.1: un robot fermo nel punto di origine della sua mappa riportava la posizione in un modo che la mappa scartava. Se l'icona manca ancora dopo l'aggiornamento, ora la mappa dirà che non è stata riportata alcuna posizione — alcuni robot ne riportano una solo mentre tagliano.

## «Refresh Token has expired» / il Toolkit sembra collegato ma non funziona nulla

Il tuo accesso Lymow è scaduto. Il cloud di Lymow dà a ogni accesso una durata di circa un mese e nulla qui può prolungarla.

**Dalla v1.49** il Toolkit lo dice e mostra da solo la schermata di accesso, con email e regione già compilate — accedi e hai finito. Spunta **Resta connesso** già che ci sei e non lo chiederà più ([come viene protetto](First-Run-and-Sign-In-it)).

**Sulla v1.48.2 e precedenti** non aveva modo di dirtelo: l'elenco dei robot falliva, i pulsanti non facevano nulla, e la soluzione era **Esci** (in alto a destra) e accedere di nuovo — l'unica azione che cancellava l'accesso salvato.

Nulla sul robot viene toccato, e il collegamento da fuori casa salvato continua a funzionare, quindi puoi accedere da dovunque tu sia.

## 🌐 Non riesco proprio ad aprire la dashboard

**1. È davvero in esecuzione?**

| Piattaforma | Controllo |
|---|---|
| Windows | `Get-Service LymowToolkit` in PowerShell — oppure usa l'icona **Lymow Tray** |
| Linux | `sudo systemctl status lymow` |
| macOS | la finestra del Terminale con `./lymow` è ancora aperta? |
| Docker | `docker compose ps` e `docker compose logs --tail 50` |
| Home Assistant | la pagina dell'add-on deve dire **Avviato** |

**2. L'host stesso riesce a raggiungerlo?**

```bash
curl -v http://localhost:8787
```

- **Funziona in locale, fallisce dagli altri dispositivi** → firewall o IP sbagliato → sezione qui sotto.
- **Fallisce anche in locale** → controlla i log:
  - Windows: `C:\ProgramData\Lymow\logs\service.log`
  - Linux: `sudo journalctl -u lymow -n 50`
  - Docker / HA: `docker compose logs --tail 50` / la scheda **Log** dell'add-on
  - Cerca `Uvicorn running on http://0.0.0.0:8787` — se quella riga manca, non è mai partito, e l'errore sopra di essa spiega perché.

**3. Usi Docker e funziona su `localhost` ma è rifiutato dal telefono?**
Quasi sicuramente stai usando il file compose sbagliato. Linux/NAS/Pi usano `docker-compose.yml`; Docker Desktop su macOS/Windows usa `docker-compose.desktop.yml`. Vedi **[Installazione con Docker](Install-Docker-it)**.

---

## 📱 Funziona sul computer, non dal telefono

1. **Indirizzo giusto?** Usa l'**IP LAN** del computer, non `localhost`: `ipconfig` (Windows) · `hostname -I` (Linux) · Impostazioni di Sistema → Wi-Fi → Dettagli (macOS).
2. **Stesso Wi-Fi?** I telefoni adorano passare in silenzio alla rete cellulare, o a una rete ospiti isolata dal resto della LAN.
3. **Firewall** — il colpevole più comune:
   - **Linux:** `sudo ufw status verbose`; se la 8787 non è consentita:
     `sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload`
   - **Windows:** accetta la richiesta di Docker/Windows, oppure in un PowerShell con privilegi elevati:
     `New-NetFirewallRule -DisplayName "Lymow 8787" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 8788`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8788`
     (L'installer `.msi` aggiunge queste regole per te — se le hai rimosse, questo le ripristina.
     La 8788 porta l'immagine della telecamera WiFi ai browser sugli altri PC della tua rete.)
   - **macOS:** Impostazioni di Sistema → Rete → Firewall → consenti le connessioni in entrata.

---

## 🔑 Problemi di accesso

**Il mio robot non compare nell'elenco.**
Nove volte su dieci è la **regione sbagliata**. Usa **Esci** nell'intestazione, poi accedi di nuovo scegliendo **US**, **Europa**, **Sydney** o **Hong Kong** — quella in cui è stato creato il tuo account Lymow.

**L'accesso con Google o Apple non si completa.**
- Stai guardando da un **telefono o da un altro computer**? Il browser di accesso gira sul **computer del Toolkit**, quindi il gestore di password del telefono non può compilare i campi — digita la password una volta.
- **Apple da un telefono o da un altro computer:** usa l'email e la password del tuo account Apple più il codice a 6 cifre. L'opzione **Accedi con iPhone** di Apple viene proposta solo quando l'accesso avviene sul computer del Toolkit stesso.
- La finestra di accesso che **si chiude da sola** è normale. Torna alla scheda del Toolkit; di solito sei già dentro.
- Su un **server Linux senza monitor** l'accesso usa un Chromium sulla macchina. Se non è stato possibile installarlo, usa **email/password** — non ha bisogno di nulla di tutto questo.
- Vedi **[Primo avvio e accesso](First-Run-and-Sign-In-it)**.

**Ho dimenticato la password della dashboard.**
Usa **Password dimenticata?** nella schermata di blocco. Cancella la password così puoi impostarne una nuova e, per sicurezza, scollega anche il Toolkit dal tuo account Lymow — così nessuno può arrivare al tuo robot solo con una nuova password. Dopo accedi di nuovo a Lymow; mappe, backup e impostazioni vengono conservati.

Finché non accedi di nuovo a Lymow, i tagli programmati e le protezioni di sicurezza sono fermi.

---

## 🔌 «Un'altra app sta usando questo account» / continua a scollegarsi

**Il cloud Lymow consente una sola connessione per account.** Se l'app ufficiale del telefono, una seconda installazione del Toolkit (ad esempio un NAS *e* un add-on Home Assistant) o un'altra integrazione sono collegate nello stesso momento, si buttano fuori a vicenda a turno.

Il Toolkit se ne accorge e lo gestisce con garbo — lo dice nell'intestazione, si fa da parte invece di contendersi la connessione e registra ogni caduta nel **Registro eventi**. I comandi come l'interruttore della luce superano una breve interruzione invece di fallire.

**La soluzione:** esegui **una sola** istanza del Toolkit e chiudi l'app ufficiale Lymow quando non la stai usando attivamente.

L'intestazione distingue anche **«riconnessione…»** da una connessione inattiva ma sana, così puoi capire la differenza tra un problema vero e un momento di calma.

---

## 🎯 Una zona viene tagliata con il motivo o le impostazioni sbagliate

Prima della v1.50.3, avviare un taglio poteva cancellare in silenzio parte delle impostazioni di una zona memorizzate sul robot (il robot sostituisce le impostazioni di una zona per intero, e il Toolkit ne scriveva solo una parte) — una zona con angolo personalizzato veniva tagliata con il motivo globale. La v1.50.3 corregge le scritture, ma una zona già cancellata resta cancellata finché non viene scritta di nuovo: **apri le impostazioni di quella zona e premi Salva una volta**. Il registro eventi mostrerà allora «Impostazioni della zona inviate» e «Impostazioni della zona confermate sul robot» con tutto ciò che la zona userà davvero.

## 📷 La telecamera non parte

1. **Il robot è sveglio?** Un robot alla base, in sospensione, non può alimentare la telecamera. Sveglialo e prova con il robot **fuori dalla base**.
2. **Wi-Fi o 4G.** Il percorso gratuito della telecamera via Wi-Fi funziona solo quando il **Toolkit è sulla stessa rete del robot**. Installato altrove, la telecamera usa sempre il **4G — dati cellulare**. La riga di stato ti dice quale stai usando.

2b. **IL TUO ROUTER DEVE CONSENTIRE IL MULTICAST.** È di gran lunga la causa più comune di «la telecamera Wi-Fi non si collega mai, passa sempre al 4G» — e sembra esattamente una telecamera rotta, sul Toolkit **e** sull'app ufficiale Lymow. La telecamera Wi-Fi è un **collegamento diretto tra il tuo telefono/PC e il robot**, e i due si trovano tramite **multicast** (mDNS). Se il router blocca o taglia il multicast tra i dispositivi wireless, non possono mai incontrarsi, quindi l'immagine non parte mai. Controlla queste impostazioni sul router (i nomi variano da marca a marca):

   | Impostazione | Valore |
   |---|---|
   | **Enable multicast routing** (LAN → IPTV) | **Enable** |
   | **IGMP Snooping** (Wireless → Professional) | **Enable** |
   | Default IGMP version | IGMP v3 |
   | Enable Fast Leave | Enable |

   Un esempio funzionante (Asus/Asuswrt-Merlin): *multicast routing = Enable, IGMP Snooping = Enable, IGMP v3, Fast Leave = Enable, UDP Proxy = 0*. **Disattivare IGMP Snooping rompe la telecamera Wi-Fi** — deve essere attivo, insieme al multicast routing.

   Assicurati anche che il robot e il tuo telefono/PC siano sulla **stessa rete** — non una rete ospiti o IoT, che la maggior parte dei router isola di proposito da tutto il resto.

   Quando succede, non c'è nulla che non va nel tuo robot o nel Toolkit: **il 4G continua a funzionare** perché passa dal cloud invece che dalla tua rete.

2c. **Un segnale Wi-Fi DEBOLE è un problema diverso.** Se il Toolkit dice *«Segnale Wi-Fi troppo debole per il video»* con un valore pari o inferiore a **-75 dBm**, nessuna impostazione del router può aiutare — il Wi-Fi del robot è troppo debole per trasportare un flusso video da dove si trova. Avvicina il robot, aggiungi un access point / ripetitore vicino al prato, oppure usa il 4G per la telecamera. (Telemetria e comandi sono minuscoli e sopravvivono a un collegamento debole ben oltre il punto in cui il video si ferma.)
3. **Forzarlo.** Il controllo **Collegamento telecamera** (Auto / Wi-Fi / 4G) ti lascia scegliere. Se il tuo
   robot va solo in cellulare, imposta **4G**. La scelta è per robot ed è condivisa dalla scheda Controllo
   remoto, dalla telecamera della Panoramica e dalla griglia, su ogni dispositivo da cui accedi.
3b. **Un'immagine rifiutata dice perché.** Quando il Toolkit non mostra un'immagine WiFi, lo stato indica il
   motivo — per esempio che il robot non ha ancora comunicato il proprio indirizzo e il record del cloud per lui
   è l'indirizzo di un altro robot — e riprova da solo appena il robot risponde. Il consiglio generico
   «stessa rete / multicast» compare solo quando non ha risposto proprio nulla.
3c. **«Tramite Toolkit» è il relay** (v2.1.8). Da fuori casa, attraverso Home Assistant o Nabu Casa, oppure
   quando il collegamento diretto non si è formato, il Toolkit preleva l'immagine della telecamera sulla tua
   rete di casa e te la ritrasmette. Se lo stato dice *«WiFi tramite Toolkit rifiutato: …»*, le parole che
   seguono sono il motivo indicato dal Toolkit stesso — per esempio il disco dati pieno (il Toolkit indica
   il suo spazio libero). Un iPhone che mostra **«Tocca per avviare l'immagine dal vivo»** significa che è il
   telefono stesso a bloccare la riproduzione automatica (Risparmio energetico): toccalo. Un PC Windows su una
   pagina `http://` semplice riproduce il relay via WebRTC attraverso la porta 8788 del computer del Toolkit;
   *«non ha raggiunto la porta video del computer del Toolkit»* significa che quella porta è bloccata nel
   firewall del computer del Toolkit (l'installer per Windows la apre; a Docker Desktop servono le mappature
   `8788` del file compose).
4. **Riprova una volta da solo** sul 4G, poi dice chiaramente che non è riuscito a partire invece di girare all'infinito. Un flusso che si interrompe a metà dice **«connessione persa»**.
5. **Su macOS o Linux, prima della v1.44.0, la telecamera Wi-Fi non ha mai funzionato.** Un componente necessario (ffmpeg) non veniva installato, quindi ripiegava in silenzio sul **4G — dati cellulare**, a ogni sessione. Aggiornare risolve il problema — e dalla v1.50.2 ffmpeg non viene più usato affatto: la telecamera Wi-Fi funziona con un assistente molto più piccolo (go2rtc) che l'installer configura per te, avvisandoti se non ci riesce.
6. **Su macOS, installa con `sudo`.** Senza, il Toolkit gira come normale app in background, e macOS impedisce a queste di raggiungere i dispositivi sulla tua rete — la telecamera fallisce con **«No route to host»** anche se il robot è raggiungibile. Vedi **[Installazione su macOS](Install-macOS-it)**.

Dalla v1.44.0 il Toolkit dice *perché* la telecamera ha fallito invece di dare sempre la colpa al Wi-Fi — un componente mancante, un robot irraggiungibile e un flusso rifiutato ora si leggono in modo diverso.

Vedi **[Scheda Controllo remoto](Remote-Tab-it)**.

---

## 🌍 Il codice QR mostra solo il mio indirizzo IP locale

La schermata per il telefono mostra `http://192.168.x.x:8787` e il collegamento da fuori casa non compare mai.

Il collegamento da fuori casa ha bisogno di un piccolo programma di supporto. È incluso su Windows, Docker e Home Assistant, e viene scaricato quando installi su **Linux o macOS** — quindi se quel download non si è completato, l'accesso da fuori casa non poteva partire. Prima della **v1.46.3** nulla lo diceva, ed è per questo che sembrava semplicemente un collegamento lento.

**Aggiorna alla v1.46.3 o successiva.** Il Toolkit installa l'assistente da solo all'avvio e ogni volta che riattivi l'accesso da fuori casa, verifica che funzioni prima di usarlo, e la schermata per il telefono ora ti dice se lo sta scaricando o perché non riesce a partire. Non c'è nulla da installare a mano.

Altre due cose da controllare: devi essere **connesso al tuo account Lymow** perché il collegamento venga creato, e l'interruttore **Accesso da fuori** (accanto al pulsante QR) deve essere attivo. Tutti i dettagli in **[Accesso remoto e telefono](Remote-Access-and-Phone-it)**.

---

## 🔁 Il segno di Accesso da fuori casa continua ad alternare tra Avvio e Servizio non in esecuzione

Il segno accanto all’interruttore **Accesso da fuori casa** alterna ogni pochi secondi tra ⌛ Avvio e ❌ Servizio non in esecuzione, eppure l’indirizzo mower-xxxx si apre ancora sul telefono.

Prima della **v2.5.1-beta** il relay teneva una sola chiave per account Lymow. Con due toolkit collegati allo stesso account — un add-on di Home Assistant e un PC, o un PC nuovo mentre il vecchio è ancora in esecuzione — ognuno buttava fuori l’altro dal relay circa ogni 30 secondi, e il tuo indirizzo continuava a funzionare da quello che lo teneva in quel momento. Il toolkit che lampeggiava era quello rifiutato.

**Aggiorna alla v2.5.1-beta o più recente.** Ora entrambi i toolkit restano registrati e il segno dice cosa succede davvero: **Chiave rifiutata dal relay — nuova registrazione** si sistema da sola entro circa 30 secondi; **Indirizzo in uso da un altro Toolkit di questo account** significa che l’altro toolkit tiene il tuo indirizzo (può averlo uno solo alla volta, e questo ricontrolla ogni 30 secondi); **Relay non raggiungibile** significa che questo computer al momento non raggiunge il server relay. Se volevi usare un solo toolkit, esci da quello che non usi più, oppure disinstallalo. Tutti i dettagli in **[Accesso remoto e telefono](Remote-Access-and-Phone-it)**.

---

## 🗓️ Un taglio programmato non è partito

In ordine di probabilità:

1. **Il Toolkit non era in esecuzione** — computer spento, in sospensione, servizio fermo, container giù. Le programmazioni partono dal *tuo computer*. È la causa numero uno.
2. **Fuso orario** — **Impostazioni → Fuso orario** (una sezione propria dalla v1.45.0); le programmazioni partono a quell'ora locale, non nel fuso del browser o della macchina che ospita il Toolkit.
3. **Il robot non è riuscito a partire** — alla base con un errore, batteria scarica, o pioggia con «taglio con la pioggia» disattivato.
4. **Un'attività concatenata dello stesso giorno** stava ancora aspettando che il taglio precedente finisse.
5. **Conflitto di connessione** — vedi la sezione qui sopra.

Il **Registro eventi** in **[Dati avanzati](Advanced-Data-Tab-it)** dice quale delle cause è stata.

---

## 🌱 Freschezza / Calendario sembrano sbagliati o lenti

**Ci vuole un po' alla prima apertura.** Sta leggendo la tua storia **reale** dei tagli dal cloud Lymow, pagina per pagina. Inizia a caricarla appena ti colleghi e dopo la tiene in cache. Lasciare il Toolkit in esecuzione la mantiene aggiornata.

**Una zona che ho tagliato è ancora rossa.** La freschezza accredita solo le zone che un taglio **completato** ha effettivamente riportato come tagliate — non tira mai a indovinare. Un taglio interrotto, o un taglio che non ha riportato alcun elenco di zone, non colora nulla. È voluto: un verde troppo ottimista è peggio di un rosso vecchio.

**È tutto verde / è tutto rosso.** Controlla le soglie in giorni in **[Impostazioni](Settings-Tab-it)** e prova ad attivare/disattivare **Avanzate** (che include tutti i robot dell'account). Se è ancora chiaramente sbagliato, vale la pena [segnalarlo](Reporting-Bugs-and-Security-it).

---

## 🖌️ La colorazione dell'area tagliata sembra sbagliata

- **Quasi nulla colorato, anche se l'avanzamento dice 50-60%?** Era un bug, risolto nella **v1.45.1** — [aggiorna](Updating-it). Prima il Toolkit disegnava il rapporto del robot come una sottile traccia di punti invece delle aree che descrive, quindi si riempivano solo strisce strette e il prato aperto sembrava intatto.
- **La colorazione sembra molto più sottile di prima?** È voluto, dalla **v1.45.2**. Prima era disegnata circa quattro volte troppo larga — una fascia di circa 1,7 m per un robot che taglia 40 cm — e copriva le lacune. Ora è disegnata alla vera larghezza di taglio del robot, così le strisce saltate e le sovrapposizioni si vedono onestamente. L'area tagliata riempita in sé non è cambiata; arriva direttamente dal robot.
- **Verde ovunque tranne qualche chiazza dentro una zona?** Quelle chiazze sono corrette — il robot riporta i pezzi che ha dovuto saltare (ostacoli, terreno che non riusciva a raggiungere), e il Toolkit li mostra invece di fingere che la zona sia uniforme.
- **Una zona finita ora mostra lacune dove prima diventava tutta verde?** È voluto, dalla **v1.48.2**. Finire una zona prima riempiva tutta la sua forma, colorando anche terreno che il robot non aveva mai raggiunto. Ora la mappa mostra solo ciò che il robot ha riportato di aver tagliato, quindi una zona finita può sembrare a chiazze — e dove lo è, lo è anche il prato.
- Mostra la **sessione di taglio corrente** e **si cancella automaticamente quando inizia un nuovo taglio** — dal Toolkit, dall'app ufficiale o da una programmazione.
- Il **pulsante 🗑️** la cancella definitivamente finché non tagli di nuovo; quella cancellazione sopravvive ai riavvii.
- Disattivare l'interruttore **Area tagliata** la **nasconde** soltanto — la registrazione continua.
- La colorazione avviene solo dove il robot taglia davvero, quindi i corridoi restano blu e le aree vietate vuote. È corretto, non un bug.

---

## ⏸️ Il robot continua a mettersi in pausa (o non si mette mai in pausa)

**Si mette in pausa in continuazione in un punto.** Quel punto ti sta dicendo qualcosa di vero — controlla lì **[Mappa di calore collegamento e Mappa di calore precisione](RTK-and-Link-Heat-Maps-it)**. Se il robot si orienta davvero bene lì con la telecamera, imposta quella zona o quel corridoio su **Solo con perdita totale** o **Non mettere mai in pausa qui** (protezione collegamento), oppure dagli un limite di precisione più largo. Impostalo per *quel punto*, non globalmente.

**Si mette in pausa nell'istante in cui parte un taglio, anche con «Salta vicino alla base» impostato.** Risolto nella v1.41. Due difetti separati: l'impostazione non veniva mai applicata alla base, e il valore della protezione precisione non veniva mai salvato, quindi tornava a 0 a ogni riconnessione e riavvio. Aggiorna, poi ricontrolla che il valore sia ancora lì dopo un riavvio.

**Non esce dalla base.** Se la base si trova in un garage, in un capanno o attaccata alla casa, la posizione satellitare e il collegamento radio sono entrambi scarsi proprio lì. Alza **Salta vicino alla base** — entrambe le protezioni ce l'hanno, fino a 100 m.

**Si è messo in pausa pochi secondi dopo aver lasciato la base con «Solo GPS» sullo schermo, e l'app ufficiale diceva Fisso.** Prima della v2.2.2 la protezione di precisione giudicava solo l'indicatore di posizionamento del robot, e quell'indicatore mostra Solo GPS per 5-30 secondi dopo ogni partenza mentre il ricevitore RTK resta Fisso con precisione centimetrica. Dalla v2.2.2 il verdetto viene da entrambe le letture: aggiorna. Se succede ancora, apri i registri RTK: una riga con **Qualità pos.** 1 e **RTK** 2 è quel calo, garantito dal ricevitore; una riga con **Posizione** 0 o 1 e **RTK** 0 è una vera perdita di posizione in quel punto.

**Ho impostato un limite largo e si mette ancora in pausa.** Nelle versioni precedenti alla v1.39, una lettura molto scarsa faceva considerare al Toolkit gran parte della proprietà in una volta sola e applicare il limite più severo trovato ovunque, quindi un limite largo impostato per quel punto preciso non poteva mai avere effetto. Aggiorna. Controlla anche che nulla che si *sovrappone* a quel punto abbia un'impostazione più severa — vince sempre la più severa.

**Non si mette mai in pausa.** Verifica che l'interruttore principale della protezione sia attivo nella finestra ⚙️, e che il Toolkit sia davvero in esecuzione — le protezioni funzionano solo mentre lo è.

**Pause casuali, entrambe le guardie RTK spente, niente dall'app ufficiale, Riprendi funziona sempre.** Era la regola di resistenza. Il robot segnala «bloccato: si libera» ogni volta che indietreggia e gira per superare qualcosa, e tutte le versioni precedenti alla v2.2.3 lo mettevano in pausa nell'istante in cui compariva quello stato — interrompendo una manovra che il robot avrebbe completato da solo — e, con la ripresa automatica spenta, restava poi in pausa senza codice di guasto (quindi senza notifica dell'app). I punti con RTK scarso peggiorano le cose: lì il robot devia e slitta di più. Dalla v2.2.3 la regola concede prima al robot **30 secondi** per liberarsi da solo, come fa l'app ufficiale. Aggiorna, poi apri il registro eventi: ogni riga **Taglio in pausa** dice ora **chi l'ha messo in pausa** — il Toolkit (e quale regola, guardia o pulsante) oppure «non comandato dal Toolkit», cioè il robot si è fermato da solo o l'ha fatto un'altra app. Quella riga è la prima cosa da leggere per ogni pausa inattesa.

## 🎮 Il controllo remoto ha terminato il mio taglio

Risolto nella v1.41. Uscire dal controllo manuale annullava il taglio e ne scartava l'avanzamento. Ora invece **mette in pausa** il taglio, quindi premi **Riprendi** e continua.

Dalla v2.2.3 quella pausa avviene solo se il robot era davvero sotto controllo remoto. Anche le azioni stop, rientro alla base e annulla di Home Assistant fanno uscire il robot dalla modalità remota per sicurezza, e prima della v2.2.3 quel passaggio metteva in pausa un robot che stava semplicemente tagliando. Il registro eventi riporta **Controllo remoto abbandonato — taglio in pausa** oppure **Controllo remoto abbandonato — il taglio non è stato messo in pausa**.

## 🔒 «Controllo aggiornamenti non riuscito — certificate verify failed»

Risolto nella **v1.48.2**. Se hai una versione precedente dovrai aggiornare a mano una volta (prendi l'installer dall'[ultima versione](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)); dopo, gli aggiornamenti dall'app funzionano normalmente.

Il Toolkit riusciva ad accedere, mostrare il tuo robot e funzionare perfettamente, eppure non riusciva a controllare o installare gli aggiornamenti per un errore di certificato — e il suo stesso messaggio suggeriva, senza aiutare, che la colpa fosse di un antivirus o di un proxy. Di solito non era nessuno dei due. Parti diverse del Toolkit verificavano i certificati internet contro elenchi diversi, e la parte che gestisce gli aggiornamenti ne usava uno che su alcune installazioni è vuoto. Ora ogni connessione usa lo stesso elenco verificato, **aggiunto a ciò di cui il tuo computer già si fida**, così nulla che funzionava prima smette di funzionare.

Se il tuo posto di lavoro o l'antivirus ispezionano davvero le connessioni sicure, il loro certificato non è nell'elenco standard di nessuno. Salva quel certificato in un file e imposta **`LYMOW_CA_BUNDLE`** sul suo percorso:

- **Windows:** `setx /M LYMOW_CA_BUNDLE "C:\ProgramData\Lymow\corporate-root.pem"` poi riavvia il servizio Lymow.
- **Linux/macOS:** aggiungi `LYMOW_CA_BUNDLE=/path/to/root.pem` all'ambiente del servizio e riavvialo.
- **Docker:** `-e LYMOW_CA_BUNDLE=/data/root.pem` con il file dentro la tua cartella `./data` montata.

Se il file non può essere letto, il Toolkit lo dice invece di ignorarlo in silenzio.

---

## ⚙️ Un'impostazione non viene mantenuta

- **Le impostazioni della mappa richiedono un robot inattivo.** Angolo di taglio, distanza tra le passate, ordine di taglio, giri perimetrali e simili vengono scritti nella mappa, e il robot non deve stare tagliando.
- **Controlla la regola per zona.** Nessuna zona selezionata = **globale**. Zone selezionate = solo i valori diversi dal globale diventano impostazioni personalizzate **di quelle zone**. Se un'impostazione sembra «tornare indietro», potresti guardare un ambito diverso da quello che hai salvato, oppure un salvataggio globale ha scelto **Sovrascrivi zone**. Vedi **[Impostazioni di taglio](Cutting-Settings-Explained-it)**.
- **Le impostazioni per zona sono memorizzate sul robot**, quindi restano valide che il Toolkit sia in esecuzione o no. **Scansione configurazione mappa** (Impostazioni → Avanzate) elenca, per ogni zona, cosa memorizza per conto suo e con cosa taglierà.
- Ogni scrittura sulla mappa viene **riletta e confermata**. Se non è stata applicata, il Toolkit te lo dice invece di dichiarare il successo.

---

## 🪟 Windows Defender ha segnalato l'installer

Il file **`.exe`** non firmato può far scattare un falso positivo (spesso `Trojan:Script/Wacatac.H!ml`). È una nota stranezza del rilevamento basato sul machine learning che colpisce gli installer non firmati in tutto il settore. **Usa il file `.msi`** — è esattamente per questo che è il predefinito. Vedi **[Installazione su Windows](Install-Windows-it)**.

---

## La versione mostra 0.0.0

Qualcosa è andato storto nell'installazione o nella compilazione del container. Reinstalla dall'[ultima versione](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest) e, se persiste, [segnalalo](Reporting-Bugs-and-Security-it).

---

## Ancora bloccato?

1. Prendi la tua **versione** (intestazione) e una **📋 Copia** del **Registro eventi** da **[Dati avanzati](Advanced-Data-Tab-it)**.
2. Chiedi nel [gruppo Facebook](https://www.facebook.com/share/g/1Jc7YfPStf/), oppure apri una [issue](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).
3. **Non incollare** le credenziali del tuo account o dati grezzi della mappa/GPS da nessuna parte in pubblico.
