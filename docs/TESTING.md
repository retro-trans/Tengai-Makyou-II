# Testing and limitations — v0.8.9

This promotes the exact tested 0.8.9 reports image without changing game bytes. Silent native checks cover all new and retained choices and branches, all support-counter categories, complete fast/slow dialogue pages and original voice controls, all 12 commodity Buy/Sell flows, funds updates, confirmations, Back, General Store entry and reopen. Eight native-layout/decoded views were inspected; their panels are schematic, not emulator screenshots. Final ordinary Dolphin cold boot reached the title menu and its translucent panels were visually inspected. Translation remains in progress.

Physical GameCube play, memory-card IO, a full playthrough, natural access to the newly reported NPC/shop/battle/cutscene scenes and voice playback remain untested. HD font testing remains deferred. Native and Dolphin passes are not real-hardware validation. Full provenance, risks and inherited limits are in [TESTING.md](https://github.com/retro-trans/Tengai-Makyou-II/blob/main/docs/TESTING.md).

Live **Retro Trans Tools 0.5.29 Automatic** passed from the original and all nine earlier public English versions (v0.8.0–v0.8.8). Fresh catalog and patch downloads produced the exact v0.8.9 ISO, recognized it as current, preserved inputs and rejected overwrites. Latest, explicit-version and Next version only plans were checked. The actual published Windows app passed original and v0.8.8 ISO → ISO and RVZ → RVZ with fresh patch caches and independent full ISO verification. Installation was tested; this is not gameplay or physical-hardware validation. [Automatic evidence](https://github.com/retro-trans/Tengai-Makyou-II/blob/main/docs/AUTOMATIC-0.8.9.json) · [Windows ISO/RVZ evidence](https://github.com/retro-trans/Tengai-Makyou-II/blob/main/docs/WINDOWS-0.8.9.json) · [Catalog refresh](https://github.com/retro-trans/retro-trans-tools/actions/runs/51239370607).

## Reported-screen coverage

| Screenshot | Installed change / verification |
|---|---|
|1|Left Kabuki / Right Kabuki; original two branches and Back preserved.|
|2|Normal English word space at the timed Kabuki pause; same voice ID/speed/pause controls. Audit80 timed full-width-space rows; fix6 interior gaps, retain trailing pauses and decorative indents.|
|3|Dream & Save / Dream Only / Save Only / Cancel, all16px and aligned with native rows. All3 inn variants checked, including Confirm/Back. Three fee prompts keep the full New Year phrase together.|
|4–5|Native money refresh sits below the header on entry and transactions. Seven original producers plus the English prompt redraw audited; five y+100 paths now match y+123. Commodity cells have24px left margin; last column shifts12px left so32767ryo fits the right margin. Mugi Grain remains the approved glossary term.|
|6–7|The two reports show the same baked Yes/No family. The current ISO already contains English bitmap28 in Movie/23_beni1_gc.iwf. Audit90 IWF files/2055 bitmap headers: one matching336x44 strip, English. Current native decoder/full wrapper and timeline pass; media bytes unchanged. No fresh natural cutscene GPU/input playback is claimed.|
|8|All4 support-counter sprite labels: Shiro / Spirit (shikigami) / Oni (three-oni summon) / Birds. Check all5 native kinds (fifth has no caption), value edges and combined categories. Exact native multiply/digits/counter state retained; temporary source packet x restored.|
|9|Both title-menu blue interiors retain160/255 opacity. Final ISO cold boots to the title in silent Dolphin with ordinary Start inputs; actual capture retained.|

All related old17 choice records copied byte-exact into the active23-record
table. Exact native caller/NUL and complete-row matching remain. Original
choice IDs/order/highlights/backing/branches, recipe/minecart/equipment paths
are retained and tested. Captions use normal14–16px Balsamiq; choices16px.
The font, atlases, original asset sizes and all media are byte-exact.

Native verification includes new and retained selectors/branches, all support
categories and no collisions, all12 commodity goods/quantity Buy/Sell flows,
funds changes, confirmation/Back, real General Store entry/reopen, maximum
price cells, complete fast/slow FIELD pages, original voice/audio control IDs,
all other9641 ordinary rows and87 typed payloads, caller operands, native CNS,
and scene allocation pressure. Peripheral GPU/audio and paired-single endpoints
are modeled where documented. Eight layout/decoded proofs were inspected;
their panels are schematic, explicitly not emulator screenshots. Only the
final title cold boot is new ordinary Dolphin gameplay evidence this turn.


## Hardware-sensitive changes and limits


DOL grows4160 bytes relative to title-only0.8.9 (4256 versus public0.8.8).
Active choice records relocate; parser/GPU veneers and market instructions
change; dead17-record bodies are reused only after both consumers move.
Live string/span tails remain. Two raw-data coincidences are explicitly
classified: an existing English literal branch pattern and an unchanged
original64-byte resource span. Strict inverses and all native scopes pass.
New record/caption data reserves4096 more private bytes; scene heap becomes
1023840, with984 private bytes left. No font/texture/heap-structure expansion.
Native measured pressure leaves330752 bytes; subtract the maximum704-byte
new room growth conservatively:330048. This is a modeled captured-allocation
budget with256KiB reserve, not a natural runtime high-water measurement.

Nine appended packed FIELD pools grow9 decoded rooms by2816 total, maximum704.
Incremental CNS preserves original runs; all unchanged sibling streams,87
typed payloads, descriptor integrity and other ordinary rows are verified.
MAP grows2848 packed bytes. All offsets stay fixed. Reused unallocated MAP
tail bytes are identified exactly:2592 from retained0.8.5-paging MAP and256
from historical0.1.2651/market MAP (pre-public checkpoint provenance only).
Both source files are hash-pinned. DOL growth uses verified zero padding.
All bytes outside declared DOL/MAP/header/FST edits remain exact prior test.

Risks include record scope/ABI, scene-memory headroom, packed stream loading
and actual GPU behavior on a physical console. Native/Dolphin tests are not
real-hardware validation. No physical hardware or memory-card write/reload;
no fresh natural Kabuki/inn/shop/support/cutscene access or voice playback.
Inherited HD/transition/card limits remain. Test with a cold boot of this ISO;
old emulator states can retain older code/assets.


Earlier evidence remains in [v0.8.8 testing notes](https://github.com/retro-trans/Tengai-Makyou-II/blob/v0.8.8/docs/TESTING.md). It is retained evidence, not a new playthrough or hardware validation.
