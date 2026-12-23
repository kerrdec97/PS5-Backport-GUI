# 🎮 PS5 Backport

**Batch PS5 backporting made simpler, faster and more accessible.**

> [!WARNING]
> ## ⚠️ Important — Early Public Beta
>
> PS5 Backport is experimental software.
>
> Bugs, crashes, black screens, missing audio, save problems and firmware-specific compatibility issues may occur.
> PS5 Pro compatibility remains an active area of investigation. A game that works on one firmware or console model
> may not work on another.
>
> A completed backport does not guarantee that the game will launch or remain stable during longer gameplay.
> Always preserve your original files and keep backups. Use the tool at your own risk, and report problems with
> useful diagnostic evidence.

![PS5 Backport](screenshots/ps5-backport-gui.png)

---

## Current testing build — 0.3.6-test11 (23 December 2026)

### **[⬇ Download 0.3.6-test11](https://github.com/kerrdec97/PS5-Backport-GUI/releases/tag/testing-0.3.6-test11)** — Windows, Linux and macOS

**New in 0.3.6-test11:** **save fixes.** Some Unity games carry Sony's save code inside the main game file, where the save fix did not look, so the console refused every save. The program now finds it there too. **Nickelodeon Extreme Tennis Next! (PPSA34342) saves on a console with this fix.** Planet of Lana, 15in1 Solitaire, REYNATIS, Ufouria 2, The Karate Kid: Street Rumble and Motorcycle Mechanic Simulator 2021 get it as well, and Baldur's Gate 3 gets a different save fix; none of those has been tried on a console yet. If one of these games could not save, build it again with this version. Also: game packages (.pkg) are read with your own copy of Sony's Publishing Tools, and the optional update package holds every file of the backport ([#48](https://github.com/kerrdec97/PS5-Backport-GUI/issues/48); no update package has been tested on a console yet, so keep the ZIP). There was no public 0.3.6-test10.

**From 0.3.6-test9:** **PSSR and every other PS5 Pro feature are on by default in every PS5 Pro console build**, with nothing extra to tick. The ready-made Pro packages of three games are new: GTA VI 01.003.001 and 01.002.001 no longer get dark patches and flicker in the sky with PSSR ([#47](https://github.com/kerrdec97/PS5-Backport-GUI/issues/47)), PSSR in Phantom Blade Zero is told the console is a PS5 Pro, and Call of Duty 01.113.000 stays in Pro mode in two more of its game files on firmware below 11.00. The GTA VI 01.003.001 package works on a PS5 Pro; the other three have not been run on a console yet. Rebuild only if you play one of these games on a PS5 Pro.

**From 0.3.6-test8:** **Capture hang reads every thread of the game** ([#2](https://github.com/kerrdec97/PS5-Backport-GUI/issues/2)). On consoles that refuse to pause threads one by one, the program read only the threads whose names it knew, often without the game's main thread. If a capture of yours said "4 of 37 threads read" or similar, please take it again. The engine is the same as in 0.3.6-test7, so there is nothing to rebuild.

**From 0.3.6-test7:** **four fixes to the PS5 Pro console build**, found by reading 72 PS5 Pro test builds back file by file instead of trusting that a build "ran on a Pro". Assassin's Creed Black Flag is no longer refused by a false alarm in the PSSR check. A game that was still told "base mode" below firmware 11.00 (Gran Turismo 7 decides it is on a Pro from that answer) is now told Pro mode. Dying Light The Beast is no longer refused because its PSSR model file is already in the package. Silent Hill Townfall, and any package with the same PSSR library, now gets its game files' Pro checks done instead of stopping early. Builds for a base PS5 are unchanged.

**From 0.3.6-test6:** **the Call of Duty 01.113.000 package everybody has can be built again** ([#49](https://github.com/kerrdec97/PS5-Backport-GUI/issues/49)). Its 22 cut-off libraries made the dump check stop the build ("files are incomplete"), so the proven package added in 0.3.6-test5 could not be made. Those known files are now a note in the log; any other cut-off file stops the run as before. Everything else, the engine included, is the same as 0.3.6-test5.

**From 0.3.6-test5:** **PS5 Pro mode in every game file.** Until now a PS5 Pro build changed the Pro checks of `eboot.bin` only, and the backport's graphics library always answered "not a PS5 Pro", which is the likely reason Pro options or PSSR were missing in some backports. A build with **PS5 Pro console** ticked now changes every game executable, the graphics library answers from the console's own Pro check, and every Pro build is read back before it is kept. **If a game ran on your PS5 Pro without its Pro options, rebuild it with this version and tell us what you see.** Also: a **12-channel main audio port** (no sound or very quiet voices on a backport) is found and made 8-channel automatically for the FW 4xx build and Target SDK 5 to 9; proven packages for **GTA VI 01.003.001** (base consoles; the Pro package is not confirmed) and **Call of Duty 01.113.000** (base and PS5 Pro, working on consoles); **game packages (.pkg) as a build source** with your own copy of fpkg-cli ([#48](https://github.com/kerrdec97/PS5-Backport-GUI/issues/48)); and Capture hang checks the PC's firewall first ([#2](https://github.com/kerrdec97/PS5-Backport-GUI/issues/2)). The engine is new, so builds can differ from 0.3.6-test4.

> **Not run on a console as a whole.** If something that worked with 0.3.6-test4 does not work with this build, please [open an issue](https://github.com/kerrdec97/PS5-Backport-GUI/issues) and go back to [0.3.6-test4](https://github.com/kerrdec97/PS5-Backport-GUI/releases/tag/testing-0.3.6-test4), which stays available.

**From 0.3.6-test4:** **file names spelled the way the game loads them.** Some dumps spell a file in the wrong letter case, for example `prx/akmotion.prx` where the Wwise sound engine loads `AkMotion.prx` (the plugin that drives controller vibration). On console storage that tells letter case apart the game then does not find it, on every firmware: GTA VI did not start and Wwise games could lose vibration. Builds now put these files in the backport under the right name (Apply renames them in the game folder, Restore puts the old names back). If an old wrongly spelled file such as `akmotion.prx` is still on the console next to the new one, delete it. Also: every **PS5 Pro** build now checks its PSSR library, and the GTA VI Pro package is V26 PRO. Not yet run on a console.

**From 0.3.6-test3:** a fix for the **Console Logs hang capture**. On firmware 4.03 and 4.50 every capture stopped at the thread list with `wire status 0xF0000001` ([#43](https://github.com/kerrdec97/PS5-Backport-GUI/issues/43), [#2](https://github.com/kerrdec97/PS5-Backport-GUI/issues/2)): the debugger payload, ps5debug-NG 1.3.2, gave up on a running game's thread list. The capture now pauses the game just while it reads the list, and the program sends **ps5debug-NG 1.3.3**. **Restart your console before you send the payloads from this build**, or the old payload keeps answering. Not yet run on a console.

**From 0.3.6-test2:** proven packages for **Pure Pool Pro** 01.011.000 (offline fix for the title-screen crash, working on a console) and **Phantom Blade Zero** 01.304.642 (start-up crash fixed: Target SDK 4 for FW 4.xx, Target SDK 5 or higher for FW 5.00 and later, PS5 Pro for Pro FW 9.00 and later: all three working on a console), made from your own unmodified dump. **Which Target SDK?** Your console's SDK is the first number of its firmware (FW 9.60 = SDK 9, FW 10.01 = SDK 10). SDK 4 runs on most consoles, but not for every game: **if a game fails with SDK 4 on firmware 5.00 or later, build it again with a higher Target SDK before you report it.** Click the line under Target SDK in the program for the full explanation.

**From 0.3.6-test1:** four tabs. **Compatibility** shows what is known about each game for one console model and firmware and can analyse a game folder without building anything. **Inspector** is a read-only look at any backport ZIP or folder (files, hashes, what is missing or unexpected) and compares two packages. **Diagnostics** holds Console Logs and a new Reports view that explains a console log or a failed build in six parts, ready to copy into an issue with your account name, addresses and folders taken out. **History** records every build with its settings and checksum, and lets you add a console result for that exact build. Also: a check that could not be made is never shown as a pass; the import check now reads `.elf`, `.self`, `.so` and suffix-less executables; a damaged module stops the build and is named instead of being left out silently ([#41](https://github.com/kerrdec97/PS5-Backport-GUI/issues/41)); a hang snapshot always resumes and releases the game.

**Does it build the same files as 0.3.5-test11?** On the eight games compared: FW 4xx (Target SDK 4), Target SDK 6 and 13 and PS5 Pro fix builds are the same bytes. Some Target SDK 5 and 10 builds differ in `eboot.bin` (the engine now keeps stand-ins for functions the lower firmware lacks). Results with Target SDK 5 or 10 are the ones we most want to hear about.

**From 0.3.5-test10 and -test11:** the import check no longer asks about `sceSaveDataGetConvertProgress` (missing below firmware 8.00) when the game's own code shows the game cannot call it there, and a library that no firmware has and the game folder lacks (a file games ship themselves, usually `sce_module/<library>.prx`) is named as a missing file of the game, not counted as functions missing on every firmware.

**New since 0.3.5-test8 (0.3.5-test9):** an **import check** (before anything is built, the program looks up every function the game asks the console for on each firmware from 4.03 to 13.60, says what is missing and on which firmware, and asks before it builds a game it marks as at risk), **Your console's firmware** in Settings (the program then says which Target SDK builds load on your console), and a **dump check** before a build (it names an empty or cut-off file, missing Unity modules or a backport folder inside the game folder, and says what to do). Fixes to test: a game that closes at once on firmware 4.03 with no error ([#43](https://github.com/kerrdec97/PS5-Backport-GUI/issues/43), Marvel's Spider-Man: Miles Morales), games with hash-named data files ([#41](https://github.com/kerrdec97/PS5-Backport-GUI/issues/41), TMNT: Splintered Fate), and Add DLC keeping the settings of a `dlc_emu.ini` you already had. None of this has a console result yet — please report yours with the [Test result form](https://github.com/kerrdec97/PS5-Backport-GUI/issues/new?template=test_result.yml). Confirmed results so far are on the [compatibility page](docs/COMPATIBILITY.md).

**New during 0.3.5 (testing builds):**
- **Linux and macOS versions** — a Linux AppImage (and .tar.gz) and macOS apps for Apple Silicon and Intel, alongside the Windows EXE.
- **GTA VI (PPSA38500, 01.002.001)** — the program makes the package that works on consoles from your own game files; tick **PS5 Pro console** for the Pro package (Pro mode and PSSR).
- **Add DLC** — finds a game's DLC and adds the dlc_emu libraries and a `dlc_emu.ini` to the backport ZIP.
- **Explain a console crash**, **Report a test result**, a **ShadowMountPlus 1.7 package** of a backport, and **Extra builds** (more SDK targets and a PS5 Pro build in one run).
- **Offline mode** (skip PSN sign-in), one **PS5 Pro console** tick, **Restore** from the game list, clearer run results, and fixes for many reported games (R-Type Delta, Planet Zoo 2, STAR WARS Galactic Racer, Haste, Mordhau and more).

Rebuild your backport from the original game files to pick up the fixes. Full notes for every build are on the [releases page](https://github.com/kerrdec97/PS5-Backport-GUI/releases).

## About

After months of development, testing, debugging and improvements, I'm finally making PS5 Backport available as an
early public beta.

The goal is to make backporting easier, reduce repetitive manual work and build a reliable all-in-one solution.

We've made significant progress. In my own testing, roughly 9 out of 10 of the backports I've tried have worked on
the first attempt, but there are still issues to investigate. *This is an informal observation from internal testing,
not a measured compatibility rate, and it says nothing about any particular game, firmware or console model.*

This is not a finished release. Some games may work immediately, while others may need additional fixes or have
problems on certain firmware versions or console models. I'm releasing this beta to collect real-world testing
results, improve compatibility and keep developing the tool with the community.

---

## Closed source — early testing beta

PS5 Backport is **currently closed source**. Application source code remains private until further notice, with no promised date for a source release. This repository distributes the compiled application and public documentation for community testing.

**Windows x64, Linux x86_64 (AppImage) and macOS (Apple Silicon and Intel) builds are available.** The Linux and macOS versions are newer and have had less real-world use than Windows.

## 🐛 Found a bug? Report it on GitHub

**All technical bug reports must go through [GitHub Issues](https://github.com/kerrdec97/PS5-Backport-GUI/issues).**

### [🐛 Report a Bug](https://github.com/kerrdec97/PS5-Backport-GUI/issues/new?template=bug_report.yml)

Please don't submit only “black screen”, “doesn't work”, “crashes on Pro” or “no audio”. Include the game title, PPSA ID, version, exact firmware, console model, selected options and steps to reproduce. Attach the app's **Export logs** ZIP and, for console failures, a klog, crash capture or meaningful alternative evidence. Review logs for private information before uploading. Never upload game files or proprietary binaries.

Reports missing information may be labelled `needs-information` and closed after 14 days without a response; they can be reopened when the evidence is supplied. A closed report does not mean a fix was verified. Telegram and Discord are for community discussion and announcements; GitHub Issues keeps technical reports trackable.

See [Reporting issues](docs/REPORTING_ISSUES.md).

---

## Features

Status key: **Available**: implemented; offline checks do not establish console compatibility · **Experimental**: implemented, but
little or no console testing yet · **Planned**: not in this release (see the changelog).

| Feature | Status | What it does |
|---|---|---|
| Game library | Available | Scans the folders you add (subfolders included) for extracted game folders (a folder with `eboot.bin` at its root). Reads title, PPSA ID, version, SDK and required firmware from `sce_sys/param.json`, or from the folder name when there is none. Drag and drop (Windows), search and multi-select. |
| Batch backporting | Available | Processes every selected game in turn, with per-game status, a progress bar, run statistics, *Retry failed* and cancellation. |
| Compatibility baseline | Available | Rewrites the SDK version of every title executable, fake-signs it, and adds the fakelib provider set the pipeline uses for FW 4.xx. |
| Automatic fixes | Available | Audits every executable against firmware import tables from FW 4.03 to 13.60 and applies only the fix families that have previously been confirmed working on hardware for the same problem. Anything without a confirmed fix is reported, not guessed. |
| Build verification | Available | Re-audits the finished build (including an audio check across firmware bands), verifies ZIP CRCs, signed-executable structure and the fakelib set, and refuses to output a build that fails. |
| Output | Available | Saves `FW 4xx <PPSA> <Title> (<version>) backport files.zip` to your backport folder and `<PPSA> <Title> (<version>) original files.zip` (the untouched originals of only the replaced files) to your originals folder. Nothing is overwritten; per-run manifests record SHA-256 hashes of every file. |
| Apply to game folders | Available (optional, off by default) | Copies the backport into the game folder only after the originals are backed up and verified, with a write journal, automatic rollback on failure, and *Restore* from the game's right-click menu or Settings. |
| Target SDK 5–13 | **Experimental** | Builds for a newer SDK instead of SDK 4. SDK 5 has fixed black screens and GPU hangs on newer firmware for a few titles; SDK 6–13 have not been tested on hardware. An SDK *N* build only loads on firmware *N*.00 and later. The target can't be higher than the game's own SDK unless you allow it in Settings > Troubleshooting (untested). |
| Rebuild a ZIP with another SDK | **Experimental** | Right-click a game to rebuild its FW 4xx backport ZIP with the selected Target SDK. |
| PS5 Pro console | **Experimental** | Tick it when building for a PS5 Pro. The narrower *PS5 Pro GPU fix* for Pro firmware below 12 is in Settings > Troubleshooting; it was confirmed on one title (Assassin's Creed Black Flag Resynced) and has not been confirmed on any other game. |
| Offline mode (skip PSN sign-in) | **Experimental** | For games that stop at a PSN sign-in or online screen: the game's own network check is told the network is down. Online features stay off. |
| Add DLC | **Experimental** | Finds a game's DLC (the game's own files, the PlayStation Store and ProsperoPatches) and adds the dlc_emu libraries and a `dlc_emu.ini` to the backport ZIP. Some games also check DLC in their own code; the tool can't patch that and says so. |
| Switch AMPR / PlayGo | Available | Swaps the AMPR or PlayGo emulator library in a backport ZIP or folder for one of the bundled versions. |
| Console Logs tab | **Experimental** | Enter the console IP and connect: sends the bundled klog, FTP and debug payloads to your console's ELF loader, streams the live klog, automatically downloads new crash dumps into a ZIP, and takes read-only hang snapshots. Requires a jailbroken console with an ELF loader on port 9021. |
| Export logs / Report a problem | Available | Collects the app's own logs (every run's activity log, engine plan, build log and errors, no game files) into one ZIP and opens the GitHub bug form. |
| Linux and macOS | Available (Linux) · **Experimental** (macOS) | A Linux AppImage / .tar.gz (Ubuntu 22.04, Debian 12, Fedora 36, SteamOS 3 and newer) and macOS apps for Apple Silicon and Intel (macOS 11 and later). |

**Not included:** core-dump analysis, automatic hardware testing, exFAT or package inputs, and per-game fakelib
selection. These may come later; see the changelog.

---

## Download and install

**[Download the latest build](https://github.com/kerrdec97/PS5-Backport-GUI/releases/latest)** · [SHA-256 checksums](https://github.com/kerrdec97/PS5-Backport-GUI/releases/latest/download/SHA256SUMS.txt)

| Computer | File |
|---|---|
| Windows 10 or 11 (64-bit) | `PS5BackportGUI-<version>.exe` |
| Linux (x86_64) | `PS5BackportGUI-<version>-linux-x86_64.AppImage` (or the `.tar.gz`) |
| Mac with Apple Silicon | `PS5BackportGUI-<version>-macos-arm64.zip` |
| Mac with an Intel processor | `PS5BackportGUI-<version>-macos-x86_64.zip` |

Verify the file against `SHA256SUMS.txt`. No Python or other runtime is needed. The first start unpacks the backport
engine (about 160 MB).

Full instructions: [docs/INSTALLATION.md](docs/INSTALLATION.md)

## Quick start

1. **Add folders** → choose the folder that contains your extracted games.
2. Set **Backport ZIPs** and **Originals backup ZIPs** to two separate folders.
3. Tick the games, leave **Target SDK** on SDK 4 for FW 4.xx consoles, and click **Start Backport**.
4. Copy the backport ZIP's files over the game on your console (or use *Apply to game folders* on a copy).
5. Test on the console. If something goes wrong, capture it in **Console Logs** and attach the **Export logs** ZIP to a [bug report](https://github.com/kerrdec97/PS5-Backport-GUI/issues/new?template=bug_report.yml).

---

## Documentation

- [Installation](docs/INSTALLATION.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)
- [Compatibility and test status](docs/COMPATIBILITY.md)
- [Reporting issues](docs/REPORTING_ISSUES.md)
- [Changelog](CHANGELOG.md) · [Privacy](PRIVACY.md)

---

## 💙 Credits

This project would not exist without the work and generosity of others. Mentioning them here is a thank-you, not a
claim that they endorse or maintain this project.

- **💙 [Nazky](https://github.com/Nazky)**: for the original Backport GUI
  ([Auto-Backpork](https://github.com/Nazky/Auto-Backpork)) and the foundation it provided.
- **💙 [BestPig](https://github.com/BestPig)**: for [BackPork](https://github.com/BestPig/BackPork), and for the
  continued support, guidance and help whenever it was needed. It has been genuinely appreciated.
- **💙 [drakmor](https://github.com/drakmor)**: for [Backport Helper](https://github.com/drakmor/backport-helper) and
  their contribution to the backporting community.
- **💙 Community testers**: everyone who has tested different firmware versions and PS5 Pro consoles, submitted
  useful klogs, reported and investigated crashes, tested candidate fixes and given constructive feedback.

Also thanks to [john-tornblom](https://github.com/john-tornblom) and
[ps5-payload-dev](https://github.com/ps5-payload-dev) (`make_fself`, klogsrv, ftpsrv) and
[idlesauce](https://github.com/idlesauce) (the SDK version approach). Third-party licences are listed in
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

**Project maintainer:** PS5 Backport by Deckerr97 · [Support on Ko-fi](https://ko-fi.com/deckerr97)

---

## Licence

PS5 Backport is proprietary software, licensed for personal, non-commercial use. The source remains private until further notice. See [LICENSE.txt](LICENSE.txt) and [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
