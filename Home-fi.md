🌐 [🇬🇧 English](Home) · [🇳🇱 Nederlands](Home-nl) · [🇩🇪 Deutsch](Home-de) · [🇫🇷 Français](Home-fr) · [🇪🇸 Español](Home-es) · [🇩🇰 Dansk](Home-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](Home-sv) · [🇨🇿 Čeština](Home-cs) · [🇸🇰 Slovenčina](Home-sk) · [🇭🇺 Magyar](Home-hu) · [🇪🇪 Eesti](Home-et) · [🇱🇻 Latviešu](Home-lv) · [🇱🇹 Lietuvių](Home-lt) · [🇮🇹 Italiano](Home-it) · [🇵🇹 Português](Home-pt)

# Lymow Toolkit v2 Beta -wiki

Ilmainen ohjauspaneeli **Lymow One** -robottileikkurille. Ajat sitä omalla
tietokoneellasi, kirjaudut sisään **omalla Lymow-tililläsi**, ja se ohjaa oikeaa leikkuriasi — ja
tekee lisäksi kasan asioita, joihin virallinen sovellus ei pysty: kunnollinen aikataulutus, leikkuuhistorian
kalenteri, alueiden tuoreuskartta, RTK- ja radioyhteyden kartat sekä turvavahdit, jotka keskeyttävät
leikkurin ja palauttavat sen toimintaan itsestään.

> **Riippumaton yhteisöprojekti — ei Lymow'n yhteydessä, hyväksymä eikä tukema.**
> Nimiä ”Lymow” ja ”Lymow One” käytetään vain kuvaamaan, minkä kanssa se toimii.

> **🧪 Tämä on v2-BETA — laivastotila.** Suositellaan toistaiseksi niille, joilla on **kaksi tai useampi leikkuri**. Lue
> ensin **[Beta](Beta-fi)**: mikä koneellasi muuttuu, miten palata takaisin, miten ilmoittaa ongelmasta. Vakaa
> Toolkit on osoitteessa https://github.com/AppGuy77/lymow-toolkit-downloads/wiki

**[⬇️ Lataa uusin beta](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**

---

## ⚠️ Ennen kuin aloitat

Tämä ohjelmisto ohjaa **oikeaa konetta, jossa on pyörivät terät**, ja se toimitetaan **ilman
takuuta**. Lue **[Turvallisuus ja vastuuvapaus](Safety-and-Disclaimer-fi)** — se on lyhyt.

---

## Käyttöön 5 minuutissa

1. **Asenna se** — valitse alustasi alta.
2. **Avaa ohjauspaneeli** selaimessa, yleensä osoitteessa `http://localhost:8787` (tai
   `http://<sen-tietokoneen-IP>:8787` puhelimestasi).
3. **Aseta ohjauspaneelin salasana** ja **kirjaudu sisään Lymow-tililläsi** — samalla sähköpostilla ja
   salasanalla (tai Google-tilillä), joita käytät virallisessa Lymow-sovelluksessa.
4. **Jätä se käyntiin.** Aikataulutus, turvavahdit ja historian tallennus toimivat kaikki *tietokoneeltasi*.
   Selaimen välilehden **ei** tarvitse olla auki — mutta ohjelman on oltava
   käynnissä. Jokainen asennusohjelma voi asettaa sen aina päällä olevaksi taustapalveluksi.

Täydellinen läpikäynti: **[Ensimmäinen käyttökerta ja kirjautuminen](First-Run-and-Sign-In-fi)**

---

## Asennusoppaat

| Alusta | Opas | Mitä lataat |
|---|---|---|
| 🪟 **Windows 10/11** | **[Asennus Windowsiin](Install-Windows-fi)** | `LymowToolkitSetup-vX.Y.Z.msi` |
| 🍏 **macOS** (Intel tai Apple Silicon) | **[Asennus macOS:ään](Install-macOS-fi)** | `lymow-mac-vX.Y.Z.tar.gz` |
| 🐧 **Linux / Ubuntu / Raspberry Pi** | **[Asennus Linuxiin](Install-Linux-fi)** | `lymow-ubuntu-vX.Y.Z.tar.gz` |
| 🐳 **Docker** (mikä tahansa käyttöjärjestelmä, NAS, Pi) | **[Asennus Dockerilla](Install-Docker-fi)** | `lymow-docker-vX.Y.Z.tar.gz` |
| 🏠 **Home Assistant** | **[Asenna HA-sovellus (lisäosa)](Install-Home-Assistant-fi)** | Sovelluskaupan tietovarasto |

Lisäksi: **[Päivittäminen](Updating-fi)** · **[Asennuksen poisto](Uninstalling-fi)**

---

## Laivastotila (v2)

Kaksi tai useampi leikkuri yhtenä: **[Laivastotila](Fleet-Mode-fi)** — sijainnit, laivastokartta, laivaston ohjaimet, leikkurikohtaiset välilehdet, laivastokalenteri, kameraruudukko ja asetusten lähetys.

## Käyttö — viisi välilehteä

Ohjauspaneelissa on viisi välilehteä. Jokaisella on täällä oma sivunsa:

| Välilehti | Mitä siellä on |
|---|---|
| 📊 **[Yleiskuva](Overview-Tab-fi)** | Reaaliaikainen tila, kartta, päällykset sekä Leikkaa / Keskeytä / Latausasemalle -painikkeet |
| 📷 **[Kauko-ohjaus](Remote-Tab-fi)** | Livekamera, aja itse, terien pyöritys, LED, 4G päälle/pois |
| 🗓️ **[Kalenteri ja aikataulutus](Calendar-and-Scheduling-fi)** | Leikkuuhistorian kalenteri, tuoreus ja aikataulutus |
| 📜 **[Lisätiedot](Advanced-Data-Tab-fi)** | Tapahtumaloki, diagnostiikka, RTK-lokit, viennit |
| ⚙️ **[Asetukset](Settings-Tab-fi)** | Turvavahdit, kartan varmuuskopiot, tili, yövalot, **aikavyöhyke**, yksiköt, etäkäyttö |

## Syvemmälle

- **[Leikkuuasetukset selitettynä](Cutting-Settings-Explained-fi)** — korkeus, nopeus, kuvio, leikkuujärjestys,
  linjojen väli ja se yksi sääntö, joka ratkaisee, onko asetus aluekohtainen vai yleinen.
- **[Kartat, alueet ja varmuuskopiot](Maps-Zones-and-Backups-fi)** — nimeä alueet uudelleen, leikkaa kahden kartan yli,
  varmuuskopioi ja palauta, kopioi kartta toiseen leikkuriin.
- **[RTK- ja yhteyskartat](RTK-and-Link-Heat-Maps-fi)** — löydä katvealueet, sijoita RTK-tukiasema
  ja nappaa satunnaiset katkokset automaattisesti.
- **[Turvavahdit ja automaattinen palautuminen](Safety-Guards-and-Auto-Recovery-fi)** — mikä keskeyttää
  leikkurin, mikä kuittaa viat puolestasi ja mitä se tarkoituksella jättää tekemättä.
- **[Etäkäyttö ja puhelin](Remote-Access-and-Phone-fi)** — pysyvä linkki, QR-koodi
  ja miten lisäät sen aloitusnäytölle kuin sovelluksen.

## 📖 Sisäänrakennettu sanasto

Jokainen sovelluksen termi on määritelty **sovelluksen sisällä** — napauta **📖**-kuvaketta versionumeron vieressä. Se on ryhmitelty
välilehdittäin, siitä voi hakea, se avaa jokaisen lyhenteen, selittää mitä kunkin asetuksen vaihtoehdot tekevät ja kattaa
kaikki 113 leikkurin virhe- ja varoituskoodia. Se avautuu sille välilehdelle, jota jo katsot.

## Kun jokin on vialla

- **[Vianmääritys](Troubleshooting-fi)** — aloita tästä.
- **[UKK](FAQ-fi)** — useimmin esitetyt kysymykset.
- **[Virheiden ja tietoturvaongelmien ilmoittaminen](Reporting-Bugs-and-Security-fi)** — miten ilmoitat ja
  mitä ei koskaan pidä liittää julkisesti.
- **[Julkaisuhistoria](Release-History)** — mikä muuttui, uusin ensin.

---

## ☕ Lahjoitukset

Jos Toolkit on sinulle hyödyllinen, voit tukea sen kehitystä osoitteessa
**<https://ko-fi.com/lymow_toolkit>**.

Se on ilmainen ja pysyy sellaisena aina — lahjoituksia arvostetaan, mutta niitä ei koskaan odoteta.

## Yhteisö

👉 **Facebook-ryhmä:** https://www.facebook.com/share/g/1Jc7YfPStf/

Kysymykset, ominaisuusideat ja ”kävikö sinullekin näin?” kuuluvat kaikki sinne. Virheilmoitukset
toimivat paremmin [issue-raportteina](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).

## Kiitokset

**[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** — Lymow One -leikkurin Home Assistant
-integraatio ja se laiteprotokollan luotettava lähde, jolle tämä projekti rakentuu.
Suuret kiitokset sille projektille ja sen tekijöille.
