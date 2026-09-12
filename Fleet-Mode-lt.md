🌐 [🇬🇧 English](Fleet-Mode) · [🇳🇱 Nederlands](Fleet-Mode-nl) · [🇩🇪 Deutsch](Fleet-Mode-de) · [🇫🇷 Français](Fleet-Mode-fr) · [🇪🇸 Español](Fleet-Mode-es) · [🇩🇰 Dansk](Fleet-Mode-da) · [🇫🇮 Suomi](Fleet-Mode-fi) · [🇸🇪 Svenska](Fleet-Mode-sv) · [🇨🇿 Čeština](Fleet-Mode-cs) · [🇸🇰 Slovenčina](Fleet-Mode-sk) · [🇭🇺 Magyar](Fleet-Mode-hu) · [🇪🇪 Eesti](Fleet-Mode-et) · [🇱🇻 Latviešu](Fleet-Mode-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](Fleet-Mode-it) · [🇵🇹 Português](Fleet-Mode-pt)

# Fleet Mode

Fleet Mode valdo **du ar daugiau robotų kaip vieną**. Tai priežastis, kodėl v2 egzistuoja. Viskam čia reikia 🚜 jungiklio
antraštėje, kuris rodomas tik tada, kai jūsų Lymow paskyroje yra daugiau nei vienas robotas.

## Jungiklis

🚜 antraštėje. **Įjungta:** kiekvienas pasirinktos vietos robotas rodomas viename žemėlapyje, o pjovimo valdikliai veikia
visą parką. **Išjungta:** vieno roboto Toolkit tiksliai kaip anksčiau, su roboto parinkikliu antraštėje. Pasirinkimas
įsimenamas serveryje, todėl išlieka po paleidimų iš naujo, kitose naršyklėse ir po atnaujinimų.

## Vietos

**Nustatymai → Vietos.** Sukurkite pavadintas vietas („Namai“, „Nuoma“) ir priskirkite kiekvieną robotą vienai iš jų. Antraštės roboto
parinkiklis Fleet Mode režimu tampa **vietos parinkikliu**: žemėlapis, kameros, parko parinkikliai ir kiekvienas roboto
selektorius rodo tik tos vietos robotus. „Visos vietos“ rodo kiekvieną robotą. Nepriskirtas robotas
rodomas tik prie „Visos vietos“.

**Nustatymai → Laiko juosta → Vietų laiko juostos:** kiekviena vieta gali turėti savo juostą. Suplanuoti pjovimai, naktinė
šviesa ir tos vietos robotų oficialios programėlės tvarkaraščiai veikia pagal ją. Palikite vietai „Toolkit laiko juosta“,
kad būtų naudojama aukščiau nurodyta juosta; jei vietų visai nėra, ta viena juosta galioja kiekvienam robotui.

## Parko žemėlapis

Kiekvieno roboto zonos viename žemėlapyje, kiekvieno roboto kontūras **savo spalva**, plius jo tiesioginė padėtis pjaunant ar
jo stotelė, kai jis laisvas. Atidarius žemėlapį, jis priartinamas, kad tilptų vieta. Jūsų įjungti sluoksniai – nupjautas plotas,
šviežumas, tikslumo šiluma, ryšio šiluma – piešiami kiekvienam robotui. Nupjautas plotas ir šviežumas gaunami iš kiekvieno roboto
debesies istorijos, todėl kiekvienas įdiegimas rodo tą patį vaizdą.

**Robotų spalvos:** taškas šalia roboto pavadinimo suvestinėje yra spalvų parinkiklis. Spalva, kurią jau naudoja kitas
robotas, atmetama. Spalva išsaugoma serveryje ir naudojama žemėlapyje, legendoje, kalendoriuje ir kamerų
tinklelyje.

**Būsenos ženkliukas** virš žemėlapio skaičiuoja parką: „1 Pjauna · 1 Kraunasi · 0 Pristabdyta“, plius Laukia, Grįžta į stotelę,
Klaida arba Nuotolinis, kai robotas yra tos būsenos.

## Pjovimo valdikliai Fleet Mode režimu

Plaukiojanti juosta lieka. Keičiasi tai, kur nukeliauja komanda:

- **Pradėti pjovimą:** mygtukas Pjauti visada yra juostoje, net kai kitas robotas yra išvažiavęs arba pristabdytas, todėl robotus galite išsiųsti po vieną. Pasirinkite zonas parko žemėlapyje — iš bet kurio roboto — ir kiekviena zona siunčiama ją turinčiam robotui. Nieko nepasirinkus = jūs pasirenkate, kurie robotai pjauna visas savo zonas. Bet kuriuo atveju parinkiklis siūlo tik robotus, kurie gali pradėti dabar — tas, kuris jau pjauna, važiuoja į stotelę arba turi nebaigtą pjovimą, kurį reikia tęsti, nėra rodomas.
- **Pristabdyti, Tęsti, Į stotelę, Atšaukti užduotį, Išvalyti klaidą:** atsidaro parinkiklis, kuriame **tik tie robotai, kuriems veiksmas
  šiuo metu tinka** – pjaunantys robotai Pristabdymui, pristabdyti Tęsimui, su klaida Klaidos išvalymui. Bakstelėkite, kad pasirinktumėte,
  patvirtinkite. Pristabdytas robotas visada gauna **Tęsti** mygtuką, kiekviename puslapyje, net kai kitas robotas pjauna.
- Robotui, kuris kraunasi su **neužbaigtu pjovimu**, siūloma **Tęsti**, niekada Pradėti pjovimą (Pradėti išmestų
  likusią pjovimo dalį). Į stotelę paslepiamas, kol robotas grįžta į stotelę, kraunasi ar įkrautas.
- **Kelių praėjimų** režimas Fleet Mode: pasirinkite zonas, nustatykite praėjimus, Pradėti – kiekvienas robotas vykdo savo kelių praėjimų pjovimą su savo
  zonomis.

Kiekviena parko išsiųsta komanda registruojama to roboto įvykių žurnale: „Komanda išsiųsta: Išvalyti klaidą (parko parinkiklis)“.

## Atskirų robotų skirtukai

Fleet Mode režimu **Nuotolinis**, **Išplėstiniai duomenys** ir **Nustatymai** viršuje gauna **Roboto** selektorių, kuriame išvardyti
pasirinktos vietos robotai. Pasirinkite robotą ir viskas skirtuke perkraunama jam: Nuotolinis iš naujo prijungia savo
lizdą ir kamerą, Išplėstiniai duomenys perkrauna kiekvieną žurnalą ir skydelį, Nustatymai perkrauna savo atskiro roboto skiltis (Įspėjimai ir
klaidos, Automatinis įkrovimas, Parametrai, Žemėlapiai). Pakeitus antraštės vietą, selektoriai sudaromi iš naujo ir kiekvienas skirtukas perkeliamas
prie tos vietos roboto.

## Kalendorius

Kalendoriuje išvardytos kiekvieno roboto zonos. Pasirinkite zonas iš bet kurio roboto – kiekvienas vykdo savąsias – arba suplanuokite „visas
zonas“ kiekvienam vietos robotui. Tvarkaraštis saugomas kiekvienam robotui (po vieną kopiją, susietas kartu), todėl
Įjungti, Vykdyti dabar, Praleisti ir Ištrinti veikia kiekvieno roboto kopiją. Kelių žemėlapių pasirinkimai taip pat grupuojami pagal robotą.

## Kameros

- **Kameros selektorius:** žemėlapio kamera turi robotų išskleidžiamąjį sąrašą – nukreipkite ją į bet kurį robotą.
- **Kamerų tinklelis:** 📷 žemėlapyje Fleet Mode režimu atidaro visų robotų kameras vienu metu. Bakstelėkite vaizdą, kad matytumėte tik
  tą kamerą per visą ekraną (kiti srautai sustoja); ⊞ Tinklelis grąžina tinklelį ir paleidžia juos iš naujo. Kiekviena plytelė turi savo
  **Auto / WiFi / 4G** ryšį (vienas nustatymas kiekvienai vejapjovei, bendras su Nuotolinio valdymo skirtuku ir Apžvalgos kamera, išsaugotas serveryje), raudoną **✕** srautui atmesti, **Laikyti įjungtą** jungiklį (ta
  kamera lieka aktyvi, kai puslapis fone; kitos sustoja ir paleidžiamos iš naujo, kai grįžtate), šviesos
  mygtuką, telemetrijos ženkliuką ir paties roboto užduočių mygtukus.
- **Būnant ne namuose** (išorinė nuoroda, Nabu Casa) kiekviena plytelė iškart naudoja Toolkit relę, užuot bandžiusi
  tiesioginį ryšį, kuris negali kirsti tunelio (v2.1.8) — vaizdai atkeliauja per kelias sekundes, o ne po pusės minutės.
- **Telefonai:** tinklelis yra vienas stulpelis vertikaliai ir du stulpeliai horizontaliai; braukite, kad matytumėte likusius. Visas ekranas yra
  **tik horizontalus**: bakstelėkite ⛶ laikydami vertikaliai ir vaizdas rodomas pasuktas, kol pasuksite telefoną; pasukus atgal
  vertikaliai, viso ekrano režimas baigiasi.
- 4G srautai naudoja paties roboto duomenų planą. Toolkit pusėje apribojimo nėra – kiekviena plytelė sprendžia pati.

## Pjovimo parametrų transliavimas

**Nustatymai → Transliuoti** (arba visuotinis Išsaugoti pjovimo skydelyje be pasirinktų zonų): visuotiniai pjovimo
parametrai siunčiami jūsų pasirinktiems robotams – pradžioje pasirinkti visi robotai. **Palikti pritaikytus** nekeičia kiekvieno
roboto pritaikytų zonų; **Perrašyti zonas** panaikina visus pritaikytus zonų nustatymus pasirinktuose robotuose. Kiekvieno
roboto įrašymas perskaitomas ir patvirtinamas jo įvykių žurnale. Atskirų zonų nustatymai niekada netransliuojami: kiekvienas robotas turi
savo zonas savo žemėlapyje.

## Įspėjimai ir klaidos (kiekvienam robotui)

**Automatinis tęsimas po sustojimo** dabar veikia savarankiškai. Klaida sustabdo robotą, Toolkit laukia jūsų nustatytą delsą, išvalo
klaidą ir siunčia Tęsti, iki **Bandymų vienai klaidai** kartų. Klaidų sąraše galite **išjungti klaidą**
(tada robotas laukia jūsų) arba suteikti jai savo bandymų skaičių. **Įjungti saugos automatinį pristabdymą** valdo tik
tai, ar Toolkit pats sustabdo robotą, kai pjaunant atsiranda klaida ar pasipriešinimas. Kiekviena klaida registruojama
pavadinimu, kad ir kaip būtų nustatyti jungikliai, kartu su tuo, ką Toolkit dėl jos padarė.
