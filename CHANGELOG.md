# Changelog

Every build since 0.3.1 has full notes on the [releases page](https://github.com/kerrdec97/PS5-Backport-GUI/releases). This page lists the highlights.

## 2 December 2026 — 0.3.5-test8 (testing build)

Same engine as 0.3.5-test7, plus four new tools. None has a console result yet.

- **Explain a console crash** (More tools, or right-click a game): reads a console log (live, a saved klog or a Log Sender ZIP) and says what stopped the game, the console's firmware and model, and for PRX_NOT_RESOLVED_FUNCTION the system function the game called.
- **Report a test result** (right-click a game): opens the [Test result form](https://github.com/kerrdec97/PS5-Backport-GUI/issues/new?template=test_result.yml) filled in with the game, the build and its options.
- **ShadowMountPlus 1.7 package** (More tools, or right-click a game): the backport files in one `<TITLEID> <title>` folder for `/data/homebrew/backports/`, with a note to turn standalone BackPork off.
- **Extra builds** (the + beside Target SDK): more SDK builds and a PS5 Pro build after each game's backport.

## 2 December 2026 — 0.3.5-test7 (testing build)

- Games that keep data files in an executable format (TMNT: Splintered Fate) build again: such files have no PS5 module information, are left out of the build and are named in the log ([#41](https://github.com/kerrdec97/PS5-Backport-GUI/issues/41)).
- Games that ask for the low-energy CPU mask (It Takes Two) get a stand-in on firmware below 12.70 instead of stopping with PRX_NOT_RESOLVED_FUNCTION; firmware that has the function uses its own ([#39](https://github.com/kerrdec97/PS5-Backport-GUI/issues/39)). Not yet tested on a console.

## 29 November 2026 — 0.3.5-test6 (testing build)

- Dumps made with dump_runner build again: the dump tool's launchers (`dump_runner.elf`, `dump_runner_toggle_enabled.elf`) are left out of the build instead of stopping it as "probably still encrypted" ([#40](https://github.com/kerrdec97/PS5-Backport-GUI/issues/40)).
- Settings > Troubleshooting: **Allow a Target SDK above a game's own SDK (untested)** ([#34](https://github.com/kerrdec97/PS5-Backport-GUI/issues/34), [#39](https://github.com/kerrdec97/PS5-Backport-GUI/issues/39)).
- Add DLC says plainly when ProsperoPatches or the PlayStation Store doesn't list the game.

## 27 November 2026 — 0.3.5-test5 (testing build)

- **Linux and macOS versions** (Linux AppImage / .tar.gz; macOS Apple Silicon and Intel).
- **GTA VI (PPSA38500, 01.002.001):** the program makes the package that works on consoles from your own game files; **PS5 Pro console** gives the Pro package.
- **Add DLC:** finds a game's DLC and adds the dlc_emu libraries and a `dlc_emu.ini` to the backport ZIP.

## 16–17 November 2026 — 0.3.5-test1 to test4 (testing builds)

- **Offline mode (skip PSN sign-in)**, one **PS5 Pro console** tick (the GPU fix moved to Settings > Troubleshooting), Restore from the game list, clearer run results.
- Fixes for R-Type Delta audio ([#32](https://github.com/kerrdec97/PS5-Backport-GUI/issues/32)), Planet Zoo 2, STAR WARS Galactic Racer ([#31](https://github.com/kerrdec97/PS5-Backport-GUI/issues/31)), Haste, Risk of Rain 2, Card Shop Simulator and Mordhau, and many reliability fixes.

## 1 November 2026 — 0.3.4

- **Switch AMPR / PlayGo** tool; FINAL FANTASY RESONANCE audio fix ([#28](https://github.com/kerrdec97/PS5-Backport-GUI/issues/28)).

## 18–22 October 2026 — 0.3.1 to 0.3.3

- See the [releases page](https://github.com/kerrdec97/PS5-Backport-GUI/releases).

## 18 October 2026

## New: PS5 Pro PSSR 2 test

Experimental test intended to address [issue #6](https://github.com/kerrdec97/PS5-Backport-GUI/issues/6). **This has not yet been tested on a PS5 Pro. Tester reports are the first hardware check; this is not a confirmed fix.**

- New **PS5 Pro PSSR 2 test** option builds a Pro-only ZIP named `… Pro PSSR2 test backport files.zip` for games using PSSR.
- The PSSR library uses the console's real Pro, app-info and title queries instead of always-negative stubs. This is intended to let the game select its requested PSSR model (for example `13.00A`) and permit the system PSSR upgrade.
- Tests a change to the bundled AGC library's always-negative Pro detection, intended to let games select their Pro/PSSR path.
- On Pro firmware 9.x–12.x, restores the game's requested PSSR version when the console drops it.
- Refuses a requested model absent from the packaged files. Games without PSSR receive the normal ZIP with a note.
- New row-menu action **Make a PS5 Pro PSSR 2 test from a backport** accepts an existing backport ZIP or backported game folder without originals. Folder input produces a small ZIP containing only changed files.
- **Pro firmware 9.00+ only.** Base PS5 consoles do not run PSSR and should keep the normal FW 4xx ZIP.

## Test changes for reported problems

- Changes targeting [#2](https://github.com/kerrdec97/PS5-Backport-GUI/issues/2), [#7](https://github.com/kerrdec97/PS5-Backport-GUI/issues/7) and [#8](https://github.com/kerrdec97/PS5-Backport-GUI/issues/8) (MGS4, 007 First Light, Planet of Lana): tests handling for dumps whose `sce_sys/about/right.sprx` fails conversion with `Invalid param magic 0x79A6EB9E` by replacing that file with the standard copy. The test build reports that other conversion failures may mean that the dump is still encrypted. These build changes do not establish gameplay compatibility.
- Tests ignoring invalid SDK/firmware values such as 0.00, 70.00 or 92.00 from repacked `param.json` files and reads the SDK from `eboot.bin`, to try to avoid false target-SDK refusals.

**These are test changes, not confirmed fixes. Please retry the reported case and share results. Issues remain open pending evidence.**

## Usability

- **Report a problem** pre-fills SDK/fakelib options and the game's title, PPSA and version.
- **Apply to game folders** warns when the PSSR 2 test would write Pro-only files into the folder.
- Tooltips stay on-screen; PSSR help text is shorter.
- Antialiased checkbox ticks and rounded boxes.
- Output fields show the end of long paths and use Windows backslashes.

## Validation and limitations

The maintainer reports passing beta (58) and root (941) test suites, with PSSR 2 builds completing end to end through the EXE. These tests were not rerun during this upload. Offline checks are not console validation. Black screens, crashes, missing audio, save problems and firmware/model differences remain possible. Keep original files and backups.

Issues #3, #4, #5 and #9 still require logs or separate per-game investigation; #9 needs a klog showing the unresolved NID. No issues are being closed by this release.


## Early Testing Beta

First public Windows x64 testing release: batch extracted-game processing, SDK selection, verified output and original-file backup ZIPs, optional journaled apply/restore, console log collection and support-log export.

SDK 5–13, PS5 Pro fixes and console diagnostics remain experimental. A successful offline build is not a console test. Linux and macOS releases follow when the maintainer is happy with Windows testing.
