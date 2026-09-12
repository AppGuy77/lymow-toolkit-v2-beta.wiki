🌐 [🇬🇧 English](Fleet-Mode) · [🇳🇱 Nederlands](Fleet-Mode-nl) · [🇩🇪 Deutsch](Fleet-Mode-de) · [🇫🇷 Français](Fleet-Mode-fr) · [🇪🇸 Español](Fleet-Mode-es) · [🇩🇰 Dansk](Fleet-Mode-da) · [🇫🇮 Suomi](Fleet-Mode-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Fleet-Mode-cs) · [🇸🇰 Slovenčina](Fleet-Mode-sk) · [🇭🇺 Magyar](Fleet-Mode-hu) · [🇪🇪 Eesti](Fleet-Mode-et) · [🇱🇻 Latviešu](Fleet-Mode-lv) · [🇱🇹 Lietuvių](Fleet-Mode-lt) · [🇮🇹 Italiano](Fleet-Mode-it) · [🇵🇹 Português](Fleet-Mode-pt)

# Flottläge

Flottläge kör **två eller fler klippare som en**. Det är anledningen till att v2 finns. Allt här kräver 🚜-brytaren i sidhuvudet, som bara visas när ditt Lymow-konto har mer än en klippare.

## Brytaren

🚜 i sidhuvudet. **På:** varje klippare på den valda platsen visas på en karta och klippkontrollerna verkar på flottan. **Av:** enklipparverktygslådan precis som förut, med klipparväljaren i sidhuvudet. Valet sparas på servern, så det överlever omstarter, andra webbläsare och uppdateringar.

## Platser

**Inställningar → Platser.** Skapa namngivna platser ("Hemma", "Stugan") och tilldela varje klippare en. Sidhuvudets klipparväljare blir en **platsväljare** i flottläge: kartan, kamerorna, flottväljarna och varje klipparväljare visar bara den platsens klippare. "Alla platser" visar alla klippare. En klippare du inte tilldelat visas bara under "Alla platser".

**Inställningar → Tidszon → Platsernas tidszoner:** varje plats kan ha sin egen zon. Schemalagda klippningar, nattljuset och den officiella appens scheman för klipparna på den platsen följer den. Låt en plats stå på "Verktygslådans tidszon" för att använda zonen ovanför; utan platser täcker den enda zonen varje klippare.

## Flottkartan

Varje klippares zoner på en karta, varje klippares kontur i sin **egen färg**, plus dess live-position under klippning eller dess docka i vila. Kartan zoomar till platsen när du öppnar den. De överlägg du slår på — klippt yta, färskhet, precisionsvärme, länkvärme — ritas för varje klippare. Klippt yta och färskhet kommer från varje klippares egen molnhistorik, så varje installation visar samma bild.

**Klipparfärger:** pricken bredvid en klippares namn i översikten är en färgväljare. En färg som en annan klippare redan använder avvisas. Färgen sparas på servern och används på kartan, i teckenförklaringen, kalendern och kamerarutnätet.

**Statuspillret** ovanför kartan räknar flottan: "1 Klipper · 1 Laddar · 0 Pausade", plus Väntar, Dockar, Fel eller Fjärrstyrning när någon klippare är i det läget.

## Klippkontroller i flottläge

Den flytande listen är kvar. Det som ändras är vart ett kommando går:

- **Starta klippning:** Klipp-knappen finns alltid i listen, även medan en annan klippare är ute eller pausad, så att du kan skicka ut klipparna en i taget. Välj zoner på flottkartan — från vilken klippare som helst — och varje zon skickas till klipparen som äger den. Inget valt = du väljer vilka klippare som klipper alla sina zoner. Hur som helst visar väljaren bara klippare som kan starta nu — en som redan klipper, är på väg till laddstationen eller har en oavslutad klippning att återuppta listas inte.
- **Paus, Återuppta, Docka, Avbryt uppgift, Rensa fel:** en väljare öppnas med **bara de klippare som åtgärden gäller just nu** — klippande klippare för Paus, pausade för Återuppta, klippare med fel för Rensa fel. Tryck för att välja, bekräfta. En pausad klippare får alltid en **Återuppta**-knapp, på varje sida, även medan en annan klippare klipper.
- En klippare som laddar med en **oavslutad klippning** erbjuds **Återuppta**, aldrig Starta klippning (Start skulle kasta bort resten av klippningen). Docka döljs medan en klippare dockar, laddar eller är laddad.
- **Flerpass** i flottläge: välj zoner, ställ in passen, Starta — varje klippare kör sitt eget flerpass med sina zoner.

Varje kommando flottan skickar loggas i den klipparens händelselogg: "Kommando skickat: Rensa fel (flottväljare)".

## Flikar per klippare

I flottläge får **Fjärrstyrning**, **Avancerade data** och **Inställningar** en **Klippare**-väljare överst med klipparna på den valda platsen. Välj en klippare och allt på fliken laddas om för den: Fjärrstyrning återansluter sin socket och kamera, Avancerade data laddar om varje logg och panel, Inställningar laddar om sina avsnitt per klippare (Varningar & fel, Automatisk laddning, Parametrar, Kartor). Byter du plats i sidhuvudet fylls väljarna på nytt och varje flik flyttas till en klippare på den platsen.

## Kalendern

Kalendern listar alla klippares zoner. Välj zoner från vilken klippare som helst — varje klippare kör sina egna — eller schemalägg "alla zoner" för varje klippare på platsen. Schemat lagras per klippare (en kopia var, sammanbundna), så Aktivera, Kör nu, Hoppa över och Ta bort verkar på varje klippares kopia. Flerkartval grupperas också per klippare.

## Kameror

- **Kameraväljare:** kartkameran har en klipparlista — rikta den mot vilken klippare som helst.
- **Kamerarutnät:** 📷 på kartan i flottläge öppnar varje klippares kamera på en gång. Tryck på en bild för att bara se den kameran i helskärm (de andra flödena stoppas); ⊞ Rutnät tar tillbaka rutnätet och startar om dem. Varje ruta har sin egen **Auto / WiFi / 4G**-länk (en inställning per klippare, delad med fliken Fjärrstyrning och Översiktskameran, sparad på servern), ett rött **✕** för att ta bort ett flöde, en **Håll på**-brytare (den kameran förblir live när sidan är i bakgrunden; de andra stoppas och startar om när du kommer tillbaka), lampknappen, telemetripillret och klipparens egna uppgiftsknappar.
- **Borta hemifrån** (bortalänken, Nabu Casa) tar varje ruta Toolkit-reläet direkt i stället för att försöka med en
  direkt länk som inte kan ta sig genom tunneln (v2.1.8) — bilderna kommer på några sekunder, inte efter en halv minut.
- **Telefoner:** rutnätet är en kolumn stående och två kolumner liggande; svep för resten. Helskärm är **bara liggande**: tryck på ⛶ stående och bilden visas på sidan tills du vrider telefonen; vrid tillbaka till stående och helskärmen avslutas.
- 4G-flöden använder klipparens egen dataplan. Det finns ingen gräns på verktygslådans sida — varje ruta bestämmer själv.

## Skicka klippparametrar

**Inställningar → Skicka** (eller en global sparning i klippanelen utan valda zoner): de globala klippparametrarna går till klipparna du väljer — alla klippare är valda från början. **Behåll anpassat** lämnar varje klippares anpassade zoner i fred; **Skriv över zoner** tar bort varje anpassad zoninställning på de valda klipparna. Varje klippares skrivning läses tillbaka och bekräftas i dess händelselogg. Zoninställningar skickas aldrig: varje klippare har sina egna zoner på sin egen karta.

## Varningar & fel (per klippare)

**Auto-återuppta efter ett stopp** fungerar nu på egen hand. Ett fel stoppar klipparen, verktygslådan väntar din fördröjning, rensar felet och skickar Återuppta, upp till **Försök per fel** gånger. I fellistan **stänger du av ett fel** (klipparen väntar då på dig) eller ger det ett eget antal försök. **Aktivera säkerhets-auto-paus** styr bara om verktygslådan själv stoppar klipparen när ett fel eller motstånd uppstår mitt i klippningen. Varje fel loggas med namn oavsett brytarna, tillsammans med vad verktygslådan gjorde.
