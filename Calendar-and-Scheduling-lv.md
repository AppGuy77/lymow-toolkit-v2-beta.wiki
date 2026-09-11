🌐 [🇬🇧 English](Calendar-and-Scheduling) · [🇳🇱 Nederlands](Calendar-and-Scheduling-nl) · [🇩🇪 Deutsch](Calendar-and-Scheduling-de) · [🇫🇷 Français](Calendar-and-Scheduling-fr) · [🇪🇸 Español](Calendar-and-Scheduling-es) · [🇩🇰 Dansk](Calendar-and-Scheduling-da) · [🇫🇮 Suomi](Calendar-and-Scheduling-fi) · [🇸🇪 Svenska](Calendar-and-Scheduling-sv) · [🇨🇿 Čeština](Calendar-and-Scheduling-cs) · [🇸🇰 Slovenčina](Calendar-and-Scheduling-sk) · [🇭🇺 Magyar](Calendar-and-Scheduling-hu) · [🇪🇪 Eesti](Calendar-and-Scheduling-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Calendar-and-Scheduling-lt) · [🇮🇹 Italiano](Calendar-and-Scheduling-it) · [🇵🇹 Português](Calendar-and-Scheduling-pt)

# 🗓️ Kalendārs un plānošana

Cilne, kuras oficiālajā lietotnē nav: īsts pļaušanas vēstures kalendārs, svaiguma karte, kas jums pasaka,
kas ir jāpļauj, un plānotājs ar noteikumiem, ko pats pļāvējs nespēj.

> ### 🖥️ Grafiki palaižas no *jūsu datora*
> Šie padziļinātie noteikumi — secība vienā dienā, pāra/nepāra dienas, iestatījumi katram uzdevumam, vairākas kartes,
> leņķa rotācija — pļāvējā neeksistē, tāpēc rīkkopums palaiž katru pļaušanu īstajā laikā
> no mašīnas, uz kuras tas ir instalēts. **Tīmekļa lapai nav jābūt atvērtai**, bet
> programmai ir jādarbojas. Ja rīkkopums ir izslēgts (vai dators guļ) plānotajā
> laikā, šī pļaušana nesāksies. Windows un Linux instalētāji to iestata kā
> pastāvīgi ieslēgtu fona pakalpojumu; Docker un Home Assistant to nodrošina, darbinot konteineru.

## Pļaušanas vēstures kalendārs 🧰

Jūsu **pabeigto pļaušanu** kalendārs **dienas / nedēļas / mēneša** skatā, iegūts no jūsu Lymow konta
īstās pļaušanas vēstures — tie paši dati, ko izmanto oficiālā lietotne.

Katrā dienā redzams, kuras zonas tika nopļautas. Pieskarieties kādai, lai redzētu:

- **pabeigtības %**, **platību**, **darbības laiku** un **patērēto akumulatoru**
- **sīktēlu ar precīzu ceļu, ko pļāvējs nobrauca**, ar katras zonas īsto **pļaušanas leņķi**, kas uz tā uzzīmēts

**Viss tiek izsekots katrai zonai atsevišķi.** Katra pļaušanā iesaistītā zona iegūst savu zaļo/oranžo/sarkano svaiguma
krāsu — dienas, kopš *tā* zona pēdējo reizi tika nopļauta, uz šodienu — un vienuma kopējā krāsa seko
tā **visvairāk nokavētajai zonai**. Tāpēc vakar no jauna nopļauta zona var izskatīties zaļa pagājušās nedēļas pļaušanā.

Pļaušanas tiek marķētas kā **Pabeigts** vai **Pārtraukts**, un **tikai patiešām pabeigtas pļaušanas ieskaitās**
svaigumā un vēsturē.

## 🌱 Svaiguma pārklājums

Kartē **Svaigums** slēdzis iekrāso katru zonu pēc tā, **cik ilgi pagājis kopš tā pēdējo reizi pilnībā
nopļauta**:

- 🟢 **zaļa** — nesen nopļauta
- 🟠 **oranža** — tuvojas termiņš
- 🔴 **sarkana** — nokavēts vai nekad nav darīts

Jūs iestatāt dienu sliekšņus. Tas ir ātrākais veids, kā redzēt, kas jāpļauj nākamais. Novietojiet peli virs zonas,
lai redzētu 🗓 **„Pēdējo reizi pļauts”** datumu.

Ieslēdziet **Papildu**, lai iekļautu **katru pļāvēju jūsu kontā**, tā koplietota zona tiek ieskaitīta
neatkarīgi no tā, kurš pļāvējs to nopļāva pēdējais.

> **Tas nekad neminē.** Svaigums ieskaita tikai zonas, ko **pabeigta** pļaušana patiešām
> ziņoja par nopļautām. Pļaušana, kas neziņoja zonu sarakstu, neiekrāso *neko* — rīkkopums nepieņems,
> ka „tas droši vien izdarīja visu”. Tāpēc zona var palikt sarkana, līdz pļaušana to patiešām
> pārklāj.

Jūsu ieslēgts/izslēgts izvēle tiek atcerēta un pārbaudīta no jauna katru reizi, kad pieslēdzaties vai pārslēdzat pļāvējus.

> ### ⏳ Kāpēc pirmā ielāde aizņem brīdi
> Kalendārs un Svaigums nav viltoti — tie nolasa jūsu **īsto pļaušanas vēsturi no Lymow
> mākoņa**, lapu pa lapai, plus katras pļaušanas detaļas par katru gājienu. Rīkkopums to padara tik ātru,
> cik vien iespējams (viens atkārtoti izmantots savienojums, kešošana, paralēla ielāde) un **uzsilda abus tajā mirklī, kad
> pieslēdzaties**, tāpēc tie parasti ir gatavi, pirms tos atverat. Tikko pabeigta pļaušana parādās uzreiz.
> Bet pirmajā atvēršanā vai ar lēnu interneta savienojumu sagaidiet īsu griežamo indikatoru. Rīkkopuma
> atstāšana darbojošos to uztur uzsildītu.

## 📅 Plānotājs

Sāciet ar **Plānot pļaušanu** vai nu Pārskata, vai Kalendāra cilnē.

### Atkārtošanas noteikumi

- **Vienreiz**, **reizi nedēļā** vai **pāra/nepāra dienās**.
- **Vairākas pļaušanas vienā dienā**, kas darbojas **cita pēc citas** — nākamā sākas, kad
  iepriekšējā beidzas. (Pļaušanas ilgumu nav iespējams zināt iepriekš, tāpēc ķēdēšana ir
  vienīgais veids, kā to izdarīt pareizi.)

### Iestatījumi katram uzdevumam

Katrs plānotais uzdevums var nest savu pļaušanas augstumu, pļaušanas ātrumu, asmeņu ātrumu, rakstu, joslu attālumu,
perimetra apļus un virzienu, šķēršļu un kanālu iestatījumus, pļaušanas leņķi un šaha raksta
iestatījumus — vai arī tas var vienkārši izmantot jūsu saglabātos iestatījumus. Skatiet
**[Pļaušanas iestatījumi izskaidroti](Cutting-Settings-Explained-lv)**.

> ⚠️ **Pārbaudiet asmeņu ātrumu grafikos, kas izveidoti pirms v1.45.2.** Asmeņu ātruma saraksts šeit bija ar
> vecāku numerāciju, tāpēc, izvēloties **Jaudīgs**, patiesībā tika ieplānots **Eco**, bet **Turbo** ieplānoja
> **Standarta**. Tas ir novērsts — bet grafiku, kas saglabāts ar veco sarakstu, nevar atšķirt no
> pareiza, tāpēc tas rādās kā Eco vai Standarta, līdz atverat uzdevumu un izvēlaties ātrumu no jauna.

### Jaukas detaļas

- **Pagriezt pļaušanas leņķi katrā reizē** par jūsu izvēlētu lielumu (1–179°, agrāk fiksēts 30°), lai tas
  katru reizi neveidotu tieši tās pašas joslas — labāk zālienam un mazāk pamanāms nodilums.
- **Plānojiet vairākās kartēs** vienā uzdevumā.
- **Izlaidiet** vienu atsevišķu reizi vai **dzēsiet** visu sēriju.
- Notiekošu plānotu pļaušanu var **droši apturēt** — tā vispirms dodas uz staciju, kad tas ir pareizi.

### Tas zina arī par jūsu oficiālās lietotnes grafikiem

Rīkkopums **nolasa grafikus, ko izveidojāt oficiālajā Lymow lietotnē**, parāda tos
kalendārā, **brīdina jūs, kad kāds pārklājas ar rīkkopuma pļaušanu**, un var **dzēst** oficiālās lietotnes
grafiku jūsu vietā. Tas novērš klasisko problēmu, kad divi plānotāji cīnās par vienu un to pašu
pļāvēju.

## 🔁 Pļaut vēlreiz

Jebkurā kalendāra pļaušanā **Pļaut vēlreiz** vai nu palaiž tās pašas zonas no jauna **tūlīt pat**, vai
atver plānotāju, **iepriekš aizpildītu** ar tās pļaušanas zonām un iestatījumiem.

## Grafiku problēmu novēršana

**Plānota pļaušana nesākās.** Iespējamības secībā:

1. **Rīkkopums nedarbojās** tajā laikā — dators izslēgts, guļ, pakalpojums apturēts vai
   konteiners nedarbojas. Tas ir pārliecinoši visbiežākais iemesls.
2. **Laika josla.** Grafiki palaižas savā **vietējā** laikā, kas iestatīts sadaļā **Iestatījumi → Laika josla** — sava
   atsevišķa sadaļa kopš v1.45.0, un to ir vērts pārbaudīt vispirms. Šī josla arī nosaka, **kurā dienā** katra
   pļaušana tiek iereģistrēta šajā kalendārā; pirms v1.45.0 tas izmantoja pārlūkprogrammas joslu, tāpēc
   vēlā vakara pļaušana varēja parādīties nepareizā dienā.
3. **Pļāvējs nevarēja sākt** — stacijā ar kļūmi, zems akumulators vai „pļaut lietū” izslēgts
   lietus laikā. Pārbaudiet **Notikumu žurnālu** sadaļā **[Papildu dati](Advanced-Data-Tab-lv)**.
4. **Iepriekšējs tās pašas dienas uzdevums nebija pabeidzies** — ķēdētie uzdevumi gaida iepriekšējo.
5. **Savienojuma konflikts** — ja oficiālā lietotne vai otra rīkkopuma instalācija turēja
   jūsu konta vienīgo atļauto savienojumu. Skatiet **[Problēmu novēršana](Troubleshooting-lv)**.

**Notikumu žurnāls** vienkāršā valodā reģistrē, kas notika, un tā ir pareizā vieta, kur skatīties
vispirms.
