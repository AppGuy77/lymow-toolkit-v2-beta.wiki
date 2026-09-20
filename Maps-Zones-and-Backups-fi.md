🌐 [🇬🇧 English](Maps-Zones-and-Backups) · [🇳🇱 Nederlands](Maps-Zones-and-Backups-nl) · [🇩🇪 Deutsch](Maps-Zones-and-Backups-de) · [🇫🇷 Français](Maps-Zones-and-Backups-fr) · [🇪🇸 Español](Maps-Zones-and-Backups-es) · [🇩🇰 Dansk](Maps-Zones-and-Backups-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](Maps-Zones-and-Backups-sv) · [🇨🇿 Čeština](Maps-Zones-and-Backups-cs) · [🇸🇰 Slovenčina](Maps-Zones-and-Backups-sk) · [🇭🇺 Magyar](Maps-Zones-and-Backups-hu) · [🇪🇪 Eesti](Maps-Zones-and-Backups-et) · [🇱🇻 Latviešu](Maps-Zones-and-Backups-lv) · [🇱🇹 Lietuvių](Maps-Zones-and-Backups-lt) · [🇮🇹 Italiano](Maps-Zones-and-Backups-it) · [🇵🇹 Português](Maps-Zones-and-Backups-pt)

# Kartat, alueet ja varmuuskopiot

Karttasi — alueet, käytävät, kieltoalueet, latausasema ja RTK-tukiasema — sijaitsee leikkurissa ja
Lymow-tililläsi. Toolkit lukee sen reaaliajassa, piirtää sen tarkasti ja antaa sinulle varmuuskopiointi- ja
palautustyökalut, joita virallisessa sovelluksessa ei ole.

> **Toolkit ei luo eikä muokkaa kartan geometriaa.** Alueiden piirtäminen, jakaminen ja yhdistäminen
> sekä kieltoalueiden asettaminen tehdään yhä virallisessa Lymow-sovelluksessa (se on Bluetooth-
> kartoitustehtävä). Toolkit lisää kaiken, mikä on kartan *ympärillä*: nimeämisen, varmuuskopioinnin,
> palautuksen, kopioinnin leikkurien välillä ja leikkaamisen karttojen yli.

## Alueiden valinta ja leikkaaminen ✅

Napauta kartan alueita valitaksesi ne, ja käytä sitten kelluvaa **Leikkaa**-painiketta.

**Keinotekoisia rajoituksia ei ole.** Toolkit antaa sinun valita ja leikata **minkä tahansa** alueen — mukaan
lukien useamman kuin yhden kartan alueet ja juuri virallisessa sovelluksessa yhdistämäsi alueet, joilla ei vielä
ole nimeä. Alueita ei koskaan himmennetä ”tavoittamattomiksi”. Alue on leikattavissa aina, kun **leikkuri**
on ottanut sen käyttöön — sama sääntö, jota virallinen sovellus käyttää. Jos leikkuri ei oikeasti pääse
jonnekin, *se* ilmoittaa ”Aluetta ei tavoiteta” — se päätös kuuluu Lymow'n laiteohjelmistolle, ei Toolkitille.

**Valintasi säilyy sovelluksen sulkemisen yli.** Versiosta v1.46.2 alkaen, jos valitset alueet, aloitat leikkuun
ja suljet sitten Toolkitin, sen avaaminen uudelleen tuo valitut alueet takaisin **leikkuujärjestysnumeroineen**
niin kauan kuin leikkuu on käynnissä. Vain parhaillaan ladatulla kartalla olevat alueet palautetaan, ja
virallisesta sovelluksesta aloittamasi leikkuu palautetaan leikkurin omasta aluelistasta. Kun leikkuu päättyy,
mitään ei palauteta — valmistunut tehtävä ei koskaan piirrä valintaansa uudelleen.

## Nimeä alue uudelleen ✅ — Bluetoothia ei tarvita

Valitse **yksi** alue ja paina **Nimeä uudelleen…**. Nimi lähetetään leikkurille pilven kautta — samaa
kanavaa, jota virallinen sovellus käyttää — ja Toolkit **lukee sitten kartan takaisin** ja vahvistaa,
että uusi nimi todella otettiin käyttöön, ennen kuin se kertoo onnistumisesta.

Tämä on erityisen kätevää juuri yhdistetylle alueelle, jolla ei vielä ole nimeä, jotta voit valita sen
myöhemmin helposti. Uusi nimi näkyy myös virallisessa sovelluksessa.

## 🧩 Käytä useita karttoja — leikkaa useamman kuin yhden kartan yli 🧰

Leikkuri pitää **yhtä aktiivista karttaa kerrallaan**, minkä vuoksi virallinen sovellus ei pysty leikkaamaan
karttojen yli lainkaan. Toolkit kiertää tämän:

1. Ota käyttöön **Käytä useita karttoja** ja aseta toisen tallennetun kartan alueet nykyisen päälle.
2. Napauta **molempien** karttojen alueita siinä järjestyksessä, jossa haluat ne leikattavan.
3. Aloita leikkuu — se ajetaan **yhtenä tehtävänä**.

Kulissien takana Toolkit ryhmittelee alueet kartoittain ja järjestää ne peräkkäin: palaa latausasemalle
(kaikille kartoille yhteinen turvallinen piste), vaihda aktiivinen kartta, leikkaa kyseinen ryhmä ja siirry
seuraavaan.

> **Vaatimus:** molempien karttojen on käytettävä **samaa latausasemaa**. Ne voivat käyttää **eri RTK-tukiasemia**
> *(v2.6-beta)*: jokaiseen tallennettuun karttaan on tallennettu tukiasema, jolla se tehtiin, ja kun ajo vaihtaa karttaan,
> joka on tehty toisella tukiasemalla, Toolkit sitoo leikkurin siihen tukiasemaan, odottaa, että leikkuri vahvistaa
> sen, ja odottaa sitten RTK-yhteyttä ennen leikkaamista. Jos leikkuri kieltäytyy sidonnasta, ajo pysähtyy ja
> kertoo syyn. Suuren tontin, jolla on useita tukiasemia, voi leikata yhdellä ajolla.

Koska tätä ohjaa Toolkit, sen on pysyttävä käynnissä koko ajon ajan. Käytettävissä on **keskeytys**säädin,
jos sinun on pysäytettävä se kesken.

## 💾 Kartan varmuuskopiot ✅

Kohdassa **[Asetukset](Settings-Tab-fi)** → Kartat:

| Toiminto | Mitä se tekee |
|---|---|
| **Varmuuskopioi nykyinen kartta** | Tallentaa kopion leikkurin nykyisestä kartasta |
| **Nimeä varmuuskopio** | Anna sille jotain merkityksellistä — ”Kevät, ennen yhdistämistä” |
| **Palauta** | Työnnä tallennettu kartta takaisin leikkuriin — ja sido RTK-tukiasema, jolla se tehtiin, jos se on eri kuin nyt sidottu |
| **Kopioi leikkurien välillä** | Siirrä kartta toiseen leikkuriin, joka jakaa saman RTK-tukiaseman |

Voit myös valita, mitä **käytävää** varmuuskopio käyttää palautettaessa.

### Milloin varmuuskopioida

- **Ennen kuin kartoitat uudelleen tai yhdistät alueita** virallisessa sovelluksessa. Kartoitusvirheitä on
  tuskallista peruuttaa, ja varmuuskopio vie sekunteja.
- **Ennen laiteohjelmiston päivitystä.**
- **Ennen Toolkitin asennuksen poistoa**, jos haluat säilyttää kopiot (katso
  **[Asennuksen poisto](Uninstalling-fi)**).
- Silloin tällöin ihan vain varmuuden vuoksi. Karttasi vastaa todellisia tunteja rajan kävelemistä.

### Palauttaminen

Palauttaminen korvaa leikkurin nykyisen kartan. Leikkurin tulisi olla **valmiustilassa ja latausasemalla**,
kun teet sen. Palautuksen jälkeen anna Toolkitin lukea kartta uudelleen — näet alueiden piirtyvän uudelleen —
ennen leikkuun aloittamista.

Jokainen luettelon varmuuskopio näyttää **RTK-tukiaseman**, jolla se tehtiin, ja sen, onko se tukiasema, johon
leikkuri on nyt sidottu *(v2.6-beta)*. Eri tukiasemalla tehdyn kartan palauttaminen sitoo sen tukiaseman
automaattisesti, samalla komennolla, jonka Lymow-sovellus lähettää, kun paritat tukiaseman; Toolkit odottaa, että
leikkuri vahvistaa sen, ja kertoo sinulle tuloksen. Jos leikkuri kieltäytyy, se pysyy nykyisellä
tukiasemallaan.

> ⚠️ **Kartan kopiointi toiseen leikkuriin toimii vain, jos molemmat leikkurit käyttävät samaa RTK-tukiasemaa**, koska
> kartan koordinaatit ovat suhteessa tuon tukiaseman todelliseen sijaintiin. Jos kopioit kartan leikkuriin,
> jolla on eri tukiasema, alueet ovat väärässä paikassa maastossa.

## Missä karttatietosi sijaitsevat ja miksi ne ovat arkaluontoisia

Karttasi on **kiinteistösi GPS-raja**. Toolkit säilyttää sen omalla tietokoneellasi:

| Alusta | Sijainti |
|---|---|
| Windows | `C:\ProgramData\Lymow` |
| macOS / Linux | asennuskansion sisällä |
| Docker | `./data`-kansio `docker-compose.yml`-tiedoston vieressä |
| Home Assistant | lisäosan pysyvä datakansio |

> 🔒 **Älä koskaan liitä raakaa kartta- tai GPS-dataa julkiseen issue-raporttiin, foorumiviestiin tai Facebook-kommenttiin.**
> Se on kotisi sijainti. Katso
> **[Virheiden ja tietoturvaongelmien ilmoittaminen](Reporting-Bugs-and-Security-fi)**.

## Satelliittikuvan kohdistaminen 🧰

Satelliittikuva on yleensä muutaman jalan verran väärässä paikassa, mikä saa alueesi näyttämään virheellisiltä,
vaikka ne olisivat täydellisiä. Napsauta kartassa **🔓 Lukitse / kohdista kuva**, vedä **kuvaa**, kunnes se
vastaa oikeita alueitasi, ja lukitse se sitten uudelleen.

**Alueesi eivät koskaan liiku — vain taustakuva liikkuu.** Kohdistus muistetaan leikkurikohtaisesti.


### 🗺️ Tiennimet satelliittikartalla *(v1.46)*

Kun **Satelliittikuva** ja **Katukartta** ovat molemmat päällä, saat yhdistelmänäkymän: tiet ja paikannimet
piirretään ilmakuvan päälle, joten näet nurmikon ja erotat silti, mikä tie on mikäkin. Kun satelliittikuva on
pois päältä, Katukartta on taustana kuten ennenkin. Kun molemmat ovat pois päältä, saat pelkistetyn taustan,
joka toimii täysin ilman verkkoyhteyttä.

**🔓 Kuvan kohdistus** ei koskaan siirrä nimiä — se siirtää *kuvaa* alueidesi mukaisiksi, ja nimet ovat jo
oikeassa paikassa.


## Usean leikkurin turvallisuus 🔒

Kunkin leikkurin kartta pidetään tiukasti erillään. **Mitään kartan muutosta eikä leikkuuta ei voi lähettää,
ennen kuin kyseisen leikkurin oma reaaliaikainen kartta on saapunut** — joten komento ei voi koskaan kohdistua
toisen leikkurin karttaan, mikä voisi saada robotin menettämään sijaintinsa.

Versiosta v1.46.2 alkaen kartta-alue ei enää ole tyhjä tämän tapahtuessa. **Viimeksi tälle leikkurille
tallennettu karttasi** piirretään heti, merkinnällä *”Näytetään viimeksi tallentamasi kartta — odotetaan
leikkurin nykyistä karttaa ennen muutoksia…”*, ja se korvataan sillä hetkellä, kun reaaliaikainen kartta
saapuu. Jokainen karttatoiminto pysyy lukittuna siihen asti, aivan kuten ennenkin — voit katsella, mutta et
voi muuttaa mitään etkä aloittaa leikkuuta karttaa vasten, jota leikkuri ei ole vahvistanut.

Jos tuo tietovirta keskeytyy, Toolkit **pyytää sen nyt itse uudelleen** sen sijaan, että jäisi loputtomasti
tilaan ”Ladataan tämän leikkurin nykyistä karttaa…”. Tämä tila oli ennen yleisin heti päivityksen jälkeen, ja
sen purkamiseen tarvittiin virallisen sovelluksen avaamista.
