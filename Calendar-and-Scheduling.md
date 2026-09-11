🌐 **🇬🇧 English** · [🇳🇱 Nederlands](Calendar-and-Scheduling-nl) · [🇩🇪 Deutsch](Calendar-and-Scheduling-de) · [🇫🇷 Français](Calendar-and-Scheduling-fr) · [🇪🇸 Español](Calendar-and-Scheduling-es) · [🇩🇰 Dansk](Calendar-and-Scheduling-da) · [🇫🇮 Suomi](Calendar-and-Scheduling-fi) · [🇸🇪 Svenska](Calendar-and-Scheduling-sv) · [🇨🇿 Čeština](Calendar-and-Scheduling-cs) · [🇸🇰 Slovenčina](Calendar-and-Scheduling-sk) · [🇭🇺 Magyar](Calendar-and-Scheduling-hu) · [🇪🇪 Eesti](Calendar-and-Scheduling-et) · [🇱🇻 Latviešu](Calendar-and-Scheduling-lv) · [🇱🇹 Lietuvių](Calendar-and-Scheduling-lt) · [🇮🇹 Italiano](Calendar-and-Scheduling-it) · [🇵🇹 Português](Calendar-and-Scheduling-pt)

# 🗓️ Calendar and Scheduling

The tab the official app doesn't have: a real mow-history calendar, a freshness map that tells
you what's due, and a scheduler with rules the mower itself can't do.

> ### 🖥️ Schedules fire from *your computer*
> These advanced rules — same-day sequencing, even/odd days, per-task settings, multi-map,
> angle rotation — don't exist on the mower, so the toolkit fires each mow at the right time
> from the machine it's installed on. **The web page does not need to be open**, but the
> program does need to be running. If the toolkit is off (or the computer is asleep) at the
> scheduled time, that mow won't start. On Windows and Linux the installers set this up as an
> always-on background service; Docker and Home Assistant handle it by running the container.

## Mow history calendar 🧰

A **Day / Week / Month** calendar of your **completed mows**, pulled from your Lymow account's
real mow history — the same data the official app uses.

Each day shows which zones were cut. Tap one to see:

- **completion %**, **area**, **run time**, and **battery used**
- a **thumbnail of the exact path the mower drove**, with each zone's real **cut angle** drawn
  on it

**Everything is tracked per zone.** Each zone in a mow gets its own green/orange/red freshness
color — days since *that* zone was last cut, as of today — and the item's overall color follows
its **most-overdue zone**. So a zone re-cut yesterday can read green inside last week's mow.

Mows are labeled **Completed** or **Interrupted**, and **only truly-completed mows count**
toward freshness and history.

## 🌱 Freshness overlay

On the map, the **Freshness** toggle colors every zone by **how long since it was last fully
mowed**:

- 🟢 **green** — mowed recently
- 🟠 **orange** — getting due
- 🔴 **red** — overdue, or never done

You set the day thresholds. It's the fastest way to see what needs mowing next. Hover a zone
for a 🗓 **"Last mowed"** date.

Turn on **Advanced** to fold in **every mower on your account**, so a shared zone counts
whichever mower cut it last.

> **It never guesses.** Freshness only credits zones that a **completed** mow actually
> reported cutting. A mow that reported no zone list colors *nothing* — the toolkit won't
> assume "it probably did everything." That's why a zone can stay red until a mow genuinely
> covers it.

Your on/off choice is remembered and re-checked every time you connect or switch mowers.

> ### ⏳ Why the first load takes a moment
> The Calendar and Freshness aren't faked — they read your **real mow history from the Lymow
> cloud**, page by page, plus the per-mow detail for each cut. The toolkit makes that as fast
> as it can (one reused connection, caching, parallel loading) and **warms both the moment you
> connect**, so they're usually ready before you open them. A just-finished mow appears right
> away. But on a first open, or a slow internet link, expect a short spinner. Leaving the
> toolkit running keeps it warm.

## 📅 The scheduler

Start from **Schedule a mow** on either the Overview or Calendar tab.

### Repeat rules

- **Once**, **weekly**, or **even/odd days**.
- **Multiple mows on the same day**, which run **one after another** — the next starts when
  the previous one finishes. (A mow's length isn't knowable in advance, so chaining is the
  only way to do this correctly.)

### Per-task settings

Each scheduled task can carry its own cut height, mow speed, blade speed, pattern, spacing,
perimeter laps and direction, obstacle and channel settings, cut angle, and checkered
settings — or it can just use your saved settings. See
**[Cutting Settings Explained](Cutting-Settings-Explained)**.

> ⚠️ **Check the blade speed on schedules made before v1.45.2.** The blade speed list here was on an
> older numbering, so choosing **Power** actually scheduled **Eco**, and **Turbo** scheduled
> **Standard**. That is fixed — but a schedule saved with the old list cannot be told apart from a
> correct one, so it reads as Eco or Standard until you open the task and pick the speed again.

### Nice touches

- **Rotate the cut angle each run** by an amount you choose (1–179°, was a fixed 30°), so it
  doesn't lay down the exact same stripes every time — better for the lawn and less obvious wear.
- **Schedule across multiple maps** in a single task.
- **Skip** a single occurrence, or **Delete** a whole series.
- A running scheduled mow can be **stopped safely** — it docks first when that's the right
  thing to do.

### It knows about your official-app schedules too

The toolkit **reads the schedules you made in the official Lymow app**, shows them on the
calendar, **warns you when one overlaps a toolkit mow**, and can **delete** an official-app
schedule for you. That avoids the classic problem of two schedulers fighting over the same
mower.

## 🔁 Mow again

On any mow in the calendar, **Mow again** either re-runs those same zones **right now**, or
opens the scheduler **pre-filled** with that mow's zones and settings.

## Troubleshooting schedules

**A scheduled mow didn't run.** In order of likelihood:

1. **The toolkit wasn't running** at that time — computer off, asleep, service stopped, or
   container down. This is by far the most common cause.
2. **Time zone.** Schedules fire at their **local** time, set in **Settings → Time zone** — its
   own section since v1.45.0, and worth checking first. That zone also decides **which day** each
   mow is filed under on this calendar; before v1.45.0 it used the browser's zone, so a
   late-evening mow could appear on the wrong day.
3. **The mower couldn't start** — docked with a fault, low battery, or "mow in rain" turned
   off during rain. Check the **Event log** in **[Advanced Data](Advanced-Data-Tab)**.
4. **A previous same-day task hadn't finished** — chained tasks wait for the one before.
5. **Connection contention** — if the official app or a second toolkit install was holding
   your account's single allowed connection. See **[Troubleshooting](Troubleshooting)**.

The **Event log** records what happened, in plain English, and it's the right place to look
first.
