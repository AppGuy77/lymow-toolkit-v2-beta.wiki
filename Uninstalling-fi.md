🌐 [🇬🇧 English](Uninstalling) · [🇳🇱 Nederlands](Uninstalling-nl) · [🇩🇪 Deutsch](Uninstalling-de) · [🇫🇷 Français](Uninstalling-fr) · [🇪🇸 Español](Uninstalling-es) · [🇩🇰 Dansk](Uninstalling-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](Uninstalling-sv) · [🇨🇿 Čeština](Uninstalling-cs) · [🇸🇰 Slovenčina](Uninstalling-sk) · [🇭🇺 Magyar](Uninstalling-hu) · [🇪🇪 Eesti](Uninstalling-et) · [🇱🇻 Latviešu](Uninstalling-lv) · [🇱🇹 Lietuvių](Uninstalling-lt) · [🇮🇹 Italiano](Uninstalling-it) · [🇵🇹 Português](Uninstalling-pt)

# Asennuksen poisto

Jokaisella alustalla **ohjelman poistaminen** ja **tietojesi poistaminen** (kirjautuminen, kartan
varmuuskopiot, asetukset, historia) ovat erillisiä asioita. Ohjelman poistaminen jättää tietosi tarkoituksella
rauhaan, joten uudelleenasennus jatkaa siitä, mihin jäit. Tietojen poistaminen on tietoinen, erillinen vaihe — ja
se on **peruuttamaton**.

> **Toolkitin asennuksen poisto ei koske leikkuriisi.** Karttasi, alueesi ja leikkurin omat
> asetukset ovat leikkurissa ja Lymow-tililläsi. *Toolkitissä* luomasi aikataulut
> lakkaavat käynnistymästä, koska ne toimivat tietokoneeltasi — mutta virallisessa
> Lymow-sovelluksessa tekemiisi aikatauluihin tämä ei vaikuta.

## Windows

1. Asetukset → **Sovellukset** → **Lymow Toolkit** → **Poista asennus**.

Se pysäyttää ja poistaa `LymowToolkit`-palvelun, ohjelmatiedostot, pikakuvakkeet ja
palomuurisäännön.

2. Jos haluat poistaa myös tietosi — **peruuttamaton**:

```
C:\ProgramData\Lymow
```

Poista tuo kansio. Asennuksen poisto-ohjelma säilyttää sen tarkoituksella.

## macOS

**Versiosta v1.44.0** alkaen macOS asentaa taustapalvelun ja Työpöytä-sovelluksen, joten asennuksen poisto vaatii
`sudo`-oikeudet — ja se on ajettava **oikeasta asennuskansiosta**, joka on `/usr/local/lymow-toolkit`, jos
asennusohjelma siirsi itsensä sinne asennuksen aikana.

```bash
cd /usr/local/lymow-toolkit       # or wherever you installed it
sudo bash uninstall.sh            # stops + removes the service, Desktop app and app setup
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Poista sitten itse asennuskansio.

Jos ohitat `uninstall.sh`-skriptin, taustapalvelu jää paikalleen: se on asetettu käynnistymään itsestään uudelleen, joten
se yrittäisi käynnistyä jokaisella käynnistyskerralla kansiosta, jonka poistit.

**Vanhemmissa versioissa** (ennen v1.44.0) palvelua ei ollut — `bash uninstall.sh` ilman `sudo`-oikeuksia
riitti, ja `lymow-mac`-kansio vain poistettiin.

## Linux / Ubuntu / Raspberry Pi

```bash
sudo bash uninstall.sh            # stops + removes the service and the app
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Poista sitten `lymow-ubuntu`-kansio, jos haluat sen kokonaan pois.

## Docker

Pysäytä ja poista kontti sekä sen rakentamat kuvat:

```bash
docker compose down --rmi all
```

Tämä ei koske **`./data`**-kansioosi. Jos haluat poistaa myös tallennetun kirjautumisen, kartat ja
asetukset — **peruuttamaton**, ja `docker compose down` ei tarkoituksella tee sitä puolestasi:

```bash
pwd && ls data          # confirm this is the data you mean to destroy
rm -rf ./data           # PowerShell: Remove-Item -Recurse -Force .\data
```

Jos haluat täysin puhtaan pöydän, tyhjennä myös välimuistiin tallennetut rakennuskerrokset:

```bash
docker builder prune
```

## Home Assistant

Napsauta Lymow Toolkit -sovelluksen sivulla **Poista asennus**. Se poistaa sovelluksen ja sen tiedot yhdessä.

Jos haluat lopettaa myös tietovaraston seuraamisen: **Asetukset → Sovellukset → Asenna sovellus → ⋮ → Tietovarastot** →
poista `https://github.com/AppGuy77/lymow-toolkit-v2-beta`.

*(Home Assistant 2026.2 nimesi **Lisäosat** uudelleen **Sovelluksiksi**. Vanhemmassa versiossa valikko on
**Asetukset → Lisäosat → Lisäosakauppa → ⋮ → Tietovarastot**.)*

## Varmuuskopioi ensin

Jos on pienikin mahdollisuus, että palaat takaisin, tallentamisen arvoisia ovat **kartan varmuuskopiosi**.
Kohdassa **[Asetukset](Settings-Tab-fi)** → Kartat käytä toimintoa **Varmuuskopioi nykyinen kartta** tallentaaksesi pilvipalautuspisteen
jokaisesta kartasta ennen kuin poistat mitään — ne pysyvät tililläsi ja voidaan palauttaa myöhemmin,
jopa uuteen asennukseen. Katso **[Kartat, alueet ja varmuuskopiot](Maps-Zones-and-Backups-fi)**.
