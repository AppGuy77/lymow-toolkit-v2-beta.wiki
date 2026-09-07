🌐 [🇬🇧 English](Install-Linux) · [🇳🇱 Nederlands](Install-Linux-nl) · [🇩🇪 Deutsch](Install-Linux-de) · [🇫🇷 Français](Install-Linux-fr) · [🇪🇸 Español](Install-Linux-es) · [🇩🇰 Dansk](Install-Linux-da) · [🇫🇮 Suomi](Install-Linux-fi) · [🇸🇪 Svenska](Install-Linux-sv) · [🇨🇿 Čeština](Install-Linux-cs) · [🇸🇰 Slovenčina](Install-Linux-sk) · [🇭🇺 Magyar](Install-Linux-hu) · [🇪🇪 Eesti](Install-Linux-et) · [🇱🇻 Latviešu](Install-Linux-lv) · [🇱🇹 Lietuvių](Install-Linux-lt) · **🇮🇹 Italiano** · [🇵🇹 Português](Install-Linux-pt)

# Installazione su Linux / Ubuntu / Raspberry Pi

Si installa come **servizio in background 24 ore su 24** su Ubuntu, Debian, Raspberry Pi OS e simili. Funziona su macchine Intel/AMD e ARM. È la configurazione migliore per la programmazione, perché la macchina di solito è sempre accesa.

Preferisci un container? Usa invece **[Docker](Install-Docker-it)** — stessa applicazione.

## 1. Scarica e decomprimi

Dall'**[ultima versione](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**:

```bash
tar xzf lymow-ubuntu-vX.Y.Z.tar.gz
cd lymow-ubuntu
```

## 2. Installa

```bash
sudo bash install.sh
```

L'installazione è tutta qui. Prepara un ambiente Python locale, installa il piccolo assistente per la telecamera **go2rtc** (necessario per la telecamera dal vivo via Wi-Fi), installa il servizio in background, apre il firewall, scarica facoltativamente l'assistente per l'accesso remoto e infine stampa il tuo **link locale e un codice QR**.

Ogni passaggio riporta ciò che è successo davvero — se qualcosa non ha potuto essere installato lo dice, e mostra l'errore reale invece di un messaggio generico. Il link stampato viene verificato prima di essere mostrato.

L'assistente per l'accesso remoto si scarica in background, così non può mai rallentare l'installazione, e il resoconto di ciò che ha fatto è scritto in `vendor/cloudflared/install.log`. Se quel download non si completa, il Toolkit installa l'assistente da solo al prossimo avvio (v1.46.3 e successive) — non devi reinstallare.

Si può rieseguire senza problemi — è idempotente, e rieseguirlo è esattamente il modo in cui si aggiorna.

## 3. Aprilo

- Su questa macchina: **http://127.0.0.1:8787**
- Da un telefono o da un altro dispositivo sullo stesso Wi-Fi: il link `http://<questo-ip>:8787` stampato da `install.sh`.

Sul telefono usa **Aggiungi alla schermata Home** per tenerlo come pulsante di un'app. Poi segui **[Primo avvio e accesso](First-Run-and-Sign-In-it)**.

## Accedere con Google — desktop *e* server senza monitor

L'accesso con email/password funziona allo stesso modo ovunque, senza passaggi extra. **«Accedi con Google»** ha bisogno di un vero browser che intercetti la risposta di Google, e `install.sh` configura il caso che ti riguarda:

- **Ubuntu desktop** (questa macchina ha un ambiente grafico): registra un gestore per l'accesso, così l'accesso Google si completa da solo — clic, scegli l'account, fatto. Vedrai `[2b] Desktop detected — Google sign-in handler registered`. Funziona anche aprire la dashboard dal **telefono o da un altro PC**: il Toolkit si accorge che chi la guarda non è su questa macchina e mostra il browser di accesso direttamente dentro la dashboard.
- **Server senza monitor** (Ubuntu Server, un Pi senza desktop): non c'è un browser locale che intercetti la risposta, quindi `install.sh` installa un piccolo browser sulla macchina (Chromium) e «Accedi con Google» si apre **direttamente dentro la dashboard** — accedi lì e si completa da solo, niente da copiare o incollare. Vedrai `[2b] Headless server — Google sign-in opens an on-box browser…`. Se Chromium non può essere installato, si ripiega sull'incollare l'indirizzo restituito — e **l'accesso con email/password evita tutto questo** su un server.

## Il servizio

L'installer crea un servizio systemd che parte all'avvio e si riavvia in caso di errore:

```bash
sudo systemctl status lymow
sudo systemctl restart lymow
sudo systemctl stop lymow
sudo journalctl -u lymow -f      # live logs
```

**Lascialo in esecuzione.** I tagli programmati, le protezioni di sicurezza e la registrazione dello storico partono tutti da questa macchina — la scheda del browser non deve restare aperta, ma il servizio deve essere attivo.

## Opzioni

| Variabile | Effetto |
|---|---|
| `LYMOW_PORT=8791` | Cambia la porta su cui è in ascolto — la regola del firewall, il link stampato e il servizio si adeguano tutti |
| `LYMOW_NO_REMOTE=1` | Salta il download dell'assistente per l'accesso remoto durante l'installazione |

Per esempio: `sudo LYMOW_NO_REMOTE=1 bash install.sh`

## Aggiornamento

Dalla **v1.44.0** il Toolkit ti avvisa quando esce una nuova versione e può installarla per te — **Impostazioni → Aggiornamenti**, oppure il ⚠️ nell'intestazione. Per aggiornare a mano, invece, scarica la nuova versione, decomprimila sopra/accanto alla vecchia cartella ed esegui di nuovo `sudo bash install.sh`. Riutilizza il tuo accesso e i tuoi backup. Vedi **[Aggiornamento](Updating-it)**.

## Fermarlo

Usa il pulsante **Spegni** nel Toolkit, accanto a Esci. Chiede conferma, perché mentre il Toolkit è spento nessuno sorveglia il robot.

Su un server senza monitor ricorda che ti servirà l'accesso al terminale o via SSH per riavviarlo:

```bash
sudo systemctl start lymow
```

Anche riavviare la macchina lo fa ripartire — spegnerla non disattiva il servizio.

## Disinstallazione

```bash
sudo bash uninstall.sh              # add --purge to also delete login + map backups
```

Vedi **[Disinstallazione](Uninstalling-it)**.

## Problemi?

- **Raggiungibile su `localhost` ma rifiutato dagli altri dispositivi** → firewall. Controlla `sudo ufw status verbose`; se la 8787 non è consentita:
  ```bash
  sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload
  ```
  (La 8788, UDP + TCP, porta l'immagine della telecamera WiFi ai browser sugli altri PC della tua rete.)
- **Non raggiungibile per niente** → controlla `sudo systemctl status lymow` e `sudo journalctl -u lymow -n 50`.

Altro in **[Risoluzione dei problemi](Troubleshooting-it)**.
