🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt)

# Lymow Toolkit v2 Beta

**Ši wiki ir jos atsisiuntimai skirti Lymow Toolkit v2 BETA versijai.** Stabilus Toolkit (v1.54.x) turi savo
puslapius: https://github.com/AppGuy77/lymow-toolkit-downloads/wiki

## Kam skirta beta

v2 – tai **Fleet Mode** (parko režimas): dviejų ar daugiau robotų valdymas kaip vieno. Jis veikia ir su vienu robotu, bet kol kas
rekomenduojamas žmonėms, turintiems **du ar daugiau robotų** – jie gauna naujas funkcijas ir būtent jie gali pasakyti,
ar viskas veikia. Vieno roboto naudotojai nieko nepraranda likdami su stabiliu Toolkit, kol v2 taps stabiliu Toolkit.

## Ką reiškia „beta“

- v2 linija yra užbaigta ir išbandyta su autoriaus paties robotų parku. Dabar jai reikia tikrų parkų, tikrų tinklų ir tikrų
  klaidų.
- Beta versijos skelbiamos **šioje** saugykloje ir atsinaujina iš paties Toolkit kaip bet kuri laida – bet tik
  į naujesnes beta versijas. Stabilus Toolkit niekada nemato beta, o beta niekada nemato stabilaus kanalo.
- Kai pakankamai žmonių bus patenkinti, v2 taps stabiliu Toolkit ir šis beta kanalas bus uždarytas. Paskutinė beta
  pasakys, kur eiti.

## Kas pasikeičia jūsų kompiuteryje

- Beta **įdiegiama ant** dabartinio Toolkit – ta pati programa, ta pati foninė tarnyba, tas pats duomenų aplankas.
  Jūsų prisijungimas, žemėlapiai, nustatymai, tvarkaraščiai, istorija ir šilumos žemėlapiai išsaugomi.
- **Grįžimas atgal:** dar kartą įdiekite stabilų Toolkit iš
  https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest. Jūsų duomenys išsaugomi abiem kryptimis.
- **Home Assistant:** beta yra **atskira priedų saugykla**
  (https://github.com/AppGuy77/lymow-toolkit-v2-beta). Home Assistant ją laiko antru priedu su savo
  duomenimis, todėl jame prisijungiate iš naujo, ir, kol veikia beta, turėtumėte **sustabdyti v1 priedą** – abu naudoja
  pagrindinio kompiuterio tinklą 8787 prievade. Žr. [Diegimas — Home Assistant](Install-Home-Assistant-lt).
- **Docker:** beta atvaizdas yra `ghcr.io/appguy77/lymow-toolkit-v2-beta`. Beta pakete esantys compose failai
  jau nurodo į jį.
- Beta versijoms **Google Drive aplanko nėra**; atsisiuntimai yra tik laidų puslapyje.

## Versijų numeriai

Beta versijos yra `2.0.0-beta`, tada `2.1.0-beta` naujoms funkcijoms ir `2.0.1-beta` (ir t. t.) pataisymams – visada su
priesaga `-beta`. Toolkit atnaujinimo pranešimas jas rikiuoja teisingai.

## Kaip pranešti apie problemą

1. Atidarykite **Išplėstiniai duomenys → Įvykių žurnalas** ir nukopijuokite eilutes apie tą laiką, kai tai įvyko – ten pavadinimais
   yra kiekviena Toolkit išsiųsta komanda, kiekviena roboto pranešta klaida ir kiekvienas patvirtintas ar atmestas įrašymas.
2. Užsirašykite robotą (pavadinimą), ką darėte (kuris puslapis, kuris mygtukas) ir ko tikėjotės.
3. Sukurkite pranešimą: https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues – arba parašykite
   [Facebook grupėje](https://www.facebook.com/share/g/1Jc7YfPStf/).

Saugumo problemos: žr. [Pranešimai apie klaidas ir saugumą](Reporting-Bugs-and-Security-lt).

## Žinomi šios beta apribojimai

- Žemėlapio kamerų tinklelis jūsų kompiuteryje vykdo po vieną perdavimą kiekvienai kamerai; labai didelis parkas mažame įrenginyje (Pi) gali
  sunkiai susidoroti su daug WiFi kamerų vienu metu.
- Kitoje vietoje esantys robotai rodomi tik tada, kai antraštėje pasirinkta ta vieta (arba „Visos vietos“).
- Fleet Mode režimu sukurtas tvarkaraštis saugomas kiekvienam robotui atskirai; ištrynus paties roboto kopiją, tas robotas iš jo pašalinamas.
