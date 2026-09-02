🌐 [🇬🇧 English](Reporting-Bugs-and-Security) · [🇳🇱 Nederlands](Reporting-Bugs-and-Security-nl) · [🇩🇪 Deutsch](Reporting-Bugs-and-Security-de) · [🇫🇷 Français](Reporting-Bugs-and-Security-fr) · [🇪🇸 Español](Reporting-Bugs-and-Security-es) · [🇩🇰 Dansk](Reporting-Bugs-and-Security-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](Reporting-Bugs-and-Security-sv) · [🇨🇿 Čeština](Reporting-Bugs-and-Security-cs) · [🇸🇰 Slovenčina](Reporting-Bugs-and-Security-sk) · [🇭🇺 Magyar](Reporting-Bugs-and-Security-hu) · [🇪🇪 Eesti](Reporting-Bugs-and-Security-et) · [🇱🇻 Latviešu](Reporting-Bugs-and-Security-lv) · [🇱🇹 Lietuvių](Reporting-Bugs-and-Security-lt) · [🇮🇹 Italiano](Reporting-Bugs-and-Security-it) · [🇵🇹 Português](Reporting-Bugs-and-Security-pt)

# Virheiden ja tietoturvaongelmien ilmoittaminen

## 🐞 Löysitkö virheen tai haluatko ominaisuuden?

**[Avaa issue-raportti](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose)** —
lomake opastaa sinut vaihe vaiheelta.

### Mikä tekee ilmoituksesta oikeasti korjattavan

1. **Versiosi** — näkyy ohjauspaneelin otsikossa.
2. **Alustasi** — Windows `.msi`, macOS, Linux, Docker tai Home Assistant -lisäosa.
3. **Mitä odotit** vastaan **mitä tapahtui**, ja suunnilleen milloin.
4. **Tapahtumaloki.** Mene kohtaan **[Lisätiedot](Advanced-Data-Tab-fi)** → Tapahtumaloki → **📋 Kopioi**
   siltä ajalta, jolloin jokin meni pieleen. Tämä on ylivoimaisesti hyödyllisin liite.
5. RTK-, yhteys- tai ”yhteys katkesi” -ongelmissa: **RTK-lokin vienti** (CSV tai TXT) ja
   **katkosloki** Yhteyskartan ⚙️-valikosta — katso
   **[RTK- ja yhteyskartat](RTK-and-Link-Heat-Maps-fi)**.

### ⚠️ Ennen kuin liität mitään julkisesti

> **Älä koskaan liitä mukaan:**
> - **Lymow-tilisi sähköpostia tai salasanaa**
> - **raakaa kartta- tai GPS-dataa** — karttasi on **kiinteistösi rajaus**, ja koordinaatit
>   paljastavat tarkalleen missä asut
> - kuvakaappauksia, joissa näkyy osoitteesi, katusi tai tunnistettava ympäristö
>
> Issue-lomakkeessa on tietosuojaruutu muistutuksena. Sumenna tai rajaa kartan kuvakaappaukset, ja
> kuvaile sijainnit suhteessa (”perimmäinen nurkka vajan takana”) koordinaattien sijaan.

Jos ylläpitäjä tarvitsee koordinaattitason tietoa jonkin selvittämiseen, hän pyytää sitä
yksityisesti.

---

## 🔒 Löysitkö tietoturva-aukon?

**Ilmoita siitä yksityisesti. Älä koskaan julkisessa issue-raportissa.**

👉 **[Ilmoita haavoittuvuudesta](https://github.com/AppGuy77/lymow-toolkit-v2-beta/security/advisories/new)**

Se avaa **yksityisen tietoturvailmoituksen**, jonka näkee vain ylläpitäjä. Täydet ehdot ovat
tietovaraston
**[tietoturvakäytännössä](https://github.com/AppGuy77/lymow-toolkit-v2-beta/blob/main/SECURITY.md)**,
joka kattaa:

- **Tuetut versiot** — uusin julkaisu
- **7 päivän vahvistus** -tavoitteen
- **Koordinoidun julkistamisen** — aikaa korjata ennen kuin yksityiskohdat tulevat julki
- **Suojasataman** vilpittömässä mielessä tehdylle tutkimukselle
- **Rajauksen** — mikä lasketaan mukaan ja mikä ei
- **Ylläpito-ohjeet** — miten toolkitia ajetaan turvallisesti

**Älä julkaise toimivia hyväksikäyttöjä julkisesti.** Tämä ohjelmisto ohjaa konetta, jossa on terät,
ihmisten pihoilla; julkinen hyväksikäyttö vaarantaa oikeita käyttäjiä ennen kuin korjaus ehtii heille.

---

## 💬 Onko sinulla vain kysymys?

**[Facebook-ryhmä](https://www.facebook.com/share/g/1Jc7YfPStf/)** on oikea paikka —
noin 5 400 Lymow-omistajaa, ja joku on yleensä jo törmännyt ongelmaasi. Katso ensin
**[Vianmääritys](Troubleshooting-fi)** ja **[UKK](FAQ-fi)**; ne kattavat suurimman osan.

---

## 🙏 Palaute, jota erityisesti kaivataan

**Vikojen palautuminen tarvitsee tosielämän dataa.** Kentällä esiintyy paljon enemmän virhekoodeja kuin
yksikään nurmikko tuottaa. Jos leikkurisi antaa koodin ja toolkit käsittelee sen — hyvin tai huonosti —
kerro:

- **mikä koodi** (Tapahtumaloki nimeää sen selkokielellä)
- **mitä toolkit teki** — palautuiko, jäikö silmukkaan, luovuttiko?
- **mitä odotit**

Tuo palaute tekee **[turvavahdeista](Safety-Guards-and-Auto-Recovery-fi)** paremmat kaikille.

---

## Missä tämä projekti ei voi auttaa

- **Laitevioissa, takuussa ja korjauksissa** → ota yhteyttä Lymow'hun. Tämä on riippumaton yhteisö-
  projekti, jolla ei ole heihin mitään suhdetta.
- **Kartoitusongelmissa** (alueiden piirtäminen, jakaminen, yhdistäminen) → se tehdään virallisessa
  Lymow-sovelluksessa Bluetoothin yli.
- **Laiteohjelmiston virheissä** → toolkit raportoi, mitä leikkuri kertoo; se ei voi muuttaa laite-
  ohjelmiston käyttäytymistä.
