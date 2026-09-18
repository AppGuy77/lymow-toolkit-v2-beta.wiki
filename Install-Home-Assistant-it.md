🌐 [🇬🇧 English](Install-Home-Assistant) · [🇳🇱 Nederlands](Install-Home-Assistant-nl) · [🇩🇪 Deutsch](Install-Home-Assistant-de) · [🇫🇷 Français](Install-Home-Assistant-fr) · [🇪🇸 Español](Install-Home-Assistant-es) · [🇩🇰 Dansk](Install-Home-Assistant-da) · [🇫🇮 Suomi](Install-Home-Assistant-fi) · [🇸🇪 Svenska](Install-Home-Assistant-sv) · [🇨🇿 Čeština](Install-Home-Assistant-cs) · [🇸🇰 Slovenčina](Install-Home-Assistant-sk) · [🇭🇺 Magyar](Install-Home-Assistant-hu) · [🇪🇪 Eesti](Install-Home-Assistant-et) · [🇱🇻 Latviešu](Install-Home-Assistant-lv) · [🇱🇹 Lietuvių](Install-Home-Assistant-lt) · **🇮🇹 Italiano** · [🇵🇹 Português](Install-Home-Assistant-pt)

# Installazione dell'app per Home Assistant (add-on)

La dashboard completa del Toolkit, in esecuzione come app di Home Assistant. È una casa ideale: Home Assistant è sempre acceso, quindi programmazione, protezioni di sicurezza e registrazione dello storico continuano a funzionare 24 ore su 24.

> **Ti serve Home Assistant OS o Supervised.** Le app (add-on) non esistono su **HA Container**
> o **HA Core** — su quelli usa invece il pacchetto **[Docker](Install-Docker-it)**. È la stessa
> applicazione.

> ### 📛 I «Componenti aggiuntivi» (add-on) ora si chiamano «App»
> Home Assistant **2026.2** (febbraio 2026) ha rinominato i **Componenti aggiuntivi** (add-on) in **App** in tutta
> l'interfaccia. Non è cambiato nulla nel funzionamento — solo le etichette. Questa pagina usa i nuovi
> nomi, con i vecchi tra parentesi. Se il tuo Home Assistant è più vecchio della 2026.2, cerca
> **Componenti aggiuntivi** e **Negozio dei componenti aggiuntivi** dove qui sotto leggi **App** e **App Store**.


> **🧪 v2 Beta:** aggiungete il repository beta `https://github.com/AppGuy77/lymow-toolkit-v2-beta` nello store dei componenti aggiuntivi e
> installate **Lymow Toolkit v2 Beta**. Home Assistant lo tratta come un secondo componente aggiuntivo con i propri dati: accedete di nuovo
> al suo interno e **arrestate il componente aggiuntivo v1 mentre la beta è in esecuzione** (entrambi usano la rete host sulla porta 8787). Per tornare indietro,
> arrestate il componente aggiuntivo beta e avviate quello v1 — i suoi dati non sono mai stati toccati.

## 1. Aggiungi il repository

1. In Home Assistant vai su **Impostazioni → App**, poi seleziona **Installa app**. *(Prima della 2026.2: **Impostazioni → Componenti aggiuntivi → Negozio dei componenti aggiuntivi**.)*
2. Apri il menu **⋮** (in alto a destra) → **Repository**.
3. Incolla questo URL e fai clic su **Aggiungi**:

   ```
   https://github.com/AppGuy77/lymow-toolkit-v2-beta
   ```

**Scorciatoia:** [**apri l'app store sul tuo Home Assistant**](https://my.home-assistant.io/redirect/supervisor_store/) — quel link ricava da solo l'indirizzo della tua istanza, quindi non c'è alcun indirizzo da digitare. Continua a funzionare anche quando Home Assistant sposta le cose, che è esattamente ciò che è successo nella 2026.2. Poi prosegui dal passo 2 qui sopra.

## 2. Installa

Trova **Lymow Toolkit** nell'elenco dello store — aggiorna la pagina se non compare subito — e fai clic su **Installa**.

L'app viene **scaricata già pronta per la tua macchina** (dalla v2.1.7 non viene più compilata sul dispositivo),
quindi la prima installazione richiede uno o due minuti con una buona connessione. Home Assistant rimuove
l'immagine della versione precedente a ogni aggiornamento. Architetture supportate: `amd64`, `aarch64`, `armv7`.

## 3. Avviala e aprila

Fai clic su **Avvia**, poi su **Apri interfaccia web**, e accedi con il tuo account Lymow.

**«Accedi con Google»** e **«Accedi con Apple»** funzionano qui senza configurazioni extra — aprono un browser sulla macchina direttamente dentro la dashboard (l'app include Chromium proprio per questo), lì accedi a Google o ad Apple e si completa da solo. Niente copia/incolla. Per Apple usa l'email e la password del tuo account Apple più il codice a 6 cifre. Poi vedi **[Primo avvio e accesso](First-Run-and-Sign-In-it)**.

> **Su un sistema Home Assistant poco potente** (un Raspberry Pi datato, una piccola VM), l'accesso con Google o Apple
> può essere **lento o difficoltoso** — esegue un vero browser sulla macchina, e poca memoria o un disco lento
> possono metterlo in difficoltà. Un computer, un Mac o una macchina più veloce lo gestiscono senza problemi. Se l'accesso con Google
> non compare su una macchina piccola, **accedi con email e password** — non ha bisogno di
> quel browser.

> **Prima configurazione dopo l'aggiornamento alla v1.50.0** (la versione che ha aggiunto il pannello nella barra laterale): se
> il pannello o le entità del tuo robot sembrano sbagliati subito dopo l'aggiornamento, apri la configurazione **Home
> Assistant** del Toolkit, scegli **Cancella dati**, poi di nuovo **Configura Home Assistant** — e **ripeti un
> paio di volte se serve** finché non compare tutto correttamente. È un assestamento una tantum dopo il passaggio
> all'ingress, non un guasto del tuo robot.

## Note utili

- **Due vie d'accesso, entrambe attive.** Dalla **v1.50.0** il Toolkit compare nella barra laterale di Home Assistant (ingress): fai clic e si apre dentro HA, con il tuo accesso Home Assistant — niente porta, niente seconda password, e funziona anche attraverso l'accesso remoto Nabu Casa. L'indirizzo diretto qui sotto continua a funzionare esattamente come prima, e ti serve ancora per una cosa: il link QR per il telefono (un telefono che lo scansiona non è dentro Home Assistant). La vecchia entità telecamera separata è stata ritirata dalla v1.50.2 — la telecamera dal vivo vive nel pannello del Toolkit, e l'aggiornamento rimuove per te la vecchia entità.

- **Porta 8787.** L'app gira sulla rete dell'host Home Assistant, quindi qualsiasi dispositivo sulla
  tua LAN può raggiungere direttamente `http://<ip-di-home-assistant>:8787` — ed è questo che fa
  funzionare l'accesso dal telefono senza configurare nulla. Puoi cambiare la porta nella scheda
  **Configurazione** dell'app. L'immagine della telecamera WiFi per un PC Windows che naviga su una
  pagina `http://` semplice attraversa la stessa rete sulla porta **8788** (UDP + TCP); su Home
  Assistant OS non c'è nulla da aprire.
- **Lasciala avviata.** *Avvia all'avvio* è attivo per impostazione predefinita. I tagli programmati e il ripristino automatico degli errori girano dall'app, quindi se è ferma non avvengono.
- **I tuoi dati restano.** Accesso, impostazioni e backup della mappa vivono nella cartella dati persistente dell'app e sopravvivono a ogni aggiornamento e ricompilazione.
- **Vuoi anche le entità?** Questa app è la dashboard del Toolkit. Il Toolkit può *anche* pubblicare il tuo robot in Home Assistant come dispositivo con circa 70 entità e pulsanti, e costruirti una dashboard apposita — vedi **[Il tuo robot in Home Assistant](Home-Assistant-Entities-it)**. Funziona sia che il Toolkit giri come questa app sia su qualsiasi altra macchina. **[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** è un'altra strada per le entità; tutte coesistono, con un'avvertenza qui sotto.

> ### ⚠️ Una connessione per account Lymow
> Il cloud Lymow consente **una sola connessione per account**. Se l'app ufficiale del telefono, una seconda
> installazione del Toolkit (ad esempio un NAS *e* questa app) o un'altra integrazione sono collegate
> nello stesso momento, si buttano fuori a vicenda a turno. Il Toolkit se ne accorge e lo dice
> chiaramente nell'intestazione («un'altra app sta usando questo account») invece di contendersi la
> connessione — ma la soluzione è eseguire **un solo** Toolkit e chiudere l'app ufficiale quando
> non la usi. Vedi **[Risoluzione dei problemi](Troubleshooting-it)**.

## Aggiornamenti automatici

Home Assistant mostra un pulsante **Aggiorna** nella pagina dell'add-on quando esce una nuova versione, e il Toolkit mostra un ⚠️ nella propria intestazione.

Per aggiornare senza premere nulla, attiva **Aggiornamento automatico** nella pagina dell'add-on. **Watchdog**, lì accanto, riavvia l'add-on se mai dovesse fermarsi — vale la pena tenerlo attivo per un robot sotto monitoraggio.

Gli aggiornamenti degli add-on spettano al Supervisor, che sa già come farli in sicurezza, quindi qui il Toolkit non prova ad aggiornarsi da solo.

## Aggiornamento

Quando esce una nuova versione del Toolkit, Home Assistant mostra un pulsante **Aggiorna** nella pagina dell'app. Fai clic — accesso, impostazioni e backup vengono conservati.

## Disinstallazione

Pagina dell'app → **Disinstalla**. Rimuove l'app e i suoi dati. Per smettere anche di seguire il repository: **⋮ → Repository** → rimuovi l'URL.

## Problemi?

- **Il Toolkit non compare nello store** → aggiorna la pagina, poi ricarica il browser. Verifica che l'URL del repository sia stato aggiunto esattamente come sopra.
- **L'installazione o l'aggiornamento fallisce durante il download** → la causa abituale è una connessione lenta
  o interrotta. Riprova e controlla il log dell'app per l'errore reale.
- **Cerca aggiornamenti non mostra nulla e le pagine Archiviazione o Registri di Home Assistant non si aprono**
  → il disco di Home Assistant è probabilmente pieno: sotto i 2 GB liberi Home Assistant rifiuta gli aggiornamenti
  dei componenti aggiuntivi. Apri il Toolkit e guarda **Dati avanzati → Computer del Toolkit**, che mostra lo spazio
  libero su quel disco. Le versioni precedenti alla v2.1.7 lasciavano un'immagine per ogni aggiornamento; recuperale
  una volta dalla console di Home Assistant (`login`, poi `docker image prune -a -f`) e riavvia Home Assistant.
- **L'interfaccia web non si apre** → assicurati che l'app sia **Avviata**, poi controlla la sua scheda **Log**.

Altro in **[Risoluzione dei problemi](Troubleshooting-it)**.
