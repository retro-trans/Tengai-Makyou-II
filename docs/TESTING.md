# Testing and limitations — v0.8.8

Translation remains in progress; Japanese text and errors may remain. This release promotes the exact tested 0.8.8 dialogue image, including the preceding selection/refusal fixes. Seven final silent native groups cover the five relocated dialogue entries and their family, fast/slow text and complete page turns, three CNS rooms, 31 typed bindings and 87 unchanged typed payloads, all ingredient stages and original selection branches, minecart and retained choices, actual Gokuraku failed equip, persistent refusal buffers, and General Store entry/long highlights/Buy/Sell/funds/Exit/reopen. Two final normal-font glyph layouts were inspected. Earlier 0.8.8 evidence additionally covers all 237 gear names across four owners/five refusals (4,740 expansions and 1,260 constructor/render cases), 504 inherited transfer/discard formatter cases and seven retained curse/storage/sale sources. Earlier suites are retained evidence, not all replayed for the final dialogue increment. Schematic glyph panels are not emulator screenshots; final GPU scissors/highlight/background composition and natural NPC access were not validated.

Hardware-sensitive changes since public v0.8.7 include PPC call/branch and source-scoped parser/constructor veneers, the extended 17-record choice table and both matcher/GPU consumers, reuse of retired table bodies, ingredient-frame/selector sizing and persistent equipment-refusal formatting. The DOL grows 3,200 bytes; private reservation grows 4,096 bytes to arena 0x80391000, leaving 1,144 private bytes and a 1,027,936-byte scene heap. Ingredient backing remains 4x6. Refusal backing grows by up to 2,520 live bytes per context while reusing the existing persistent buffer pool. Native partition/graphics/HSD and captured-size pressure tests leave 334,848 free bytes; conservatively accounting for the largest new dialogue-room growth leaves 334,304 in that fixture. Five relocated text entries add 832 decoded bytes across three rooms (maximum 544 in one room); CNS/MAP cached headers, FST size and one typed-descriptor record are refreshed. MAP grows 864 compressed bytes into an identified unused prior public MAP tail. File offsets remain unchanged. Strict inverse, native CNS/ABI/bounds/lifetime/source-control and selector checks pass. Incorrect code, pointers, descriptors or allocation assumptions could still crash or misrender on hardware; concurrent scene peaks, fragmentation, DVD/cache timing and hardware capacity remain unverified.

No new Dolphin playthrough, natural NPC/recipe/ride traversal, physical GameCube test or memory-card write/restart/reload test was performed. Native and patch-installation passes do not constitute real-hardware validation. Original Golden Bug breeding, recipe/ride logic, inventory/save formats, fonts, movies and audio assets remain preserved. Normal-resolution Balsamiq Sans is retained; HD remains deferred and historical transition/save/Store regression evidence and limits still apply.

## Ingredient selections, equipment refusals and minecart choices


Base: exact public 0.8.7 ISO, SHA-256 a84514df0f5d10d9eb7e96373c0394ebd3d9d3c38bf60dd5d61e2f04f9658cb7.
Public VERSION/GitHub remain 0.8.7. This is an unpublished local test.

Installed text and complete category audit
All three native flower ingredient stages now show Choose Mix and all five
established names: Mermaid Lily, Koshi no Kinbai, Dark Peony, Snowbreak Cherry
Blossom, Bloodwheel Herb. The native ingredient opcode0x20 is a separate
display path from the two already-English opcode0x1d main menus, which are
retained. Commands0x419/0x496/0x513, original source lists0x1170/0x11ae/0x11ec,
item IDs, row order and recipe logic remain exact. Widen the actual native
4x6 ingredient frame from144 to216 pixels before selector construction;
backing remains4x6, selector widens72 pixels. Full labels use normal16px
Balsamiq, preserve colors, and fit168 inner pixels. All18 stage/Confirm/Back
cases and native Up/Down traversal match the original VM/event/global branch
state. The two English main-menu constructors retain all8 Confirm/Back cases.

The minecart course menu is Paradise Tour / Hell Tour / Don't Ride. Original
map238 room00 command0x91f/list0xdff, source IDs and selection branches remain
exact. Both course names also occur in two already-English dialogue rows;
they were checked and retained. All3 Confirm choices and Back pass. Source
scan covers every decoded EVB using both menu layouts plus packed-nibble
course searches:1602 byte-pattern candidates are not a reachable-menu count;
six relevant menus are bound (2 main,3 ingredient,1 course). No other course
label hit is unclassified. Eight new choice records retain all9 old records.

Equipment family: audit12 denial/notice sources. Five exact shared sources
are translated or extended to the complete current canonical-name resolver:
80189aac owner won't remove gear;80189ac8 owner cannot equip gear;
80189b1c recipient won't remove gear;80189b38 cannot give/exchange gear;
80189b80 cannot discard gear. Preserve the distinction between unwillingness,
ineligibility and curse. Seven already-English curse/storage/sale sources
remain unchanged:80187a88,80189a88,80189ae0,8018a428,8018a484,8018a44c,8018a468.
The full-name resolver covers237 equipment names and actor IDs0..3, including
correct owner/recipient controls. All4740 expansions (5x4x237) pass bounds,
guards and ABI. Native constructor/render checks cover1260 cases:all237 gear
for Gokuraku plus5 boundary IDs for each other owner across all5 sources.
Mode3 reveal and immediate parsing pass. The original native next-page icon
uses Japanese atlas page5; only its exact572,405,24,24 rectangle is excluded
from English body checks. Actual Equip/disabled Confirm shows 'Gokuraku
cannot equip Koto Kunikuzushi.' with party inventory/stats exact to public.
Three simultaneous contexts keep distinct persistent buffers after stack
overwrite; tiny output bounds fail safely. All7 retained curse/storage/sale
sources pass all237 gear or125 item names;18 reused field-effect cases pass.
Help/confirmation prompts were context-only; this is a12-source denial
family audit, not a claim of natural traversal of every help/confirmation UI.

Accuracy, editorial review and final proofreading examined80/80 adjacent
FIELD rows8400..8479 plus the bounded UI addendum. No dialogue wording is
changed. Existing glossary/item names and source controls remain intact.
Review, addendum and full source census are linked in work/analysis/selection-coverage-0.8.8.json.

Verification and hardware-sensitive changes
Ten silent native families pass, including actual General Store entry, long
highlights/scrolling, Buy/Sell confirmations, funds changes, Exit and reopen.
Three native glyph layouts were inspected using the unchanged normal font.
These are schematic panels, not emulator screenshots; final GPU scissors,
background/highlight composition and natural NPC access are unverified.

DOL grows3200 bytes. Private arena rises4096 bytes to0x80391000; scene heap
falls4096 to1027936 bytes, with1144 private slack. Choice table17 records,
matcher/GPU table operands, source-scoped constructor veneers and exact
ingredient frame/selector width change. Reuse only proven retired6/9-record
table bodies, preserving live text/span tails. Both consumers are redirected;
raw-pointer/branch reference checks pass. Four branch-like words in verified
ASCII label data are explicitly recorded, rather than treated as code.
ABI/inverse/source checks pass. A prototype stack-layout defect was caught
and corrected to a0xc0 frame before packaging; rejected intermediate DOLs
were never included in this ISO. Wrong scope, ABI, pointer or marker handling
could still crash/misrender on hardware; native tests do not prove timing.

The shared refusal formatter reuses the existing10x1024 persistent buffer
pool, adding no static buffer. Measured maximum backing is4176 bytes,
2520 more than original23x3 backing. Fresh/reused/concurrent buffer checks
pass; whole-scene concurrent heap peaks/fragmentation remain unproven.
Native partition/graphics/HSD initialization and1151 captured allocations
plus201376 complete-model bytes,256KiB reserve and the original1KiB request
all allocate/free successfully;334848 free bytes remain at peak. The former
arbitrary400000 threshold is not claimed: actual measured pressure passes,
but this is neither a natural transition nor an exact playback history.

Only DOL bytes change on disc, using checked zero tail padding. Every byte
outside its new extent, all offsets/FST/MAP/header/font/media are exact to
public0.8.7. Recipe, minecart gameplay, Golden Bug mechanic, inventory/save
formats and all source branch IDs are preserved. Current FIELD/typed metadata,
Etchu fixes and phrase-aware reflow remain inherited. Normal Balsamiq only;
HD regression transition/save/Store evidence and limits remain applicable.
No Dolphin playthrough, natural mixing/ride completion, full scene-memory
history, physical GameCube or memory-card write/restart/reload validation.

Packaging
Original Japanese and exact public0.8.7 source patches decode to the complete
same ISO and pass Retro Trans Tools0.5.28 Apply with source hashes unchanged.
This local test has no new live Automatic catalog/RVZ publication test.
Only latest full ISO plus9 older source restorations are active. Public
release files remain immutable;0.8.4 leaves the active recent10 mapping only.
Cold boot the new image and load an in-game save; emulator states can restore
old code/text. Use work/build/0.8.8/selection-ready/current-plan.json for further0.8.8 work.

ISO: work/output/Tengai-Makyou-II-English-v0.8.8-test.iso
SHA-256: b00d0949c16d47b45bd1ffce1a8023e094b360b22834e7e8ba4129fb08714294
Native: work/analysis/selection-native-0.8.8.json
Source census: work/analysis/selection-source-census-0.8.8.json
Coverage: work/analysis/selection-coverage-0.8.8.json
Proofs: work/analysis/selection-proofs-0.8.8.json
Retro Trans Tools: work/analysis/selection-tools-0.8.8.json

## Flower notice alignment and Denjiro pronouns


Base: exact preceding0.8.8 selection test, SHA-256 b00d0949c16d47b45bd1ffce1a8023e094b360b22834e7e8ba4129fb08714294.
Public VERSION/GitHub remain0.8.7. This is an unpublished updated0.8.8 test.

User corrections and family audit
Flower handover refusal MAP-087-01-0010b1 now starts at the normal native
dialogue margin44,320 (640x480 coordinates), rather than after seven inherited
ideographic spaces. Keep 'You can only hand over flowers.', F88/000 and all
other controls. This is ordinary packed dialogue positioning, not a new
renderer or font patch. Scan all9641 active ordinary rows:25 begin with2+
spaces after controls. Only this one is a prose handover restriction;
3 Wanted posters and21 memorial/title records retain intentional formatting.

Denjiro is male: the original GC source MAP-237-01-00059d explicitly identifies
him as a man, then repeats 'that man'. Independent game-dialogue transcription
corroborates this at https://games.blog.jp/archives/51781629.html (lines47/49
when checked2026-12-09). Local source is primary; gender is not inferred from
the name. Correct four ordinary rows: MAP-086-00-000b33,000b92,000bdf and
MAP-087-00-0006df. Use he/him with matching makes/he'll grammar. Preserve
illness, gadget/Genmu Castle direction, threat/joke tone, source pauses,
row boundaries and the established Denjiro/Den spellings. Other they/them
referents (troops, boats/owners, flowers, rumors or idioms) remain unchanged.
Accuracy, editorial review, accuracy recheck and proofreading cover80 source
rows4960..5039 and the36 full-name source/target hits across all9728 active
ordinary+typed rows (113 unique reviewed rows). Two shortened Den references
are context only. The flower
notice is additionally checked against its source and apothecary context.
The new glossary records he/him/his; historical gender-unverified candidate
files remain evidence, superseded only for this established character.

Installed data and hardware-sensitive changes
All five changed entries are relocated to new appended text pools. Preserve
the complete old pools and alter only the exact original display operands
to the new relative offsets. No translation is shortened to fit old bytes.
3 room streams are incrementally recompressed;
decoded growth totals832 bytes, maximum added per room
544. MAP delta864 bytes;
cached MAP headers/FST sizes are refreshed. DOL size, executable code, font,
static/private arena0x80391000, scene heap1027936 and1144 private slack stay
exact to the preceding selection test. Only1 unchanged-typed
payload descriptor records change in DOL (length/FNV/compressed offset/size).
All87 typed payloads and31 bindings are verified. Incorrect compression,
caller offsets, cache headers or descriptors could break scenes on hardware;
strict inverse/host and native CNS/parser/control/page tests pass. The new
decoded pool allocations can raise live scene demand despite unchanged
static sizes; natural concurrent allocation history is not established.

Native partition/graphics/HSD/captured-size pressure remains334848 free at
the modeled peak. Conservatively subtracting the largest new room increase
leaves334304 bytes. This is an
accounting bound for this fixture, not natural scene playback or hardware
capacity/timing validation. The preceding selection test's PPC/frame/arena
risks and all historical HD transition/save/Store limits remain inherited.

Verification
Seven silent native groups pass: strict inverse/installed caller and typed
integrity, changed/family packed text in fast+slow modes and complete native
Update/Confirm pages, native CNS decompression, retained flower/minecart
selectors and actual Gokuraku failed equip/persistent messages, captured
pressure, General Store real entry/long highlights/Buy/Sell/funds/Exit and
reopen. Text stays in frame, with no blank acknowledgements. Two native-glyph
layout groups (flower before/after and corrected Denjiro) were inspected with
the unchanged normal Balsamiq atlas. Schematic panels are not emulator shots;
final GPU scissors/backgrounds/highlights and natural NPC traversal are not
validated. No Dolphin playthrough, physical hardware, memory-card write/
restart/reload or complete concurrent scene allocation validation occurred.
Source gameplay, recipe/ride logic, item IDs, save format, movies/audio and
all prior0.8.8 selector/refusal fixes are preserved. HD remains deferred.

Packaging
Original Japanese, public0.8.7 and previous0.8.8-selection patches fully decode
to the same complete ISO and pass Retro Trans Tools0.5.28 Apply with source
hashes preserved. Public0.8.7 was temporarily restored from its released
original-source patch. MAP growth uses only verified identified stale public
MAP tail bytes and/or zero gap bytes; all offsets and unrelated disc bytes
are exact. No new live Automatic catalog or RVZ publication test is claimed.
Only latest full ISO plus9 older original-source restorations remain active;
previous selection test is restorable and published release assets immutable.
Cold boot and load an in-game save; old emulator states can restore old code.
Further work starts fromwork/build/0.8.8/notice-denjiro/current-plan.json, active FIELD/typed metadata and all current
overlays/glossaries; preserve phrase_wrap_087 keep_phrases handling.

ISO: work/output/Tengai-Makyou-II-English-v0.8.8-dialogue-test.iso
SHA-256: b71d5d9c2e5b438a5482c988718efc663fd7b05ecffe5d9b0281b03be27f140f
Native: work/analysis/notice-denjiro-native-0.8.8.json
Review: work/translation/en/dialogue/denjiro-0.8.8-REVIEWED.json
Coverage: work/analysis/notice-denjiro-coverage-0.8.8.json
Proofs: work/analysis/notice-denjiro-proofs-0.8.8.json
Retro Trans Tools: work/analysis/notice-denjiro-tools-0.8.8.json

## Alternate equipment-refusal path addendum

0.8.8 final-image alternate refusal-path regression - 2026-12-09

The delivered ISO is unchanged: SHA-256
b00d0949c16d47b45bd1ffce1a8023e094b360b22834e7e8ba4129fb08714294.
The final handoff audit remains work/analysis/selection-delivery-audit-0.8.8.json.

After the main suite, additionally execute the inherited per-caller formatter
used by all three native equipment transfer/discard call sites800b477c,
800b47b4,800b4c3c. All point to802bbf18. It invokes the new global constructor
and then may apply the older English formatter. Both80189b38 and80189b80 pass
all237 equipment names for Gokuraku plus5 boundary names for each other owner:
504 actual constructor/parser/render cases. Complete canonical names,
stack-overwrite lifetime, unchanged party inventory, ABI/guards and native
allocation cleanup pass. Retain equivalent older 'given/exchanged' wording
where its bank resolves the name; the new complete wording covers fallback.
Original ideographic whitespace renders as a blank page0 glyph; the fullwidth
slash is punctuation. Neither represents untranslated Japanese wording.

Evidence: work/analysis/selection-legacy-native-0.8.8.json.
Verifier: tools/verify_selection_legacy_088.py.
No new game bytes, assets or heap reservations were introduced by this check.
All tests are silent. Native modeled services are not physical hardware or
natural Give/Discard UI traversal. Main test notes and validation limits in
docs/TEST_NOTES-0.8.8.txt continue to apply.


## Inherited release evidence

Earlier tests and remaining limitations are retained in [v0.8.7 testing notes](https://github.com/retro-trans/Tengai-Makyou-II/blob/v0.8.7/docs/TESTING.md). Historical evidence is not a new playthrough or hardware validation.

## Live public installation verification — 2026-12-09

Live **Retro Trans Tools 0.5.28 Automatic** passed from the Japanese original and all eight earlier public English versions, **v0.8.0 through v0.8.7**. Fresh catalog and patch downloads produced the exact v0.8.8 ISO, recognized it as current, preserved inputs and rejected overwriting existing files. Latest, explicit version and Next version only routes were checked. [Automatic evidence](https://github.com/retro-trans/Tengai-Makyou-II/blob/main/docs/AUTOMATIC-0.8.8.json).

The published **Windows v0.5.28 app** passed original **RVZ → Automatic → RVZ** with a fresh patch cache and live downloads. Independent extraction reproduced the complete v0.8.8 ISO hash. Installation was verified; game playback and physical hardware were not exercised. [RVZ evidence](https://github.com/retro-trans/Tengai-Makyou-II/blob/main/docs/RVZ-0.8.8.json) · [Catalog refresh](https://github.com/retro-trans/retro-trans-tools/actions/runs/48282122592).
