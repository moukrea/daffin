# Security model — unaudited preview

daffin's host runs in the user's session on a computer: it reads what game launchers and stores leave on disk and
starts games. A device paired with the host can do there almost all that the daffin app does on that computer: browse
the library, install, start and stream games, change the settings, the command that starts an emulator included. While
it streams a PC game, it has the computer's keyboard and mouse too. Treat it as someone sitting at that computer.
Pair only your own devices. A friend invited to a game is not a paired device and can do far less (« A friend in a
game », below).

## What is protected

A device pairs with a code the host shows: a long code, or a short 10-digit one checked with the CPace protocol, so
that whoever overhears an attempt cannot test guesses offline. A code lasts ten minutes and works once, on the
computer's local network. One exception: a paired device can ask the host for a code for one more device, and that long
code also works from another network, for a device signed in to the same nebul. account. The host can revoke a device at
any time, which closes its connections at once.

The link between a paired device and the host is encrypted and authenticated by a random 256-bit secret per device,
with ephemeral ECDH and AES-GCM, at home and away. At home, a device reaches the host on TCP port 47630, which is open
only while a device is paired or a code waits. The picture and the sound of a streamed game go from the computer to the
device over an encrypted connection of their own (WebRTC), whose certificate the device checks over that link.

## Playing away from home

« Jouer hors de chez moi » (play away from home, in Réglages › Appareils) lets paired devices reach the computer from
another network. It is on unless the person turns it off, and does nothing until the computer is signed in to a nebul.
account that has its place in daffin's early access and has agreed to the measurement of usage: before that, no relay
is reached and no port is asked for. Turned off, the computer leaves the relay, closes these connections and gives the
router's ports back.

- **Who gets in.** Paired devices only, with the same secret as at home. The device finds the computer through the
  nebul. account, so it is signed in to the same one.
- **What the relay sees.** nebul.'s relay puts the two in contact and does nothing else: no game, picture, sound or file
  goes through it. The messages it passes are encrypted by the link above, and it learns neither the pairing codes nor
  the devices' secrets. It does see which access key connects, whether it is a computer's or a device's, the IP address,
  and the start and end of each connection; this log is kept for one year, as French law asks
  (https://daffin.one/privacy). nebul.'s account server keeps the name of each computer reached this way and where to
  find it on the relay.
- **The direct link.** Everything else goes from one to the other directly, encrypted, and each sees the other's public
  IP address. When no direct path exists, nothing is played: no server carries the game in its place. While it
  connects, the device asks Cloudflare's STUN server (stun.cloudflare.com) for its own public address; the request
  carries no name, no account and no content.
- **The router's ports.** The computer may ask the router (UPnP, NAT-PMP or PCP) to open UDP ports to it: 3478, 3479 and
  19309 for the link, 19302 to 19308 for a game's stream. Each is asked for one hour at a time. A device that comes in
  there has been put in contact by the relay first, and proves its secret again on the link.

## A friend in a game

From the device where they stream a game, a person can invite one friend, a profile of another nebul. account that
accepted their link, to join it. It needs « Jouer hors de chez moi ». `friend_play = false` in `host.toml` turns it off
on a computer, invitations received included.

- **Not a pairing.** The friend's device is not added to the paired devices, and no secret of it is kept. The
  invitation is for that friend alone, works once and lasts ten minutes. The relay passes it sealed for the friend's own
  computer, and the friend's device proves whose it is before it is shown anything.
- **What the friend sees and hears.** The computer's whole screen and all its sound, notifications and calls included,
  not the game alone. The app says so before each invitation, and a banner on the computer's screen says that a friend
  sees it. Where that banner cannot show, no friend comes in. On Windows, a game in exclusive full screen covers it.
- **What the friend can do.** Play with one controller, without its Guide button, write, and talk. The host refuses
  their device everything else: the library, the files, the settings, starting a game, the keyboard and the mouse. What
  a controller can do in the game, they can do, its purchases and its chat included.
- **For how long.** As long as that game is streamed. It ends when the person disconnects the friend, stops the stream,
  or removes or blocks the friend, and when a child profile joins the game. If the person's own device loses its
  connection, the friend's controller stops counting at once, and the stream ends about ten seconds later unless that
  device is back.
- **Messages and voice.** They pass through the computer that invites, encrypted between it and each of the two devices.
  It hands them on and neither keeps nor logs them; the messages are forgotten when the game ends. nebul.'s servers can
  neither read nor hear them. A microphone is off until its owner turns it on.
- **Addresses.** The picture and the sound go directly: the computer and the friend's device each see the other's public
  IP address, and daffin keeps it on neither side.
- **Being invited.** Only a profile that shares its activity with its friends, under the text that says so, can be
  invited. A friend who invites it then learns whether one of its computers is on and can receive the invitation. A
  child profile neither invites nor is invited, and no friend is invited while one plays in the game.

## The accounts kept on the computer

A person can connect the computer to their accounts at Microsoft, PlayStation, Epic Games and GOG, for daffin to know
which games they own. They sign in on the service's own page: daffin never has the password. It is given a code by that
page, or by the person, exchanges it at once and does not keep it.

- **What is kept.** The token that renews the connection, the games' identifiers and the dates; no name and no e-mail
  address. It stays on that computer, in daffin's own folder, in files that only that user of the system can open. They
  are not encrypted: a program that runs as that user, or an administrator, can read them. The secrets of the paired
  devices and the computer's own nebul. account are kept in the same way.
- **Who can use it.** No token is sent to nebul.'s servers, to a paired device or to a friend. Only the holder's profile
  of the nebul. account connects or disconnects these accounts; the other profiles of the computer see the games marked
  as owned.
- **What daffin does with it.** It reads the list of games, once a day. It buys nothing and changes nothing there.
- **When it goes.** « Se déconnecter » (sign out) erases the file at once, and so does the computer leaving its nebul.
  account. For Epic Games and GOG, daffin has a connection of its own only where Heroic Games Launcher has none, and
  erases it when it finds Heroic signed in there.

## The Android app and its updates

Every Android release on this repository is signed with daffin's release key. Its certificate's SHA-256 fingerprint
is:

```
9A:CC:F5:15:31:39:97:58:4F:04:39:80:98:80:A3:5E:A7:52:02:D0:B8:E9:85:9B:C7:A0:83:6C:F1:E0:E2:E9
```

To check a downloaded APK, run `apksigner verify --print-certs` on it (Android SDK build-tools): the signer's SHA-256
digest must be this one, and the file's SHA-256 the one listed in the release's `SHA256SUMS`.

The app updates itself only from this repository. It reads `config.json` on this repository's page, downloads the APK
of the release that file names from this repository's releases, keeps it only if its SHA-256 is the one listed in that
release's `SHA256SUMS`, and checks that it is daffin, newer than the installed app and signed by the same key. Android
then asks the person to confirm; nothing is installed without their tap.

On every system, the app looks for a new version by itself, unless « Rechercher automatiquement » (look automatically,
in Réglages › Mises à jour) is off. Each look gives GitHub, which hosts this repository, the device's IP address and the
name of the app's updater (Android's or a computer's).

## The Linux packages and their updates

The Linux packages (`.deb` and `.rpm`) are not signed. To check a downloaded package, compare its SHA-256 with the one
listed in the release's `SHA256SUMS`.

The desktop app updates itself only from this repository, and only when it was installed from one of these packages.
It reads `config.json` on this repository's page, downloads the package of the release that file names from this
repository's releases, and keeps it only if its SHA-256 is the one listed in that release's `SHA256SUMS`. It then runs
the installed `/usr/bin/daffin-host` as root through `pkexec`. The system asks for an administrator's password, and
nothing is installed without it. That program copies the package where only root can write, checks the SHA-256 of its
copy, and hands the copy to the system's package manager. Up to daffin 0.12.0, the package manager was given the
downloaded file itself, in the user's cache: another program of the same user could have replaced it between the check
and the installation. Unlike on Android, no signature ties an update to daffin's key. An update is trusted
because it comes over HTTPS from this repository's releases.

## The Windows installer and its updates

The Windows installer (`.exe`, in the releases that carry one) and the programs it installs are not signed, and no
signing certificate is bought. Windows' SmartScreen therefore warns every time a new installer downloaded from here
is run: « Windows a protégé votre ordinateur » (« Windows protected your PC »), then « Informations complémentaires »
(« More info ») and « Exécuter quand même » (« Run anyway »). Before that, compare the installer's SHA-256 with the one
listed in the release's `SHA256SUMS`. It installs for the current user only, in their own folder, and needs no
administrator.

The Windows app updates itself only from this repository, and only when it was installed by this installer. It reads
`config.json` on this repository's page, downloads the installer of the release that file names for Windows from this
repository's releases, and keeps it only if its SHA-256 is the one listed in that release's `SHA256SUMS`. It then runs
it for the current user, with no window. If the computer shares its games and its new host does not answer, the
previous version is put back. No signature ties an update to daffin, and nothing asks the person to confirm it after
they chose to install it. An update is trusted because it comes over HTTPS from this repository's releases.
From daffin 0.13.0, a computer that shares its games also does this by itself (next section).

## A machine that shares its games updates itself

From daffin 0.13.0, a machine that shares its games (daffin's own service, `daffin-host`) also looks for a new version by
itself, when it starts and then every 15 minutes, in the same `config.json`. It installs the release that file names once
nothing is under way on the machine: no game played or streamed, no copy of a save or of a game, no installation, no
pairing code on a screen, no sign-in, and nobody at its own daffin window in the last five minutes. Nobody is asked first. « Mises à jour automatiques de la machine » (Réglages ›
Machine, from the machine or any device paired with it; `daffin-host auto-update off` in a terminal) turns the installation
off: the machine then says that a version is there, and waits for someone to press. Each look gives GitHub the machine's IP
address and the number of its daffin version.

- **On Linux**, it takes the release's `daffin-desktop-v<version>-x86_64-host.zip`, keeps it only if its SHA-256 is the one
  listed in that release's `SHA256SUMS`, and puts the programs in the user's own folder, `~/.local/lib/daffin/versions`. No
  administrator's right is asked for nor used, and the installed package stays as it was: the app itself still updates as
  above, with the password.
- **On Windows**, it takes the installer, checks it as the app does, reads its SHA-256 once more right before it runs it,
  and runs it for the current user, with no window. The app comes with it: its window, if it was open, closes and opens
  again once the update is over.

The new version must then answer as the one before it did (the same machine, the same paired devices, the same account, its
library open). If it does not, the previous version comes back with its data, and the machine does not try that release
again. As for the app on these systems, no signature ties an update to daffin: it is trusted because it comes over HTTPS
from this repository's releases, so whoever could publish a release here could change these machines. A development build,
or a service set up by hand, never updates itself.

## Virtual controllers on a Linux computer

For the games played from another device, daffin creates a virtual controller, keyboard and mouse on the computer, through
`/dev/uinput`. Linux keeps that to the administrator. A udev rule gives it to the person whose session is open at the
computer: `60-daffin-uinput.rules`, with `60-daffin-uinput.conf`, which loads the kernel's `uinput` module.

- **What it allows.** Any program of that open session, not only daffin, can then create a virtual device: a controller,
  but also a keyboard or a mouse, and so type and click in that session as the person would. Steam's own rules allow the
  same. It gives nothing to another user of the computer, nor to a program without an open session there, and no other right
  of the administrator.
- **How it comes.** The `.deb` and `.rpm` packages bring it in `/usr/lib` and apply it. Where daffin runs without them, the
  app proposes it once: it says why, what it allows and the exact text of what it puts in `/etc`, and nothing is done
  without the person's « Autoriser » (allow), then the administrator's password in the system's own window. Refused,
  everything else works.
- **How it goes.** Removing the package takes the right back at once, the files in `/etc` included. What the app put
  without a package is taken away by « Retirer » (remove) in Réglages, or by `daffin-host virtual-input off`. Another
  program's rule, such as Steam's, stays and may still give the same right.

## Virtual pads on a Windows computer (HIDMaestro, optional)

A Windows computer that shares its games can make Xbox 360 pads for the devices that play from it through HIDMaestro
(https://github.com/hifihedgehog/HIDMaestro, MIT). It happens only if the person accepts it on daffin's screen, then in
Windows' own administrator prompt.

- **What is downloaded.** Neither HIDMaestro nor .NET is in daffin's installers. daffin downloads HIDMaestro's v2.2.0
  release from its project, and Microsoft's .NET 10.0.15 runtime from Microsoft's site. Both come from pinned links,
  and each is kept only if its size and digest are the ones daffin pins (SHA-256 for HIDMaestro, SHA-512 for .NET).
  The download goes to the account's own folder, from which nothing is ever run.
- **Where it goes.** The elevated install checks both again, then copies them, with daffin's own helper `daffin-hm`, into
  `%ProgramFiles%\daffin-hm`. That folder is made anew with an access list of SYSTEM and Administrators only, nothing
  inherited. The runtime there is a private copy for the helper alone: a .NET already installed on the computer is
  never used, changed or removed.
- **The service.** The helper runs from that folder as the Windows service `daffin-hm`, under the LocalSystem account.
  It starts on demand, when daffin starts a stream that needs pads, and stops after two minutes without one. At each
  start it checks every file of its folder against the SHA-256 written at install, and refuses to run on any mismatch
  or extra file. It checks HIDMaestro's SDK again right before loading it. The service's own access list lets the
  account that accepted start it and query it, nothing more.
- **Who can talk to it.** It opens no network port. Its only way in is the local named pipe `\\.\pipe\daffin-hm`:
  - its access list admits SYSTEM and the account that accepted (its SID) only (one account at a time, below);
  - it is created with `PIPE_REJECT_REMOTE_CLIENTS`, so nothing reaches it over the network (SMB);
  - it is created as the first instance: if another program already holds the name, the service serves nothing
    (Windows sees it start, then stop);
  - it serves one client at a time;
  - daffin's own clients (the stream's agent, the self-test) open it anonymously, so the service gets nothing of their
    account's token, and use it only when the process serving it is the `daffin-hm` service: a pipe of that name made by
    another program while the service is stopped is refused, and no pad state is written to it.
- **What it can be asked.** Four commands, each a fixed 20-byte frame: create a pad, a pad's state (buttons, sticks,
  triggers), remove a pad, remove them all, for slots 0 to 7. No command takes a path or text, and none opens a file or
  starts a process.
- **Its updates.** An update of daffin never changes the service's folder. When a new version of daffin carries
  another version of its helper, or other pinned versions of HIDMaestro or .NET, it says so in its settings
  (« Mettre à jour HIDMaestro »), behind the same screen and Windows' administrator prompt. If only daffin's helper
  changed, the elevated step checks its three files against the SHA-256 daffin was built with, stops the service and
  replaces them, with their lines in the folder's list of SHA-256; nothing is downloaded, and the service's settings,
  the access lists and HIDMaestro stay as they were. Otherwise the download and the elevated install run again, as
  the first time: the service and its folder are removed, then made again. The certificate HIDMaestro already added
  to the computer is kept; HIDMaestro makes a new one only when none with its key is there. Which version is
  installed is recorded in the service's registry key (under `HKLM`): two SHA-256: one of the helper's source files,
  the other of the pinned downloads and the folder's layout; only the elevated install and update write it.
- **One account at a time.** The service and its pipe serve one Windows account of the computer: the last one that
  accepted. The account that accepted can change, and only an administrator can change it. Another account of the
  same computer sees in its settings that HIDMaestro is installed for another account; daffin learns this by asking
  Windows to open the service with the rights to start it and query it, which its access list grants only to the
  account that accepted and to administrators running elevated, so no account is told another's name or identifier.
  An account that sees this can accept in its turn (« Utiliser HIDMaestro avec ce compte »), behind the same kind of screen and
  Windows' administrator prompt. The elevated step writes that account into the service's access list and into the
  file in the service's folder from which the pipe's access list is made, then stops the service: the account before
  can no longer start it, its games lose their pads, and the next start serves the new account only. If the service
  cannot be stopped, it serves the account before until it stops: after two minutes without a client, or at the
  computer's next restart. The account before can take it back the same way. Nothing is downloaded, and HIDMaestro, its driver, its certificate, the helper's files and the
  recorded version stay as they were.
- **The certificate.** HIDMaestro adds to that computer a trusted certificate made for it alone, valid 10 years, which
  signs its driver. Its key stays on that computer, readable only by Windows and its administrators.
- **Uninstalling.** Uninstalling daffin removes the service and its folder, the runtime with them, every time. It
  also asks whether to remove HIDMaestro and its certificate; if the person chooses to, HIDMaestro's own uninstaller
  removes them.

## Reporting a vulnerability

Report it privately from this repository's Security tab (« Report a vulnerability »), not in public.
