# REPley Ride beta

Indoor riding on your smart trainer, with calm scenery and your own videos alongside. Free while we
test it. You sign in to REPley Ride with your email: it sends you a code to type in.

## What you need

- A smart trainer: one that sets its own resistance. If it works with Zwift, it almost certainly works here.
  That is Wahoo KICKR, CORE, SNAP and MOVE; Tacx NEO and Flux; Elite Direto, Suito and Justo; Zwift Hub; Saris
  H3; and most others from about 2020 on. It connects over Bluetooth (FTMS), or over an ANT+ USB stick (FE-C). The KICKR CORE is tested on both; the rest use the same standards and are not yet tested, so tell us how
  yours goes. The full list is on [REPley's trainer help](https://www.buildstability.com/help/client-ride-trainers-and-connections).
- A Mac, a Windows 10 or 11 PC, or a Linux computer, with Bluetooth or an ANT+ USB stick.
- A heart-rate strap if you have one. It is optional.

## 1. Download

| Your computer | Download |
|---|---|
| Mac with an Apple chip (M1 or later) | [REPley-Ride-mac-apple-silicon.dmg](https://github.com/Matt-Crofts/repley-ride-releases/releases/latest/download/REPley-Ride-mac-apple-silicon.dmg) |
| Mac with an Intel processor | [REPley-Ride-mac-intel.dmg](https://github.com/Matt-Crofts/repley-ride-releases/releases/latest/download/REPley-Ride-mac-intel.dmg) |
| Windows 10 or 11 | [REPley-Ride-windows.exe](https://github.com/Matt-Crofts/repley-ride-releases/releases/latest/download/REPley-Ride-windows.exe) |
| Linux | [REPley-Ride-linux.AppImage](https://github.com/Matt-Crofts/repley-ride-releases/releases/latest/download/REPley-Ride-linux.AppImage) |

Not sure which Mac you have? Choose Apple menu > About This Mac: it says **Chip: Apple M…** for an Apple chip, or
**Processor: Intel** for Intel. Each Mac download carries only what that chip needs, so it is about 100 MB smaller than
one for both.

These links always give the newest version. Every download's checksum is in `SHA256SUMS` on the release.

## Versions

| Version | Released |
|---|---|
| **0.18.15** (newest) | 12 Dec 2026, 10:19 PM |
| 0.18.14 | 27 Nov 2026, 3:29 PM |
| 0.18.13 | 27 Nov 2026, 12:14 PM |
| 0.18.12 | 22 Nov 2026, 6:28 PM |
| 0.18.11 | 22 Nov 2026, 1:23 PM |
| 0.18.10 | 13 Nov 2026, 3:15 PM |
| 0.18.9 | 11 Nov 2026, 12:49 PM |
| 0.18.8 | 10 Nov 2026, 9:13 PM |
| 0.18.7 | 7 Nov 2026, 1:24 PM |
| 0.18.6 | 7 Nov 2026, 10:37 AM |
| 0.18.5 | 4 Nov 2026, 8:27 AM |

The newest is at the top, with when it came out (Melbourne time). When a newer version than yours is out,
REPley Ride says so on its start screen, with a link back here.

## 2. Install

**Mac**
1. Open the downloaded file and drag REPley Ride into Applications.
2. Open REPley Ride from Applications. It is signed and checked by Apple, so it opens straight away.
3. When REPley Ride asks to use Bluetooth, click **Allow**.

**Windows**
1. If Edge holds the download and says the file "isn't commonly downloaded", open Edge's downloads (the arrow at
   the top right, or Ctrl+J), click the three dots beside REPley-Ride-windows.exe, then **Keep**, then **Show more**
   and **Keep anyway**. Until you do, the file sits in Downloads as "Unconfirmed ... .crdownload".
2. Open the downloaded file. While REPley Ride is new, Windows may say it protected your PC. Click
   **More info**, check the publisher reads **Chain Brothers Pty Ltd**, then click **Run anyway**.
   REPley Ride installs and opens. You do this once: later versions come through the app itself, which fetches and
   installs them with one click on its start screen, with no browser and no warning in the way.
3. Make sure Bluetooth is on in Settings, Bluetooth & devices. Windows has had the least testing so
   far, so tell us how it goes.

**Linux: Arch and Omarchy**

Add the REPley Ride repository once, then install it like any other package. It appears in the app menu.

On Omarchy, which takes system updates only through `omarchy update`:

```bash
grep -q '^\[repley-ride\]' /etc/pacman.conf || sudo tee -a /etc/pacman.conf >/dev/null <<'EOF'

[repley-ride]
SigLevel = Optional TrustAll
Server = https://github.com/Matt-Crofts/repley-ride-releases/releases/latest/download
EOF
omarchy update && sudo pacman -S repley-ride-bin
```

On other Arch:

```bash
grep -q '^\[repley-ride\]' /etc/pacman.conf || sudo tee -a /etc/pacman.conf >/dev/null <<'EOF'

[repley-ride]
SigLevel = Optional TrustAll
Server = https://github.com/Matt-Crofts/repley-ride-releases/releases/latest/download
EOF
sudo pacman -Syu repley-ride-bin
```

After that, REPley Ride updates with your normal system update (`omarchy update` on Omarchy).

The packages are built from a public recipe (`repley-ride-bin-recipe.tar.gz` on each release) and are not signed
yet, which is what the `SigLevel` line allows for.

**Other Linux**
1. Make the file runnable: in your file manager, right-click it, choose **Properties**, and turn on the option to run
   it as a program. Or in a terminal: `chmod +x ~/Downloads/REPley-Ride-linux.AppImage`
2. Double-click it to open.

## 3. Sign in

The first time REPley Ride opens, it asks for your email, then for the code it sends you. Your REPley
account is how the beta knows you: use the same email on each computer.

## 4. Set up and ride

1. On **Your rider**, set your weight, then pedal to wake your trainer and choose it. Choose your
   heart-rate strap too, if you have one, and wet its electrodes before you ride.
2. Click **Next**, then **Start ride**. No trainer to hand? The eye beside Start rides it with the simulator, to look around.
3. During a ride, press **?** to see the keys.

Close Zwift, the Wahoo app or any other training app first: only one app at a time can control the
trainer. With an ANT+ stick, quit Garmin Express too (on a Mac, Garmin's ANT Agent): one app at a time can use the
stick. On Windows the stick uses Dynastream's driver, the one Zwift uses: if REPley Ride says the stick needs it,
**Open Windows Update** shows it under the optional updates.

If your trainer connects but will not take control, update its firmware in its maker's app (the Wahoo app for a
KICKR: Devices, your KICKR, Update firmware), close that app, and try again. On Windows, also remove the trainer
from Settings, Bluetooth & devices if it is listed there, and turn Bluetooth off and on.

After your first ride, REPley Ride asks two quick questions. Your answers shape what we build next.

## Updates

When a new version is ready, the start screen says so. Download it from this page and install it
over the old one: on a Mac, drag it into Applications again; on Windows, open the new installer; on
Linux, replace the old file. If you paired with REPley on a beta build from before 0.2.1, your Mac asks
once, when you next pair or a ride is sent, whether REPley Ride may use its keychain: click **Always Allow**.
Builds from 0.2.1 on are signed, so they are never asked again.

## Your data

While you are in the beta, the app tells us when you ride, for how long and how far, the scene and
mode, your trainer's model, your computer's system and the app version, so we can see what riders
use. After a ride on a trainer, or a start that fails, it also sends that session's Bluetooth log:
when your trainer and strap connected and dropped and what went wrong, so we can fix it. Never
your heart rate or power: your rides stay on your computer unless you send them to REPley or
Strava.

So that we can tell testers apart, and answer you, we keep the first name and email from your REPley
account next to those reports.

## Help

[REPley's trainer help](https://www.buildstability.com/help/client-ride-trainers-and-connections) covers which
trainers work, a trainer that will not show up or take control, and drops. In the app, **Can't find your
trainer?** on Your bike has the checks and sends us a setup report. Stuck, or found something broken? Tell whoever
sent you this page.
