🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt)

# Jūsų vejapjovė Home Assistant sistemoje

Pavadinimą „Home Assistant“ čia dalijasi du skirtingi dalykai, todėl verta žinoti, kurio norite:

| | Kas tai yra |
|---|---|
| **[Programa (priedas)](Install-Home-Assistant-lt)** | Visas Toolkit valdymo skydelis, veikiantis jūsų Home Assistant įrenginyje. |
| **Šis puslapis** | Paskelbia jūsų vejapjovę **į** Home Assistant kaip įrenginį su elementais, kuriuos galite automatizuoti. |

Jie veikia kartu, ir kiekvieną galite naudoti atskirai. Šis puslapis skirtas antrajam.

---

## Ką gaunate

Įrenginys su maždaug **70 elementų**: akumuliatorius, būsena ir klaidos, RTK pozicija, tikslumas, palydovai ir korekcijos amžius, WiFi arba 4G su signalo stiprumu, pjovimo aukštis, peilių ir važiavimo greitis, sesijos plotas, laikas ir eiga, bendros viso naudojimo sumos, žemėlapių sąrašas, programinės aparatinės įrangos ir serijos numeriai.

**RTK fix** yra Toolkit sprendimas, o ne neapdorota žymė: vejapjovės pozicionavimo žymė, pakelta paties RTK imtuvo šviežiu rodmeniu, kai jis sako Fiksuota arba Float — ta pati reikšmė, kurią vertina tikslumo apsauga (v2.2.2). Neapdorota žymė tebėra pasiekiama kaip **Position quality**.

Du naudingiausi yra **Dabartinė zona** ir **Dabartinis koridorius**. Vejapjovė nė vieno iš jų nepraneša — Toolkit juos apskaičiuoja pagal jos padėtį jūsų žemėlapyje. Ten, kur zonos persidengia, Dabartinė zona yra ta, kuri šiuo metu pjaunama — zona, kurią vykstantis pjovimas pasirinko ir dar nebaigė — o ne bet kuris daugiakampis, kuriame vejapjovė atsitiktinai yra. Įsijungiantis **Stotelės koridoriuje** yra puikus garažo vartų paleidiklis, kur kas geresnis nei spėjimas vien iš būsenos.

Įjungus **valdymą** (pagal numatymą išjungta) pridedama: Į stotelę, Į stotelę ir atšaukti užduotį, Atšaukti užduotį, Pašalinti klaidą, Savitikra, WiFi/4G jungiklis, Šviesų jungiklis, Pjovimo aukščio valdiklis ir važiavimo mygtukai. **Gamyklinių nustatymų atkūrimas niekada neteikiamas.**

> Nuo v1.50.2 nebėra atskiro kameros elemento ar kameros jungiklio — tiesioginė kamera yra
> valdymo skydelio nuotolinio valdymo kortelėje (paties Toolkit Nuotolinio valdymo kortelė, įterpta žemiau). Jei turėjote seną
> kameros elementą, atnaujinimas jį už jus pašalina.

---

## Jums reikia MQTT brokerio

Home Assistant su tokiais įrenginiais bendrauja per MQTT, todėl jums reikia brokerio. Įprastas pasirinkimas yra programa **Mosquitto broker**, įdiegiama iš Home Assistant parduotuvės taip pat, kaip ir bet kuri kita programa. Įsidėmėkite jai nurodytą naudotojo vardą ir slaptažodį.

---

## Kaip nustatyti

Toolkit lange **Nustatymai → Home Assistant**.

1. Įjunkite **Skelbti į Home Assistant**.
2. Įveskite savo brokerio adresą, prievadą, naudotojo vardą ir slaptažodį.
3. Pasirinktinai pažymėkite **Leisti Home Assistant valdyti vejapjovę**. Palikite išjungtą, jei norite tik rodmenų — kai išjungta, mygtukai ir jungikliai iš viso neskelbiami.
4. Spauskite **Išsaugoti**.

Vien to pakanka, kad gautumėte įrenginį ir jo elementus: Home Assistant juos aptinka pati, ir jokio YAML rašyti nereikia.

### Leiskite Toolkit atlikti likusią dalį

To paties skydelio viršuje yra **Nustatyti Home Assistant**. Įklijuokite prieigos raktą, paspauskite mygtuką, ir jis:

- **įdiegs ir paleis Mosquitto brokerį** bei sukurs jo prisijungimą — aukščiau esančio žingsnio „Jums reikia MQTT brokerio“ jums iš viso nereikės
- pridės **MQTT integraciją** į Home Assistant
- priskirs vejapjovę sričiai **Veja**
- sukurs vejapjovei **valdymo skydelį**

Jis **pirmiausia patikrina, ką jau turite**, ir tai išvardija, tada atlieka tik tai, ko trūksta — todėl paspaudus jį dar kartą veikiančiame diegime tai užtrunka kelias sekundes. Kiekvienas žingsnis rodo **likusį laiką**, o darbas vyksta pačiame Toolkit: galite išeiti iš puslapio, perjungti korteles ar perkrauti, ir jis tęsis. Raspberry Pi pirmasis paleidimas užtrunka kelias minutes, beveik visą tą laiką diegiant brokerį.

**Kaip gauti raktą:** Home Assistant sistemoje spustelėkite savo naudotojo vardą šoninės juostos apačioje, atverkite kortelę **Security**, slinkite iki **Long-lived access tokens** ir spustelėkite **Create Token**. Nukopijuokite jį ir įklijuokite į Toolkit. Jis saugomas tik jūsų kompiuteryje.

**Adresą** galima palikti tuščią — tuomet naudojamas `homeassistant.local` per prievadą `8123`. Jei šis pavadinimas jūsų tinkle neatpažįstamas, įveskite IP adresą. Jums nereikia nustatyti, ar naudojamas HTTPS — Toolkit išbando abu ir palieka tą, kuris atsako.

Spauskite mygtuką dar kartą, kada tik norite. Jis **atnaujina** tai, kas jau yra, o ne kuria kopijas, todėl po atnaujinimo jį galima saugiai paleisti iš naujo — o jei turite kelias vejapjoves, kiekviena gauna savo valdymo skydelį, pavadintą pagal vejapjovę.

---

## Kokį valdymo skydelį jis sukuria

Jutikliai, valdikliai ir — viršuje — pati Toolkit **Nuotolinio valdymo kortelė**: tiesioginė kamera su vairalazde ant jos, telemetrija, svarbi vairuojant, šviesos ir tie patys pjovimo aukščio bei peilių valdikliai, kokius turite Toolkit. „Į stotelę“ ir „Atšaukti“ veikia vairuojant, o **Stop** išeina iš nuotolinio valdymo, o ne palieka vejapjovę jame.

> ### ⚠️ Peiliai ir kamera
> Kaip ir Toolkit, nuotolinis vairavimas atrakinamas tik kol atkeliauja tiesioginės kameros vaizdas,
> o peiliai patys sustoja, jei jis nutrūksta. Žr.
> **[Sauga ir atsakomybės apribojimas](Safety-and-Disclaimer-lt)**.

### Jei Home Assistant pasiekiate per HTTPS

Naršyklė nerodys `http` puslapio `https` puslapio viduje — to apeiti neįmanoma, ir jokio nustatymo, kuris tai pakeistų, nėra. Todėl kai jūsų Home Assistant skelbiama per `https` (DDNS pavadinimas, atvirkštinis tarpinis serveris, Nabu Casa), nuotolinio valdymo kortelė naudoja jūsų **prieigos iš išorės nuorodą**, kuri yra `https`. Toolkit tai išsiaiškina pats, paklausdamas Home Assistant, kaip ji pasiekiama.

Jei **Prieiga iš išorės** išjungta, nėra jokio `https` adreso, kurį būtų galima naudoti, todėl kortelė praleidžiama, o sąrankos ataskaita paaiškina kodėl. Visa kita — jutikliai, mygtukai, pjovimo aukštis — toliau veikia. Vėl įjunkite Prieigą iš išorės, ir kortelė sugrįš pati.

---

## Telefono pranešimai

Kai įjungta **Skelbti į Home Assistant**, Toolkit kiekvieną vejapjovės judesį siunčia kaip tiesioginį pranešimą į jūsų telefono Home Assistant programėlę: pradėjo pjauti, pasiekė pjovimui pasirinktą zoną ir pradėjo ją pjauti (zonos, per kurias ji pakeliui tik pravažiuoja, neskelbiamos), zona baigta, eigos gairės, pjovimas baigtas su suvestinėmis, grįžta į stotelę, vėl stotelėje, visiškai įkrauta, pristabdyta, klaidos su gedimo pavadinimu, įstrigo, pakelta, neprisijungusi — ir tai, ką padarė pats Toolkit (suplanuotas paleidimas, automatinis tęsimas, RTK arba ryšio sargo pauzė, į stotelę dėl senkančio akumuliatoriaus, saugos sustabdymas). Kiekviena žinutė įvardija vejapjovę, todėl parkui skaitoma „Johnny 5: vėl stotelėje, kraunasi (62%)“.

Jie eina per patį Home Assistant į kiekvieną telefoną su Home Assistant Companion programėle (priede prieigos rakto nereikia). **Nustatymai → Home Assistant → Telefono pranešimai** leidžia pasirinkti telefonus, įjungti ar išjungti keturias įvykių grupes, nustatyti eigos gaires ir visiško įkrovimo lygį bei paspausti **Siųsti bandomąjį pranešimą**, kad tiksliai matytumėte, ką Home Assistant atsakė.

**Kiekvienas pranešimas turi savo jungiklį** (v2.2.0). **Pasirinkti pranešimus…** atveria visą 66 žinučių, kurias Toolkit gali siųsti, sąrašą — po eilutę kiekvienai žinutei, ne tik keturias grupes — kiekviena su savo įjungimo jungikliu, tiksliu tekstu, kurį parodys telefonas, ir mygtuku **Bandyti**, kuris tą vieną žinutę tuoj pat išsiunčia į jūsų telefonus. Kiekvienai grupei „Visus įjungti“ / „Visus išjungti“, „Numatytieji“ ir paieškos laukelis; skaičius šalia mygtuko rodo, kiek jų įjungta. Tai vienas sąrašas visai paskyrai, saugomas Toolkit, todėl kiekvienoje naršyklėje matomas tas pats. Žinutė siunčiama tik tada, kai įjungti tiesioginiai pranešimai, įjungta jos grupė ir įjungtas jos pačios jungiklis; įvykio esybė vis tiek suveikia kiekvienam įvykiui. Žinutės, jų veiksmų mygtukai ir pavyzdiniai tekstai pateikiami Nustatymuose pasirinkta kalba. Mygtukai **Pristabdyti, Tęsti, Į stotelę, Atšaukti užduotį ir Pašalinti klaidą** yra pranešime ir naudoja tą patį komandų kelią kaip skydelio mygtukai, todėl jiems reikia **Leisti Home Assistant valdyti vejapjovę**. Kiekvienas įvykis taip pat sukelia Home Assistant **įvykio esybę** kiekvienai vejapjovei jūsų automatizacijoms ir garsiakalbių pranešimams.

Siunčiami ir pačios vejapjovės pranešimai — aptiktas lietus, įkrovimo sutrikimas, geotvoros užraktas, nauja programinė įranga, jos pačios suplanuotas startas, stotelėje dėl klaidos — kiekvienas su savo eilute sąraše, toje grupėje, kuriai priklauso.

Pranešimai nepriklauso nuo įvykių žurnalo: jie siunčiami net išjungus „Registruoti įvykius“.

---

## Pradėti iš naujo — Išvalyti duomenis

Šalia sąrankos yra **Išvalyti duomenis**. Jis pašalina viską, ką Toolkit įdėjo į Home Assistant — MQTT integraciją, šios vejapjovės valdymo skydelį (ir jos seną kameros elementą, jei jį dar turite), sritį Veja, jo sukurtą prisijungimą ir Mosquitto priedą — tada išvalo jūsų kompiuteryje išsaugotus brokerio nustatymus, adresą ir prieigos raktą. Jis pirmiausia paklausia ir tiksliai išvardija, ką pašalins.

Jūsų vejapjovė, jos žemėlapiai ir istorija niekada neliečiami, kaip ir niekas kitas Home Assistant sistemoje. Jei norite, kad būtų pašalintas ir valdymo skydelis, prieš tai prijunkite vejapjovę — jie pavadinti pagal konkrečią vejapjovę, todėl jį rasti galima tik tada, kai viena prijungta.

## Problemos?

**„Home Assistant already has an MQTT integration…“** — Home Assistant leidžia tik vieną MQTT integraciją, ir nė vienas jūsų vejapjovės elementas neatkeliavo per tą, kurią ji turi, todėl ji nukreipta į kitą brokerį. Pašalinkite ją per **Settings → Devices & Services → MQTT** ir paspauskite sąranką iš naujo. Jei ką tik įjungėte srautą, pirmiausia palaukite kelias sekundes ir bandykite dar kartą.

**Home Assistant nieko nerodo** — patikrinkite, ar **Skelbti į Home Assistant** įjungta ir ar skydelyje rašoma, kad prisijungta. Dažniausiai kalti brokerio adresas, naudotojo vardas ir slaptažodis.

**Trūksta mygtukų ir jungiklių** — **Leisti Home Assistant valdyti vejapjovę** išjungta. Kai išjungta, jie iš viso neskelbiami, todėl Home Assistant sistemoje nėra ko rasti.

**„Home Assistant rejected the token“** — prieigos raktai gali būti atšaukti ir kai kurių atkūrimų neišlieka. Sukurkite naują ir įklijuokite jį dar kartą.

**„Not connected. Check the address, port, username and password.“** — paprastai brokerio prisijungimas buvo ištrintas Home Assistant sistemoje. Paspauskite **Nustatyti Home Assistant** dar kartą: jis pastebi, kad prisijungimas nebeveikia, sukuria naują ir vėl prisijungia. Jūsų pačių brokeris niekada neliečiamas.

Daugiau **[Trikčių šalinimas](Troubleshooting-lt)**.
