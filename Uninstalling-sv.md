🌐 [🇬🇧 English](Uninstalling) · [🇳🇱 Nederlands](Uninstalling-nl) · [🇩🇪 Deutsch](Uninstalling-de) · [🇫🇷 Français](Uninstalling-fr) · [🇪🇸 Español](Uninstalling-es) · [🇩🇰 Dansk](Uninstalling-da) · [🇫🇮 Suomi](Uninstalling-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Uninstalling-cs) · [🇸🇰 Slovenčina](Uninstalling-sk) · [🇭🇺 Magyar](Uninstalling-hu) · [🇪🇪 Eesti](Uninstalling-et) · [🇱🇻 Latviešu](Uninstalling-lv) · [🇱🇹 Lietuvių](Uninstalling-lt) · [🇮🇹 Italiano](Uninstalling-it) · [🇵🇹 Português](Uninstalling-pt)

# Avinstallera

På alla plattformar är **att ta bort programmet** skilt från **att radera dina data** (inloggning, kartsäkerhetskopior, inställningar, historik). Att ta bort programmet lämnar avsiktligt dina data i fred, så att en ominstallation fortsätter där du slutade. Att radera data är ett medvetet, separat steg — och det går **inte att ångra**.

> **Att avinstallera Toolkit påverkar inte din klippare.** Dina kartor, zoner och klipparens egna
> inställningar finns på klipparen och i ditt Lymow-konto. Scheman som du skapat *i Toolkit*
> slutar köras, eftersom de körs från din dator — men scheman du gjort i den officiella
> Lymow-appen påverkas inte.

## Windows

1. Inställningar → **Appar** → **Lymow Toolkit** → **Avinstallera**.

Det stoppar och tar bort tjänsten `LymowToolkit`, programfilerna, genvägarna och brandväggsregeln.

2. För att även radera dina data — **går inte att ångra**:

```
C:\ProgramData\Lymow
```

Radera den mappen. Avinstallationsprogrammet lämnar den avsiktligt kvar.

## macOS

Från **v1.44.0** installerar macOS en bakgrundstjänst och en skrivbordsapp, så avinstallationen kräver `sudo` — och måste köras från den **riktiga installationsmappen**, som är `/usr/local/lymow-toolkit` om installationsprogrammet flyttade sig dit under installationen.

```bash
cd /usr/local/lymow-toolkit       # or wherever you installed it
sudo bash uninstall.sh            # stops + removes the service, Desktop app and app setup
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Radera sedan själva installationsmappen.

Om du hoppar över `uninstall.sh` blir bakgrundstjänsten kvar: den är inställd på att starta om sig själv, så den skulle fortsätta starta vid varje uppstart från en mapp du raderat.

På **äldre versioner** (före v1.44.0) fanns ingen tjänst — `bash uninstall.sh` utan `sudo` räckte, och du raderade bara mappen `lymow-mac`.

## Linux / Ubuntu / Raspberry Pi

```bash
sudo bash uninstall.sh            # stops + removes the service and the app
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Ta sedan bort mappen `lymow-ubuntu` om du vill att allt ska försvinna.

## Docker

Stoppa och ta bort containern samt de avbildningar den byggde:

```bash
docker compose down --rmi all
```

Din mapp **`./data`** påverkas inte av det. För att även radera din sparade inloggning, kartor och inställningar — **går inte att ångra**, och `docker compose down` gör avsiktligt *inte* det åt dig:

```bash
pwd && ls data          # confirm this is the data you mean to destroy
rm -rf ./data           # PowerShell: Remove-Item -Recurse -Force .\data
```

För en helt ren start, rensa även cachade bygglager:

```bash
docker builder prune
```

## Home Assistant

På Lymow Toolkits appsida klickar du på **Avinstallera**. Det tar bort appen och dess data tillsammans.

För att även sluta följa arkivet: **Inställningar → Appar → Installera app → ⋮ → Arkiv** → ta bort `https://github.com/AppGuy77/lymow-toolkit-v2-beta`.

*(Home Assistant 2026.2 döpte om **Tillägg** till **Appar**. På en äldre version heter menyn **Inställningar → Tillägg → Tilläggsbutik → ⋮ → Arkiv**.)*

## Säkerhetskopiera först

Om det finns minsta chans att du kommer tillbaka är det dina **kartsäkerhetskopior** som är värda att spara. I
**[Inställningar](Settings-Tab-sv)** → Kartor använder du **Säkerhetskopiera aktuell karta** för att spara en återställningspunkt i molnet
för varje karta innan du raderar något — de stannar på ditt konto och kan återställas senare,
till och med på en ny installation. Se **[Kartor, zoner och säkerhetskopior](Maps-Zones-and-Backups-sv)**.
