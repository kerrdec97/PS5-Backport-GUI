# Compatibility and test status

PS5 Backport does **not** publish a compatibility percentage. Results depend on the game, its version, the console
firmware, the console model and the options used, so one number would be misleading.

## Result levels

| Level | Meaning |
|---|---|
| **Build completed** | The program produced a backport ZIP. Nothing about the console is known yet. |
| **Static validation passed** | The build passed the program's offline checks (import audit across FW 4.03–13.60, audio check, signature and package checks). Every completed build is at this level. **This is not a test result.** |
| **Hardware launch tested** | Someone launched it on a stated console model and firmware and reached the menu. |
| **Extended gameplay tested** | Played for a meaningful time (state how long), including saving and loading. |
| **Reported working by a user** | A user says it works, with the model and firmware. Not independently checked. |
| **Known issue** | A reproducible problem on a stated model and firmware, with an issue link. |
| **Untested** | No result for that model and firmware. |

A result on a base PS5 says nothing about a PS5 Pro, and a result on one firmware says nothing about another.

## Reporting a test result

Use the [Test result form](https://github.com/kerrdec97/PS5-Backport-GUI/issues/new?template=test_result.yml) (or comment on the game's existing issue) with:

- game title, PPSA ID and game version;
- exact firmware and console model (original, Slim or Pro);
- program version, computer (Windows, Linux or Mac) and options (Target SDK, PS5 Pro console, Offline mode);
- the level reached from the table above, and how long you played.

## Results

Results submitted through GitHub Issues will be collected here, per game, with the console model and firmware for
each result.

| Game | PPSA | Game version | Console model | Firmware | Options | Level | Issue |
|---|---|---|---|---|---|---|---|
| A.I.L.A. | PPSA28503 | 1.003.000 | Original | 4.03 | 0.3.5-test8, Target SDK 4, applied to the game folder, ShadowMountPlus 1.7beta12 | Extended gameplay reported by a user (2 hours, saving and loading work) | [#44](https://github.com/kerrdec97/PS5-Backport-GUI/issues/44) |
| FINAL FANTASY RESONANCE Deluxe Edition | PPSA31544 | 01.000.001 | Original | 4.50, 5.50 | 0.3.3+, Target SDK 5 (5.50) | Reported working by users (audio fixed) | [#28](https://github.com/kerrdec97/PS5-Backport-GUI/issues/28) |
| It Takes Two | PPSA02342 | 01.700.000 | Original | 6.02 | 0.3.5-test7, Target SDK 4, ShadowMountPlus 1.7beta12 | Reported working by a user | [#39](https://github.com/kerrdec97/PS5-Backport-GUI/issues/39) |
| Kitten Island | PPSA19297 | 01.000.000 | Original | 7.61 | 0.3.5-test6, Target SDK 7 | Reported working by a user (played through level 5) | [#33](https://github.com/kerrdec97/PS5-Backport-GUI/issues/33) |
| R-Type Delta: HD Boosted | PPSA26414 | 01.000.002 | Original | 4.xx, 7.61 | 0.3.4+, Target SDK 7 (7.61) | Reported working by users (audio fixed) | [#32](https://github.com/kerrdec97/PS5-Backport-GUI/issues/32) |
| STAR WARS: Galactic Racer | PPSA28416 | 01.003.001 | Original | 12.40 | 0.3.5 testing build, Target SDK 5, installed as fpkg | Reported working by a user (boots) | [#31](https://github.com/kerrdec97/PS5-Backport-GUI/issues/31) |
| The Last of Us Part II Remastered | PPSA10662 | 01.002.000 | Slim | 6.02 | 0.3.5-test6, Target SDK 6, dump_runner dump | Reported working by a user | [#40](https://github.com/kerrdec97/PS5-Backport-GUI/issues/40) |

Last updated 5 December 2026. A result is the reporter's own account; it was not checked independently.
