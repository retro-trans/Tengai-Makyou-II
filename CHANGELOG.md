# Changelog

## 0.8.9 — 2026-12-23

- Translate Left Kabuki / Right Kabuki and all three dream-inn menus: Dream & Save, Dream Only, Save Only and Cancel. Preserve the original selection actions.
- Correct six large gaps in timed dialogue and keep the New Year phrase together in all three inn fee messages. Preserve wording, voice IDs and pause controls.
- Fix the commodity-shop money line during entry and transactions; improve table margins and fit prices through 32767 ryo.
- Translate the small battle support-counter labels: Shiro, Spirit, Oni and Birds. Preserve the original counts, multiply signs and digits.
- Make both title-menu blue backgrounds translucent so the character remains visible; retain solid text, borders and highlights.
- Audit the reported cutscene Yes/No graphic: it is already English in the current asset. Movie data is unchanged. Cold boot the updated image to load current code and assets.

Hardware-sensitive changes and validation limits are documented in docs/TESTING.md.

## 0.8.8 — 2026-12-09

- Verify live Automatic from nine source versions and actual published Windows RVZ input/output.

- Translate all three flower ingredient-selection stages, with the full five flower names and a wider native selector. Align the flower handover refusal with the normal dialogue margin.
- Translate Paradise Tour / Hell Tour / Don't Ride and preserve the original minecart course choices.
- Translate or extend five equipment refusals with complete current gear names and correct owner/recipient names; audit all 12 related curse, storage, sale, transfer and discard messages.
- Correct four Denjiro dialogue entries to he/him after checking explicit source evidence and all related references. Preserve unrelated plural pronouns and established names.

Hardware-sensitive changes and native verification limits are documented in docs/TESTING.md.

## 0.8.7 — 2026-12-07

- Verify live Automatic from eight source versions and actual published Windows RVZ input/output.

- Translate the remaining Toyama parent dialogue and repair punctuation around colored item/place names. Restore 3,773 visible exclamation marks across 2,181 ordinary/dynamic messages, add missing spaces in 17 entries, and preserve authored pauses and controls.
- Remove the obsolete party divider crossing Item rows while preserving item positions, owner/slot IDs and actions.
- Correct Gokuraku/Kinu Storage labels and translate nine field-effect messages, including Hanamichi use and expiry. Preserve original Golden Bug breeding and inventory gameplay.
- Translate both flower-mixing menus to Add Flowers / Choose Mix / Goodbye, retaining their native choice branches. Audit 23 Resurrection Pill entries, keep the full name together in both reported dialogues, and normalize Etchu across 22 dialogue entries plus its Province label.

Hardware-sensitive changes and native verification limits are documented in docs/TESTING.md.

## 0.8.6 — 2026-11-27

- Verify live Automatic from seven source versions and actual published Windows RVZ input/output.

- Translate the Tengai Movie Gallery heading and fix the selector pitch. Audit all 97 complete English titles, scrolling, paging, locked entries, thumbnails and movie IDs; preserve movie order and unlock data.
- Repair both event item-handover display paths: translate the copied question and remove overlays crossing item rows. Audit all 125 items in both categories and party variants.
- Translate the main Settings default-controls question, Front/Profile choices, and all six rude-shop Endure/Run Away/Attack lists, preserving original selection branches.
- Translate the separate battle remaining-enemies producer and clear stale text. Extend full English Scroll names and consistent two-column geometry to alternate event constructors and redraws, covering all 69 names and seven NPC headings.

Hardware-sensitive changes and native verification limits are documented in docs/TESTING.md.

## 0.8.5 — 2026-11-17

- Verify live Automatic from six source versions and actual published Windows RVZ input/output.

- Translate all 16 complete newspaper articles and three seller messages, including the article embedded in the purchase dialogue. Preserve headlines, prices, unlock conditions and article order.
- Fix extra blank dialogue boxes across 1,981 messages. Audit all 9,726 installed ordinary and dynamic messages; remove 2,711 duplicate generated page stops while preserving authored text, timing and voice controls. Apply the repair to future compilation and reflow.
- Translate the event item handover question and remove the divider and eligibility text that covered item rows. Check all 125 item highlights and party variants.
- Translate all four controller layouts, their button legends, movement/camera labels, instructions and confirmation messages. Fix heading positioning and preserve native button mappings and preset persistence.

Hardware-sensitive changes and native verification limits are documented in docs/TESTING.md.

## 0.8.4 — 2026-11-16

- Verify live Automatic from five source versions and the published Windows RVZ input/output workflow.

- Fix Yamainu Helmet and all 13 equipment names in the later name bank, including treasure notices, battle rewards and equipped labels.
- Translate all 17 province destinations in both display tables and widen all three province-picker paths. Correct related item-use and self/recipient messages.
- Translate equipment curse discovery/removal notices and the missing titles across all 14 shop entries.
- Complete the field-item message audit: translate the missed use, reaction, novelty and fallback messages, preserving original item effects and full approved names.
- Translate the remaining Scroll restriction/status warnings, Lottery actions and prizes, merchant apology, Kyoto and province-qualified Ninja Village save labels.
- Separate all 16 complete newspaper headlines and prices, improve selection geometry and translate its money display.
- Translate both engraved-ticket messages and all three information-broker offers; check the related buy/sell tips and payment/refusal variants.
- Fix scrambled Commodity Exchange names and headings, all current/high/low price cells, skipped prompts, recipient names/free-slot counts and overlapping Japanese/English money displays. Preserve native prices, capacities and transactions.
- Use public release versions for new builds and current documentation. Existing evidence retains its historical filenames for traceability.

Hardware-sensitive changes and validation limits are recorded in docs/TESTING.md.

## 0.8.3 — 2026-11-13

- Live Automatic from four source versions and the published Windows v0.5.23 RVZ workflow pass complete output verification.

- Add an English A-Z password keyboard for both puzzles, with Space, Delete, Left, Right and Done. Support 20 characters and accept answers regardless of capitalization or spaces. Translate all ten prompt variants and check the corresponding clues.
- Translate the full-party reward refusal and its shared Yes label, plus all battle ally-target names and field recipient names/free-slot counts.
- Complete and widen the travel destination picker for full English names. Translate related travel, wind, escape and location-refusal messages.
- Correct recurring dialogue gaps around highlighted names and other reported prose, and translate the reported grandmother and ninja conversations.
- Keep both lines of equipment descriptions above the shop border and check long descriptions, scrolling, purchases, sales and reopening.
- Add subtitles to the orchid finishing clips and Kikugoro's retreat voice.

Hardware-sensitive code, buffer and allocation changes and verification limits are recorded in docs/TESTING.md.

## 0.8.2 — 2026-11-07

- Live Automatic from original/English0.8.0/English0.8.1 and unchanged published Windows0.5.21 actual RVZ input/output pass complete hashes and source preservation. Scoped catalog refresh succeeds; old assets/identities retained.

- Remove wide spaces around colored names and rewrap the reported festival, inn, castle and village conversations, including Hermit Kasaiwa's castle explanation. Preserve wording, names, colors and original page turns.
- Translate the shared field item-use action and actor/recipient names, including the Kanro Pill mouth action and nested healing result. Translate related no-effect actions, the Ear Pick of Love action, grip-only and smelly-hands outcomes.
- Translate one-, two- and three-item postbattle reward messages with English item/equipment names. Resize a smaller reused battle result window before parsing the longer English text.
- Package exact tested internal0.1.2552; retain the healing freeze fix, opening subtitles and earlier improvements. Original movies/audio/font are unchanged. Provide original-source and exact English0.8.1 upgrade patches for Automatic and Apply xdelta.
- Hardware-sensitive: +1576 immutable executable bytes within the existing reservation (160 spare); reused battle-result backing can add2952 live bytes. MAP compression/FST offsets changed without decoded-room growth. Native tests are not physical-hardware validation; no new Dolphin/natural-scene/Card/full-playthrough claim. Detailed evidence and limits in docs/TESTING.md.

## 0.8.1 — 2026-11-07

- Live Automatic original/English 0.8.0 routes and the unchanged public Windows 0.5.21 EXE with actual RVZ input/output pass complete hashes; historical catalog identities and old release assets retained.

- Fix the native field Item nested-English healing-message freeze reported with Buckwheat Dumpling. Reserve 64x3 in the real producer; HP/RNG/item consumption and visual frame unchanged.72 native cases/12 repeated cycles, Store/reopen and captured pressure checks pass; exact reported lakeside save not replayed.
- Add three missing opening cues before Mother's Manjimaru line. Keep all 658 existing cues and original movie/audio bytes.661 records/2360 native boundary checks/45 additional cases and muted actual opening/return pass.
- Package exact internal 0.1.2518 without further game-byte changes, with original-source and English 0.8.0 upgrade patches for Retro Trans Tools Automatic/Apply xdelta, including Windows 0.5.21 RVZ conversion.
- Hardware-sensitive: +2952 live Item-message bytes; +232 immutable DOL bytes within existing reservation. Scene 1060704, general heap 4718592, private padding 1736; no physical-hardware/Card validation. Warning-ending source uncertainty and inherited risks are explicit in testing notes.

## 0.8.0 published RVZ tools link — 2026-11-06

- Link the published Retro Trans Tools 0.5.21 Windows release and update RVZ installation instructions, requirements and older-client guidance. Retain ISO-based patch identities and verification.
- Documentation only; no game or release-asset bytes changed. Conversion checks do not establish gameplay or physical-console compatibility.

## 0.8.0 RVZ installation notes — 2026-11-06

- Document direct RVZ input and verified RVZ/ISO output in the local Retro Trans Tools 0.5.21 Windows test build. Explain extraction consent, retained original/extracted ISO, and complete ISO verification; publish the existing conversion-test evidence.
- Distinguish the unpublished test build from public 0.5.20, which still needs RVZ-to-ISO conversion in Dolphin before patching. ISO hashes identify the disc independently of RVZ compression settings.
- Documentation only; release assets, catalog identities and game bytes are unchanged. Conversion verification does not establish gameplay or physical GameCube compatibility.

## 0.8.0 party-control wording correction — 2026-11-06

- Clarify that manual/automatic party control already exists in the original game. Our change only improves the English Direct Control / AI Control labels and text layout; no party-control logic was added. Correct the release introduction, feature list and README.
- Documentation only; published patch and catalog identities remain unchanged.

## 0.8.0 release-note revision — 2026-11-06

- Reorganize the public release notes using SRW-Z's release-note structure: Apply, What's Included, validation, downloads/source, and acknowledgements.
- Highlight the added English-focused UI/navigation improvements and Options → Random Encounters (None / Less / Default / More), alongside clearer labels for existing manual/automatic party control. Add the same two features to the repository README.
- Documentation only. Published patch bytes, manifests, checksums, catalog identities and game behavior remain unchanged.

## 0.8.0 — 2026-11-06

First public release in this repository, packaging internal test build 0.1.2503 (delivery checkpoint 0.1.2506). Game bytes are unchanged from that checkpoint.

- Publish a full patch from the exact original Japanese GameCube ISO, with a Retro Trans Tools Automatic manifest, central game registration, checksums, and verified round-trip report.
- Retain the English translation, normal Balsamiq font, eight English castle banners, and original opening movies.
- Retain unified Arts labels, Direct Control / AI Control, clearer Scroll action labels, selected-user highlighting, corrected Back / Give / Exchange navigation, raised shop metadata, and full shop character names.
- Battle Item help uses the reviewed English description bank. Field-use refusal messages resolve the full English Scroll or Art name; all 69 Scroll and 32 named Art variants passed native checks.
- Live published 0.5.20 Automatic backend passed catalog refresh, all three routes, empty-cache download, exact full-ISO output, already-current recognition and overwrite refusal. Existing catalog identities stayed unchanged; no GUI or gameplay validation claimed.
- This public packaging step changes no runtime code, asset, memory reservation, or game behavior.

Hardware-sensitive changes inherited from the internal builds include executable hooks and expansion, proportional font rendering, dynamic text buffers, menu state changes, subtitle timing, and compressed castle-title image replacements. The latest internal change appended 652 executable bytes and reserved 2,560 more bytes, reducing scene capacity to 1,060,704 bytes. Native ownership/ABI/guard checks and captured allocation-pressure models passed; real GPU/cache behavior, controller timing, physical-console execution, natural scene transitions and actual memory-card write/restart/reload remain unverified. See [test notes](docs/TESTING.md).
