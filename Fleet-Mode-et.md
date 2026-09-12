🌐 [🇬🇧 English](Fleet-Mode) · [🇳🇱 Nederlands](Fleet-Mode-nl) · [🇩🇪 Deutsch](Fleet-Mode-de) · [🇫🇷 Français](Fleet-Mode-fr) · [🇪🇸 Español](Fleet-Mode-es) · [🇩🇰 Dansk](Fleet-Mode-da) · [🇫🇮 Suomi](Fleet-Mode-fi) · [🇸🇪 Svenska](Fleet-Mode-sv) · [🇨🇿 Čeština](Fleet-Mode-cs) · [🇸🇰 Slovenčina](Fleet-Mode-sk) · [🇭🇺 Magyar](Fleet-Mode-hu) · **🇪🇪 Eesti** · [🇱🇻 Latviešu](Fleet-Mode-lv) · [🇱🇹 Lietuvių](Fleet-Mode-lt) · [🇮🇹 Italiano](Fleet-Mode-it) · [🇵🇹 Português](Fleet-Mode-pt)

# Pargirežiim

Pargirežiim kasutab **kahte või enamat niidukit ühena**. See on v2 olemasolu põhjus. Kõik siin vajab päise 🚜 lülitit, mis ilmub ainult siis, kui sinu Lymow kontol on rohkem kui üks niiduk.

## Lüliti

🚜 päises. **Sees:** valitud asukoha iga niiduk kuvatakse ühel kaardil ja niitmise juhtnupud toimivad pargile. **Väljas:** ühe niiduki tööriistakomplekt täpselt nagu enne, niidukivalija päises. Valik jäetakse serveris meelde, nii et see püsib üle taaskäivituste, teiste brauserite ja uuenduste.

## Asukohad

**Seaded → Asukohad.** Loo nimega kohad ("Kodu", "Suvila") ja määra iga niiduk ühte neist. Päise niidukivalijast saab pargirežiimis **asukohavalija**: kaart, kaamerad, pargivalijad ja iga niidukivalija näitavad ainult selle asukoha niidukeid. "Kõik asukohad" näitab iga niidukit. Määramata niiduk kuvatakse ainult "Kõik asukohad" all.

**Seaded → Ajavöönd → Asukohtade ajavööndid:** igal asukohal võib olla oma vöönd. Ajastatud niitmised, öövalgus ja selle koha niidukite ametliku rakenduse ajakavad käivad selle järgi. Jäta asukoht "Tööriistakomplekti ajavöönd" peale, et kasutada ülalolevat vööndit; ilma asukohtadeta katab see üks vöönd iga niiduki.

## Pargikaart

Iga niiduki tsoonid ühel kaardil, iga niiduki kontuur **oma värvis**, lisaks selle reaalajas asukoht niitmise ajal või dokk puhkeasendis. Kaart suumib avamisel asukohale. Sisse lülitatud kihid — niidetud ala, värskus, täpsuse soojuskaart, ühenduse soojuskaart — joonistatakse iga niiduki jaoks. Niidetud ala ja värskus tulevad iga niiduki enda pilveajaloost, nii et iga paigaldus näitab sama pilti.

**Niidukite värvid:** koondis niiduki nime kõrval olev punkt on värvivalija. Värv, mida teine niiduk juba kasutab, lükatakse tagasi. Värv salvestatakse serverisse ja seda kasutatakse kaardil, legendis, kalendris ja kaameraruudustikus.

**Olekupill** kaardi kohal loendab parki: "1 Niidab · 1 Laeb · 0 Pausil", lisaks Ootab, Dokib, Viga või Kaugjuhtimine, kui mõni niiduk on selles olekus.

## Niitmise juhtnupud pargirežiimis

Ujuv riba jääb alles. Muutub see, kuhu käsk läheb:

- **Alusta niitmist:** Niida-nupp on alati ribal, ka siis, kui teine niiduk on väljas või pausil, nii et saad niidukid ükshaaval välja saata. Vali pargikaardil tsoone — mis tahes niidukilt — ja iga tsoon saadetakse niidukile, kellele see kuulub. Midagi valimata = sina valid, millised niidukid niidavad kõik oma tsoonid. Kummalgi juhul pakub valija ainult niidukeid, mis saavad praegu alustada — see, mis juba niidab, sõidab laadimisjaama või millel on pooleli jäänud niitmine jätkamiseks, ei ole loendis.
- **Paus, Jätka, Dokk, Tühista ülesanne, Tühjenda viga:** avaneb valija **ainult nende niidukitega, kellele toiming praegu kehtib** — niitvad niidukid Pausi jaoks, pausil olevad Jätka jaoks, veaga niidukid Tühjenda viga jaoks. Puuduta valimiseks, kinnita. Pausil olev niiduk saab alati **Jätka** nupu, igal lehel, isegi kui teine niiduk niidab.
- Laadivale niidukile **lõpetamata niitmisega** pakutakse **Jätka**, mitte kunagi Alusta niitmist (alustamine viskaks ülejäänud niitmise minema). Dokk on peidetud, kui niiduk dokib, laeb või on laetud.
- **Mitmekordne niitmine** pargirežiimis: vali tsoonid, määra käigud, Alusta — iga niiduk teeb oma mitmekordse niitmise oma tsoonidega.

Iga pargi saadetud käsk logitakse selle niiduki sündmuste logisse: "Käsk saadetud: Tühjenda viga (pargivalija)".

## Niidukipõhised vahekaardid

Pargirežiimis saavad **Kaugjuhtimine**, **Täpsemad andmed** ja **Seaded** ülaossa **Niiduki** valija valitud asukoha niidukitega. Vali niiduk ja kõik vahekaardil laaditakse tema jaoks uuesti: Kaugjuhtimine ühendab uuesti oma socketi ja kaamera, Täpsemad andmed laadib uuesti iga logi ja paneeli, Seaded laadib uuesti oma niidukipõhised jaotised (Hoiatused ja vead, Automaatlaadimine, Parameetrid, Kaardid). Asukoha muutmine päises täidab valijad uuesti ja viib iga vahekaardi selle asukoha niidukile.

## Kalender

Kalender loetleb iga niiduki tsoonid. Vali tsoone mis tahes niidukilt — iga niiduk niidab omad — või ajasta "kõik tsoonid" asukoha igale niidukile. Ajakava salvestatakse niiduki kaupa (igaühel üks koopia, omavahel seotud), nii et Luba, Käivita kohe, Jäta vahele ja Kustuta toimivad iga niiduki koopiale. Mitme kaardi valikud rühmitatakse samuti niiduki kaupa.

## Kaamerad

- **Kaameravalija:** kaardi kaameral on niiduki rippmenüü — suuna see mis tahes niidukile.
- **Kaameraruudustik:** 📷 kaardil pargirežiimis avab iga niiduki kaamera korraga. Puuduta pilti, et näha ainult seda kaamerat täisekraanil (teised vood peatuvad); ⊞ Ruudustik toob ruudustiku tagasi ja käivitab need uuesti. Igal paanil on oma **Auto / WiFi / 4G** ühendus (üks seadistus niiduki kohta, ühine Kaugjuhtimise vahekaardi ja Ülevaate kaameraga, salvestatud serverisse), punane **✕** voo eemaldamiseks, **Hoia sees** lüliti (see kaamera jääb otse-eetrisse, kui leht on taustal; teised peatuvad ja käivituvad naastes uuesti), valgusnupp, telemeetriapill ja niiduki enda ülesandenupud.
- **Kodust eemal** (eemallink, Nabu Casa) võtab iga paan kohe Toolkiti relee, selle asemel et proovida
  otseühendust, mis tunnelist läbi ei pääse (v2.1.8) — pildid jõuavad kohale sekunditega, mitte poole minuti pärast.
- **Telefonid:** ruudustik on püstiasendis üks veerg ja rõhtasendis kaks; ülejäänu jaoks keri. Täisekraan on **ainult rõhtasendis**: puuduta ⛶ püstiasendis ja pilt kuvatakse külili, kuni pöörad telefoni; pööra tagasi püsti ja täisekraan lõpeb.
- 4G-vood kasutavad niiduki enda andmepaketti. Tööriistakomplekti poolel piirangut pole — iga paan otsustab ise.

## Niitmisparameetrite saatmine

**Seaded → Saada** (või üldine Salvesta niitmispaneelis ilma valitud tsoonideta): üldised niitmisparameetrid lähevad valitud niidukitele — alguses on kõik niidukid valitud. **Säilita kohandatud** jätab iga niiduki kohandatud tsoonid rahule; **Kirjuta tsoonid üle** kustutab valitud niidukite iga kohandatud tsooniseade. Iga niiduki kirjutus loetakse tagasi ja kinnitatakse tema sündmuste logis. Tsooniseadeid ei saadeta kunagi: igal niidukil on oma tsoonid oma kaardil.

## Hoiatused ja vead (niiduki kaupa)

**Automaatne jätkamine pärast peatumist** töötab nüüd iseseisvalt. Viga peatab niiduki, tööriistakomplekt ootab sinu viivituse, tühjendab vea ja saadab Jätka, kuni **Katseid vea kohta** korda. Vealoendis **lülitad vea välja** (niiduk ootab siis sind) või annad sellele oma katsete arvu. **Ohutuse auto-pausi lubamine** määrab ainult, kas tööriistakomplekt peatab niiduki ise, kui niitmise ajal ilmneb viga või takistus. Iga viga logitakse nimeliselt lülititest sõltumata koos sellega, mida tööriistakomplekt tegi.
