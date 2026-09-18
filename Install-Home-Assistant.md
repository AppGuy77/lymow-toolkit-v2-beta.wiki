🌐 **🇬🇧 English** · [🇳🇱 Nederlands](Install-Home-Assistant-nl) · [🇩🇪 Deutsch](Install-Home-Assistant-de) · [🇫🇷 Français](Install-Home-Assistant-fr) · [🇪🇸 Español](Install-Home-Assistant-es) · [🇩🇰 Dansk](Install-Home-Assistant-da) · [🇫🇮 Suomi](Install-Home-Assistant-fi) · [🇸🇪 Svenska](Install-Home-Assistant-sv) · [🇨🇿 Čeština](Install-Home-Assistant-cs) · [🇸🇰 Slovenčina](Install-Home-Assistant-sk) · [🇭🇺 Magyar](Install-Home-Assistant-hu) · [🇪🇪 Eesti](Install-Home-Assistant-et) · [🇱🇻 Latviešu](Install-Home-Assistant-lv) · [🇱🇹 Lietuvių](Install-Home-Assistant-lt) · [🇮🇹 Italiano](Install-Home-Assistant-it) · [🇵🇹 Português](Install-Home-Assistant-pt)

# Install the Home Assistant App (Add-on)

The full toolkit dashboard, running as a Home Assistant app. This is a great home for it:
Home Assistant is always on, so scheduling, the safety guards, and history capture keep
working around the clock.

> **You need Home Assistant OS or Supervised.** Apps (add-ons) don't exist on **HA Container**
> or **HA Core** — on those, use the **[Docker](Install-Docker)** bundle instead. It's the same
> application.

> ### 📛 "Add-ons" is now called "Apps"
> Home Assistant **2026.2** (February 2026) renamed **Add-ons** to **Apps** everywhere in the
> interface. Nothing about how they work changed — only the labels. This page uses the new
> names, with the old ones in brackets. If your Home Assistant is older than 2026.2, look for
> **Add-ons** and **Add-on Store** wherever you see **Apps** and **App Store** below.


> **🧪 v2 Beta:** add the beta repository `https://github.com/AppGuy77/lymow-toolkit-v2-beta` in the add-on store and
> install **Lymow Toolkit v2 Beta**. Home Assistant treats it as a second add-on with its own data: sign in again
> inside it, and **stop the v1 add-on while the beta runs** (both use the host network on port 8787). To go back,
> stop the beta add-on and start the v1 one — its data was never touched.

## 1. Add the repository

1. In Home Assistant, go to **Settings → Apps**, then select **Install app**.
   *(Before 2026.2: **Settings → Add-ons → Add-on Store**.)*
2. Open the **⋮** menu (top right) → **Repositories**.
3. Paste this URL and click **Add**:

   ```
   https://github.com/AppGuy77/lymow-toolkit-v2-beta
   ```

**Shortcut:** [**open the app store on your own Home Assistant**](https://my.home-assistant.io/redirect/supervisor_store/)
— that link works out the address of your instance for you, so there's no address to type. It
also keeps working when Home Assistant moves things around, which is exactly what happened in
2026.2. Then carry on from step 2 above.

## 2. Install

Find **Lymow Toolkit** in the store list — refresh the page if it doesn't show up right away —
and click **Install**.

The app is **downloaded ready-made for your machine** (since v2.1.7 it no longer builds on the
box), so the first install takes a minute or two on a good connection. Home Assistant removes the
previous version's image on every update. Supported architectures: `amd64`, `aarch64`, `armv7`.

## 3. Start and open it

Click **Start**, then **Open Web UI**, and sign in with your Lymow account.

**"Sign in with Google"** and **"Sign in with Apple"** work here with no extra setup — they open an
on-box browser right inside the dashboard (the app bundles Chromium for this), you sign in to Google
or Apple there, and it finishes on its own. No copy/paste. For Apple, use your Apple Account email and
password plus the 6-digit code. Then see **[First Run and Sign-In](First-Run-and-Sign-In)**.

> **On a low-powered Home Assistant system** (an older Raspberry Pi, a small VM), the Google or Apple sign-in
> can be **slow or difficult** — it runs a real browser on the box, and limited memory or a slow disk
> can make it struggle. A computer, a Mac, or a faster machine handles it easily. If Google sign-in
> won't come up on a small box, **sign in with your email and password** instead — it needs none of
> that browser.

> **First-time setup after updating to v1.50.0** (the release that added the sidebar panel): if the
> panel or your mower entities look wrong straight after the update, open the Toolkit's **Home
> Assistant** setup, choose **Clear Data**, then **Set up Home Assistant** again — and **repeat this a
> couple of times if needed** until it comes up clean. This is a one-time settling after the ingress
> change, not a fault with your mower.

## Notes worth knowing

- **Two ways in, both live.** From **v1.50.0** the Toolkit appears in Home Assistant's sidebar
  (ingress): click it and it opens inside HA, using your Home Assistant login — no port, no second
  password, and it works through Nabu Casa remote access. The direct address below keeps working
  exactly as before, and you still need it for one thing: the phone QR link (a phone scanning that
  is not inside Home Assistant). The old separate camera entity is retired from v1.50.2 — the live
  camera lives in the Toolkit panel, and updating removes the old entity for you.

- **Port 8787.** The app runs on the Home Assistant host's own network, so anything on your
  LAN can reach `http://<home-assistant-ip>:8787` directly — which is what makes phone access
  work out of the box. You can change the port on the app's **Configuration** tab. The WiFi
  camera picture for a Windows PC browsing on a plain `http://` page crosses the same network on
  port **8788** (UDP + TCP); nothing to open on Home Assistant OS.
- **Leave it started.** *Start on boot* is on by default. Scheduled mows and fault
  auto-recovery run from the app, so if it's stopped, they don't happen.
- **Your data persists.** Login, settings, and map backups live in the app's persistent
  data folder and survive every update and rebuild.
- **Want entities too?** This app is the Toolkit dashboard. The Toolkit can *also* publish your
  mower into Home Assistant as a device with around 70 entities and buttons, and build
  you a dashboard for it — see **[Your Mower in Home Assistant](Home-Assistant-Entities)**. That
  works whether the Toolkit runs as this app or on any other machine.
  **[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** is another route to
  entities; all of these coexist, with one caveat below.

> ### ⚠️ One connection per Lymow account
> The Lymow cloud allows **one connection per account**. If the official phone app, a second
> toolkit install (say a NAS *and* this app), or another integration is signed in at the
> same time, they take turns kicking each other offline. The toolkit detects this and says so
> plainly in the header ("another app is using this account") rather than fighting for the
> connection — but the fix is to run **one** toolkit and close the official app when you're
> not using it. See **[Troubleshooting](Troubleshooting)**.

## Automatic updates

Home Assistant shows an **Update** button on the add-on page when a new version is out, and the
Toolkit shows a ⚠️ in its own header.

To update without pressing anything, turn on **Auto update** on the add-on page. **Watchdog**,
beside it, restarts the add-on if it ever stops — worth having on for a mower being monitored.

Add-on updates belong to Supervisor, which already knows how to do them safely, so the Toolkit
does not try to update itself here.

## Updating

When a new toolkit version is released, Home Assistant shows an **Update** button on the
app's page. Click it — your login, settings, and backups are preserved.

## Uninstalling

The app's page → **Uninstall**. That removes the app and its data. To also stop tracking the
repository: **⋮ → Repositories** → remove the URL.

## Trouble?

- **The toolkit doesn't appear in the store** → refresh the page, then reload the browser. Confirm
  the repository URL was added exactly as above.
- **Install or update fails while downloading** → a slow or interrupted connection is the usual
  cause. Retry, and check the app's log for the actual error.
- **Check for updates shows nothing, and Home Assistant's own Storage or Logs pages will not open**
  → the Home Assistant disk is probably full: Home Assistant refuses add-on updates under 2 GB free.
  Open the Toolkit and look at **Advanced Data → Toolkit computer**, which shows the free space on
  that disk. Versions before v2.1.7 left one image behind per update; reclaim them once from the
  Home Assistant console (`login`, then `docker image prune -a -f`), then restart Home Assistant.
- **Web UI won't open** → make sure the app is **Started**, then check its **Log** tab.

More in **[Troubleshooting](Troubleshooting)**.
