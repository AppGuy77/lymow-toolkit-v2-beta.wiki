🌐 **🇬🇧 English** · [🇳🇱 Nederlands](Remote-Tab-nl) · [🇩🇪 Deutsch](Remote-Tab-de) · [🇫🇷 Français](Remote-Tab-fr) · [🇪🇸 Español](Remote-Tab-es) · [🇩🇰 Dansk](Remote-Tab-da) · [🇫🇮 Suomi](Remote-Tab-fi) · [🇸🇪 Svenska](Remote-Tab-sv) · [🇨🇿 Čeština](Remote-Tab-cs) · [🇸🇰 Slovenčina](Remote-Tab-sk) · [🇭🇺 Magyar](Remote-Tab-hu) · [🇪🇪 Eesti](Remote-Tab-et) · [🇱🇻 Latviešu](Remote-Tab-lv) · [🇱🇹 Lietuvių](Remote-Tab-lt) · [🇮🇹 Italiano](Remote-Tab-it) · [🇵🇹 Português](Remote-Tab-pt)

# 📷 Remote Tab

Watch through the mower's camera and drive it yourself.

> ⚠️ **Blades.** Manual blade spin turns real blades. Keep people, pets, and hands clear, and
> never do it with the mower upside down or lifted. See
> **[Safety and Disclaimer](Safety-and-Disclaimer)**.

## Live camera and driving 🧰

Watch the live camera and drive with an on-screen joystick. The **arrows only unlock once the
camera is actually live**, so you can always see where you're sending it. Rotate your phone —
or click the **⛶** button on the picture on a computer — for a fullscreen view with a position
mini-map. On phones this is your phone's **true fullscreen** (the browser's bars disappear;
iPhone may ask for one tap). If the phone drops fullscreen — keyboard, notification, an
accidental swipe — a centered **⛶** button on the picture brings you straight back. Pressing
**✕ Exit** stays out until you rotate again or tap **⛶** yourself.

**Drive speed** is adjustable right there in the Remote tab.

> **Note on "moving speed":** the mower's *mowing* speed is set at the start of a mow, not
> live. There is no cloud command to change how fast it drives mid-mow — that one is
> Bluetooth-only in the official app — so the toolkit doesn't pretend to offer it. The Remote
> tab's drive speed controls manual driving, and mowing speed lives in
> **[Cutting Settings](Cutting-Settings-Explained)**.

## Wi-Fi vs 4G — and your data bill

The camera streams whether the mower is on your home **Wi-Fi** or out on **4G/cellular**.

- It **uses Wi-Fi first** (no cellular data) and falls back to 4G on its own, switching back
  to Wi-Fi the moment the mower is reachable there again.
- The status **always tells you which one you're on**, so you know when you're spending
  cellular data.
- **Away from home, or when the direct link does not form, the picture comes "via Toolkit"** (v2.1.8): the
  Toolkit fetches the mower's camera over your home network and relays it to you over its own signed-in
  connection — through the away link, Home Assistant and Nabu Casa. Secure pages decode it in software,
  iPhones play it as Apple HLS, and a Windows PC on a plain `http://` page (Home Assistant on the LAN,
  `http://<address>:8787`) plays it over WebRTC through the Toolkit computer's port **8788** (UDP + TCP),
  which the Windows installer opens. When the relay cannot show a picture the status says exactly why.
- A **Camera link** control (**Auto / Wi-Fi / 4G**) lets you force it. Leave it on **Auto**,
  or pick **4G** if your mower only ever runs on cellular. It's on both camera views, in
  fullscreen and on every grid camera — one setting per mower, saved on the server, so it is
  the same on every device you sign in from and always comes back to your last choice. A
  mower you never set uses Auto.
- **The signal levels are yours** (v2.1.5). By default the picture reconnects once the mower's
  Wi-Fi reads -70 dBm or better, and Auto leaves Wi-Fi when the picture loses about half its frames.
  If your mower works at a weaker signal in part of the yard, open **Settings → Camera** and move
  the sliders: the Wi-Fi reconnect level (-95 to -65 dBm), an optional minimum 4G signal before each
  4G retry, the rule Auto uses to leave Wi-Fi (dropped frames per second, or a Wi-Fi signal level)
  and the level at which Auto returns. Set per mower and saved on the Toolkit, so every device you
  sign in from uses the same levels and an update keeps them. A live line shows the mower's current
  signal while you choose.

> ### 📍 Where you install the toolkit matters — for the camera only
> Everything else runs through the cloud, so the toolkit can live on **any always-on computer
> with internet**. The one exception is the **free Wi-Fi camera path**, which only works when
> the toolkit is on the **same network as the mower**. Install it elsewhere and the camera
> will **always use 4G — that's cellular data on your mower's SIM**. For most people, running
> it at home alongside the mower is best: free Wi-Fi camera at home, 4G only when the mower
> roams out of Wi-Fi range.

### If the camera won't start

- **Wi-Fi camera always falls back to 4G? Check your router's multicast settings first.** The
  Wi-Fi picture is a direct link between your phone/PC and the mower, and they find each other
  using multicast. Turn ON **multicast routing** (LAN → IPTV) *and* **IGMP Snooping**
  (Wireless → Professional). With either one off, the Wi-Fi camera can never connect — in the
  Toolkit *or* the official Lymow app — while 4G keeps working. See
  **[Troubleshooting](Troubleshooting)** for a known-good example.
- The mower has to be **awake**. A camera that reports "starting…" and never arrives is most
  often a mower that's asleep or docked with the camera unpowered — wake it, and try with the
  mower off the dock.
- 4G start-up is watched: if no video arrives, it retries **once** automatically and then
  tells you plainly that it couldn't start, instead of spinning forever.
- A feed that drops mid-stream says **"connection lost"** rather than looking like it's still
  starting.

More in **[Troubleshooting](Troubleshooting)**.

## You can still see what the mower is doing 🧰

The mower reports only **one** status at a time, so the moment you take remote control it reports
"Remote control" and nothing else — that used to hide whether it was charging, or whether a mow was
sitting on hold waiting for you.

The Toolkit now shows the **real** state while you drive:

- **Charging** or **Charged** when it's sitting on the dock drawing power.
- **Returning to dock** when it's heading home to recharge.
- **Mow on hold** when there's an unfinished mow underneath — with **Resume** still available.
- **Waiting** when there's genuinely nothing else going on.

The raw status code is still shown underneath, so nothing is hidden from you.

A **⚡ charging bolt** also sits next to the battery wherever the battery appears. The mower reports
charging separately from its status, so the bolt stays correct in remote control, on the way to the
dock, and part-way through a mow — it can't be masked by whatever mode you're in.

---

## Manual blade spin 🧰

Spin the blades on demand at a chosen speed — **Eco, Standard, Power, Turbo** — which is handy
for testing that the blade motor is healthy.

> ### 🛟 Built-in safety rule
> **In the Remote tab, the blades only spin while a live camera picture is arriving.** If the
> video stops — dropped connection, closed page, camera failure — the blades stop. This is
> enforced by the toolkit itself, not by the browser, so closing your laptop or losing Wi-Fi
> can't leave blades spinning on a machine nobody is watching.
>
> This applies to **manual** blade spin only. Normal autonomous mowing is untouched.

**Blade speed is a level, not an RPM number.** The mower accepts four levels — Eco, Standard,
Power, Turbo — so the toolkit shows names rather than made-up RPM values. (The *measured*
RPM the blade is really turning at is visible in
**[Advanced Data](Advanced-Data-Tab)** diagnostics.)

**What you see is what the blades are doing.** The blade-speed display shows the mower's actual
state, not what happens to be selected in the dropdown — picking Turbo and not pressing Apply does
not claim the blades are at Turbo. Where the speed genuinely cannot be known while the blades are
running manually, the toolkit **stops them** rather than showing you an unknown.

### Controls on the fullscreen camera (Remote tab only)

Driving by hand no longer means leaving the picture. In this tab's fullscreen view you get:

- **Blade speed buttons** down the right, beside the joystick — Eco, Std, Pwr, Turbo, and **Off**.
  If the blades are already spinning, tapping a speed changes it straight away. If they are off,
  tapping one **starts them**, so it asks first and still needs the live camera.
- **Drive speed** and **cut height** along the bottom. Drive speed applies instantly (nothing is
  sent to the mower until you actually steer); cut height is sent when you let go of the slider.
- **Task buttons** — **Resume / Pause**, **Dock** and **Cancel Task** — so you can stop, dock or
  resume the mower without leaving the video. If the mower has stopped on a fault, a banner tells you
  why and the Dock button becomes **⚠ Clear Fault**. These same buttons are also on the Overview
  page's pop-up camera, which is no longer view-only.

**Remote control clears a fault for you.** A mower stopped on an error will not move when you push the
joystick until the error is cleared. From **v1.53.0**, opening the camera to drive the mower by hand
clears a fault that had stopped it automatically, so it moves as soon as you steer — you get a message
saying it happened.

From **v1.50.2** the cut height slider **follows the mower's state** — it shows the mow, channel or
docked height the mower is actually using, and is set on the mower when the remote camera starts. An
optional **Remember my Remote settings** switch uses the height you last applied here instead. The
deck is never moved while a mow is actively running.

**Off** stops the blades and steps out of remote control — the camera keeps streaming and the
joystick stays live, so moving it puts you straight back in.

### Getting the controls out of the way *(v1.49)*

After a few seconds without a touch, the map switches and the Drive/Deck bar **fade out**, so you see
nothing but the camera. **Using the joystick clears them immediately** — that is when you most need to
see where you are going. A tap on the picture brings them straight back, and **Keep controls visible**
(with the map switches) turns the fading off for good.

The **blade buttons, Exit and the live status line never fade.** A stop control on a machine with
spinning blades stays where you can reach it.

Where the video does not fill the screen, the map switches sit in the black bar beside it rather than
over the grass, and the Drive/Deck bar sits at the very bottom edge, where the mower's own deck
already blocks the view.

**Max drive speed** lives with the other mower settings, and is the speed the mower drives at when
you push the joystick. It is not the mowing speed — that is set per zone in
**[Cutting Settings](Cutting-Settings-Explained)**.

## Connectivity ✅

Also in the official app, so these are real mower settings:

- **4G / cellular backup link** — turn the mower's cellular link on or off.
- **Light** — the round 💡 button on the camera turns the lights on or off. It shows what the
  **mower itself** reports: your tap is held until the mower's own later report agrees, and if the
  mower drops the command the Toolkit re-sends it, up to three times, before showing the mower's
  state and saying so in the event log. Quick taps end where your last tap left it, and the button
  pulses while a command is on its way. A dashed button means the mower has not reported its light
  yet and is being asked. **While the mower is charging on the dock it keeps its own light off**, so a
  tap then answers "Lights stay off during charging" instead of sending the command; on Waiting, while
  mowing and in remote control the light works. The mower lights itself on every trip back to the
  dock; the Toolkit never turns that off — the mower needs it to see the dock. *(v2.6-beta)*

The same button sits next to the mower's status on the **[Overview](Overview-Tab)**. For lights
on a timer, see **Drive at night with lights** in **[Settings](Settings-Tab)** — that schedule is
stored on the mower itself.
