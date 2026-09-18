🌐 **🇬🇧 English** · [🇳🇱 Nederlands](Troubleshooting-nl) · [🇩🇪 Deutsch](Troubleshooting-de) · [🇫🇷 Français](Troubleshooting-fr) · [🇪🇸 Español](Troubleshooting-es) · [🇩🇰 Dansk](Troubleshooting-da) · [🇫🇮 Suomi](Troubleshooting-fi) · [🇸🇪 Svenska](Troubleshooting-sv) · [🇨🇿 Čeština](Troubleshooting-cs) · [🇸🇰 Slovenčina](Troubleshooting-sk) · [🇭🇺 Magyar](Troubleshooting-hu) · [🇪🇪 Eesti](Troubleshooting-et) · [🇱🇻 Latviešu](Troubleshooting-lv) · [🇱🇹 Lietuvių](Troubleshooting-lt) · [🇮🇹 Italiano](Troubleshooting-it) · [🇵🇹 Português](Troubleshooting-pt)

# Troubleshooting

Start here. Most problems fall into one of these buckets.

---

## The map looks wrong, or my mower is missing from it

**Before v1.49.1**, if your mower's own map had not arrived yet, the Toolkit could draw a **backup
you saved earlier** — sometimes months old — with nothing to mark it as such. It no longer does:
backups are only used for restoring. If the map cannot be shown, the Toolkit now tells you why
(asleep, reconnecting, another app holding your account's cloud connection, or an expired sign-in),
and when it shows the copy from your Lymow account it says how old that copy is.

**A missing mower icon** on an otherwise correct map was a separate fault, also fixed in v1.49.1: a
mower parked at its map's origin point reported its position in a way the map discarded. If the icon
is still absent after updating, the map will now say that no position has been reported — some
mowers only report one while mowing.

## "Refresh Token has expired" / the Toolkit looks connected but nothing works

Your Lymow sign-in ran out. Lymow's cloud gives every sign-in a lifetime of about a month and
nothing here can extend it.

**From v1.49** the Toolkit says so and shows the sign-in screen by itself, with your email and
region filled in — sign in and you are done. Tick **Stay signed in** while you are there and it
will not ask again ([how that is protected](First-Run-and-Sign-In)).

**On v1.48.2 and earlier** it had no way to tell you: the mower list failed, buttons did nothing,
and the fix was **Log out** (top right) and sign back in — the one action that cleared the saved
sign-in.

Nothing on the mower is affected, and your saved away-from-home link keeps working, so you can sign
in from wherever you are.

## 🌐 I can't open the dashboard at all

**1. Is it actually running?**

| Platform | Check |
|---|---|
| Windows | `Get-Service LymowToolkit` in PowerShell — or use the **Lymow Tray** icon |
| Linux | `sudo systemctl status lymow` |
| macOS | is the `./lymow` Terminal window still open? |
| Docker | `docker compose ps` and `docker compose logs --tail 50` |
| Home Assistant | the add-on page must say **Started** |

**2. Can the host itself reach it?**

```bash
curl -v http://localhost:8787
```

- **Works locally, fails from other devices** → firewall or wrong IP → section below.
- **Fails locally too** → check the logs:
  - Windows: `C:\ProgramData\Lymow\logs\service.log`
  - Linux: `sudo journalctl -u lymow -n 50`
  - Docker / HA: `docker compose logs --tail 50` / the add-on **Log** tab
  - Look for `Uvicorn running on http://0.0.0.0:8787` — if that line is missing, it never
    started, and the error above it says why.

**3. Using Docker and it works on `localhost` but is refused from your phone?**
You're almost certainly using the wrong compose file. Linux/NAS/Pi use `docker-compose.yml`;
macOS/Windows Docker Desktop use `docker-compose.desktop.yml`. See
**[Install with Docker](Install-Docker)**.

---

## 📱 Works on the computer, not from my phone

1. **Right address?** Use the computer's **LAN IP**, not `localhost`:
   `ipconfig` (Windows) · `hostname -I` (Linux) · System Settings → Wi-Fi → Details (macOS).
2. **Same Wi-Fi?** Phones love silently switching to cellular, or to a guest network that's
   isolated from the rest of the LAN.
3. **Firewall** — the usual culprit:
   - **Linux:** `sudo ufw status verbose`; if 8787 isn't allowed:
     `sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload`
   - **Windows:** accept the Docker/Windows prompt, or in an elevated PowerShell:
     `New-NetFirewallRule -DisplayName "Lymow 8787" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 8788`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8788`
     (The `.msi` installer adds these rules for you — if you removed them, this puts them back.
     8788 carries the WiFi camera picture to browsers on other PCs of your network.)
   - **macOS:** System Settings → Network → Firewall → allow incoming connections.

---

## 🔑 Sign-in problems

**My mower doesn't show up in the list.**
Nine times out of ten it's the **wrong region**. Use **Log out** in the header, then sign in
again choosing **US**, **Europe**, **Sydney**, or **Hong Kong** — whichever your Lymow account
was created in.

**Sign in with Google or Apple doesn't finish.**
- Viewing from a **phone or another computer**? The sign-in browser runs on the **toolkit
  computer**, so your phone's password manager can't autofill — type the password once.
- **Apple from a phone or another computer:** use your Apple Account email and password plus the
  6-digit code. Apple's **Sign in with iPhone** option is only offered when you sign in at the
  toolkit computer itself.
- The sign-in window **closing by itself** is normal. Go back to the toolkit tab; you're
  usually already signed in.
- On a **headless Linux server**, sign-in uses an on-box Chromium. If it couldn't be installed,
  use **email/password** instead — it needs none of this.
- See **[First Run and Sign-In](First-Run-and-Sign-In)**.

**I forgot my dashboard password.**
Use **Forgot password?** on the lock screen. It clears the password so you can set a new one, and for
safety it also signs the toolkit out of your Lymow account — so nobody can reach your mower with just
a new password. You sign in to Lymow again afterwards; your maps, backups and settings are kept.

Until you sign back in to Lymow, scheduled mows and the safety guards are stopped.

---

## 🔌 "Another app is using this account" / it keeps disconnecting

**The Lymow cloud allows one connection per account.** If the official phone app, a second
toolkit install (say a NAS *and* a Home Assistant add-on), or another integration is signed in
at the same time, they take turns kicking each other offline.

The toolkit detects this and handles it gracefully — it says so in the header, eases off
instead of fighting for the connection, and records every drop in the **Event log**. Commands
like the light toggle ride out a brief drop instead of failing.

**The fix:** run **one** toolkit instance, and close the official Lymow app when you're not
actively using it.

The header also distinguishes **"reconnecting…"** from a healthy idle connection, so you can
tell the difference between a real problem and a quiet one.

---

## 🎯 A zone mows with the wrong pattern or settings

Before v1.50.3, starting a mow could silently erase part of a zone's stored settings on the
mower (the mower replaces a zone's settings wholesale, and the Toolkit wrote only a subset) — a
custom-angle zone would mow the global pattern instead. v1.50.3 fixes the writes, but a zone
that was already wiped stays wiped until it is written again: **open that zone's settings and
press Save once**. The event log then shows "Zone settings sent" and "Zone settings confirmed on
the mower" with everything the zone will actually use.

## 📷 The camera won't start

1. **Is the mower awake?** A docked, sleeping mower can't power the camera. Wake it, and try
   with the mower **off the dock**.
2. **Wi-Fi vs 4G.** The free Wi-Fi camera path only works when the **toolkit is on the same
   network as the mower**. Installed elsewhere, the camera always uses **4G — cellular data**.
   The status line tells you which one you're on.

2b. **YOUR ROUTER MUST ALLOW MULTICAST.** This is the single most common cause of "the Wi-Fi camera
   never connects, it always falls back to 4G" — and it looks exactly like a broken camera, on the
   Toolkit **and** on the official Lymow app. The Wi-Fi camera is a **direct link between your
   phone/PC and the mower**, and the two find each other using **multicast** (mDNS). If your router
   blocks or prunes multicast between wireless devices, they can never meet, so the picture never
   starts. Check these on your router (names vary by brand):

   | Setting | Set it to |
   |---|---|
   | **Enable multicast routing** (LAN → IPTV) | **Enable** |
   | **IGMP Snooping** (Wireless → Professional) | **Enable** |
   | Default IGMP version | IGMP v3 |
   | Enable Fast Leave | Enable |

   A working example (Asus/Asuswrt-Merlin): *multicast routing = Enable, IGMP Snooping = Enable,
   IGMP v3, Fast Leave = Enable, UDP Proxy = 0*. **Turning IGMP Snooping OFF breaks the Wi-Fi
   camera** — it must be ON, together with multicast routing.

   Also make sure the mower and your phone/PC are on the **same network** — not a Guest or IoT
   network, which most routers deliberately isolate from everything else.

   Nothing is wrong with your mower or the Toolkit when this happens: **4G keeps working** because
   it goes out through the cloud instead of across your own network.

2c. **A WEAK Wi-Fi signal is a different problem.** If the Toolkit says *"Wi-Fi signal too weak for
   video"* with a reading at or below **-75 dBm**, no router setting will help — the mower's own
   Wi-Fi is too weak to carry a video stream from where it is standing. Move the mower closer, add
   an access point / extender near the lawn, or use 4G for the camera. (Telemetry and commands are
   tiny and survive a weak link long after video stops.)
3. **Forcing it.** The **Camera link** control (Auto / Wi-Fi / 4G) lets you pick. If your
   mower only ever runs on cellular, set **4G**. The choice is per mower and shared by the
   Remote tab, the Overview camera and the grid, on every device you sign in from.
3b. **A refused picture says why.** When the Toolkit will not show a WiFi picture, the status
   names the reason — for example that the mower has not reported its own address yet and the
   cloud's record for it is another mower's — and it retries by itself once the mower answers.
   The generic "same network / multicast" advice only appears when nothing answered at all.
3c. **"Via Toolkit" is the relay** (v2.1.8). Away from home, through Home Assistant or Nabu Casa, or when
   the direct link did not form, the Toolkit fetches the camera over your home network and relays it to you.
   If the status says *"WiFi via Toolkit refused: …"* the words after it are the Toolkit's own reason —
   for example the data drive being full (the Toolkit names its free space). An iPhone showing **"Tap to
   start the live picture"** means the phone itself blocked autoplay (Low Power Mode): tap it. A Windows
   PC on a plain `http://` page plays the relay over WebRTC through the Toolkit computer's port 8788; *"could
   not reach the Toolkit computer's video port"* means that port is blocked on the Toolkit computer's
   firewall (the Windows installer opens it; Docker Desktop needs the `8788` mappings from the compose file).
4. **It retries once by itself** on 4G, then says plainly that it couldn't start rather than
   spinning forever. A feed that drops mid-stream says **"connection lost"**.
5. **On macOS or Linux, before v1.44.0, the Wi-Fi camera never worked at all.** A component it
   needs (ffmpeg) was not installed, so it silently fell back to **4G — cellular data**, on every
   session. Updating fixes it — and from v1.50.2 ffmpeg is not used at all: the Wi-Fi camera runs on
   a much smaller helper (go2rtc) that the installer sets up for you, telling you if it cannot.
6. **On macOS, install with `sudo`.** Without it the Toolkit runs as an ordinary background app,
   and macOS blocks those from reaching devices on your own network — the camera fails with
   **"No route to host"** even though the mower is reachable. See
   **[Install on macOS](Install-macOS)**.

From v1.44.0 the Toolkit says *why* the camera failed instead of always blaming Wi-Fi — a missing
component, an unreachable mower and a refused stream now read differently.

See **[Remote Tab](Remote-Tab)**.

---

## 🌍 The QR code only shows my local IP address

The phone screen shows `http://192.168.x.x:8787` and the away-from-home link never appears.

The away link needs a small helper program. It is included on Windows, Docker and Home Assistant,
and downloaded when you install on **Linux or macOS** — so if that download did not finish, away
access could never start. Before **v1.46.3** nothing said so, which is what made this look like the
link was simply slow.

**Update to v1.46.3 or newer.** The toolkit installs the helper itself at startup and each time you
switch away access back on, checks it works before using it, and the phone screen now tells you
whether it is downloading or why it cannot start. There is nothing to install by hand.

Two other things worth checking: you must be **signed in to your Lymow account** for the link to be
created, and the **Away access** switch (next to the QR button) must be on. Full detail in
**[Remote Access & Phone](Remote-Access-and-Phone)**.

---

## 🔁 The Away access mark flickers between Starting and Service not running

The mark beside the **Away access** switch alternates between ⌛ Starting and ❌ Service not running every
few seconds, yet the mower-xxxx address still opens on your phone.

Before **v2.5.1-beta** the relay kept only one key per Lymow account. With two toolkits signed in to the same
account — a Home Assistant add-on and a PC, or a new PC while the old one still runs — each one threw the
other off the relay about every 30 seconds, and your address kept working from whichever held it at that
moment. The flickering toolkit was the one being refused.

**Update to v2.5.1-beta or newer.** Both toolkits now stay registered, and the mark says what is actually
happening: **Key rejected by the relay — re-registering** heals itself within about 30 seconds; **Address in
use by another Toolkit on this account** means the other toolkit holds your address (only one can at a
time, and this one checks again every 30 seconds); **Relay unreachable** means this computer cannot reach the
relay server right now. If you only meant to run one toolkit, sign out of — or uninstall — the one you no
longer use. Full detail in **[Remote Access & Phone](Remote-Access-and-Phone)**.

---

## 🗓️ A scheduled mow didn't run

In order of likelihood:

1. **The toolkit wasn't running** — computer off, asleep, service stopped, container down.
   Schedules fire from *your computer*. This is the number-one cause.
2. **Time zone** — **Settings → Time zone** (its own section since v1.45.0); schedules fire at
   that local time, not the time zone of the browser or of the machine hosting the Toolkit.
3. **The mower couldn't start** — docked with a fault, low battery, or rain with "mow in rain"
   off.
4. **A chained same-day task** was still waiting on the previous mow to finish.
5. **Connection contention** — see the section above.

The **Event log** in **[Advanced Data](Advanced-Data-Tab)** says which one it was.

---

## 🌱 Freshness / Calendar looks wrong or slow

**It takes a while on first open.** It's reading your **real** mow history from the Lymow
cloud, page by page. It warms up as soon as you connect and caches afterward. Leaving the
toolkit running keeps it warm.

**A zone I mowed is still red.** Freshness only credits zones that a **completed** mow actually
reported cutting — it never guesses. An interrupted mow, or a mow that reported no zone list,
colors nothing. This is deliberate: an over-optimistic green is worse than a stale red.

**Everything is green / everything is red.** Check your day thresholds in
**[Settings](Settings-Tab)**, and try toggling **Advanced** (which folds in every mower on the
account). If it's still clearly wrong, that's worth
[reporting](Reporting-Bugs-and-Security).

---

## 🖌️ The mowed-area paint looks wrong

- **Almost nothing painted, even though progress says 50-60%?** That was a bug, fixed in
  **v1.45.1** — [update](Updating). Before that the Toolkit drew the mower's report as a thin
  trail of points rather than the areas it describes, so only narrow strips filled in and the
  open lawn looked untouched.
- **Paint looks much thinner than it used to?** That is deliberate, from **v1.45.2**. It used to be
  drawn about four times too wide — a band roughly 1.7 m across for a mower that cuts 16 inches — which
  covered up gaps. It is now drawn at the mower's true cut width, so missed strips and overlap show up
  honestly. The filled-in mowed area itself is unchanged; it comes straight from the mower.
- **Green everywhere except a few patches inside a zone?** Those patches are correct — the mower
  reports the bits it had to skip (obstacles, ground it couldn't reach), and the Toolkit shows
  them instead of pretending the zone is solid.
- **A finished zone now shows gaps where it used to go solid green?** That is deliberate, from
  **v1.48.2**. Finishing a zone used to fill its entire shape in, which painted over ground the
  mower never actually reached. The map now shows only what the mower reported cutting, so a
  finished zone can look patchy — and where it does, the lawn is patchy too.
- It shows the **current mow session** and **wipes automatically when a new mow starts** —
  from the toolkit, the official app, or a schedule.
- The **🗑️ button** erases it permanently until you mow again; that erase survives restarts.
- Turning the **Mowed** toggle off only **hides** it — recording continues.
- Painting only happens where the mower actually mows, so channels show blue and no-go areas
  stay empty. That's correct, not a bug.

---

## ⏸️ The mower keeps pausing (or never pauses)

**It pauses constantly in one spot.** That spot is telling you something real — check
**[Link heat and Precision heat](RTK-and-Link-Heat-Maps)** for it. If the mower genuinely tracks
fine there on its camera, set that zone or channel to **Only on a full drop** or **Never pause
here** (link guard), or give it a looser precision limit. Set it for *that spot*, not globally.

**It pauses the moment a mow starts, even with "Skip near the dock" set.** Fixed in v1.41. Two
separate faults: the setting was never applied at the dock, and the precision guard's value was never
saved so it reset to 0 on every reconnect and restart. Update, then re-check the value is still there
after a restart.

**It won't leave the dock.** If the dock sits in a garage, barn, or tight against the house, the
fix and the radio link are both poor right there. Turn up **Skip near the dock** — both guards have
one, up to 100 m.

**It paused seconds after leaving the dock with "GPS only" on screen, and the official app said
Fixed.** Before v2.2.2 the precision guard judged the mower's positioning flag alone, and that flag
reads GPS only for 5 to 30 seconds after every departure while the RTK receiver stays Fixed at
centimeter precision. Since v2.2.2 the verdict comes from both readings, so update. If it still
happens, open the RTK logs: a row with **Fix q** 1 and **RTK** 2 is that blip, vouched for by the
receiver; a row with **Fix** 0 or 1 and **RTK** 0 is a real loss of fix at that spot.

**I set a loose limit and it still pauses.** On versions before v1.39, a very poor reading made the
toolkit weigh most of the property at once and apply the strictest limit it found anywhere, so a
loose limit set for that exact spot could never take effect. Update. Also check nothing *overlapping*
that spot has a stricter setting — strictest always wins.

**It never pauses.** Confirm the guard's master switch is on in the ⚙️ window, and that the toolkit
is actually running — guards only work while it is.

**Random pauses, both RTK guards off, nothing from the official app, Resume always works.** That was
the resistance rule. The mower reports "stuck — escaping" whenever it backs up and turns to get past
something, and every version before v2.2.3 paused it the instant that state appeared — cutting off a
maneuver the mower would have finished on its own — and with Auto-resume off it then sat Paused with
no fault code (so no app notification). Poor-RTK spots make it worse: the mower veers and slips more
there. Since v2.2.3 the rule gives the mower **30 seconds** to free itself first, the way the official
app does. Update, then open the event log: every **Mowing paused** line now says **who paused it**
— the Toolkit (and which rule, guard or button), or "not commanded by the Toolkit", which means the
mower paused itself or another app did. That line is the first thing to read for any pause you did
not expect.

## 🎮 Remote control ended my mow

Fixed in v1.41. Leaving manual control used to cancel the mow and discard its progress. It now
**pauses** the mow instead, so you press **Resume** and it carries on.

Since v2.2.3 that pause only happens when the mower really was under remote control. Home Assistant's
stop, dock and cancel actions also step the mower out of remote mode to be sure, and before v2.2.3 that
step paused a mower that was simply mowing. The event log says either **Left remote control — mow paused**
or **Left remote control — the mow was not paused**.

## 🔒 "Update check failed — certificate verify failed"

Fixed in **v1.48.2**. If you are on an earlier version you will need to update by hand once (grab
the installer from the [latest release](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest));
after that, in-app updates work normally.

The Toolkit could sign in, show your mower and run perfectly, yet fail to check for or install
updates with a certificate error — and its own message unhelpfully suggested an antivirus or proxy
was to blame. Usually neither was. Different parts of the Toolkit checked internet certificates
against different lists, and the part handling updates used one that is empty on some installs.
Every connection now uses the same verified list, **added to whatever your computer already
trusts**, so nothing that worked before stops working.

If your workplace or antivirus genuinely does inspect secure connections, its certificate is in
nobody's standard list. Save that certificate to a file and set **`LYMOW_CA_BUNDLE`** to its path:

- **Windows:** `setx /M LYMOW_CA_BUNDLE "C:\ProgramData\Lymow\corporate-root.pem"` then restart
  the Lymow service.
- **Linux/macOS:** add `LYMOW_CA_BUNDLE=/path/to/root.pem` to the service environment and restart it.
- **Docker:** `-e LYMOW_CA_BUNDLE=/data/root.pem` with the file inside your mounted `./data`.

If the file cannot be read, the Toolkit says so rather than quietly ignoring it.

---

## ⚙️ A setting won't stick

- **Map settings require an idle mower.** Cut angle, spacing, mow order, perimeter laps and
  friends are written into the map, and the mower must not be mowing.
- **Check the per-zone rule.** Nothing selected = **global**. Zones selected = only the values
  that differ from the global become **those zones'** custom settings. If a setting seems to
  "revert", you may be looking at a different scope than you saved, or a global save chose
  **Override zones**. See **[Cutting Settings](Cutting-Settings-Explained)**.
- **Per-zone settings are stored on the mower**, so they hold whether or not the toolkit is
  running. **Map config scan** (Settings → Advanced) lists, for every zone, what it stores on its
  own and what it will mow with.
- Every map write is **read back and confirmed**. If it didn't apply, the toolkit tells you
  instead of claiming success.

---

## 🪟 Windows Defender flagged the installer

The unsigned **`.exe`** can trigger a false positive (often `Trojan:Script/Wacatac.H!ml`). It's
a known machine-learning quirk affecting unsigned installers industry-wide. **Use the `.msi`**
— that's exactly why it's the default. See **[Install on Windows](Install-Windows)**.

---

## The version shows 0.0.0

Something went wrong with the install or the container build. Reinstall from the
[latest release](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest), and if
it persists, [report it](Reporting-Bugs-and-Security).

---

## Still stuck?

1. Grab your **version** (header) and a **📋 Copy** of the **Event log** from
   **[Advanced Data](Advanced-Data-Tab)**.
2. Ask in the [Facebook group](https://www.facebook.com/share/g/1Jc7YfPStf/), or open an
   [issue](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).
3. **Don't paste** your account login or raw map/GPS data anywhere public.
