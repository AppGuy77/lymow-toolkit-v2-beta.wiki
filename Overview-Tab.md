🌐 **🇬🇧 English** · [🇳🇱 Nederlands](Overview-Tab-nl) · [🇩🇪 Deutsch](Overview-Tab-de) · [🇫🇷 Français](Overview-Tab-fr) · [🇪🇸 Español](Overview-Tab-es) · [🇩🇰 Dansk](Overview-Tab-da) · [🇫🇮 Suomi](Overview-Tab-fi) · [🇸🇪 Svenska](Overview-Tab-sv) · [🇨🇿 Čeština](Overview-Tab-cs) · [🇸🇰 Slovenčina](Overview-Tab-sk) · [🇭🇺 Magyar](Overview-Tab-hu) · [🇪🇪 Eesti](Overview-Tab-et) · [🇱🇻 Latviešu](Overview-Tab-lv) · [🇱🇹 Lietuvių](Overview-Tab-lt) · [🇮🇹 Italiano](Overview-Tab-it) · [🇵🇹 Português](Overview-Tab-pt)

# 📊 Overview Tab

Your main screen: live status, the map, and the controls that actually move the mower.

> **Two tags used throughout this wiki**
> ✅ **Also in the official app** — it changes a real setting on the mower or your account, so
> the official Lymow app sees it too.
> 🧰 **Toolkit-only** — the official app can't do this. It still acts on your real mower, but
> only while the toolkit is running.

## Status bar 🧰

A compact bar across the top, which also overlays the fullscreen camera and the map:

- **RTK precision pin** — green = Fixed (centimeter precision), orange = Float (approximate),
  red = no fix — with the live number, e.g. ±0.02 m. The color is the Toolkit's verdict from two
  readings, the mower's positioning flag and the RTK receiver's own fresh status; when they
  disagree, the pin's hover says which one decided.
- **Battery** gauge and percentage.
- **Status** word — Mowing, Paused, Returning to dock, Charging, Error, and so on.
- **Wi-Fi** and **4G** icons — which link the mower is actually using.

The status cards under the map show the same things in full. The **Status** card carries the
round 💡 light button, the same one as on the camera (lit = on, dark = off, dashed = the mower
has not reported its light yet); tap it to switch the light, and see **[Remote tab](Remote-Tab)**
for how the Toolkit confirms it with the mower. **WiFi / 4G** is one card: the WiFi line first,
the 4G line under it.
- **Progress %** of the current mow.
- **📡 link rate** — live bits-per-second on the RTK radio link.

If the connection to the Lymow cloud is unhappy, the header says so honestly —
"reconnecting…", or "another app is using this account" when something else has taken the
single connection your account is allowed (see **[Troubleshooting](Troubleshooting)**).

## The map 🧰

Your real RTK zones, drawn over satellite or street imagery.

- **Satellite** and **Street map** toggle independently. Turn **both off** to hide the
  background entirely and show just your zones — fully offline, and much cleaner on a slow
  connection. The same choice applies to the mini-map in the camera views.
- **🔓 Lock / align imagery** — satellite photos are usually a few feet out of place. Unlock,
  **drag the photo** until it lines up with your real zones, then lock it again. **Your zones
  never move — only the background image does**. The alignment is **one setting per location**:
  every mower in that yard, every browser, the camera mini-maps and the phone link use the same one
  (a mower not assigned to a location shares one alignment for the whole account).
- The mower, dock, and RTK base are drawn at **true real-world size** (the mower is 22 inches
  wide) and stay correctly sized as you zoom. The mower glides smoothly between GPS updates
  instead of jumping.
- **📷 Camera icon** (upper right) opens the live view without leaving the map. The camera is no
  longer view-only: **Resume / Pause**, **Dock** (which becomes **⚠ Clear Fault** on a fault) and
  **Cancel Task** sit right on the picture, so you can act on what you see — clear a fault, dock,
  cancel — without closing the camera. A banner tells you if the mower has stopped on a fault. A
  **Keep camera on** switch (in the pop-up and its fullscreen) keeps the live view running when you
  click into another window or minimize, instead of stopping to save data — it only affects this
  camera, never remote control, and on 4G it keeps using cellular data while the window is hidden.
- **🎯 Center on the mower** (just below the camera icon) jumps the map to the mower and zooms in
  on it — for when you've panned off looking at the whole property, or you're zoomed into a zone
  and can't find the machine. In Fleet Mode, with several mowers on the one map, it opens a picker
  so you choose which mower to center on; a mower that hasn't reported a live position yet is shown
  but greyed out. It only moves the map: the mower isn't touched, and your overlays and
  imagery alignment stay as they were. It zooms **in** only, so tapping it while you're already
  close re-centers without yanking you back out, and it doesn't keep following afterward.

### Map overlays

### The mower selector

The dropdown at the top chooses which mower the Toolkit is controlling — every tab follows it. The
word after the name is that mower's reachability. Since **v1.48.2** it is re-checked as you use the
Toolkit, and while you are connected it comes from data actually arriving from that mower; before
that it was read once at startup and never again, so a mower that was asleep at that moment could
read **(offline)** for as long as the Toolkit ran, with its live data on the screen. If the state
cannot be confirmed, the name is shown on its own rather than a word that cannot be stood behind.

A row of toggles controls what's painted on top. Each one remembers whether you left it on.

| Overlay | What it shows |
|---|---|
| **Mowed** | The area actually cut, as the mower itself reports it — missed patches included |
| **🛰 Precision heat** | How good the GPS/RTK fix is across your property |
| **📡 Link heat** | How healthy the RTK base ↔ mower radio link is at each spot |
| **🌱 Freshness** | Each zone colored by how long since it was last fully mowed |
| **📍 Plot on Error** | Drops a marker where a mower hit a fault code you chose — across the whole fleet |

**Precision heat** and **Link heat** get their own page:
**[RTK and Link Heat Maps](RTK-and-Link-Heat-Maps)**. **Freshness** is covered in
**[Calendar and Scheduling](Calendar-and-Scheduling)**.

### The Mowed overlay in detail

This is the one that shows you **missed strips and overlap**.

- It paints **the ground the mower reports having cut** — not a guess, and not a thin trail of
  sampled points. It uses the mower's own account of the mowed area, the same thing the Lymow
  app draws, and that includes the **unmowed patches left inside a zone**, which show through
  so you can see exactly what got missed.
- It **keeps up while the mow is still running**, so you can watch the lawn fill in rather than
  waiting for the mow to end.
- Only where the mower really mows (inside your zones), **blue** where it's traveling through a
  channel, and **never** inside no-go areas or across open ground.
- **The paint shows only what your mower reported cutting.** Up to v1.48.1 a zone was filled in
  solid the moment the mower said it had finished it — which covered ground the mower never reached:
  around obstacles, strips it skipped, corners it could not get into. Since **v1.48.2** that
  whole-zone fill is gone, so a finished zone can show real gaps. That is deliberate: a gap on the
  map is a gap on the lawn. It applies to ordinary and cross-cut mows alike.
- It shows the **current mow session**, and survives pauses and mid-mow recharges.
- **Since v1.47 a new mow clears the paint only for the zones that mow will actually cut** —
  whether it came from the Toolkit, the official app, or a schedule. Mow the front and the back
  stays exactly as you left it. Before v1.47, any mow cleared the whole map for that mower.
- **A cross-cut's crossing sweep is painted in its own color** (orange by default), on top of the
  first sweep, so a strip it has not reached yet still shows as mowed underneath and stands out.
  The color and its transparency are set next to the **Cross-cut** checkbox — see
  [Cutting Settings](Cutting-Settings-Explained). Both colors stay on the map after the mow,
  including after a cancel and a return to the dock.
- The **color swatch** beside the toggle is the live square showing your chosen paint color;
  click it to change it. Your choice is saved across browsers.
- The **🗑️ button** erases the paint by hand. That erase is **permanent** — it won't
  reappear later, and it survives restarts — until you mow again.
- Turning the toggle **off only hides** the paint. Recording carries on in the background.
- Kept **per mower**, and survives panning, zooming, reconnects, app restarts, and switching
  mowers.

**Mows started from the official Lymow app.** When a mow is started from the official app — or by a
schedule set inside it — the mower never tells the Toolkit which zones that mow will cover; it only
reports zones as it finishes them. Mows started from the Toolkit are unaffected. In practice: if an
app-started mow is cancelled part-way, the Toolkit cannot tell which zone that partial paint belongs
to, so it is cleared when the next mow starts rather than kept. Zones that finish are recorded
correctly either way.

### Plot on Error in detail 🧰

The **📍 Plot on Error** toggle drops a colored, tappable **marker on the map at the exact spot a mower
hit a fault** — so you can walk straight to the trouble spot on your lawn instead of guessing where an
error happened.

- Open its **⚙️** and pick the **error or warning codes** you care about (for example *E44 — Bumper
  jammed*). The list is the same fault catalog the mower reports, so it never drifts. Press **＋** to add
  a code, **✕** to remove one, then **Save**.
- The codes and the marker color are **global — they apply to every mower**. This is Fleet Mode: each
  mower's faults appear on the one shared map, **live**, and every pin is **labeled with the mower** that
  raised it (hover a pin, or tap it, to see which one) so overlapping pins are never ambiguous.
- Only faults that happen **after you turn the overlay on** are plotted — there is no back-plotting of
  older faults. Turning it off then on again starts the clock over.
- If a mower has **no live satellite fix** at the moment the fault fires — idle, docked, or right as it
  stopped — the pin uses that mower's **last known position** and is marked **approximate** (a dashed
  outline and a `~` on the label). It never invents a position.
- Every plotted fault is also written to the **Event log** with its latitude and longitude, so the
  markers **come back after a reload**.
- One **marker color** for all faults, set in the ⚙️ like the other map colors, and saved across
  browsers. Tap a marker for the mower, the code, the time, and the exact position.

### The map remembers where you left it *(v1.47)*

Your pan and zoom are kept **per mower**, so opening the Toolkit puts you back where you were
instead of snapping out to the whole yard. The **🔄️ button**, directly under the fullscreen
button, resets the view to the whole yard again.

### Cut-angle preview ✔️

When you select several zones at once, the cut-angle and cross-cut previews draw **each
zone's own angle** rather than forcing one shared angle across all of them — so a multi-zone
checkered preview is actually accurate.

### Selecting zones to mow ✅

Tap zones on the map to select them.

- **No artificial limits.** The toolkit lets you select and mow **any** zone — including zones
  across more than one map, and zones you just merged in the official app that don't have a
  name yet. It does not gray out or block zones as "unreachable." A zone is mowable whenever
  the **mower** has it enabled, which is the same rule the official app uses. If the mower
  genuinely can't get somewhere, *it* reports "Zone not reachable" — that call belongs to the
  Lymow firmware, not the toolkit.
- **Rename a zone — no Bluetooth needed.** Select one zone and press **Rename…**. The new name
  goes to the mower over the cloud (the same channel the official app uses), and the toolkit
  **reads the map back** to confirm it applied before saying done. Handy for naming a freshly
  merged zone. The rename shows in the official app too.

More: **[Maps, Zones and Backups](Maps-Zones-and-Backups)**.

## Floating control bar 🧰 — this moves the real mower

Three big buttons pinned to the bottom of the screen, so they stay put while you scroll:

- **Mow / Pause / Resume** — one button that follows the mower's state. If a mow **broke off
  part-way** — it went back to charge, or its own return-on-error took it home — this reads
  **Resume**, not Start mow, because the task is not finished. (Start mow there would begin a
  brand-new mow and throw away the rest of the cut.) While the mower is **driving to the dock**
  the only choice is **Pause**.
- **🏠 Dock** — sends it home, offering *recharge & resume* or *dock & cancel*. It
  automatically becomes **⚠ Clear Fault** when the mower has an error, so you can clear it
  from the same spot.
- **Cancel Task** — stops the mow where it is, without docking. It stays available for an
  unfinished mow sitting on the dock, so you can throw it away rather than resume it.

An unfinished mow also shows as **Mow on hold** with how far it got, instead of the previous mow's
result.

**Alerts on this page are for errors only** — errors and warnings from the mower, and the Toolkit's
attempts to clear and resume from them. Routine events (mow started, docked, settings written) go
to the **[Event log](Advanced-Data-Tab)** without interrupting you.

Every action that matters (Start, Cancel, Dock) asks for a quick confirmation first, and
confirmations appear in the **center of the screen** so they can't hide behind anything.

## Mowing settings ✂️

The **Mowing settings** button on the map opens everything about *how* it cuts — height,
speed, spacing, blade speed, pattern, angle, mow order, perimeter laps, obstacle behavior —
with a live preview of the mowing stripes as you drag the sliders. One **Save all settings**
button keeps the lot, and the mower uses them from your next mow.

There's one rule that decides whether a setting saves to specific zones or to everything, and
it's worth understanding before you change anything:

👉 **[Cutting Settings Explained](Cutting-Settings-Explained)**

## Multi-pass (catch-up) mow ⧉ 🧰

For tall or overgrown grass: mow the selected zones **several times in one run**, each pass at
its **own cut height**, so you bring the grass down gradually instead of scalping it.

- Turn on **⧉ Multi-pass (catch-up)** under the map controls.
- Drag **Number of passes** (1–9) — that many cut-height bars appear, one per pass.
- Optionally tick **Cut each pass at a different angle** for a cleaner cross-hatched finish.
- **Perimeter (edge)** controls when the edge gets mowed: **Every pass** (default),
  **First pass only**, or **Last pass only**.
- Each pass can also carry its own **path spacing**, **mowing speed**, **blade speed** and
  **pattern** — not just height. Every pass is set up on the mower and confirmed before it starts
  cutting, and if a pass cannot be set up the run **stops and tells you which setting failed**
  rather than mowing it at the previous pass's settings.
- Press **Start mow**. It runs **on your computer** — you can close the page. The progress
  card shows **Pass X/N** and the overall percentage.
- **It does not drive home between passes.** The mower normally returns to the dock the moment a mow
  finishes; between passes that trip cuts nothing, so the Toolkit picks the next pass up from where
  the mower stands. If the battery is genuinely low it is allowed to go and charge as usual.
- Your saved cut height and angle are **put back automatically** when the run finishes or is
  canceled.

## Use Multiple Maps 🧩 🧰

Lay another saved map's zones over the current one, tap zones across **both** maps in the
order you want, and mow them all in one run. Both maps must use the same dock and RTK base so
they line up. The official app can't mow across maps at all.
See **[Maps, Zones and Backups](Maps-Zones-and-Backups)**.

## Multi-mower safety 🔒 🧰

If you have more than one mower, each mower's map is kept isolated. Switching mowers shows
**"Loading this mower's current map…"** until that mower's own live map has arrived, so a
command can never be sent against another mower's map — which could make a robot lose its
position.

## Completion, history, and notifications 🧰

- **Accurate completion.** When a mow ends, the toolkit reads the mower's **own end-of-task
  report** — so you get the exact completion percentage and whether it **Completed** or was
  **Canceled**, not an estimate. Each finished mow (percentage, area, run time) is saved to
  your history.
- **Notifications** the moment the mower starts mowing, pauses, resumes, heads back to the
  dock, or starts charging — plus the mower's own alerts, like rain detected → returning to
  dock, charging trouble, and new firmware available.

## Live diagnostics 🧰

Below the map: **motor and blade status** (overheat, jam/resistance, over-current, stuck,
lift/tilt) in plain English, plus **RTK/GPS** and **network/cellular** read-outs. The full set
lives in **[Advanced Data](Advanced-Data-Tab)**.
