🌐 [🇬🇧 English](Remote-Access-and-Phone) · [🇳🇱 Nederlands](Remote-Access-and-Phone-nl) · [🇩🇪 Deutsch](Remote-Access-and-Phone-de) · [🇫🇷 Français](Remote-Access-and-Phone-fr) · [🇪🇸 Español](Remote-Access-and-Phone-es) · [🇩🇰 Dansk](Remote-Access-and-Phone-da) · [🇫🇮 Suomi](Remote-Access-and-Phone-fi) · [🇸🇪 Svenska](Remote-Access-and-Phone-sv) · [🇨🇿 Čeština](Remote-Access-and-Phone-cs) · [🇸🇰 Slovenčina](Remote-Access-and-Phone-sk) · [🇭🇺 Magyar](Remote-Access-and-Phone-hu) · [🇪🇪 Eesti](Remote-Access-and-Phone-et) · [🇱🇻 Latviešu](Remote-Access-and-Phone-lv) · [🇱🇹 Lietuvių](Remote-Access-and-Phone-lt) · **🇮🇹 Italiano** · [🇵🇹 Português](Remote-Access-and-Phone-pt)

# Accesso remoto e il tuo telefono

Due cose diverse, spesso confuse:

1. **Sul tuo Wi-Fi** — raggiungi il Toolkit su `http://<IP-del-computer>:8787`. Funziona da subito,
   nulla esce dalla tua rete.
2. **Da fuori casa** — un collegamento sicuro e gratuito che funziona da ovunque, **senza account da
   creare, senza configurare il router e senza port forwarding**.

## Sul Wi-Fi di casa

Trova l'indirizzo del computer su cui gira il Toolkit:

| Sistema | Come |
|---|---|
| Windows | `ipconfig` in PowerShell → **IPv4 Address** |
| macOS |  → Impostazioni di Sistema → Wi-Fi → Dettagli |
| Linux | `hostname -I` oppure `ip addr` |
| Home Assistant | l'IP della tua macchina Home Assistant |

Poi sul telefono (stesso Wi-Fi): `http://<quell-IP>:8787`.

Se non si collega, è quasi sempre il **firewall** del computer — vedi
**[Risoluzione dei problemi](Troubleshooting-it)**.

## Da fuori casa — il collegamento permanente

In **[Impostazioni](Settings-Tab-it)** → Telefono e accesso remoto, il Toolkit ti dà un collegamento che
funziona da ovunque tramite internet.

- **Permanente.** L'indirizzo **resta lo stesso** dopo un riavvio del robot o del Toolkit. (Nelle
  versioni precedenti l'indirizzo cambiava a ogni riavvio, ed è per questo che i codici QR salvati smettevano di
  funzionare. È stato corretto.)
- **Verificato prima di essere mostrato.** Il Toolkit controlla che il collegamento funzioni davvero prima di
  mostrare il codice QR — così non inquadri mai un collegamento morto.
- **Nessun account, nessuna modifica al router.** È il tuo computer a chiamare *verso l'esterno*; nulla viene esposto con il port forwarding.
- **Sempre dietro la password della dashboard.** Il collegamento non elimina l'autenticazione.

## Disattivare l'accesso da fuori casa

Qualcuno preferisce che il Toolkit sia raggiungibile **solo** dalla propria rete — per esempio se
usi già una VPN per collegarti a casa. C'è un interruttore apposta, proprio accanto al pulsante **QR** nella
barra in alto della dashboard, con l'etichetta **Accesso da fuori casa**. È **attivo** per impostazione predefinita.

**Cosa fa davvero «off».** Non nasconde solo il collegamento — **spegne il tunnel da fuori casa**.
L'indirizzo `mower-xxxx.lymowtk.cc` smette di funzionare per tutti, te compreso, e nulla di
tuo è raggiungibile da internet. Il QR del telefono mostra allora il tuo indirizzo di casa
(`http://tuo-ip:8787`) e nient'altro.

**Una VPN funziona comunque.** Con l'interruttore spento puoi ancora raggiungere il Toolkit tramite VPN, perché la VPN
mette il tuo telefono sulla rete di casa — l'indirizzo di casa funziona e basta, senza altre configurazioni.

**Non puoi spegnerlo mentre sei fuori.** Se stai guardando la dashboard *attraverso* il collegamento da fuori
casa, l'interruttore è disabilitato, così non puoi tagliarti la connessione per sbaglio. Fallo da
casa, oppure tramite la tua VPN.

**Riattivarlo funziona da ovunque** — il collegamento da fuori casa torna da solo entro pochi secondi.

**Cosa significa il segno accanto all’interruttore.** ✅ il collegamento da fuori casa è attivo. ⌛ **Avvio**: si sta collegando. Una ❌ rossa arriva con un motivo breve: **Chiave rifiutata dal relay — nuova registrazione** si sistema da sola entro circa 30 secondi. **Indirizzo in uso da un altro Toolkit di questo account** significa che un secondo toolkit collegato allo stesso account Lymow, per esempio un add-on di Home Assistant e un PC, tiene già il tuo indirizzo; può averlo uno solo alla volta, e questo ricontrolla ogni 30 secondi e subentra quando l’altro sparisce. **Recupero dell'indirizzo da una vecchia copia di questo Toolkit** significa che un tunnel lasciato dalla versione precedente su questo computer teneva ancora l'indirizzo e la nuova versione lo sta riprendendo, il che richiede qualche secondo. **Il relay ha rifiutato questo indirizzo — nuova registrazione** significa che nessuno risponde dietro l'indirizzo e il relay non conosce ancora la chiave di questo Toolkit per esso; si registra di nuovo da solo. **Relay non raggiungibile** significa che questo computer al momento non raggiunge il server relay. **Servizio non in esecuzione** significa che l’accesso da fuori casa è disattivato o il suo aiutante non è in esecuzione su questo computer.

**Viene ricordato.** L'impostazione sopravvive a riavvii del programma, del computer e agli aggiornamenti. Se lo spegni, resta
spento finché non lo riattivi.

## Aggiungilo alla schermata Home del telefono

1. Apri il Toolkit sul telefono — inquadra il **codice QR** in Impostazioni, oppure digita l'indirizzo.
2. Usa la funzione **Aggiungi alla schermata Home** del browser:
   - **iPhone/iPad (Safari):** pulsante Condividi → *Aggiungi alla schermata Home*
   - **Android (Chrome):** menu ⋮ → *Aggiungi a schermata Home* / *Installa app*
3. Ora si comporta come l'icona di un'app — a schermo intero, senza la cornice del browser.

Inquadra il QR una volta e salvalo. Continuerà a funzionare.

## 🔒 Sicurezza — leggi questa parte, per favore

Il collegamento da fuori casa rende la tua dashboard raggiungibile **da internet**. È ancora
protetta dalla password della dashboard, ma quella password è ora l'unica cosa tra
internet e una macchina con le lame.

- **Usa una password della dashboard forte e unica.** Non una che usi anche altrove.
- **Solo rete locale o una VPN è più sicuro.** Se in realtà non ti serve mai l'accesso da fuori casa, non attivare
  il collegamento remoto. Se te la cavi con una VPN verso la tua rete di casa, è l'opzione
  più sicura di tutte.
- **Spegnilo quando non ti serve.** Usa l'interruttore **Accesso da fuori casa** accanto al pulsante
  QR (vedi [sopra](#turning-away-from-home-access-off)) — spento chiude il tunnel
  completamente, e con una VPN entri comunque.
- **Le password sbagliate sono limitate.** Cinque accessi falliti bloccano quel dispositivo per 15
  minuti. Vale per singolo dispositivo, quindi chi tira a indovinare sul tuo collegamento da fuori casa non può bloccare *te*.
- **Chiunque abbia il collegamento e la tua password può guidare il tuo robot.** Trattalo di conseguenza.

Non c'è nessun account condiviso e nessun servizio di terzi che custodisce le tue credenziali Lymow — il
collegamento fa solo da tunnel verso il *tuo* Toolkit — ma l'esposizione è reale, quindi fai in modo che la password valga.

### Disattivarlo

Disattiva il collegamento remoto in **[Impostazioni](Settings-Tab-it)**. Su Linux e macOS puoi anche saltare
del tutto l'installazione dell'helper al momento dell'installazione:

```bash
sudo LYMOW_NO_REMOTE=1 bash install.sh
```

L'accesso dalla rete locale non ne risente in nessuno dei due casi.

## Mi serve per la programmazione?

**No.** Le programmazioni partono dal computer su cui gira il Toolkit, che tu possa vedere la
dashboard o no. L'accesso remoto serve solo a *te* per guardarla e premere pulsanti da altrove.

## Risoluzione dei problemi

**Il codice QR o il collegamento non compare.**
Compare dopo che hai effettuato l'accesso al tuo account Lymow, e solo dopo che il Toolkit ha
verificato che il collegamento funziona. Dagli un momento dopo l'avvio.

Se la schermata del telefono continua a mostrare solo il tuo **indirizzo del WiFi di casa** (`http://192.168.x.x:8787`),
leggi cosa c'è scritto sotto — dalla **v1.46.3** ti dice se l'helper per l'accesso da fuori casa sta
ancora scaricando o perché l'accesso da fuori casa non può partire.

Quell'helper è incluso su Windows, Docker e Home Assistant, e viene scaricato su **Linux e
macOS**. Se quel download non è terminato durante l'installazione, l'accesso da fuori casa non poteva mai partire —
nelle versioni precedenti alla v1.46.3 senza alcun messaggio. **Aggiorna alla v1.46.3 o successiva**: il Toolkit
installa l'helper da solo all'avvio e ogni volta che riattivi l'accesso da fuori casa. Nulla da
installare a mano.

Per controllare direttamente, sulla macchina del Toolkit:

```bash
curl -s localhost:8787/api/remote | grep -o '"cloudflared":"[a-z]*"'
```

`"ok"` significa che l'helper è a posto e il problema è altrove; `missing`, `broken` o `failed` indica
l'helper stesso. L'installer scrive anche cosa ha fatto in `vendor/cloudflared/install.log`
dentro la cartella del Toolkit.

**Funzionava, ora non più.**
Controlla che il Toolkit sia ancora in esecuzione e che la macchina abbia internet. Se la connessione internet
è caduta, il collegamento si ristabilisce da solo quando torna.

**Preferirei non usarlo affatto.**
Vedi «Disattivarlo» qui sopra — l'accesso dalla rete locale continua a funzionare benissimo.

Altro in **[Risoluzione dei problemi](Troubleshooting-it)**.
