🌐 [🇬🇧 English](First-Run-and-Sign-In) · [🇳🇱 Nederlands](First-Run-and-Sign-In-nl) · [🇩🇪 Deutsch](First-Run-and-Sign-In-de) · [🇫🇷 Français](First-Run-and-Sign-In-fr) · [🇪🇸 Español](First-Run-and-Sign-In-es) · [🇩🇰 Dansk](First-Run-and-Sign-In-da) · [🇫🇮 Suomi](First-Run-and-Sign-In-fi) · [🇸🇪 Svenska](First-Run-and-Sign-In-sv) · [🇨🇿 Čeština](First-Run-and-Sign-In-cs) · [🇸🇰 Slovenčina](First-Run-and-Sign-In-sk) · [🇭🇺 Magyar](First-Run-and-Sign-In-hu) · [🇪🇪 Eesti](First-Run-and-Sign-In-et) · [🇱🇻 Latviešu](First-Run-and-Sign-In-lv) · [🇱🇹 Lietuvių](First-Run-and-Sign-In-lt) · **🇮🇹 Italiano** · [🇵🇹 Português](First-Run-and-Sign-In-pt)

# Primo avvio e accesso

Ci sono **due accessi separati**, e confonderli è l'equivoco più comune al primo avvio:

1. **Una password della dashboard** — la inventi tu al primo avvio. Protegge la pagina web del Toolkit stesso, perché la pagina è raggiungibile dalla tua rete.
2. **Il tuo account Lymow** — la stessa email e password (o lo stesso account Google o Apple) che usi nell'app ufficiale Lymow. È ciò che permette al Toolkit di vedere e controllare il tuo robot.

## Passo 1 — Apri la dashboard

| Dove l'hai installato | Indirizzo |
|---|---|
| Windows | `http://localhost:8787` (oppure il collegamento sul desktop) |
| macOS | `http://127.0.0.1:8787` |
| Linux | `http://127.0.0.1:8787`, oppure il link stampato da `install.sh` |
| Docker | `http://localhost:8787` |
| Home Assistant | **Apri interfaccia web** nella pagina dell'add-on |

Da un telefono o da un altro computer usa `http://<IP-di-quel-computer>:8787`.

## Passo 2 — Imposta la password della dashboard

Al primo avvio ti chiede di creare una password. Scegline una **robusta** — è l'unica cosa che separa il tuo robot da chiunque altro possa raggiungere quell'indirizzo, ed è anche ciò che protegge il collegamento da fuori casa se lo attivi in seguito.

Dopo, su quel browser resti connesso; non devi digitarla in continuazione.

**Come viene conservata.** La password non viene mai salvata in chiaro. Passa per 600.000 iterazioni di PBKDF2-HMAC-SHA256 con un salt casuale, e viene conservato solo quel risultato — sulla tua macchina, in un file che l'installer non distribuisce mai. Aggiornando da una versione più vecchia la password esistente continua a funzionare; viene messa in sicurezza di nuovo, automaticamente, al prossimo accesso.

**Blocco per password sbagliata.** Cinque tentativi falliti bloccano quel dispositivo per 15 minuti, e la schermata di accesso mostra il conto alla rovescia dei tentativi rimasti. È **per dispositivo**, di proposito: se qualcuno prova a indovinare sul tuo collegamento da fuori casa, viene bloccato mentre tu puoi ancora accedere normalmente da casa. Il blocco sopravvive a un riavvio del Toolkit, quindi non si azzera spegnendo e riaccendendo.

**L'hai dimenticata?** Usa *Password dimenticata?* nella schermata di accesso — vedi [Risoluzione dei problemi](Troubleshooting-it). Cancella la password della dashboard e scollega il Toolkit dal tuo account Lymow, così un estraneo non può arrivare al tuo robot solo con una nuova password.

## Passo 3 — Accedi con il tuo account Lymow

Scegli la tua **regione** e accedi. La regione deve corrispondere a quella in cui è stato creato il tuo account Lymow:

- **US**
- **Europa**
- **Sydney**
- **Hong Kong**

> **Il robot non compare?** Nove volte su dieci è la regione sbagliata. Usa **Esci** nell'intestazione
> e accedi di nuovo scegliendone un'altra.

### Email e password

Funziona ovunque senza passaggi extra. È l'opzione più semplice, soprattutto su un server senza monitor.

### Accedi con Google

Supportato su Windows, macOS, Linux, Docker e sull'add-on per Home Assistant. Come si completa dipende da dove ti trovi:

- **Al computer su cui gira il Toolkit** — si apre una finestra di accesso, scegli il tuo account Google e si completa da sola. La finestra potrebbe **chiudersi da sola** nel momento in cui Google restituisce il controllo; è normale. Torna alla scheda del Toolkit e sei dentro.
- **Dal telefono o da un altro computer** — il browser di accesso gira **sul computer del Toolkit** e viene trasmesso dentro la dashboard. Due cose da aspettarsi:
  - Il **gestore di password del telefono non compilerà i campi**, perché il browser non è sul tuo telefono. Tieni pronta la password di Google da digitare una volta.
  - Tutto il resto si completa da solo — niente da copiare o incollare.

### Accedi con Apple *(v2.5)*

Per gli account dell'app Lymow che sono account Apple. Funziona ovunque funzioni l'accesso con Google — Windows, macOS, Linux, Docker e l'add-on per Home Assistant — e si completa allo stesso modo:

- **Al computer su cui gira il Toolkit** — la pagina di accesso di Apple si apre nel tuo browser. Inserisci l'email e la password del tuo account Apple, poi il codice a 6 cifre che Apple mostra su iPhone, iPad o Mac. Anche l'opzione **Accedi con iPhone** di Apple è disponibile qui.
- **Dal telefono o da un altro computer** — la pagina di accesso gira **sul computer del Toolkit** e viene trasmessa dentro la dashboard. Accedi con l'email e la password del tuo account Apple e il codice a 6 cifre; **Accedi con iPhone non è disponibile lì**, perché quell'opzione richiede che il browser sia il dispositivo accanto al tuo iPhone, e questo non lo è. Nemmeno il gestore di password del telefono compilerà i campi — tieni pronta la password da digitare una volta.

### Resta connesso *(v1.49)*

Il tuo accesso Lymow ha una durata stabilita dal cloud di Lymow — circa un mese — e nulla nel Toolkit può prolungarla. Quando scade, il Toolkit dice **«Il tuo token è scaduto, accedi di nuovo.»** e mostra di nuovo questa schermata, con email e regione già compilate. Il tuo robot, la sua mappa, le tue zone e ogni impostazione restano intatti, e il collegamento da fuori casa salvato continua a funzionare, quindi puoi accedere da dovunque tu sia.

Per evitarlo del tutto, spunta **Resta connesso** prima di accedere. Da quel momento il Toolkit rifà l'accesso da solo. Per farlo salva la tua password Lymow su quel computer, quindi prima ti chiede conferma e ti dice cosa la protegge lì:

- **Windows e macOS** la affidano alla protezione del sistema operativo stesso.
- **Tutto il resto, compreso ogni Raspberry Pi**, la lega all'hardware di quella macchina — una scheda SD copiata, una cartella copiata o un backup non aprono nulla su un'altra macchina.

È disattivato per impostazione predefinita. Togli la spunta al prossimo accesso, oppure usa **Esci**, per rimuovere la password salvata. **Gli account Google e Apple non possono usarlo** — non c'è una password da salvare, quindi Google e Apple la richiedono circa una volta al mese.

Chiunque abbia accesso completo a quel computer può leggere, mentre è in esecuzione, tutto ciò che è leggibile; vale per qualsiasi app che accede da sola, compresa l'app ufficiale Lymow. Ciò che questo impedisce è che una copia dei tuoi file sia utile da qualche altra parte.

I dettagli per piattaforma sono in ogni guida di installazione: **[Windows](Install-Windows-it)** · **[macOS](Install-macOS-it)** · **[Linux](Install-Linux-it)** · **[Docker](Install-Docker-it)** · **[Home Assistant](Install-Home-Assistant-it)**.

## Passo 4 — Scegli il tuo robot

Se il tuo account ha un **solo** robot, il Toolkit si collega automaticamente. Se ne hai più di uno, sceglilo nell'intestazione — e la prossima volta si aprirà sul **robot usato per ultimo**.

> **Sicurezza con più robot:** quando cambi robot, il Toolkit mostra *«Caricamento della mappa
> attuale di questo robot…»* finché non è arrivata la mappa live di quel robot. È voluto — rende
> impossibile inviare un comando sulla mappa del robot sbagliato, cosa che potrebbe far perdere
> la posizione a un robot.

## Passo 5 — Lascialo scaldare

Il **Calendario** e la mappa della **Freschezza** leggono la tua storia *reale* dei tagli dal cloud Lymow, pagina per pagina, più il dettaglio di ogni singolo taglio. Il Toolkit inizia a caricarli entrambi nel momento in cui ti colleghi, quindi di solito sono pronti quando li apri — ma alla prima apertura, o con una connessione lenta, aspettati un breve caricamento. Dopo restano in cache, e lasciare il Toolkit in esecuzione li tiene aggiornati.

## Passo 6 — Configuralo per l'uso vero

Un primo giro sensato:

1. **[Impostazioni](Settings-Tab-it)** → imposta le unità (Imperiale/Metrico), poi il **Fuso orario** (ha una sezione propria) — impostalo sul fuso in cui si trova il **robot**. Governa ogni orario che il Toolkit mostra e ogni orario in cui agisce: log, calendario dei tagli, programmazioni, luci notturne e aggiornamenti automatici.
2. **[Impostazioni](Settings-Tab-it)** → attiva le **[protezioni di sicurezza](Safety-Guards-and-Auto-Recovery-it)** che vuoi. È la funzione per cui la maggior parte delle persone installa il Toolkit.
3. **[Panoramica](Overview-Tab-it)** → apri **Impostazioni di taglio** e controlla le tue **[impostazioni di taglio](Cutting-Settings-Explained-it)**.
4. **[Calendario](Calendar-and-Scheduling-it)** → imposta una programmazione.
5. **[Accesso remoto e telefono](Remote-Access-and-Phone-it)** → scansiona il QR e aggiungilo alla schermata Home.

## L'unica regola da ricordare

**Il Toolkit funziona solo mentre è in esecuzione.** Programmazione, pausa automatica di sicurezza e ripristino degli errori, mappe di calore e registrazione dello storico avvengono tutti sul *tuo computer*, non sul robot. La scheda del browser **non** deve restare aperta — ma il programma sì, deve restare in esecuzione. Su Windows e Linux gli installer lo configurano come servizio in background sempre attivo; su macOS lasci `./lymow` in esecuzione; con Docker e Home Assistant se ne occupa il container.

## Bloccato?

**[Risoluzione dei problemi](Troubleshooting-it)** copre la pagina irraggiungibile, la regione sbagliata, il robot non in elenco e il messaggio «un'altra app sta usando questo account».


## Autenticazione a due fattori al primo avvio

La schermata **Crea una password dell'app** ha un interruttore **Attiva l'autenticazione a due fattori** (v1.51.0). Attivalo e la configurazione con QR per la tua app di autenticazione parte subito dopo aver impostato la password — vedi **[Autenticazione a due fattori](Two-Factor-Authentication-it)** per la guida completa, codici di recupero compresi.
