# Sh1nne-Tools

A Windows companion app for people who play games. One window brings together what usually takes several tools: a
live view of the system, network checks built around what games need, drive and hardware health, a cleaner and
uninstaller, and Windows settings it writes down so they can be put back. A notch at the top of the screen and an
optional dock at the bottom keep the everyday parts within reach.

![Home](images/home.png)

*The screenshots on this page use sample data.*

## Features

The sidebar keeps the pages in groups. Home and Settings stand on their own.

- **Home**: your whole system at a glance: CPU temperature, RAM, the health of each drive and your internet ping, with
  quick actions. Once after a new install, a welcome card shows where to start; nothing changes until you click.
- **Monitor**: Diagnostics (why the CPU slows down, risky settings, recent problems), Tasks (live graphs, every
  running process and the apps that start at sign-in), Network (a speed test, WARP against a direct connection and the
  ping per city) and Disk Health (the health and temperature of each drive).
- **Performance**: RAM & Boost clears Windows' standby memory when a game runs short of it. Debloat Tools has Windows
  settings, apps and features with presets first; every change is written down first and settings can be put back.
  A removed app can be installed again only while the Microsoft Store still has it: a few retired apps can't, and each
  says so before it is removed. The Cleaner uninstalls programs and removes what they leave behind: the registry parts
  are backed up first and files go to the Recycle Bin. Junk files are deleted for good.
- **Game Mode**: your games, a scan for games no launcher lists, the ping to each game's servers, your other apps set
  lower while a game runs, and a short report after each game session.
- **Productivity**: To-do, Focus timer, Water reminder, Shelf and Notifications, each on a page of its own; the notch
  shows the same data. Removing something from the shelf only takes it off the shelf: the file stays where it is.
  Notifications are kept in memory only.
- Only some kinds of file open (Shelf, Notifications): pictures, sound, video, text, zip files, PDF and
  .docx/.xlsx/.pptx; any other kind only shows in its folder.
- **Appearance**: the Notch, a capsule at the top of the screen with the clock, your stats, music, a focus timer,
  to-dos and notifications; and the Dock, an experiment, off at first.
- **System**: Sound, Preferences, Classic Windows Panels, Virtual Memory and Environment Variables.
- **My protected apps** (Settings): one list you fill yourself. Automatic features never close, end or lower an app on
  it.
- **Updates**: once a day, Sh1nne-Tools looks for a new version and lets you know. Downloading is up to you.

![Tasks](images/tasks.png)
![Network](images/network.png)
![To-Do](images/todo.png)
![Shelf](images/shelf.png)

## Requirements

- Windows 10 (version 2004 or later) and Windows 11, 64-bit.
- Administrator rights: Windows asks (UAC) each time Sh1nne-Tools starts, because its sensors need them. If you say
  no, it runs without them.
- [PawnIO](https://pawnio.eu) for the CPU's temperature, clock and power, on Intel processors and on AMD Ryzen (new in
  1.1.0). The installer offers PawnIO's own, unchanged setup; without it, Sh1nne-Tools runs without those readings.
  Sh1nne-Tools only reads through PawnIO; it never changes CPU or fan settings.

## Install

1. Download `Sh1nne-Tools-2.1.0-setup.exe` from [Releases](https://github.com/M0rph1neee/Sh1nne-Tools/releases).
2. Check that the file is the one published: in PowerShell, run

   ```powershell
   Get-FileHash .\Sh1nne-Tools-2.1.0-setup.exe -Algorithm SHA256
   ```

   and compare the result with the SHA-256 shown on the release page.
3. Run it. The installer is not code-signed, so Windows SmartScreen may say "Windows protected your PC". Click
   **More info**, then **Run anyway**.

The installer puts Sh1nne-Tools in `C:\Program Files\Sh1nne-Tools` and adds it to the Start menu. You can also choose a
desktop shortcut and **Start with Windows** (in the tray, when you sign in); both are off unless you tick them.

## Uninstall

Open **Settings > Apps > Installed apps** (Windows 11) or **Settings > Apps > Apps & features** (Windows 10), then
**Sh1nne-Tools > Uninstall**. The uninstaller asks two things:

- **Undo the changes Sh1nne-Tools made to Windows** (on): Windows settings, services and startup apps it changed are
  put back, where Windows still has the value Sh1nne-Tools set. A change whose undo would install something (an app or
  a Windows feature), and a changed environment variable, are left to you.
- **Also delete my Sh1nne-Tools settings, records and logs** (off).

A silent uninstall (`unins000.exe /VERYSILENT`) puts the changes back too, as that is the default. Add `/UNDOALL=0` to
leave them as they are, or `/DELETEDATA=1` to also delete the settings, records and logs.

PawnIO stays installed, because other apps may use it. To remove it, uninstall **PawnIO** in the same list.

## Privacy

Sh1nne-Tools has no account, no telemetry and no ads.

**Files it makes.** Everything it stores stays on your PC:

- `%LOCALAPPDATA%\Sh1nne-Tools`: settings, to-dos, shelf entries, test history, match servers seen while playing,
  recent alerts, game session reports, each game's last ping, the last drive check, the lyrics cache, the records of
  your own startup app and sound changes, and logs.
- `%ProgramData%\Sh1nne-Tools` (only administrators can change it): the records of Windows changes and of startup app
  and sound changes for all users, the backups the Cleaner makes before removing something, the records of what an
  installer added while the Cleaner watched it (so that program can be removed cleanly later), and a copy of the boot
  settings made before the boot menu is changed.

**Screenshots.** While the switch is on (Notifications page, Quick notifications), Sh1nne-Tools watches Windows'
Screenshots folder on this PC for new pictures only. Nothing is sent anywhere, and picture names are never written to
the log. The notification history is kept in memory only and is gone when the app closes.

**Connections it makes.** Only these:

| When | Where | What is sent |
|---|---|---|
| While running, every 30 seconds (every 5 seconds while offline, and while the Home page is open) | Ping to `1.1.1.1`, and to `8.8.8.8` when that one doesn't answer | A ping packet, for the online status in the notch and the internet round trip on Home |
| Once a day | `api.github.com` (this repository's latest release) | A plain request for the newest version number: no account, no id, nothing about you or the PC |
| You run a speed test | `www.cloudflare.com/cdn-cgi/trace`, `speed.cloudflare.com`, ping to `1.1.1.1` | Test data, about 100 MB in total |
| You run a ping test (per city or per game) | Ping, or a TCP connection to port 443 if ping is blocked, to `1.1.1.1` and Amazon Web Services endpoints; per game also `www.cloudflare.com/cdn-cgi/trace` to find your country | Ping packets |
| You run WARP vs direct (after a confirmation) | Switches WARP through Cloudflare's own `warp-cli` on your PC, then the same pings | Ping packets |
| You run Measure while playing (after a confirmation, unless you chose not to be asked again for that game) | A traceroute (up to 30 hops) to the game's match server, then 20 pings to the server or the last router before it | Ping packets |
| Measure while playing by itself is on (off at first): once per game session, 3 minutes after the game starts, without asking for each game | The same traceroute and pings to the game's match server | Ping packets |
| You test the ping of servers saved while playing | The same server or router | Ping packets |
| Lyrics are on (off at first) | `lrclib.net` | The song's title, artist, album and length |

Like any connection, these servers see your IP address. The speed test, ping test and lyrics requests name the app and
its version as their User-Agent (for example `Sh1nne-Tools/1.0.0`); the update check names only the app.

Web pages and Microsoft Store pages open in your browser or the Store app only when you click them. Windows features
you turn on are downloaded by Windows itself.

## License

Sh1nne-Tools is free to use; it is not open source. See [LICENSE](LICENSE).

## Third-party software

- Made with [Slint](https://slint.dev), under the Slint Royalty-free Desktop, Mobile, and Web Applications License,
  version 2.0:

  [![Made with Slint](images/MadeWithSlint-logo-whitebg.png)](https://slint.dev)
- [PawnIO](https://pawnio.eu) by namazso: the driver is GPL-2.0 (with an exception), its modules LGPL-2.1. Its source
  is at [github.com/namazso/PawnIO](https://github.com/namazso/PawnIO).
- The Rust libraries Sh1nne-Tools is built with, and their licenses, are listed in
  [THIRD-PARTY-NOTICES](THIRD-PARTY-NOTICES.txt).
