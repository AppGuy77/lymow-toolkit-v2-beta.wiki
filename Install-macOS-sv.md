🌐 [🇬🇧 English](Install-macOS) · [🇳🇱 Nederlands](Install-macOS-nl) · [🇩🇪 Deutsch](Install-macOS-de) · [🇫🇷 Français](Install-macOS-fr) · [🇪🇸 Español](Install-macOS-es) · [🇩🇰 Dansk](Install-macOS-da) · [🇫🇮 Suomi](Install-macOS-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Install-macOS-cs) · [🇸🇰 Slovenčina](Install-macOS-sk) · [🇭🇺 Magyar](Install-macOS-hu) · [🇪🇪 Eesti](Install-macOS-et) · [🇱🇻 Latviešu](Install-macOS-lv) · [🇱🇹 Lietuvių](Install-macOS-lt) · [🇮🇹 Italiano](Install-macOS-it) · [🇵🇹 Português](Install-macOS-pt)

# Installera på macOS

Fungerar på både **Apple Silicon** (M-serien / A-serien) och **Intel**-Macar.

## 1. Ladda ner och packa upp

Från den **[senaste versionen](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)** laddar du ner **`lymow-mac-vX.Y.Z.tar.gz`** och packar upp den (dubbelklicka, eller kör `tar xzf`). Du får en mapp som heter `lymow-mac`.

## 2. Installera

Öppna **Terminal**, gå med `cd` in i den mappen och kör:

```bash
sudo bash install.sh
```

### Varför det här behöver `sudo`

Ingen bör dela ut administratörsrättigheter utan anledning, så här är den exakta anledningen.

macOS har en integritetsfunktion som heter **Åtkomst till lokalt nätverk** och som hindrar appar från att prata med andra enheter på ditt eget nätverk om du inte godkänner dem. Klipparens livekamera är precis en sådan sak: en direkt anslutning från den här Macen till klipparen på ditt Wi-Fi.

macOS *frågar* bara om det godkännandet för vissa typer av anslutningar, och kameran är inte en av dem. Installerad som en vanlig bakgrundsapp får Toolkit sin anslutning till klipparen avvisad av systemet innan den ens lämnar Macen — rapporterat som **”No route to host”** — och det finns inget i Systeminställningar att slå på. Kameran misslyckas då för alltid på ett nätverk som fungerar perfekt.

Bakgrundstjänster som installeras med `sudo` omfattas inte av den begränsningen. Det är hela anledningen.

`sudo` används **enbart** för att installera bakgrundstjänsten (i `/Library/LaunchDaemons`) och skrivbordsappen. Inget skickas någonstans, ingen annan programvara installeras systemövergripande, och `sudo bash uninstall.sh` tar bort alltihop.

### Det kan flytta sig självt, och det är avsiktligt

Om du packade upp det i **Hämtade filer**, **Skrivbord** eller **Dokument** kopierar installationsprogrammet sig självt till `/usr/local/lymow-toolkit` och fortsätter därifrån. macOS hindrar bakgrundstjänster från att läsa de mapparna — även som root — så ett Toolkit installerat i en av dem skulle aldrig kunna starta. Det talar om när det flyttar. Efteråt finns den riktiga installationen där, och kopian du packade upp kan tas bort.

Installationsprogrammet laddar också ner den lilla kamerahjälparen **go2rtc** (behövs för Wi-Fi-livekameran) och en Python-version som stöds, om din Mac saknar en. Inget annat installeras systemövergripande.

## 3. Öppna det

Toolkit **körs redan** — det startar vid uppstart och startar om sig självt om det stannar, precis som Windows- och Linux-versionerna.

Dubbelklicka på **Lymow Toolkit** på skrivbordet. Det öppnar **http://127.0.0.1:8787** och startar först tjänsten om den är stoppad. Följ sedan **[Första start och inloggning](First-Run-and-Sign-In-sv)**.

Från din **iPhone/iPad** på samma Wi-Fi använder du länken `http://<din-Macs-IP>:8787` som `install.sh` skrev ut, och sedan QR-koden i appen → **Lägg till på hemskärmen** för att behålla den som en appknapp. (IP-adressen hittar du under  → Systeminställningar → Wi-Fi → Detaljer.) Om macOS frågar om inkommande anslutningar ska tillåtas, klicka på **Tillåt**.

## Stoppa det

Använd knappen **Stäng av** i Toolkit, bredvid Logga ut. Den frågar först, eftersom inget håller koll på klipparen medan Toolkit är av — inga varningar, ingen automatisk återupptagning, ingen automatisk säkerhetspaus.

Starta det igen från appen **Lymow Toolkit** på skrivbordet. En omstart av Macen startar det också igen; att stänga av inaktiverar det inte.

## Logga in med Google eller Apple

Inloggning med e-post och lösenord fungerar direkt. **”Logga in med Google”** och **”Logga in med Apple”** behöver en webbläsare som fångar upp inloggningssvaret, och `install.sh` ordnar det åt dig:

- Det bygger en liten hjälpapp — **”Lymow Sign-In.app”**, skapad direkt på din Mac under installationen — som fångar upp svaret. Första gången frågar webbläsaren om lov att öppna **”Lymow Sign-In”**: tillåt det, och bocka i **Tillåt alltid** så att den aldrig frågar igen. `install.sh` skriver ut `[2b] macOS — Google/Apple sign-in handler registered`.
- Att öppna instrumentpanelen **från din telefon eller en annan dator** fungerar också: Toolkit märker att du inte sitter vid själva Macen och visar i stället inloggningswebbläsaren direkt inne i instrumentpanelen.

Mer information: **[Första start och inloggning](First-Run-and-Sign-In-sv)**.

## Valfritt: en klickbar appikon

```bash
bash packaging/build_macos.sh      # produces dist/LymowToolkit.dmg
```

Öppna `.dmg`-filen och dra appen till Program.

## Håll det igång

Från **v1.44.0** körs macOS-versionen som en bakgrundstjänst, precis som på Windows och Linux. Den startar vid uppstart, startar om sig själv om den stannar och behöver inget öppet Terminal-fönster. Det spelar roll, eftersom **schemalagda klippningar och säkerhetsvakterna bara fungerar medan Toolkit är igång**.

Före v1.44.0 kördes det bara medan ett Terminal-fönster hölls öppet och kom aldrig tillbaka efter en omstart, så övervakningen upphörde utan förvarning. Om du har en äldre version löser en uppdatering det.

Macen måste dock hållas vaken för att kunna fortsätta bevaka. Om din går i viloläge kan du överväga att köra det på en maskin som alltid är på i stället: en Raspberry Pi, en NAS eller Home Assistant. Se **[Installera med Docker](Install-Docker-sv)** och **[Installera HA-appen (tillägg)](Install-Home-Assistant-sv)**.

Observera att Toolkit inte längre behöver vara på samma nätverk som klipparen — allt utom den kostnadsfria Wi-Fi-kameravägen går via molnet. Se **[fliken Fjärrstyrning](Remote-Tab-sv)** för vad det betyder för kamerans dataanvändning.

## Krav

Bara macOS och en internetanslutning. Toolkit behöver **Python 3.10 eller nyare** och kamerahjälparen **go2rtc**; `install.sh` hittar dem om du har dem och laddar ner dem om du inte har det — inget installeras systemövergripande och du ombeds aldrig att hämta något själv.

(Apple levererar Python 3.9, vilket är för gammalt. Installationsprogrammet märker det och laddar ner en version som stöds till sin egen mapp i stället för att röra ditt system.)

Länken för åtkomst hemifrån behöver en liten hjälpare, som laddas ner på samma sätt — i bakgrunden, och vad den gjorde skrivs till `vendor/cloudflared/install.log`. Om den nedladdningen inte blir klar installerar Toolkit den själv nästa gång det startar (v1.46.3 och nyare), så bortaåtkomst är aldrig något du behöver installera om för. Se **[Fjärråtkomst och din telefon](Remote-Access-and-Phone-sv)**.

Föredrar du en container? Använd nedladdningen för **[Docker](Install-Docker-sv)** i stället.

## Uppdatera

Från v1.44.0 talar Toolkit om när en ny version finns ute och kan installera den åt dig — **Inställningar → Uppdateringar**, eller ⚠️ i sidhuvudet. För att uppdatera manuellt i stället laddar du ner den nyare `lymow-mac`-versionen och kör `sudo bash install.sh` igen; den återanvänder din inloggning och dina säkerhetskopior. Se **[Uppdatera](Updating-sv)**.

## Avinstallera

```bash
sudo bash uninstall.sh         # add --purge to also delete your login and map backups
```

Kör det från den riktiga installationsmappen — `/usr/local/lymow-toolkit` om installationsprogrammet flyttade sig dit. Det tar bort bakgrundstjänsten och skrivbordsappen såväl som filerna.

Se **[Avinstallera](Uninstalling-sv)**.
