# Tengai Makyou II: Manji Maru — English patch

Maintained by **binhlt0402 / retro-trans**.

**[Download v0.8.8](https://github.com/retro-trans/Tengai-Makyou-II/releases/tag/v0.8.8)** · [Changes](CHANGELOG.md) · [Testing notes](docs/TESTING.md)

English translation for the Japanese Nintendo GameCube release. Translation remains in progress.

## Apply

Use the current [Retro Trans Tools Windows release](https://github.com/retro-trans/retro-trans-tools/releases/latest). Open **Automatic → Refresh catalog**, select your original Japanese or published English image, choose **0.8.8 / Latest**, choose a new output and patch.

| Source image | Manual Apply xdelta patch |
| --- | --- |
| Original Japanese GameCube ISO, GT2J18 revision 0 | `Tengai-Makyou-II-English-v0.8.8.xdelta` |
| Exact published English v0.8.7 ISO | `Tengai-Makyou-II-English-v0.8.7-to-v0.8.8.xdelta` |

Earlier public English versions can use Automatic's verified upgrade chain. Compatible **RVZ input/output** is supported on Windows; allow ISO extraction and choose RVZ or ISO output. Windows 10 1903 or later, x64, and the [Visual C++ v14 x64 runtime](https://aka.ms/vc14/vc_redist.x64.exe) are required. Keep verification enabled. **Cold boot the updated image and load an in-game save**; emulator states can restore old code and text.

Live **Retro Trans Tools 0.5.28 Automatic** passed from the Japanese original and all eight earlier public English versions, **v0.8.0 through v0.8.7**. Fresh catalog and patch downloads produced the exact v0.8.8 ISO, recognized it as current, preserved inputs and rejected overwriting existing files. Latest, explicit version and Next version only routes were checked. [Automatic evidence](https://github.com/retro-trans/Tengai-Makyou-II/blob/main/docs/AUTOMATIC-0.8.8.json).

The published **Windows v0.5.28 app** passed original **RVZ → Automatic → RVZ** with a fresh patch cache and live downloads. Independent extraction reproduced the complete v0.8.8 ISO hash. Installation was verified; game playback and physical hardware were not exercised. [RVZ evidence](https://github.com/retro-trans/Tengai-Makyou-II/blob/main/docs/RVZ-0.8.8.json) · [Catalog refresh](https://github.com/retro-trans/retro-trans-tools/actions/runs/48282122592).

## What's included


- **UI/navigation changes for English text:** roomier labels and descriptions, two-column lists, clearer action buttons, full character names and improved placement. Consistent action → user → item flows; Give / Exchange adds a recipient and destination slot, with clearer Back navigation and a persistent selected-user highlight.
- **Added Random Encounters option:** **Options → Random Encounters → None / Less / Default / More**, adjusting random walking encounters while retaining bosses and scripted battles.
- English dialogue, menus, item/equipment help, Scroll/Arts descriptions, battle messages, subtitles and field-use messages developed so far; further translation/proofreading remains.
- Normal-resolution Balsamiq Sans Regular, consistent **Arts** labels and eight English castle banners preserving the original frames/colors.
- **Direct Control / AI Control** clarifies the original game's existing Strategy control setting; we did not add party-control functionality.

## Changes in v0.8.8

- Translate all three flower ingredient-selection stages, with the full five flower names and a wider native selector. Align the flower handover refusal with the normal dialogue margin.
- Translate Paradise Tour / Hell Tour / Don't Ride and preserve the original minecart course choices.
- Translate or extend five equipment refusals with complete current gear names and correct owner/recipient names; audit all 12 related curse, storage, sale, transfer and discard messages.
- Correct four Denjiro dialogue entries to he/him after checking explicit source evidence and all related references. Preserve unrelated plural pronouns and established names.

## Testing and feedback

Translation remains in progress; Japanese text and errors may remain. This release promotes the exact tested 0.8.8 dialogue image, including the preceding selection/refusal fixes. Seven final silent native groups cover the five relocated dialogue entries and their family, fast/slow text and complete page turns, three CNS rooms, 31 typed bindings and 87 unchanged typed payloads, all ingredient stages and original selection branches, minecart and retained choices, actual Gokuraku failed equip, persistent refusal buffers, and General Store entry/long highlights/Buy/Sell/funds/Exit/reopen. Two final normal-font glyph layouts were inspected. Earlier 0.8.8 evidence additionally covers all 237 gear names across four owners/five refusals (4,740 expansions and 1,260 constructor/render cases), 504 inherited transfer/discard formatter cases and seven retained curse/storage/sale sources. Earlier suites are retained evidence, not all replayed for the final dialogue increment. Schematic glyph panels are not emulator screenshots; final GPU scissors/highlight/background composition and natural NPC access were not validated.

Hardware-sensitive changes since public v0.8.7 include PPC call/branch and source-scoped parser/constructor veneers, the extended 17-record choice table and both matcher/GPU consumers, reuse of retired table bodies, ingredient-frame/selector sizing and persistent equipment-refusal formatting. The DOL grows 3,200 bytes; private reservation grows 4,096 bytes to arena 0x80391000, leaving 1,144 private bytes and a 1,027,936-byte scene heap. Ingredient backing remains 4x6. Refusal backing grows by up to 2,520 live bytes per context while reusing the existing persistent buffer pool. Native partition/graphics/HSD and captured-size pressure tests leave 334,848 free bytes; conservatively accounting for the largest new dialogue-room growth leaves 334,304 in that fixture. Five relocated text entries add 832 decoded bytes across three rooms (maximum 544 in one room); CNS/MAP cached headers, FST size and one typed-descriptor record are refreshed. MAP grows 864 compressed bytes into an identified unused prior public MAP tail. File offsets remain unchanged. Strict inverse, native CNS/ABI/bounds/lifetime/source-control and selector checks pass. Incorrect code, pointers, descriptors or allocation assumptions could still crash or misrender on hardware; concurrent scene peaks, fragmentation, DVD/cache timing and hardware capacity remain unverified.

No new Dolphin playthrough, natural NPC/recipe/ride traversal, physical GameCube test or memory-card write/restart/reload test was performed. Native and patch-installation passes do not constitute real-hardware validation. Original Golden Bug breeding, recipe/ride logic, inventory/save formats, fonts, movies and audio assets remain preserved. Normal-resolution Balsamiq Sans is retained; HD remains deferred and historical transition/save/Store regression evidence and limits still apply.

Read the [release notes](docs/releases/v0.8.8.md) and [testing details](docs/TESTING.md).

## Disc identities

All expanded images have **1,459,978,240 bytes**.

| Image | SHA-256 |
| --- | --- |
| Original Japanese ISO | `0f6840aebaa0cc5ed71ffbef6692037f6a3292d88ae8d338626f96b58bafe470` |
| English v0.8.7 upgrade source | `a84514df0f5d10d9eb7e96373c0394ebd3d9d3c38bf60dd5d61e2f04f9658cb7` |
| English v0.8.8 ISO | `b71d5d9c2e5b438a5482c988718efc663fd7b05ecffe5d9b0281b03be27f140f` |

## Credits

Maintained by **binhlt0402 / retro-trans**. Translation is LLM-assisted with a shared glossary, accuracy review, editorial review and proofreading. English font: **Balsamiq Sans Regular**, under the included SIL Open Font License. Original game, characters, artwork and media belong to their respective rights holders. This is an unofficial fan translation. [Report issues](https://github.com/retro-trans/Tengai-Makyou-II/issues) with version, location, steps and a screenshot.
