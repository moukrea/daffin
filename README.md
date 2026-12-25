# daffin

daffin is nebul.'s games frontend: every game of the home in one library, played from any screen. This repository
holds its downloads only: the Android app, the Linux packages (`.deb` and `.rpm`, x86_64) and, in the releases that
carry one, the Windows installer (`.exe`, x86_64) on the [releases](https://github.com/moukrea/daffin/releases) page,
and the page at [moukrea.github.io/daffin](https://moukrea.github.io/daffin/) that the apps read to update themselves.
The source code is private for now and will be published, under the same license, when daffin's early access ends.
Each release keeps, next to its APK or its packages, the sources that the licences of the third-party code it contains
ask for (`.crate` files and the built-in player's source archives), for as long as that release is distributed.
daffin's checks also run here, on GitHub Actions (`.github/workflows/ci.yml`): started by hand on a commit of the
private source, which never leaves the runner. Releases are kept unless a licence problem forces their withdrawal, as
on 7 November 2026, when the first two releases were withdrawn because they contained a font whose licence did not
allow publishing it.

## What it does

daffin is in early access, on request, on Linux, Windows, Android and Android TV. It works at home without an account.

- PC games: those the launchers of a Linux or Windows computer have, streamed from it to the other screens.
- Older consoles, on Linux, Android and Android TV: the app plays them itself, up to the PlayStation, with the Nintendo
  DS, and the PSP and the Saturn as an experiment. The Windows app does not carry this player. On every system, the app
  can stream them from the computer that has them, where an emulator is installed.
- Cloud games: daffin lists them and opens the service's own app or page.
- Away from home: the same games, over a direct and encrypted connection, with a nebul. account that has its place in
  the early access. The device is on Android or Linux.
- With a friend: a person who streams a game can invite one friend to join it from Android or Linux, with a nebul.
  account each. The friend sees the computer's whole screen.

daffin supplies no game, no ROM, no BIOS file and no key. [What works, and its limits](https://daffin.one/limits) says,
feature by feature, what has been checked and what has not yet.

## Downloads and licence

Nothing here is signed with a paid certificate. The Windows installer is unsigned: every new
installer downloaded from here makes Windows' SmartScreen show « Windows a protégé votre ordinateur » (« Windows
protected your PC »); « Informations complémentaires » (« More info »), then « Exécuter quand même » (« Run anyway »),
runs it. Check its SHA-256 against the release's `SHA256SUMS` first (SECURITY.md).

daffin is a preview: there is no warranty and no support, and issues and pull requests are not
accepted here. See [SECURITY.md](SECURITY.md) for the security model and for checking a download. daffin is licensed
under the GNU Affero General Public License v3.0 only ([LICENSE](LICENSE)).
