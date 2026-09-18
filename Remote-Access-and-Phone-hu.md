🌐 [🇬🇧 English](Remote-Access-and-Phone) · [🇳🇱 Nederlands](Remote-Access-and-Phone-nl) · [🇩🇪 Deutsch](Remote-Access-and-Phone-de) · [🇫🇷 Français](Remote-Access-and-Phone-fr) · [🇪🇸 Español](Remote-Access-and-Phone-es) · [🇩🇰 Dansk](Remote-Access-and-Phone-da) · [🇫🇮 Suomi](Remote-Access-and-Phone-fi) · [🇸🇪 Svenska](Remote-Access-and-Phone-sv) · [🇨🇿 Čeština](Remote-Access-and-Phone-cs) · [🇸🇰 Slovenčina](Remote-Access-and-Phone-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](Remote-Access-and-Phone-et) · [🇱🇻 Latviešu](Remote-Access-and-Phone-lv) · [🇱🇹 Lietuvių](Remote-Access-and-Phone-lt) · [🇮🇹 Italiano](Remote-Access-and-Phone-it) · [🇵🇹 Português](Remote-Access-and-Phone-pt)

# Távoli elérés és a telefonja

Két különböző dolog, amelyeket gyakran összekevernek:

1. **A saját Wi-Fi-hálózatán** — érje el a Toolkitot a `http://<computer-IP>:8787` címen. Azonnal működik,
   semmi nem hagyja el a hálózatát.
2. **Otthonról távol** — egy ingyenes, biztonságos hivatkozás, amely bárhonnan működik, **fiók létrehozása,
   routerbeállítás és portátirányítás nélkül**.

## A saját otthoni Wi-Fi-hálózatán

Keresse meg a Toolkitot futtató számítógép címét:

| Operációs rendszer | Hogyan |
|---|---|
| Windows | `ipconfig` a PowerShellben → **IPv4 Address** |
| macOS |  → Rendszerbeállítások → Wi-Fi → Részletek |
| Linux | `hostname -I` vagy `ip addr` |
| Home Assistant | a Home Assistant gépének IP-címe |

Ezután a telefonján (ugyanazon a Wi-Fi-n): `http://<that-IP>:8787`.

Ha nem sikerül a kapcsolat, szinte mindig a gazdagép **tűzfala** az ok — lásd:
**[Hibaelhárítás](Troubleshooting-hu)**.

## Otthonról távol — az állandó hivatkozás

A **[Beállítások](Settings-Tab-hu)** → telefon és távoli elérés részben a Toolkit ad egy hivatkozást, amely az
interneten keresztül bárhonnan működik.

- **Állandó.** A cím **ugyanaz marad** a fűnyíró vagy a Toolkit újraindítása után is. (A régebbi verziókban a
  cím minden újraindításkor megváltozott, ettől szűntek meg működni a mentett QR-kódok. Ez javítva van.)
- **Megjelenítés előtt ellenőrizve.** A Toolkit ellenőrzi, hogy a hivatkozás valóban létrejön-e, mielőtt
  megjelenítené a QR-kódot — így soha nem olvas be halott hivatkozást.
- **Nincs fiók, nincs routerbeállítás.** A számítógépe *kifelé* tárcsáz; semmi nincs portátirányítva.
- **Továbbra is az irányítópult jelszava mögött.** A hivatkozás nem szünteti meg a hitelesítést.

## Az otthonon kívüli elérés kikapcsolása

Vannak, akik inkább azt szeretnék, hogy a Toolkit **csak** a saját hálózatukról legyen elérhető — például ha már
VPN-t használnak a hazajutáshoz. Erre van egy kapcsoló, közvetlenül a **QR** gomb mellett, az irányítópult tetején
lévő sávban, **Távoli elérés** felirattal. Alapból **be** van kapcsolva.

**Mit tesz valójában a „ki”.** Nem csak elrejti a hivatkozást — **leállítja az otthonon kívüli alagutat**. A
`mower-xxxx.lymowtk.cc` cím mindenki számára megszűnik működni, Önnek is, és semmi nem érhető el Öntől az
internetről. A telefonos QR ekkor az otthoni címét (`http://your-ip:8787`) adja meg, és semmi mást.

**A VPN továbbra is működik.** A kapcsoló kikapcsolt állapotában is elérheti a Toolkitot VPN-en keresztül, mert a
VPN a telefonját az otthoni hálózatára helyezi — az otthoni cím egyszerűen működik, minden további beállítás
nélkül.

**Nem kapcsolhatja ki, amíg távol van.** Ha az irányítópultot *a távoli hivatkozáson keresztül* nézi, a kapcsoló
ki van szürkítve, így nem vághatja el véletlenül a saját kapcsolatát. Tegye ezt otthonról, vagy a VPN-en
keresztül.

**A visszakapcsolás bárhonnan működik** — a távoli hivatkozás néhány másodpercen belül magától visszatér.

**Mit jelent a kapcsoló melletti jel.** ✅ a távoli link él. ⌛ **Indítás** — csatlakozik. A piros ❌ rövid okkal érkezik: „**A relé elutasította a kulcsot — újraregisztrálás**” körülbelül 30 másodpercen belül magától rendbe jön. „**A címet e fiók egy másik Toolkitje használja**” azt jelenti, hogy egy ugyanabba a Lymow-fiókba bejelentkezett második Toolkit — például egy Home Assistant-bővítmény és egy PC — már birtokolja a címét; egyszerre csak egy teheti, és ez 30 másodpercenként újra ellenőrzi, majd átveszi, amint a másik eltűnik. „**A cím visszavétele a Toolkit egy régi példányától** azt jelenti, hogy az előző verzió által ezen a számítógépen hátrahagyott alagút még tartotta a címet, és az új verzió most visszaveszi, ami néhány másodpercet vesz igénybe. **A relé elutasította ezt a címet — újraregisztrálás** azt jelenti, hogy a cím mögött nincs senki, és a relé még nem ismeri ennek a Toolkitnek a kulcsát hozzá; magától újraregisztrál. **A relé nem érhető el**” azt jelenti, hogy ez a számítógép most nem éri el a relészervert. „**A szolgáltatás nem fut**” azt jelenti, hogy az otthonon kívüli hozzáférés ki van kapcsolva, vagy a segédprogramja nem fut ezen a számítógépen.

**Megjegyzi.** A beállítás túléli az újraindításokat, az újratöltéseket és a frissítéseket. Ha kikapcsolja,
kikapcsolva marad, amíg vissza nem kapcsolja.

## Adja hozzá a telefonja kezdőképernyőjéhez

1. Nyissa meg a Toolkitot a telefonján — olvassa be a **QR-kódot** a Beállításokban, vagy írja be a címet.
2. Használja a böngészője **Hozzáadás a kezdőképernyőhöz** funkcióját:
   - **iPhone/iPad (Safari):** Megosztás gomb → *Hozzáadás a kezdőképernyőhöz*
   - **Android (Chrome):** ⋮ menü → *Hozzáadás a kezdőképernyőhöz* / *Alkalmazás telepítése*
3. Mostantól úgy viselkedik, mint egy alkalmazásikon — teljes képernyő, böngészőkeret nélkül.

Olvassa be egyszer a QR-kódot, és mentse el. Továbbra is működni fog.

## 🔒 Biztonság — kérjük, olvassa el ezt a részt

Az otthonon kívüli hivatkozás **az internetről** teszi elérhetővé az irányítópultját. Továbbra is az irányítópult
jelszava védi, de mostantól az a jelszó az egyetlen dolog az internet és egy késekkel felszerelt gép között.

- **Használjon erős, egyedi irányítópult-jelszót.** Ne olyat, amit máshol is használ.
- **A csak LAN vagy a VPN biztonságosabb.** Ha valójában soha nincs szüksége otthonon kívüli elérésre, ne
  kapcsolja be a távoli hivatkozást. Ha kényelmesen kezel egy VPN-t az otthoni hálózatába, az a legbiztonságosabb
  megoldás mind közül.
- **Kapcsolja ki, amikor nincs rá szüksége.** Használja a **Távoli elérés** kapcsolót a QR gomb mellett (lásd
  [feljebb](#turning-away-from-home-access-off)) — a kikapcsolás teljesen leállítja az alagutat, és egy VPN
  továbbra is bejuttatja.
- **A hibás jelszavak korlátozva vannak.** Öt sikertelen bejelentkezés 15 percre kizárja az adott eszközt. Ez
  eszközönként érvényes, így aki a távoli hivatkozását próbálgatja, nem tudja *Önt* kizárni.
- **Aki rendelkezik a hivatkozással és a jelszavával, az irányíthatja a fűnyíróját.** Kezelje ennek megfelelően.

Nincs megosztott fiók, és nincs harmadik fél szolgáltatása, amely a Lymow-belépési adatait tárolná — a hivatkozás
pusztán az *Ön* Toolkitjához alagutaz —, de a kitettség valós, ezért tegye erőssé a jelszót.

### Kikapcsolása

Kapcsolja ki a távoli hivatkozást a **[Beállítások](Settings-Tab-hu)** oldalon. Linuxon és macOS-en a segédalkalmazás
telepítését a telepítéskor teljesen ki is hagyhatja:

```bash
sudo LYMOW_NO_REMOTE=1 bash install.sh
```

A LAN-elérést ez egyik esetben sem befolyásolja.

## Szükséges ez az ütemezéshez?

**Nem.** Az ütemezések a Toolkitot futtató számítógépről indulnak, függetlenül attól, hogy látja-e az
irányítópultot. A távoli elérés kizárólag arra való, hogy *Ön* máshonnan megnézhesse és gombokat nyomhasson.

## Hibaelhárítás

**A QR-kód vagy a hivatkozás nem jelenik meg.**
Akkor jelenik meg, ha be van jelentkezve a Lymow-fiókjába, és csak azután, hogy a Toolkit ellenőrizte a
hivatkozás létrejöttét. Adjon neki egy pillanatot az indítás után.

Ha a telefon képernyője továbbra is csak az **otthoni WiFi-címét** (`http://192.168.x.x:8787`) mutatja, olvassa
el, mi áll alatta — a **v1.46.3-tól** megmondja, hogy a távoli elérés segédalkalmazása még letöltés alatt áll-e,
vagy miért nem tud elindulni a távoli elérés.

Ez a segédalkalmazás a Windows, a Docker és a Home Assistant esetén be van építve, Linuxon és macOS-en pedig
**letöltésre kerül**. Ha ez a letöltés nem fejeződött be a telepítéskor, a távoli elérés soha nem tudott
elindulni — a v1.46.3 előtti verziókban minden üzenet nélkül. **Frissítsen a v1.46.3-ra vagy újabbra**: a Toolkit
maga telepíti a segédalkalmazást indításkor, és minden alkalommal, amikor visszakapcsolja a távoli elérést.
Semmit nem kell kézzel telepíteni.

A közvetlen ellenőrzéshez, a Toolkitot futtató gépen:

```bash
curl -s localhost:8787/api/remote | grep -o '"cloudflared":"[a-z]*"'
```

Az `"ok"` azt jelenti, hogy a segédalkalmazás rendben van, és a probléma máshol van; a `missing`, `broken` vagy
`failed` maga a segédalkalmazás. A telepítő azt is beírja, mit tett, a Toolkit mappáján belüli
`vendor/cloudflared/install.log` fájlba.

**Működött, most nem.**
Ellenőrizze, hogy a Toolkit még fut-e, és a gépnek van-e internete. Ha az internetkapcsolata megszakadt, a
hivatkozás magától újra létrejön, amint visszatér.

**Inkább egyáltalán nem használnám.**
Lásd a fenti „Kikapcsolása” részt — a LAN-elérés továbbra is jól működik.

Bővebben: **[Hibaelhárítás](Troubleshooting-hu)**.
