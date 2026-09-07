🌐 [🇬🇧 English](Install-Windows) · [🇳🇱 Nederlands](Install-Windows-nl) · [🇩🇪 Deutsch](Install-Windows-de) · [🇫🇷 Français](Install-Windows-fr) · [🇪🇸 Español](Install-Windows-es) · [🇩🇰 Dansk](Install-Windows-da) · [🇫🇮 Suomi](Install-Windows-fi) · [🇸🇪 Svenska](Install-Windows-sv) · [🇨🇿 Čeština](Install-Windows-cs) · [🇸🇰 Slovenčina](Install-Windows-sk) · [🇭🇺 Magyar](Install-Windows-hu) · **🇪🇪 Eesti** · [🇱🇻 Latviešu](Install-Windows-lv) · [🇱🇹 Lietuvių](Install-Windows-lt) · [🇮🇹 Italiano](Install-Windows-it) · [🇵🇹 Português](Install-Windows-pt)

# Paigaldamine Windowsis

Windows 10 või 11, 64-bitine. See on kõige lihtsam paigaldus — üks fail, mis seadistab end ise
alati töötavaks taustateenuseks.

## 1. Laadi alla

**[Uusimast väljalaskest](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**
võta:

### ✅ `LymowToolkitSetup-vX.Y.Z.msi` — kasuta seda

`.msi` on soovitatav paigaldaja. Windows Defender jätab selle rahule.

### `LymowToolkitSetup-vX.Y.Z.exe` — alternatiiv

Sama programm, teine paigaldaja vorming. See on **allkirjastamata**, nii et Windows Defender võib näidata
viirusehoiatust (sageli `Trojan:Script/Wacatac.H!ml`). **See on valehäire.** Tegu on teadaoleva
masinõppe iseärasusega, mis tabab seda tüüpi allkirjastamata paigaldajaid kogu tööstusharus — see ei
ole selle programmi eripära ja selles ei ole midagi pahatahtlikku. Ainus tõeline lahendus on tasuline
koodiallkirjastamise sertifikaat. `.msi` väldib hoiatust täielikult ja just seepärast on see vaikevalik.
Kui sul pole põhjust `.exe`-d eelistada, kasuta `.msi`-d.

## 2. Paigalda

Tee `.msi`-l topeltklõps ja järgi juhiseid. See vajab administraatoriõigusi, sest paigaldab
Windowsi teenuse.

Siin on, mida see tegelikult teeb:

| Mis | Kus |
|---|---|
| Programmifailid | `C:\Program Files\Lymow Toolkit` |
| Sinu andmed (sisselogimine, kaardid, varukoopiad, seaded) | `C:\ProgramData\Lymow` |
| Teenuse logi | `C:\ProgramData\Lymow\logs\service.log` |
| Windowsi teenus | **`LymowToolkit`** — käivitub automaatselt arvuti käivitumisel |
| Tulemüür | Sissetulevad reeglid **TCP 8787** (juhtpaneel) ja **UDP + TCP 8788** (WiFi-kaamera pilt sinu võrgu teistes arvutites olevatele brauseritele) jaoks, et telefonid ja teised arvutid sinu Wi-Fi võrgus selleni jõuaksid |
| Otseteed | Töölaud + Start-menüü: **Lymow Toolkit** (avab juhtpaneeli), **Lymow Tray** |

Sellega on kaasas oma Python, `go2rtc` (otsekaamera) ja `cloudflared` — midagi muud sa paigaldama ei pea.

## 3. Ava see

Tee topeltklõps otseteel **Lymow Toolkit** või ava brauseris:

```
http://localhost:8787
```

Seejärel järgi juhendit **[Esimene käivitus ja sisselogimine](First-Run-and-Sign-In-et)**.

**Telefonist või teisest arvutist** samas Wi-Fi võrgus kasuta hoopis arvuti kohtvõrgu aadressi —
käivita PowerShellis `ipconfig` ja kasuta seal näidatavat **IPv4 Address** väärtust, nt `http://192.168.1.50:8787`.
Vaata **[Juurdepääs eemalt ja sinu telefon](Remote-Access-and-Phone-et)**.

## Salveikoon

**Lymow Tray** on väike süsteemisalve haldur — see käivitub koos Windowsiga ja laseb sul teenust käivitada,
peatada ja taaskäivitada ning juhtpaneeli avada ilma teenuste konsooli puutumata.
See on lihtsalt juhtpaneel: **Toolkit töötab edasi olenemata sellest, kas salveikoon on avatud või mitte**,
sest tegeliku töö teeb ära `LymowToolkit` teenus.

## Hoia see töös

Ajastatud niitmised, kaitsed ja ajaloo salvestamine töötavad kõik sellest arvutist. Teenus
hoolitseb selle eest automaatselt — see käivitub arvuti käivitumisel ja töötab edasi **ilma avatud aknata
ja ilma avatud brauseri vahekaardita**. Lihtsalt ära lülita arvutit välja ajal, milleks oled niitmise
ajastanud, ja ära pane seda unerežiimi. (Unerežiimis arvuti ei käivita ajakava.)

## Teenuse käsitsi haldamine

Kui peaks vaja minema, siis **administraatoriõigustega** PowerShellis:

```powershell
Get-Service LymowToolkit          # is it running?
Restart-Service LymowToolkit
Stop-Service LymowToolkit
Start-Service LymowToolkit
```

Logid asuvad failis `C:\ProgramData\Lymow\logs\service.log`.

## Uuendamine

Laadi alla uuem `.msi` ja käivita see — paigalda otse vana peale, mis tahes versioon mis tahes
teise peale. Sinu sisselogimine, kaardid ja seaded kaustas `C:\ProgramData\Lymow` säilivad. Vaata
**[Uuendamine](Updating-et)**.

> **Tuled vanalt `.exe` versioonilt?** Eemalda kõigepealt vana `.exe` paigaldus
> Add/Remove Programs kaudu ja seejärel paigalda `.msi`.

## Eemaldamine

Settings → Apps → **Lymow Toolkit** → Uninstall. Vaata **[Eemaldamine](Uninstalling-et)** —
sealhulgas seda, kuidas kustutada oma salvestatud andmed, mille eemaldaja meelega alles jätab.

## Probleemid?

- **Leht ei laadi / „can't reach this site“** → teenus ei pruugi töötada. Kontrolli
  käsuga `Get-Service LymowToolkit` ja vaata **[Tõrkeotsing](Troubleshooting-et)**.
- **Töötab selles arvutis, aga mitte telefonist** → tulemüür või vale IP-aadress.
  **[Tõrkeotsing](Troubleshooting-et)** käib mõlemad läbi.
- **Defender märgistas `.exe`-faili** → vaata märkust 1. sammus; kasuta `.msi`-d.
