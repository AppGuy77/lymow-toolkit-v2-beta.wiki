🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt)

# Lymow Toolkit v2 Beta

**Denne wiki og dens downloads er til v2-BETAEN af Lymow Toolkit.** Det stabile Toolkit (v1.54.x) har sine egne sider: https://github.com/AppGuy77/lymow-toolkit-downloads/wiki

## Hvem betaen er til

v2 er **flådetilstand**: to eller flere klippere kørt som én. Den virker også med én klipper, men anbefales indtil videre til folk med **to eller flere klippere** — de får de nye funktioner, og det er dem, der kan fortælle os, om den holder. Med én klipper mister du intet ved at blive på det stabile Toolkit, indtil v2 bliver det stabile Toolkit.

## Hvad "beta" betyder

- v2-linjen er færdig og testet på forfatterens egen flåde. Nu har den brug for rigtige flåder, rigtige netværk og rigtige fejl.
- Beta-builds udgives på **dette** repository og opdaterer indefra Toolkittet som enhver udgivelse — men kun til nyere betaer. Det stabile Toolkit ser aldrig en beta, og en beta ser aldrig den stabile kanal.
- Når nok folk er tilfredse, bliver v2 det stabile Toolkit, og denne betakanal lukker. Den sidste beta fortæller dig, hvor du skal hen.

## Hvad der ændrer sig på din maskine

- Betaen **installeres oven på** dit nuværende Toolkit — samme program, samme baggrundstjeneste, samme datamappe. Dit login, kort, indstillinger, tidsplaner, historik og varmekort bevares.
- **Tilbage igen:** installer det stabile Toolkit igen fra https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest. Dine data bevares begge veje.
- **Home Assistant:** betaen er et **separat add-on-repository** (https://github.com/AppGuy77/lymow-toolkit-v2-beta). Home Assistant behandler det som et andet add-on med egne data, så du logger ind igen i det, og du bør **stoppe v1-add-on'et**, mens betaen kører — begge bruger værtsnetværket på port 8787. Se [Installation — Home Assistant](Install-Home-Assistant-da).
- **Docker:** beta-imaget er `ghcr.io/appguy77/lymow-toolkit-v2-beta`. Compose-filerne i beta-pakken peger allerede på det.
- Der er **ingen Google Drive-mappe** til betaer; downloads findes kun på udgivelsessiden.

## Versionsnumre

Betaer hedder `2.0.0-beta`, derefter `2.1.0-beta` for nye funktioner og `2.0.1-beta` (og så videre) for rettelser — altid med endelsen `-beta`. Toolkittets opdateringsbesked sorterer dem korrekt.

## Sådan rapporterer du et problem

1. Åbn **Avancerede data → Hændelseslog** og kopiér linjerne omkring tidspunktet — hver kommando Toolkittet sendte, hver fejl klipperen meldte og hver skrivning, den bekræftede eller afviste, står der med navn.
2. Notér klipperen (navn), hvad du gjorde (hvilken side, hvilken knap) og hvad du forventede.
3. Opret en issue: https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues — eller skriv i [Facebook-gruppen](https://www.facebook.com/share/g/1Jc7YfPStf/).

Sikkerhedsproblemer: se [Rapportér fejl og sikkerhed](Reporting-Bugs-and-Security-da).

## Kendte begrænsninger i denne beta

- Kortets kameragitter kører ét relæ pr. kamera på din computer; en meget stor flåde på en lille maskine (en Pi) kan få svært ved mange WiFi-kameraer på én gang.
- Klippere på en anden lokation vises kun, når den lokation (eller "Alle lokationer") er valgt i toppen.
- En tidsplan oprettet i flådetilstand gemmes pr. klipper; sletter du en klippers egen kopi, fjernes den klipper fra den.
