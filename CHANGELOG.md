# Changelog

Every build since 0.3.1 has full notes on the [releases page](https://github.com/kerrdec97/PS5-Backport-GUI/releases). This page lists the highlights.

## 23 December 2026 — 0.3.6-test11 (testing build)

0.3.6-test9 with save fixes and better support for game packages. New engine. There was no public 0.3.6-test10.

- **Unity games with Sony's save code inside the main game file can save.** The save fix only looked in a separate file. **Nickelodeon Extreme Tennis Next! (PPSA34342)** saves on a console with this fix. Planet of Lana, 15in1 Solitaire, REYNATIS, Ufouria 2, The Karate Kid: Street Rumble and Motorcycle Mechanic Simulator 2021 get it too; not tried on a console yet.
- **Baldur's Gate 3 01.800.905 (PPSA14002):** a save mode that older firmware does not accept is now found and changed. Not tried on a console yet.
- **The build's notes say when a game makes saves and the program does not recognise how.** Before, nothing was said.
- **Game packages (.pkg)** are read with your own copy of Sony's Publishing Tools, found by itself in a folder named `tools` beside the program ([#48](https://github.com/kerrdec97/PS5-Backport-GUI/issues/48)). They are not included. fpkg-cli still works for reading.
- **The optional update package** holds every file of the backport, and is only made when the game package was made with Sony's Publishing Tools. Not tested on a console yet: keep the ZIP.

## 22 December 2026 — 0.3.6-test9 (testing build)

0.3.6-test8 with new PS5 Pro packages for three games. PSSR and every other PS5 Pro feature are now on by default in every PS5 Pro console build. Same engine, so base PS5 builds and every other game come out the same.

- **GTA VI 01.003.001 (PPSA01547) and 01.002.001 (PPSA38500):** no more dark patches and flicker in the sky with PSSR ([#47](https://github.com/kerrdec97/PS5-Backport-GUI/issues/47)). The 01.003.001 package works on a PS5 Pro; 01.002.001 has not been run yet.
- **Phantom Blade Zero 01.304.642:** PSSR is now told the console is a PS5 Pro; before, it was told it was not. Not run on a console yet.
- **Call of Duty 01.113.000:** two more of its game files stay in Pro mode on firmware below 11.00. Not run on a console yet.
- **The ready-made packages now follow the same rule as every other Pro build:** the program does not keep one whose PSSR and Pro checks are not on.

## 22 December 2026 — 0.3.6-test8 (testing build)

0.3.6-test7 with one fix to the hang capture (Log Sender 1.3.2). Same engine, so builds come out the same. Not run on a console.

- **Capture hang reads every thread of the game.** Some consoles (seen on FW 4.50) refuse to pause a game's threads one by one. The program then read only the threads whose names it knew: 4 of 37 in Metal Gear Solid 4, without the game's main thread ([#2](https://github.com/kerrdec97/PS5-Backport-GUI/issues/2)). It now reads all of them, the main thread first.

## 21 December 2026 — 0.3.6-test7 (testing build)

0.3.6-test6 with four fixes to the PS5 Pro console build. New engine. Not run on a console.

- **Assassin's Creed Black Flag** is no longer refused: the check on every Pro build mistook a question the PSSR library answers itself for a fault.
- **"Base mode" answers that the Pro step could not reach** are now Pro mode in a PS5 Pro build. Gran Turismo 7 decides it is on a Pro from exactly this answer.
- **Dying Light The Beast** is no longer refused because its PSSR model file is already in the package.
- **Silent Hill Townfall**, and any package with the same PSSR library and no PSSR version of its own, no longer stops early: the game files' Pro checks are done.
- The Onimusha Dawn of Dreams backport is left as it is: its answer comes from a hand-made patch the step does not recognise, and the log says so.

## 21 December 2026 — 0.3.6-test6 (testing build)

0.3.6-test5 with one fix. Same engine. Not run on a console.

- **Call of Duty 01.113.000 "files are incomplete"** ([#49](https://github.com/kerrdec97/PS5-Backport-GUI/issues/49)): the package everybody has holds 22 libraries that are shorter than their own headers say, and the dump check stopped the build before the proven package added in 0.3.6-test5 could be made. A cut-off file that is byte for byte the file a proven package is made from is now a note in the log, and the build goes ahead. Any other cut-off file stops the run as before.

## 21 December 2026 — 0.3.6-test5 (testing build)

0.3.6-test4 with PS5 Pro mode in every game file, an automatic 12-channel audio fix, two more proven game packages and game packages (.pkg) as a build source. The engine is new. Not run on a console.

- **PS5 Pro console covers the whole game:** a PS5 Pro build used to change the Pro checks of `eboot.bin` only, and the backport's graphics library always answered "not a PS5 Pro". The PSSR library and many games read their Pro flag from that library, and many games keep Pro checks in other files. A Pro build now changes every game executable, the graphics library answers from the console's own Pro check, and the finished build is read back: a file that still answers "not a PS5 Pro" stops the build and is named. A game whose only Pro check goes through the graphics library is no longer refused.
- **12-channel main audio port:** a game built with a newer SDK can open its main sound port with 12 channels (7.1.4), which a backport with a lower SDK label does not get: no sound, or very quiet voices. The engine finds this in every game executable and applies the game's own 8-channel set-up for the FW 4xx build and Target SDK 5 to 9. A layout it does not recognise is not changed and is named as a warning. 7.1.4 output becomes 7.1 where it is applied.
- **Proven packages:** GTA VI 01.003.001 (PPSA01547; works on base consoles, the Pro package is not confirmed on a PS5 Pro) and Call of Duty 01.113.000 (PPSA01649, PPSA07950; works on base consoles and on a PS5 Pro), made from your own unmodified files.
- **Game packages (.pkg) as a build source** ([#48](https://github.com/kerrdec97/PS5-Backport-GUI/issues/48)): a fake package made from a dump can be dropped on the window. It needs your own copy of fpkg-cli (Settings > Game packages); retail packages cannot be read on a PC. Optionally the backport is also made as an installable update package, which needs Sony's Publishing Tools (not included).
- **Capture hang** ([#2](https://github.com/kerrdec97/PS5-Backport-GUI/issues/2)): the capture checks Windows Firewall before it attaches. When the console's connection back to the PC (TCP port 755) would be blocked, it stops with that reason and the Log Sender offers to add the rule.

## 18 December 2026 — 0.3.6-test4 (testing build)

0.3.6-test3 with two fixes. The engine is the same. Not run on a console.

- **File names spelled the way the game loads them:** some dumps spell a file in the wrong letter case (`prx/akmotion.prx` where the Wwise sound engine loads `AkMotion.prx`, the plugin that drives controller vibration). On storage that tells letter case apart the game did not find it, on every firmware: GTA VI did not start and Wwise games could lose vibration. Builds now put the Wwise plugins in the backport under the name the game loads, including plugins the build did not change; Apply renames them in the game folder and Restore puts the dump's names back. The result lists every renamed file.
- **PS5 Pro PSSR check:** every Pro build checks its PSSR library and stops if it would not read the game's PSSR version. The GTA VI title recipe's Pro package is now V26 PRO.

## 18 December 2026 — 0.3.6-test3 (testing build)

0.3.6-test2 with a fix for the Console Logs hang capture. The engine is the same, so every game builds exactly the same files as with 0.3.6-test2. Not run on a console.

- **Hang capture, thread list** ([#43](https://github.com/kerrdec97/PS5-Backport-GUI/issues/43), [#2](https://github.com/kerrdec97/PS5-Backport-GUI/issues/2)): on firmware 4.03 and 4.50 every capture stopped at the thread list with `wire status 0xF0000001` and a closed connection. ps5debug-NG 1.3.2 gave up on a running game's thread list (fixed by its author in 1.3.3). The capture now pauses the game just while it reads the list, and the program sends **ps5debug-NG 1.3.3**. Restart the console before you send the payloads from this build: a payload stays loaded until a restart.
- A capture whose connection ps5debug-NG closed now says that ps5debug-NG lets the game go by itself; on Windows such a connection no longer shows as a raw "connection aborted" error. `capture.json` records whether the game was paused for the thread list and whether the console's connection back to the PC (TCP port 755) arrived.
- Phantom Blade Zero: all three packages (V1 FW 4.xx, V2 FW 5.00+, V2 PRO) confirmed working.

## 17 December 2026 — 0.3.6-test2 (testing build)

0.3.6-test1 with two more proven game packages and help with the Target SDK. The engine is the same, so every other game builds exactly the same files as with 0.3.6-test1.

- **Pure Pool Pro 01.011.000 (PPSA28502), V1**: the title-screen crash (a PSN request that failed under the console's sign-in spoof) is fixed by keeping the game on its offline path. Working on a console (user report). No PS5 Pro version.
- **Phantom Blade Zero 01.304.642 (PPSA34579)**: the start-up crash (a C library function only firmware 11.00+ has) is fixed. Target SDK 4 makes V1 for FW 4.xx; Target SDK 5 or higher makes V2 for FW 5.00 and later; PS5 Pro makes V2 PRO for Pro FW 9.00 and later, with Pro mode and PSSR. All three are working on a console (owner report, 17 December 2026). On FW 5.00+ the SDK 4 package stops with a GPU fault, so the program says to choose Target SDK 5.
- **Target SDK help**: your console's SDK is the first number of its firmware (FW 9.60 = SDK 9, FW 10.01 = SDK 10). SDK 4 runs on most consoles but not for every game; if a game fails with SDK 4 on firmware 5.00 or later, build it again with a higher Target SDK before reporting it. Click the line under Target SDK for the full explanation.
- **Crash explainer**: `GPU_FAULT_BAD_COMMAND_ASYNC` (0xa0d0c006) after an SDK 4 build on firmware 5.00 or later is named as the likely cause, with the advice to rebuild with a higher Target SDK.

## 15 December 2026 — 0.3.6-test1 (testing build)

**Not run on a console.** Tested on a PC only (the program's tests, builds compared file by file with 0.3.5-test11, a full build through the packaged program). Everything that changes what is built or captured is a test, not a confirmed fix. 0.3.5-test11 stays available.

- **Compatibility tab**: one row per game with what is known for one console model and firmware; **Analyse (no build)** runs the dump check and the import check on a game folder. "Confirmed working" only ever comes from a console result for that exact build.
- **Inspector tab**: a read-only look at a backport ZIP or folder, also one made by another tool (files with size and SHA-256, ZIP integrity, missing, unexpected, duplicate and unsafe entries), and a comparison with a second package or the original files.
- **Diagnostics tab**: Console Logs plus **Reports**, which keeps each explanation of a console log and each build that did not finish in six parts (what happened, evidence, most likely cause, how sure, what is missing, what to do next), with a redacted copy for an issue.
- **History tab**: every build with its settings, Target SDK, duration, output and SHA-256; compare two builds, check a package, rebuild with the same settings, add a console result. Saved consoles in Settings.
- A check that was not made, or could not read every executable, is "incomplete" or "not checked" everywhere, never a pass; a build whose import check is not a pass is amber.
- The import check reads `.elf`, `.self`, `.so` and suffix-less executables (they were converted but never checked). MGS4 Master Collection's Database app turns out to import 5 functions that firmware 4.03 to 9.60 lack; the built files are unchanged.
- A file that is a module by its name or place is converted or the build stops and names it; it is no longer left out silently as game data ([#41](https://github.com/kerrdec97/PS5-Backport-GUI/issues/41)). A dump with a damaged module that built before may now stop.
- Engine `3e08eda5-721d3dc7c4`: on eight games, FW 4xx, Target SDK 6 and 13 and PS5 Pro fix builds are the same bytes as 0.3.5-test11; six of sixteen Target SDK 5 and 10 builds differ in `eboot.bin` (stand-ins for VRR video output, an HTTP2 call and the remote-controller pad call are kept).
- Console Logs: a hang snapshot always resumes and releases the game and is "complete" only when every thread was read; Capture hang finds games that hand over to a second program (MGS4) and takes a Game PID by hand. Checked with stand-ins only.
- Wider redaction in exported text; a ZIP with a core dump, screenshot or raw memory says what cannot be redacted first. Finished files are written through to the disk before they replace the old one. A settings or history file nested absurdly deep is treated as damaged on every system (on Linux and macOS it was read and the program failed later).

## 6 December 2026 — 0.3.5-test11 (testing build)

0.3.5-test10 with one more change to the import check. The engine is the same and nothing about what is built changes, so a result from 0.3.5-test9 or -test10 holds for this build.

- **Import check: no question about `sceSaveDataGetConvertProgress` when the game cannot call it.** Firmware below 8.00 does not have this function, so the check counted it as missing and asked before the build. Games only call it while a save conversion they started is running, and on that firmware the build already answers the conversion with "no save to convert". The program now reads the game's code: when every call sits behind that answer, the function is listed under "HANDLED another way" and no question is asked. When the program cannot follow the code, the check stays as it was. Checked on a PC only (Edge Of Memories), not on a console.

## 6 December 2026 — 0.3.5-test10 (testing build)

0.3.5-test9 with one change to what the import check says. The engine is the same and nothing about what is built changes, so a result from 0.3.5-test9 holds for this build.

- **Import check: a library the game folder lacks is named as that, not as a firmware limit.** When a game uses a library that no firmware has at all, the check used to count every one of its functions as "missing on FW 4.03–13.60", which read as if no firmware could run the game. Such a library is a file the game ships itself (usually `sce_module/<library>.prx`). The check now says the game needs that library, that the game folder does not have it, and to copy the file from a complete dump of the game; the firmware range is given for the other missing functions only. Checked on a PC only, not on a console.

## 5 December 2026 — 0.3.5-test9 (testing build)

Nothing new here has a console result yet: everything below is a test, not a confirmed fix.

- **Import check, per firmware** (right-click a game, or More tools): before anything is built, the program looks up every function the game asks the console for on each firmware from 4.03 to 13.60 and says what is missing, on which firmware, and which file asks for it. It also runs during every build and asks before building a game it marks as at risk ("Build anyway" or "Skip this game"). The same check says whether the game declares PS5 Pro support and has PSSR.
- **Your console's firmware** (Settings > Your console, optional): the program says under Target SDK which builds load on your console, asks before it makes one that does not, and reads the import check for your firmware. It changes nothing in a build.
- **Dump check before a build**: Start Backport first looks at the game folder and says straight away when no build can be made from it (an empty or cut-off `eboot.bin` or library, a dump that is still encrypted, missing Unity module files, a backport folder inside the game folder). It can be run on its own from a game's right-click menu. It only reads file headers.
- A game that closes at once on firmware 4.03 with no error ([#43](https://github.com/kerrdec97/PS5-Backport-GUI/issues/43), Marvel's Spider-Man: Miles Morales): its `param.json` asks for a GPU page table smaller than firmware 4.03 accepts. A Target SDK 4 build now includes a `param.json` without that setting. Copy it to the console with the other files, and remove and re-add the game if it was already added.
- Games with hash-named data files ([#41](https://github.com/kerrdec97/PS5-Backport-GUI/issues/41), TMNT: Splintered Fate): a file with no file suffix that cannot be converted is left out of the build and named, instead of stopping the build.
- **Add DLC** keeps the entitlement keys, `[PSAL]` entries and download statuses of a `dlc_emu.ini` you already had, reads a list saved as "UTF-8 with BOM" completely, and has a "Read a dlc_emu.ini…" button.
- **Explain a console crash** also explains a start the console refused and a console (kernel) crash on closing a game, and is fast on a normal log. Time left in a batch; "Copy this session's results (text)".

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
