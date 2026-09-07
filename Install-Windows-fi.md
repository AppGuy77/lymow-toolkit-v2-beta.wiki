🌐 [🇬🇧 English](Install-Windows) · [🇳🇱 Nederlands](Install-Windows-nl) · [🇩🇪 Deutsch](Install-Windows-de) · [🇫🇷 Français](Install-Windows-fr) · [🇪🇸 Español](Install-Windows-es) · [🇩🇰 Dansk](Install-Windows-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](Install-Windows-sv) · [🇨🇿 Čeština](Install-Windows-cs) · [🇸🇰 Slovenčina](Install-Windows-sk) · [🇭🇺 Magyar](Install-Windows-hu) · [🇪🇪 Eesti](Install-Windows-et) · [🇱🇻 Latviešu](Install-Windows-lv) · [🇱🇹 Lietuvių](Install-Windows-lt) · [🇮🇹 Italiano](Install-Windows-it) · [🇵🇹 Português](Install-Windows-pt)

# Asennus Windowsiin

Windows 10 tai 11, 64-bittinen. Tämä on helpoin asennus — yksi tiedosto, ja se asettaa itsensä
aina päällä olevaksi taustapalveluksi.

## 1. Lataa

Hae **[uusimmasta julkaisusta](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**
tiedosto:

### ✅ `LymowToolkitSetup-vX.Y.Z.msi` — käytä tätä

`.msi` on suositeltu asennusohjelma. Windows Defender jättää sen rauhaan.

### `LymowToolkitSetup-vX.Y.Z.exe` — vaihtoehto

Sama ohjelma, eri asennusmuoto. Se on **allekirjoittamaton**, joten Windows Defender saattaa näyttää
virusvaroituksen (usein `Trojan:Script/Wacatac.H!ml`). **Se on väärä hälytys.** Kyseessä on
tunnettu koneoppimisen oikku, joka osuu tämäntyyppisiin allekirjoittamattomiin asennusohjelmiin koko
alalla — se ei liity erityisesti tähän ohjelmaan, eikä siinä ole mitään haitallista. Ainoa todellinen
ratkaisu on maksullinen koodin allekirjoitusvarmenne. `.msi` välttää varoituksen kokonaan, ja juuri
siksi se on oletus. Jos sinulla ei ole syytä suosia `.exe`-tiedostoa, käytä `.msi`-tiedostoa.

## 2. Asenna

Kaksoisnapsauta `.msi`-tiedostoa ja seuraa ohjeita. Se tarvitsee järjestelmänvalvojan oikeudet, koska se
asentaa Windows-palvelun.

Näin se oikeasti toimii:

| Asia | Missä |
|---|---|
| Ohjelmatiedostot | `C:\Program Files\Lymow Toolkit` |
| Tietosi (kirjautuminen, kartat, varmuuskopiot, asetukset) | `C:\ProgramData\Lymow` |
| Palvelun loki | `C:\ProgramData\Lymow\logs\service.log` |
| Windows-palvelu | **`LymowToolkit`** — käynnistyy automaattisesti käynnistyksen yhteydessä |
| Palomuuri | Saapuvan liikenteen säännöt porteille **TCP 8787** (ohjauspaneeli) ja **UDP + TCP 8788** (WiFi-kameran kuva verkkosi muiden tietokoneiden selaimille), jotta puhelimet ja muut tietokoneet WiFi-verkossasi tavoittavat sen |
| Pikakuvakkeet | Työpöytä + Käynnistä-valikko: **Lymow Toolkit** (avaa ohjauspaneelin), **Lymow Tray** |

Mukana tulevat oma Python, `go2rtc` (livekamera) ja `cloudflared` — mitään muuta ei tarvitse asentaa.

## 3. Avaa se

Kaksoisnapsauta **Lymow Toolkit** -pikakuvaketta tai avaa selaimessa osoite:

```
http://localhost:8787
```

Jatka sitten kohtaan **[Ensimmäinen käyttökerta ja kirjautuminen](First-Run-and-Sign-In-fi)**.

**Puhelimesta tai toisesta tietokoneesta** samassa WiFi-verkossa käytä sen sijaan tietokoneen lähiverkko-osoitetta —
aja `ipconfig` PowerShellissä ja käytä **IPv4 Address** -arvoa, esim. `http://192.168.1.50:8787`.
Katso **[Etäkäyttö ja puhelin](Remote-Access-and-Phone-fi)**.

## Ilmaisinalueen kuvake

**Lymow Tray** on pieni ilmaisinalueen hallintatyökalu — se käynnistyy Windowsin mukana ja sillä voit käynnistää,
pysäyttää ja käynnistää uudelleen palvelun sekä avata ohjauspaneelin koskematta Palvelut-konsoliin.
Se on vain ohjauspaneeli: **Toolkit pysyy käynnissä riippumatta siitä, onko Tray auki**,
koska varsinaisen työn tekee `LymowToolkit`-palvelu.

## Pidä se käynnissä

Aikataulutetut leikkuut, turvavahdit ja historian tallennus toimivat kaikki tältä tietokoneelta. Palvelu
hoitaa sen automaattisesti — se käynnistyy käynnistyksen yhteydessä ja pysyy käynnissä **ilman avointa ikkunaa
ja ilman avointa selaimen välilehteä**. Älä vain sammuta tietokonetta silloin, kun olet aikatauluttanut
leikkuun, äläkä laita sitä lepotilaan. (Lepotilassa oleva kone ei käynnistä aikataulua.)

## Palvelun hallinta käsin

Jos joskus tarvitset, **järjestelmänvalvojana** avatussa PowerShellissä:

```powershell
Get-Service LymowToolkit          # is it running?
Restart-Service LymowToolkit
Stop-Service LymowToolkit
Start-Service LymowToolkit
```

Lokit ovat tiedostossa `C:\ProgramData\Lymow\logs\service.log`.

## Päivittäminen

Lataa uudempi `.msi` ja aja se — asenna suoraan vanhan päälle, mikä tahansa versio minkä tahansa
muun päälle. Kirjautumisesi, karttasi ja asetuksesi kansiossa `C:\ProgramData\Lymow` säilyvät. Katso
**[Päivittäminen](Updating-fi)**.

> **Tuletko vanhasta `.exe`-versiosta?** Poista ensin vanha `.exe`-asennus kohdasta
> Lisää tai poista sovellus ja asenna sitten `.msi`.

## Asennuksen poisto

Asetukset → Sovellukset → **Lymow Toolkit** → Poista asennus. Katso **[Asennuksen poisto](Uninstalling-fi)** —
mukaan lukien miten poistat tallennetut tietosi, jotka asennuksen poisto-ohjelma jättää tarkoituksella paikalleen.

## Ongelmia?

- **Sivu ei lataudu / ”can't reach this site”** → palvelu ei ehkä ole käynnissä. Tarkista
  `Get-Service LymowToolkit` ja katso **[Vianmääritys](Troubleshooting-fi)**.
- **Toimii tällä tietokoneella mutta ei puhelimesta** → palomuuri tai väärä IP-osoite.
  **[Vianmääritys](Troubleshooting-fi)** käy läpi molemmat.
- **Defender merkitsi `.exe`-tiedoston** → katso huomautus vaiheessa 1; käytä `.msi`-tiedostoa.
