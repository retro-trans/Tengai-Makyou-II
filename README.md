# Tengai Makyou II: Manji Maru — English patch

Maintained by **binhlt0402 / retro-trans**.

**[Download v0.8.7](https://github.com/retro-trans/Tengai-Makyou-II/releases/tag/v0.8.7)** · [Changes](CHANGELOG.md) · [Testing notes](docs/TESTING.md)

English translation for the Japanese Nintendo GameCube release. Translation remains in progress.

## Apply

Use the current [Retro Trans Tools Windows release](https://github.com/retro-trans/retro-trans-tools/releases/latest). Open **Automatic → Refresh catalog**, select your original Japanese or published English image, choose **0.8.7 / Latest**, choose a new output and patch.

| Source image | Manual Apply xdelta patch |
| --- | --- |
| Original Japanese GameCube ISO, GT2J18 revision 0 | `Tengai-Makyou-II-English-v0.8.7.xdelta` |
| Exact published English v0.8.6 ISO | `Tengai-Makyou-II-English-v0.8.6-to-v0.8.7.xdelta` |

Earlier public English versions can use Automatic's verified upgrade chain. Compatible **RVZ input/output** is supported on Windows; allow ISO extraction and choose RVZ or ISO output. Windows 10 1903 or later, x64, and the [Visual C++ v14 x64 runtime](https://aka.ms/vc14/vc_redist.x64.exe) are required. Keep verification enabled. **Cold boot the updated image and load an in-game save**; emulator states can restore old code and text.

Live **Retro Trans Tools 0.5.28 Automatic** passed from the Japanese original and all seven earlier public English versions, **v0.8.0 through v0.8.6**. Fresh catalog and patch downloads produced the exact v0.8.7 ISO, recognized it as current, preserved inputs and rejected overwriting existing files. Latest, explicit version and Next version only routes were checked. [Automatic evidence](https://github.com/retro-trans/Tengai-Makyou-II/blob/main/docs/AUTOMATIC-0.8.7.json).

The published **Windows v0.5.28 app** passed original **RVZ → Automatic → RVZ** with a fresh patch cache and live downloads. Independent extraction reproduced the complete v0.8.7 ISO hash. Installation was verified; game playback and physical hardware were not exercised. [RVZ evidence](https://github.com/retro-trans/Tengai-Makyou-II/blob/main/docs/RVZ-0.8.7.json) · [Catalog refresh](https://github.com/retro-trans/retro-trans-tools/actions/runs/47841244916).

## What's included


- **UI/navigation changes for English text:** roomier labels and descriptions, two-column lists, clearer action buttons, full character names and improved placement. Consistent action → user → item flows; Give / Exchange adds a recipient and destination slot, with clearer Back navigation and a persistent selected-user highlight.
- **Added Random Encounters option:** **Options → Random Encounters → None / Less / Default / More**, adjusting random walking encounters while retaining bosses and scripted battles.
- English dialogue, menus, item/equipment help, Scroll/Arts descriptions, battle messages, subtitles and field-use messages developed so far; further translation/proofreading remains.
- Normal-resolution Balsamiq Sans Regular, consistent **Arts** labels and eight English castle banners preserving the original frames/colors.
- **Direct Control / AI Control** clarifies the original game's existing Strategy control setting; we did not add party-control functionality.

## Changes in v0.8.7

- Translate the remaining Toyama parent dialogue and repair punctuation around colored item/place names. Restore 3,773 visible exclamation marks across 2,181 ordinary/dynamic messages, add missing spaces in 17 entries, and preserve authored pauses and controls.
- Remove the obsolete party divider crossing Item rows while preserving item positions, owner/slot IDs and actions.
- Correct Gokuraku/Kinu Storage labels and translate nine field-effect messages, including Hanamichi use and expiry. Preserve original Golden Bug breeding and inventory gameplay.
- Translate both flower-mixing menus to Add Flowers / Choose Mix / Goodbye, retaining their native choice branches. Audit 23 Resurrection Pill entries, keep the full name together in both reported dialogues, and normalize Etchu across 22 dialogue entries plus its Province label.

## Testing and feedback

Translation remains in progress; Japanese text and errors may remain. This release promotes the exact tested 0.8.7 flowers image, retaining its preceding Toyama/dialogue/Item and Gokuraku/field-effect revisions. The final silent native suite covers both flower-choice constructors and all Confirm/Back branches, 23 compound-name entries plus 22 glossary entries, all 20 changed CNS rooms, 31 dynamic-room bindings and 87 unchanged typed payloads, seven retained scene-choice variants, reused field-effect windows and actual General Store entry/scrolling/Buy/Sell/funds/Exit/reopen. Three final normal-font glyph layout groups were inspected. Earlier 0.8.7 native and language-review evidence is retained; those earlier suites were not all rerun for the final menu increment. Schematic native glyph panels are not Dolphin screenshots; final GPU scissors/highlights and natural NPC/recipe completion were not tested.

Hardware-sensitive changes since public v0.8.6 include PPC call/branch and display-pointer changes, native constructor/parser veneers, the shared Item-divider drawing call, extended choice table/matcher/GPU scope, English pools/caller operands, CNS streams/cached MAP headers and FST sizes, copied dynamic payloads and integrity metadata. Incorrect ABI, ownership, pointers, controls or descriptors could crash or misrender on a real GameCube. The DOL grows 2,784 bytes within the existing private reservation; arena 0x80390000 and scene heap 1,032,032 bytes remain unchanged, with 248 private bytes left. Affected field-effect windows grow from 23x3 to 64x3 backing, adding 2,952 live bytes per context. Decoded room growth totals 8,352 bytes despite the compressed MAP shrinking 3,456 bytes. DOL tail growth uses checked zero disc padding; the final MAP increment uses an exact identified unused public MAP tail within its former allocation. Disc file offsets remain unchanged. Strict inverse, native CNS/ABI/bounds/heap/free/source-control and selector tests pass, but concurrent scene peaks, fragmentation, DVD/cache timing and real-hardware capacity remain unverified.

No new Dolphin playthrough, natural NPC/recipe/expiry traversal, physical GameCube test or memory-card write/restart/reload test was performed. Native and patch-installation passes do not constitute real-hardware validation. Original Golden Bug consumption/breeding, recipe logic, save formats, font, movies and audio assets are preserved. Normal-resolution Balsamiq Sans is retained; HD testing remains deferred. Historical transition/save/Store regression evidence and limits remain applicable.

Read the [release notes](docs/releases/v0.8.7.md) and [testing details](docs/TESTING.md).

## Disc identities

All expanded images have **1,459,978,240 bytes**.

| Image | SHA-256 |
| --- | --- |
| Original Japanese ISO | `0f6840aebaa0cc5ed71ffbef6692037f6a3292d88ae8d338626f96b58bafe470` |
| English v0.8.6 upgrade source | `05478cccc8a09ec692778a54167d42efe69c8d764066dd88dc2ee6ce9aa4c7a6` |
| English v0.8.7 ISO | `a84514df0f5d10d9eb7e96373c0394ebd3d9d3c38bf60dd5d61e2f04f9658cb7` |

## Credits

Maintained by **binhlt0402 / retro-trans**. Translation is LLM-assisted with a shared glossary, accuracy review, editorial review and proofreading. English font: **Balsamiq Sans Regular**, under the included SIL Open Font License. Original game, characters, artwork and media belong to their respective rights holders. This is an unofficial fan translation. [Report issues](https://github.com/retro-trans/Tengai-Makyou-II/issues) with version, location, steps and a screenshot.
