🌐 [🇬🇧 English](Install-Windows) · [🇳🇱 Nederlands](Install-Windows-nl) · [🇩🇪 Deutsch](Install-Windows-de) · [🇫🇷 Français](Install-Windows-fr) · [🇪🇸 Español](Install-Windows-es) · [🇩🇰 Dansk](Install-Windows-da) · [🇫🇮 Suomi](Install-Windows-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Install-Windows-cs) · [🇸🇰 Slovenčina](Install-Windows-sk) · [🇭🇺 Magyar](Install-Windows-hu) · [🇪🇪 Eesti](Install-Windows-et) · [🇱🇻 Latviešu](Install-Windows-lv) · [🇱🇹 Lietuvių](Install-Windows-lt) · [🇮🇹 Italiano](Install-Windows-it) · [🇵🇹 Português](Install-Windows-pt)

# Installera på Windows

Windows 10 eller 11, 64-bitars. Det här är den enklaste installationen — en fil, och den ställer in sig själv som en bakgrundstjänst som alltid är på.

## 1. Ladda ner

Från den **[senaste versionen](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)** hämtar du:

### ✅ `LymowToolkitSetup-vX.Y.Z.msi` — använd den här

`.msi` är det rekommenderade installationsprogrammet. Windows Defender lämnar det i fred.

### `LymowToolkitSetup-vX.Y.Z.exe` — alternativ

Samma program, annat installationsformat. Det är **osignerat**, så Windows Defender kan visa en virusvarning (ofta `Trojan:Script/Wacatac.H!ml`). **Det är ett falskt larm.** Det är en känd egenhet i maskininlärningen som drabbar osignerade installationsprogram av den här typen i hela branschen — det är inte specifikt för det här programmet och inget i det är skadligt. Det enda riktiga botemedlet är ett betalt kodsigneringscertifikat. `.msi` undviker varningen helt, vilket är precis därför den är standardvalet. Om du inte har någon anledning att föredra `.exe`, använd `.msi`.

## 2. Installera

Dubbelklicka på `.msi`-filen och följ anvisningarna. Den behöver administratörsrättigheter, eftersom den installerar en Windows-tjänst.

Så här gör den i praktiken:

| Vad | Var |
|---|---|
| Programfiler | `C:\Program Files\Lymow Toolkit` |
| Dina data (inloggning, kartor, säkerhetskopior, inställningar) | `C:\ProgramData\Lymow` |
| Tjänstlogg | `C:\ProgramData\Lymow\logs\service.log` |
| Windows-tjänst | **`LymowToolkit`** — startar automatiskt vid uppstart |
| Brandvägg | Inkommande regler för **TCP 8787** (instrumentpanelen) och **UDP + TCP 8788** (WiFi-kamerabilden till webbläsare på andra datorer i ditt nätverk), så att telefoner och andra datorer på ditt Wi-Fi kan nå den |
| Genvägar | Skrivbord + Start-menyn: **Lymow Toolkit** (öppnar instrumentpanelen), **Lymow Tray** |

Det har med sig sin egen Python, `go2rtc` (livekameran) och `cloudflared` — du installerar inget annat.

## 3. Öppna det

Dubbelklicka på genvägen **Lymow Toolkit**, eller gå till:

```
http://localhost:8787
```

Följ sedan **[Första start och inloggning](First-Run-and-Sign-In-sv)**.

Från din **telefon eller en annan dator** på samma Wi-Fi använder du datorns adress i det lokala nätverket i stället — kör `ipconfig` i PowerShell och använd **IPv4 Address**, t.ex. `http://192.168.1.50:8787`. Se **[Fjärråtkomst och din telefon](Remote-Access-and-Phone-sv)**.

## Ikonen i meddelandefältet

**Lymow Tray** är en liten hanterare i meddelandefältet — den startar med Windows och låter dig starta, stoppa och starta om tjänsten samt öppna instrumentpanelen, utan att röra tjänstkonsolen. Den är bara en kontrollpanel: **Toolkit fortsätter köra oavsett om Tray är öppen eller inte**, eftersom det faktiska arbetet görs av tjänsten `LymowToolkit`.

## Håll det igång

Schemalagda klippningar, säkerhetsvakterna och historikinsamlingen körs alla från den här datorn. Tjänsten sköter det automatiskt — den startar vid uppstart och fortsätter köra **utan något öppet fönster och utan någon öppen webbläsarflik**. Stäng bara inte av datorn vid en tidpunkt då du har schemalagt en klippning, och försätt den inte i viloläge. (En dator i viloläge kör inte något schema.)

## Hantera tjänsten manuellt

Om du någon gång behöver det, i en PowerShell **med förhöjda rättigheter**:

```powershell
Get-Service LymowToolkit          # is it running?
Restart-Service LymowToolkit
Stop-Service LymowToolkit
Start-Service LymowToolkit
```

Loggarna finns i `C:\ProgramData\Lymow\logs\service.log`.

## Uppdatera

Ladda ner den nyare `.msi`-filen och kör den — installera rakt över den gamla, vilken version som helst över vilken annan som helst. Din inloggning, dina kartor och inställningar i `C:\ProgramData\Lymow` behålls. Se **[Uppdatera](Updating-sv)**.

> **Kommer du från en gammal `.exe`-version?** Avinstallera först den gamla `.exe`-installationen från
> Lägg till/ta bort program, och installera sedan `.msi`.

## Avinstallera

Inställningar → Appar → **Lymow Toolkit** → Avinstallera. Se **[Avinstallera](Uninstalling-sv)** — inklusive hur du tar bort dina sparade data, som avinstallationsprogrammet medvetet lämnar kvar.

## Problem?

- **Sidan laddas inte / ”det går inte att nå den här webbplatsen”** → tjänsten kanske inte körs. Kontrollera `Get-Service LymowToolkit`, och se **[Felsökning](Troubleshooting-sv)**.
- **Fungerar på den här datorn men inte från din telefon** → brandvägg eller fel IP-adress. **[Felsökning](Troubleshooting-sv)** går igenom båda.
- **Defender flaggade `.exe`-filen** → se noteringen i steg 1; använd `.msi`.
