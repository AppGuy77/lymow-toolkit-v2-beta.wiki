🌐 [🇬🇧 English](Uninstalling) · [🇳🇱 Nederlands](Uninstalling-nl) · [🇩🇪 Deutsch](Uninstalling-de) · [🇫🇷 Français](Uninstalling-fr) · [🇪🇸 Español](Uninstalling-es) · [🇩🇰 Dansk](Uninstalling-da) · [🇫🇮 Suomi](Uninstalling-fi) · [🇸🇪 Svenska](Uninstalling-sv) · [🇨🇿 Čeština](Uninstalling-cs) · [🇸🇰 Slovenčina](Uninstalling-sk) · [🇭🇺 Magyar](Uninstalling-hu) · **🇪🇪 Eesti** · [🇱🇻 Latviešu](Uninstalling-lv) · [🇱🇹 Lietuvių](Uninstalling-lt) · [🇮🇹 Italiano](Uninstalling-it) · [🇵🇹 Português](Uninstalling-pt)

# Eemaldamine

Igal platvormil on **programmi eemaldamine** ja **sinu andmete kustutamine** (sisselogimine,
kaartide varukoopiad, seaded, ajalugu) eraldi. Programmi eemaldamine jätab sinu andmed meelega
puutumata, nii et uuesti paigaldades jätkad sealt, kus pooleli jäid. Andmete kustutamine on
teadlik, eraldi samm — ja see on **pöördumatu**.

> **Toolkiti eemaldamine ei puuduta sinu niidukit.** Sinu kaardid, tsoonid ja niiduki enda
> seaded asuvad niidukis ja sinu Lymow kontos. Ajakavad, mille lõid *Toolkitis*,
> lakkavad käivitumast, sest need töötavad sinu arvutist — kuid ükski ajakava, mille tegid ametlikus
> Lymow rakenduses, jääb puutumata.

## Windows

1. Settings → **Apps** → **Lymow Toolkit** → **Uninstall**.

See peatab ja eemaldab `LymowToolkit` teenuse, programmifailid, otseteed ja tulemüüri reegli.

2. Andmete kustutamiseks samuti — **pöördumatu**:

```
C:\ProgramData\Lymow
```

Kustuta see kaust. Eemaldaja jätab selle meelega alles.

## macOS

Alates versioonist **v1.44.0** paigaldab macOS taustateenuse ja töölauarakenduse, seega eemaldamiseks
on vaja `sudo`-t — ja seda tuleb käivitada **päris paigalduskaustast**, milleks on
`/usr/local/lymow-toolkit`, kui paigaldaja end paigaldamise ajal sinna teisaldas.

```bash
cd /usr/local/lymow-toolkit       # or wherever you installed it
sudo bash uninstall.sh            # stops + removes the service, Desktop app and app setup
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Seejärel kustuta paigalduskaust ise.

`uninstall.sh` vahelejätmine jätab taustateenuse alles: see on seatud end taaskäivitama, nii et see
jätkaks igal käivitumisel käivitumist kaustast, mille kustutasid.

**Vanemates versioonides** (enne v1.44.0) teenust polnud — `bash uninstall.sh` ilma `sudo`-ta
oli piisav ja kustutasid lihtsalt `lymow-mac` kausta.

## Linux / Ubuntu / Raspberry Pi

```bash
sudo bash uninstall.sh            # stops + removes the service and the app
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Seejärel eemalda `lymow-ubuntu` kaust, kui soovid selle täielikult kaotada.

## Docker

Peata ja eemalda konteiner ning selle ehitatud tõmmised:

```bash
docker compose down --rmi all
```

Sinu **`./data`** kaust jääb sellest puutumata. Salvestatud sisselogimise, kaartide ja seadete
kustutamiseks samuti — **pöördumatu**, ja `docker compose down` seda meelega *ei* tee sinu eest:

```bash
pwd && ls data          # confirm this is the data you mean to destroy
rm -rf ./data           # PowerShell: Remove-Item -Recurse -Force .\data
```

Täiesti puhta lehe jaoks tühjenda ka vahemällu salvestatud ehituskihid:

```bash
docker builder prune
```

## Home Assistant

Lymow Toolkiti rakenduse lehel klõpsa **Uninstall**. See eemaldab rakenduse ja selle andmed korraga.

Repositooriumi jälgimise lõpetamiseks samuti: **Settings → Apps → Install app → ⋮ → Repositories** →
eemalda `https://github.com/AppGuy77/lymow-toolkit-v2-beta`.

*(Home Assistant 2026.2 nimetas **Add-ons** ümber **Apps**-iks. Vanemas versioonis on see menüü
**Settings → Add-ons → Add-on Store → ⋮ → Repositories**.)*

## Enne varunda

Kui on vähimgi võimalus, et tuled tagasi, tasub alles hoida sinu **kaartide varukoopiad**. Jaotises
**[Seaded](Settings-Tab-et)** → Kaardid kasuta **Varunda praegune kaart**, et salvestada iga kaardi kohta pilve taastepunkt
enne, kui midagi kustutad — need jäävad sinu kontole ja neid saab hiljem taastada,
isegi uude paigaldusse. Vaata **[Kaardid, tsoonid ja varukoopiad](Maps-Zones-and-Backups-et)**.
