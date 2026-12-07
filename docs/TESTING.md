# Testing and limitations — v0.8.7

The dated test-stage notes below preserve their original build identities and
publication status. References there to an unpublished test or public 0.8.6
describe that earlier test stage. Release 0.8.7 promotes the exact final flowers
image without changing game bytes; current installation evidence appears at
the end of this document.

Translation remains in progress; Japanese text and errors may remain. This release promotes the exact tested 0.8.7 flowers image, retaining its preceding Toyama/dialogue/Item and Gokuraku/field-effect revisions. The final silent native suite covers both flower-choice constructors and all Confirm/Back branches, 23 compound-name entries plus 22 glossary entries, all 20 changed CNS rooms, 31 dynamic-room bindings and 87 unchanged typed payloads, seven retained scene-choice variants, reused field-effect windows and actual General Store entry/scrolling/Buy/Sell/funds/Exit/reopen. Three final normal-font glyph layout groups were inspected. Earlier 0.8.7 native and language-review evidence is retained; those earlier suites were not all rerun for the final menu increment. Schematic native glyph panels are not Dolphin screenshots; final GPU scissors/highlights and natural NPC/recipe completion were not tested.

Hardware-sensitive changes since public v0.8.6 include PPC call/branch and display-pointer changes, native constructor/parser veneers, the shared Item-divider drawing call, extended choice table/matcher/GPU scope, English pools/caller operands, CNS streams/cached MAP headers and FST sizes, copied dynamic payloads and integrity metadata. Incorrect ABI, ownership, pointers, controls or descriptors could crash or misrender on a real GameCube. The DOL grows 2,784 bytes within the existing private reservation; arena 0x80390000 and scene heap 1,032,032 bytes remain unchanged, with 248 private bytes left. Affected field-effect windows grow from 23x3 to 64x3 backing, adding 2,952 live bytes per context. Decoded room growth totals 8,352 bytes despite the compressed MAP shrinking 3,456 bytes. DOL tail growth uses checked zero disc padding; the final MAP increment uses an exact identified unused public MAP tail within its former allocation. Disc file offsets remain unchanged. Strict inverse, native CNS/ABI/bounds/heap/free/source-control and selector tests pass, but concurrent scene peaks, fragmentation, DVD/cache timing and real-hardware capacity remain unverified.

No new Dolphin playthrough, natural NPC/recipe/expiry traversal, physical GameCube test or memory-card write/restart/reload test was performed. Native and patch-installation passes do not constitute real-hardware validation. Original Golden Bug consumption/breeding, recipe logic, save formats, font, movies and audio assets are preserved. Normal-resolution Balsamiq Sans is retained; HD testing remains deferred. Historical transition/save/Store regression evidence and limits remain applicable.

## Toyama dialogue, punctuation and Item layout


Base: exact public0.8.6, SHA-256 05478cccc8a09ec692778a54167d42efe69c8d764066dd88dc2ee6ce9aa4c7a6.
VERSION and GitHub remain public0.8.6. This is unpublished0.8.7 work.

Installed changes and review
Reports1/2 are pages of one parent message. Install the complete English and its
same-NPC continuation. Review80 source/English rows in indices2400..2479, including
child and lord state variants. Damemaru is a qualified source-derived project
spelling, not a claim of official Latin spelling. The name joke, dangerous games,
and dinner warning remain. Preserve source controls, speakers and voice parameters.

Reports3/4: keep question/comma punctuation attached across color/ruby changes.
Audit all9641 ordinary+87 dynamic installed rows. Six generated punctuation wraps
are repaired; future compile and reflow also preserve words across formatting and
pause/speed controls. Preserve intentional blank pages and standalone thinking
ellipses. Report5 accurately anticipates rescue after accepting the request;
it does not say rescue already happened. Restore its missing English punctuation.

The missing exclamation was a category-wide English payload problem: source word
524 intentionally uses a hidden decorative composite glyph. Preserve its blank
font cell97 and global renderer policy; normalize visible English uses to the
ordinary single exclamation. After the focused repairs, normalize3754 marks in
2169 ordinary rows and19 in12 dynamic rows. Add22 reviewed spaces in17 ordinary
rows, including one across a delayed control. Preserve the unrelated opaque voice
parameter524 in MAP-024-00-000bc5. Explicit English double marks remain as authored.
The source, accuracy/editorial/proofreading review and spacing addendum are in
work/translation/en/dialogue/exclamation-0.8.7-REVIEWED.json.

Report6: remove the obsolete decorative party divider at shared Item producer
0x800bbb64. Its row calculation crosses a real English item row. Preserve actual
item/owner selectors, IDs, actions, name positions, header allocations/capacities,
and Scroll's separate divider.

Verification
All15 focused repairs pass native slow/fast packed parsing, real Update/Confirm
page advances, complete glyph/control/audio checks and text bounds. Pill? and
Castle, remain together. The lord says Oh! Now the province / is sure to be saved!
All2169 additional ordinary rows pass native fast parsing; spacing, prefix and
periodic sample rows also pass typewriter checks. All17 spacing rows pass native
page transitions with external audio services silently modeled. Twelve dynamic
rows pass all four loader routes with native numeric or Scroll setters, complete
parses, borrow/return phases and cleanup. Numeric tests supply four boundary/value
pairs; Scroll tests cover all69 names in slow/fast modes. These are seeded inputs,
not natural event/stat initialization.

All rebuilt streams independently decode structurally. The seven original rooms
plus representative maximum decoded/growth/tail rooms pass actual native CNS;
the largest codec fixture heap is2MiB because the unchanged public room0/0 is
1063712 bytes and exceeds the old1MiB fixture. Instruction quota also scales.
This proves codec bytes, not real scene capacity. Strict source
inverse, ordinary callers, unchanged streams, all31 dynamic bindings and87 copied
payloads/return phases pass. No unwanted generated punctuation orphans remain;
authored thinking pauses are preserved.

The final Item reported mode1 pair passes with exact glyphs/positions and no bar.
The earlier candidate's unchanged Item code retains42 mode/roster cases, both event
constructors Confirm/Back and all125 highlights; those42 were not repeated with
final data-only changes. Actual General Store entry, long highlights/scrolling,
Buy/Sell, funds, Back/Exit and reopen pass with final DOL bytes.

Six final layout groups were inspected using native glyph positions/colors and
the unchanged normal Balsamiq atlas. Panels are schematic, not emulator captures;
backgrounds/highlights/final GPU scissors are omitted. Earlier candidate evidence
is preserved. Its old wrap helper is pinned through an explicit frozen-source
mapping; final inputs pin the current helper. All tests are silent.
No new Dolphin playback, natural NPC/full-inventory chest traversal, physical
GameCube, actual card write/restart/reload or full-game memory/timing test occurred.

Hardware-sensitive risk and limits
One PPC drawing call becomes NOP at the Item divider. A bad site or unexpected
side effect could break menus; native ABI/heap/free/selector/inventory/funds guards
and strict inverse pass. Other executable instructions remain public0.8.6.
Dynamic English payload copies and room integrity metadata also change in DOL;
all return phases and complete payloads are verified. DOL/font sizes and private
reservation remain unchanged; scene bytes1032032, private slack
3032 bytes.

English pools/caller operands, CNS streams/cached MAP headers and FST size change.
Incorrect pointers/metadata could break text/DVD loads or allocations. Total
decoded room growth since public0.8.6 is8352 bytes:3776 focused dialogue bytes
plus4576 spacing-relocation bytes. Compressed MAP is3776 bytes smaller than public.
All disc offsets remain exact. Room demand still increases despite zero static
reservation growth; fixtures do not model concurrent resources, fragmentation,
DVD timing/alignment or hardware peaks. No physical-hardware validation is claimed.
Preserve historical HD transition/card/store regressions. Movies, audio, save
formats and unrelated archive/ISO assets remain exact.

Packaging
Original Japanese and exact public0.8.6 patches independently decode to the same
complete test ISO. Retro Trans Tools0.5.24 Apply passes both and preserves inputs.
No live Automatic/RVZ publication test is claimed. Keep only latest full ISO and
nine older source-patch restorations; published assets remain immutable.
Cold boot and load an in-game save; old emulator states may restore old code/text.

ISO: work/output/Tengai-Makyou-II-English-v0.8.7-test.iso
SHA-256: ef91c4a5f4f0ab44493cc566572fdcd5db0565e99a3ff6aa0d52a465d9430dea
Native: work/analysis/reports-final-native-0.8.7.json
Coverage: work/analysis/reports-coverage-0.8.7.json
Proofs: work/analysis/reports-final-proofs-0.8.7.json
Patch verification: work/analysis/reports-tools-0.8.7.json

## Storage and field effects


Base: exact previously delivered0.8.7 reports test, SHA-256
ef91c4a5f4f0ab44493cc566572fdcd5db0565e99a3ff6aa0d52a465d9430dea. Public VERSION/GitHub remain0.8.6.

Report1: Golden Bugs
Golden Bug Egg is native item82; Golden Bug is83. Original gameplay code
800c6eec..800c70e0 is unchanged. It consumes eligible carried items, marks one128,
then replaces128 with83. Original and final native windows produce identical
8-cycle sequences from one bug+eight consumables to nine bugs. Mixed Gokuraku
bag names and selected native item/slot/owner IDs remain correct. No gameplay,
inventory format or player save repair is installed. Items already eaten in a
save are not recovered. Native time/RNG state was seeded; not a natural elapsed
world-update test. Corroboration: https://tengai2.fs-create.net/money_plan

Report2: Storage
Private table8038422c incorrectly mapped ID2=Kinu, ID3=Gokuraku. Swap only those
8 pointer bytes. Native IDs0/1/2/3 are Manjimaru/Kabuki/Gokuraku/Kinu. All seven
private four-name vectors now match. Real Storage entry/callback Gear/Items/
Scrolls for all four owners, old/new headers, unchanged inventory/funds and
Back/cleanup pass. Gokuraku displays his own name; Kinu retains her proper label.

Reports3/4 and related-message audit
Install nine complete English messages: six party-effect expiries plus three
weak/strong enemy-presence variants. Hanamichi use: The enemy presence has
weakened! Expiry: Manjimaru and company's Hanamichi effect wore off!
Both shared strength slots and the native Scroll constant-pool load are covered.
Retain three already-English related item action/expiry paths, kinds45/46/56.
Accuracy/editorial/proofreading review examined40 sources. Native generic0301
expiry names Cat/Shadow/Night/Ash Elixir through the existing357-name resolver;
all four were checked. The four effect classes are randomized, not province
specific. Preserve all controls, sound parameters and0303 singular/plural suffix.
Original Japanese source strings remain intact. See both reviewed overlays in
work/translation/en/ui/field-effects*-0.8.7-REVIEWED.json.

Verification
72 native fresh-constructor cases: nine templates, singular/plural, immediate/
fast/slow reveal, all four generic elixir referents. Eighteen reused23x3 cases
resize64x3 once before English parsing, with clear/free guards. Both real expiry
queue branches execute across nine effect/item selectors (18 cases), preserving
native getter globals/reset and correct queued pointer. Scroll load80057400
executes. Mixed Gokuraku inventory renders nine correct names and native
selectors/owner/slot/IDs across sparse0+2, Gokuraku alone and all-four rosters;
source bytes, money and cleanup pass. Original Golden Bug breeding is preserved.
Storage12 owner/category pairs each compare old/new native behavior. General
Store real entry, long highlights/scrolling, Buy/Sell, funds, Back/Exit and reopen
pass. Previous Pill? and blank-dialogue-page regressions pass. All11 native
families are retained. Source dispatches/copies for the3 prior item paths are
byte exact; no claim they were all naturally reached in this test.
Four final normal-Balsamiq native glyph layout groups were inspected. Frames are
schematic, without natural backgrounds/highlights/final GPU scissors; not new
emulator screenshots. All tests are silent. No new Dolphin playthrough, natural
NPC/expiry traversal, actual memory-card write/restart/reload or physical GameCube
validation occurred.

Hardware-sensitive changes and limits
DOL grows1140 bytes inside the current reserved private section. Strings and
native pointer/constructor/parameter/parser veneers are installed. Wrong ABI,
scope or pointers could break text; strict inverse, exact source controls,
actual constructors/queues, native ABI/bounds/heap/free and regressions pass.
Storage changes only8 display-pointer bytes. Newly English effect windows use
64x3/4608-byte backing instead of23x3/1656:2952 additional live bytes per affected
context. Reused windows resize/clear once before parsing. Static reservation,
arena and scene heap sizes remain unchanged; private slack1892,
scene bytes1032032. Fixtures do not prove concurrent peaks,
fragmentation, timing or hardware capacity. No hardware validation is claimed.
MAP/cached header/font/movies/audio/save format and Golden Bug gameplay code
are unchanged from the prior0.8.7 test. Prior decoded room growth8352 since
public0.8.6 remains; this revision adds no room growth. Preserve historical HD
transition/save/Store evidence. DOL tail growth uses verified zero disc padding;
all file offsets stay exact.

Packaging and records
Original-Japanese, public0.8.6 and prior0.8.7-test patches decode to one complete
ISO and pass Retro Trans Tools0.5.24 Apply, preserving inputs. No live Automatic/
RVZ publication test is claimed. Retain latest full ISO and nine older source
restorations, including exact prior0.8.7 reports mapping. Public assets immutable.
Cold boot and load an in-game save; old emulator states can restore old code.
Automatic approval review blocked cleanup of one abandoned task temporary folder;
that folder was left in place. This does not affect the verified deliverables.

ISO: work/output/Tengai-Makyou-II-English-v0.8.7-gokuraku-test.iso
SHA-256: 130e5cf642b91a2ff188395aac700c03777ca024187085a4d45ac7c4c0d376f9
Native: work/analysis/gokuraku-native-0.8.7.json
Coverage: work/analysis/gokuraku-coverage-0.8.7.json
Proofs: work/analysis/gokuraku-proofs-0.8.7.json
Retro Trans Tools: work/analysis/gokuraku-public-tools-0.8.7.json

## Flower menus and compound-name layout


Base: exact previously delivered0.8.7 Gokuraku test
work/output/Tengai-Makyou-II-English-v0.8.7-gokuraku-test.iso
SHA-256 130e5cf642b91a2ff188395aac700c03777ca024187085a4d45ac7c4c0d376f9
Public VERSION and published GitHub assets remain0.8.6. This is a local test.

Reported fixes and family audit
Both Sanjo apothecary packed menus now read Add Flowers / Choose Mix / Goodbye.
Commands0x1e2/0x249 reference original menu strings0x106b/0x109a. All row IDs,
branch data and original source scripts remain exact. Native frame144x120,
4x3 backing and three selector rows remain unchanged. Normal16px Balsamiq
labels measure79/76/59 within96 inner pixels. No new menu backing allocation.
Registration records a flower kind. Choose Mix selects ingredients; it does
not promise a correct recipe. Three-of-five recipe uncertainty and the
reckless every-batch dosing joke are retained. Accuracy/editorial/accuracy
recheck/proofreading examined80/80 adjacent rows5040..5119. The two optional
equivalent rewrites and five repeated-message layout alternatives were not
installed: current wording was accurate. Full visible text and nonlayout
controls remain exact. All five established flower names were checked.

Audit all23 ordinary dialogue entries containing Resurrection Pill. Only
MAP-087-01-000e08 and MAP-087-01-001030 need changed generated layout. The
compound stays together, including inline color and closing punctuation;
source-authored breaks/pauses/control operands remain intact. The reported
pages now retain the complete Pill name without an extra short line. Native
complete Update/Confirm pages have no blank acknowledgement. The phrase
helper is local; old global compiler/evidence files remain unchanged. Future
reflow of marked keep_phrases records must use phrase_wrap_087.reflow_phrase.

The name pass found Ecchu in22 active ordinary FIELD entries and one private
English Province label,802d8cd6. Replace with the established project Etchu.
All22 installed packed entries preserve IDs/control/layout and byte count;
no typed entry contains Ecchu. Private ASCII spelling changes one letter
inside the existing label, no new pointer/backing. Glossary includes an
agents' do-not-touch rule. Historical source catalogue and evidence remain
frozen; active installed metadata and the overlay contain the corrections.
Use work/build/0.8.7/flowers/current-plan.json and work/translation/en/dialogue/flowers-0.8.7-INSTALLED.json for later builds.

Verification
Two actual native scene-choice constructors, each three Confirm rows and Back,
produce exactly the original complete VM branch/source state. All labels
render inside the original frame at16px. The actual glyph submission path
was executed; final GPU scissors/highlights and natural NPC access were not.
All seven existing scene-choice variants (Front/Profile and rude-shop
Endure/Run Away/Attack) retain native branch state, labels and bounds.
All23 compound rows plus22 glossary rows run in fast/slow parser modes with
full glyph/audio/voice/control/guard checks. Complete Update/Confirm pages
render inside their native dialogue frame. Native CNS decoder reproduces
every changed room exactly. All unrelated chunks/streams and caller operands
are exact; unchanged87 typed payloads and refreshed31 bindings/FNV pass.
Strict inverse recovers the previous DOL and all changed decoded rooms.
Retained Pill? and blank-page examples, reused field effects and General
Store real entry, long highlights/scrolling, Buy/Sell confirmations, funds,
Back/Exit and reopen pass. Nine native families pass. All tests are silent.
Three normal-font glyph layout groups were visually inspected; these are
schematic panels with the real unchanged atlas, not emulator screenshots.
No new Dolphin playthrough, natural NPC/recipe completion, memory-card
write/restart/reload or physical GameCube validation occurred.

Hardware-sensitive changes and limits
DOL grows1644 bytes in the already reserved private region. The choice table
extends6 to9 records, preserving all original6 records. Matcher/GPU count and
table pointers plus the scope veneer are patched. The new scope admits only
native scene-choice caller8006a0e4 with4x3 backing; other existing scopes
delegate through a copy of the old veneer. Incorrect ABI, marker/table or
scope could break menu rendering: native source constructors, all branches,
GPU glyph submissions, retained variants and inverse checks pass. No new
arena reservation, static buffers or menu live backing are added. Remaining
private slack is248 bytes; scene heap remains
1032032 bytes. Cumulative DOL growth since public0.8.6 is2784 bytes.
Earlier field-effect live backing growth2952 and earlier decoded-room growth
8352 remain inherited; this revision adds zero decoded bytes to every room.
The changed English pool text is shorter or same length inside existing
relocated English allocations. CNS streams/MAP cached descriptors and typed
integrity metadata change, plus the disc FST MAP size. Wrong compression or
descriptors could break scenes; native CNS and binding checks pass. MAP
grows320 compressed bytes inside its former public0.8.6 allocation. The
nonzero gap is an exact byte/hash match to the unused tail of that older MAP
asset after the previous shrink; it is not another live file. DOL growth
uses verified zero padding. All file offsets and allocation bounds pass.
These fixtures do not establish hardware cache/timing, concurrent heap
peaks, fragmentation, DVD timings or capacity. No hardware pass is claimed.
Font, movies, audio assets, save format, recipe/flower gameplay, Golden Bug
mechanic and previous Storage/field-effect fixes remain preserved. Historical
HD transition/save/Store evidence and limits remain applicable.

Packaging
Original-Japanese, public0.8.6 and previous0.8.7 Gokuraku xdelta routes all
decode to the complete same ISO and pass Retro Trans Tools0.5.24 Apply while
preserving source files. No live Automatic/RVZ publication test is claimed.
Latest full ISO plus nine older original-source restoration patches remain.
Previous Gokuraku exact source mapping is retained; public assets immutable.
Cold boot and load an in-game save; an old emulator state can restore old code.

ISO: work/output/Tengai-Makyou-II-English-v0.8.7-flowers-test.iso
SHA-256: a84514df0f5d10d9eb7e96373c0394ebd3d9d3c38bf60dd5d61e2f04f9658cb7
Native: work/analysis/flowers-native-0.8.7.json
Coverage: work/analysis/flowers-coverage-0.8.7.json
Proofs: work/analysis/flowers-proofs-0.8.7.json
Retro Trans Tools: work/analysis/flowers-public-tools-0.8.7.json

## Inherited release evidence

Earlier tests and remaining limitations are retained in [v0.8.6 testing notes](https://github.com/retro-trans/Tengai-Makyou-II/blob/v0.8.6/docs/TESTING.md). Historical evidence is not a new playthrough or hardware validation.

## Live public installation verification — 2026-12-07

Live **Retro Trans Tools 0.5.28 Automatic** passed from the Japanese original and all seven earlier public English versions, **v0.8.0 through v0.8.6**. Fresh catalog and patch downloads produced the exact v0.8.7 ISO, recognized it as current, preserved inputs and rejected overwriting existing files. Latest, explicit version and Next version only routes were checked. [Automatic evidence](https://github.com/retro-trans/Tengai-Makyou-II/blob/main/docs/AUTOMATIC-0.8.7.json).

The published **Windows v0.5.28 app** passed original **RVZ → Automatic → RVZ** with a fresh patch cache and live downloads. Independent extraction reproduced the complete v0.8.7 ISO hash. Installation was verified; game playback and physical hardware were not exercised. [RVZ evidence](https://github.com/retro-trans/Tengai-Makyou-II/blob/main/docs/RVZ-0.8.7.json) · [Catalog refresh](https://github.com/retro-trans/retro-trans-tools/actions/runs/47841244916).
