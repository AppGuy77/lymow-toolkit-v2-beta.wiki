🌐 [🇬🇧 English](Fleet-Mode) · [🇳🇱 Nederlands](Fleet-Mode-nl) · [🇩🇪 Deutsch](Fleet-Mode-de) · [🇫🇷 Français](Fleet-Mode-fr) · [🇪🇸 Español](Fleet-Mode-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Fleet-Mode-fi) · [🇸🇪 Svenska](Fleet-Mode-sv) · [🇨🇿 Čeština](Fleet-Mode-cs) · [🇸🇰 Slovenčina](Fleet-Mode-sk) · [🇭🇺 Magyar](Fleet-Mode-hu) · [🇪🇪 Eesti](Fleet-Mode-et) · [🇱🇻 Latviešu](Fleet-Mode-lv) · [🇱🇹 Lietuvių](Fleet-Mode-lt) · [🇮🇹 Italiano](Fleet-Mode-it) · [🇵🇹 Português](Fleet-Mode-pt)

# Flådetilstand

Flådetilstand kører **to eller flere klippere som én**. Det er grunden til, at v2 findes. Alt her kræver 🚜-kontakten i toppen, som kun vises, når din Lymow-konto har mere end én klipper.

## Kontakten

🚜 i toppen. **Til:** hver klipper på den valgte lokation vises på ét kort, og klippekontrollerne virker på flåden. **Fra:** Toolkittet til én klipper præcis som før, med klippervælgeren i toppen. Valget huskes på serveren, så det overlever genstarter, andre browsere og opdateringer.

## Lokationer

**Indstillinger → Lokationer.** Opret navngivne steder ("Hjem", "Udlejning") og tildel hver klipper ét. Toppens klippervælger bliver en **lokationsvælger** i flådetilstand: kortet, kameraerne, flådevælgerne og hver klippervælger viser kun den lokations klippere. "Alle lokationer" viser alle klippere. En klipper, du ikke har tildelt, vises kun under "Alle lokationer".

**Indstillinger → Tidszone → Lokationernes tidszoner:** hver lokation kan have sin egen zone. Planlagte klipninger, natlyset og den officielle apps tidsplaner for klipperne på det sted følger den. Lad en lokation stå på "Toolkittets tidszone" for at bruge zonen ovenfor; uden lokationer dækker den ene zone alle klippere.

## Flådekortet

Hver klippers zoner på ét kort, hver klippers omrids i sin **egen farve**, plus dens live-position under klipning eller dens dock i hvile. Kortet zoomer til lokationen, når du åbner det. De overlays, du slår til — klippet område, friskhed, præcisionsvarme, forbindelsesvarme — tegnes for hver klipper. Klippet område og friskhed kommer fra hver klippers egen cloud-historik, så hver installation viser det samme billede.

**Klipperfarver:** prikken ved en klippers navn i overblikket er en farvevælger. En farve, en anden klipper allerede bruger, afvises. Farven gemmes på serveren og bruges på kortet, i signaturforklaringen, kalenderen og kameragitteret.

**Statuspillen** over kortet tæller flåden: "1 Klipper · 1 Lader · 0 Pause", plus Venter, Docker, Fejl eller Fjernbetjening, når en klipper er i den tilstand.

## Klippekontroller i flådetilstand

Den flydende bjælke bliver. Det, der ændrer sig, er, hvor en kommando går hen:

- **Start klipning:** Klip-knappen er altid i bjælken, selv mens en anden klipper er ude eller på pause, så du kan sende klipperne ud én ad gangen. Vælg zoner på flådekortet — fra enhver klipper — og hver zone sendes til den klipper, den tilhører. Intet valgt = du vælger, hvilke klippere der klipper alle deres zoner. Uanset hvad viser vælgeren kun klippere, der kan starte nu — en, der allerede klipper, er på vej til ladestationen eller har en ufærdig klipning, der skal genoptages, står ikke på listen.
- **Pause, Genoptag, Dock, Annuller opgave, Ryd fejl:** en vælger åbner med **kun de klippere, handlingen gælder for lige nu** — klippende klippere til Pause, pausede til Genoptag, klippere med fejl til Ryd fejl. Tryk for at vælge, bekræft. En pauset klipper får altid en **Genoptag**-knap, på hver side, også mens en anden klipper klipper.
- En klipper, der lader med en **ufærdig klipning**, tilbydes **Genoptag**, aldrig Start klipning (Start ville smide resten af klipningen væk). Dock er skjult, mens en klipper docker, lader eller er opladet.
- **Flerpas** i flådetilstand: vælg zoner, sæt passene, Start — hver klipper kører sit eget flerpas med sine zoner.

Hver kommando, flåden sender, logges i den klippers hændelseslog: "Kommando sendt: Ryd fejl (flådevælger)".

## Faner pr. klipper

I flådetilstand får **Fjernbetjening**, **Avancerede data** og **Indstillinger** en **Klipper**-vælger øverst med klipperne på den valgte lokation. Vælg en klipper, og alt på fanen genindlæses for den: Fjernbetjening genopretter sin socket og sit kamera, Avancerede data genindlæser hver log og hvert panel, Indstillinger genindlæser sine sektioner pr. klipper (Advarsler & fejl, Automatisk opladning, Parametre, Kort). Skifter du lokation i toppen, genudfyldes vælgerne, og hver fane flyttes til en klipper på den lokation.

## Kalenderen

Kalenderen viser alle klipperes zoner. Vælg zoner fra enhver klipper — hver klipper kører sine egne — eller planlæg "alle zoner" for hver klipper på lokationen. Tidsplanen gemmes pr. klipper (én kopi hver, bundet sammen), så Aktivér, Kør nu, Spring over og Slet virker på hver klippers kopi. Flerkort-valg grupperes også pr. klipper.

## Kameraer

- **Kameravælger:** kortets kamera har en klipper-rullemenu — ret det mod enhver klipper.
- **Kameragitter:** 📷 på kortet i flådetilstand åbner alle klipperes kameraer på én gang. Tryk på et billede for kun at se det kamera i fuld skærm (de andre feeds stopper); ⊞ Gitter bringer gitteret tilbage og genstarter dem. Hver flise har sin egen **Auto / WiFi / 4G**-forbindelse (én indstilling pr. klipper, delt med fanen Fjernstyring og Oversigtskameraet, gemt på serveren), et rødt **✕** til at fjerne et feed, en **Hold tændt**-kontakt (det kamera forbliver live, når siden er i baggrunden; de andre stopper og genstarter, når du vender tilbage), lysknappen, telemetripillen og klipperens egne opgaveknapper.
- **Uden for hjemmet** (fjernlinket, Nabu Casa) tager hver flise Toolkit-relæet med det samme i stedet for at prøve en
  direkte forbindelse, der ikke kan komme gennem tunnelen (v2.1.8) — billederne kommer på sekunder, ikke efter et halvt minut.
- **Telefoner:** gitteret er én kolonne lodret og to kolonner vandret; swipe for resten. Fuld skærm er **kun vandret**: tryk på ⛶ lodret, og billedet vises sidelæns, indtil du drejer telefonen; drej tilbage til lodret, og fuld skærm slutter.
- 4G-feeds bruger klipperens eget dataabonnement. Der er ingen grænse på Toolkit-siden — hver flise bestemmer selv.

## Udsend klippeparametre

**Indstillinger → Udsend** (eller en global gemning i klippepanelet uden valgte zoner): de globale klippeparametre går til de klippere, du vælger — alle klippere er valgt til at starte med. **Behold tilpasset** lader hver klippers tilpassede zoner være; **Overskriv zoner** fjerner alle tilpassede zoneindstillinger på de valgte klippere. Hver klippers skrivning læses tilbage og bekræftes i dens hændelseslog. Zoneindstillinger udsendes aldrig: hver klipper har sine egne zoner på sit eget kort.

## Advarsler & fejl (pr. klipper)

**Auto-genoptag efter et stop** virker nu på egen hånd. En fejl stopper klipperen, Toolkittet venter din forsinkelse, rydder fejlen og sender Genoptag, op til **Forsøg pr. fejl** gange. På fejllisten **slår du en fejl fra** (klipperen venter så på dig) eller giver den sit eget antal forsøg. **Aktivér sikkerheds-auto-pause** bestemmer kun, om Toolkittet selv stopper klipperen, når en fejl eller modstand opstår midt i klipningen. Hver fejl logges med navn, uanset kontakterne, sammen med det, Toolkittet gjorde.
