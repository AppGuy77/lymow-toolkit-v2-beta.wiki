🌐 [🇬🇧 English](Home) · [🇳🇱 Nederlands](Home-nl) · [🇩🇪 Deutsch](Home-de) · [🇫🇷 Français](Home-fr) · [🇪🇸 Español](Home-es) · [🇩🇰 Dansk](Home-da) · [🇫🇮 Suomi](Home-fi) · [🇸🇪 Svenska](Home-sv) · [🇨🇿 Čeština](Home-cs) · [🇸🇰 Slovenčina](Home-sk) · [🇭🇺 Magyar](Home-hu) · [🇪🇪 Eesti](Home-et) · [🇱🇻 Latviešu](Home-lv) · [🇱🇹 Lietuvių](Home-lt) · **🇮🇹 Italiano** · [🇵🇹 Português](Home-pt)

# Wiki Lymow Toolkit v2 Beta

Una dashboard gratuita per il robot tagliaerba **Lymow One**. La esegui sul tuo computer, accedi con **il tuo account Lymow** e controlla il tuo robot vero — in più fa un sacco di cose che l'app ufficiale non può fare: una vera programmazione, un calendario con lo storico dei tagli, una mappa della freschezza per zona, mappe di calore RTK e del collegamento radio, e protezioni di sicurezza che mettono in pausa e ripristinano il robot da sole.

> **Progetto indipendente della community — non affiliato, approvato o supportato da Lymow.**
> «Lymow» e «Lymow One» sono usati solo per descrivere con cosa funziona.

> **🧪 Questa è la BETA v2 — Fleet Mode.** Per ora consigliata a chi ha **due o più robot**. Leggete
> prima **[Beta](Beta-it)**: cosa cambia sulla vostra macchina, come tornare indietro, come segnalare un problema. Il Toolkit
> stabile è su https://github.com/AppGuy77/lymow-toolkit-downloads/wiki

**[⬇️ Scarica l'ultima beta](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**

---

## ⚠️ Prima di iniziare

Questo software controlla una **macchina vera con lame rotanti** ed è fornito **senza alcuna garanzia**. Leggi **[Sicurezza e responsabilità](Safety-and-Disclaimer-it)** — è breve.

---

## Pronto in 5 minuti

1. **Installalo** — scegli qui sotto la tua piattaforma.
2. **Apri la dashboard** in un browser, di solito `http://localhost:8787` (oppure `http://<IP-di-quel-computer>:8787` dal telefono).
3. **Imposta una password per la dashboard**, poi **accedi con il tuo account Lymow** — la stessa email e password (o lo stesso account Google) che usi nell'app ufficiale Lymow.
4. **Lascialo in esecuzione.** La programmazione, le protezioni di sicurezza e la registrazione dello storico girano tutte *dal tuo computer*. La scheda del browser **non** deve restare aperta — ma il programma sì, deve restare in esecuzione. Ogni installer può configurarlo come servizio in background sempre attivo.

Guida completa: **[Primo avvio e accesso](First-Run-and-Sign-In-it)**

---

## Guide di installazione

| Piattaforma | Guida | Cosa scarichi |
|---|---|---|
| 🪟 **Windows 10/11** | **[Installazione su Windows](Install-Windows-it)** | `LymowToolkitSetup-vX.Y.Z.msi` |
| 🍏 **macOS** (Intel o Apple Silicon) | **[Installazione su macOS](Install-macOS-it)** | `lymow-mac-vX.Y.Z.tar.gz` |
| 🐧 **Linux / Ubuntu / Raspberry Pi** | **[Installazione su Linux](Install-Linux-it)** | `lymow-ubuntu-vX.Y.Z.tar.gz` |
| 🐳 **Docker** (qualsiasi sistema, NAS, Pi) | **[Installazione con Docker](Install-Docker-it)** | `lymow-docker-vX.Y.Z.tar.gz` |
| 🏠 **Home Assistant** | **[Installazione dell'app HA (add-on)](Install-Home-Assistant-it)** | Repository dell'app store |

Inoltre: **[Aggiornamento](Updating-it)** · **[Disinstallazione](Uninstalling-it)**

---

## Fleet Mode (v2)

Gestire due o più robot come uno solo: **[Fleet Mode](Fleet-Mode-it)** — posizioni, la mappa della flotta, i controlli di flotta,
le schede per robot, il Calendario di flotta, la griglia delle telecamere e le impostazioni trasmesse.

## Come si usa — le cinque schede

La dashboard ha cinque schede. Ognuna ha qui la sua pagina:

| Scheda | Cosa contiene |
|---|---|
| 📊 **[Panoramica](Overview-Tab-it)** | Stato in tempo reale, la mappa, i livelli sovrapposti e i comandi Taglia / Pausa / Torna alla base |
| 📷 **[Controllo remoto](Remote-Tab-it)** | Telecamera dal vivo, guida manuale, rotazione delle lame, LED, 4G on/off |
| 🗓️ **[Calendario e programmazione](Calendar-and-Scheduling-it)** | Calendario dello storico dei tagli, freschezza e programmazione |
| 📜 **[Dati avanzati](Advanced-Data-Tab-it)** | Registro eventi, diagnostica, log RTK, esportazioni |
| ⚙️ **[Impostazioni](Settings-Tab-it)** | Protezioni di sicurezza, backup della mappa, account, luci notturne, **fuso orario**, unità, accesso remoto |

## Per approfondire

- **[Impostazioni di taglio spiegate](Cutting-Settings-Explained-it)** — altezza, velocità, motivo, ordine di taglio, distanza tra le passate e l'unica regola che decide se un'impostazione è per zona o globale.
- **[Mappe, zone e backup](Maps-Zones-and-Backups-it)** — rinominare le zone, tagliare su due mappe, fare backup e ripristino, copiare una mappa su un secondo robot.
- **[Mappe di calore RTK e collegamento](RTK-and-Link-Heat-Maps-it)** — trova le zone morte, posiziona la stazione base RTK e intercetta automaticamente le cadute di segnale casuali.
- **[Protezioni di sicurezza e ripristino automatico](Safety-Guards-and-Auto-Recovery-it)** — cosa mette in pausa il robot, cosa cancella gli errori al posto tuo e cosa, di proposito, non fa.
- **[Accesso remoto e telefono](Remote-Access-and-Phone-it)** — il collegamento permanente, il codice QR e come aggiungerlo alla schermata Home come un'app.

## 📖 Glossario integrato

Ogni termine dell'app è definito **dentro l'app** — tocca **📖** accanto alla versione. È organizzato per scheda, si può cercare, spiega ogni abbreviazione, descrive cosa fa ogni opzione di ogni impostazione e copre tutti i 113 codici di errore e avviso del robot. Si apre sulla scheda che stai già guardando.

## Quando qualcosa non va

- **[Risoluzione dei problemi](Troubleshooting-it)** — inizia da qui.
- **[FAQ](FAQ-it)** — le domande più frequenti.
- **[Segnalare bug e problemi di sicurezza](Reporting-Bugs-and-Security-it)** — come segnalare e cosa non incollare mai in pubblico.
- **[Cronologia delle versioni](Release-History)** — cosa è cambiato, dalla più recente.

---

## ☕ Donazioni

Se il Toolkit ti è utile, puoi sostenerne lo sviluppo su **<https://ko-fi.com/lymow_toolkit>**.

È gratuito e lo sarà sempre — le donazioni sono gradite, mai pretese.

## Community

👉 **Gruppo Facebook:** https://www.facebook.com/share/g/1Jc7YfPStf/

Domande, idee per nuove funzioni e «è successo anche a voi?» vanno tutti lì. Le segnalazioni di bug è meglio farle come [issue](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).

## Ringraziamenti

**[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** — l'integrazione Home Assistant per il Lymow One e il riferimento autorevole per il protocollo del dispositivo su cui si basa questo progetto. Un enorme grazie a quel progetto e ai suoi autori.
