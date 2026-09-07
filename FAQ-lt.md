🌐 [🇬🇧 English](FAQ) · [🇳🇱 Nederlands](FAQ-nl) · [🇩🇪 Deutsch](FAQ-de) · [🇫🇷 Français](FAQ-fr) · [🇪🇸 Español](FAQ-es) · [🇩🇰 Dansk](FAQ-da) · [🇫🇮 Suomi](FAQ-fi) · [🇸🇪 Svenska](FAQ-sv) · [🇨🇿 Čeština](FAQ-cs) · [🇸🇰 Slovenčina](FAQ-sk) · [🇭🇺 Magyar](FAQ-hu) · [🇪🇪 Eesti](FAQ-et) · [🇱🇻 Latviešu](FAQ-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](FAQ-it) · [🇵🇹 Português](FAQ-pt)

# DUK

## Pagrindai

**Kas tai?**
Nemokamas papildomas valdymo skydelis Lymow One vejapjovei. Jį paleidžiate savo kompiuteryje; jis prisijungia
su jūsų Lymow paskyra ir valdo jūsų tikrą vejapjovę — be to, prideda tvarkaraštį, pjovimų istorijos
kalendorių, šviežumo žemėlapį, RTK ir radijo ryšio žemėlapius bei automatines saugos apsaugas.

**Ar jį sukūrė Lymow?**
Ne. Tai nepriklausomas bendruomenės projektas — **nesusijęs su Lymow, jos nepatvirtintas ir
nepalaikomas**. Neklauskite apie jį Lymow pagalbos tarnybos.

**Ar tai kainuoja?**
Ne. Jis nemokamas ir atvirojo kodo (GNU AGPL v3).

**Ar jis pakeičia oficialią programėlę?**
Ne — jis ją papildo. Žemėlapio kūrimas (zonų braižymas, skaidymas, sujungimas) vis dar atliekamas
oficialioje programėlėje. Visa kita čia paprastai patogiau.

**Ar dėl jo prarasiu garantiją?**
Su vejapjove jis bendrauja lygiai taip pat, kaip oficiali programėlė, naudodamas jūsų pačių paskyrą. Tačiau už
garantijos sąlygų ir vietos įstatymų laikymąsi atsakote jūs. Žr.
**[Sauga ir atsakomybės apribojimas](Safety-and-Disclaimer-lt)**.

---

### Ar galiu naudoti Toolkit savo kalba?

Taip. Nustatymai → **Kalba** siūlo 17 kalbų, o prisijungimo ekrane yra toks pat pasirinkimas.
Pasirinkimas išsaugomas serveryje, todėl jo laikosi kiekvienas įrenginys, kuriame atidaromas Toolkit. Wiki puslapiai,
kurie yra jūsų kalba, iš 📚 mygtuko atidaromi jūsų kalba; dar neišversti puslapiai
atidaromi anglų kalba. Žr. [Nustatymai](Settings-Tab#-language-).

## Naudojimas

**Ar mano kompiuteris turi likti įjungtas?**
**Taip, viskam, kas vyksta automatiškai.** Tvarkaraštis, saugos apsaugos, tikslumo ir ryšio žemėlapiai bei istorijos
įrašymas veikia jūsų kompiuteryje. **Naršyklės skirtuko atidaryti nereikia** — bet
programa turi veikti.

**Koks kompiuteris jam tinka geriausiai?**
Toks, kuris visada įjungtas ir tylus: Raspberry Pi, NAS arba Home Assistant. Stalinis kompiuteris puikiai
tinka, jei jo neužmigdote.

**Ar jis turi būti tame pačiame tinkle kaip vejapjovė?**
**Ne** — viskas vyksta per debesį. **Vienintelė** išimtis — nemokamas WiFi kameros
kelias. Įdiekite jį kitur, ir kamera visada naudos **4G / mobiliojo ryšio duomenis**. Žr.
**[Nuotolinio valdymo skirtukas](Remote-Tab-lt)**.

**Ar galiu paleisti jį dviejuose kompiuteriuose vienu metu?**
Nelabai — Lymow debesis leidžia **vieną prisijungimą vienai paskyrai**, todėl dvi kopijos (arba viena
kopija ir oficiali programėlė) paeiliui išmes viena kitą iš ryšio. Pasirinkite vieną.

**Ar jis veikia su keliomis vejapjovėmis?**
Taip. Pasirinkite vejapjovę antraštėje. Kiekvienos vejapjovės žemėlapis laikomas griežtai atskirai, kad komanda
niekada nepasiektų ne tos vejapjovės.

**Kurie regionai palaikomi?**
JAV, Europa, Sidnėjus ir Honkongas — pasirinkite tą, kuriam priklauso jūsų Lymow paskyra.

---

## Sauga ir valdymas

**Ar ji gali pjauti, kai manęs nėra?**
Taip — tam ir skirtas tvarkaraštis. Bet perskaitykite
**[Sauga ir atsakomybės apribojimas](Safety-and-Disclaimer-lt)**: robotas su besisukančiais peiliais be priežiūros —
tai jūsų sprendimas ir jūsų atsakomybė.

**Kas nutiks, jei pjovimo metu dings internetas?**
Vejapjovė pjaus toliau — ji autonominė. Sustoja tik Toolkit *priežiūra*: apsaugos
negali jos pristabdyti, o jūs jos nematote. Kai ryšys grįžta, Toolkit vėl prisijungia ir
surenka istoriją.

**Ar peiliai suksis, jei nuotolinio valdymo metu dings kameros vaizdas?**
Ne. Rankinis peilių sukimas Nuotolinio valdymo skirtuke leidžiamas tik **kol gaunamas tiesioginis kameros
vaizdas** — tai užtikrina pats Toolkit. Dingus vaizdui, peiliai sustoja. Įprastam
autonominiam pjovimui tai įtakos neturi.

**Ar jis gali sustabdyti vejapjovę, jei suprastėja GPS?**
Taip — tai **RTK tikslumo apsauga**, o atskira **ryšio apsauga** skirta tam atvejui, kai nutrūksta radijo
ryšys su bazine stotimi. Žr.
**[Saugos apsaugos](Safety-Guards-and-Auto-Recovery-lt)**.

---

## Funkcijos

**Kodėl peilių greitis rodomas kaip Eco/Standard/Power/Turbo, o ne rpm?**
Nes būtent tai vejapjovė iš tikrųjų priima — keturis lygius. Ankstesnės versijos siūlė rpm
skaičių, kurį vejapjovė apribodavo iki maksimumo, tad peiliai **visą laiką sukosi Turbo režimu**.
Rodyti pavadinimus yra sąžininga. *Išmatuotas* rpm yra
**[Išplėstiniai duomenys](Advanced-Data-Tab-lt)** diagnostikoje.

**Kodėl negaliu keisti pjovimo greičio pjovimo metu?**
Tam nėra debesies komandos — oficialioje programėlėje šis valdiklis veikia tik per Bluetooth. Pjovimo
greitis pritaikomas pjovimo **pradžioje**. Toolkit nerodo slankiklio, kuris nieko
nedarytų.

**Kodėl rašoma „tikslumas“ (precision), o ne „taiklumas“ (accuracy)?**
Nes tai skirtingi dalykai, o vejapjovės pateikiamas skaičius yra pirmasis. **Tikslumas**
yra tai, kaip tvirtai vejapjovė mano žinanti savo padėtį — tas ±0,02 m skaičius. **Taiklumas** yra tai, kiek
ta padėtis iš tikrųjų atitinka, kur mašina realiai yra. Galima būti itin tiksliam ir
visiškai klysti: užtikrinta pozicija, nukrypusi per metrą, yra tiksli, bet netaikli. Toolkit
mato tik pačios vejapjovės tikslumo įvertį, todėl taip jį ir vadina.

**Ar galiu skirtingose kiemo vietose nustatyti skirtingas apsaugas?**
Taip — abi, kiekvienai zonai ir kiekvienam koridoriui. Tikslumo ribos atviroje vietoje gali būti laisvesnės, o
prie kelio griežtesnės; ryšio apsaugai galima nurodyti nepaisyti silpno ryšio arba visai nepristabdyti
patvirtintoje LoRa „aklojoje zonoje“, kur vejapjovė puikiai orientuojasi pagal kamerą. Kur zonos persidengia,
laimi griežčiausias nustatymas. Žr. **[RTK ir ryšio žemėlapiai](RTK-and-Link-Heat-Maps-lt)**.

**Mano stotelė yra garaže ir vejapjovė neišvažiuoja. Ką nustatyti?**
Padidinkite **Praleisti prie stotelės** — yra ir tikslumo apsaugai, ir ryšio apsaugai, iki
15 m. Tame spindulyje apsaugos tyli, ir tai teisinga: pačios Lymow jungimasis prie stotelės ir išvažiavimas naudoja
kamerą, ne palydovinę fiksaciją.

**Atidariau nustatymų langą tik pažiūrėti, o dabar mano nustatymai pasikeitė.**
Vietoj „Atlikta“ naudokite **Atšaukti** — jis yra kiekviename nustatymų lange ir grąžina viską tiksliai
taip, kaip radote, įskaitant žemėlapio spalvas ir sluoksnių jungiklius. (Šie langai pakeitimus taiko iš karto, kad
tempiant atsinaujintų žemėlapio peržiūra — būtent todėl ir yra „Atšaukti“.)

**Kodėl zona Šviežumo rodinyje lieka raudona, nors ją nupjoviau?**
Šviežumas įskaito tik tas zonas, kurias **užbaigtas** pjovimas iš tikrųjų pranešė nupjovęs. Jis niekada
nespėlioja. Nutrauktas pjovimas neįskaitomas.

**Kodėl palydovinė nuotrauka pasislinkusi mano zonų atžvilgiu?**
Palydoviniai vaizdai paprastai pasislinkę per metrą kitą. Naudokite **🔓 Užrakinti / sulygiuoti vaizdą** ir vilkite
*nuotrauką* į vietą — **jūsų zonos niekada nejuda**. Sulygiavimas yra vienas nustatymas vienai vietai, bendras
visoms ten esančioms vejapjovėms, kiekvienai naršyklei ir kamerų mini žemėlapiams.

**Ar galiu per vieną pjovimą nupjauti zonas iš dviejų skirtingų žemėlapių?**
Taip — **Naudoti kelis žemėlapius**. Abu žemėlapiai turi turėti tą pačią stotelę ir RTK bazinę stotį. Oficiali programėlė
to apskritai nemoka.

**Ar galiu pervadinti zoną be Bluetooth?**
Taip, per debesį, o Toolkit nuskaito žemėlapį atgal ir patikrina, ar pakeitimas pritaikytas. Naujas pavadinimas
matomas ir oficialioje programėlėje.

**Ar palaikomas tik perimetro arba tik vidaus pjovimas?**
Pjovimo tvarka siūlo **Pirmiausia vidus**, **Pirmiausia perimetras** ir **Tik vidus**. Žr.
**[Pjovimo nustatymai](Cutting-Settings-Explained-lt)**.

**Ar galiu eksportuoti savo duomenis?**
Taip — RTK žurnalai eksportuojami į CSV/TXT, Įvykių žurnalas turi **📋 Kopijuoti**, o žemėlapio atsargines kopijas galima
atsisiųsti kaip `.zip` iš stalinio kompiuterio naršyklės.

---

### Kodėl mano WiFi kamera visada persijungia į 4G?

Beveik visada dėl **maršrutizatoriaus multicast nustatymų**. WiFi vaizdas keliauja tiesiai iš jūsų
telefono / kompiuterio į vejapjovę, o jie vienas kitą randa per multicast — tad jei maršrutizatorius jį blokuoja,
jie niekada nesusitinka ir kamera persijungia į 4G (kuris eina per debesį).

Įjunkite **abu** šiuos nustatymus: **multicast routing** (paprastai LAN → IPTV) ir **IGMP Snooping**
(paprastai Wireless → Professional). Išjungus IGMP Snooping, WiFi kamera nustoja veikti.

Kad priežastis būtent ši, galite atpažinti iš to, kad **neveikia ir oficialios Lymow programėlės WiFi kamera** — jai
reikia to paties. Išsamiau ir patikrintai veikiantis pavyzdys: **[Trikčių šalinimas](Troubleshooting-lt)**.

Nuo v2.1.8 Toolkit pirmiausia bando savo relę („WiFi per Toolkit“: Toolkit paima kameros vaizdą per jūsų namų
tinklą ir perduoda jį jums), tad net ir maršrutizatorius, blokuojantis multicast, paprastai vis tiek gauna
WiFi vaizdą — 4G lieka tik kraštutinė priemonė.

## Privatumas ir saugumas

**Kur keliauja mano prisijungimo duomenys?**
Į Lymow debesį, kaip ir naudojant oficialią programėlę. Jie saugomi **jūsų** kompiuteryje. Niekas
kitas jų negauna.

**Ar mano duomenys kur nors siunčiami?**
Jokios trečiųjų šalių analitikos, jokios telemetrijos projektui. Jūsų žemėlapis, istorija ir nustatymai lieka
Toolkit duomenų aplanke jūsų kompiuteryje.

**Ar nuotolinė nuoroda saugi?**
Ji atveria jūsų valdymo skydelį internetui, apsaugotą jūsų valdymo skydelio slaptažodžiu. Naudokite stiprų,
unikalų slaptažodį arba likite prie LAN / VPN prieigos. Ji išjungta, kol jos neįjungiate. Žr.
**[Nuotolinė prieiga](Remote-Access-and-Phone-lt)**.

**Kodėl Windows Defender žymi .exe failą?**
Klaidingas nepasirašyto diegimo failo aptikimas. Naudokite **`.msi`**. Išsamiau —
**[Diegimas „Windows“](Install-Windows-lt)**.

---

## Atnaujinimai ir pagalba

**Kaip atnaujinti?**
Iš naujo atsisiųskite iš [naujausio leidimo](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)
ir įdiekite ant viršaus. Jūsų duomenys išsaugomi. Žr. **[Atnaujinimas](Updating-lt)**.

**Kaip sužinoti, kas pasikeitė?**
**[Versijų istorija](Release-History)** — parašyta paprasta kalba.

**Kur gauti pagalbos?**
Klausimams — [Facebook grupė](https://www.facebook.com/share/g/1Jc7YfPStf/),
klaidoms — [problemų pranešimai](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose), o
saugumo problemoms — [privatus pranešimas](https://github.com/AppGuy77/lymow-toolkit-v2-beta/security/advisories/new).
Žr. **[Klaidų pranešimas](Reporting-Bugs-and-Security-lt)**.

**Ar galiu prisidėti arba paprašyti naujos funkcijos?**
Taip — sukurkite
[funkcijos užklausą](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).
Ypač vertingi realūs atsiliepimai apie **atkūrimą po gedimų**: koks klaidos kodas ir kas
nutiko.
