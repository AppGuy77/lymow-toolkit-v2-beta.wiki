🌐 **🇬🇧 English** · [🇳🇱 Nederlands](Safety-and-Disclaimer-nl) · [🇩🇪 Deutsch](Safety-and-Disclaimer-de) · [🇫🇷 Français](Safety-and-Disclaimer-fr) · [🇪🇸 Español](Safety-and-Disclaimer-es) · [🇩🇰 Dansk](Safety-and-Disclaimer-da) · [🇫🇮 Suomi](Safety-and-Disclaimer-fi) · [🇸🇪 Svenska](Safety-and-Disclaimer-sv) · [🇨🇿 Čeština](Safety-and-Disclaimer-cs) · [🇸🇰 Slovenčina](Safety-and-Disclaimer-sk) · [🇭🇺 Magyar](Safety-and-Disclaimer-hu) · [🇪🇪 Eesti](Safety-and-Disclaimer-et) · [🇱🇻 Latviešu](Safety-and-Disclaimer-lv) · [🇱🇹 Lietuvių](Safety-and-Disclaimer-lt) · [🇮🇹 Italiano](Safety-and-Disclaimer-it) · [🇵🇹 Português](Safety-and-Disclaimer-pt)

# Safety and Disclaimer

Please read this once, properly. It's short.

## ⚠️ This software controls a real machine with spinning blades

- **Use it at your own risk.**
- **No warranty.** The Lymow Toolkit is provided **"as is"** under the GNU Affero General
  Public License v3. The authors are **not liable** for injury, property damage, or a lost or
  damaged mower.
- **Supervise your mower.** Do **not** treat remote start/stop, the camera, or the safety
  guards as a substitute for keeping people, pets, and hands clear of the blades.
- **You are responsible** for complying with your mower's warranty terms and any laws that
  apply where you live.

## About the safety guards specifically

The **[safety guards](Safety-Guards-and-Auto-Recovery)** — auto-pause, fault clearing,
auto-resume — are a convenience feature, not a safety system.

- **They only work while the toolkit is running.** If your computer is off, asleep, or the
  service is stopped, **none of them are active**.
- **They can't see what the mower can't see.** They react to what the mower reports.
- **They deliberately clear some faults automatically.** That's what makes them useful, and
  it's also why every fault carries its **own restart count** — so a genuinely stuck mower stops being
  restarted.
- **The mower's own firmware always has the final say.** It refuses to move while a real
  hazard, such as being lifted or tilted, persists. The toolkit cannot and does not override
  that.

## About manual blade spin

Manual blade spin in the **[Remote tab](Remote-Tab)** turns real blades on demand.

- Keep people, pets, and hands clear.
- Never do it with the mower lifted, tilted, or upside down.
- The toolkit enforces a rule that **blades only spin while a live camera picture is
  arriving** — lose the video and they stop. That is a backstop, not permission to be careless.

## Independent project

**Not affiliated with, endorsed by, or supported by Lymow.** "Lymow" and "Lymow One" are used
only to describe what this software is compatible with. Please don't contact Lymow support
about the toolkit — they didn't write it and can't help with it.

## Your data

- You sign in with **your own** Lymow account. Nothing is shared with anyone else, and there's
  no third-party analytics or telemetry.
- Your **map is the GPS boundary of your property**. Never paste raw map or position data into
  a public issue or forum post. See
  **[Reporting Bugs and Security Issues](Reporting-Bugs-and-Security)**.

## Security posture

- The dashboard is a **password-protected local web server**. Choose a strong password.
- **Remote access is optional.** Only enable it if you understand that it makes the dashboard
  reachable from the internet — still behind your password. LAN-only or a VPN is safer. See
  **[Remote Access and Your Phone](Remote-Access-and-Phone)**.
- Found a vulnerability? Report it **privately** — see
  **[Reporting Bugs and Security Issues](Reporting-Bugs-and-Security)**. Please don't post
  working exploits publicly.

## License

**GNU Affero General Public License v3.** Forks and redistributions must remain open under the
same license.
