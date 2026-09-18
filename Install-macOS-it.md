🌐 [🇬🇧 English](Install-macOS) · [🇳🇱 Nederlands](Install-macOS-nl) · [🇩🇪 Deutsch](Install-macOS-de) · [🇫🇷 Français](Install-macOS-fr) · [🇪🇸 Español](Install-macOS-es) · [🇩🇰 Dansk](Install-macOS-da) · [🇫🇮 Suomi](Install-macOS-fi) · [🇸🇪 Svenska](Install-macOS-sv) · [🇨🇿 Čeština](Install-macOS-cs) · [🇸🇰 Slovenčina](Install-macOS-sk) · [🇭🇺 Magyar](Install-macOS-hu) · [🇪🇪 Eesti](Install-macOS-et) · [🇱🇻 Latviešu](Install-macOS-lv) · [🇱🇹 Lietuvių](Install-macOS-lt) · **🇮🇹 Italiano** · [🇵🇹 Português](Install-macOS-pt)

# Installazione su macOS

Funziona sia sui Mac **Apple Silicon** (serie M / serie A) sia su quelli **Intel**.

## 1. Scarica e decomprimi

Dall'**[ultima versione](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)** scarica **`lymow-mac-vX.Y.Z.tar.gz`** e decomprimilo (doppio clic, oppure `tar xzf`). Otterrai una cartella `lymow-mac`.

## 2. Installa

Apri il **Terminale**, entra in quella cartella con `cd` ed esegui:

```bash
sudo bash install.sh
```

### Perché serve `sudo`

Nessuno dovrebbe concedere diritti di amministratore senza un motivo, quindi eccolo, preciso.

macOS ha una funzione per la privacy chiamata **accesso alla rete locale** che impedisce alle app di parlare con altri dispositivi sulla tua rete finché non le approvi. La telecamera dal vivo del tuo robot è esattamente questo: una connessione diretta da questo Mac al robot sul tuo Wi-Fi.

macOS *chiede* quell'approvazione solo per certi tipi di connessione, e la telecamera non è tra questi. Installato come normale app in background, il collegamento del Toolkit al robot viene rifiutato dal sistema prima ancora di uscire dal Mac — segnalato come **«No route to host»** — e non c'è nulla da attivare nelle Impostazioni di Sistema. La telecamera quindi fallisce per sempre su una rete che funziona perfettamente.

I servizi in background installati con `sudo` non sono soggetti a quella restrizione. Il motivo è tutto qui.

`sudo` viene usato **solo** per installare il servizio in background (in `/Library/LaunchDaemons`) e l'app sulla Scrivania. Nulla viene inviato da nessuna parte, nessun altro software viene installato a livello di sistema, e `sudo bash uninstall.sh` rimuove tutto.

### Potrebbe spostarsi da solo, ed è voluto

Se l'hai decompresso in **Download**, **Scrivania** o **Documenti**, l'installer si copia in `/usr/local/lymow-toolkit` e prosegue da lì. macOS impedisce ai servizi in background di leggere quelle cartelle — anche come root — quindi un Toolkit installato lì non potrebbe mai partire. Ti avvisa quando si sposta. Da quel momento l'installazione vera si trova lì, e la copia che avevi decompresso può essere eliminata.

L'installer scarica anche il piccolo assistente per la telecamera **go2rtc** (necessario per la telecamera dal vivo via Wi-Fi) e una versione supportata di **Python** se il tuo Mac non ce l'ha. Nient'altro viene installato a livello di sistema.

## 3. Aprilo

Il Toolkit è **già in esecuzione** — parte all'accensione e si riavvia da solo se si ferma, esattamente come le versioni per Windows e Linux.

Fai doppio clic su **Lymow Toolkit** sulla Scrivania. Apre **http://127.0.0.1:8787** e, se il servizio è fermo, prima lo avvia. Poi segui **[Primo avvio e accesso](First-Run-and-Sign-In-it)**.

Da **iPhone/iPad** sullo stesso Wi-Fi usa il link `http://<IP-del-tuo-Mac>:8787` stampato da `install.sh`, poi usa il QR nell'app → **Aggiungi alla schermata Home** per tenerlo come pulsante di un'app. (Trovi l'IP in  → Impostazioni di Sistema → Wi-Fi → Dettagli.) Se macOS chiede di consentire le connessioni in entrata, fai clic su **Consenti**.

## Fermarlo

Usa il pulsante **Spegni** nel Toolkit, accanto a Esci. Chiede conferma, perché mentre il Toolkit è spento nessuno sorveglia il robot — niente avvisi, niente ripresa automatica, niente pausa automatica di sicurezza.

Riavvialo dall'app **Lymow Toolkit** sulla Scrivania. Anche riavviare il Mac lo fa ripartire; spegnerlo non lo disattiva.

## Accedere con Google o Apple

L'accesso con email e password funziona e basta. **«Accedi con Google»** e **«Accedi con Apple»** hanno bisogno di un browser che intercetti la risposta dell'accesso, e `install.sh` lo configura per te:

- Crea una piccola app di supporto — **«Lymow Sign-In.app»**, generata direttamente sul tuo Mac durante l'installazione — che intercetta la risposta. La prima volta il browser chiede il permesso di aprire **«Lymow Sign-In»**: consentilo e spunta **Consenti sempre** così non lo chiederà più. `install.sh` stampa `[2b] macOS — Google/Apple sign-in handler registered`.
- Anche aprire la dashboard **dal telefono o da un altro computer** funziona: il Toolkit si accorge che non sei sul Mac stesso e mostra il browser di accesso direttamente dentro la dashboard.

Più dettagli: **[Primo avvio e accesso](First-Run-and-Sign-In-it)**.

## Facoltativo: un'icona app cliccabile

```bash
bash packaging/build_macos.sh      # produces dist/LymowToolkit.dmg
```

Apri il file `.dmg` e trascina l'app in Applicazioni.

## Tenerlo in esecuzione

Dalla **v1.44.0** su macOS gira come servizio in background, come su Windows e Linux. Parte all'accensione, si riavvia da solo se si ferma e non ha bisogno di una finestra del Terminale aperta. È importante, perché **i tagli programmati e le protezioni di sicurezza funzionano solo mentre il Toolkit è in esecuzione**.

Prima della v1.44.0 funzionava solo finché restava aperta una finestra del Terminale e non ripartiva dopo un riavvio, quindi il monitoraggio si interrompeva senza preavviso. Se hai una versione più vecchia, aggiornare risolve il problema.

Il Mac però deve restare sveglio per continuare a sorvegliare. Se il tuo va in stop, valuta di eseguirlo su una macchina sempre accesa: un Raspberry Pi, un NAS o Home Assistant. Vedi **[Installazione con Docker](Install-Docker-it)** e **[Installazione dell'app HA (add-on)](Install-Home-Assistant-it)**.

Nota che il Toolkit non deve più trovarsi sulla stessa rete del robot — tutto tranne il percorso gratuito della telecamera via Wi-Fi passa dal cloud. Vedi **[Scheda Controllo remoto](Remote-Tab-it)** per cosa significa in termini di consumo dati della telecamera.

## Requisiti

Solo macOS e una connessione a internet. Il Toolkit ha bisogno di **Python 3.10 o più recente** e dell'assistente per la telecamera **go2rtc**; `install.sh` li trova se li hai già e li scarica se non li hai — nulla viene installato a livello di sistema e non ti viene mai chiesto di andare a procurarti qualcosa.

(Apple fornisce Python 3.9, che è troppo vecchio. L'installer se ne accorge e scarica una versione supportata nella propria cartella, senza toccare il sistema.)

Il collegamento da fuori casa ha bisogno di un piccolo assistente, scaricato allo stesso modo — in background, con il resoconto di ciò che ha fatto scritto in `vendor/cloudflared/install.log`. Se quel download non si completa, il Toolkit lo installa da solo al prossimo avvio (v1.46.3 e successive), quindi l'accesso da fuori casa non è mai qualcosa per cui devi reinstallare. Vedi **[Accesso remoto e telefono](Remote-Access-and-Phone-it)**.

Preferisci un container? Usa invece il download **[Docker](Install-Docker-it)**.

## Aggiornamento

Dalla v1.44.0 il Toolkit ti avvisa quando esce una nuova versione e può installarla per te — **Impostazioni → Aggiornamenti**, oppure il ⚠️ nell'intestazione. Per aggiornare a mano, invece, scarica la nuova versione di `lymow-mac` ed esegui di nuovo `sudo bash install.sh`; riutilizza il tuo accesso e i tuoi backup. Vedi **[Aggiornamento](Updating-it)**.

## Disinstallazione

```bash
sudo bash uninstall.sh         # add --purge to also delete your login and map backups
```

Eseguilo dalla cartella di installazione vera — `/usr/local/lymow-toolkit` se l'installer si è spostato lì. Rimuove il servizio in background e l'app sulla Scrivania, oltre ai file.

Vedi **[Disinstallazione](Uninstalling-it)**.
