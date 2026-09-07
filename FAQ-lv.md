🌐 [🇬🇧 English](FAQ) · [🇳🇱 Nederlands](FAQ-nl) · [🇩🇪 Deutsch](FAQ-de) · [🇫🇷 Français](FAQ-fr) · [🇪🇸 Español](FAQ-es) · [🇩🇰 Dansk](FAQ-da) · [🇫🇮 Suomi](FAQ-fi) · [🇸🇪 Svenska](FAQ-sv) · [🇨🇿 Čeština](FAQ-cs) · [🇸🇰 Slovenčina](FAQ-sk) · [🇭🇺 Magyar](FAQ-hu) · [🇪🇪 Eesti](FAQ-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](FAQ-lt) · [🇮🇹 Italiano](FAQ-it) · [🇵🇹 Português](FAQ-pt)

# BUJ

## Pamati

**Kas tas ir?**
Bezmaksas papildu informācijas panelis Lymow One pļāvējam. Jūs to darbināt savā datorā; tas pierakstās
ar jūsu Lymow kontu un vada jūsu īsto pļāvēju — turklāt pievieno plānotāju, pļaušanas vēstures
kalendāru, svaiguma karti, RTK un radiosavienojuma karstuma kartes un automātiskos drošības aizsargus.

**Vai to izstrādājis Lymow?**
Nē. Tas ir neatkarīgs kopienas projekts — **nav saistīts ar Lymow, Lymow to neatbalsta un neapstiprina**.
Nejautājiet par to Lymow atbalstam.

**Vai tas kaut ko maksā?**
Nē. Tas ir bezmaksas un atvērtā koda (GNU AGPL v3).

**Vai tas aizstāj oficiālo lietotni?**
Nē — tas to papildina. Kartēšana (zonu zīmēšana, sadalīšana, apvienošana) joprojām notiek
oficiālajā lietotnē. Viss pārējais šeit parasti ir ērtāk.

**Vai tas anulēs manu garantiju?**
Tas sazinās ar jūsu pļāvēju tāpat kā oficiālā lietotne, izmantojot jūsu pašu kontu. Bet jūs esat
atbildīgs par garantijas noteikumu un vietējo likumu ievērošanu. Skatiet
**[Drošība un atruna](Safety-and-Disclaimer-lv)**.

---

### Vai varu lietot Toolkit savā valodā?

Jā. Iestatījumi → **Valoda** piedāvā 17 valodas, un pierakstīšanās ekrānā ir tas pats selektors.
Izvēle tiek saglabāta serverī, tāpēc katra ierīce, kas atver Toolkit, tai seko. Wiki lapas,
kas pastāv jūsu valodā, no pogas 📚 tiek saistītas jūsu valodā; vēl netulkotās lapas
atveras angliski. Skatiet [Iestatījumi](Settings-Tab#-language-).

## Darbināšana

**Vai manam datoram jāpaliek ieslēgtam?**
**Jā, visam automātiskajam.** Plānošana, drošības aizsargi, karstuma kartes un vēstures
ierakstīšana notiek no jūsu datora. **Pārlūkprogrammas cilnei nav jābūt atvērtai** — bet
programmai ir jādarbojas.

**Kura ierīce tam ir vispiemērotākā?**
Kaut kas pastāvīgi ieslēgts un kluss: Raspberry Pi, NAS vai Home Assistant. Galddators der
labi, ja neieslēdzat tam miega režīmu.

**Vai tam jābūt tajā pašā tīklā, kur pļāvējs?**
**Nē** — viss darbojas caur mākoni. **Vienīgais** izņēmums ir bezmaksas Wi-Fi kameras
ceļš. Instalējiet citur, un kamera vienmēr izmantos **4G/mobilos datus**. Skatiet
**[Tālvadības cilne](Remote-Tab-lv)**.

**Vai varu to darbināt divos datoros vienlaikus?**
Īsti ne — Lymow mākonis atļauj **vienu savienojumu uz kontu**, tāpēc divas instances (vai viena
instance plus oficiālā lietotne) pamīšus izmetīs viena otru bezsaistē. Izvēlieties vienu.

**Vai tas strādā ar vairākiem pļāvējiem?**
Jā. Izvēlieties pļāvēju galvenē. Katra pļāvēja karte tiek turēta stingri nošķirta, lai komanda
nekad nenonāktu pie nepareizā.

**Kuri reģioni tiek atbalstīti?**
ASV, Eiropa, Sidneja un Honkonga — izvēlieties to, kuram pieder jūsu Lymow konts.

---

## Drošība un vadība

**Vai tas var pļaut, kamēr esmu prom?**
Jā — tam ir domāta plānošana. Bet, lūdzu, izlasiet
**[Drošība un atruna](Safety-and-Disclaimer-lv)**: robots ar asmeņiem, kas strādā bez uzraudzības, ir
jūsu lēmums un jūsu atbildība.

**Kas notiek, ja pļaušanas laikā pazūd internets?**
Pļāvējs turpina pļaut — tas ir autonoms. Apstājas Toolkit *uzraudzība*: aizsargi
nevar to apturēt, un jūs to neredzat. Kad savienojums atjaunojas, Toolkit atkal savienojas un
savāc vēsturi.

**Vai asmeņi griezīsies, ja tālvadības laikā pazūd kamera?**
Nē. Manuālā asmeņu griešana Tālvadības cilnē ir atļauta tikai **kamēr pienāk tiešraides kameras
attēls**, un to nodrošina pats Toolkit. Pazūd video, un asmeņi apstājas. Parasto
autonomo pļaušanu tas neietekmē.

**Vai tas var apturēt pļāvēju, ja GPS kļūst slikts?**
Jā — tas ir **RTK precizitātes aizsargs**, ar atsevišķu **savienojuma aizsargu** gadījumiem, kad pazūd radio
savienojums ar bāzes staciju. Skatiet
**[Drošības aizsargi](Safety-Guards-and-Auto-Recovery-lv)**.

---

## Funkcijas

**Kāpēc asmeņu ātrums tiek rādīts kā Eco/Standarta/Jaudīgs/Turbo, nevis apgriezienos?**
Jo tieši to pļāvējs patiesībā pieņem — četrus līmeņus. Agrākās versijas piedāvāja apgriezienu
skaitli, ko pļāvējs noapaļoja līdz maksimumam, tāpēc asmens **visu laiku darbojās Turbo režīmā**.
Nosaukumu rādīšana ir godīga. *Izmērītie* apgriezieni ir
**[Papildu datu](Advanced-Data-Tab-lv)** diagnostikā.

**Kāpēc nevaru mainīt pļaušanas ātrumu pļaušanas laikā?**
Tam nav mākoņa komandas — oficiālajā lietotnē šī vadīkla darbojas tikai caur Bluetooth. Pļaušanas
ātrums tiek piemērots pļaušanas **sākumā**. Toolkit nerāda slīdni, kas neko
nedarītu.

**Kāpēc teikts „precizitāte”, nevis „pareizība”?**
Jo tās ir dažādas lietas, un skaitlis, ko ziņo pļāvējs, ir pirmā. **Precizitāte**
ir tas, cik cieši pļāvējs uzskata, ka zina savu pozīciju — skaitlis ±0,02 m. **Pareizība** ir tas, cik
tuvu šī pozīcija patiesībā ir vietai, kur mašīna reāli atrodas. Var būt ārkārtīgi precīzs un
pilnīgi nepareizs: pārliecināta pozīcija, kas ir metru nost, ir precīza un nepareiza. Toolkit
redz tikai pļāvēja paša precizitātes novērtējumu, tāpēc tā to arī sauc.

**Vai varu iestatīt aizsargus atšķirīgi dažādās pagalma daļās?**
Jā — abus, katrai zonai un katram kanālam. Precizitātes robežas var būt brīvākas atklātā vietā un
stingrākas pie ceļa; savienojuma aizsargam var likt ignorēt vāju savienojumu vai vispār neapturēt
apstiprinātā LoRa mirušajā zonā, kur pļāvējs labi orientējas pēc kameras. Kur zonas pārklājas,
uzvar stingrākais iestatījums. Skatiet **[RTK un savienojuma karstuma kartes](RTK-and-Link-Heat-Maps-lv)**.

**Mana stacija ir garāžā, un pļāvējs neizbrauc. Ko iestatīt?**
Palieliniet **Izlaist pie stacijas** — pieejams gan precizitātes aizsardzībai, gan savienojuma aizsardzībai, līdz
15 m. Šajā rādiusā aizsardzības klusē, un tas ir pareizi: Lymow pašu dokošana un izbraukšana izmanto kameru, nevis
satelītu fiksāciju.

**Atvēru iestatījumu logu tikai paskatīties, un tagad mani iestatījumi ir mainījušies.**
Lietojiet **Atcelt**, nevis Gatavs — tā ir katrā iestatījumu logā un atliek visu atpakaļ tieši
tā, kā atradāt, ieskaitot kartes krāsas un pārklājumu slēdžus. (Šie logi izmaiņas piemēro uzreiz, lai
kartes priekšskatījums atjaunotos, kamēr velkat, tāpēc Atcelt vispār pastāv.)

**Kāpēc zona Svaigumā paliek sarkana, lai gan es to nopļāvu?**
Svaigums ieskaita tikai zonas, kuru nopļaušanu patiešām ziņojusi **pabeigta** pļaušana. Tas nekad
neminas. Pārtraukta pļaušana neskaitās.

**Kāpēc satelīta fotoattēls ir nobīdīts attiecībā pret manām zonām?**
Satelītattēli parasti ir nobīdīti par pāris metriem. Izmantojiet **🔓 Bloķēt / izlīdzināt attēlu**, lai pārvilktu
*fotoattēlu* vietā — **jūsu zonas nekad nepārvietojas**. Salāgojums ir viens iestatījums katrai vietai, kopīgs
visiem tur esošajiem pļāvējiem, katrai pārlūkprogrammai un kameru minikartēm.

**Vai varu vienā reizē pļaut zonas no divām dažādām kartēm?**
Jā — **Izmantot vairākas kartes**. Abām kartēm jābūt vienai un tai pašai stacijai un RTK bāzes stacijai. Oficiālā lietotne
to nemaz nevar.

**Vai varu pārdēvēt zonu bez Bluetooth?**
Jā, caur mākoni, un Toolkit nolasa karti atpakaļ, lai apstiprinātu, ka tas piemērots. Pārdēvējums
redzams arī oficiālajā lietotnē.

**Vai tas atbalsta tikai perimetra vai tikai vidus pļaušanu?**
Pļaušanas secība piedāvā **Vispirms vidus**, **Vispirms perimetrs** un **Tikai vidus**. Skatiet
**[Pļaušanas iestatījumi](Cutting-Settings-Explained-lv)**.

**Vai varu eksportēt savus datus?**
Jā — RTK žurnāli eksportējas CSV/TXT formātā, Notikumu žurnālam ir **📋 Kopēt**, un kartes rezerves kopijas var
lejupielādēt kā `.zip` no datora pārlūkprogrammas.

---

### Kāpēc mana Wi-Fi kamera vienmēr pārslēdzas uz 4G?

Gandrīz vienmēr vainīgi jūsu **rūtera multiraides iestatījumi**. Wi-Fi attēls iet tieši no jūsu
tālruņa/datora uz pļāvēju, un abi atrod viens otru ar multiraidi — tāpēc, ja rūteris to bloķē,
tie nekad nesatiekas, un kamera pāriet uz 4G (kas iet caur mākoni).

Ieslēdziet **abus**: **multicast routing** (parasti LAN → IPTV) un **IGMP Snooping**
(parasti Wireless → Professional). IGMP Snooping izslēgšana salauž Wi-Fi kameru.

To, ka cēlonis ir šis, var pazīt pēc tā, ka **arī oficiālās Lymow lietotnes Wi-Fi kamera nedarbojas** — tai
vajadzīgs tas pats. Detaļas un zināms strādājošs piemērs: **[Problēmu novēršana](Troubleshooting-lv)**.

Kopš v2.1.8 Toolkit vispirms mēģina savu releju („WiFi caur Toolkit”: Toolkit paņem kameras attēlu
jūsu mājas tīklā un nodod to tālāk jums), tāpēc arī rūteris, kas bloķē multiraidi, parasti tik un tā dod
WiFi attēlu — 4G ir tikai galējais risinājums.

## Privātums un drošība

**Kur nonāk mani pieteikšanās dati?**
Lymow mākonī, tāpat kā no oficiālās lietotnes. Tie tiek glabāti **jūsu** ierīcē. Neviens
cits tos nesaņem.

**Vai mani dati tiek kaut kur sūtīti?**
Nav trešo pušu analītikas, nav telemetrijas uz projektu. Jūsu karte, vēsture un iestatījumi paliek
Toolkit datu mapē jūsu datorā.

**Vai attālā saite ir droša?**
Tā atver jūsu informācijas paneli internetam, aizsargātu ar paneļa paroli. Lietojiet stipru,
unikālu paroli vai palieciet pie lokālā tīkla/VPN piekļuves. Tā ir izslēgta, kamēr to neieslēdzat. Skatiet
**[Attālā piekļuve](Remote-Access-and-Phone-lv)**.

**Kāpēc Windows Defender atzīmē .exe?**
Neparakstīta instalētāja viltus trauksme. Lietojiet **`.msi`**. Detaļas sadaļā
**[Instalēšana Windows](Install-Windows-lv)**.

---

## Atjauninājumi un atbalsts

**Kā atjaunināt?**
Lejupielādējiet no jauna no [jaunākā laidiena](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)
un instalējiet pa virsu. Jūsu dati tiek saglabāti. Skatiet **[Atjaunināšana](Updating-lv)**.

**Kā uzzināt, kas mainījies?**
**[Laidienu vēsture](Release-History)** — rakstīta vienkāršā valodā.

**Kur meklēt palīdzību?**
[Facebook grupā](https://www.facebook.com/share/g/1Jc7YfPStf/) jautājumiem,
[problēmu pieteikumos](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose) kļūdām un
[privātā drošības ziņojumā](https://github.com/AppGuy77/lymow-toolkit-v2-beta/security/advisories/new)
drošības problēmām. Skatiet **[Kļūdu ziņošana](Reporting-Bugs-and-Security-lv)**.

**Vai varu piedalīties vai pieprasīt funkciju?**
Jā — atveriet
[funkcijas pieprasījumu](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).
Īpaši vērtīgas ir praktiskas atsauksmes par **kļūmju atkopšanu**: kurš kļūdas kods un kas
notika.
