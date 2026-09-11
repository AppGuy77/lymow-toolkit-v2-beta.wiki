🌐 **🇬🇧 English** · [🇳🇱 Nederlands](Cutting-Settings-Explained-nl) · [🇩🇪 Deutsch](Cutting-Settings-Explained-de) · [🇫🇷 Français](Cutting-Settings-Explained-fr) · [🇪🇸 Español](Cutting-Settings-Explained-es) · [🇩🇰 Dansk](Cutting-Settings-Explained-da) · [🇫🇮 Suomi](Cutting-Settings-Explained-fi) · [🇸🇪 Svenska](Cutting-Settings-Explained-sv) · [🇨🇿 Čeština](Cutting-Settings-Explained-cs) · [🇸🇰 Slovenčina](Cutting-Settings-Explained-sk) · [🇭🇺 Magyar](Cutting-Settings-Explained-hu) · [🇪🇪 Eesti](Cutting-Settings-Explained-et) · [🇱🇻 Latviešu](Cutting-Settings-Explained-lv) · [🇱🇹 Lietuvių](Cutting-Settings-Explained-lt) · [🇮🇹 Italiano](Cutting-Settings-Explained-it) · [🇵🇹 Português](Cutting-Settings-Explained-pt)

# Cutting Settings Explained

Open **Mowing settings** from the map on the **[Overview tab](Overview-Tab)**. Everything is
sliders (easy on a phone), with a **live cut-angle preview** drawing the mowing stripes on your
zones as you drag.

One **Save all settings** button saves the whole panel, and your choices are **remembered** —
they don't bounce back to old values, and they survive a fresh browser.

> **Nothing here changes a mow that is already running.** *(v1.47.1)* The mower stores these
> settings and uses them from the **next** mow — that is how the machine works, not a Toolkit
> limitation. To try a different setting on grass you are cutting now: stop the mow, save, and
> start it again. Earlier versions had an **Apply to mower** button that implied otherwise; it has
> been removed, along with the split into "live" and "map" settings.

---

## 🔑 The one rule that decides where a setting goes

> **Nothing selected → the settings are GLOBAL, for all zones.**
> **Zones selected on the map → only the values that DIFFER from the global become those zones'
> custom settings.** Everything else keeps following the global.

That's the same rule the official app uses. It covers height, speed, angle, pattern, cross-cut,
spacing, perimeter, and obstacle settings.

**Saving global settings while some zones are customized asks what to do** *(v1.51.7)*:
**Keep custom** — each zone keeps only the values it customized; every other setting on every
zone follows the new global. **Override zones** — the zones' custom settings are deleted on the
mower so all zones use the global, and a result box shows what the mower actually kept.

**The Toolkit and the official app share one set of settings.** Both read and write the same
global config and per-zone configs on the mower, and the last save wins, per zone. A global saved
in the Toolkit shows in the app; a global changed in the app is picked up by the Toolkit the next
time the mower sends its map.

Zones with different settings **mow together in one run** — each zone carries its own settings
on the mower, so the run doesn't have to be split up.

Per-zone settings are ✅ **stored on the mower**: path spacing, pattern, cross-cut angle, mow
order, perimeter laps and direction, no-go laps, obstacle detection, edge following, outer
discharge, cut height, mowing speed and blade speed all save to the zone you selected. Zones you
haven't customized follow your global settings and change with them. **Map config scan**
(Settings → Advanced) lists, for every zone, what it stores on its own and what it will mow with.

---

## The cut settings ✅

These are real mower settings, so the official Lymow app sees them too. All of them are used from
your next mow.

| Setting | Notes |
|---|---|
| **Cut height** | The deck height. |
| **Mowing speed** | How fast it drives while cutting. |
| **Path spacing** | **25 / 30 / 35 cm** — the values the mower accepts. |
| **Blade speed** | **Eco · Standard · Power · Turbo**, shown as four buttons with your setting highlighted *(v1.47.1)* — see below. |

**Channel travel** sits at the bottom of the panel under its own heading: **channel deck height**,
**channel obstacle detection** (default **Smart**) and **raise the omni-wheels**. These configure
the channels themselves, so they are machine-wide — they apply whether or not you have zones
selected. They are saved by the toolkit and **re-applied at every mow start**, so they can't
quietly revert to the mower's defaults.

### Blade speed is a level, not an RPM

The mower accepts **four blade levels** — **Eco**, **Standard**, **Power** and **Turbo**. Since
v1.47.1 they are four buttons across the panel with the one you are set to highlighted, so you can
see your blade speed without opening anything.

The toolkit shows the names only, on purpose. Earlier versions offered an RPM number (3000–6000),
which the mower clamped to its maximum — meaning the blade ran at **Turbo all the time**
regardless of what you set. That's fixed; if you set an RPM in an old version, it's migrated to
the matching level.

(The **measured** RPM the blade is actually turning at is a separate, real reading — it's in
**[Advanced Data](Advanced-Data-Tab)** diagnostics.)

### Per-zone blade speed ✅

You can set a blade level **per zone**, and it is stored on the mower with that zone's other
settings, ready for the next mow of that zone.

---

## The map settings ✅ *(saved into the map when no zones are selected)*

These are written into the map itself, the same careful way the official app does it:

> **The mower must be idle**, and **only what you changed is written** (read-merge-write) — so
> saving one setting can't accidentally reset the others.

| Setting | Options |
|---|---|
| **Cut angle** | **Optimized**, or a fixed angle 0–180° |
| **Cross-cut angle** | The crossing angle used by Chess Board |
| **Cross-cut paint color** | The color the map paints the crossing sweep (v1.47) |
| **Cross-cut transparency** | How see-through that color is, so you can compare the two sweeps (v1.47) |
| **Path spacing** | **25 / 30 / 35 cm** (the values the mower accepts) |
| **Mow order** | **Interior first**, **Perimeter first**, or **Interior only** |
| **Perimeter laps** | How many edge laps |
| **Perimeter direction** | **Clockwise**, **Counter-clockwise**, or **Random** |
| **No-go border laps** | Laps around no-go areas |
| **Obstacle avoidance** | On/off |
| **Perimeter obstacle detection** | On/off |
| **Edge following** | **Precise** or **Offset** |
| **Outer discharge** | On/off |

**Every one of these is confirmed on the mower after it's written** — including settings set to
their "off" or zero value. That matters: those used to be silently dropped on the way to the
mower, so choosing "Perimeter first" (or turning something off) appeared to save but never
actually applied. If a write doesn't confirm, the toolkit tells you instead of claiming success.

---

## 🎨 Mow pattern ✅

| Pattern | What it does |
|---|---|
| **Zigzag** | The standard back-and-forth. |
| **Chess Board** | Cross-cut / checkered — two crossing passes, at your chosen crossing angle. |
| **Adaptive Zigzag** | Zigzag that adapts to the zone shape. |

The checkered pattern is sent with the exact combination of settings the mower needs to lay
down both crossing passes correctly — verified on a real machine. If Chess Board never seemed
to work for you before, this is why.

### Seeing what the crossing sweep covered *(v1.47)*

A cross-cut mows the same zone **twice, in two directions**. Both used to be painted the same
green, so there was no way to tell whether the second sweep had missed a strip.

The crossing sweep is now painted in **its own color** — orange by default — on top of the first.
Anywhere it has not reached yet still shows as mowed underneath, so a miss stands out while it is
still worth doing something about.

Both the color and **how see-through it is** sit right next to the **Cross-cut** checkbox, here and
in the multi-pass panel. It is one setting: change it in either place and the other follows. Turn
the transparency down to see the first sweep through the second and compare them.

Both colors stay on the map after the mow — through a completed mow, a cancelled one, and a return
to the dock. Starting a new mow clears the paint **only for the zones that mow will actually cut**;
everything else stays as you left it. The 🗑️ button still clears everything for that mower.

> **Fixed in v1.47.1:** on v1.47.0 this color could appear on a mow that was **not** a cross-cut —
> the map painted green as the mower cut, then recolored part of it orange behind the machine. It
> was treating an ordinary pass boundary (interior to perimeter laps, or moving on to the next
> zone) as the start of a crossing sweep. The crossing color is now only used where the zone is
> actually set to cross-cut. If you have orange from this, it clears itself when you update — your
> coverage is not affected.

---

## ⧉ Multi-pass (catch-up) mow 🧰

For tall or overgrown grass — mow the same zones several times in one run, bringing the grass down
gradually instead of scalping it. Full detail on the **[Overview tab](Overview-Tab)** page.

**Each pass carries its own three settings:**

| Per pass | |
|---|---|
| **Cut height** | how low that pass goes |
| **Mowing speed** | slower cuts better in thick grass and is gentler on the blade motor |
| **Blade speed** | Eco / Standard / Power / Turbo for that pass |
| **Path spacing** | how far apart that pass lays its lines (25/30/35 cm) — run wider early to clear the bulk, tighter on the finish |

So a two-pass run can crawl through the first pass at Turbo and 4", then finish quicker and quieter
at 2". Your normal settings are put back automatically when the run ends.

**Zones bigger than one charge work.** If the battery runs down mid-pass, the mower docks,
recharges, and finishes that pass by itself (its Auto-recharge & resume behavior) — the run holds
and the next pass is sent only when the current pass genuinely ends. The Overview shows
"Pass 1 of 2 on hold — recharging" while it waits. If Auto-recharge & resume is off on the mower,
the run waits at the dock until you resume the unfinished pass yourself.

### Cross-cut a pass

Set it **in the multi-pass panel itself**, under Perimeter (edge) — tick **Add a cross-cut
(checkered) pass** and choose:

- **Last pass only** — the usual choice. Regular passes bring the grass down; the finish pass is
  cross-cut at your final height.
- **First pass only**
- **Every pass**

The crossing angle is set right there too. A cross-cut pass is switched to the **Optimized** cut
angle automatically, because the checkered pattern needs it on this mower — a fixed angle makes it
mow one pass and dock. Your normal pattern is restored when the run finishes.

**Regular-pass cut angle** lets the non-cross passes use a fixed angle even while you're
cross-cutting, and **Cut each pass at a different angle** fans the passes out *from* your angle (not
from 0°). That box is unavailable only when there's nothing to rotate from — an Optimized angle with
no cross-cut pass.

## 🔄 Adjust cut angle offset — never lay the same stripes twice 🧰

Next to **Multi-pass** on the Map tab is **Adjust cut angle offset**. Turn it on and the mower
**shifts its cut angle a little after every completed mow**, so it never mows the same direction
twice in a row — the finish evens out and ruts are less likely.

It works **per zone, exactly like every other cut setting**: **select zones** on the map to set it
for just those zones, or **select nothing** to set the **default for every other zone**. A zone you
have customized always wins over the default.

- **Rotate each mow by** — how many degrees to shift each mow (**1–179°**). The angle wraps at 180°.
- A zone set to **Optimized** rotates from the direction the mower would pick, so even auto-angle
  zones vary.
- **Chess Board** and **Adaptive Zigzag** zones are left alone — those patterns choose their own
  direction.
- **Reset rotation** returns each affected zone to its original angle; rotation then carries on from there.

It runs **instead of** a Multi-pass catch-up, not alongside it. The **[scheduler](Calendar-and-Scheduling)**
has the same idea for recurring mows: **Rotate the cut angle each run** now lets you pick the rotation
per run (1–179°) instead of a fixed 30°.

## Practical recipes

**"My grass got away from me."**
Multi-pass, 3 passes, heights stepping down (e.g. high → middle → your normal height), tick
*Cut each pass at a different angle*, Perimeter = *Last pass only*.

**"I want stripes that don't wear a pattern into the lawn."**
Turn on **Adjust cut angle offset** on the Map tab and pick how many degrees to shift each mow; or for
scheduled mows, use the **[scheduler](Calendar-and-Scheduling)**'s **Rotate the cut angle each run**
with the rotation you want.

**"One zone is rough and one is a showpiece."**
Select the rough zone → set a higher cut height, Power blade, wider spacing → Save. Select
nothing → set your normal settings as the global default → Save (choose **Keep custom** when
asked). Both zones mow in one run, each with its own settings.

**"It scalps near the edge."**
Try **Edge following: Offset** and fewer perimeter laps, and check the cut height in that zone
specifically.

**"The checkered look isn't showing."**
Pattern = **Chess Board**, and set a **cross-cut angle** clearly different from the main cut
angle (45–90° apart reads best).


## A pattern you never selected shows in previews?

The mower keeps its settings until something rewrites them — so a cross-cut you set up long
ago (in the Toolkit or the official app) can still be STORED on the mower even though nothing
in the Toolkit selects it. Since v1.51.1 the previews and the pattern box show that stored
state honestly. To clear it: deselect all zones, open Cutting parameters, pick **Zigzag**,
**Save** — the mower is rewritten and every preview goes clean, permanently.
