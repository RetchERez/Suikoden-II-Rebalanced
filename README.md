# Suikoden II: Rebalanced v1.4

By RetchERezzed

[Download v1.4](https://github.com/RetchERez/Suikoden-II-Rebalanced/releases/download/v1.4/Suikoden-II-Rebalanced-v1.4.zip)

A combat rebalance for the original USA PlayStation release, intended to make more party choices useful while keeping resource management relevant.

<p align="center">
<img src="media/v1.4/06-Shiro-Party.png" alt="Suikoden II: Rebalanced, picture 1" width="32%">
<img src="media/v1.4/14-Greenhill-Battle.png" alt="Suikoden II: Rebalanced, picture 2" width="32%">
<img src="media/v1.4/08-Viki-Teleportation.png" alt="Suikoden II: Rebalanced, picture 3" width="32%">
</p>

## New in v1.4

Badeaux's original award now attempts to grant three Listening Crystals instead
of two, using the existing key-item allocator and insertion function. The gift
message now reads "Received three Listening Crystals."

The native availability check defers clearing the selected availability bit
on first use while at least three crystals remain. Consumption takes three to two,
two to one and one to zero. Existing zero-, one- and two-crystal saves keep the
original behavior. No new save flag, counter, inventory slot or duplicate-award
mechanism is added. Existing full-inventory/partial-grant behavior is retained;
leave at least three key-item slots free before receiving the gift.

This applies when the original gift has not yet been collected. It does not add
a crystal retroactively to saves that already received Badeaux's reward. It
does not bypass other beast-specific story, party, choice or recruitment guards.

CURRENT v1.4 NATIVE CHECKS

Badeaux's actual three-crystal award passed in native Linux Beetle with the
supplied SCPH-5501 firmware. Normal party assembly put Shiro beside Riou; the
original recruitment event granted three crystals and set its one-time flags.
An ordinary Forest Village inn save, fresh emulator/BIOS/disc startup and normal
file load retained all three, the recruitment flags and working field movement.
The original downloaded card was preserved. Full three-beast recruitment routes
were not played; their 3 -> 2 -> 1 -> 0 consumption protocol is separately
verified with actual native instructions, as described below.

The reported Shiki hang was not reproduced on the selected ordinary checkpoint.
Paired Linux Beetle runs on v1.3 and final v1.4 completed the third cookoff,
quality100, judging46-36, victory, Shiki's special post-contest story and normal
field movement. The original forty-minute challenge cooldown is unchanged.
No freeze-specific cooking repair was added. These selected runs do not diagnose
the reporter's unknown save/emulator/build or certify every cooking scenario.

## Retained from v1.3

- Repairs missing Annallee Song, War Theme 1, War Theme 3 and Chant Song playback using canonical CD-XA metadata corrections. The existing audio samples and executable song filters are unchanged
- Returns Meg’s Trick to **300% once per battle** and Millie’s Groundhog to **200% once per battle**. These stronger opening attacks trade away v1.2’s unlimited weaker casts; they are not a universal sustained-damage increase
- Keeps Shin’s Spider Slay **repeatable at 200%**, Meg/Millie’s growth improvements and Millie’s head rune slot at level 30
- Corrects the original **Winup** typo in all 60 Trick description copies, now reading **3x DMG 1 time only**

Enemy and boss numbers are unchanged. The encounter review remains a bounded evidence pass, not a completed whole-game difficulty rebalance.

## Included changes

- Selected growth improvements for 22 characters; earlier head rune slots for Tuta at 25, Millie at 30, Hai Yo at 45 and Hoi at 35
- Mayfly at 125%, Swallow at 150%, stronger coefficients for 14 Unite families and the Cup of the Oath Bandit branches, with matching descriptions
- Clive’s five elapsed-playtime deadlines removed at Lakewest, Forest Village, Rockaxe, Radat and Sajah. The clock, initial Muse encounter, story prerequisites and one-time flags remain; already failed quest flags are not reset
- The signed negative-Kindness repair, retaining its normal attack penalty; two Headquarters exit-preload repairs; 64 Mercenary Soldier label corrections
- Reviewed spelling, rune help, Potch capitalization/spacing and money-window clipping repairs. This is not a full retranslation

[CHANGELOG.md](CHANGELOG.md) preserves earlier release history. The packaged `README_EVERY_CHANGE.txt` lists every exact vanilla-to-v1.4 edit.

## Install and saves

Use your own legally sourced, untouched USA **SLUS-00958**, single-track **MODE2/2352 BIN/CUE**. The source BIN must be **513,907,296 bytes**, with SHA-256:

`acf1c55394797c4ef33bdb297cb4fcdefeb4885be84928ed5a82a0d7d3fcd472`

Apply the complete v1.4 xdelta to that clean original, including when upgrading from an earlier Rebalanced release. Use a new output BIN; copy the original CUE, change only its `FILE` filename to the new BIN, retain its `TRACK`/`INDEX` lines and launch the copied CUE. Keep the original and save backups. Other regions/revisions, prepatched images and CHDs are unsupported patch inputs. The packaged `README.txt` contains the xdelta commands.

The release ZIP contains exactly `Suikoden-II-Rebalanced-v1.4.xdelta`, `README.txt` and `README_EVERY_CHANGE.txt`. No ROM, BIOS, emulator, save or game audio is distributed.

A new game is recommended for the complete rebalance. Vanilla saves keep their embedded growth/rune-slot table and already earned stats; patching the disc does not migrate either. Correctly migrated Rebalanced saves need no new table migration in v1.4. Migration tools are not included. Restart the emulator and use normal saves rather than carrying save states across versions.

## Verification and limits

The v1.4 release passes independent native-instruction checks: 13,576 flag
handler cases, 360 actual-dispatcher cases and 31 consumer sequences across all
three affected area modules. These check the actual native grant/allocator/item
insertion/removal and 3 -> 2 -> 1 -> 0 progression, plus legacy inventory paths.
Synthetic scene objects in instruction tests do not substitute for campaign play.
The compacted flag handlers reuse only their original executable code region;
native entrypoints, dispatch pointers and save format remain unchanged.

The optional full default GS2 composition was rechecked on v1.4 across 1,090
payloads, 17 tables and 35 PPFs, retaining all 1,226 Rebalanced edits. The exact
combined image cold-loaded an ordinary post-Radat card in headless Linux
PCSX-Redux/OpenBIOS, retained quest flags/party and allowed field movement.
All campaign card blocks stayed identical. The owned emulator was deliberately
stopped and reaped after the completed observations. This is a bounded cold-load
regression, not a new full quest/boss run or Windows-installer certification.

The patch encodes deterministically and decodes to the exact patched BIN. All **1,226 logical edits** and **4,243 XA sector repairs** are guarded; whole-disc checks verify checksums, unchanged standalone layout and every unlisted raw byte.

The following observations were collected on v1.3; v1.4 retains those mechanics and assets.

Native Linux tests observed Meg/Millie’s first-use damage, same-battle blocking and new-battle reset, plus Shin’s repeat availability through victory and field return. Annallee’s first song passed the same-save 287-command native comparison with both SCPH-1001 and the supplied actual SCPH-5501 firmware: a matched 30-second wait contains song-correlated PCM on v1.3 and exact silence on vanilla. The other three tracks have routing and decoded-asset verification, rather than native scene replays.

Mist Shade was beaten from a supplied level 4–5 save after nine planned rounds using finite owned resources, including 19 Medicine **charges**, following a no-Medicine loss. Sword was beaten in eight rounds with all six alive, using seven Medicine **charges** and finite MP. Its conservative policy is not a minimum-resource benchmark.

Abomination was beaten in eight planned rounds with all six alive, using 16 Medicine charges and finite MP. Two survivors ended at 9 and 15 HP. Reward, post-boss dialogue and ordinary field movement were verified. An earlier policy lost; the retry differed in starting HP, resources and RNG, so this is not a controlled policy-only comparison. No extra training or equipment purchases were used. Four weapons were level 5; source gear, empty rune slots, legacy retail growth tables and conservative healing limit the difficulty assessment. These are observed costs, not minimum required resources or a whole-game balance certificate.

Earlier selected boss, Suikoden I import and Gremio/Tir Banner-introduction checks remain qualified evidence. Supplied saves have unknown prior training/editing history.

Diagnostics and resource-planning comparisons have documented AI, targeting, status, acquisition and phase limits. They do not establish battle win rates or a full PS1 simulation. A full campaign, every party/loadout/Unite variant, all quests, endings and real hardware remain unverified.

## Full GS2 Bug Fix Patch v2.02.078 compatibility

The optional default profile passed Linux data composition across **1,090 file payloads, 17 disc-address tables and 35 PPFs**, retaining all 1,226 Rebalanced edits. Historically, a v1.3 combined mechanics build completed overdue Radat and an ordinary save. The current v1.4 combined image cold-loaded that same save with flags/party intact and field movement working.

Apply **clean original → Rebalanced → optional upstream tool**, keeping **Kindness Penalty**. The full pack remains external; standalone Rebalanced includes only its documented Kindness repair and four canonical music repairs. Windows installer execution, alternate options and every upstream fix are not certified. See [COMPATIBILITY.md](COMPATIBILITY.md) for exact evidence and limits.

## Screenshots

Browse the [15 fresh v1.4 screenshots](media/v1.4/README.md) or [download the screenshot ZIP](https://github.com/RetchERez/Suikoden-II-Rebalanced/releases/download/v1.4/Suikoden-II-Rebalanced-v1.4-Screenshots.zip). The new native Linux captures cover locations, dialogue, menus and battle at their original 320×240 resolution. They contain location spoilers.

The [older v1.1 gallery](media/ARCHIVE-v1.1.md) remains available separately.

## Credits and feedback

[Pyriel’s gs2-bugfixes project](https://github.com/pyriell/gs2-bugfixes) supplies the original signed-penalty Kindness fix and canonical Music Fixes reference. Additional thanks: Cloudstrife7894, Dyne and community save authors whose checkpoints enabled the documented bounded tests.

For a bug report, include emulator/version, location, party/levels, equipment/runes, save origin, patched BIN hash and reproduction steps.

The representative save-based review covers Mist Shade, Sword and Abomination, alongside qualified earlier encounter evidence. The target remains moderate challenge, varied parties and no extra grinding. No enemy or boss numerical/AI changes were made. Abomination was a difficult, healing-intensive win; source equipment, empty rune slots, legacy growth tables and a conservative player policy limit the inference. These results support retaining the current numbers for public testing; they do not certify moderate difficulty across the whole game or every party.

---

Unofficial fan project. Ownership, reuse and warranty: [legal notice](LEGAL.md)
