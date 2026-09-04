🌐 **🇬🇧 English** · [🇳🇱 Nederlands](RTK-and-Link-Heat-Maps-nl) · [🇩🇪 Deutsch](RTK-and-Link-Heat-Maps-de) · [🇫🇷 Français](RTK-and-Link-Heat-Maps-fr) · [🇪🇸 Español](RTK-and-Link-Heat-Maps-es) · [🇩🇰 Dansk](RTK-and-Link-Heat-Maps-da) · [🇫🇮 Suomi](RTK-and-Link-Heat-Maps-fi) · [🇸🇪 Svenska](RTK-and-Link-Heat-Maps-sv) · [🇨🇿 Čeština](RTK-and-Link-Heat-Maps-cs) · [🇸🇰 Slovenčina](RTK-and-Link-Heat-Maps-sk) · [🇭🇺 Magyar](RTK-and-Link-Heat-Maps-hu) · [🇪🇪 Eesti](RTK-and-Link-Heat-Maps-et) · [🇱🇻 Latviešu](RTK-and-Link-Heat-Maps-lv) · [🇱🇹 Lietuvių](RTK-and-Link-Heat-Maps-lt) · [🇮🇹 Italiano](RTK-and-Link-Heat-Maps-it) · [🇵🇹 Português](RTK-and-Link-Heat-Maps-pt)

# RTK and Link Heat Maps

Two independent heat overlays on the map, each with its own ⚙️ settings. Show either, both, or
neither. They're 🧰 toolkit-only, they're built from **every mow you do**, and they add **no
extra cloud usage** — the data is already flowing.

They answer two different questions, and knowing which is which saves a lot of guessing.

## First, the two things that can go wrong

Your mower positions itself with **RTK GPS**: it gets satellite signals *and* a correction
stream from your **RTK base station**, sent over a **LoRa radio link**. Both have to work.

| Overlay | Question it answers | Typical cause of a bad patch |
|---|---|---|
| 🛰 **Precision heat** | *Can the mower see the sky well enough here?* | Trees, buildings, fences, signal bouncing off walls |
| 📡 **Link heat** | *Can the mower still hear the base station here?* | Distance, terrain, a wall or slope between base and mower |

**A mower that wanders out of bounds is usually a Link problem, not an Precision problem.** When
the radio link drops, corrections stop arriving and the position drifts.

## 🛰 Precision heat

A colored grid showing how good the **satellite (RTK) position fix** is across your property —
sharp / degraded / poor.

Use it to:

- **Site your RTK base.** Move it, mow, compare. This is the fastest way to find a genuinely
  better spot rather than guessing.
- **Find problem corners** — that one bed under the trees where it always gets twitchy.
- **Decide where to loosen or tighten limits** (below).

## 📡 Link heat

How healthy the **base ↔ mower radio link** is at each spot. This is the one that finds
**dead-comm zones** and the real **range and terrain limits** of your setup.

If a far corner is consistently red here, no amount of GPS tuning helps — the mower can't hear
its base there. Move the base higher or more central, or accept that corner needs a different
approach.

## How to read them

- Both weight **recent passes more heavily**, so a **persistent** dead zone stands out clearly
  while a one-off blip fades away. That's deliberate — it stops one bad afternoon from
  permanently staining the map.
- **Hover anywhere** to read the exact numbers for that spot.
- **Pick your own colors** for every band from a palette — no typing hex codes.
- They only paint **where the mower has actually driven**. Blank areas mean no data yet, not
  good data.

## 📡 Automatic drop log 🧰

If your mower **randomly loses the RTK link and goes offline** — then comes back minutes later,
sometimes after wandering out of bounds — this catches it for you.

The toolkit records **every drop and recovery on its own**, with:

- a **timestamp**
- the **location** it happened
- the **link values** at the time

So an infrequent, random dropout gets captured **without you sitting and watching a diagnostics
screen waiting for it**. Read it in the **Link heat ⚙️**.

This is the single most useful thing to attach when reporting a "my mower keeps going offline"
problem.

## 🛰 Per-zone RTK precision limits 🧰

You can set **how precise the GPS fix must be before the toolkit pauses the mower** — and set it
**separately for each zone or channel**.

Why that matters: one global threshold forces an impossible choice if your property is mixed.
Strict enough for the strip beside the road means the mower stops constantly in the open field;
loose enough for the field means no real protection where it counts.

So:

- **Looser** in wide-open areas where a moment of drift is harmless.
- **Stricter** near a road, a drop-off, a pond, or a flower bed.
- Where zones **overlap**, the **strictest** limit applies.
- There's a **radius around the dock where the check is skipped**, because the fix is normally
  poor right at the dock — without that grace zone, the guard would stop the mower from ever
  leaving.

**How to set one:** select the zones or channels on the map **first**, then open the ⚙️, set the
value, and press **Save limit to selected**. Saved entries show a 📍 badge when you hover them on
the map. **Clear override on selected** puts them back on the global limit. With nothing selected,
the value you set *is* the global limit.

### Setting the numbers

The limit and the dock radius use **▼ ▲ buttons with a box you can type in**, not a slider. Hold a
button to move quickly; the step size gets finer the smaller the number, so 0.05 m is as easy to
land on as 87 m — which a slider spanning the whole range could never do, especially with a thumb.

**Both go up to 100 m.** That sounds absurd for a lawn, and for a lawn it is. It exists for docks
inside a garage, a barn, or tucked behind the house, where the mower can report *tens of meters* of
uncertainty until it backs out into the open. Setting a limit that high is effectively saying
"don't guard here" — which is exactly right in a spot the mower navigates on its camera anyway.

> **If you've set a loose limit somewhere and it still pauses**, make sure you're on v1.39 or
> newer. Before that, a very poor reading made the toolkit consider most of your property at once
> and then apply the strictest limit it found anywhere — so the loose limit you set for that exact
> spot could never take effect. The limit for the place the mower is actually in now wins.

## 📡 Per-zone link (LoRa) pausing 🧰

The same idea, applied to the **radio link** — and for most people this is the more useful one.

LoRa dead spots follow the **terrain**, not your lawn. Behind a shed, down a slope, past a stone
wall: the link drops there every single time, and in plenty of those places the mower keeps
tracking perfectly well on its camera. Stopping the mow there isn't safety, it's just an
interruption. But two zones over, next to a road, a dropped link genuinely is a reason to stop.

So each zone and channel can be set to one of three behaviors:

| Behavior | What happens there |
|---|---|
| **Pause as normal** (default) | Uses your global link-guard setting |
| **Only on a full drop** | A real dropout still pauses; a merely *weak* link is ignored **here** |
| **Never pause here** | The link guard is off for that spot entirely |

- Select zones/channels on the map, open the 📡 **Link heat ⚙️**, choose the behavior, press
  **Save behavior to selected**. Saved spots show a 📡 badge on hover.
- Where the mower could be in more than one at once, the **strictest** choice applies — an
  exemption never overrides a stricter neighbor.
- A per-zone setting can only ever be *looser* than your global one, never stricter.
- **Skip near the dock** works here too, for the same reason as the precision guard: a dock in a
  building is a permanent dead spot, and pausing there strands the mower in the one place it has
  to be able to drive out of.

> **Start narrow.** Exempt the specific dead spot you've confirmed on the Link heat map — not a
> whole half of the property. The guard exists because a mower that loses corrections can drift out
> of bounds, and every exemption is a place that can't happen.

The guards that act on all of this — pausing and resuming the mow — are on the
**[Safety Guards and Auto-Recovery](Safety-Guards-and-Auto-Recovery)** page.

## A practical workflow

1. **Mow normally for a week or two.** Let both heat maps fill in.
2. **Look at Link heat first.** Any consistently bad area is a base-placement or terrain
   problem — fix that before tuning anything else.
3. **Then look at Precision heat.** Persistent poor patches under trees or beside the house are
   physics; plan around them.
4. **Set per-zone precision limits** — strict where a mistake is expensive, loose where it isn't.
5. **Exempt the confirmed LoRa dead spots** — the ones Link heat shows red every time, where you
   know the mower carries on fine. Use *Only on a full drop* first; reach for *Never pause here*
   only where even a full drop doesn't cause trouble.
6. **Turn on the guards** in each heat map's ⚙️ window so the mower actually pauses instead of
   cutting blind. Each guard works on its own — nothing in Settings needs to be on for it, and the
   window shows live what the guard sees and would do.
7. **Check the drop log** after any "it went offline again" incident.

## Related

- Live numbers and the RTK recorder: **[Advanced Data](Advanced-Data-Tab)**
- What pauses and resumes the mow: **[Safety Guards](Safety-Guards-and-Auto-Recovery)**


## 🛰 Float and No-fix areas *(v1.46)*

Two extra colors beside the three precision ones, switched on together with **Show Float / No-fix
areas**. They answer a different question from the precision colors: not *how tight was the fix*, but
*was there a usable fix at all*.

- **Float fix** — the mower only managed a partial fix there, roughly 40 cm instead of centimeters.
  Usually trees, a wall or a roof cutting down its view of the sky.
- **No fix** — no RTK solution: either nothing from the satellites at all, or only plain GPS,
  accurate to meters — just as useless for cutting to a boundary.

**No-fix spots were never recorded before v1.46.** They have no precision reading to store, so the
map simply dropped them — which meant the one thing most worth seeing was the one thing missing. They
are recorded now, and they do **not** affect the average and worst-case precision figures shown in the
heat-map settings, because they never measured precision.

The two colors paint **on top of** the precision colors, so a no-fix patch is never hidden underneath
one. They also work on their own: turn the precision heat off and leave these on, and only the Float
and No-fix areas show.
