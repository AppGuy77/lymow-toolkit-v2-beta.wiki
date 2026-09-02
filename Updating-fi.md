🌐 [🇬🇧 English](Updating) · [🇳🇱 Nederlands](Updating-nl) · [🇩🇪 Deutsch](Updating-de) · [🇫🇷 Français](Updating-fr) · [🇪🇸 Español](Updating-es) · [🇩🇰 Dansk](Updating-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](Updating-sv) · [🇨🇿 Čeština](Updating-cs) · [🇸🇰 Slovenčina](Updating-sk) · [🇭🇺 Magyar](Updating-hu) · [🇪🇪 Eesti](Updating-et) · [🇱🇻 Latviešu](Updating-lv) · [🇱🇹 Lietuvių](Updating-lt) · [🇮🇹 Italiano](Updating-it) · [🇵🇹 Português](Updating-pt)

# Päivittäminen

Versiosta **v1.44.0** alkaen Toolkit kertoo, kun uusi versio on julkaistu, ja Windowsissa, macOS:ssä ja
Linuxissa se voi asentaa sen puolestasi. Docker ja Home Assistant näyttävät ilmoituksen, ja ne päivitetään
kuten aina ennenkin.

**Tietosi säilyvät aina.** Kirjautuminen, kartan varmuuskopiot, asetukset, historia, kartat ja
leikatun alueen merkinnät säilyvät jokaisen päivityksen yli jokaisella alustalla. Sinun ei koskaan tarvitse kirjautua uudelleen tai
rakentaa aikataulujasi uudelleen.

Katso **[Julkaisuhistoria](Release-History)**, mikä muuttui kussakin versiossa.

## Betakanava

Betaversio päivittyy vain tämän arkiston uudempiin betoihin; vakaa Toolkit ei koskaan tarjoa betaa. Poistuaksesi betasta asenna vakaa Toolkit osoitteesta https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — tietosi säilyvät. Home Assistant: beta on erillinen lisäosa (katso [Beta](Beta-fi)).

## Päivitysilmoitus

Vilkkuva **⚠️** ilmestyy yläpalkkiin **📖**-kuvakkeen viereen, kun uusi versio on saatavilla.
Napsauta sitä nähdäksesi, mikä muuttui, ja sitten **Päivitä nyt** (Windows, macOS, Linux).

Näet sen pysähtyvän, asentavan ja palaavan — sivu latautuu itse uudelleen, kun se on valmis. Se kestää
noin minuutin.

**Se ei koskaan päivitä leikkurin työskennellessä.** Jos leikkuri leikkaa, on keskeytettynä, telakoituu tai
palaa latausasemalle, päivitys odottaa, kunnes se on latausasemalla tai valmiustilassa. Automaattinen päivitys, joka olisi ajettu
leikkuun aikana, lykätään, ei ohiteta.

## Asetukset → Päivitykset

| Asetus | Mitä se tekee |
|---|---|
| **Tarkista päivitykset** | Tarkista heti sen sijaan, että odotettaisiin seuraavaa aikataulutettua tarkistusta |
| **Kuinka usein** | Tunneittain, päivittäin, viikoittain, kuukausittain — tai ei koskaan |
| **Asenna päivitykset automaattisesti** | Oletuksena pois. Asentaa valitsemaasi aikaan |
| **Asenna klo** | Automaattisten asennusten kellonaika — valitse sellainen, jolloin leikkuri on yleensä latausasemalla |
| **Palautettava versio** | Palaa aiempaan versioon |

**”Asenna klo” käyttää [Toolkitin aikavyöhykettä](Settings-Tab-fi), ei sitä ajavan koneen
kelloa.** Ennen versiota v1.45.0 se käytti isäntäkoneen kelloa, joten ”3:00” UTC-aikaan asetetulla NAS:lla tai palvelimella tarkoitti
aivan muuta. Aseta ensin aikavyöhyke.

Vain oikeita julkaisuja tarjotaan koskaan. Testiversioita (`-inc`-versiot) ei koskaan mainosteta.

## Aiemman version palautus

**Asetukset → Päivitykset → Palautettava versio** asentaa aiemman version.

**Vain versioon v1.44.0 ja uudempiin voi palata.** Aiemmissa julkaisuissa ei ole päivitystoimintoa, joten
niihin palaaminen jättäisi sinut ilman mahdollisuutta päivittää uudelleen muuten kuin lataamalla käsin.
Valitsin ei tarjoa niitä.

Luettelo on tyhjä, kunnes sinulla on versio, johon palata — se on normaalia tuoreessa asennuksessa, ja
sivu sanoo sen sen sijaan, että piilottaisi vaihtoehdon.

Taaksepäin meneminen on riskialttiimpaa kuin eteenpäin: uudempi versio osaa lukea vanhempia asetuksia, mutta
vanhempi versio ei ole koskaan nähnyt mitään uudempaa. Palaa taaksepäin vain, jos uusi versio on oikeasti aiheuttanut
sinulle ongelman.

## Windows

Käytä **Päivitä nyt** -painiketta tai lataa uudempi **`.msi`** ja aja se. Se asentuu suoraan vanhan
päälle — mikä tahansa versio minkä tahansa muun päälle — ja siivoaa jälkensä. Palvelu käynnistyy uudelleen itsestään,
ja ilmaisinalueen kuvakkeesi palaa.

Tuletko vanhasta **`.exe`**-asennuksesta? Poista se ensin kohdasta Asetukset → Sovellukset ja asenna sitten
`.msi`.

**Levytila.** Versioon v1.46.1 asti jokainen koskaan päivittänyt kone säilytti viimeksi käyttämänsä asennusohjelman —
noin **143 MB** asennuslokin kanssa — eikä mikään koskaan poistanut sitä. Versiosta v1.46.2 alkaen molemmat
poistetaan, kun päivitys on valmis, ja kaikki koneellesi jo jäänyt siivotaan
seuraavalla käynnistyksellä. Epäonnistunut päivitys säilyttää asennusohjelmansa ja lokinsa viikon, jotta epäonnistuminen voidaan yhä
selvittää. Myös **Lisää tai poista sovellus** -kohdassa näytetty koko on nyt oikein; aiemmin se ilmoitettiin
selvästi todellista asennusta suurempana.

## macOS

Käytä **Päivitä nyt** -painiketta. Jos haluat päivittää käsin, lataa uudempi `lymow-mac`-julkaisu ja aja:

```bash
sudo bash install.sh
```

`sudo` vaaditaan versiosta v1.44.0 alkaen — katso syy kohdasta **[Asennus macOS:ään](Install-macOS-fi)**.

## Linux / Ubuntu / Raspberry Pi

Käytä **Päivitä nyt** -painiketta tai lataa uudempi `lymow-ubuntu`-julkaisu, pura se ja aja uudelleen:

```bash
sudo bash install.sh
```

Se on idempotentti — se käyttää olemassa olevaa kirjautumistasi ja varmuuskopioitasi, päivittää sovelluksen ja käynnistää palvelun uudelleen.

## Docker

Toolkit näyttää ilmoituksen, mutta kontti ei voi korvata itseään — se vaatisi pääsyn
Docker-sockettiin, joka on root-tasoinen isäntäkoneella. Päivitä se tavalliseen tapaan:

```bash
docker compose pull
docker compose up -d
```

### Päivitys versiota v1.44.0 vanhemmasta versiosta — tee tämä kerran

Vanhemmat asennukset **rakentavat levykuvan omalla koneellasi** sen sijaan, että hakisivat valmiiksi rakennetun, joten
`docker compose pull` ei tee niille mitään ja jokainen päivitys rakentaa kaiken alusta.

Korvaa `docker-compose.yml`-tiedostosi uuden `lymow-docker`-latauksen tiedostolla tai muuta
build-rivi itse:

```yaml
services:
  lymow:
    image: ghcr.io/appguy77/lymow-toolkit-v2-beta:latest    # was:  build: .
```

Sitten `docker compose pull && docker compose up -d`. Siitä lähtien päivitykset ovat pelkkä lataus.
`./data`-kansioosi — kirjautuminen, asetukset, kartan varmuuskopiot — ei kosketa.

**Automaattista päivitystä varten** aja [Watchtower](https://containrrr.dev/watchtower/) sen rinnalla:

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

`./data`-kansioosi mikään näistä ei koske.

## Home Assistant

Home Assistant näyttää lisäosan sivulla **Päivitä**-painikkeen, kun uusi versio on julkaistu. Napsauta
sitä — siinä koko prosessi.

**Automaattista päivitystä varten** kytke samalla lisäosan sivulla päälle **Automaattinen päivitys**. Sen vieressä oleva **Watchdog**
käynnistää lisäosan uudelleen, jos se joskus pysähtyy — kannattaa pitää päällä, kun leikkuria valvotaan.

Lisäosien päivitykset kuuluvat Supervisorille, joka osaa jo tehdä ne turvallisesti, joten Toolkit
ei yritä tehdä sitä itse.

## Mistä tiedän, mikä versio minulla on?

Se näkyy ohjauspaneelin yläpalkissa. Jos siinä joskus lukee **0.0.0**, asennuksessa meni jotakin
pieleen — kerro siitä [virheilmoituksessa](Reporting-Bugs-and-Security-fi).

## Kannattaako päivittää?

Yleensä kyllä — useimmat julkaisut ovat korjauksia asioihin, joihin ihmiset ovat käytännössä törmänneet, ja
[muutosloki](Release-History) on kirjoitettu selkokielellä, jotta näet, koskeeko korjaus
sinua. Vain uusin versio on tuettu virheilmoituksia ja tietoturvakorjauksia varten.
