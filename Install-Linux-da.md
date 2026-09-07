🌐 [🇬🇧 English](Install-Linux) · [🇳🇱 Nederlands](Install-Linux-nl) · [🇩🇪 Deutsch](Install-Linux-de) · [🇫🇷 Français](Install-Linux-fr) · [🇪🇸 Español](Install-Linux-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Install-Linux-fi) · [🇸🇪 Svenska](Install-Linux-sv) · [🇨🇿 Čeština](Install-Linux-cs) · [🇸🇰 Slovenčina](Install-Linux-sk) · [🇭🇺 Magyar](Install-Linux-hu) · [🇪🇪 Eesti](Install-Linux-et) · [🇱🇻 Latviešu](Install-Linux-lv) · [🇱🇹 Lietuvių](Install-Linux-lt) · [🇮🇹 Italiano](Install-Linux-it) · [🇵🇹 Português](Install-Linux-pt)

# Installer på Linux / Ubuntu / Raspberry Pi

Installeres som en **baggrundstjeneste, der kører døgnet rundt**, på Ubuntu, Debian, Raspberry Pi OS og lignende. Virker på Intel/AMD- og ARM-maskiner. Det er den bedste opsætning til tidsplaner, fordi maskinen som regel altid er tændt.

Foretrækker du en container? Brug **[Docker](Install-Docker-da)** i stedet — samme program.

## 1. Hent og pak ud

Fra den **[nyeste version](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**:

```bash
tar xzf lymow-ubuntu-vX.Y.Z.tar.gz
cd lymow-ubuntu
```

## 2. Installer

```bash
sudo bash install.sh
```

Det er hele installationen. Den opretter et lokalt Python-miljø, installerer det lille kamerahjælpeprogram **go2rtc** (nødvendigt for livekameraet over Wi-Fi), installerer baggrundstjenesten, åbner firewallen, henter eventuelt hjælpeprogrammet til fjernadgang og udskriver til sidst dit **lokale link og en QR-kode**.

Hvert trin rapporterer, hvad der faktisk skete — hvis noget ikke kunne installeres, siger den det og viser den rigtige fejl i stedet for en generisk besked. Det link, den udskriver, er kontrolleret, før det vises.

Hjælpeprogrammet til fjernadgang hentes i baggrunden, så det aldrig kan forsinke installationen, og hvad det gjorde skrives til `vendor/cloudflared/install.log`. Hvis den download ikke bliver færdig, installerer Toolkittet selv hjælpeprogrammet, næste gang det starter (v1.46.3 og nyere) — du behøver ikke geninstallere.

Det er sikkert at køre igen — det er idempotent, og at køre det igen er præcis sådan, du opdaterer.

## 3. Åbn det

- På denne maskine: **http://127.0.0.1:8787**
- Fra en telefon eller en anden enhed på samme Wi-Fi: det `http://<this-ip>:8787`-link, som `install.sh` udskrev.

På din telefon kan du bruge **Føj til hjemmeskærm** for at beholde det som en app-knap. Følg derefter **[Første start og login](First-Run-and-Sign-In-da)**.

## Log ind med Google — skrivebord *og* server uden skærm

Login med e-mail/adgangskode virker ens overalt, uden ekstra trin. **„Log ind med Google“** kræver en rigtig browser til at fange Googles svar, og `install.sh` sætter det op, alt efter hvilken situation du er i:

- **Ubuntu-skrivebord** (maskinen har et grafisk skrivebord): den registrerer en login-handler, så Google-login fuldføres af sig selv — klik, vælg din konto, færdig. Du vil se `[2b] Desktop detected — Google sign-in handler registered`. Det virker også at åbne dashboardet fra din **telefon eller en anden pc**: Toolkittet opdager, at den, der kigger, ikke sidder ved denne maskine, og viser login-browseren direkte inde i dashboardet.
- **Server uden skærm** (Ubuntu Server, en Pi uden skrivebord): der er ingen lokal browser til at fange svaret, så `install.sh` installerer en lille browser på maskinen (Chromium), og „Log ind med Google“ åbner **direkte inde i dashboardet** — du logger ind dér, og det fuldføres af sig selv, intet at kopiere eller indsætte. Du vil se `[2b] Headless server — Google sign-in opens an on-box browser…`. Kan Chromium ikke installeres, falder den tilbage til, at du indsætter den returnerede adresse — og **login med e-mail/adgangskode undgår alt dette** på en server.

## Tjenesten

Installationsprogrammet opretter en systemd-tjeneste, der starter ved opstart og genstarter ved fejl:

```bash
sudo systemctl status lymow
sudo systemctl restart lymow
sudo systemctl stop lymow
sudo journalctl -u lymow -f      # live logs
```

**Lad den køre.** Planlagte klipninger, sikkerhedsvagterne og opsamling af historik udløses alt sammen fra denne maskine — browserfanen behøver ikke være åben, men tjenesten skal køre.

## Indstillinger

| Variabel | Virkning |
|---|---|
| `LYMOW_PORT=8791` | Skift den port, den lytter på — firewallreglen, det udskrevne link og tjenesten følger alle med |
| `LYMOW_NO_REMOTE=1` | Spring download af hjælpeprogrammet til fjernadgang over under installationen |

For eksempel: `sudo LYMOW_NO_REMOTE=1 bash install.sh`

## Opdatering

Fra **v1.44.0** fortæller Toolkittet dig, når der er en ny version, og kan installere den for dig — **Indstillinger → Opdateringer**, eller ⚠️ i toppen. Vil du hellere opdatere manuelt, så hent den nyere version, pak den ud oven på/ved siden af den gamle mappe, og kør `sudo bash install.sh` igen. Den genbruger dit login og dine sikkerhedskopier. Se **[Opdatering](Updating-da)**.

## Stop det

Brug knappen **Luk ned** i Toolkittet, ved siden af Log ud. Den spørger først, for mens Toolkittet er slukket, er der intet, der holder øje med plæneklipperen.

På en server uden skærm skal du huske, at du får brug for terminal- eller SSH-adgang for at starte det igen:

```bash
sudo systemctl start lymow
```

Genstart af maskinen starter det også igen — at lukke ned deaktiverer ikke tjenesten.

## Afinstallation

```bash
sudo bash uninstall.sh              # add --purge to also delete login + map backups
```

Se **[Afinstallation](Uninstalling-da)**.

## Problemer?

- **Kan nås på `localhost`, men afvises fra andre enheder** → firewall. Tjek `sudo ufw status verbose`; hvis 8787 ikke er tilladt:
  ```bash
  sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload
  ```
  (8788, UDP + TCP, bærer WiFi-kamerabilledet ud til browsere på andre pc'er i dit netværk.)
- **Kan slet ikke nås** → tjek `sudo systemctl status lymow` og `sudo journalctl -u lymow -n 50`.

Mere i **[Fejlfinding](Troubleshooting-da)**.
