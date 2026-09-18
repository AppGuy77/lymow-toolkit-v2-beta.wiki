🌐 [🇬🇧 English](Troubleshooting) · [🇳🇱 Nederlands](Troubleshooting-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](Troubleshooting-fr) · [🇪🇸 Español](Troubleshooting-es) · [🇩🇰 Dansk](Troubleshooting-da) · [🇫🇮 Suomi](Troubleshooting-fi) · [🇸🇪 Svenska](Troubleshooting-sv) · [🇨🇿 Čeština](Troubleshooting-cs) · [🇸🇰 Slovenčina](Troubleshooting-sk) · [🇭🇺 Magyar](Troubleshooting-hu) · [🇪🇪 Eesti](Troubleshooting-et) · [🇱🇻 Latviešu](Troubleshooting-lv) · [🇱🇹 Lietuvių](Troubleshooting-lt) · [🇮🇹 Italiano](Troubleshooting-it) · [🇵🇹 Português](Troubleshooting-pt)

# Fehlerbehebung

Fang hier an. Die meisten Probleme fallen in eine dieser Kategorien.

---

## Die Karte sieht falsch aus, oder mein Mäher fehlt darauf

**Vor v1.49.1** konnte das Toolkit, wenn die eigene Karte deines Mähers noch nicht angekommen war, eine
**früher gespeicherte Sicherung** zeichnen — manchmal Monate alt — ohne jeden Hinweis darauf. Das tut es nicht
mehr: Sicherungen werden nur noch zum Wiederherstellen verwendet. Kann die Karte nicht angezeigt werden, sagt
dir das Toolkit jetzt, warum (Mäher schläft, Verbindung wird neu aufgebaut, eine andere App hält die
Cloud-Verbindung deines Kontos, oder eine abgelaufene Anmeldung), und wenn es die Kopie aus deinem Lymow-Konto
zeigt, sagt es, wie alt diese Kopie ist.

**Ein fehlendes Mäher-Symbol** auf einer sonst korrekten Karte war ein separater Fehler, ebenfalls in v1.49.1
behoben: Ein am Ursprungspunkt seiner Karte geparkter Mäher meldete seine Position so, dass die Karte sie
verwarf. Fehlt das Symbol nach dem Update immer noch, sagt die Karte jetzt, dass keine Position gemeldet wurde —
manche Mäher melden nur beim Mähen eine.

## „Refresh Token has expired“ / das Toolkit wirkt verbunden, aber nichts funktioniert

Deine Lymow-Anmeldung ist abgelaufen. Lymows Cloud gibt jeder Anmeldung eine Lebensdauer von etwa einem
Monat, und nichts hier kann sie verlängern.

**Ab v1.49** sagt dir das Toolkit das und zeigt von selbst den Anmeldebildschirm, mit E-Mail-Adresse und
Region ausgefüllt — anmelden, fertig. Setze bei der Gelegenheit den Haken bei **Angemeldet bleiben**, dann
fragt es nicht wieder ([wie das geschützt ist](First-Run-and-Sign-In-de)).

**Auf v1.48.2 und früher** konnte es dir das nicht sagen: Die Mäherliste schlug fehl, Schaltflächen taten
nichts, und die Lösung war **Abmelden** (oben rechts) und erneut anmelden — die einzige Aktion, die die
gespeicherte Anmeldung löschte.

Am Mäher ist nichts betroffen, und dein gespeicherter Link für unterwegs funktioniert weiter, sodass du dich
von überall anmelden kannst.

## 🌐 Ich kann das Dashboard gar nicht öffnen

**1. Läuft es überhaupt?**

| Plattform | Prüfung |
|---|---|
| Windows | `Get-Service LymowToolkit` in PowerShell — oder das **Lymow Tray**-Symbol verwenden |
| Linux | `sudo systemctl status lymow` |
| macOS | ist das Terminal-Fenster mit `./lymow` noch offen? |
| Docker | `docker compose ps` und `docker compose logs --tail 50` |
| Home Assistant | die Add-on-Seite muss **Gestartet** anzeigen |

**2. Erreicht der Host selbst es?**

```bash
curl -v http://localhost:8787
```

- **Funktioniert lokal, schlägt von anderen Geräten fehl** → Firewall oder falsche IP → Abschnitt unten.
- **Schlägt auch lokal fehl** → sieh in die Protokolle:
  - Windows: `C:\ProgramData\Lymow\logs\service.log`
  - Linux: `sudo journalctl -u lymow -n 50`
  - Docker / HA: `docker compose logs --tail 50` / der Tab **Protokoll** des Add-ons
  - Suche nach `Uvicorn running on http://0.0.0.0:8787` — fehlt diese Zeile, ist es nie gestartet, und der
    Fehler darüber sagt, warum.

**3. Du nutzt Docker, es funktioniert auf `localhost`, wird aber vom Handy abgewiesen?**
Du verwendest mit ziemlicher Sicherheit die falsche Compose-Datei. Linux/NAS/Pi verwenden `docker-compose.yml`;
Docker Desktop unter macOS/Windows verwendet `docker-compose.desktop.yml`. Siehe
**[Installation mit Docker](Install-Docker-de)**.

---

## 📱 Funktioniert am Computer, aber nicht vom Handy

1. **Richtige Adresse?** Verwende die **LAN-IP** des Computers, nicht `localhost`:
   `ipconfig` (Windows) · `hostname -I` (Linux) · Systemeinstellungen → WLAN → Details (macOS).
2. **Gleiches WLAN?** Handys wechseln gern unbemerkt auf Mobilfunk oder in ein Gastnetz, das vom Rest des
   LANs isoliert ist.
3. **Firewall** — der übliche Übeltäter:
   - **Linux:** `sudo ufw status verbose`; falls 8787 nicht erlaubt ist:
     `sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload`
   - **Windows:** die Docker-/Windows-Abfrage bestätigen oder in einer PowerShell mit Administratorrechten:
     `New-NetFirewallRule -DisplayName "Lymow 8787" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 8788`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8788`
     (Der `.msi`-Installer legt diese Regeln für dich an — falls du sie entfernt hast, stellt das sie wieder her.
     8788 überträgt das WLAN-Kamerabild an Browser auf anderen PCs in deinem Netzwerk.)
   - **macOS:** Systemeinstellungen → Netzwerk → Firewall → eingehende Verbindungen erlauben.

---

## 🔑 Anmeldeprobleme

**Mein Mäher taucht nicht in der Liste auf.**
In neun von zehn Fällen ist es die **falsche Region**. Nutze **Abmelden** in der Kopfzeile und melde dich dann
erneut an, mit **USA**, **Europa**, **Sydney** oder **Hongkong** — je nachdem, wo dein Lymow-Konto angelegt
wurde.

**„Mit Google anmelden“ oder „Mit Apple anmelden“ wird nicht abgeschlossen.**
- Du schaust vom **Handy oder einem anderen Computer** aus? Der Anmelde-Browser läuft auf dem
  **Toolkit-Computer**, der Passwort-Manager deines Handys kann also nichts ausfüllen — tippe das Passwort
  einmal ein.
- **Apple vom Handy oder einem anderen Computer:** nimm die E-Mail-Adresse und das Passwort deines
  Apple-Accounts plus den 6-stelligen Code. Apples Option **Mit iPhone anmelden** wird nur angeboten, wenn du
  dich am Toolkit-Computer selbst anmeldest.
- Dass sich das Anmeldefenster **von selbst schließt**, ist normal. Geh zurück zum Toolkit-Tab; meist bist du
  schon angemeldet.
- Auf einem **Linux-Server ohne Bildschirm** nutzt die Anmeldung ein Chromium auf dem Gerät. Konnte es nicht
  installiert werden, nimm stattdessen **E-Mail/Passwort** — das braucht nichts davon.
- Siehe **[Erster Start und Anmeldung](First-Run-and-Sign-In-de)**.

**Ich habe mein Dashboard-Passwort vergessen.**
Nutze **Passwort vergessen?** auf dem Sperrbildschirm. Das löscht das Passwort, damit du ein neues festlegen
kannst, und meldet das Toolkit zur Sicherheit auch von deinem Lymow-Konto ab — damit niemand allein mit einem
neuen Passwort an deinen Mäher kommt. Danach meldest du dich erneut bei Lymow an; deine Karten, Sicherungen
und Einstellungen bleiben erhalten.

Bis du dich wieder bei Lymow angemeldet hast, sind geplante Mähvorgänge und die Schutzfunktionen gestoppt.

---

## 🔌 „Eine andere App nutzt dieses Konto“ / die Verbindung bricht ständig ab

**Die Lymow-Cloud erlaubt eine Verbindung pro Konto.** Wenn die offizielle Handy-App, eine zweite
Toolkit-Installation (etwa ein NAS *und* ein Home-Assistant-Add-on) oder eine andere Integration gleichzeitig
angemeldet ist, werfen sie sich abwechselnd gegenseitig raus.

Das Toolkit erkennt das und geht besonnen damit um — es sagt es in der Kopfzeile, nimmt sich zurück, statt um
die Verbindung zu kämpfen, und zeichnet jeden Abbruch im **Ereignisprotokoll** auf. Befehle wie das
Umschalten des Lichts überstehen einen kurzen Abbruch, statt fehlzuschlagen.

**Die Lösung:** Lass **eine** Toolkit-Instanz laufen und schließe die offizielle Lymow-App, wenn du sie nicht
gerade aktiv benutzt.

Die Kopfzeile unterscheidet auch **„Verbindung wird neu aufgebaut…“** von einer gesunden Verbindung im
Ruhezustand, sodass du ein echtes Problem von einer stillen Phase unterscheiden kannst.

---

## 🎯 Eine Zone mäht mit dem falschen Muster oder den falschen Einstellungen

Vor v1.50.3 konnte der Start eines Mähvorgangs unbemerkt einen Teil der auf dem Mäher gespeicherten
Zoneneinstellungen löschen (der Mäher ersetzt die Einstellungen einer Zone komplett, und das Toolkit schrieb
nur eine Teilmenge) — eine Zone mit eigenem Winkel mähte dann stattdessen im globalen Muster. v1.50.3
korrigiert die Schreibvorgänge, aber eine bereits gelöschte Zone bleibt gelöscht, bis sie erneut geschrieben
wird: **Öffne die Einstellungen dieser Zone und drücke einmal Speichern**. Das Ereignisprotokoll zeigt dann
„Zoneneinstellungen gesendet“ und „Zoneneinstellungen auf dem Mäher bestätigt“ mit allem, was die Zone
tatsächlich verwenden wird.

## 📷 Die Kamera startet nicht

1. **Ist der Mäher wach?** Ein angedockter, schlafender Mäher kann die Kamera nicht mit Strom versorgen. Weck
   ihn auf und versuch es mit dem Mäher **abseits der Ladestation**.
2. **WLAN oder 4G.** Der kostenlose WLAN-Kamerapfad funktioniert nur, wenn das **Toolkit im selben Netzwerk
   wie der Mäher** ist. Anderswo installiert, verwendet die Kamera immer **4G — Mobilfunkdaten**. Die
   Statuszeile sagt dir, welchen Weg du gerade nutzt.

2b. **DEIN ROUTER MUSS MULTICAST ERLAUBEN.** Das ist die mit Abstand häufigste Ursache für „die WLAN-Kamera
   verbindet sich nie, sie weicht immer auf 4G aus“ — und es sieht genau aus wie eine kaputte Kamera, im
   Toolkit **und** in der offiziellen Lymow-App. Die WLAN-Kamera ist eine **direkte Verbindung zwischen deinem
   Handy/PC und dem Mäher**, und die beiden finden sich über **Multicast** (mDNS). Blockiert oder beschneidet
   dein Router Multicast zwischen WLAN-Geräten, können sie sich nie treffen, und das Bild startet nie. Prüfe
   diese Punkte an deinem Router (die Namen variieren je nach Hersteller):

   | Einstellung | Einstellen auf |
   |---|---|
   | **Multicast-Routing aktivieren** (LAN → IPTV) | **Aktivieren** |
   | **IGMP Snooping** (Wireless → Professionell) | **Aktivieren** |
   | Standard-IGMP-Version | IGMP v3 |
   | Fast Leave aktivieren | Aktivieren |

   Ein funktionierendes Beispiel (Asus/Asuswrt-Merlin): *Multicast-Routing = Aktivieren, IGMP Snooping =
   Aktivieren, IGMP v3, Fast Leave = Aktivieren, UDP Proxy = 0*. **IGMP Snooping AUSZUSCHALTEN macht die
   WLAN-Kamera kaputt** — es muss AN sein, zusammen mit dem Multicast-Routing.

   Stelle außerdem sicher, dass Mäher und Handy/PC im **selben Netzwerk** sind — nicht in einem Gast- oder
   IoT-Netz, das die meisten Router absichtlich von allem anderen isolieren.

   Mit deinem Mäher oder dem Toolkit ist nichts verkehrt, wenn das passiert: **4G funktioniert weiter**, weil
   es über die Cloud hinausgeht statt durch dein eigenes Netzwerk.

2c. **Ein SCHWACHES WLAN-Signal ist ein anderes Problem.** Sagt das Toolkit *„WLAN-Signal zu schwach für
   Video“* mit einem Wert von **-75 dBm** oder darunter, hilft keine Router-Einstellung — das WLAN des Mähers
   selbst ist an seinem Standort zu schwach für einen Videostream. Stell den Mäher näher heran, setze einen
   Access Point / Repeater in der Nähe des Rasens oder nutze 4G für die Kamera. (Telemetrie und Befehle sind
   winzig und überleben eine schwache Verbindung noch lange, nachdem das Video aufgehört hat.)
3. **Erzwingen.** Mit der Einstellung **Kameraverbindung** (Auto / Wi-Fi / 4G) wählst du selbst. Läuft dein
   Mäher ohnehin nur über Mobilfunk, stelle **4G** ein. Die Wahl gilt pro Mäher und ist in der Fernsteuerung, der
   Übersichtskamera und im Raster dieselbe, auf jedem Gerät, mit dem du dich anmeldest.
3b. **Ein abgelehntes Bild sagt, warum.** Wenn das Toolkit kein WiFi-Bild zeigt, nennt die Statuszeile den
   Grund — zum Beispiel, dass der Mäher seine eigene Adresse noch nicht gemeldet hat und der Cloud-Eintrag für ihn
   die Adresse eines anderen Mähers ist — und es versucht es von selbst erneut, sobald der Mäher antwortet. Der
   allgemeine Hinweis „gleiches Netzwerk / Multicast“ erscheint nur, wenn gar nichts geantwortet hat.
3c. **„Über das Toolkit“ ist das Relais** (v2.1.8). Von unterwegs, über Home Assistant oder Nabu Casa, oder wenn
   die direkte Verbindung nicht zustande kam, holt das Toolkit die Kamera über dein Heimnetz und leitet sie an dich
   weiter. Steht in der Statuszeile *„WiFi über das Toolkit abgelehnt: …“*, sind die Worte danach der Grund des
   Toolkits selbst — zum Beispiel ein volles Datenlaufwerk (das Toolkit nennt seinen freien Platz). Zeigt ein
   iPhone **„Tippen, um das Live-Bild zu starten“**, hat das Telefon selbst die automatische Wiedergabe blockiert
   (Stromsparmodus): tippe darauf. Ein Windows-PC auf einer einfachen `http://`-Seite spielt das Relais per WebRTC
   über Port 8788 des Toolkit-Computers ab; *„konnte den Video-Port des Toolkit-Computers nicht erreichen“* heißt,
   dass dieser Port in der Firewall des Toolkit-Computers blockiert ist (der Windows-Installer öffnet ihn;
   Docker Desktop braucht die `8788`-Zuordnungen aus der Compose-Datei).
4. **Es versucht es auf 4G einmal von selbst erneut** und sagt dann klar, dass es nicht starten konnte, statt
   ewig zu drehen. Ein Stream, der mittendrin abbricht, meldet **„Verbindung verloren“**.
5. **Unter macOS oder Linux funktionierte die WLAN-Kamera vor v1.44.0 überhaupt nicht.** Eine benötigte
   Komponente (ffmpeg) war nicht installiert, sodass sie in jeder Sitzung stillschweigend auf **4G —
   Mobilfunkdaten** auswich. Ein Update behebt das — und ab v1.50.2 wird ffmpeg gar nicht mehr verwendet: Die
   WLAN-Kamera läuft über einen viel kleineren Helfer (go2rtc), den der Installer für dich einrichtet und dir
   sagt, falls er es nicht kann.
6. **Unter macOS mit `sudo` installieren.** Ohne läuft das Toolkit als gewöhnliche Hintergrund-App, und macOS
   verwehrt solchen Apps den Zugriff auf Geräte in deinem eigenen Netzwerk — die Kamera scheitert mit
   **„No route to host“**, obwohl der Mäher erreichbar ist. Siehe
   **[Installation unter macOS](Install-macOS-de)**.

Ab v1.44.0 sagt das Toolkit, *warum* die Kamera gescheitert ist, statt immer dem WLAN die Schuld zu geben —
eine fehlende Komponente, ein unerreichbarer Mäher und ein abgewiesener Stream lesen sich jetzt unterschiedlich.

Siehe **[Tab Fernsteuerung](Remote-Tab-de)**.

---

## 🌍 Der QR-Code zeigt nur meine lokale IP-Adresse

Der Handy-Bildschirm zeigt `http://192.168.x.x:8787`, und der Link für unterwegs erscheint nie.

Der Link für unterwegs braucht ein kleines Hilfsprogramm. Es ist bei Windows, Docker und Home Assistant
enthalten und wird bei der Installation unter **Linux oder macOS** heruntergeladen — wurde dieser Download
nicht fertig, konnte der Fernzugriff nie starten. Vor **v1.46.3** hat nichts darauf hingewiesen, weshalb es so
aussah, als sei der Link einfach nur langsam.

**Aktualisiere auf v1.46.3 oder neuer.** Das Toolkit installiert den Helfer beim Start und jedes Mal, wenn du
den Fernzugriff wieder einschaltest, selbst, prüft vor der Verwendung, ob er funktioniert, und der
Handy-Bildschirm sagt dir jetzt, ob er gerade heruntergeladen wird oder warum er nicht starten kann. Von Hand
musst du nichts installieren.

Zwei weitere Dinge, die du prüfen solltest: Du musst **bei deinem Lymow-Konto angemeldet** sein, damit der
Link erzeugt wird, und der Schalter **Fernzugriff** (neben der QR-Schaltfläche) muss an sein. Alle Details
unter **[Fernzugriff und dein Handy](Remote-Access-and-Phone-de)**.

---

## 🔁 Die Markierung bei „Unterwegs-Zugriff“ wechselt ständig zwischen „Startet“ und „Dienst läuft nicht“

Die Markierung neben dem Schalter **Unterwegs-Zugriff** wechselt alle paar Sekunden zwischen ⌛ Startet und ❌ Dienst läuft nicht — und trotzdem öffnet sich die mower-xxxx-Adresse auf deinem Handy.

Vor **v2.5.1-beta** hielt das Relay nur einen Schlüssel pro Lymow-Konto. Waren zwei Toolkits mit demselben Konto angemeldet — ein Home-Assistant-Add-on und ein PC, oder ein neuer PC, während der alte noch lief —, warf jedes das andere etwa alle 30 Sekunden vom Relay, und deine Adresse funktionierte weiter von dem Toolkit, das sie gerade hielt. Das flackernde Toolkit war das abgewiesene.

**Aktualisiere auf v2.5.1-beta oder neuer.** Beide Toolkits bleiben jetzt registriert, und die Markierung sagt, was wirklich passiert: **Schlüssel vom Relay abgelehnt — wird neu registriert** heilt sich innerhalb von etwa 30 Sekunden von selbst; **Adresse wird von einem anderen Toolkit dieses Kontos benutzt** heißt, dass das andere Toolkit deine Adresse hält (es kann immer nur eines, und dieses prüft alle 30 Sekunden erneut); **Relay nicht erreichbar** heißt, dass dieser Computer den Relay-Server gerade nicht erreicht. Wolltest du nur ein Toolkit betreiben, melde das nicht mehr benötigte ab oder deinstalliere es. Alle Details unter **[Fernzugriff & Handy](Remote-Access-and-Phone-de)**.

---

## 🗓️ Ein geplanter Mähvorgang ist nicht gelaufen

In der Reihenfolge der Wahrscheinlichkeit:

1. **Das Toolkit lief nicht** — Computer aus, im Ruhezustand, Dienst gestoppt, Container nicht gestartet.
   Zeitpläne werden von *deinem Computer* ausgelöst. Das ist die Ursache Nummer eins.
2. **Zeitzone** — **Einstellungen → Zeitzone** (seit v1.45.0 ein eigener Abschnitt); Zeitpläne laufen zu
   dieser Ortszeit, nicht in der Zeitzone des Browsers oder des Rechners, auf dem das Toolkit läuft.
3. **Der Mäher konnte nicht starten** — angedockt mit einem Fehler, niedriger Akku oder Regen bei
   ausgeschaltetem „Bei Regen mähen“.
4. **Eine verkettete Aufgabe am selben Tag** wartete noch darauf, dass der vorherige Mähvorgang fertig wird.
5. **Konkurrenz um die Verbindung** — siehe den Abschnitt oben.

Das **Ereignisprotokoll** unter **[Erweiterte Daten](Advanced-Data-Tab-de)** sagt dir, welche es war.

---

## 🌱 Zonenfrische / Kalender sieht falsch aus oder ist langsam

**Beim ersten Öffnen dauert es eine Weile.** Es liest deine **echte** Mähhistorie Seite für Seite aus der
Lymow-Cloud. Es fängt damit an, sobald du dich verbindest, und speichert danach zwischen. Solange das Toolkit
läuft, bleibt es aktuell.

**Eine Zone, die ich gemäht habe, ist immer noch rot.** Die Zonenfrische rechnet nur Zonen an, die ein
**abgeschlossener** Mähvorgang tatsächlich als gemäht gemeldet hat — sie rät nie. Ein unterbrochener
Mähvorgang oder einer, der keine Zonenliste gemeldet hat, färbt nichts. Das ist Absicht: Ein zu
optimistisches Grün ist schlimmer als ein veraltetes Rot.

**Alles ist grün / alles ist rot.** Prüfe deine Tages-Schwellenwerte in
**[Einstellungen](Settings-Tab-de)** und probiere, **Erweitert** umzuschalten (das bezieht jeden Mäher des
Kontos ein). Ist es dann immer noch eindeutig falsch, lohnt sich eine
[Meldung](Reporting-Bugs-and-Security-de).

---

## 🖌️ Die Einfärbung der gemähten Fläche sieht falsch aus

- **Fast nichts eingefärbt, obwohl der Fortschritt 50–60 % anzeigt?** Das war ein Fehler, behoben in
  **v1.45.1** — [aktualisieren](Updating-de). Vorher zeichnete das Toolkit den Bericht des Mähers als dünne Spur
  aus Punkten statt als die Flächen, die er beschreibt, sodass sich nur schmale Streifen füllten und der offene
  Rasen unberührt wirkte.
- **Die Einfärbung sieht viel dünner aus als früher?** Das ist Absicht, ab **v1.45.2**. Sie wurde früher etwa
  viermal zu breit gezeichnet — ein Band von rund 1,7 m für einen Mäher, der 40 cm schneidet —, was Lücken
  überdeckte. Jetzt wird sie in der echten Schnittbreite des Mähers gezeichnet, sodass ausgelassene Streifen und
  Überlappungen ehrlich sichtbar werden. Die eingefärbte gemähte Fläche selbst ist unverändert; sie kommt direkt
  vom Mäher.
- **Überall grün, bis auf ein paar Flecken innerhalb einer Zone?** Diese Flecken sind korrekt — der Mäher
  meldet die Stellen, die er auslassen musste (Hindernisse, unerreichbarer Boden), und das Toolkit zeigt sie,
  statt so zu tun, als wäre die Zone lückenlos.
- **Eine fertige Zone zeigt jetzt Lücken, wo sie früher komplett grün wurde?** Das ist Absicht, ab
  **v1.48.2**. Das Fertigstellen einer Zone füllte früher ihre gesamte Form aus, was auch Boden übermalte, den
  der Mäher nie erreicht hat. Die Karte zeigt jetzt nur, was der Mäher als gemäht gemeldet hat, eine fertige
  Zone kann also fleckig aussehen — und wo sie das tut, ist der Rasen auch fleckig.
- Sie zeigt die **aktuelle Mähsitzung** und **wird automatisch gelöscht, wenn ein neuer Mähvorgang startet** —
  vom Toolkit, von der offiziellen App oder von einem Zeitplan.
- Die **Schaltfläche 🗑️** löscht sie dauerhaft, bis du wieder mähst; dieses Löschen übersteht Neustarts.
- Den Schalter **Gemäht** auszuschalten **verbirgt** sie nur — die Aufzeichnung läuft weiter.
- Eingefärbt wird nur dort, wo der Mäher tatsächlich mäht, Verbindungswege erscheinen also blau und Sperrzonen
  bleiben leer. Das ist korrekt, kein Fehler.

---

## ⏸️ Der Mäher pausiert ständig (oder nie)

**Er pausiert ständig an einer Stelle.** Diese Stelle verrät dir etwas Echtes — sieh dir
**[Verbindungs-Heatmap und Präzisions-Heatmap](RTK-and-Link-Heat-Maps-de)** dafür an. Hält der Mäher dort per
Kamera wirklich sauber die Spur, stelle diese Zone oder diesen Verbindungsweg auf **Nur bei komplettem Abriss**
oder **Hier nie pausieren** (Verbindungsschutz), oder gib ihm eine lockerere Präzisionsgrenze. Stell es für
*diese Stelle* ein, nicht global.

**Er pausiert in dem Moment, in dem ein Mähvorgang startet, obwohl „Nahe der Ladestation überspringen“
eingestellt ist.** Behoben in v1.41. Zwei getrennte Fehler: Die Einstellung wurde an der Ladestation nie
angewendet, und der Wert des Präzisionsschutzes wurde nie gespeichert, sodass er bei jedem Neuverbinden und
Neustart auf 0 zurückfiel. Aktualisiere und prüfe dann, ob der Wert nach einem Neustart noch da ist.

**Er verlässt die Ladestation nicht.** Steht die Ladestation in einer Garage, einer Scheune oder dicht am
Haus, sind Fix und Funkverbindung genau dort beide schlecht. Erhöhe **Nahe der Ladestation überspringen** —
beide Schutzfunktionen haben die Einstellung, bis zu 100 m.

**Der Mäher hat Sekunden nach der Abfahrt von der Ladestation mit „Nur GPS“ auf dem Bildschirm pausiert, und die offizielle App sagte Fixed.** Vor v2.2.2 hat die Präzisionsüberwachung nur das Positionierungs-Flag des Mähers beurteilt, und dieses Flag zeigt nach jeder Abfahrt 5 bis 30 Sekunden lang Nur GPS, während der RTK-Empfänger mit Zentimetergenauigkeit auf Fixed bleibt. Seit v2.2.2 kommt das Urteil aus beiden Messwerten — also aktualisieren. Passiert es weiterhin, öffne die RTK-Logs: eine Zeile mit **Fix-Qual.** 1 und **RTK** 2 ist genau dieser Aussetzer, für den der Empfänger gebürgt hat; eine Zeile mit **Fix** 0 oder 1 und **RTK** 0 ist ein echter Fixverlust an dieser Stelle.

**Ich habe eine lockere Grenze gesetzt, und er pausiert trotzdem.** In Versionen vor v1.39 ließ ein sehr
schlechter Messwert das Toolkit den Großteil des Grundstücks auf einmal einbeziehen und die strengste Grenze
anwenden, die es irgendwo fand, sodass eine lockere Grenze für genau diese Stelle nie greifen konnte.
Aktualisiere. Prüfe außerdem, ob nichts, was diese Stelle *überlappt*, eine strengere Einstellung hat — die
strengste gewinnt immer.

**Er pausiert nie.** Prüfe, ob der Hauptschalter der Schutzfunktion im ⚙️-Fenster an ist und ob das Toolkit
überhaupt läuft — Schutzfunktionen arbeiten nur, solange es läuft.

**Zufällige Pausen, beide RTK-Wächter aus, nichts von der offiziellen App, Fortsetzen funktioniert immer.** Das war die Widerstandsregel. Der Mäher meldet „festgefahren – befreit sich“, sobald er zurücksetzt und dreht, um an etwas vorbeizukommen, und jede Version vor v2.2.3 hat ihn in dem Moment pausiert, in dem dieser Zustand auftrat — und damit ein Manöver abgebrochen, das der Mäher selbst beendet hätte —, und bei ausgeschalteter Auto-Wiederaufnahme stand er dann pausiert ohne Fehlercode da (also ohne App-Benachrichtigung). Stellen mit schlechtem RTK verschlimmern es: Dort weicht der Mäher öfter ab und rutscht mehr. Seit v2.2.3 gibt die Regel dem Mäher zuerst **30 Sekunden**, um sich selbst zu befreien, so wie die offizielle App. Aktualisieren, dann das Ereignisprotokoll öffnen: Jede Zeile **Mähvorgang pausiert** sagt jetzt, **wer pausiert hat** — das Toolkit (und welche Regel, welcher Wächter oder welche Schaltfläche) oder „nicht vom Toolkit befohlen“, was bedeutet, dass der Mäher selbst pausiert hat oder eine andere App. Diese Zeile ist das Erste, was man bei jeder unerwarteten Pause liest.

## 🎮 Die Fernsteuerung hat meinen Mähvorgang beendet

Behoben in v1.41. Das Verlassen der manuellen Steuerung brach den Mähvorgang früher ab und verwarf seinen
Fortschritt. Jetzt wird der Mähvorgang stattdessen **pausiert**, du drückst also **Fortsetzen**, und er macht
weiter.

Seit v2.2.3 passiert diese Pause nur, wenn der Mäher wirklich ferngesteuert war. Die Aktionen Stopp, Andocken und Abbrechen von Home Assistant holen den Mäher sicherheitshalber ebenfalls aus dem Fernsteuerungsmodus, und vor v2.2.3 hat dieser Schritt einen Mäher pausiert, der einfach nur gemäht hat. Das Ereignisprotokoll sagt entweder **Fernsteuerung verlassen — Mähen pausiert** oder **Fernsteuerung verlassen — das Mähen wurde nicht pausiert**.

## 🔒 „Update-Prüfung fehlgeschlagen — certificate verify failed“

Behoben in **v1.48.2**. Bist du auf einer früheren Version, musst du einmal von Hand aktualisieren (hol dir
den Installer aus der [neuesten Version](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest));
danach funktionieren In-App-Updates normal.

Das Toolkit konnte sich anmelden, deinen Mäher anzeigen und einwandfrei laufen und trotzdem mit einem
Zertifikatsfehler daran scheitern, nach Updates zu suchen oder sie zu installieren — und seine eigene Meldung
schob wenig hilfreich einem Virenscanner oder Proxy die Schuld zu. Meist war es keins von beiden. Verschiedene
Teile des Toolkits prüften Internet-Zertifikate gegen verschiedene Listen, und der Teil für die Updates
verwendete eine, die auf manchen Installationen leer ist. Jede Verbindung nutzt jetzt dieselbe geprüfte Liste,
**zusätzlich zu allem, dem dein Computer bereits vertraut**, sodass nichts, was vorher funktioniert hat,
aufhört zu funktionieren.

Wenn dein Arbeitgeber oder dein Virenscanner sichere Verbindungen tatsächlich untersucht, steht dessen
Zertifikat in keiner Standardliste. Speichere dieses Zertifikat in einer Datei und setze **`LYMOW_CA_BUNDLE`**
auf ihren Pfad:

- **Windows:** `setx /M LYMOW_CA_BUNDLE "C:\ProgramData\Lymow\corporate-root.pem"`, dann den Lymow-Dienst
  neu starten.
- **Linux/macOS:** `LYMOW_CA_BUNDLE=/path/to/root.pem` zur Umgebung des Dienstes hinzufügen und ihn neu starten.
- **Docker:** `-e LYMOW_CA_BUNDLE=/data/root.pem`, mit der Datei in deinem eingebundenen `./data`.

Kann die Datei nicht gelesen werden, sagt das Toolkit das, statt sie stillschweigend zu ignorieren.

---

## ⚙️ Eine Einstellung bleibt nicht erhalten

- **Karteneinstellungen brauchen einen Mäher im Ruhezustand.** Schnittwinkel, Bahnabstand, Mähreihenfolge,
  Randrunden und Co. werden in die Karte geschrieben, und der Mäher darf dabei nicht mähen.
- **Prüfe die Pro-Zone-Regel.** Nichts ausgewählt = **global**. Zonen ausgewählt = nur die Werte, die vom
  globalen abweichen, werden zu den individuellen Einstellungen **dieser Zonen**. Scheint eine Einstellung
  „zurückzuspringen“, siehst du womöglich einen anderen Geltungsbereich als den, den du gespeichert hast, oder
  ein globales Speichern hat **Zonen überschreiben** gewählt. Siehe
  **[Schnitteinstellungen](Cutting-Settings-Explained-de)**.
- **Zoneneinstellungen werden auf dem Mäher gespeichert**, sie gelten also, egal ob das Toolkit läuft oder
  nicht. **Kartenkonfigurations-Scan** (Einstellungen → Erweitert) listet für jede Zone auf, was sie selbst
  speichert und womit sie mähen wird.
- Jeder Kartenschreibvorgang wird **zurückgelesen und bestätigt**. Wurde er nicht übernommen, sagt dir das
  Toolkit das, statt Erfolg zu behaupten.

---

## 🪟 Windows Defender hat den Installer gemeldet

Die unsignierte **`.exe`** kann einen Fehlalarm auslösen (oft `Trojan:Script/Wacatac.H!ml`). Das ist eine
bekannte Eigenheit der Machine-Learning-Erkennung, die unsignierte Installer branchenweit trifft. **Nimm die
`.msi`** — genau deshalb ist sie der Standard. Siehe **[Installation unter Windows](Install-Windows-de)**.

---

## Die Version zeigt 0.0.0

Bei der Installation oder beim Bauen des Containers ist etwas schiefgegangen. Installiere aus der
[neuesten Version](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest) neu, und wenn es
bleibt, [melde es](Reporting-Bugs-and-Security-de).

---

## Immer noch nicht weiter?

1. Halte deine **Version** (Kopfzeile) und ein **📋 Kopieren** des **Ereignisprotokolls** aus
   **[Erweiterte Daten](Advanced-Data-Tab-de)** bereit.
2. Frag in der [Facebook-Gruppe](https://www.facebook.com/share/g/1Jc7YfPStf/) oder eröffne ein
   [Issue](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).
3. **Füge nirgendwo öffentlich** deine Kontoanmeldung oder rohe Karten-/GPS-Daten ein.
