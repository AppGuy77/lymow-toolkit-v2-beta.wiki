🌐 [🇬🇧 English](Install-Linux) · [🇳🇱 Nederlands](Install-Linux-nl) · [🇩🇪 Deutsch](Install-Linux-de) · [🇫🇷 Français](Install-Linux-fr) · [🇪🇸 Español](Install-Linux-es) · [🇩🇰 Dansk](Install-Linux-da) · [🇫🇮 Suomi](Install-Linux-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Install-Linux-cs) · [🇸🇰 Slovenčina](Install-Linux-sk) · [🇭🇺 Magyar](Install-Linux-hu) · [🇪🇪 Eesti](Install-Linux-et) · [🇱🇻 Latviešu](Install-Linux-lv) · [🇱🇹 Lietuvių](Install-Linux-lt) · [🇮🇹 Italiano](Install-Linux-it) · [🇵🇹 Português](Install-Linux-pt)

# Installera på Linux / Ubuntu / Raspberry Pi

Installeras som en **bakgrundstjänst dygnet runt** på Ubuntu, Debian, Raspberry Pi OS och liknande. Fungerar på Intel/AMD- och ARM-maskiner. Det här är den bästa uppsättningen för schemaläggning, eftersom maskinen oftast alltid är på.

Föredrar du en container? Använd **[Docker](Install-Docker-sv)** i stället — samma program.

## 1. Ladda ner och packa upp

Från den **[senaste versionen](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**:

```bash
tar xzf lymow-ubuntu-vX.Y.Z.tar.gz
cd lymow-ubuntu
```

## 2. Installera

```bash
sudo bash install.sh
```

Det är hela installationen. Den sätter upp en lokal Python-miljö, installerar den lilla kamerahjälparen **go2rtc** (behövs för Wi-Fi-livekameran), installerar bakgrundstjänsten, öppnar brandväggen, hämtar eventuellt hjälparen för fjärråtkomst och skriver sedan ut din **lokala länk och en QR-kod**.

Varje steg rapporterar vad som faktiskt hände — om något inte kunde installeras säger den det, och visar det riktiga felet i stället för ett allmänt meddelande. Länken som skrivs ut kontrolleras innan den visas.

Hjälparen för fjärråtkomst laddas ner i bakgrunden så att den aldrig kan fördröja installationen, och vad den gjorde skrivs till `vendor/cloudflared/install.log`. Om den nedladdningen inte blir klar installerar Toolkit hjälparen själv nästa gång det startar (v1.46.3 och nyare) — du behöver inte installera om.

Det är säkert att köra igen — det är idempotent, och att köra igen är precis så du uppdaterar.

## 3. Öppna det

- På den här maskinen: **http://127.0.0.1:8787**
- Från en telefon eller en annan enhet på samma Wi-Fi: länken `http://<den-här-ip:n>:8787` som `install.sh` skrev ut.

På telefonen använder du **Lägg till på hemskärmen** för att behålla den som en appknapp. Följ sedan **[Första start och inloggning](First-Run-and-Sign-In-sv)**.

## Logga in med Google — skrivbord *och* huvudlös server

Inloggning med e-post/lösenord fungerar likadant överallt, utan extra steg. **”Logga in med Google”** behöver en riktig webbläsare som fångar upp Googles svar, och `install.sh` ordnar det för det fall som gäller dig:

- **Ubuntu desktop** (den här maskinen har ett grafiskt skrivbord): den registrerar en inloggningshanterare, så att Google-inloggningen slutförs av sig själv — klicka, välj ditt konto, klart. Du ser `[2b] Desktop detected — Google sign-in handler registered`. Att öppna instrumentpanelen från din **telefon eller en annan dator** fungerar också: Toolkit märker att betraktaren inte sitter vid den här maskinen och visar inloggningswebbläsaren direkt inne i instrumentpanelen.
- **Huvudlös server** (Ubuntu Server, en Pi utan skrivbord): det finns ingen lokal webbläsare som kan fånga upp svaret, så `install.sh` installerar en liten webbläsare på maskinen (Chromium) och ”Logga in med Google” öppnas **direkt inne i instrumentpanelen** — du loggar in där och det slutförs av sig självt, inget att kopiera eller klistra in. Du ser `[2b] Headless server — Google sign-in opens an on-box browser…`. Om Chromium inte kan installeras faller den tillbaka på att klistra in den returnerade adressen — och **inloggning med e-post/lösenord undviker allt det här** på en server.

## Tjänsten

Installationsprogrammet skapar en systemd-tjänst som startar vid uppstart och startar om vid fel:

```bash
sudo systemctl status lymow
sudo systemctl restart lymow
sudo systemctl stop lymow
sudo journalctl -u lymow -f      # live logs
```

**Låt den vara igång.** Schemalagda klippningar, säkerhetsvakterna och historikinsamlingen körs alla från den här maskinen — webbläsarfliken behöver inte vara öppen, men tjänsten måste vara igång.

## Alternativ

| Variabel | Effekt |
|---|---|
| `LYMOW_PORT=8791` | Ändra porten den lyssnar på — brandväggsregeln, den utskrivna länken och tjänsten följer alla med |
| `LYMOW_NO_REMOTE=1` | Hoppa över nedladdningen av hjälparen för fjärråtkomst under installationen |

Till exempel: `sudo LYMOW_NO_REMOTE=1 bash install.sh`

## Uppdatera

Från **v1.44.0** talar Toolkit om när en ny version finns ute och kan installera den åt dig — **Inställningar → Uppdateringar**, eller ⚠️ i sidhuvudet. För att uppdatera manuellt i stället laddar du ner den nyare versionen, packar upp den över/bredvid den gamla mappen och kör `sudo bash install.sh` igen. Den återanvänder din inloggning och dina säkerhetskopior. Se **[Uppdatera](Updating-sv)**.

## Stoppa det

Använd knappen **Stäng av** i Toolkit, bredvid Logga ut. Den frågar först, eftersom inget håller koll på klipparen medan Toolkit är av.

På en huvudlös server, kom ihåg att du behöver terminal- eller SSH-åtkomst för att starta det igen:

```bash
sudo systemctl start lymow
```

En omstart av maskinen startar det också igen — att stänga av inaktiverar inte tjänsten.

## Avinstallera

```bash
sudo bash uninstall.sh              # add --purge to also delete login + map backups
```

Se **[Avinstallera](Uninstalling-sv)**.

## Problem?

- **Nåbar på `localhost` men avvisas från andra enheter** → brandvägg. Kontrollera `sudo ufw status verbose`; om 8787 inte är tillåten:
  ```bash
  sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload
  ```
  (8788, UDP + TCP, bär WiFi-kamerabilden till webbläsare på andra datorer i ditt nätverk.)
- **Inte nåbar alls** → kontrollera `sudo systemctl status lymow` och `sudo journalctl -u lymow -n 50`.

Mer i **[Felsökning](Troubleshooting-sv)**.
