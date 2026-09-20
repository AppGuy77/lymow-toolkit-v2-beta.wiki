🌐 [🇬🇧 English](Remote-Tab) · [🇳🇱 Nederlands](Remote-Tab-nl) · [🇩🇪 Deutsch](Remote-Tab-de) · [🇫🇷 Français](Remote-Tab-fr) · [🇪🇸 Español](Remote-Tab-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Remote-Tab-fi) · [🇸🇪 Svenska](Remote-Tab-sv) · [🇨🇿 Čeština](Remote-Tab-cs) · [🇸🇰 Slovenčina](Remote-Tab-sk) · [🇭🇺 Magyar](Remote-Tab-hu) · [🇪🇪 Eesti](Remote-Tab-et) · [🇱🇻 Latviešu](Remote-Tab-lv) · [🇱🇹 Lietuvių](Remote-Tab-lt) · [🇮🇹 Italiano](Remote-Tab-it) · [🇵🇹 Português](Remote-Tab-pt)

# 📷 Fanen Fjernstyring

Se gennem plæneklipperens kamera, og kør den selv.

> ⚠️ **Knive.** Manuel knivrotation drejer rigtige knive. Hold mennesker, kæledyr og hænder væk, og
> gør det aldrig med plæneklipperen på hovedet eller løftet. Se
> **[Sikkerhed og ansvarsfraskrivelse](Safety-and-Disclaimer-da)**.

## Livekamera og kørsel 🧰

Se livekameraet, og kør med et joystick på skærmen. **Pilene låses først op, når kameraet
faktisk er live**, så du altid kan se, hvor du sender den hen. Drej din telefon — eller klik på
knappen **⛶** på billedet på en computer — for en visning i fuld skærm med et lille positionskort.
På telefoner er det telefonens **ægte fulde skærm** (browserens bjælker forsvinder; iPhone
beder måske om ét tryk). Hvis telefonen forlader fuld skærm — tastatur, notifikation, et
tilfældigt swipe — bringer en centreret **⛶**-knap på billedet dig direkte tilbage. Trykker du på
**✕ Afslut**, forbliver den ude, indtil du drejer igen eller selv trykker på **⛶**.

**Kørehastigheden** kan justeres direkte i fanen Fjernstyring.

> **Bemærkning om „kørehastighed“:** plæneklipperens *klippe*hastighed sættes ved starten af en klipning, ikke
> live. Der findes ingen skykommando til at ændre, hvor hurtigt den kører midt i en klipning — den
> findes kun over Bluetooth i den officielle app — så Toolkittet lader ikke, som om det tilbyder den. Fanen
> Fjernstyrings kørehastighed styrer manuel kørsel, og klippehastigheden hører hjemme i
> **[Klippeindstillinger](Cutting-Settings-Explained-da)**.

## Wi-Fi kontra 4G — og din dataregning

Kameraet streamer, uanset om plæneklipperen er på dit hjemme-**Wi-Fi** eller ude på **4G/mobilnettet**.

- Det **bruger Wi-Fi først** (ingen mobildata) og falder selv tilbage til 4G, og skifter tilbage
  til Wi-Fi, i det øjeblik plæneklipperen igen kan nås dér.
- Statussen **fortæller altid, hvilken du er på**, så du ved, hvornår du bruger
  mobildata.
- **Uden for hjemmet, eller når den direkte forbindelse ikke bliver oprettet, kommer billedet „via Toolkit“**
  (v2.1.8): Toolkittet henter plæneklipperens kamera over dit hjemmenetværk og sender det videre til dig over
  sin egen forbindelse, som du er logget ind på — gennem fjernlinket, Home Assistant og Nabu Casa. Sikre sider
  afkoder det i software, iPhones afspiller det som Apple HLS, og en Windows-pc på en almindelig `http://`-side
  (Home Assistant på LAN'et, `http://<address>:8787`) afspiller det over WebRTC gennem Toolkit-computerens port
  **8788** (UDP + TCP), som Windows-installationsprogrammet åbner. Kan relæet ikke vise et billede, siger
  status præcis hvorfor.
- Kontrollen **Kameraforbindelse** (**Auto / Wi-Fi / 4G**) lader dig tvinge det. Lad den stå på **Auto**,
  eller vælg **4G**, hvis din plæneklipper kun nogensinde kører på mobilnettet. Den findes på begge
  kameravisninger, i fuld skærm og på hvert kamera i gitteret — én indstilling pr. klipper, gemt på serveren, så
  den er den samme på alle enheder du logger ind fra, og altid vender tilbage til dit seneste valg. En klipper
  du aldrig har indstillet bruger Auto.
- **Signalniveauerne er dine** (v2.1.5). Som standard forbinder billedet igen, når robottens WiFi melder -70 dBm eller bedre, og Auto forlader WiFi, når billedet taber omkring halvdelen af sine billeder. Arbejder din robot med svagere signal i en del af haven, så åbn **Indstillinger → Kamera** og flyt skyderne: WiFi-genforbindelsesniveauet (-95 til -65 dBm), et valgfrit minimum for 4G-signal før hvert 4G-forsøg, reglen Auto bruger til at forlade WiFi (tabte billeder i sekundet eller et WiFi-signalniveau) og niveauet, hvor Auto vender tilbage. Sat pr. robot og gemt på Toolkit, så alle enheder, du logger ind fra, bruger de samme niveauer, og en opdatering beholder dem. En live-linje viser robottens aktuelle signal, mens du vælger.

> ### 📍 Hvor du installerer Toolkittet, har betydning — kun for kameraet
> Alt andet går gennem skyen, så Toolkittet kan ligge på **enhver computer, der altid er tændt
> og har internet**. Den ene undtagelse er den **gratis Wi-Fi-kameravej**, som kun virker, når
> Toolkittet er på **samme netværk som plæneklipperen**. Installerer du det et andet sted, vil kameraet
> **altid bruge 4G — det er mobildata på plæneklipperens SIM-kort**. For de fleste er det bedst at køre
> det derhjemme sammen med plæneklipperen: gratis Wi-Fi-kamera hjemme, 4G kun når plæneklipperen
> bevæger sig uden for Wi-Fi-rækkevidde.

### Hvis kameraet ikke vil starte

- **Falder Wi-Fi-kameraet altid tilbage til 4G? Tjek først din routers multicast-indstillinger.**
  Wi-Fi-billedet er en direkte forbindelse mellem din telefon/pc og plæneklipperen, og de finder hinanden
  ved hjælp af multicast. Slå **multicast routing** (LAN → IPTV) *og* **IGMP Snooping**
  (Wireless → Professional) TIL. Er bare en af dem slået fra, kan Wi-Fi-kameraet aldrig tilslutte — hverken i
  Toolkittet *eller* i den officielle Lymow-app — mens 4G bliver ved med at virke. Se
  **[Fejlfinding](Troubleshooting-da)** for et eksempel, der virker.
- Plæneklipperen skal være **vågen**. Et kamera, der melder „starter…“ og aldrig kommer i gang, er oftest
  en plæneklipper, der sover eller står i ladestationen med kameraet uden strøm — væk den, og prøv med
  plæneklipperen ude af ladestationen.
- Opstart over 4G overvåges: kommer der ingen video, prøver det **én gang** til automatisk og
  siger derefter ligeud, at det ikke kunne starte, i stedet for at snurre for evigt.
- En stream, der falder ud undervejs, siger **„forbindelsen blev afbrudt“** i stedet for at se ud, som om den stadig
  er ved at starte.

Mere under **[Fejlfinding](Troubleshooting-da)**.

## Du kan stadig se, hvad plæneklipperen laver 🧰

Plæneklipperen melder kun **én** status ad gangen, så i det øjeblik du tager fjernstyringen, melder den
„Fjernstyring“ og intet andet — det skjulte tidligere, om den var ved at lade, eller om en klipning
stod på hold og ventede på dig.

Toolkittet viser nu den **rigtige** tilstand, mens du kører:

- **Oplader** eller **Opladet**, når den står i ladestationen og trækker strøm.
- **Kører til ladestationen**, når den er på vej hjem for at lade op.
- **Klipning på hold**, når der ligger en ufærdig klipning nedenunder — med **Genoptag** stadig tilgængelig.
- **Venter**, når der virkelig ikke foregår andet.

Den rå statuskode vises stadig nedenunder, så intet er skjult for dig.

Et **⚡ ladelyn** sidder også ved siden af batteriet, overalt hvor batteriet vises. Plæneklipperen melder
opladning adskilt fra sin status, så lynet forbliver korrekt under fjernstyring, på vej til
ladestationen og midt i en klipning — det kan ikke skjules af den tilstand, du er i.

---

## Manuel knivrotation 🧰

Drej knivene efter behov ved en valgt hastighed — **Eco, Standard, Power, Turbo** — hvilket er praktisk
til at teste, at knivmotoren er sund.

> ### 🛟 Indbygget sikkerhedsregel
> **I fanen Fjernstyring drejer knivene kun, mens der ankommer et livekamerabillede.** Hvis
> videoen stopper — tabt forbindelse, lukket side, kamerafejl — stopper knivene. Det
> håndhæves af Toolkittet selv, ikke af browseren, så at lukke din bærbare eller miste Wi-Fi
> kan ikke efterlade roterende knive på en maskine, ingen holder øje med.
>
> Dette gælder kun **manuel** knivrotation. Normal autonom klipning er uberørt.

**Knivhastighed er et niveau, ikke et omdrejningstal.** Plæneklipperen accepterer fire niveauer — Eco, Standard,
Power, Turbo — så Toolkittet viser navne i stedet for opdigtede rpm-værdier. (Det *målte*
omdrejningstal, kniven faktisk drejer med, kan ses under diagnostik i
**[Avancerede data](Advanced-Data-Tab-da)**.)

**Det, du ser, er det, knivene gør.** Visningen af knivhastighed viser plæneklipperens faktiske
tilstand, ikke det, der tilfældigvis er valgt i rullelisten — vælger du Turbo uden at trykke på Anvend, påstår
den ikke, at knivene kører Turbo. Hvor hastigheden virkelig ikke kan kendes, mens knivene kører
manuelt, **stopper Toolkittet dem** i stedet for at vise dig noget ukendt.

### Knapper på kameraet i fuld skærm (kun fanen Fjernstyring)

Manuel kørsel betyder ikke længere, at du skal forlade billedet. I denne fanes visning i fuld skærm får du:

- **Knivhastighedsknapper** ned langs højre side, ved siden af joysticket — Eco, Std, Pwr, Turbo og **Fra**.
  Drejer knivene allerede, ændrer et tryk på en hastighed den med det samme. Er de slået fra,
  **starter** et tryk på en af dem knivene, så det spørger først og kræver stadig livekameraet.
- **Kørehastighed** og **klippehøjde** langs bunden. Kørehastigheden gælder med det samme (intet sendes
  til plæneklipperen, før du faktisk styrer); klippehøjden sendes, når du slipper skyderen.
- **Opgaveknapper** — **Genoptag / Pause**, **Ladestation** og **Annuller opgave** — så du kan stoppe, sende til
  ladestationen eller genoptage plæneklipperen uden at forlade videoen. Hvis plæneklipperen er stoppet på en fejl, fortæller en banner dig
  hvorfor, og Ladestation-knappen bliver til **⚠ Ryd fejl**. De samme knapper findes også på Oversigt-
  sidens pop op-kamera, som ikke længere kun er til visning.

**Fjernstyring rydder en fejl for dig.** En plæneklipper, der er stoppet på en fejl, bevæger sig ikke, når du skubber til
joysticket, før fejlen er ryddet. Fra **v1.53.0** rydder det at åbne kameraet for at køre plæneklipperen manuelt
automatisk en fejl, der havde stoppet den, så den bevæger sig, så snart du styrer — du får en besked
om, at det skete.

Fra **v1.50.2** **følger klippehøjde-skyderen plæneklipperens tilstand** — den viser den klippe-, kanal- eller
ladestationshøjde, plæneklipperen faktisk bruger, og den sættes på plæneklipperen, når fjernkameraet starter. En
valgfri kontakt, **Husk mine fjernstyringsindstillinger**, bruger i stedet den højde, du sidst anvendte her.
Klippedækket flyttes aldrig, mens en klipning er aktivt i gang.

**Fra** stopper knivene og træder ud af fjernstyringen — kameraet bliver ved med at streame, og
joysticket forbliver aktivt, så bevæger du det, er du straks tilbage i den.

### Få knapperne af vejen *(v1.49)*

Efter nogle få sekunder uden berøring **tones kortkontakterne og Kør/Klippedæk-bjælken ud**, så du ser
intet andet end kameraet. **Bruger du joysticket, fjernes de med det samme** — det er dér, du har mest brug for at
se, hvor du er på vej hen. Et tryk på billedet bringer dem straks tilbage, og **Hold knapperne synlige**
(sammen med kortkontakterne) slår udtoningen fra for altid.

**Knivknapperne, Afslut og livestatuslinjen tones aldrig ud.** En stopknap på en maskine med
roterende knive bliver, hvor du kan nå den.

Hvor videoen ikke fylder skærmen, sidder kortkontakterne i den sorte bjælke ved siden af i stedet for
hen over græsset, og Kør/Klippedæk-bjælken sidder helt nede i underkanten, hvor plæneklipperens eget klippedæk
alligevel spærrer for udsynet.

**Maks. kørehastighed** ligger sammen med de andre plæneklipperindstillinger og er den hastighed, plæneklipperen kører med, når
du skubber joysticket. Det er ikke klippehastigheden — den sættes per zone i
**[Klippeindstillinger](Cutting-Settings-Explained-da)**.

## Forbindelse ✅

Findes også i den officielle app, så det er rigtige plæneklipperindstillinger:

- **4G / mobil reserveforbindelse** — slå plæneklipperens mobilforbindelse til eller fra.
- **Lys** — den runde 💡-knap på kameraet tænder eller slukker lyset. Den viser det,
  **plæneklipperen selv** melder: dit tryk holdes, indtil plæneklipperens egen senere rapport er enig, og taber
  plæneklipperen kommandoen, sender Toolkittet den igen, op til tre gange, før den viser plæneklipperens
  tilstand og siger det i hændelsesloggen. Hurtige tryk ender der, hvor dit sidste tryk efterlod det, og knappen
  pulserer, mens en kommando er på vej. En stiplet knap betyder, at plæneklipperen endnu ikke har rapporteret sit lys
  og bliver spurgt. **Mens plæneklipperen oplader i ladestationen, holder den selv sit lys slukket**, så et
  tryk svarer da „Lyset forbliver slukket under opladning“ i stedet for at sende kommandoen; ved Venter, under
  klipning og i fjernstyring virker lyset. Plæneklipperen tænder selv lyset på hver tur tilbage til
  ladestationen; det slukker Toolkittet aldrig — plæneklipperen skal bruge det for at se ladestationen. *(v2.6-beta)*

Den samme knap sidder ved siden af plæneklipperens status på **[Oversigt](Overview-Tab-da)**. For lys
på en timer, se **Kør om natten med lys** under **[Indstillinger](Settings-Tab-da)** — den tidsplan
gemmes på selve plæneklipperen.
