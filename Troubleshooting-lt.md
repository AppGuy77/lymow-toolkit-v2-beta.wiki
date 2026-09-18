🌐 [🇬🇧 English](Troubleshooting) · [🇳🇱 Nederlands](Troubleshooting-nl) · [🇩🇪 Deutsch](Troubleshooting-de) · [🇫🇷 Français](Troubleshooting-fr) · [🇪🇸 Español](Troubleshooting-es) · [🇩🇰 Dansk](Troubleshooting-da) · [🇫🇮 Suomi](Troubleshooting-fi) · [🇸🇪 Svenska](Troubleshooting-sv) · [🇨🇿 Čeština](Troubleshooting-cs) · [🇸🇰 Slovenčina](Troubleshooting-sk) · [🇭🇺 Magyar](Troubleshooting-hu) · [🇪🇪 Eesti](Troubleshooting-et) · [🇱🇻 Latviešu](Troubleshooting-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](Troubleshooting-it) · [🇵🇹 Português](Troubleshooting-pt)

# Trikčių šalinimas

Pradėkite čia. Dauguma problemų patenka į vieną iš šių grupių.

---

## Žemėlapis atrodo neteisingai arba jame nėra mano vejapjovės

**Iki v1.49.1**, jei pačios vejapjovės žemėlapis dar nebuvo atkeliavęs, Toolkit galėjo nupiešti **anksčiau
jūsų išsaugotą atsarginę kopiją** — kartais kelių mėnesių senumo — niekaip to nepažymėjęs. Dabar taip nebedaro:
atsarginės kopijos naudojamos tik atkūrimui. Jei žemėlapio parodyti negalima, Toolkit dabar pasako kodėl
(vejapjovė miega, jungiamasi iš naujo, kita programėlė laiko jūsų paskyros debesies ryšį arba baigėsi prisijungimo galiojimas),
o kai rodo kopiją iš jūsų Lymow paskyros, nurodo, kokio senumo ta kopija.

**Trūkstama vejapjovės piktograma** šiaip teisingame žemėlapyje buvo atskira klaida, taip pat pataisyta v1.49.1:
vejapjovė, stovinti savo žemėlapio pradžios taške, pateikdavo savo poziciją taip, kad žemėlapis ją atmesdavo. Jei piktogramos
vis dar nėra po atnaujinimo, žemėlapis dabar praneš, kad pozicija nebuvo pateikta — kai kurios
vejapjovės ją pateikia tik pjaudamos.

## „Refresh Token has expired“ / Toolkit atrodo prijungtas, bet niekas neveikia

Baigėsi jūsų Lymow prisijungimo galiojimas. Lymow debesis kiekvienam prisijungimui suteikia maždaug mėnesio galiojimą, ir
niekas čia negali jo pratęsti.

**Nuo v1.49** Toolkit tai pasako ir pats parodo prisijungimo ekraną su jau įrašytu jūsų el. paštu ir
regionu — prisijunkite ir viskas. Ten pat pažymėkite **Likti prisijungus**, ir jis
daugiau neklaus ([kaip tai apsaugota](First-Run-and-Sign-In-lt)).

**v1.48.2 ir ankstesnėse versijose** jis neturėjo kaip jums to pasakyti: vejapjovių sąrašas neįsikeldavo, mygtukai nieko nedarydavo,
o sprendimas buvo **Atsijungti** (viršuje dešinėje) ir prisijungti iš naujo — vienintelis veiksmas, kuris išvalydavo išsaugotą
prisijungimą.

Vejapjovėje niekas nepasikeičia, o jūsų išsaugota nuoroda prieigai iš išorės toliau veikia, todėl galite prisijungti
iš bet kur.

## 🌐 Visai negaliu atidaryti valdymo skydelio

**1. Ar jis tikrai veikia?**

| Platforma | Patikrinimas |
|---|---|
| Windows | `Get-Service LymowToolkit` programoje PowerShell — arba naudokite **Lymow Tray** piktogramą |
| Linux | `sudo systemctl status lymow` |
| macOS | ar `./lymow` Terminal langas vis dar atidarytas? |
| Docker | `docker compose ps` ir `docker compose logs --tail 50` |
| Home Assistant | priedo puslapyje turi būti parašyta **Started** |

**2. Ar pats kompiuteris jį pasiekia?**

```bash
curl -v http://localhost:8787
```

- **Veikia vietoje, bet ne iš kitų įrenginių** → užkarda arba neteisingas IP → žr. skyrių žemiau.
- **Neveikia ir vietoje** → patikrinkite žurnalus:
  - Windows: `C:\ProgramData\Lymow\logs\service.log`
  - Linux: `sudo journalctl -u lymow -n 50`
  - Docker / HA: `docker compose logs --tail 50` / priedo **Log** kortelė
  - Ieškokite eilutės `Uvicorn running on http://0.0.0.0:8787` — jei jos nėra, programa taip ir
    nepasileido, o klaida virš jos paaiškina kodėl.

**3. Naudojate Docker ir veikia per `localhost`, bet iš telefono ryšys atmetamas?**
Beveik tikrai naudojate ne tą compose failą. Linux/NAS/Pi naudoja `docker-compose.yml`;
macOS/Windows Docker Desktop naudoja `docker-compose.desktop.yml`. Žr.
**[Diegimas su Docker](Install-Docker-lt)**.

---

## 📱 Kompiuteryje veikia, iš telefono — ne

1. **Teisingas adresas?** Naudokite kompiuterio **LAN IP**, o ne `localhost`:
   `ipconfig` (Windows) · `hostname -I` (Linux) · System Settings → Wi-Fi → Details (macOS).
2. **Tas pats Wi-Fi?** Telefonai mėgsta tyliai persijungti į mobilųjį ryšį arba į svečių tinklą, kuris
   atskirtas nuo likusio vietinio tinklo.
3. **Užkarda** — dažniausias kaltininkas:
   - **Linux:** `sudo ufw status verbose`; jei 8787 neleidžiamas:
     `sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload`
   - **Windows:** patvirtinkite Docker/Windows užklausą arba administratoriaus teisėmis paleistame PowerShell įvykdykite:
     `New-NetFirewallRule -DisplayName "Lymow 8787" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 8788`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8788`
     (`.msi` diegimo programa šias taisykles prideda už jus — jei jas pašalinote, šios komandos jas grąžina.
     8788 perduoda WiFi kameros vaizdą naršyklėms kituose jūsų tinklo kompiuteriuose.)
   - **macOS:** System Settings → Network → Firewall → leiskite įeinančius ryšius.

---

## 🔑 Prisijungimo problemos

**Mano vejapjovė nerodoma sąraše.**
Devyniais atvejais iš dešimties kaltas **neteisingas regionas**. Antraštėje spauskite **Atsijungti**, tada prisijunkite
iš naujo pasirinkę **US**, **Europa**, **Sidnėjus** arba **Honkongas** — tą, kuriame buvo sukurta jūsų Lymow
paskyra.

**Prisijungimas su „Google“ arba Apple neužsibaigia.**
- Žiūrite iš **telefono ar kito kompiuterio**? Prisijungimo naršyklė veikia **Toolkit
  kompiuteryje**, todėl jūsų telefono slaptažodžių tvarkyklė negali automatiškai užpildyti laukų — įveskite slaptažodį vieną kartą.
- **Apple iš telefono ar kito kompiuterio:** naudokite savo Apple paskyros el. pašto adresą ir slaptažodį bei
  6 skaitmenų kodą. Apple parinktis **Prisijungti su iPhone** siūloma tik tada, kai prisijungiate
  pačiame Toolkit kompiuteryje.
- Tai, kad prisijungimo langas **užsidaro pats**, yra normalu. Grįžkite į Toolkit kortelę; dažniausiai
  jau būnate prisijungę.
- **Linux serveryje be ekrano** prisijungimui naudojamas vietinis Chromium. Jei jo nepavyko įdiegti,
  vietoj to naudokite **el. paštą / slaptažodį** — jam nieko iš to nereikia.
- Žr. **[Pirmas paleidimas ir prisijungimas](First-Run-and-Sign-In-lt)**.

**Pamiršau valdymo skydelio slaptažodį.**
Užrakinimo ekrane spauskite **Pamiršote slaptažodį?**. Tai išvalo slaptažodį, kad galėtumėte nustatyti naują, o saugumo
sumetimais kartu atjungia Toolkit nuo jūsų Lymow paskyros — kad niekas negalėtų pasiekti jūsų vejapjovės vien
su nauju slaptažodžiu. Po to prie Lymow prisijungiate iš naujo; jūsų žemėlapiai, atsarginės kopijos ir nustatymai išlieka.

Kol vėl neprisijungsite prie Lymow, suplanuoti pjovimai ir saugos apsaugos yra sustabdyti.

---

## 🔌 „Another app is using this account“ / ryšys nuolat nutrūksta

**Lymow debesis leidžia vieną ryšį vienai paskyrai.** Jei tuo pačiu metu prisijungusi oficiali telefono programėlė, antra
Toolkit kopija (tarkime, NAS *ir* Home Assistant priedas) arba kita integracija, jos paeiliui
išmeta viena kitą iš ryšio.

Toolkit tai aptinka ir tvarkosi ramiai — praneša apie tai antraštėje, atsitraukia
užuot kovojęs dėl ryšio ir kiekvieną nutrūkimą įrašo į **Įvykių žurnalą**. Komandos,
tokios kaip šviesos jungiklis, trumpą nutrūkimą pralaukia, o ne nepavyksta.

**Sprendimas:** paleiskite **vieną** Toolkit kopiją ir uždarykite oficialią Lymow programėlę, kai jos
aktyviai nenaudojate.

Antraštė taip pat atskiria **„iš naujo jungiamasi…“** nuo sveiko, tiesiog ramaus ryšio, todėl galite
skirti tikrą problemą nuo tylios pauzės.

---

## 🎯 Zona pjaunama ne tuo raštu ar ne tais nustatymais

Iki v1.50.3 pjovimo paleidimas galėjo tyliai ištrinti dalį zonos nustatymų, saugomų
vejapjovėje (vejapjovė pakeičia visus zonos nustatymus iš karto, o Toolkit įrašydavo tik dalį) —
zona su individualiu kampu būdavo pjaunama bendruoju raštu. v1.50.3 pataiso įrašymą, bet jau
ištrinti zonos nustatymai lieka ištrinti, kol nebus įrašyti iš naujo: **atidarykite tos zonos nustatymus ir
vieną kartą paspauskite Išsaugoti**. Tada įvykių žurnale matysite „Zone settings sent“ ir „Zone settings confirmed on
the mower“ su viskuo, ką zona iš tikrųjų naudos.

## 📷 Kamera nepasileidžia

1. **Ar vejapjovė pabudusi?** Stotelėje mieganti vejapjovė negali maitinti kameros. Pažadinkite ją ir pabandykite
   vejapjovei esant **ne stotelėje**.
2. **Wi-Fi ar 4G.** Nemokamas Wi-Fi kameros kelias veikia tik tada, kai **Toolkit yra tame pačiame
   tinkle kaip ir vejapjovė**. Įdiegus kitur, kamera visada naudoja **4G — mobiliuosius duomenis**.
   Būsenos eilutė parodo, kurį iš jų naudojate.

2b. **JŪSŲ MARŠRUTIZATORIUS TURI LEISTI MULTICAST.** Tai pati dažniausia priežastis, kodėl „Wi-Fi kamera
   niekada neprisijungia, visada persijungia į 4G“ — ir tai atrodo lygiai kaip sugedusi kamera, tiek Toolkit,
   **tiek** oficialioje Lymow programėlėje. Wi-Fi kamera yra **tiesioginis ryšys tarp jūsų
   telefono / kompiuterio ir vejapjovės**, o jie vienas kitą suranda naudodami **multicast** (mDNS). Jei jūsų maršrutizatorius
   blokuoja arba riboja multicast tarp belaidžių įrenginių, jie niekada nesusitiks, todėl vaizdas taip ir
   nepasirodys. Patikrinkite šiuos savo maršrutizatoriaus nustatymus (pavadinimai skiriasi pagal gamintoją):

   | Nustatymas | Reikšmė |
   |---|---|
   | **Enable multicast routing** (LAN → IPTV) | **Enable** |
   | **IGMP Snooping** (Wireless → Professional) | **Enable** |
   | Default IGMP version | IGMP v3 |
   | Enable Fast Leave | Enable |

   Veikiantis pavyzdys (Asus/Asuswrt-Merlin): *multicast routing = Enable, IGMP Snooping = Enable,
   IGMP v3, Fast Leave = Enable, UDP Proxy = 0*. **IGMP Snooping IŠJUNGIMAS sugadina Wi-Fi
   kamerą** — jis turi būti ĮJUNGTAS kartu su multicast routing.

   Taip pat įsitikinkite, kad vejapjovė ir jūsų telefonas / kompiuteris yra **tame pačiame tinkle** — ne svečių ar IoT
   tinkle, kurį dauguma maršrutizatorių sąmoningai atskiria nuo visko kito.

   Kai taip nutinka, nei su vejapjove, nei su Toolkit nieko blogo: **4G toliau veikia**, nes
   eina per debesį, o ne per jūsų tinklą.

2c. **SILPNAS Wi-Fi signalas yra kita problema.** Jei Toolkit rodo *„WiFi signalas per silpnas vaizdui“*
   su rodmeniu **-75 dBm** ar mažiau, joks maršrutizatoriaus nustatymas nepadės — pačios vejapjovės
   Wi-Fi per silpnas, kad iš tos vietos perduotų vaizdo srautą. Pastatykite vejapjovę arčiau, pridėkite
   prieigos tašką / stiprintuvą prie vejos arba naudokite 4G kamerai. (Telemetrija ir komandos yra
   mažytės ir per silpną ryšį veikia dar ilgai po to, kai vaizdas nutrūksta.)
3. **Priverstinis pasirinkimas.** Valdiklis **Kameros ryšys** (Auto / Wi-Fi / 4G) leidžia pasirinkti. Jei jūsų
   vejapjovė visada veikia tik per mobilųjį ryšį, nustatykite **4G**. Pasirinkimas galioja kiekvienai vejapjovei
   atskirai ir yra bendras Nuotolinio valdymo skirtukui, Apžvalgos kamerai ir tinkleliui, kiekviename įrenginyje,
   iš kurio prisijungiate.
3b. **Atmestas vaizdas pasako, kodėl.** Kai Toolkit nerodo WiFi vaizdo, būsena įvardija priežastį — pavyzdžiui,
   kad vejapjovė dar nepranešė savo adreso, o debesies įrašas apie ją yra kitos vejapjovės adresas — ir bando iš
   naujo savaime, kai tik vejapjovė atsako. Bendras patarimas „tas pats tinklas / multicast“ rodomas tik tada,
   kai niekas apskritai neatsakė.
3c. **„Per Toolkit“ yra relė** (v2.1.8). Būnant ne namuose, per Home Assistant ar Nabu Casa arba kai
   tiesioginis ryšys neužsimezgė, Toolkit paima kameros vaizdą per jūsų namų tinklą ir perduoda jį jums.
   Jei būsenoje rašoma *„WiFi per Toolkit atmestas: …“*, žodžiai po dvitaškio yra paties Toolkit nurodyta
   priežastis — pavyzdžiui, kad duomenų diskas pilnas (Toolkit nurodo, kiek jame liko laisvos vietos). iPhone
   rodomas užrašas **„Palieskite, kad įjungtumėte tiesioginį vaizdą“** reiškia, kad pats telefonas užblokavo
   automatinį paleidimą (mažos galios režimas): palieskite jį. Windows kompiuteris paprastame `http://` puslapyje
   groja relę per WebRTC pro Toolkit kompiuterio 8788 prievadą; *„nepasiekė Toolkit kompiuterio vaizdo
   prievado“* reiškia, kad tas prievadas užblokuotas Toolkit kompiuterio užkardoje (Windows diegimo programa
   jį atidaro; Docker Desktop reikia `8788` susiejimų iš compose failo).
4. **Per 4G ji vieną kartą pati bando iš naujo**, o tada aiškiai pasako, kad nepavyko paleisti, užuot
   sukusis be galo. Srautas, nutrūkęs transliacijos metu, praneša **„connection lost“**.
5. **macOS ir Linux sistemose iki v1.44.0 Wi-Fi kamera apskritai neveikė.** Reikalingas komponentas
   (ffmpeg) nebuvo įdiegtas, todėl kiekvieną seansą tyliai persijungdavo į **4G — mobiliuosius duomenis**.
   Atnaujinimas tai pataiso — o nuo v1.50.2 ffmpeg išvis nebenaudojamas: Wi-Fi kamera veikia su
   daug mažesniu pagalbiniu komponentu (go2rtc), kurį diegimo programa nustato už jus ir praneša, jei negali.
6. **macOS sistemoje diekite su `sudo`.** Be jo Toolkit veikia kaip paprasta foninė programa,
   o macOS tokioms neleidžia pasiekti jūsų tinklo įrenginių — kamera nepasileidžia su klaida
   **„No route to host“**, nors vejapjovė pasiekiama. Žr.
   **[Diegimas macOS sistemoje](Install-macOS-lt)**.

Nuo v1.44.0 Toolkit pasako, *kodėl* kamera nepasileido, užuot visada kaltinęs Wi-Fi — trūkstamas
komponentas, nepasiekiama vejapjovė ir atmestas srautas dabar aprašomi skirtingai.

Žr. **[Nuotolinio valdymo kortelė](Remote-Tab-lt)**.

---

## 🌍 QR kodas rodo tik mano vietinį IP adresą

Telefono ekrane rodoma `http://192.168.x.x:8787`, o nuoroda prieigai iš išorės taip ir nepasirodo.

Nuorodai prieigai iš išorės reikia mažos pagalbinės programos. Ji įtraukta Windows, Docker ir Home Assistant versijose,
o diegiant **Linux arba macOS** sistemoje — atsisiunčiama, todėl jei tas atsisiuntimas nepasibaigė, prieiga iš išorės
niekaip negalėjo pasileisti. Iki **v1.46.3** apie tai niekas nepranešdavo, todėl ir atrodė, kad
nuoroda tiesiog lėtai kuriama.

**Atnaujinkite į v1.46.3 ar naujesnę.** Toolkit pats įdiegia pagalbinę programą paleidimo metu ir kaskart, kai
vėl įjungiate prieigą iš išorės, patikrina, ar ji veikia, prieš ją naudodamas, o telefono ekranas dabar praneša,
ar ji atsisiunčiama, arba kodėl negali pasileisti. Rankomis diegti nieko nereikia.

Verta patikrinti dar du dalykus: kad nuoroda būtų sukurta, turite būti **prisijungę prie savo Lymow paskyros**, o
jungiklis **Prieiga iš išorės** (šalia QR mygtuko) turi būti įjungtas. Išsamiau —
**[Nuotolinė prieiga ir telefonas](Remote-Access-and-Phone-lt)**.

---

## 🔁 Išorinės prieigos žymė nuolat šokinėja tarp „Pradedama“ ir „Paslauga neveikia“

Žymė šalia jungiklio **Išorinė prieiga** kas kelias sekundes šokinėja tarp ⌛ Pradedama ir ❌ Paslauga neveikia — o mower-xxxx adresas jūsų telefone vis tiek atsidaro.

Iki **v2.5.1-beta** relė saugojo tik vieną raktą vienai Lymow paskyrai. Kai prie tos pačios paskyros buvo prisijungę du Toolkit — Home Assistant priedas ir kompiuteris, arba naujas kompiuteris, kol senasis dar veikia — kiekvienas maždaug kas 30 sekundžių išmesdavo kitą iš relės, o jūsų adresas toliau veikė iš to, kuris tuo metu jį laikė. Mirksintis Toolkit buvo tas, kurį atmesdavo.

**Atnaujinkite į v2.5.1-beta arba naujesnę.** Dabar abu Toolkit lieka užregistruoti, o žymė pasako, kas iš tikrųjų vyksta: „**Relė atmetė raktą — registruojama iš naujo**“ per maždaug 30 sekundžių susitvarko pati; „**Adresą naudoja kitas šios paskyros Toolkit**“ reiškia, kad jūsų adresą laiko kitas Toolkit (vienu metu jį laikyti gali tik vienas, o šis tikrina iš naujo kas 30 sekundžių); „**Relė nepasiekiama**“ reiškia, kad šis kompiuteris šiuo metu nepasiekia relės serverio. Jei norėjote naudoti tik vieną Toolkit, atsijunkite nuo to, kurio nebenaudojate, arba jį pašalinkite. Visa informacija: **[Nuotolinė prieiga ir telefonas](Remote-Access-and-Phone-lt)**.

---

## 🗓️ Suplanuotas pjovimas neįvyko

Pagal tikimybę:

1. **Toolkit neveikė** — kompiuteris išjungtas, užmigęs, tarnyba sustabdyta, konteineris neveikia.
   Tvarkaraščiai vykdomi iš *jūsų kompiuterio*. Tai priežastis numeris vienas.
2. **Laiko juosta** — **Nustatymai → Laiko juosta** (atskiras skyrius nuo v1.45.0); tvarkaraščiai vykdomi
   tuo vietos laiku, o ne naršyklės ar Toolkit talpinančio kompiuterio laiko juosta.
3. **Vejapjovė negalėjo pradėti** — stotelėje su gedimu, išsikrovęs akumuliatorius arba lyja, o „pjauti lyjant“
   išjungta.
4. **Susieta tos pačios dienos užduotis** vis dar laukė, kol baigsis ankstesnis pjovimas.
5. **Ryšio konfliktas** — žr. skyrių aukščiau.

**Įvykių žurnalas** kortelėje **[Išplėstiniai duomenys](Advanced-Data-Tab-lt)** pasako, kuri iš jų.

---

## 🌱 Šviežumas / Kalendorius atrodo neteisingai arba veikia lėtai

**Pirmą kartą atidarius užtrunka.** Jis puslapis po puslapio skaito jūsų **tikrą** pjovimų istoriją iš Lymow
debesies. Pradeda ją rinkti vos prisijungus, o vėliau saugo talpykloje. Paliekant Toolkit
veikti, duomenys lieka paruošti.

**Zona, kurią nupjoviau, vis dar raudona.** Šviežumas įskaito tik tas zonas, kurias **užbaigtas** pjovimas iš tikrųjų
pranešė nupjovęs — jis niekada nespėlioja. Nutrauktas pjovimas arba pjovimas, kuris nepateikė zonų sąrašo,
nieko nenuspalvina. Tai sąmoninga: per optimistiška žalia yra blogiau nei pasenusi raudona.

**Viskas žalia / viskas raudona.** Patikrinkite dienų ribas
**[Nustatymuose](Settings-Tab-lt)** ir pabandykite perjungti **Išplėstinis** (kuris įtraukia kiekvieną paskyros
vejapjovę). Jei vis tiek aiškiai neteisinga, verta apie tai
[pranešti](Reporting-Bugs-and-Security-lt).

---

## 🖌️ Nupjauto ploto žymėjimas atrodo neteisingai

- **Beveik nieko nenuspalvinta, nors pažanga rodo 50–60 %?** Tai buvo klaida, pataisyta
  **v1.45.1** — [atnaujinkite](Updating-lt). Iki tol Toolkit vejapjovės ataskaitą piešdavo kaip ploną
  taškų pėdsaką, o ne kaip jos aprašomus plotus, todėl užsipildydavo tik siauros juostos, o atvira
  veja atrodydavo nepaliesta.
- **Žymėjimas atrodo daug plonesnis nei anksčiau?** Tai sąmoninga, nuo **v1.45.2**. Anksčiau jis buvo
  piešiamas maždaug keturis kartus per platus — apie 1,7 m pločio juosta vejapjovei, kuri pjauna 16 colių — ir tai
  paslėpdavo tarpus. Dabar piešiama tikru vejapjovės pjovimo pločiu, todėl praleistos juostos ir persidengimai matomi
  sąžiningai. Pats užpildytas nupjautas plotas nepasikeitė — jis ateina tiesiai iš vejapjovės.
- **Visur žalia, išskyrus kelis lopinėlius zonos viduje?** Tie lopinėliai teisingi — vejapjovė
  praneša vietas, kurias turėjo praleisti (kliūtys, nepasiekiamas gruntas), o Toolkit jas rodo,
  užuot apsimetęs, kad zona ištisai nupjauta.
- **Užbaigta zona dabar rodo tarpus ten, kur anksčiau būdavo ištisai žalia?** Tai sąmoninga, nuo
  **v1.48.2**. Anksčiau užbaigus zoną užsipildydavo visa jos forma, o tai uždažydavo ir žemę, kurios
  vejapjovė iš tikrųjų niekada nepasiekė. Dabar žemėlapis rodo tik tai, ką vejapjovė pranešė nupjovusi, todėl
  užbaigta zona gali atrodyti dėmėta — o kur taip yra, dėmėta ir veja.
- Jis rodo **dabartinį pjovimo seansą** ir **automatiškai išsivalo prasidėjus naujam pjovimui** —
  iš Toolkit, oficialios programėlės ar pagal tvarkaraštį.
- Mygtukas **🗑️** ištrina jį visam laikui, kol vėl pjausite; tas ištrynimas išlieka ir po paleidimo iš naujo.
- Išjungus jungiklį **Nupjauta**, jis tik **paslepiamas** — įrašymas tęsiasi.
- Žymima tik ten, kur vejapjovė iš tikrųjų pjauna, todėl koridoriai rodomi mėlynai, o draudžiamos zonos
  lieka tuščios. Tai teisinga, ne klaida.

---

## ⏸️ Vejapjovė nuolat pristabdoma (arba niekada nepristabdoma)

**Ji nuolat pristabdoma vienoje vietoje.** Ta vieta jums sako kažką tikro — patikrinkite ją
**[Ryšio ir tikslumo žemėlapiuose](RTK-and-Link-Heat-Maps-lt)**. Jei vejapjovė ten iš tikrųjų gerai orientuojasi
pagal kamerą, tai zonai ar koridoriui nustatykite **Tik visiškai nutrūkus** arba **Čia niekada
nepristabdyti** (ryšio apsauga) arba suteikite laisvesnę tikslumo ribą. Nustatykite tai *tai vietai*, o ne globaliai.

**Ji pristabdoma vos prasidėjus pjovimui, net nustačius „Praleisti prie stotelės“.** Pataisyta v1.41. Dvi
atskiros klaidos: nustatymas prie stotelės niekada nebuvo taikomas, o tikslumo apsaugos reikšmė niekada nebuvo
išsaugoma, todėl po kiekvieno pakartotinio prisijungimo ir paleidimo iš naujo grįždavo į 0. Atnaujinkite, tada patikrinkite, ar reikšmė išlieka
po paleidimo iš naujo.

**Ji neišvažiuoja iš stotelės.** Jei stotelė stovi garaže, daržinėje ar visai prie namo sienos,
ir pozicija, ir radijo ryšys būtent ten yra prasti. Padidinkite **Praleisti prie stotelės** — abi apsaugos turi
tokį nustatymą, iki 100 m.

**Praėjus kelioms sekundėms po išvažiavimo iš stotelės ji sustojo su „Tik GPS“ ekrane, o oficiali programėlė rodė Fiksuota.** Iki v2.2.2 tikslumo apsauga vertino tik vejapjovės pozicionavimo žymę, o ši žymė po kiekvieno išvažiavimo 5–30 sekundžių rodo Tik GPS, nors RTK imtuvas lieka Fiksuota centimetrų tikslumu. Nuo v2.2.2 sprendimas priimamas pagal abu rodmenis, todėl atnaujinkite. Jei tai kartojasi, atidarykite RTK žurnalus: eilutė su **Poz. kokybė** 1 ir **RTK** 2 yra būtent tas įdubimas, už kurį laidavo imtuvas; eilutė su **Fiksacija** 0 arba 1 ir **RTK** 0 yra tikras fiksacijos praradimas toje vietoje.

**Nustačiau laisvą ribą, o ji vis tiek pristabdoma.** Versijose iki v1.39 labai prastas rodmuo priversdavo
Toolkit įvertinti didžiąją dalį sklypo iš karto ir taikyti griežčiausią bet kur rastą ribą, todėl
tai vietai nustatyta laisva riba niekada negalėjo įsigalioti. Atnaujinkite. Taip pat patikrinkite, ar niekas, kas *persidengia*
su ta vieta, neturi griežtesnio nustatymo — griežčiausias visada laimi.

**Ji niekada nepristabdoma.** Įsitikinkite, kad ⚙️ lange įjungtas pagrindinis apsaugos jungiklis ir kad Toolkit
iš tikrųjų veikia — apsaugos veikia tik tol, kol veikia jis.

**Atsitiktiniai pristabdymai, abu RTK sargai išjungti, nieko iš oficialios programėlės, Tęsti visada veikia.** Tai buvo pasipriešinimo taisyklė. Vejapjovė praneša „įstrigo – laisvinasi“ kaskart, kai pavažiuoja atgal ir pasisuka, kad kažką apvažiuotų, ir kiekviena versija iki v2.2.3 ją pristabdydavo tą pačią akimirką, kai ši būsena atsirasdavo — nutraukdama manevrą, kurį vejapjovė būtų užbaigusi pati — ir, išjungus automatinį tęsimą, ji likdavo pristabdyta be gedimo kodo (taigi be programėlės pranešimo). Vietos su prastu RTK viską pablogina: ten vejapjovė labiau nukrypsta ir slysta. Nuo v2.2.3 taisyklė pirmiausia suteikia vejapjovei **30 sekundžių** išsilaisvinti pačiai, kaip daro oficiali programėlė. Atnaujinkite ir atidarykite įvykių žurnalą: kiekviena eilutė **Pjovimas pristabdytas** dabar pasako, **kas pristabdė** — Toolkit (ir kuri taisyklė, sargas ar mygtukas) arba „Toolkit nenurodė“, o tai reiškia, kad vejapjovė pristabdė pati arba tai padarė kita programėlė. Ši eilutė yra pirmas dalykas, kurį reikia perskaityti esant bet kokiam netikėtam pristabdymui.

## 🎮 Nuotolinis valdymas nutraukė mano pjovimą

Pataisyta v1.41. Anksčiau išėjus iš rankinio valdymo pjovimas būdavo atšaukiamas, o jo pažanga prarandama. Dabar
pjovimas **pristabdomas**, todėl spaudžiate **Tęsti** ir jis tęsiamas.

Nuo v2.2.3 šis pristabdymas įvyksta tik tada, kai vejapjovė tikrai buvo valdoma nuotoliniu būdu. Home Assistant veiksmai sustabdyti, parkuoti ir atšaukti dėl viso pikto taip pat išveda vejapjovę iš nuotolinio valdymo režimo, o iki v2.2.3 šis žingsnis pristabdydavo vejapjovę, kuri tiesiog pjovė. Įvykių žurnale rašoma arba **Nuotolinis valdymas paliktas — pjovimas pristabdytas**, arba **Nuotolinis valdymas paliktas — pjovimas nebuvo pristabdytas**.

## 🔒 „Update check failed — certificate verify failed“

Pataisyta **v1.48.2**. Jei naudojate ankstesnę versiją, vieną kartą teks atnaujinti rankiniu būdu (atsisiųskite
diegimo programą iš [naujausio leidimo](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest));
po to atnaujinimai programoje veiks įprastai.

Toolkit galėjo prisijungti, rodyti jūsų vejapjovę ir puikiai veikti, bet nesugebėti patikrinti ar įdiegti
atnaujinimų dėl sertifikato klaidos — o jo paties pranešimas nenaudingai siūlė, kad kalta antivirusinė ar tarpinis
serveris. Dažniausiai kaltas nebuvo nė vienas. Skirtingos Toolkit dalys interneto sertifikatus tikrino
pagal skirtingus sąrašus, o atnaujinimus tvarkanti dalis naudojo tą, kuris kai kuriuose įrenginiuose yra tuščias.
Dabar kiekvienas ryšys naudoja tą patį patikrintą sąrašą, **pridėtą prie to, kuo jūsų kompiuteris jau
pasitiki**, todėl niekas, kas veikė anksčiau, nenustoja veikti.

Jei jūsų darbovietė ar antivirusinė iš tikrųjų tikrina saugius ryšius, jos sertifikato nėra
niekieno standartiniame sąraše. Išsaugokite tą sertifikatą į failą ir nustatykite **`LYMOW_CA_BUNDLE`** į jo kelią:

- **Windows:** `setx /M LYMOW_CA_BUNDLE "C:\ProgramData\Lymow\corporate-root.pem"`, tada paleiskite
  Lymow tarnybą iš naujo.
- **Linux/macOS:** pridėkite `LYMOW_CA_BUNDLE=/path/to/root.pem` į tarnybos aplinką ir paleiskite ją iš naujo.
- **Docker:** `-e LYMOW_CA_BUNDLE=/data/root.pem`, o failas turi būti jūsų prijungtame `./data` kataloge.

Jei failo nepavyksta perskaityti, Toolkit apie tai praneša, o ne tyliai jį ignoruoja.

---

## ⚙️ Nustatymas neišsisaugo

- **Žemėlapio nustatymams reikia laukiančios vejapjovės.** Pjovimo kampas, juostų tarpas, pjovimo tvarka, perimetro ratai ir
  panašūs nustatymai įrašomi į žemėlapį, o vejapjovė tuo metu neturi pjauti.
- **Patikrinkite zonų taisyklę.** Nieko nepasirinkta = **bendrieji**. Pasirinktos zonos = tik reikšmės,
  kurios skiriasi nuo bendrųjų, tampa **tų zonų** individualiais nustatymais. Jei atrodo, kad nustatymas
  „grįžta atgal“, galbūt žiūrite į kitą apimtį nei išsaugojote, arba išsaugant bendruosius buvo pasirinkta
  **Perrašyti zonas**. Žr. **[Pjovimo nustatymai](Cutting-Settings-Explained-lt)**.
- **Individualūs zonų nustatymai saugomi vejapjovėje**, todėl jie galioja nepriklausomai nuo to, ar Toolkit
  veikia. **Map config scan** (Nustatymai → Išplėstinis) kiekvienai zonai parodo, ką ji saugo
  pati ir su kuo pjaus.
- Kiekvienas žemėlapio įrašymas **perskaitomas atgal ir patvirtinamas**. Jei jis nepritaikytas, Toolkit apie tai praneša,
  užuot skelbęs sėkmę.

---

## 🪟 Windows Defender pažymėjo diegimo programą

Nepasirašyta **`.exe`** gali sukelti klaidingą aliarmą (dažnai `Trojan:Script/Wacatac.H!ml`). Tai
žinoma mašininio mokymosi keistenybė, veikianti nepasirašytas diegimo programas visoje pramonėje. **Naudokite `.msi`**
— būtent todėl jis ir yra numatytasis. Žr. **[Diegimas Windows sistemoje](Install-Windows-lt)**.

---

## Rodoma versija 0.0.0

Kažkas nepavyko diegiant arba kuriant konteinerį. Įdiekite iš naujo iš
[naujausio leidimo](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest), o jei
problema kartojasi, [praneškite apie ją](Reporting-Bugs-and-Security-lt).

---

## Vis dar nepavyksta?

1. Pasižymėkite savo **versiją** (antraštėje) ir **📋 Kopijuoti** **Įvykių žurnalą** iš
   **[Išplėstinių duomenų](Advanced-Data-Tab-lt)**.
2. Paklauskite [Facebook grupėje](https://www.facebook.com/share/g/1Jc7YfPStf/) arba sukurkite
   [pranešimą apie problemą](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).
3. **Neskelbkite** savo paskyros prisijungimo duomenų ar neapdorotų žemėlapio / GPS duomenų niekur viešai.
