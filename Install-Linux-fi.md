🌐 [🇬🇧 English](Install-Linux) · [🇳🇱 Nederlands](Install-Linux-nl) · [🇩🇪 Deutsch](Install-Linux-de) · [🇫🇷 Français](Install-Linux-fr) · [🇪🇸 Español](Install-Linux-es) · [🇩🇰 Dansk](Install-Linux-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](Install-Linux-sv) · [🇨🇿 Čeština](Install-Linux-cs) · [🇸🇰 Slovenčina](Install-Linux-sk) · [🇭🇺 Magyar](Install-Linux-hu) · [🇪🇪 Eesti](Install-Linux-et) · [🇱🇻 Latviešu](Install-Linux-lv) · [🇱🇹 Lietuvių](Install-Linux-lt) · [🇮🇹 Italiano](Install-Linux-it) · [🇵🇹 Português](Install-Linux-pt)

# Asennus Linuxiin / Ubuntuun / Raspberry Pi:hin

Asentuu **24/7-taustapalveluksi** Ubuntuun, Debianiin, Raspberry Pi OS:ään ja vastaaviin.
Toimii Intel/AMD- ja ARM-koneilla. Tämä on paras kokoonpano aikataulutukseen, koska
kone on yleensä aina päällä.

Haluatko mieluummin kontin? Käytä sen sijaan **[Dockeria](Install-Docker-fi)** — sama sovellus.

## 1. Lataa ja pura

**[Uusimmasta julkaisusta](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**:

```bash
tar xzf lymow-ubuntu-vX.Y.Z.tar.gz
cd lymow-ubuntu
```

## 2. Asenna

```bash
sudo bash install.sh
```

Siinä koko asennus. Se pystyttää paikallisen Python-ympäristön, asentaa pienen kamera-apuohjelman **go2rtc** (tarvitaan
WiFi-livekameraan), asentaa taustapalvelun, avaa palomuurin, hakee halutessasi
etäkäytön apuohjelman ja tulostaa sitten **paikallisen linkkisi ja QR-koodin**.

Jokainen vaihe kertoo, mitä oikeasti tapahtui — jos jotakin ei voitu asentaa, se sanoo sen ja
näyttää todellisen virheen yleisen viestin sijaan. Tulostettu linkki tarkistetaan ennen kuin se
näytetään.

Etäkäytön apuohjelma ladataan taustalla, jotta se ei voi koskaan viivyttää asennusta, ja sen
tekemiset kirjataan tiedostoon `vendor/cloudflared/install.log`. Jos lataus ei valmistu, Toolkit
asentaa apuohjelman itse seuraavalla käynnistyskerralla (v1.46.3 ja uudemmat) — uudelleenasennusta ei tarvita.

Sen voi turvallisesti ajaa uudelleen — se on idempotentti, ja uudelleen ajaminen on juuri se tapa, jolla päivität.

## 3. Avaa se

- Tällä koneella: **http://127.0.0.1:8787**
- Puhelimesta tai toisesta laitteesta samassa WiFi-verkossa: `http://<tämän-koneen-ip>:8787`-linkki, jonka
  `install.sh` tulosti.

Käytä puhelimessa **Lisää aloitusnäyttöön** -toimintoa, niin saat sen sovelluspainikkeeksi. Jatka sitten kohtaan
**[Ensimmäinen käyttökerta ja kirjautuminen](First-Run-and-Sign-In-fi)**.

## Kirjautuminen Googlella — työpöytä *ja* näytötön palvelin

Sähköposti/salasana-kirjautuminen toimii samalla tavalla kaikkialla ilman lisävaiheita. **”Kirjaudu
Googlella”** tarvitsee oikean selaimen ottamaan vastaan Googlen vastauksen, ja `install.sh` hoitaa kumman tahansa
tapauksen puolestasi:

- **Ubuntu-työpöytä** (tällä koneella on graafinen työpöytä): se rekisteröi kirjautumiskäsittelijän,
  joten Google-kirjautuminen valmistuu itsestään — napsauta, valitse tilisi, valmis. Näet rivin
  `[2b] Desktop detected — Google sign-in handler registered`.
  Ohjauspaneelin avaaminen **puhelimesta tai toisesta tietokoneesta** toimii myös: Toolkit huomaa, ettei
  katsoja ole tällä koneella, ja näyttää kirjautumisselaimen suoraan ohjauspaneelin sisällä.
- **Näytötön palvelin** (Ubuntu Server, Pi ilman työpöytää): paikallista selainta ei ole
  ottamaan vastausta vastaan, joten `install.sh` asentaa pienen koneen oman selaimen (Chromium), ja ”Kirjaudu
  Googlella” avautuu **suoraan ohjauspaneelin sisällä** — kirjaudut siellä ja se valmistuu
  itsestään, mitään ei tarvitse kopioida tai liittää. Näet rivin
  `[2b] Headless server — Google sign-in opens an on-box browser…`.
  Jos Chromiumia ei voida asentaa, se turvautuu palautetun osoitteen liittämiseen — ja
  **sähköposti/salasana-kirjautuminen välttää tämän kaiken** palvelimella.

## Palvelu

Asennusohjelma luo systemd-palvelun, joka käynnistyy käynnistyksen yhteydessä ja käynnistyy uudelleen virheen sattuessa:

```bash
sudo systemctl status lymow
sudo systemctl restart lymow
sudo systemctl stop lymow
sudo journalctl -u lymow -f      # live logs
```

**Jätä se käyntiin.** Aikataulutetut leikkuut, turvavahdit ja historian tallennus lähtevät kaikki
tältä koneelta — selaimen välilehden ei tarvitse olla auki, mutta palvelun on oltava käynnissä.

## Valinnat

| Muuttuja | Vaikutus |
|---|---|
| `LYMOW_PORT=8791` | Vaihda porttia, jota se kuuntelee — palomuurisääntö, tulostettu linkki ja palvelu seuraavat kaikki perässä |
| `LYMOW_NO_REMOTE=1` | Ohita etäkäytön apuohjelman lataus asennuksen aikana |

Esimerkiksi: `sudo LYMOW_NO_REMOTE=1 bash install.sh`

## Päivittäminen

Versiosta **v1.44.0** alkaen Toolkit kertoo, kun uusi versio on julkaistu, ja voi asentaa sen puolestasi —
**Asetukset → Päivitykset** tai ⚠️ yläpalkissa. Jos haluat päivittää käsin, lataa uudempi
julkaisu, pura se vanhan kansion päälle/viereen ja aja `sudo bash install.sh` uudelleen. Se käyttää
olemassa olevaa kirjautumistasi ja varmuuskopioitasi. Katso **[Päivittäminen](Updating-fi)**.

## Pysäyttäminen

Käytä Toolkitin **Sammuta**-painiketta Kirjaudu ulos -painikkeen vieressä. Se kysyy ensin, koska kun
Toolkit on pois päältä, mikään ei valvo leikkuria.

Muista, että näytöttömällä palvelimella tarvitset pääte- tai SSH-yhteyden käynnistääksesi sen uudelleen:

```bash
sudo systemctl start lymow
```

Myös koneen uudelleenkäynnistys käynnistää sen uudelleen — sammuttaminen ei poista palvelua käytöstä.

## Asennuksen poisto

```bash
sudo bash uninstall.sh              # add --purge to also delete login + map backups
```

Katso **[Asennuksen poisto](Uninstalling-fi)**.

## Ongelmia?

- **Tavoitettavissa osoitteessa `localhost`, mutta muut laitteet eivät pääse** → palomuuri. Tarkista
  `sudo ufw status verbose`; jos porttia 8787 ei ole sallittu:
  ```bash
  sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload
  ```
  (8788, UDP + TCP, välittää WiFi-kameran kuvan verkkosi muiden tietokoneiden selaimille.)
- **Ei tavoitettavissa lainkaan** → tarkista `sudo systemctl status lymow` ja
  `sudo journalctl -u lymow -n 50`.

Lisää kohdassa **[Vianmääritys](Troubleshooting-fi)**.
