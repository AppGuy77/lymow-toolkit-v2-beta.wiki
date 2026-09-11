🌐 [🇬🇧 English](Uninstalling) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](Uninstalling-de) · [🇫🇷 Français](Uninstalling-fr) · [🇪🇸 Español](Uninstalling-es) · [🇩🇰 Dansk](Uninstalling-da) · [🇫🇮 Suomi](Uninstalling-fi) · [🇸🇪 Svenska](Uninstalling-sv) · [🇨🇿 Čeština](Uninstalling-cs) · [🇸🇰 Slovenčina](Uninstalling-sk) · [🇭🇺 Magyar](Uninstalling-hu) · [🇪🇪 Eesti](Uninstalling-et) · [🇱🇻 Latviešu](Uninstalling-lv) · [🇱🇹 Lietuvių](Uninstalling-lt) · [🇮🇹 Italiano](Uninstalling-it) · [🇵🇹 Português](Uninstalling-pt)

# Verwijderen

Op elk platform is **het programma verwijderen** iets anders dan **je gegevens wissen** (login, kaartback-ups,
instellingen, geschiedenis). Het programma verwijderen laat je gegevens bewust met rust, zodat een
herinstallatie verdergaat waar je gebleven was. De gegevens wissen is een bewuste, aparte stap — en
die is **onomkeerbaar**.

> **De Toolkit verwijderen raakt je maaier niet.** Je kaarten, zones en de eigen instellingen van de maaier
> staan op de maaier en in je Lymow-account. Schema's die je *in de Toolkit* hebt gemaakt
> gaan niet meer af, omdat die vanaf je computer draaien — maar elk schema dat je in de officiële
> Lymow-app hebt gemaakt, blijft gewoon werken.

## Windows

1. Instellingen → **Apps** → **Lymow Toolkit** → **Verwijderen**.

Dat stopt en verwijdert de `LymowToolkit`-service, de programmabestanden, de snelkoppelingen en de
firewallregel.

2. Om ook je gegevens te wissen — **onomkeerbaar**:

```
C:\ProgramData\Lymow
```

Verwijder die map. Het verwijderprogramma laat hem bewust staan.

## macOS

Vanaf **v1.44.0** installeert macOS een achtergrondservice en een bureaublad-app, dus verwijderen vereist
`sudo` — en moet worden uitgevoerd vanuit de **echte installatiemap**, dat is `/usr/local/lymow-toolkit` als
het installatieprogramma zichzelf daarheen heeft verplaatst tijdens de installatie.

```bash
cd /usr/local/lymow-toolkit       # or wherever you installed it
sudo bash uninstall.sh            # stops + removes the service, Desktop app and app setup
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Verwijder daarna de installatiemap zelf.

Als je `uninstall.sh` overslaat, blijft de achtergrondservice staan: die is ingesteld om zichzelf te herstarten, dus
hij zou bij elke opstart blijven starten vanuit een map die je hebt verwijderd.

Op **oudere versies** (vóór v1.44.0) was er geen service — `bash uninstall.sh` zonder `sudo`
was genoeg, en daarna verwijderde je gewoon de map `lymow-mac`.

## Linux / Ubuntu / Raspberry Pi

```bash
sudo bash uninstall.sh            # stops + removes the service and the app
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Verwijder daarna de map `lymow-ubuntu` als je hem helemaal kwijt wilt.

## Docker

Stop en verwijder de container plus de images die hij heeft gebouwd:

```bash
docker compose down --rmi all
```

Je map **`./data`** blijft daarbij onaangeroerd. Om ook je opgeslagen login, kaarten en
instellingen te wissen — **onomkeerbaar**, en `docker compose down` doet dat bewust *niet* voor je:

```bash
pwd && ls data          # confirm this is the data you mean to destroy
rm -rf ./data           # PowerShell: Remove-Item -Recurse -Force .\data
```

Voor een helemaal schone lei wis je ook de gecachte build-lagen:

```bash
docker builder prune
```

## Home Assistant

Klik op de pagina van de Lymow Toolkit-app op **Uninstall**. Dat verwijdert de app en zijn gegevens samen.

Om ook de repository niet meer te volgen: **Settings → Apps → Install app → ⋮ → Repositories** →
verwijder `https://github.com/AppGuy77/lymow-toolkit-v2-beta`.

*(Home Assistant 2026.2 heeft **Add-ons** hernoemd naar **Apps**. Op een oudere versie heet dat menu
**Settings → Add-ons → Add-on Store → ⋮ → Repositories**.)*

## Eerst een back-up maken

Als er ook maar een kans is dat je terugkomt, zijn je **kaartback-ups** het bewaren waard. Gebruik in
**[Instellingen](Settings-Tab-nl)** → Kaarten de knop **Huidige kaart back-uppen** om voor elke kaart een cloudherstelpunt
op te slaan voordat je iets wist — ze blijven op je account staan en kunnen later worden hersteld,
zelfs op een nieuwe installatie. Zie **[Kaarten, zones en back-ups](Maps-Zones-and-Backups-nl)**.
