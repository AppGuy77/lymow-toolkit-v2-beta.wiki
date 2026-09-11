🌐 [🇬🇧 English](Uninstalling) · [🇳🇱 Nederlands](Uninstalling-nl) · [🇩🇪 Deutsch](Uninstalling-de) · [🇫🇷 Français](Uninstalling-fr) · [🇪🇸 Español](Uninstalling-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Uninstalling-fi) · [🇸🇪 Svenska](Uninstalling-sv) · [🇨🇿 Čeština](Uninstalling-cs) · [🇸🇰 Slovenčina](Uninstalling-sk) · [🇭🇺 Magyar](Uninstalling-hu) · [🇪🇪 Eesti](Uninstalling-et) · [🇱🇻 Latviešu](Uninstalling-lv) · [🇱🇹 Lietuvių](Uninstalling-lt) · [🇮🇹 Italiano](Uninstalling-it) · [🇵🇹 Português](Uninstalling-pt)

# Afinstallation

Alle platforme adskiller **fjernelse af programmet** fra **sletning af dine data** (login, sikkerhedskopier
af kortet, indstillinger, historik). Fjernelse af programmet lader med vilje dine data være, så en
geninstallation fortsætter, hvor du slap. Sletning af dataene er et bevidst, separat trin — og
det er **uigenkaldeligt**.

> **Afinstallation af Toolkittet rører ikke din plæneklipper.** Dine kort, zoner og plæneklipperens egne
> indstillinger ligger på plæneklipperen og i din Lymow-konto. Tidsplaner, du har oprettet *i Toolkittet*,
> holder op med at køre, fordi de kører fra din computer — men enhver tidsplan, du har lavet i den officielle
> Lymow-app, påvirkes ikke.

## Windows

1. Indstillinger → **Apps** → **Lymow Toolkit** → **Afinstaller**.

Det stopper og fjerner tjenesten `LymowToolkit`, programfilerne, genvejene og
firewallreglen.

2. For også at slette dine data — **uigenkaldeligt**:

```
C:\ProgramData\Lymow
```

Slet den mappe. Afinstallationsprogrammet bevarer den med vilje.

## macOS

Fra **v1.44.0** installerer macOS en baggrundstjeneste og en Desktop-app, så afinstallation kræver
`sudo` — og skal køres fra den **rigtige installationsmappe**, som er `/usr/local/lymow-toolkit`, hvis
installationsprogrammet flyttede sig selv dertil under installationen.

```bash
cd /usr/local/lymow-toolkit       # or wherever you installed it
sudo bash uninstall.sh            # stops + removes the service, Desktop app and app setup
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Slet derefter selve installationsmappen.

Springer du `uninstall.sh` over, bliver baggrundstjenesten liggende: den er sat til at genstarte sig selv, så
den ville blive ved med at starte ved hver opstart fra en mappe, du har slettet.

På **ældre versioner** (før v1.44.0) var der ingen tjeneste — `bash uninstall.sh` uden `sudo`
var nok, og du slettede bare mappen `lymow-mac`.

## Linux / Ubuntu / Raspberry Pi

```bash
sudo bash uninstall.sh            # stops + removes the service and the app
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Fjern derefter mappen `lymow-ubuntu`, hvis du vil have den helt væk.

## Docker

Stop og fjern containeren samt de images, den har bygget:

```bash
docker compose down --rmi all
```

Din **`./data`**-mappe røres ikke af det. For også at slette dit gemte login, dine kort og
indstillinger — **uigenkaldeligt**, og `docker compose down` gør det med vilje *ikke* for dig:

```bash
pwd && ls data          # confirm this is the data you mean to destroy
rm -rf ./data           # PowerShell: Remove-Item -Recurse -Force .\data
```

For en helt ren start kan du også rydde cachede build-lag:

```bash
docker builder prune
```

## Home Assistant

Klik på **Afinstaller** på Lymow Toolkit-appens side. Det fjerner appen og dens data på én gang.

For også at holde op med at følge repositoriet: **Indstillinger → Apps → Installer app → ⋮ → Repositories** →
fjern `https://github.com/AppGuy77/lymow-toolkit-v2-beta`.

*(Home Assistant 2026.2 omdøbte **Add-ons** til **Apps**. På en ældre version hedder menuen
**Indstillinger → Add-ons → Add-on Store → ⋮ → Repositories**.)*

## Tag en sikkerhedskopi først

Er der nogen som helst chance for, at du kommer tilbage, er det dine **sikkerhedskopier af kortet**, der er værd at gemme. I
**[Indstillinger](Settings-Tab-da)** → Kort skal du bruge **Sikkerhedskopiér det aktuelle kort** til at gemme et gendannelsespunkt i skyen
for hvert kort, før du sletter noget — de bliver på din konto og kan gendannes senere,
endda på en ny installation. Se **[Kort, zoner og sikkerhedskopier](Maps-Zones-and-Backups-da)**.
