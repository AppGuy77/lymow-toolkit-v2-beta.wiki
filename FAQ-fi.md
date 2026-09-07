🌐 [🇬🇧 English](FAQ) · [🇳🇱 Nederlands](FAQ-nl) · [🇩🇪 Deutsch](FAQ-de) · [🇫🇷 Français](FAQ-fr) · [🇪🇸 Español](FAQ-es) · [🇩🇰 Dansk](FAQ-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](FAQ-sv) · [🇨🇿 Čeština](FAQ-cs) · [🇸🇰 Slovenčina](FAQ-sk) · [🇭🇺 Magyar](FAQ-hu) · [🇪🇪 Eesti](FAQ-et) · [🇱🇻 Latviešu](FAQ-lv) · [🇱🇹 Lietuvių](FAQ-lt) · [🇮🇹 Italiano](FAQ-it) · [🇵🇹 Português](FAQ-pt)

# UKK

## Perusasiat

**Mikä tämä on?**
Ilmainen ohjauspaneeli Lymow One -leikkurille. Ajat sitä omalla tietokoneellasi; se kirjautuu sisään
Lymow-tililläsi ja ohjaa oikeaa leikkuriasi — ja lisää aikataulutuksen, leikkuuhistorian
kalenterin, tuoreuskartan, RTK- ja radioyhteyden kartat sekä automaattiset turvavahdit.

**Onko sen tehnyt Lymow?**
Ei. Se on riippumaton yhteisöprojekti — **ei Lymow'n yhteydessä, hyväksymä eikä tukema**.
Älä kysy siitä Lymow'n tuesta.

**Maksaako se jotain?**
Ei. Se on ilmainen ja avointa lähdekoodia (GNU AGPL v3).

**Korvaako se virallisen sovelluksen?**
Ei — se täydentää sitä. Kartoitus (alueiden piirtäminen, jakaminen, yhdistäminen) tehdään edelleen
virallisessa sovelluksessa. Kaikki muu on yleensä mukavampaa täällä.

**Mitätöikö se takuuni?**
Se keskustelee leikkurisi kanssa samalla tavalla kuin virallinen sovellus, omalla tililläsi. Mutta sinä olet
vastuussa takuuehtojesi ja paikallisten lakien noudattamisesta. Katso
**[Turvallisuus ja vastuuvapaus](Safety-and-Disclaimer-fi)**.

---

### Voinko käyttää Toolkitia omalla kielelläni?

Kyllä. Asetukset → **Kieli** tarjoaa 17 kieltä, ja kirjautumisruudussa on sama valitsin.
Valinta tallennetaan palvelimelle, joten jokainen Toolkitin avaava laite noudattaa sitä. Wiki-sivut,
jotka ovat olemassa kielelläsi, linkitetään 📚-painikkeesta kielelläsi; vielä kääntämättömät sivut
avautuvat englanniksi. Katso [Asetukset](Settings-Tab#-language-).

## Käyttö

**Pitääkö tietokoneeni olla päällä?**
**Kyllä, kaikkea automaattista varten.** Aikataulutus, turvavahdit, kartat ja historian
tallennus toimivat kaikki tietokoneeltasi. **Selaimen välilehden ei tarvitse olla auki** — mutta
ohjelman on oltava käynnissä.

**Mikä on paras kone sen ajamiseen?**
Jokin aina päällä oleva ja hiljainen: Raspberry Pi, NAS tai Home Assistant. Pöytäkone toimii
hyvin, jos et laita sitä lepotilaan.

**Pitääkö sen olla samassa verkossa leikkurin kanssa?**
**Ei** — kaikki kulkee pilven kautta. **Ainoa** poikkeus on ilmainen WiFi-kamerareitti.
Jos asennat sen muualle, kamera käyttää aina **4G-/mobiilidataa**. Katso
**[Kauko-ohjaus-välilehti](Remote-Tab-fi)**.

**Voinko ajaa sitä kahdella tietokoneella yhtä aikaa?**
Et oikeastaan — Lymow-pilvi sallii **yhden yhteyden tiliä kohden**, joten kaksi instanssia (tai yksi
instanssi ja virallinen sovellus) potkivat toisiaan vuorotellen pois yhteydestä. Valitse yksi.

**Toimiiko se usean leikkurin kanssa?**
Kyllä. Valitse leikkuri yläpalkista. Jokaisen leikkurin kartta pidetään tiukasti erillään, joten komento ei
voi koskaan osua väärään.

**Mitä alueita (palvelimia) tuetaan?**
US, Eurooppa, Sydney ja Hongkong — valitse se, johon Lymow-tilisi kuuluu.

---

## Turvallisuus ja ohjaus

**Voiko se leikata, kun olen poissa?**
Kyllä — sitä varten aikataulutus on. Mutta lue
**[Turvallisuus ja vastuuvapaus](Safety-and-Disclaimer-fi)**: valvomatta käyvä robotti terineen on
sinun päätöksesi ja vastuullasi.

**Mitä tapahtuu, jos internetyhteyteni katkeaa kesken leikkuun?**
Leikkuri jatkaa leikkaamista — se on itsenäinen. Se, mikä pysähtyy, on Toolkitin *valvonta*: vahdit
eivät voi keskeyttää sitä etkä sinä näe sitä. Kun yhteys palaa, Toolkit yhdistää uudelleen ja
hakee historian.

**Pyörivätkö terät, jos kamera katkeaa kauko-ohjauksen aikana?**
Eivät. Terien manuaalinen pyöritys Kauko-ohjaus-välilehdellä on sallittu vain, **kun livekameran kuvaa
saapuu**, ja Toolkit itse valvoo tätä. Jos video katkeaa, terät pysähtyvät. Normaali
itsenäinen leikkuu ei muutu.

**Voiko se pysäyttää leikkurin, jos GPS heikkenee?**
Kyllä — se on **RTK-tarkkuusvahti**, ja erillinen **yhteysvahti** on sitä varten, kun radioyhteys
tukiasemaan katkeaa. Katso
**[Turvavahdit](Safety-Guards-and-Auto-Recovery-fi)**.

---

## Ominaisuudet

**Miksi terien nopeus näytetään muodossa Eco/Vakio/Teho/Turbo eikä kierroksina?**
Koska juuri sen leikkuri oikeasti hyväksyy — neljä tasoa. Aiemmat versiot tarjosivat kierroslukua,
jonka leikkuri rajasi maksimiin, eli terä pyöri **koko ajan Turbolla**.
Nimien näyttäminen on rehellistä. *Mitattu* kierrosluku löytyy
**[Lisätiedot](Advanced-Data-Tab-fi)**-välilehden diagnostiikasta.

**Miksi en voi muuttaa leikkuunopeutta leikkuun aikana?**
Sille ei ole pilvikomentoa — virallisessa sovelluksessa se säädin toimii vain Bluetoothilla. Leikkuunopeus
otetaan käyttöön leikkuun **alussa**. Toolkit ei näytä liukusäädintä, joka ei tekisi
mitään.

**Miksi siinä lukee ”tarkkuus” (precision) eikä ”osuvuus” (accuracy)?**
Koska ne ovat eri asioita, ja leikkurin ilmoittama luku on ensin mainittu. **Tarkkuus (precision)**
kertoo, kuinka tiukasti leikkuri uskoo tietävänsä sijaintinsa — se ±0,02 m -luku. **Osuvuus (accuracy)** kertoo,
kuinka lähellä tuo sijainti oikeasti on sitä, missä kone todella on. Voit olla äärimmäisen tarkka ja
täysin väärässä: varma paikannus, joka on metrin sivussa, on tarkka mutta epäosuva. Toolkit näkee
vain leikkurin oman tarkkuusarvion, joten sitä se kutsuu sillä nimellä.

**Voinko asettaa vahdit eri tavalla pihani eri osissa?**
Kyllä — molemmat, alueittain ja käytävittäin. Tarkkuusrajat voivat olla löysemmät avoimella paikalla ja
tiukemmat tien vieressä; yhteysvahdin voi käskeä jättämään heikot yhteydet huomiotta tai olemaan keskeyttämättä lainkaan
varmistetussa LoRa-katvealueessa, jossa leikkuri seuraa reittiään hyvin kameran avulla. Missä alueet menevät päällekkäin,
tiukin asetus voittaa. Katso **[RTK- ja yhteyskartat](RTK-and-Link-Heat-Maps-fi)**.

**Latausasemani on autotallissa eikä leikkuri lähde liikkeelle. Mitä asetan?**
Nosta asetusta **Ohita latausaseman lähellä** — se on sekä tarkkuusvartijalle että yhteysvartijalle, enintään
15 m. Sen säteen sisällä vartijat pysyvät hiljaa, ja se on oikein: Lymown oma telakoituminen ja lähtö käyttävät
kameraa, eivät satelliittikiinnitystä.

**Avasin asetusikkunan vain katsoakseni, ja nyt asetukseni muuttuivat.**
Käytä **Peruuta**-painiketta Valmis-painikkeen sijaan — jokaisessa asetusikkunassa on sellainen, ja se palauttaa kaiken täsmälleen
sellaiseksi kuin sen löysit, myös kartan värit ja päällyskytkimet. (Nämä ikkunat ottavat muutokset käyttöön heti, jotta
kartan esikatselu päivittyy vetäessäsi, ja juuri siksi Peruuta on olemassa.)

**Miksi alue pysyy punaisena tuoreuskartalla, vaikka leikkasin sen?**
Tuoreus hyvittää vain alueet, jotka **valmiiksi saatu** leikkuu on oikeasti ilmoittanut leikanneensa. Se ei koskaan
arvaa. Keskeytynyt leikkuu ei laske.

**Miksi satelliittikuva on siirtynyt alueisiini nähden?**
Satelliittikuvat ovat yleensä noin metrin verran väärässä paikassa. Käytä **🔓 Lukitse / kohdista kuva** ja vedä
*kuva* paikoilleen — **alueesi eivät koskaan liiku**. Kohdistus on yksi asetus sijaintia kohden, ja sitä käyttävät
kaikki sen leikkurit, jokainen selain ja kameran pienoiskartat.

**Voinko leikata kahden eri kartan alueita yhdellä ajolla?**
Kyllä — **Käytä useita karttoja**. Molemmilla kartoilla on oltava sama latausasema ja RTK-tukiasema. Virallinen sovellus
ei pysty tähän lainkaan.

**Voinko nimetä alueen uudelleen ilman Bluetoothia?**
Kyllä, pilven kautta, ja Toolkit lukee kartan takaisin vahvistaakseen, että muutos meni perille. Uusi nimi
näkyy myös virallisessa sovelluksessa.

**Tukeeko se pelkän reunan tai pelkän keskiosan leikkaamista?**
Leikkuujärjestys tarjoaa vaihtoehdot **Keskiosa ensin**, **Reuna ensin** ja **Vain keskiosa**. Katso
**[Leikkuuasetukset](Cutting-Settings-Explained-fi)**.

**Voinko viedä tietoni?**
Kyllä — RTK-lokit viedään CSV/TXT-muotoon, Tapahtumalokissa on **📋 Kopioi**, ja kartan varmuuskopiot voi
ladata `.zip`-tiedostona työpöytäselaimella.

---

### Miksi WiFi-kamerani vaihtaa aina 4G:hen?

Lähes aina syynä ovat **reitittimesi multicast-asetukset**. WiFi-kuva kulkee suoraan
puhelimestasi/tietokoneestasi leikkuriin, ja ne löytävät toisensa multicastin avulla — joten jos reititin estää sen,
ne eivät koskaan kohtaa ja kamera turvautuu 4G:hen (joka kulkee sen sijaan pilven kautta).

Kytke **molemmat** näistä PÄÄLLE: **multicast routing** (yleensä LAN → IPTV) ja **IGMP Snooping**
(yleensä Wireless → Professional). IGMP Snoopingin kytkeminen pois rikkoo WiFi-kameran.

Tunnistat tämän syyksi siitä, että **myös virallisen Lymow-sovelluksen WiFi-kamera epäonnistuu** — se
tarvitsee saman asian. Tarkemmat tiedot ja toimivaksi todettu esimerkki: **[Vianmääritys](Troubleshooting-fi)**.

Versiosta v2.1.8 alkaen Toolkit kokeilee ensin omaa välitystään (”WiFi Toolkitin kautta”: Toolkit hakee kameran
kuvan kotiverkkosi kautta ja välittää sen sinulle), joten multicastin estävälläkin reitittimellä saa yleensä silti
WiFi-kuvan — 4G on vasta viimeinen keino.

## Yksityisyys ja tietoturva

**Minne tunnukseni menevät?**
Lymow-pilveen, samoin kuin virallisessa sovelluksessa. Ne tallennetaan **sinun** koneellesi. Kukaan
muu ei saa niitä.

**Lähetetäänkö tietojani minnekään?**
Ei kolmannen osapuolen analytiikkaa, ei telemetriaa projektille. Karttasi, historiasi ja asetuksesi pysyvät
Toolkitin datakansiossa tietokoneellasi.

**Onko etälinkki turvallinen?**
Se avaa ohjauspaneelisi internetiin, ohjauspaneelin salasanasi suojaamana. Käytä vahvaa,
ainutlaatuista salasanaa tai pitäydy lähiverkko-/VPN-käytössä. Se on pois päältä, ellet ota sitä käyttöön. Katso
**[Etäkäyttö](Remote-Access-and-Phone-fi)**.

**Miksi Windows Defender merkitsee .exe-tiedoston?**
Allekirjoittamattoman asennusohjelman väärä hälytys. Käytä **`.msi`**-tiedostoa. Tarkemmin kohdassa
**[Asennus Windowsiin](Install-Windows-fi)**.

---

## Päivitykset ja tuki

**Miten päivitän?**
Lataa uudelleen [uusimmasta julkaisusta](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)
ja asenna vanhan päälle. Tietosi säilyvät. Katso **[Päivittäminen](Updating-fi)**.

**Mistä tiedän, mikä muuttui?**
**[Julkaisuhistoria](Release-History)** — kirjoitettu selkokielellä.

**Mistä saan apua?**
[Facebook-ryhmä](https://www.facebook.com/share/g/1Jc7YfPStf/) kysymyksille,
[issue-raportit](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose) virheille ja
[yksityinen tietoturvailmoitus](https://github.com/AppGuy77/lymow-toolkit-v2-beta/security/advisories/new)
tietoturvaongelmille. Katso **[Virheiden ilmoittaminen](Reporting-Bugs-and-Security-fi)**.

**Voinko osallistua tai pyytää ominaisuutta?**
Kyllä — avaa
[ominaisuuspyyntö](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).
Käytännön palaute **vikojen palautumisesta** on erityisen arvokasta: mikä virhekoodi ja mitä
tapahtui.
