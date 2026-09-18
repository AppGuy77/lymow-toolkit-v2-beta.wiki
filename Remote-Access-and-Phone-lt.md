🌐 [🇬🇧 English](Remote-Access-and-Phone) · [🇳🇱 Nederlands](Remote-Access-and-Phone-nl) · [🇩🇪 Deutsch](Remote-Access-and-Phone-de) · [🇫🇷 Français](Remote-Access-and-Phone-fr) · [🇪🇸 Español](Remote-Access-and-Phone-es) · [🇩🇰 Dansk](Remote-Access-and-Phone-da) · [🇫🇮 Suomi](Remote-Access-and-Phone-fi) · [🇸🇪 Svenska](Remote-Access-and-Phone-sv) · [🇨🇿 Čeština](Remote-Access-and-Phone-cs) · [🇸🇰 Slovenčina](Remote-Access-and-Phone-sk) · [🇭🇺 Magyar](Remote-Access-and-Phone-hu) · [🇪🇪 Eesti](Remote-Access-and-Phone-et) · [🇱🇻 Latviešu](Remote-Access-and-Phone-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](Remote-Access-and-Phone-it) · [🇵🇹 Português](Remote-Access-and-Phone-pt)

# Prieiga iš išorės ir jūsų telefonas

Du skirtingi dalykai, kurie dažnai painiojami:

1. **Savo Wi-Fi tinkle** — pasiekite Toolkit adresu `http://<computer-IP>:8787`. Veikia iškart,
   niekas neišeina iš jūsų tinklo.
2. **Būnant ne namuose** — nemokama saugi nuoroda, veikianti iš bet kur, be **jokios kuriamos
   paskyros, be maršrutizatoriaus sąrankos ir be prievadų persiuntimo**.

## Namų Wi-Fi tinkle

Sužinokite kompiuterio, kuriame veikia Toolkit, adresą:

| OS | Kaip |
|---|---|
| Windows | `ipconfig` PowerShell lange → **IPv4 Address** |
| macOS |  → System Settings → Wi-Fi → Details |
| Linux | `hostname -I` arba `ip addr` |
| Home Assistant | jūsų Home Assistant įrenginio IP |

Tada telefone (tas pats Wi-Fi): `http://<that-IP>:8787`.

Jei nepavyksta prisijungti, beveik visada kaltas pagrindinio kompiuterio **užkarda** — žr.
**[Trikčių šalinimą](Troubleshooting-lt)**.

## Būnant ne namuose — nuolatinė nuoroda

Skiltyje **[Nustatymai](Settings-Tab-lt)** → prieiga iš telefono ir išorės Toolkit suteikia jums nuorodą, kuri
veikia iš bet kur per internetą.

- **Nuolatinė.** Adresas **lieka tas pats** po vejapjovės ar Toolkit perkrovimo. (Senesnėse
  versijose adresas keisdavosi kaskart perkrovus, todėl išsaugoti QR kodai nustodavo
  veikti. Tai pataisyta.)
- **Patikrinta prieš parodant.** Toolkit patikrina, ar nuoroda iš tikrųjų prisijungia, prieš
  rodydamas QR kodą — tad niekada nenuskaitysite negyvos nuorodos.
- **Jokios paskyros, jokių maršrutizatoriaus pakeitimų.** Jūsų kompiuteris skambina *į išorę*; niekas nepersiunčiama per prievadą.
- **Vis tiek už jūsų valdymo skydelio slaptažodžio.** Nuoroda nepašalina autentifikavimo.

## Prieigos iš išorės išjungimas

Kai kurie labiau norėtų, kad Toolkit būtų pasiekiamas **tik** iš jų pačių tinklo — pavyzdžiui, jei
namams pasiekti jau naudojate VPN. Tam yra jungiklis, esantis šalia **QR** mygtuko valdymo skydelio
viršuje esančioje juostoje, pavadintas **Prieiga iš išorės**. Pagal numatymą jis **įjungtas**.

**Ką „išjungta“ iš tikrųjų daro.** Jis ne tik paslepia nuorodą — jis **išjungia išorinės prieigos
tunelį**. Adresas `mower-xxxx.lymowtk.cc` nustoja veikti visiems, įskaitant jus, ir niekas iš jūsų nėra
pasiekiama iš interneto. Telefono QR tada pateikia jūsų namų adresą
(`http://your-ip:8787`) ir daugiau nieko.

**VPN vis tiek veikia.** Su išjungtu jungikliu Toolkit vis tiek galite pasiekti per VPN, nes VPN
įkelia jūsų telefoną į jūsų namų tinklą — namų adresas tiesiog veikia, be jokios papildomos sąrankos.

**Negalite jo išjungti būdami išvykę.** Jei žiūrite valdymo skydelį *per* išorinę
nuorodą, jungiklis yra pilkas, tad negalite netyčia nutraukti savo paties ryšio. Padarykite tai iš
namų arba per VPN.

**Įjungti atgal galima iš bet kur** — išorinė nuoroda pati sugrįžta per kelias sekundes.

**Ką reiškia žymė šalia jungiklio.** ✅ išorinė nuoroda veikia. ⌛ **Pradedama** — jungiamasi. Raudonas ❌ ateina su trumpa priežastimi: „**Relė atmetė raktą — registruojama iš naujo**“ per maždaug 30 sekundžių susitvarko pati. „**Adresą naudoja kitas šios paskyros Toolkit**“ reiškia, kad antras Toolkit, prisijungęs prie tos pačios Lymow paskyros — pavyzdžiui, Home Assistant priedas ir kompiuteris — jau laiko jūsų adresą; vienu metu jį laikyti gali tik vienas, o šis tikrina iš naujo kas 30 sekundžių ir perima, kai kitas dingsta. „**Adresas atsiimamas iš senos šio Toolkit kopijos** reiškia, kad ankstesnės versijos šiame kompiuteryje paliktas tunelis vis dar laikė adresą, o nauja versija jį atsiima, o tai trunka kelias sekundes. **Relė atmetė šį adresą — registruojamasi iš naujo** reiškia, kad už adreso nieko nėra ir relė dar nežino šio Toolkit rakto jam; ji pati užsiregistruoja iš naujo. **Relė nepasiekiama**“ reiškia, kad šis kompiuteris šiuo metu nepasiekia relės serverio. „**Paslauga neveikia**“ reiškia, kad išorinė prieiga išjungta arba jos pagalbinė programa šiame kompiuteryje neveikia.

**Tai įsimenama.** Nustatymas išlieka po perkrovimų, paleidimų iš naujo ir atnaujinimų. Jei jį išjungsite, jis lieka
išjungtas, kol vėl neįjungsite.

## Pridėkite jį į telefono pagrindinį ekraną

1. Atverkite Toolkit telefone — nuskaitykite **QR kodą** skiltyje Nustatymai arba įveskite adresą.
2. Pasinaudokite naršyklės funkcija **Pridėti į pagrindinį ekraną**:
   - **iPhone/iPad (Safari):** Bendrinimo mygtukas → *Add to Home Screen*
   - **Android (Chrome):** ⋮ meniu → *Add to Home screen* / *Install app*
3. Dabar jis elgiasi kaip programos piktograma — visame ekrane, be naršyklės rėmelio.

Nuskaitykite QR vieną kartą ir išsaugokite. Jis veiks toliau.

## 🔒 Sauga — prašome perskaityti šią dalį

Išorinė nuoroda padaro jūsų valdymo skydelį pasiekiamą **iš interneto**. Jis vis dar
apsaugotas jūsų valdymo skydelio slaptažodžiu, bet dabar tas slaptažodis yra vienintelis dalykas tarp
interneto ir mašinos su peiliais.

- **Naudokite stiprų, unikalų valdymo skydelio slaptažodį.** Ne tokį, kurį naudojate kur nors kitur.
- **Tik LAN arba VPN yra saugiau.** Jei jums iš tikrųjų niekada nereikia prieigos iš išorės,
  neįjunkite išorinės nuorodos. Jei jums patogu naudoti VPN į savo namų tinklą, tai pats
  saugiausias variantas.
- **Išjunkite, kai jos nereikia.** Naudokite jungiklį **Prieiga iš išorės** šalia QR
  mygtuko (žr. [aukščiau](#turning-away-from-home-access-off)) — išjungimas visiškai išjungia tunelį,
  o VPN vis tiek jus įleidžia.
- **Neteisingų slaptažodžių dažnis ribojamas.** Penki nepavykę prisijungimai užrakina tą įrenginį 15
  minučių. Tai galioja kiekvienam įrenginiui atskirai, tad kas nors, spėliojantis jūsų išorinę nuorodą, negali užrakinti *jūsų*.
- **Bet kas, turintis nuorodą ir jūsų slaptažodį, gali valdyti jūsų vejapjovę.** Elkitės atitinkamai.

Nėra jokios bendros paskyros ir jokios trečiosios šalies paslaugos, laikančios jūsų Lymow prisijungimo duomenis — nuoroda
tiesiog nutiesia tunelį iki *jūsų* Toolkit — bet rizika yra reali, tad tegul slaptažodis būna vertas.

### Išjungimas

Išjunkite išorinę nuorodą skiltyje **[Nustatymai](Settings-Tab-lt)**. Linux ir macOS sistemose diegimo metu
galite ir visai praleisti pagalbinės programos diegimą:

```bash
sudo LYMOW_NO_REMOTE=1 bash install.sh
```

LAN prieigai tai jokios įtakos neturi.

## Ar man to reikia tvarkaraščiams?

**Ne.** Tvarkaraščiai vykdomi iš kompiuterio, kuriame veikia Toolkit, nepriklausomai nuo to, ar matote
valdymo skydelį. Prieiga iš išorės skirta tik *jums* patiems į jį pažiūrėti ir paspausti mygtukus iš kitur.

## Trikčių šalinimas

**QR kodas ar nuoroda nepasirodo.**
Ji atsiranda prisijungus prie jūsų Lymow paskyros ir tik po to, kai Toolkit
patvirtina, kad nuoroda prisijungia. Palaukite akimirką po paleidimo.

Jei telefono ekrane vis rodomas tik jūsų **namų WiFi adresas** (`http://192.168.x.x:8787`),
perskaitykite, kas parašyta apačioje — nuo **v1.46.3** ten nurodoma, ar išorinės prieigos pagalbinė programa
dar atsisiunčiama, ar kodėl prieiga iš išorės negali paleisti.

Ta pagalbinė programa įtraukta Windows, Docker ir Home Assistant, o atsisiunčiama **Linux ir
macOS** sistemose. Jei tas atsisiuntimas nebuvo baigtas jums įdiegus, prieiga iš išorės niekaip negalėjo paleisti —
versijose iki v1.46.3 iš viso be jokios žinutės. **Atsinaujinkite į v1.46.3 ar naujesnę**: Toolkit
pats įdiegia pagalbinę programą paleisdamas ir kaskart, kai vėl įjungiate prieigą iš išorės. Nieko
nereikia diegti ranka.

Kad patikrintumėte tiesiogiai, Toolkit įrenginyje:

```bash
curl -s localhost:8787/api/remote | grep -o '"cloudflared":"[a-z]*"'
```

`"ok"` reiškia, kad pagalbinė programa tvarkinga ir problema kitur; `missing`, `broken` ar `failed` yra
pati pagalbinė programa. Diegimo programa taip pat įrašo, ką padarė, į `vendor/cloudflared/install.log`
jūsų Toolkit aplanko viduje.

**Veikė, o dabar nebeveikia.**
Patikrinkite, ar Toolkit vis dar veikia ir ar įrenginys turi internetą. Jei jūsų interneto ryšys
nutrūko, nuoroda atsistato pati, kai jis grįžta.

**Verčiau jos visai nenaudočiau.**
Žr. „Išjungimas“ aukščiau — LAN prieiga vis tiek veikia gerai.

Daugiau **[Trikčių šalinime](Troubleshooting-lt)**.
