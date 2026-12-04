# Security model — unaudited preview

daffin's host runs in the user's session on a computer: it reads what game launchers and stores leave on disk and
starts games. A device paired with the host can do what the daffin app does there: browse the library, start a game,
stream it. Pair only your own devices.

## What is protected

Devices reach a host on the local network only. A device pairs with a code the host shows: a long code, or a short
10-digit one checked with the CPace protocol, so that whoever overhears an attempt cannot test guesses offline. A code
lasts ten minutes and works once. The link between a paired device and the host is encrypted and authenticated by a
random 256-bit secret per device, with ephemeral ECDH and AES-GCM. The host can revoke a device at any time.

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

## The Linux packages and their updates

The Linux packages (`.deb` and `.rpm`) are not signed. To check a downloaded package, compare its SHA-256 with the one
listed in the release's `SHA256SUMS`.

The desktop app updates itself only from this repository, and only when it was installed from one of these packages.
It reads `config.json` on this repository's page, downloads the package of the release that file names from this
repository's releases, and keeps it only if its SHA-256 is the one listed in that release's `SHA256SUMS`. It then hands
the package to the system's package manager through `pkexec`. The system asks for an administrator's password, and
nothing is installed without it. Unlike on Android, no signature ties an update to daffin's key. An update is trusted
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
