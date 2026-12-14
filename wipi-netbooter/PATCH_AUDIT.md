# Naomi patch and header-settings audit

**Updated:** 2026-12-14 (fourth-pass community settings-definition review)  
**Repository:** cdmn1/wipi-ha, branch wipi-x86-port  
**Scope:** wipi-netbooter/  
**App version inspected:** 0.4.14  
**Branch head inspected:** 079f81bc48dcb0923e06e8f728d5ced58aeda23a

This audit distinguishes upstream patch definitions from verified hardware behavior. The added patches are optional and remain disabled until a user selects them. No physical cabinet test is claimed.

## Summary of this update

- Added direct Crazy Taxi and Jambo Safari Force Free Play and Silent Attract patches from the upstream netboot patch tree.
- Added Crazy Taxi and Jambo Safari header-protection bypasses, which are prerequisites for EEPROM/header injection in those games.
- Added all-character-unlocked patches for Marvel vs. Capcom 2 and both named CvS2 variants.
- Added the missing original CvS, CvS2 MOTM and CvS2 MF Force Free Play / Silent Attract entries, with exact ROM-size checks.
- Switched upstream multi-hunk patches to arcadeutils BinaryDiff. It checks the declared file size and every expected byte before applying any hunk.
- Removed the SFZ3 Upper region-unlock option and its code path. Legacy saved selections are filtered out and never applied.
- Left the existing Illvelo Force Free Play definition and behavior unchanged.

## 2026-11-30 follow-up: native settings and current implementation

### Current implementation inspected

The current 0.4.14 branch still uses the two patch paths documented above:

- Direct two-byte patches in `app.py` require the expected source bytes and, where declared, an exact image size. Most legacy DragonMinded Free Play / Silent Attract entries do not have a published ROM hash or serial guard, so their two-byte preimage is a fail-safe applicability check, not proof of a particular regional/revision dump.
- Vendored `.binpatch` files use `BinaryDiff.can_patch()`, the declared file size and explicit expected-byte preconditions for every hunk. The catalogue rejects wildcard preconditions; the MVC2 unlock additionally checks serial `BBG0`.
- Patch choices are opt-in. The SFZ3 Upper region-unlock definition remains absent and legacy `naomi_region_unlock` selections are discarded. The separate SFZ3 Upper Free Play and Silent Attract entries remain unrelated options.
- The Modern and Classic EEPROM editors read ROM serial/region-aware settings and save validated profiles to `/data/naomi_settings_profiles.json`. They still do **not** attach those profiles to the outgoing ROM. There is no general Naomi header editor in the current app.
- The existing Illvelo Force Free Play definition remains unchanged.

### Additional title-specific configuration: The House of the Dead 2

| Game | ROM/revision requirement | Mechanism (no byte patch) | Purpose | Confidence |
|---|---|---|---|---|
| The House of the Dead 2 (Naomi) | No binary revision identifier is needed for this documented test-menu setting; this is not a ROM patch | Naomi Test Mode → Coin Assignments → Coin/Credit Setting **#27 (Free Play)**. The Sega owner/operator manual explicitly lists #27 as Free Play. No offset or expected/replacement bytes. | Native Free Play without a game-code patch | High for the menu option and its meaning; no new WiPi behavior or cabinet test claimed |

The same manual documents **Advertise Sound** under System Assignments. If HOTD2 reverts to coin play after a cold power cycle, a later community support exchange points to the Naomi board's coin-cell battery as a likely persistence issue; that is a hardware-maintenance lead, not a patch. Do not create a speculative HOTD2 byte patch for this.

### Naomi ROM-header configuration: exact documented fields

DragonMinded's `docs/naomi.md` and MetalliC's follow-up describe supported BIOS/header configuration, which is distinct from game-specific EEPROM settings and from a region-unlock hack.

**Per-region system EEPROM defaults**

There are eight 16-byte default records beginning at `0x1E0`, one record per header region slot. The five named regions exposed by `naomiutils` are:

| Region | Record offset |
|---|---:|
| Japan | `0x1E0` |
| USA | `0x1F0` |
| Export | `0x200` |
| Korea | `0x210` |
| Australia | `0x220` |

Within each 16-byte record:

| Relative offset | Meaning |
|---:|---|
| `+0` | Apply-defaults flag; `1` enables the following system defaults |
| `+1` | Bit 0: force vertical orientation; bit 1: disable attract/advertise sound |
| `+2` | Coin chute type: `0` common, `1` individual |
| `+3` | Coin/credit preset: `1–27`; `27` is Free Play; `28` selects manual coin settings |
| `+4` | Coin chute 1 rate for manual settings |
| `+5` | Coin chute 2 rate for manual settings |
| `+6` | Credit rate for manual settings |
| `+7` | Bonus-credit rate for manual settings |
| `+8..+15` | Eight sequence-text selectors referencing the table at `0x260` |

The sequence-text table at `0x260` contains eight 32-byte, space-padded strings used for coin/credit messages. The first four-byte examples documented by MetalliC are `01 02 00 1B` for horizontal + advertise sound off + common chute + Free Play, and `01 03 00 1B` for vertical + advertise sound off + common chute + Free Play. These are examples, not safe universal bytes to paste into every title without considering region and orientation.

The user's simplified Coin/Credit Assignment editor remains limited to #1 and #27. The manual-rate fields are documented by the format but are intentionally not being exposed as casual options.

**BIOS compatibility fields**

| Header offset | Field | Documented values / behavior |
|---:|---|---|
| `0x428` | Supported-region mask | Bits 0–4: Japan, USA, Export, Korea, Australia |
| `0x429` | Supported-player mask | Bits 0–3: 1, 2, 3, 4 players; zero means no restriction |
| `0x42A` | Monitor-frequency mask | Bit 0: 31 kHz; bit 1: 15 kHz; zero means either |
| `0x42B` | Display-orientation mask | Bit 0: horizontal; bit 1: vertical; zero means either |
| `0x42C` | ROM/DIMM serial check | `1` enables the BIOS serial-number check |
| `0x42D` | Service-button type | `0` common; `1` individual |

The four-byte game serial is at `0x134`. The library exposes these fields through `NaomiRom.defaults`, `regions`, `players`, `frequencies`, `orientations`, `servicetype`, `serial`, `names` and `sequencetexts`; prefer those accessors over raw offsets if a future editor is implemented.

**Safety distinction:** the supported-region mask at `0x428` is a BIOS compatibility constraint, not a general-purpose region-unlock patch. Do not widen it indiscriminately. In particular, do not restore or enable the known-problematic SFZ3 Upper region-unlock patch.

### EEPROM/SRAM mechanisms and title identification

- Naomi game EEPROM definitions are selected by the four-byte game serial in the ROM header, not by a filename. The library documents serial-specific definition files, conditional/read-only settings, and creation of valid 128-byte EEPROM images. Examples already present in the project research include MVC2 `BBG0` and Monkey Ball `BDF0`.
- `SettingsManager.from_rom(rom, region)` creates region-correct defaults; `to_eeprom()` produces the EEPROM bytes.
- `NaomiSettingsPatcher.put_eeprom()` can attach a valid EEPROM to a ROM for netboot, using an executable stub. The library documentation explicitly notes that this is not a platform-supported feature. It must be treated as a separate future integration with its own tests and cabinet validation, not assumed to be active because the editor can save a profile.
- Ikaruga uses a 32 KiB SRAM settings path rather than the standard game EEPROM. Attaching SRAM can overwrite saved high scores; no automatic SRAM attachment is proposed.
- Atomiswave-conversion SRAM/unlock patches remain out of the native Naomi catalogue.

### Candidate disposition this pass

- **Added to the audit, not the byte-patch catalogue:** The House of the Dead 2 native Free Play setting (#27); no ROM patch is required.
- **No new byte patch enabled:** the currently vendored Crazy Taxi, Jambo Safari, MVC2 and CvS2 additions remain the supported documented set. The original universal Free Play / Silent Attract thread supplies known-working offsets but does not publish hashes or full revision identifiers for most titles.
- **Still deferred:** CvS 2000 all-character unlock (rewrites game-ID header bytes and lacks a strong full revision identity); Guilty Gear X EEPROM auto-initialization (exact upstream hunks are recorded below, but the current app does not attach saved EEPROM profiles); unverified requests for HOTD2 patching; and generic JVS bypass ideas.
- **No new offsets were guessed.** The SFZ3 Upper region-unlock remains removed, and Illvelo remains untouched.

### CI baseline issue found during this audit

The branch head inspected above had a failing GitHub Actions smoke test even though all 10 Python patch tests passed. The failure was a stale assertion in `.github/workflows/build.yml`: it expected the old 18-column ROM catalogue CSV header and did not include the `region` column already written by the current application since the 0.4.12 region-metadata change. This pass updates that test expectation only; no runtime app code is changed. The resulting workflow run is the verification for this correction.


## Additional Force Free Play / Silent Attract coverage

| Game | Free Play | Silent Attract | Image-size requirement |
|---|---:|---:|---:|
| Capcom vs. SNK: Millennium Fight 2000 | 0xFF358: 42 84 → 1A E0 | 0xFF3EC: 40 63 → 00 E3 | 125,829,120 bytes |
| Capcom vs. SNK 2: Mark of the Millennium 2001 | 0x116E58: 42 84 → 1A E0 | 0x116EEC: 40 63 → 00 E3 | 159,383,552 bytes |
| Capcom vs. SNK 2: Millionaire Fighting 2001 | 0x1161F8: 42 84 → 1A E0 | 0x11628C: 40 63 → 00 E3 | 159,383,552 bytes |

The original source describes these offsets as known working patches, but does not name a complete ROM revision or hash. The app requires the exact image size and checks the expected two-byte opcode. A mismatch fails closed.

Crazy Taxi and Jambo Safari use upstream multi-hunk BinaryDiff files, which also guard the ROM header game ID at 0x134:

| Game / patch | Exact preconditions and changes | Purpose | Confidence |
|---|---|---|---|
| Crazy Taxi — Force Free Play | 0x134: 42 41 43 30 → 42 41 43 30; 0x4AB5C: 42 84 → 1A E0; file size 134,217,728 | Force Free Play | High for the documented patch and image guard; not cabinet-tested here |
| Crazy Taxi — Silent Attract | 0x134: 42 41 43 30 → 42 41 43 30; 0x4AC24: 59 23 → 00 E3; file size 134,217,728 | Disable attract sound | High for the documented patch and image guard; not cabinet-tested here |
| Crazy Taxi — header-protection bypass | 0x134: 42 41 43 30 → 42 41 43 30; 0xBA0C: 0B 43 63 61 → 00 E0 09 00; file size 134,217,728 | Permit header/EEPROM modification | High for upstream definition; physical effect unverified |
| Jambo Safari — Force Free Play | 0x134: 42 41 55 30 → 42 41 55 30; 0xC90A0: 42 84 → 1A E0; file size 75,497,472 | Force Free Play | High for the documented patch and image guard; not cabinet-tested here |
| Jambo Safari — Silent Attract | 0x134: 42 41 55 30 → 42 41 55 30; 0xC9168: 59 23 → 00 E3; file size 75,497,472 | Disable attract sound | High for the documented patch and image guard; not cabinet-tested here |
| Jambo Safari — header-protection bypass | 0x134: 42 41 55 30 → 42 41 55 30; 0x946D0: 0B 43 E2 61 → 00 E0 09 00; file size 75,497,472 | Permit header/EEPROM modification | High for upstream definition; physical effect unverified |

BAC0 (Crazy Taxi) and BAU0 (Jambo Safari) are the four-byte ROM header game IDs in these patch guards. They are not the Naomi EEPROM serial exposed by NaomiRom.serial.


## Complete baseline direct-byte patch inventory

The following entries are the per-title offsets published by DragonMinded in the original Naomi patch discussion. For every listed byte patch, the preimage is 42 84 and the replacement is 1A E0 for Force Free Play, or the preimage is 40 63 and the replacement is 00 E3 for Silent Attract.

| Game | Force Free Play offset | Silent Attract offset | Source identification / revision confidence |
|---|---:|---:|---|
| Capcom vs. SNK: Millennium Fight 2000 | 0xFF358 | 0xFF3EC | Exact image size is enforced by this app (125,829,120 bytes); source gives no dump hash/revision |
| Capcom vs. SNK 2: Mark of the Millennium 2001 | 0x116E58 | 0x116EEC | Exact image size is enforced (159,383,552 bytes); source gives no dump hash/revision |
| Capcom vs. SNK 2: Millionaire Fighting 2001 | 0x1161F8 | 0x11628C | Exact image size is enforced (159,383,552 bytes); source gives no dump hash/revision |
| Guilty Gear X | 0x72A28 | 0x72ABC | Title/filename aliases plus two-byte preimage only; no source hash/revision |
| Ikaruga | 0x52626 | Not offered | Title/filename aliases plus two-byte preimage; game already disables advertise sound in its original binary |
| Illvelo | 0x620C6 | 0x6214E | Title/filename aliases plus two-byte preimage only; existing user-confirmed Force Free Play patch is unchanged |
| Karous | 0x6135A | 0x613E0 | Title/filename aliases plus two-byte preimage only; no source hash/revision |
| Marvel vs. Capcom 2 | 0x1D8138 | 0x1D81CC | Title/filename aliases plus two-byte preimage only; no source hash/revision for these two system patches |
| Monkey Ball | 0x6BE30 | 0x6BEC4 | Title/filename aliases plus two-byte preimage only; no source hash/revision |
| Power Stone 2 | 0x158F88 | 0x15901C | Title/filename aliases plus two-byte preimage only; no source hash/revision |
| Puyo Puyo Da! | 0x44F86 | 0x4500C | Title/filename aliases plus two-byte preimage only; no source hash/revision |
| Puyo Puyo Fever | 0x37EAE | 0x37F36 | Title/filename aliases plus two-byte preimage only; no source hash/revision |
| Quiz K QMode | 0x29A58 | 0x29AEC | Title/filename aliases plus two-byte preimage only; no source hash/revision |
| Radirgy | 0x6136E | 0x613F4 | Title/filename aliases plus two-byte preimage only; no source hash/revision |
| Street Fighter Zero 3 Upper | 0xE8832 | 0xE88B8 | Only these two independent system patches remain; the known-bad region-unlock patch is removed |
| Tetris Kiwamemichi | 0x7FAB2 | 0x7FB38 | Title/filename aliases plus two-byte preimage only; no source hash/revision |
| Trigger Heart Exelica | 0x13E522 | 0x13E5AA | Title/filename aliases plus two-byte preimage only; no source hash/revision |
| Trizeal | 0xBE782 | 0xBE808 | Title/filename aliases plus two-byte preimage only; no source hash/revision |
| Under Defeat | 0x43FD6 | 0x4405C | Title/filename aliases plus two-byte preimage only; no source hash/revision |

**Important revision limitation:** the 2019 source thread gives these offsets and byte pairs, but does not publish a SHA-1/CRC or a complete dump revision identifier for each title. The app therefore uses the game title/filename aliases and exact two-byte preimage; it does not claim these guards distinguish every regional/revision variant. The three Capcom/CvS entries additionally have exact image-size checks. A successful preimage check is not a substitute for a full ROM hash or a cabinet test. This is medium confidence for the documented offsets and lower confidence for unlisted ROM revisions.

## Additional game-specific unlock patches

| Game / patch | ROM identification | Exact byte changes | Purpose | Confidence |
|---|---|---|---|---|
| Marvel vs. Capcom 2 — all characters unlocked | Exactly 143,242,752 bytes; Naomi ROM serial must be BBG0; all 16 preimages must match | 0x2074C1, 0x2074D5, 0x2074E9, 0x2074FD, 0x207511, 0x207525, 0x207539, 0x20754D, 0x3EDC61, 0x3EDC75, 0x3EDC89, 0x3EDC9D, 0x3EDCB1, 0x3EDCC5, 0x3EDCD9, 0x3EDCED: each 00 → 04 | Unlock the character set | Medium-high: upstream patch plus app-enforced BBG0 serial, size and byte guards; no cabinet test |
| CvS2 Mark of the Millennium 2001 — all characters unlocked | Exactly 159,383,552 bytes; title/filename must identify this variant; all 16 preimages must match. Upstream patch has no ROM-serial guard | 0x14945C, 0x149470, 0x149484, 0x149498, 0x1494AC, 0x1494C0, 0x1494D4, 0x1494E8, 0x22D804, 0x22D818, 0x22D82C, 0x22D840, 0x22D854, 0x22D868, 0x22D87C, 0x22D890: each 00 → 03 | Unlock the character set | Medium: exact upstream size and 16 expected-byte checks, but no header serial in the upstream patch; no cabinet test |
| CvS2 Millionaire Fighting 2001 — all characters unlocked | Exactly 159,383,552 bytes; title/filename must identify this variant; all 16 preimages must match. Upstream patch has no ROM-serial guard | 0x1487FC, 0x148810, 0x148824, 0x148838, 0x14884C, 0x148860, 0x148874, 0x148888, 0x22D804, 0x22D818, 0x22D82C, 0x22D840, 0x22D854, 0x22D868, 0x22D87C, 0x22D890: each 00 → 03 | Unlock the character set | Medium: exact upstream size and 16 expected-byte checks, but no header serial in the upstream patch; no cabinet test |

The CvS2 variants have the same declared image size. Their options are matched using distinct title/filename aliases, and every expected byte must match. Do not rename an unrelated image to force an option to appear.

### Additional upstream candidates not enabled

- **Capcom vs. SNK: Millennium Fight 2000 — All characters unlocked.** Upstream file declares 125,829,120 bytes. It changes header bytes 0x134: 41 → 42 and 0x136: 43 → 54, plus these 16 bytes 00 → 07: 0x12EB9D, 0x12EBB1, 0x12EBC5, 0x12EBD9, 0x12EBED, 0x12EC01, 0x12EC15, 0x12EC29, 0x22E0C5, 0x22E0D9, 0x22E0ED, 0x22E101, 0x22E115, 0x22E129, 0x22E13D, 0x22E151. **Deferred:** it rewrites game-ID header bytes and lacks a complete revision/hash identity in the patch file.
- **Guilty Gear X — auto-initialize EEPROM/game settings.** Upstream file declares 125,829,120 bytes and contains these hunks: 0x19E8: 28 22 D6 89 → 09 00 09 00; 0x1AE6: 28 22 DF 89 → 09 00 09 00; 0x95425: 72 → 6C; 0x95427: 73 → 61; 0x95429: 20 61 6E 79 20 6B 65 79 20 54 6F 20 53 74 61 72 74 → 65 20 77 61 69 74 20 66 6F 72 20 45 45 50 52 4F 4D; 0x9543B: 44 65 66 61 75 6C 74 20 53 65 → 69 6E 69 74 69 61 6C 69 7A 61; 0x95446: 74 69 → 69 6F; 0x95449: 67 0A → 0A 00. **Deferred:** this helper is for EEPROM initialization; the current app saves profiles but does not yet attach them to outgoing ROMs.
- **Atomiswave-conversion unlock patches** (KOF Neo Wave, KOF XI, NeoGeo Battle Coliseum, The Rumble Fish, The Rumble Fish 2 and Knights of Valour: The Seven Spirits) are not included because they target Atomiswave conversions rather than native Naomi ROMs. Metal Slug 6 violent is likewise not promoted as a Naomi-native patch.
- No generic JVS-bypass patch was verified with a sufficiently specific Naomi ROM identity and expected-byte sequence.

## Supported Naomi header/configuration settings

DragonMinded's header-settings discussion documents 16-byte per-region system-default records. The first three named record offsets are Japan 0x1E0, USA 0x1F0 and Export 0x200.

The first four bytes in the documented examples are:

- 01 02 00 1B: apply defaults, horizontal orientation with advertise sound disabled, common coin chute, Free Play.
- 01 03 00 1B: apply defaults, vertical orientation with advertise sound disabled, common coin chute, Free Play.

The documented first eight bytes of each record are:

| Record byte | Meaning |
|---:|---|
| +0 | 1 enables applying the following system defaults |
| +1 | Bit 0 = vertical display; bit 1 = disable advertise sound |
| +2 | Coin chute type: 0 common, 1 individual |
| +3 | BIOS coin/credit preset number: 1–28; 27 = Free Play, 28 = manual |
| +4 | Coin 1 rate |
| +5 | Coin 2 rate |
| +6 | Credit rate |
| +7 | Bonus setting |

The last four fields are the documented manual coin/credit/bonus controls; they are not yet exposed by this app. The normal editor remains restricted to coin-assignment #1 and #27, as requested.

Use the NaomiRom.defaults API to read/write per-region records rather than hard-coding raw offsets. The library also exposes these separate ROM-header fields:

- Compatibility constraints checked by the BIOS: regions, allowed player configurations (1–4), allowed monitor frequencies (15/31 Hz), allowed orientations (horizontal/vertical), and expected service-button type (individual/common).
- Metadata: per-region game names, coin-insertion sequence texts, publisher, build date and four-byte serial.
- Executable sections: main executable and test-mode executable.

These are not interchangeable with EEPROM game settings. No generic region-unlock feature is enabled or proposed. The app does not yet expose a general ROM-header editor.

**Important exception:** DragonMinded reports that Crazy Taxi freezes at the SEGA logo if its Free Play / Silent Attract header flags are changed. Use the direct Crazy Taxi game-code patches above instead. The Crazy Taxi/Jambo Safari protection bypasses are prerequisites for EEPROM/header injection, not EEPROM injection themselves.

## EEPROM and SRAM mechanisms

The bundled naomiutils settings API identifies game definitions by the four-byte ROM serial, not filename. MVC2 uses BBG0; Monkey Ball uses BDF0. SettingsManager.from_rom(rom, region) creates region-correct defaults; to_eeprom() generates a valid 128-byte EEPROM. NaomiSettingsPatcher.put_eeprom() can attach that EEPROM to the in-memory ROM for netboot using a writing stub.

The current WiPi EEPROM editor still saves profiles to /data/naomi_settings_profiles.json only. It does not yet attach the generated EEPROM to the ROM sent to the cabinet. The new protection-bypass patches therefore do not apply a saved profile by themselves.

**Protection-patch usability note:** the Crazy Taxi and Jambo Safari noprotect entries only bypass the game's header-change detection. They do not attach an EEPROM, change a header default, or make a saved profile take effect. Since this app currently stores EEPROM profiles without injecting them into the outgoing ROM, selecting either protection patch alone has no settings benefit. Treat these as prerequisites for a future EEPROM/header-application path, not as standalone gameplay patches.

Ikaruga stores game settings in 32 KiB SRAM rather than EEPROM. NaomiSettingsPatcher.put_sram() is documented, but attaching SRAM can overwrite existing high scores. No SRAM integration is added here.

## Safety and validation

- Every new upstream patch file retains its upstream file-size comment and expected-byte hunks.
- BinaryDiff.can_patch() is mandatory before BinaryDiff.patch(); wrong size or any mismatching preimage causes a safe failure before the transfer buffer is modified.
- Catalogue BinaryDiff hunks must specify every expected byte explicitly; wildcard (*) preconditions are rejected. Tests inspect every bundled upstream patch file for complete before/after byte sequences.
- MVC2 unlock also requires ROM serial BBG0. The two CvS2 unlock files have no serial guard upstream; the app restricts them by distinct title/filename aliases and all 16 byte preimages.
- New patch selections are never enabled automatically.
- The SFZ3 Upper region-unlock patch is removed from the selectable catalogue and ROM-load path. A stale saved selection is filtered out so the game can still load without the patch. The separate SFZ3 Upper Free Play/Silent Attract definitions remain distinct.
- The existing Illvelo Force Free Play patch is unchanged.
- Automated tests cover BinaryDiff application/failure, file-size/preimage guards, serial checks, game-specific option matching, Illvelo regression and filtering of legacy SFZ3 region-unlock selections.
- No actual ROM set or physical cabinet has been tested by this change.

## Sources

Primary project and patch implementation:
- DragonMinded netboot repository: https://github.com/DragonMinded/netboot
- Upstream patch directory: https://github.com/DragonMinded/netboot/tree/trunk/patches
- Crazy Taxi patches: https://github.com/DragonMinded/netboot/tree/trunk/patches (CrazyTaxi_freeplay.binpatch, CrazyTaxi_no_attract.binpatch, CrazyTaxi_noprotect.binpatch)
- Jambo Safari patches: https://github.com/DragonMinded/netboot/tree/trunk/patches (Jambo_Safari_freeplay.binpatch, Jambo_Safari_no_attract.binpatch, Jambo_Safari_noprotect.binpatch)
- MVC2 character unlock: https://github.com/DragonMinded/netboot/blob/trunk/patches/MarvelVsCapcom2_unlocked.binpatch
- CvS2 MOTM character unlock: https://github.com/DragonMinded/netboot/blob/trunk/patches/Capcom_vs_SNK_2_Mark_Of_The_Millennium_2001_unlocked.binpatch
- CvS2 MF character unlock: https://github.com/DragonMinded/netboot/blob/trunk/patches/Capcom_vs_SNK_2_Millionaire_Fighting_2001_unlocked.binpatch
- CvS 2000 character unlock (deferred): https://github.com/DragonMinded/netboot/blob/trunk/patches/Capcom_vs_SNK_Millenium_Fight_2000_unlocked.binpatch
- GGX EEPROM auto-init (deferred): https://github.com/DragonMinded/netboot/blob/trunk/patches/GuiltyGearX_auto_init_eeprom.binpatch

Community and API documentation:
- DragonMinded's Universal Naomi Free-Play and No-Attract-Sound patch discussion: https://www.arcade-projects.com/threads/universal-naomi-free-play-and-no-attract-sound-patches.11202/
- DragonMinded's Naomi EEPROM presets / header protection discussion: https://www.arcade-projects.com/threads/netboot-naomi-with-eeprom-presets.18977/
- EEPROM settings library and ROM-header API: https://pypi.org/project/naomiutils/
- BinaryDiff patch format and expected-byte / file-size validation: https://pypi.org/project/arcadeutils/
- Sega, *The House of the Dead 2* Naomi Owner's Manual (Manual No. 420-6428-T1), Coin Assignments and System Assignments: https://manualzz.com/doc/46377645/sega-the-house-of-the-dead-2-arcade-game-owner-s-manual
- Community confirmation that HOTD2 already supports Free Play, plus coin-cell persistence troubleshooting: https://www.arcade-projects.com/threads/universal-naomi-free-play-and-no-attract-sound-patches.11202/page-3
- DragonMinded's original thread, including MetalliC's documented header defaults: https://www.arcade-projects.com/threads/universal-naomi-free-play-and-no-attract-sound-patches.11202/
- DragonMinded Naomi ROM header and EEPROM reverse-engineering notes: https://github.com/DragonMinded/netboot/blob/trunk/docs/naomi.md


## 2026-12-07 follow-up: upstream re-check and candidate disposition

### Current implementation re-inspected

Re-read the current `app.py`, patch definitions, vendored patch files, tests, `config.yaml` and changelog at branch head `21b81ad97cfaecceb42a9c87ebd82493bab7b416` (app version 0.4.14).

- The catalogue still has the direct DragonMinded Force Free Play / Silent Attract definitions, Crazy Taxi and Jambo Safari upstream BinaryDiff files, and the MVC2/CvS2 unlock files described above.
- Direct byte patches check their expected bytes and declared image size where available. Their historical source generally does not publish per-revision hashes, so title/filename plus a short preimage is not equivalent to a full dump identity.
- BinaryDiff patch files are checked for complete, non-wildcard preimages; the code checks applicability before applying. MVC2 also has a BBG0 serial guard. CvS2 unlock definitions remain less strongly identified because upstream does not supply a game serial guard.
- Patch choices remain opt-in. The SFZ3 Upper region-unlock option and application path remain absent; stale legacy selections are filtered. The separate SFZ3 Upper Free Play and Silent Attract options are not that region-unlock.
- The Illvelo Force Free Play definition is unchanged.

### Fresh source findings

DragonMinded's own netboot README explicitly calls the Free Play and No-Attract patch generators obsolete for normal Naomi configuration: it recommends the supported `attach_settings` / `edit_settings` path instead. That path attaches a 128-byte EEPROM to the ROM using a small settings-writing stub, or lets an existing emulator EEPROM be attached. It also warns that some games protect their ROM header and may freeze if modified; the corresponding `noprotect` patch must be applied first. This confirms that a future EEPROM-application feature is a more useful expansion than accumulating further isolated coin/sound byte patches.

The README also confirms that settings definitions are keyed by the four-byte ROM serial, and that settings can be applied on-the-fly by the netboot sender. The current WiPi implementation still only saves profiles locally; it does not yet attach those profiles to the outgoing ROM. Therefore no EEPROM auto-application is claimed or implemented in this audit.

The original DragonMinded community thread records the historical per-title offsets and explains that the generator discovers the relevant code routine. It also records MetalliC's later BIOS-supported header-default mechanism. These are valuable primary/community references, but they do not supply complete hashes/revision IDs for most old direct-offset entries. The upstream patch directory, rather than the old forum table, is the current source of truth for multi-hunk patches.

### New candidates and decision

| Candidate | Identification / mechanism | Exact bytes / setting | Purpose | Confidence and decision |
|---|---|---|---|---|
| Naomi system defaults (all supported Naomi titles) | Valid Naomi ROM header; use `NaomiRom.defaults` and the matching region enum, not a filename alias | Existing documented per-region defaults records at 0x1E0 (Japan), 0x1F0 (USA), 0x200 (Export), 0x210 (Korea), 0x220 (Australia); record fields and bit meanings are listed earlier in this audit. No game-code byte patch. | Set BIOS-created system EEPROM defaults such as orientation, advertise sound, coin chute and coin/credit preset | High for documented library/header mechanism. Already documented; no new runtime UI because it needs careful region-aware editing and profile-application tests. |
| Game EEPROM profile attachment | Identify title by exact four-byte ROM serial and matching serial in a valid 128-byte EEPROM; build EEPROM with `SettingsManager.from_rom()` / `from_serial()`, then attach via `NaomiSettingsPatcher.put_eeprom()` | No fixed ROM offset/replacement pair. Library-managed settings stub and EEPROM payload; patcher updates ROM data. | Apply per-game settings on next netboot rather than merely saving a JSON profile on the server | High for API mechanism; medium for safe integration into this app because it requires protection handling, send-path integration, cache invalidation and cabinet validation. Deferred. |
| Ikaruga settings | Game serial/definition; Ikaruga uses SRAM rather than the standard game EEPROM | 32 KiB SRAM via `NaomiSettingsPatcher.put_sram()`; no fixed byte patch | Preserve/apply Ikaruga game settings | High for SRAM mechanism; deferred because attaching SRAM can overwrite saved high scores. |
| Additional per-title Free Play / Silent Attract offsets | Historical community list gives title and offset but generally no full ROM hash or revision | Only the documented pairs in the inventory above; no new offsets verified in this source pass | Force coin-free play / suppress attract sound | Medium for the exact documented dumps, low-to-medium for unlisted revisions. No additions. |
| Additional game-specific protection/unlock patches | Must match a named upstream patch file, image size, every explicit hunk preimage and (where known) ROM serial | No additional patch file with a stronger identification case was verified in this pass | Game-specific protection or unlock behavior | No safe addition identified. Keep current Crazy Taxi/Jambo/MVC2/CvS2 catalogue and defer weaker candidates. |

### Changes and tests this pass

- Documentation only: recorded the upstream README's explicit preference for EEPROM settings attachment over legacy free-play/silent-attract generators, and distinguished the documented EEPROM and SRAM mechanisms.
- No patch bytes, patch selection defaults, ROM handling, EEPROM handling or app configuration changed.
- No app version bump: no runtime behavior changed.
- No unit-test source changed. The previously passing test suite remains the latest code-test evidence; this documentation-only commit will still trigger the repository's build workflow.
- No ROM files or physical cabinet were tested. In particular, no new patch is claimed to work on hardware.

### Sources re-checked

- DragonMinded netboot README (patch generator deprecation, attach/edit workflow, header-protection warning, settings definitions and web UI): https://github.com/DragonMinded/netboot
- DragonMinded upstream patch directory: https://github.com/DragonMinded/netboot/tree/trunk/patches
- DragonMinded original Naomi Free Play / No-Attract research and MetalliC header-default discussion: https://www.arcade-projects.com/threads/universal-naomi-free-play-and-no-attract-sound-patches.11202/
- Naomi EEPROM preset and BinaryDiff integration discussion: https://www.arcade-projects.com/threads/netboot-naomi-with-eeprom-presets.18977/
- Naomi ROM header, EEPROM and settings API reference: https://pypi.org/project/naomiutils/
- Naomi settings attachment implementation documentation: https://pypi.org/project/naomiutils/0.4.2/
- Flycast Naomi EEPROM reference data (secondary cross-check, not used to invent patch offsets): https://github.com/flyinghead/flycast/blob/master/core/hw/naomi/naomi_roms_eeprom.h


## 2026-12-14 follow-up: wider community settings-definition inventory

### Research result

The most useful new catalogue lead is not another safe byte patch. The Naomi EEPROM community thread's final-page update (13 May 2022) publishes a broader list of game-specific settings-definition files and a separate list of titles believed to use SRAM for persistent settings. This materially expands the list of games worth investigating for a future per-game settings UI, but it does **not** publish each game's four-byte Naomi serial, a ROM revision/hash, or a byte-level patch recipe.

DragonMinded's own thread explains the definition mechanism: a settings definition is selected by the game's ROM serial; the library parses/creates a valid 128-byte EEPROM, and the settings patcher can attach that EEPROM to the ROM for netboot. DragonMinded's README documents the `attach_settings` workflow and warns that some titles require their game-specific `noprotect` patch first. The settings-stub mechanism is distinct from ordinary BinaryDiff patches and is not currently used by WiPi's saved-profile path.

### Additional EEPROM-definition candidates

For every title below, the identification requirement is: read the actual ROM's four-byte Naomi serial with the Naomi ROM parser and require a matching definition file for that exact serial. The community list does not state the serial values or supported dump revisions, so **do not infer serials from filenames, title strings, or the separate four-byte game ID at header offset 0x134**. Before making a title selectable in WiPi, verify that the installed `naomiutils` definition set contains the matching serial and inspect the definition's editable/read-only/conditional fields.

| Candidate title | Documented mechanism | Purpose / useful settings | Identification evidence and confidence |
|---|---|---|---|
| The Typing of the Dead | Serial-keyed 128-byte EEPROM definition | Game/system defaults | Community-reported definition; serial and revision not listed. Medium candidate confidence; no WiPi integration verified |
| Power Stone | Serial-keyed 128-byte EEPROM definition | Game settings | Community-reported definition; serial and revision not listed. Medium candidate confidence |
| Power Stone 2 | Serial-keyed 128-byte EEPROM definition | Game settings | Community-reported definition; serial and revision not listed. Medium candidate confidence |
| Capcom vs. SNK: Millennium Fight 2000 | Serial-keyed 128-byte EEPROM definition | Game settings | Community-reported definition; serial and revision not listed. Medium candidate confidence |
| Capcom vs. SNK: Millennium Fight 2000 Pro | Serial-keyed 128-byte EEPROM definition | Game settings | Community-reported definition; serial and revision not listed. Medium candidate confidence; keep separate from the existing CvS title |
| Capcom vs. SNK 2: Mark of the Millennium 2001 | Serial-keyed 128-byte EEPROM definition | Game settings | Community-reported definition; serial and revision not listed. Medium candidate confidence |
| Cannon Spike | Serial-keyed 128-byte EEPROM definition | Game settings | Community-reported definition; serial and revision not listed. Medium candidate confidence |
| Giga Wing 2 | Serial-keyed 128-byte EEPROM definition | Game settings | Community-reported definition; serial and revision not listed. Medium candidate confidence |
| Alien Front | Serial-keyed 128-byte EEPROM definition | Game settings | Community-reported definition; serial and revision not listed. Medium candidate confidence |
| Confidential Mission | Serial-keyed 128-byte EEPROM definition | Game settings | Community-reported definition; serial and revision not listed. Medium candidate confidence |
| Street Fighter Zero 3 / Upper 3 | Serial-keyed 128-byte EEPROM definition | Game settings | Community-reported definition; serial and revision not listed. Medium candidate confidence. This is **not** approval to add or restore the known-bad SFZ3 Upper region-unlock patch |
| Spikers Battle | Serial-keyed 128-byte EEPROM definition | Game settings | Community-reported definition; serial and revision not listed. Medium candidate confidence |
| Virtua Tennis | Serial-keyed 128-byte EEPROM definition | Game settings | Community-reported definition; serial and revision not listed. Medium candidate confidence |
| Virtua Tennis 2 | Serial-keyed 128-byte EEPROM definition | Game settings | Community-reported definition; serial and revision not listed. Medium candidate confidence |
| Border Down | Serial-keyed 128-byte EEPROM definition | Game settings | Community-reported definition; serial and revision not listed. Medium candidate confidence |
| Under Defeat | Serial-keyed 128-byte EEPROM definition | Game settings | Community-reported definition; serial and revision not listed. Medium candidate confidence |
| Akatsuki Blitzkampf Ausf. Achse | Serial-keyed 128-byte EEPROM definition | Game settings | Community-reported definition; serial and revision not listed. Medium candidate confidence |

DragonMinded separately stated that he had completed definitions for **Marvel vs. Capcom 2, Monkey Ball, Jambo Safari and Crazy Taxi**, and identified MVC2's `BBG0` definition in the original thread. These have stronger provenance than the broader later community inventory, although each installed ROM must still be checked by serial before editing/attaching settings.

The later list also labels **Cosmic Smash** as work in progress. It is not treated as a supported candidate until a complete definition and matching serial are verified.

### Additional SRAM-backed candidates (not EEPROM patches)

The same community post identifies the following as games believed to use SRAM for settings/save persistence:

- Ikaruga
- Rhythm Tengoku
- Chaos Field
- Cleopatra Fortune
- Burning Casino
- Dead or Alive 2
- Kuru Kuru Chameleon
- Death Crimson OX
- Virtua Fighter 4
- Outtrigger

Mechanism: a 32 KiB SRAM image, attached/restored through the SRAM path rather than a 128-byte EEPROM definition. The source does not publish per-title SRAM layouts, ROM serials or revision hashes in that post. Treat this as a research list only. SRAM may contain high scores and progress as well as settings; blindly applying a saved SRAM can overwrite user data. Ikaruga's SRAM use is independently documented by the naomiutils reference; the remaining entries are community-reported and need title-by-title confirmation.

### Exact offsets, expected/replacement bytes, and patch decision

No new byte-patch definition was added. The community inventory above describes data-driven EEPROM/SRAM mechanisms, not ROM byte hunks; it supplies no offsets or expected/replacement bytes. No offsets have been inferred.

The existing direct-byte catalogue and vendored BinaryDiff files remain unchanged. The app still validates every explicit expected byte and declared image size before applying a BinaryDiff patch. The existing Illvelo Force Free Play patch is unchanged. The known problematic SFZ3 Upper region-unlock remains absent, and legacy saved selections remain filtered.

### Implementation status and next safe step

WiPi's EEPROM editor currently saves profiles locally in `/data/naomi_settings_profiles.json`; it does not yet attach those profiles to outgoing ROMs. Therefore none of the additional EEPROM-definition candidates becomes operational merely by documenting its existence. The safe next step is a separate feature: enumerate installed definitions by actual ROM serial, display only matching definitions, then attach a validated 128-byte EEPROM after applying any required upstream `noprotect` patch. That workflow needs unit tests for serial mismatch, malformed EEPROM length, protection-patch preconditions, idempotent replacement of existing attached settings, and preservation of the original source ROM. It also needs cabinet testing before being described as working.

No app version bump was made in this documentation-only update. No runtime code changed and no new byte patches were enabled.
