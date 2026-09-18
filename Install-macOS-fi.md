🌐 [🇬🇧 English](Install-macOS) · [🇳🇱 Nederlands](Install-macOS-nl) · [🇩🇪 Deutsch](Install-macOS-de) · [🇫🇷 Français](Install-macOS-fr) · [🇪🇸 Español](Install-macOS-es) · [🇩🇰 Dansk](Install-macOS-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](Install-macOS-sv) · [🇨🇿 Čeština](Install-macOS-cs) · [🇸🇰 Slovenčina](Install-macOS-sk) · [🇭🇺 Magyar](Install-macOS-hu) · [🇪🇪 Eesti](Install-macOS-et) · [🇱🇻 Latviešu](Install-macOS-lv) · [🇱🇹 Lietuvių](Install-macOS-lt) · [🇮🇹 Italiano](Install-macOS-it) · [🇵🇹 Português](Install-macOS-pt)

# Asennus macOS:ään

Toimii sekä **Apple Silicon** (M-sarja / A-sarja) että **Intel**-Maceissa.

## 1. Lataa ja pura

Lataa **[uusimmasta julkaisusta](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**
tiedosto **`lymow-mac-vX.Y.Z.tar.gz`** ja pura se (kaksoisnapsauta tai `tar xzf`). Saat
`lymow-mac`-kansion.

## 2. Asenna

Avaa **Pääte** (Terminal), siirry `cd`-komennolla kansioon ja aja:

```bash
sudo bash install.sh
```

### Miksi tämä tarvitsee `sudo`-oikeudet

Kenenkään ei pitäisi antaa ylläpito-oikeuksia ilman syytä, joten tässä on tarkka syy.

macOS:ssä on tietosuojaominaisuus nimeltä **Paikallisverkon käyttö** (Local Network access), joka estää sovelluksia ottamasta yhteyttä muihin
omassa verkossasi oleviin laitteisiin ilman hyväksyntääsi. Leikkurisi livekamera on juuri sellainen:
suora yhteys tältä Macilta leikkuriin WiFi-verkossasi.

macOS *kysyy* tätä hyväksyntää vain tietyntyyppisille yhteyksille, eikä kamera ole
yksi niistä. Tavallisena taustasovelluksena asennettuna järjestelmä hylkää Toolkitin yhteyden leikkuriin
jo ennen kuin se lähtee Macilta — ilmoituksena **”No route to host”** — eikä
Järjestelmäasetuksissa ole mitään, minkä voisi kytkeä päälle. Kamera epäonnistuu sitten loputtomasti verkossa, joka
toimii täydellisesti.

`sudo`-oikeuksilla asennetut taustapalvelut eivät ole tämän rajoituksen alaisia. Se on koko
syy.

`sudo`-oikeuksia käytetään **vain** taustapalvelun (kansioon `/Library/LaunchDaemons`) ja
työpöytäsovelluksen asentamiseen. Mitään ei lähetetä minnekään, muita ohjelmistoja ei asenneta järjestelmänlaajuisesti, ja
`sudo bash uninstall.sh` poistaa kaiken.

### Se saattaa siirtää itsensä, ja se on tarkoituksellista

Jos purit sen **Lataukset**-, **Työpöytä**- tai **Dokumentit**-kansioon, asennusohjelma kopioi itsensä kansioon
`/usr/local/lymow-toolkit` ja jatkaa sieltä. macOS estää taustapalveluja
lukemasta noita kansioita — jopa root-oikeuksin — joten niihin asennettu Toolkit ei voisi koskaan käynnistyä. Se kertoo
sinulle, kun se siirtyy. Sen jälkeen varsinainen asennus on siellä, ja purkamasi kopion voi
poistaa.

Asennusohjelma lataa myös pienen kamera-apuohjelman **go2rtc** (tarvitaan WiFi-livekameraan) sekä tuetun
**Python**-version, jos Macissasi ei ole sellaista. Mitään muuta ei asenneta järjestelmänlaajuisesti.

## 3. Avaa se

Toolkit on **jo käynnissä** — se käynnistyy käynnistyksen yhteydessä ja käynnistää itsensä uudelleen, jos se pysähtyy, aivan
kuten Windows- ja Linux-versiot.

Kaksoisnapsauta **Lymow Toolkit** -kuvaketta työpöydälläsi. Se avaa osoitteen **http://127.0.0.1:8787** ja käynnistää
ensin palvelun, jos se on pysäytetty. Jatka sitten kohtaan
**[Ensimmäinen käyttökerta ja kirjautuminen](First-Run-and-Sign-In-fi)**.

**iPhonesta/iPadista** samassa WiFi-verkossa käytä `http://<Macisi-IP>:8787`-linkkiä, jonka
`install.sh` tulosti, ja käytä sitten sovelluksen QR-koodia → **Lisää Koti-valikkoon**, niin saat sen sovelluspainikkeeksi.
(IP-osoite löytyy kohdasta  → Järjestelmäasetukset → Wi-Fi → Lisätiedot.) Jos macOS pyytää sallimaan
saapuvat yhteydet, valitse **Salli**.

## Pysäyttäminen

Käytä Toolkitin **Sammuta**-painiketta Kirjaudu ulos -painikkeen vieressä. Se kysyy ensin, koska kun
Toolkit on pois päältä, mikään ei valvo leikkuria — ei hälytyksiä, ei automaattista jatkamista, ei automaattista turvakeskeytystä.

Käynnistä se uudelleen työpöydän **Lymow Toolkit** -sovelluksesta. Myös Macin uudelleenkäynnistys käynnistää sen
uudelleen; sammuttaminen ei poista sitä käytöstä.

## Kirjautuminen Googlella tai Applella

Sähköposti- ja salasanakirjautuminen toimii sellaisenaan. **”Kirjaudu Googlella”** ja **”Kirjaudu sisään Applella”** tarvitsevat selaimen
ottamaan vastaan kirjautumisen vastauksen, ja `install.sh` hoitaa sen puolestasi:

- Se rakentaa pienen apusovelluksen — **”Lymow Sign-In.app”**, joka luodaan suoraan Macillesi asennuksen
  aikana — ja se ottaa vastauksen vastaan. Ensimmäisellä kerralla selaimesi pyytää lupaa avata
  **”Lymow Sign-In”**: salli se ja rastita **Salli aina**, jotta se ei kysy enää uudelleen.
  `install.sh` tulostaa `[2b] macOS — Google/Apple sign-in handler registered`.
- Ohjauspaneelin avaaminen **puhelimesta tai toisesta tietokoneesta** toimii myös: Toolkit
  huomaa, ettet ole itse Macilla, ja näyttää kirjautumisselaimen suoraan
  ohjauspaneelin sisällä.

Lisätietoja: **[Ensimmäinen käyttökerta ja kirjautuminen](First-Run-and-Sign-In-fi)**.

## Valinnainen: napsautettava sovelluskuvake

```bash
bash packaging/build_macos.sh      # produces dist/LymowToolkit.dmg
```

Avaa `.dmg` ja vedä sovellus Ohjelmat-kansioon.

## Pitäminen käynnissä

Versiosta **v1.44.0** alkaen macOS ajaa sen taustapalveluna, samoin kuin Windows ja Linux. Se käynnistyy
käynnistyksen yhteydessä, käynnistää itsensä uudelleen, jos se pysähtyy, eikä tarvitse avointa Pääte-ikkunaa. Tällä on väliä,
koska **aikataulutetut leikkuut ja turvavahdit toimivat vain, kun Toolkit on käynnissä**.

Ennen versiota v1.44.0 se toimi vain, kun Pääte-ikkuna pysyi auki, eikä koskaan palannut
uudelleenkäynnistyksen jälkeen, joten valvonta loppui ilman varoitusta. Jos käytät vanhempaa versiota, päivitys korjaa
sen.

Macin on kuitenkin pysyttävä hereillä, jotta valvonta jatkuu. Jos omasi menee lepotilaan, harkitse sen ajamista
aina päällä olevalla koneella: Raspberry Pi, NAS tai Home Assistant. Katso
**[Asennus Dockerilla](Install-Docker-fi)** ja
**[Asenna HA-sovellus (lisäosa)](Install-Home-Assistant-fi)**.

Huomaa, että Toolkitin ei enää tarvitse olla samassa verkossa leikkurin kanssa — kaikki paitsi
ilmainen WiFi-kamerareitti kulkee pilven kautta. Katso **[Kauko-ohjaus-välilehti](Remote-Tab-fi)**, mitä
se tarkoittaa kameran datankäytön kannalta.

## Vaatimukset

Vain macOS ja internetyhteys. Toolkit tarvitsee **Python 3.10:n tai uudemman** sekä kamera-apuohjelman **go2rtc**;
`install.sh` löytää ne, jos sinulla on ne, ja lataa ne, jos ei ole — mitään ei asenneta
järjestelmänlaajuisesti, eikä sinua koskaan pyydetä hakemaan mitään itse.

(Apple toimittaa Python 3.9:n, joka on liian vanha. Asennusohjelma huomaa tämän ja lataa tuetun version
omaan kansioonsa koskematta järjestelmääsi.)

Kodin ulkopuolinen linkki tarvitsee pienen apuohjelman, joka ladataan samalla tavalla — taustalla,
ja sen tekemiset kirjataan tiedostoon `vendor/cloudflared/install.log`. Jos lataus ei valmistu,
Toolkit asentaa sen itse seuraavalla käynnistyskerralla (v1.46.3 ja uudemmat), joten etäkäyttöä ei koskaan
tarvitse asentaa uudelleen. Katso **[Etäkäyttö ja puhelin](Remote-Access-and-Phone-fi)**.

Haluatko mieluummin kontin? Käytä sen sijaan **[Docker](Install-Docker-fi)**-latausta.

## Päivittäminen

Versiosta v1.44.0 alkaen Toolkit kertoo, kun uusi versio on julkaistu, ja voi asentaa sen puolestasi —
**Asetukset → Päivitykset** tai ⚠️ yläpalkissa. Jos haluat päivittää käsin, lataa uudempi
`lymow-mac`-julkaisu ja aja `sudo bash install.sh` uudelleen; se käyttää olemassa olevaa kirjautumistasi ja varmuuskopioitasi.
Katso **[Päivittäminen](Updating-fi)**.

## Asennuksen poisto

```bash
sudo bash uninstall.sh         # add --purge to also delete your login and map backups
```

Aja se varsinaisesta asennuskansiosta — `/usr/local/lymow-toolkit`, jos asennusohjelma siirsi itsensä
sinne. Se poistaa taustapalvelun ja työpöytäsovelluksen sekä tiedostot.

Katso **[Asennuksen poisto](Uninstalling-fi)**.
