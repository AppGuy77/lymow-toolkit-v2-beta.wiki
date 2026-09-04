🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt)

# Lymow Toolkit v2 Beta

**Šī wiki un tās lejupielādes attiecas uz Lymow Toolkit v2 BETA versiju.** Stabilajai rīkkopai (v1.54.x) ir savas lapas: https://github.com/AppGuy77/lymow-toolkit-downloads/wiki

## Kam beta ir domāta

v2 ir **flotes režīms**: divu vai vairāku pļaujmašīnu darbināšana kā viena. Tas darbojas arī ar vienu pļaujmašīnu, taču pagaidām ieteicams tiem, kam ir **divas vai vairākas pļaujmašīnas** — viņi saņem jaunās funkcijas un tieši viņi var mums pateikt, vai tas iztur. Ar vienu pļaujmašīnu nekas nezūd, paliekot uz stabilās rīkkopas, līdz v2 kļūst par stabilo rīkkopu.

## Ko nozīmē "beta"

- v2 līnija ir pabeigta un pārbaudīta autora paša flotē. Tagad tai vajag īstas flotes, īstus tīklus un īstas kļūdas.
- Beta būvējumi tiek publicēti **šajā** repozitorijā un atjauninās no rīkkopas iekšienes kā jebkurš laidiens — bet tikai uz jaunākām betām. Stabilā rīkkopa nekad neredz betu, un beta nekad neredz stabilo kanālu.
- Kad pietiekami daudz cilvēku būs apmierināti, v2 kļūs par stabilo rīkkopu, un šis beta kanāls tiks slēgts. Pēdējā beta pateiks, kurp doties.

## Kas mainās jūsu datorā

- Beta **instalējas pāri** jūsu pašreizējai rīkkopai — tā pati programma, tas pats fona pakalpojums, tā pati datu mape. Pierakstīšanās, kartes, iestatījumi, grafiki, vēsture un siltuma kartes saglabājas.
- **Atgriešanās:** instalējiet stabilo rīkkopu vēlreiz no https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest. Dati saglabājas abos virzienos.
- **Home Assistant:** beta ir **atsevišķs papildinājumu repozitorijs** (https://github.com/AppGuy77/lymow-toolkit-v2-beta). Home Assistant to uzskata par otru papildinājumu ar saviem datiem, tāpēc tajā pierakstāties no jauna, un **apturiet v1 papildinājumu**, kamēr darbojas beta — abi izmanto resursdatora tīklu portā 8787. Skatiet [Instalēšana — Home Assistant](Install-Home-Assistant-lv).
- **Docker:** beta attēls ir `ghcr.io/appguy77/lymow-toolkit-v2-beta`. Beta pakotnes compose faili uz to jau norāda.
- Betām **nav Google Drive mapes**; lejupielādes ir tikai laidienu lapā.

## Versiju numuri

Betas ir `2.0.0-beta`, tad `2.1.0-beta` jaunām funkcijām un `2.0.1-beta` (un tā tālāk) labojumiem — vienmēr ar sufiksu `-beta`. Rīkkopas atjauninājuma paziņojums tās sakārto pareizi.

## Kā ziņot par problēmu

1. Atveriet **Papildu dati → Notikumu žurnāls** un nokopējiet rindas ap notikuma laiku — katra rīkkopas nosūtītā komanda, katra pļaujmašīnas ziņotā kļūme un katrs apstiprinātais vai noraidītais ieraksts tur ir norādīts pēc nosaukuma.
2. Pierakstiet pļaujmašīnu (nosaukumu), ko darījāt (kura lapa, kura poga) un ko gaidījāt.
3. Izveidojiet pieteikumu: https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues — vai rakstiet [Facebook grupā](https://www.facebook.com/share/g/1Jc7YfPStf/).

Drošības problēmas: skatiet [Kļūdu un drošības ziņošana](Reporting-Bugs-and-Security-lv).

## Zināmie ierobežojumi šajā betā

- Kartes kameru režģis jūsu datorā darbina vienu releju uz kameru; ļoti liela flote uz mazas ierīces (Pi) var nespēt ar daudzām WiFi kamerām vienlaikus.
- Citas atrašanās vietas pļaujmašīnas tiek rādītas tikai tad, kad galvenē izvēlēta šī vieta (vai "Visas atrašanās vietas").
- Flotes režīmā izveidots grafiks tiek glabāts katrai pļaujmašīnai atsevišķi; pļaujmašīnas savas kopijas dzēšana izņem šo pļaujmašīnu no grafika.
