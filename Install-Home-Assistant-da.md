🌐 [🇬🇧 English](Install-Home-Assistant) · [🇳🇱 Nederlands](Install-Home-Assistant-nl) · [🇩🇪 Deutsch](Install-Home-Assistant-de) · [🇫🇷 Français](Install-Home-Assistant-fr) · [🇪🇸 Español](Install-Home-Assistant-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Install-Home-Assistant-fi) · [🇸🇪 Svenska](Install-Home-Assistant-sv) · [🇨🇿 Čeština](Install-Home-Assistant-cs) · [🇸🇰 Slovenčina](Install-Home-Assistant-sk) · [🇭🇺 Magyar](Install-Home-Assistant-hu) · [🇪🇪 Eesti](Install-Home-Assistant-et) · [🇱🇻 Latviešu](Install-Home-Assistant-lv) · [🇱🇹 Lietuvių](Install-Home-Assistant-lt) · [🇮🇹 Italiano](Install-Home-Assistant-it) · [🇵🇹 Português](Install-Home-Assistant-pt)

# Installer Home Assistant-appen (add-on)

Hele Toolkit-dashboardet, kørende som en Home Assistant-app. Det er et rigtig godt sted for det: Home Assistant er altid tændt, så tidsplaner, sikkerhedsvagterne og opsamling af historik bliver ved med at virke døgnet rundt.

> **Du skal have Home Assistant OS eller Supervised.** Apps (add-ons) findes ikke på **HA Container**
> eller **HA Core** — på dem bruger du **[Docker](Install-Docker-da)**-pakken i stedet. Det er det samme
> program.

> ### 📛 „Add-ons“ hedder nu „Apps“
> Home Assistant **2026.2** (februar 2026) omdøbte **Add-ons** til **Apps** overalt i
> brugerfladen. Intet i den måde, de virker på, er ændret — kun navnene. Denne side bruger de nye
> navne med de gamle i parentes. Er din Home Assistant ældre end 2026.2, så kig efter
> **Add-ons** og **Add-on Store**, hvor der står **Apps** og **App Store** nedenfor.


> **🧪 v2 Beta:** tilføj beta-repositoryet `https://github.com/AppGuy77/lymow-toolkit-v2-beta` i add-on-butikken og
> installér **Lymow Toolkit v2 Beta**. Home Assistant behandler det som et andet add-on med egne data: log ind igen
> i det, og **stop v1-add-on'et, mens betaen kører** (begge bruger værtsnetværket på port 8787). For at gå tilbage
> skal du stoppe beta-add-on'et og starte v1-add-on'et — dets data er aldrig blevet rørt.

## 1. Tilføj repositoryet

1. Gå i Home Assistant til **Indstillinger → Apps**, og vælg **Installer app**. *(Før 2026.2: **Indstillinger → Add-ons → Add-on Store**.)*
2. Åbn menuen **⋮** (øverst til højre) → **Repositories**.
3. Indsæt denne URL, og klik på **Tilføj**:

   ```
   https://github.com/AppGuy77/lymow-toolkit-v2-beta
   ```

**Genvej:** [**åbn app-butikken på din egen Home Assistant**](https://my.home-assistant.io/redirect/supervisor_store/) — det link finder selv adressen på din instans, så der er ingen adresse at skrive. Det virker også stadig, når Home Assistant flytter rundt på tingene, hvilket er præcis det, der skete i 2026.2. Fortsæt derefter fra trin 2 ovenfor.

## 2. Installer

Find **Lymow Toolkit** på listen i butikken — genindlæs siden, hvis den ikke dukker op med det samme — og klik på **Installer**.

Appen **hentes færdigbygget til din maskine** (fra v2.1.7 bygger den ikke længere på boksen), så den
første installation tager et minut eller to på en god forbindelse. Home Assistant fjerner den forrige
versions image ved hver opdatering. Understøttede arkitekturer: `amd64`, `aarch64`, `armv7`.

## 3. Start og åbn den

Klik på **Start**, derefter **Åbn web-UI**, og log ind med din Lymow-konto.

**„Log ind med Google“** og **„Log ind med Apple“** virker her uden ekstra opsætning — de åbner en browser på maskinen direkte inde i dashboardet (appen medbringer Chromium til formålet), du logger ind på Google eller Apple dér, og det fuldføres af sig selv. Intet at kopiere/indsætte. Til Apple skal du bruge e-mailadressen og adgangskoden til din Apple-konto plus den 6-cifrede kode. Se derefter **[Første start og login](First-Run-and-Sign-In-da)**.

> **På et Home Assistant-system med begrænset ydelse** (en ældre Raspberry Pi, en lille VM) kan Google- eller Apple-login
> være **langsomt eller besværligt** — det kører en rigtig browser på maskinen, og begrænset hukommelse eller en langsom disk
> kan få det til at kæmpe. En computer, en Mac eller en hurtigere maskine klarer det uden problemer. Hvis Google-login
> ikke vil komme frem på en lille maskine, så **log ind med din e-mail og adgangskode** i stedet — det kræver intet af
> den browser.

> **Førstegangsopsætning efter opdatering til v1.50.0** (den version, der tilføjede panelet i sidebjælken): hvis
> panelet eller dine plæneklipper-entiteter ser forkerte ud lige efter opdateringen, så åbn Toolkittets **Home
> Assistant**-opsætning, vælg **Ryd data** og derefter **Opsæt Home Assistant** igen — og **gentag det et
> par gange om nødvendigt**, indtil det kommer rent op. Det er en engangs-tilpasning efter ingress-
> ændringen, ikke en fejl på din plæneklipper.

## Værd at vide

- **To veje ind, begge live.** Fra **v1.50.0** vises Toolkittet i Home Assistants sidebjælke (ingress): klik på det, og det åbner inde i HA med dit Home Assistant-login — ingen port, ingen ekstra adgangskode, og det virker gennem Nabu Casa-fjernadgang. Den direkte adresse nedenfor virker stadig præcis som før, og du har stadig brug for den til én ting: QR-linket til telefonen (en telefon, der scanner det, er ikke inde i Home Assistant). Den gamle separate kamera-entitet er udgået fra v1.50.2 — livekameraet bor i Toolkit-panelet, og opdateringen fjerner den gamle entitet for dig.

- **Port 8787.** Appen kører på Home Assistant-værtens eget netværk, så alt på dit
  LAN kan nå `http://<home-assistant-ip>:8787` direkte — hvilket er det, der får telefonadgang til
  at virke fra starten. Du kan ændre porten på appens fane **Konfiguration**. WiFi-kamerabilledet
  til en Windows-pc, der ser siden på en almindelig `http://`-side, går over det samme netværk på
  port **8788** (UDP + TCP); der er intet at åbne på Home Assistant OS.
- **Lad den være startet.** *Start ved opstart* er slået til som standard. Planlagte klipninger og automatisk genopretning efter fejl kører fra appen, så hvis den er stoppet, sker de ikke.
- **Dine data bevares.** Login, indstillinger og sikkerhedskopier af kortet ligger i appens permanente datamappe og overlever alle opdateringer og genopbygninger.
- **Vil du også have entiteter?** Denne app er Toolkit-dashboardet. Toolkittet kan *også* publicere din plæneklipper i Home Assistant som en enhed med omkring 70 entiteter og knapper og bygge et dashboard til dig — se **[Din plæneklipper i Home Assistant](Home-Assistant-Entities-da)**. Det virker, uanset om Toolkittet kører som denne app eller på en helt anden maskine. **[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** er en anden vej til entiteter; alle disse kan leve side om side, med ét forbehold nedenfor.

> ### ⚠️ Én forbindelse per Lymow-konto
> Lymow-skyen tillader **én forbindelse per konto**. Hvis den officielle telefonapp, en ekstra
> Toolkit-installation (f.eks. en NAS *og* denne app) eller en anden integration er logget ind på
> samme tid, skiftes de til at sparke hinanden offline. Toolkittet opdager det og siger det
> ligeud i toppen („en anden app bruger denne konto“) i stedet for at kæmpe om
> forbindelsen — men løsningen er at køre **ét** Toolkit og lukke den officielle app, når du
> ikke bruger den. Se **[Fejlfinding](Troubleshooting-da)**.

## Automatiske opdateringer

Home Assistant viser en **Opdater**-knap på add-on'ets side, når der er en ny version, og Toolkittet viser en ⚠️ i sin egen top.

Vil du opdatere uden at trykke på noget, så slå **Automatisk opdatering** til på add-on'ets side. **Watchdog** ved siden af genstarter add-on'et, hvis det nogensinde stopper — værd at have slået til for en plæneklipper, der overvåges.

Opdateringer af add-ons hører under Supervisor, som allerede ved, hvordan de gøres sikkert, så Toolkittet forsøger ikke at opdatere sig selv her.

## Opdatering

Når en ny Toolkit-version udgives, viser Home Assistant en **Opdater**-knap på appens side. Klik på den — dit login, dine indstillinger og dine sikkerhedskopier bevares.

## Afinstallation

Appens side → **Afinstaller**. Det fjerner appen og dens data. Vil du også holde op med at følge repositoryet: **⋮ → Repositories** → fjern URL'en.

## Problemer?

- **Toolkittet dukker ikke op i butikken** → genindlæs siden, og genindlæs derefter browseren. Bekræft, at repository-URL'en blev tilføjet præcis som ovenfor.
- **Installation eller opdatering fejler under download** → en langsom eller afbrudt forbindelse er den
  sædvanlige årsag. Prøv igen, og se appens log for den egentlige fejl.
- **Søg efter opdateringer viser intet, og Home Assistants egne sider Lager eller Logfiler vil ikke åbne**
  → Home Assistants disk er sandsynligvis fuld: Home Assistant afviser add-on-opdateringer under 2 GB ledig plads.
  Åbn Toolkit og se **Avancerede data → Toolkit-computeren**, som viser den ledige plads på den disk.
  Versioner før v2.1.7 efterlod ét image pr. opdatering; frigør dem én gang fra Home Assistant-konsollen
  (`login`, derefter `docker image prune -a -f`), og genstart så Home Assistant.
- **Web-UI vil ikke åbne** → sørg for, at appen er **Startet**, og tjek derefter dens fane **Log**.

Mere i **[Fejlfinding](Troubleshooting-da)**.
