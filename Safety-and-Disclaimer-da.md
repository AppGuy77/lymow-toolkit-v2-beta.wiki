🌐 [🇬🇧 English](Safety-and-Disclaimer) · [🇳🇱 Nederlands](Safety-and-Disclaimer-nl) · [🇩🇪 Deutsch](Safety-and-Disclaimer-de) · [🇫🇷 Français](Safety-and-Disclaimer-fr) · [🇪🇸 Español](Safety-and-Disclaimer-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Safety-and-Disclaimer-fi) · [🇸🇪 Svenska](Safety-and-Disclaimer-sv) · [🇨🇿 Čeština](Safety-and-Disclaimer-cs) · [🇸🇰 Slovenčina](Safety-and-Disclaimer-sk) · [🇭🇺 Magyar](Safety-and-Disclaimer-hu) · [🇪🇪 Eesti](Safety-and-Disclaimer-et) · [🇱🇻 Latviešu](Safety-and-Disclaimer-lv) · [🇱🇹 Lietuvių](Safety-and-Disclaimer-lt) · [🇮🇹 Italiano](Safety-and-Disclaimer-it) · [🇵🇹 Português](Safety-and-Disclaimer-pt)

# Sikkerhed og ansvarsfraskrivelse

Læs venligst dette én gang, ordentligt. Det er kort.

## ⚠️ Denne software styrer en rigtig maskine med roterende knive

- **Brug den på eget ansvar.**
- **Ingen garanti.** Lymow Toolkit leveres **„som den er“** under GNU Affero General Public License v3. Forfatterne er **ikke ansvarlige** for personskade, tingskade eller en tabt eller beskadiget plæneklipper.
- **Hold øje med din plæneklipper.** Betragt **ikke** fjernstart/-stop, kameraet eller sikkerhedsvagterne som en erstatning for at holde mennesker, kæledyr og hænder væk fra knivene.
- **Du er ansvarlig** for at overholde garantibetingelserne for din plæneklipper og de love, der gælder, hvor du bor.

## Om sikkerhedsvagterne specifikt

**[Sikkerhedsvagterne](Safety-Guards-and-Auto-Recovery-da)** — automatisk pause, rydning af fejl, automatisk genoptagelse — er en bekvemmelighedsfunktion, ikke et sikkerhedssystem.

- **De virker kun, mens Toolkittet kører.** Hvis din computer er slukket, i dvale, eller tjenesten er stoppet, er **ingen af dem aktive**.
- **De kan ikke se, hvad plæneklipperen ikke kan se.** De reagerer på det, plæneklipperen rapporterer.
- **De rydder bevidst nogle fejl automatisk.** Det er det, der gør dem nyttige, og det er også grunden til, at hver fejl har sin **egen genstartstæller** — så en plæneklipper, der virkelig sidder fast, holder op med at blive genstartet.
- **Plæneklipperens egen firmware har altid det sidste ord.** Den nægter at køre, så længe en reel fare — for eksempel at den er løftet eller vippet — består. Toolkittet kan ikke og vil ikke tilsidesætte det.

## Om manuel knivrotation

Manuel knivrotation under fanen **[Fjernstyring](Remote-Tab-da)** starter rigtige knive på kommando.

- Hold mennesker, kæledyr og hænder væk.
- Gør det aldrig, mens plæneklipperen er løftet, vippet eller ligger på hovedet.
- Toolkittet håndhæver en regel om, at **knivene kun roterer, mens der modtages et livebillede fra kameraet** — forsvinder videoen, stopper de. Det er en sidste sikring, ikke en tilladelse til at være skødesløs.

## Uafhængigt projekt

**Ikke tilknyttet, godkendt af eller supporteret af Lymow.** „Lymow“ og „Lymow One“ bruges kun til at beskrive, hvad denne software er kompatibel med. Kontakt venligst ikke Lymows support om Toolkittet — de har ikke skrevet det og kan ikke hjælpe med det.

## Dine data

- Du logger ind med **din egen** Lymow-konto. Intet deles med andre, og der er ingen tredjeparts-analyse eller -telemetri.
- Dit **kort er GPS-grænsen for din ejendom**. Indsæt aldrig rå kort- eller positionsdata i en offentlig issue eller et forumindlæg. Se **[Rapportering af fejl og sikkerhedsproblemer](Reporting-Bugs-and-Security-da)**.

## Sikkerhedsniveau

- Dashboardet er en **adgangskodebeskyttet lokal webserver**. Vælg en stærk adgangskode.
- **Fjernadgang er valgfri.** Slå den kun til, hvis du forstår, at den gør dashboardet tilgængeligt fra internettet — stadig bag din adgangskode. Kun lokalt netværk eller en VPN er sikrere. Se **[Fjernadgang og din telefon](Remote-Access-and-Phone-da)**.
- Har du fundet en sårbarhed? Rapportér den **privat** — se **[Rapportering af fejl og sikkerhedsproblemer](Reporting-Bugs-and-Security-da)**. Undlad venligst at offentliggøre fungerende exploits.

## Licens

**GNU Affero General Public License v3.** Forks og videredistributioner skal forblive åbne under samme licens.
