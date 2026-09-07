🌐 **🇬🇧 English** · [🇳🇱 Nederlands](FAQ-nl) · [🇩🇪 Deutsch](FAQ-de) · [🇫🇷 Français](FAQ-fr) · [🇪🇸 Español](FAQ-es) · [🇩🇰 Dansk](FAQ-da) · [🇫🇮 Suomi](FAQ-fi) · [🇸🇪 Svenska](FAQ-sv) · [🇨🇿 Čeština](FAQ-cs) · [🇸🇰 Slovenčina](FAQ-sk) · [🇭🇺 Magyar](FAQ-hu) · [🇪🇪 Eesti](FAQ-et) · [🇱🇻 Latviešu](FAQ-lv) · [🇱🇹 Lietuvių](FAQ-lt) · [🇮🇹 Italiano](FAQ-it) · [🇵🇹 Português](FAQ-pt)

# FAQ

## The basics

**What is this?**
A free companion dashboard for the Lymow One. You run it on your own computer; it signs in
with your Lymow account and controls your real mower — plus it adds a scheduler, a mow-history
calendar, a freshness map, RTK and radio-link heat maps, and automatic safety guards.

**Is it made by Lymow?**
No. It's an independent community project — **not affiliated with, endorsed by, or supported by
Lymow**. Don't ask Lymow support about it.

**Does it cost anything?**
No. It's free and open source (GNU AGPL v3).

**Does it replace the official app?**
No — it complements it. Mapping (drawing, splitting, merging zones) still happens in the
official app. Everything else is generally nicer here.

**Will it void my warranty?**
It talks to your mower the same way the official app does, using your own account. But you are
responsible for complying with your warranty terms and local laws. See
**[Safety and Disclaimer](Safety-and-Disclaimer)**.

---

### Can I use the Toolkit in my own language?

Yes. Settings → **Language** offers 17 languages, and the sign-in screen has the same selector.
The choice is saved on the server, so every device that opens the Toolkit follows it. Wiki pages
that exist in your language are linked from the 📚 button in your language; pages not translated yet
open in English. See [Settings](Settings-Tab#-language-).

## Running it

**Does my computer have to stay on?**
**Yes, for anything automatic.** Scheduling, the safety guards, the heat maps, and history
capture all run from your computer. The **browser tab does not need to be open** — but the
program does need to be running.

**What's the best machine to run it on?**
Something always on and quiet: a Raspberry Pi, a NAS, or Home Assistant. A desktop PC works
fine if you don't sleep it.

**Does it have to be on the same network as the mower?**
**No** — everything runs through the cloud. The **one** exception is the free Wi-Fi camera
path. Install it elsewhere and the camera always uses **4G/cellular data**. See
**[Remote Tab](Remote-Tab)**.

**Can I run it on two computers at once?**
Not really — the Lymow cloud allows **one connection per account**, so two instances (or one
instance plus the official app) will take turns kicking each other offline. Pick one.

**Does it work with multiple mowers?**
Yes. Pick the mower in the header. Each mower's map is kept strictly isolated so a command can
never hit the wrong one.

**Which regions are supported?**
US, Europe, Sydney, and Hong Kong — pick the one your Lymow account belongs to.

---

## Safety and control

**Can it mow while I'm away?**
Yes — that's what scheduling is for. But please read
**[Safety and Disclaimer](Safety-and-Disclaimer)**: a robot with blades running unsupervised is
your call and your responsibility.

**What happens if my internet drops mid-mow?**
The mower keeps mowing — it's autonomous. What stops is the toolkit's *supervision*: guards
can't pause it and you can't see it. When the connection returns, the toolkit reconnects and
picks up the history.

**Will the blades spin if the camera cuts out during remote control?**
No. Manual blade spin in the Remote tab is only allowed **while a live camera picture is
arriving**, enforced by the toolkit itself. Lose the video and the blades stop. Normal
autonomous mowing is unaffected.

**Can it stop the mower if the GPS goes bad?**
Yes — that's the **RTK precision guard**, with a separate **link guard** for when the radio
connection to the base station drops. See
**[Safety Guards](Safety-Guards-and-Auto-Recovery)**.

---

## Features

**Why is blade speed shown as Eco/Standard/Power/Turbo instead of RPM?**
Because that's what the mower actually accepts — four levels. Earlier versions offered an RPM
number that the mower clamped to maximum, meaning the blade ran at **Turbo all the time**.
Showing names is honest. The *measured* RPM is in
**[Advanced Data](Advanced-Data-Tab)** diagnostics.

**Why can't I change mowing speed during a mow?**
There's no cloud command for it — in the official app that control is Bluetooth-only. Mowing
speed applies at the **start** of a mow. The toolkit doesn't show a slider that would do
nothing.

**Why does it say "precision" and not "accuracy"?**
Because they're different things, and the number the mower reports is the first one. **Precision**
is how tightly the mower believes it knows its position — the ±0.02 m figure. **Accuracy** is how
close that position actually is to where the machine really is. You can be extremely precise and
completely wrong: a confident fix that's three feet off is precise and inaccurate. The toolkit only
ever sees the mower's own precision estimate, so that's what it calls it.

**Can I set the guards differently in different parts of my yard?**
Yes — both of them, per zone and per channel. Precision limits can be looser in the open and
stricter by a road; the link guard can be told to ignore weak links, or not to pause at all, in a
confirmed LoRa dead spot where the mower tracks fine on its camera. Where zones overlap, the
strictest setting wins. See **[RTK and Link Heat Maps](RTK-and-Link-Heat-Maps)**.

**My dock is inside a garage and the mower won't leave. What do I set?**
Turn up **Skip near the dock** — available for both the precision guard and the link guard, up to
15 m. Inside that radius the guards stay quiet, which is correct: Lymow's own docking and
departure use the camera, not the satellite fix.

**I opened a settings window just to look and now my settings changed.**
Use **Cancel** instead of Done — every settings window has one, and it puts everything back exactly
as you found it, including map colors and overlay switches. (These windows apply changes live so
the map preview updates as you drag, which is why Cancel exists.)

**Why does a zone stay red in Freshness even though I mowed it?**
Freshness only credits zones that a **completed** mow actually reported cutting. It never
guesses. An interrupted mow doesn't count.

**Why is the satellite photo offset from my zones?**
Satellite imagery is generally a few feet out. Use **🔓 Lock / align imagery** to drag the
*photo* into place — **your zones never move**. The alignment is one setting per location, shared
by every mower there, every browser and the camera mini-maps.

**Can I mow zones from two different maps in one run?**
Yes — **Use Multiple Maps**. Both maps must share the same dock and RTK base. The official app
can't do this at all.

**Can I rename a zone without Bluetooth?**
Yes, over the cloud, and the toolkit reads the map back to confirm it applied. The rename
shows in the official app too.

**Does it support Perimeter-only or Interior-only mowing?**
Mow order offers **Interior first**, **Perimeter first**, and **Interior only**. See
**[Cutting Settings](Cutting-Settings-Explained)**.

**Can I export my data?**
Yes — RTK logs export to CSV/TXT, the Event log has a **📋 Copy**, and map backups can be
downloaded as a `.zip` from a desktop browser.

---

### Why does my Wi-Fi camera always switch to 4G?

Almost always your **router's multicast settings**. The Wi-Fi picture goes straight from your
phone/PC to the mower, and the two find each other using multicast — so if the router blocks it,
they never meet and the camera falls back to 4G (which goes through the cloud instead).

Turn **both** of these ON: **multicast routing** (usually LAN → IPTV) and **IGMP Snooping**
(usually Wireless → Professional). Turning IGMP Snooping off breaks the Wi-Fi camera.

You can tell this is the cause when the **official Lymow app's Wi-Fi camera also fails** — it
needs the same thing. Details and a known-good example: **[Troubleshooting](Troubleshooting)**.

Since v2.1.8 the Toolkit tries its own relay first ("WiFi via Toolkit": the Toolkit fetches the camera
over your home network and passes it on to you), so a router that blocks multicast usually still gets a
WiFi picture — 4G is only the last resort.

## Privacy and security

**Where do my credentials go?**
To the Lymow cloud, the same as the official app. They're stored on **your** machine. Nobody
else receives them.

**Is my data sent anywhere?**
No third-party analytics, no telemetry to the project. Your map, history, and settings stay in
the toolkit's data folder on your computer.

**Is the remote link safe?**
It exposes your dashboard to the internet, protected by your dashboard password. Use a strong,
unique one, or stick to LAN/VPN access. It's off unless you enable it. See
**[Remote Access](Remote-Access-and-Phone)**.

**Why does Windows Defender flag the .exe?**
Unsigned-installer false positive. Use the **`.msi`**. Details in
**[Install on Windows](Install-Windows)**.

---

## Updates and support

**How do I update?**
Re-download from the [latest release](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)
and install over the top. Your data is kept. See **[Updating](Updating)**.

**How do I know what changed?**
**[Release History](Release-History)** — written in plain English.

**Where do I get help?**
The [Facebook group](https://www.facebook.com/share/g/1Jc7YfPStf/) for questions,
[issues](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose) for bugs, and
a [private advisory](https://github.com/AppGuy77/lymow-toolkit-v2-beta/security/advisories/new)
for security problems. See **[Reporting Bugs](Reporting-Bugs-and-Security)**.

**Can I contribute or request a feature?**
Yes — open a
[feature request](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).
Real-world feedback on **fault recovery** is especially valuable: which error code, and what
happened.
