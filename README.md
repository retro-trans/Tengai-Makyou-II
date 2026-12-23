# Tengai Makyou II: Manji Maru — English patch

**[Download v0.8.9](https://github.com/retro-trans/Tengai-Makyou-II/releases/tag/v0.8.9)** · [Changes](CHANGELOG.md) · [Testing notes](docs/TESTING.md)

English translation of **Tengai Makyou II: Manji Maru** for **Nintendo GameCube**, Japanese disc **GT2J18, revision 0**. This update fixes reported choices, spacing, shop layouts and support captions, and adds translucent title backgrounds. **Translation remains in progress.**

### Apply

Use the current [Retro Trans Tools Windows release](https://github.com/retro-trans/retro-trans-tools/releases/latest). Open **Automatic → Refresh catalog**, select your original Japanese or published English image, choose **0.8.9 / Latest**, choose a new output and patch. Keep verification enabled.

| Platform | Edition or DLC | Required input | Patch |
| --- | --- | --- | --- |
| GameCube | Japan, GT2J18 revision 0 | Original Japanese ISO | `Tengai-Makyou-II-English-v0.8.9.xdelta` |
| GameCube | Japan, GT2J18 revision 0 | Exact public English v0.8.8 ISO | `Tengai-Makyou-II-English-v0.8.8-to-v0.8.9.xdelta` |

Compatible **RVZ input and output** is supported on Windows. Allow extraction and choose ISO or RVZ output. Patches verify the expanded ISO identity. Earlier public English versions use Automatic's existing upgrade chain. This project currently supports one GameCube edition; no PS2 port or DLC patch is included.

For manual patching, select the required ISO and matching patch in **Apply xdelta**, choose a new output and keep verification enabled. Command-line example:

```powershell
xdelta3 -d -s original.iso Tengai-Makyou-II-English-v0.8.9.xdelta English-v0.8.9.iso
```

Check `SHA256SUMS.txt` and the image identities below. **Cold boot the updated image and load an in-game save**; emulator states can restore old code and text. Inventory and save formats are preserved, but no new memory-card write/restart/reload test was performed.

All expanded images have **1,459,978,240 bytes**.

| Image | SHA-256 |
| --- | --- |
| Original Japanese ISO | `0f6840aebaa0cc5ed71ffbef6692037f6a3292d88ae8d338626f96b58bafe470` |
| Public English v0.8.8 upgrade source | `b71d5d9c2e5b438a5482c988718efc663fd7b05ecffe5d9b0281b03be27f140f` |
| English v0.8.9 ISO | `0a8df08b1e72aa0590d559c08e61eb097f82dfbfd756dcfd7eaf13625893cfcd` |

### What changed since v0.8.8

- Translate Left Kabuki / Right Kabuki and all three dream-inn menus: Dream & Save, Dream Only, Save Only and Cancel. Preserve the original selection actions.
- Correct six large gaps in timed dialogue and keep the New Year phrase together in all three inn fee messages. Preserve wording, voice IDs and pause controls.
- Fix the commodity-shop money line during entry and transactions; improve table margins and fit prices through 32767 ryo.
- Translate the small battle support-counter labels: Shiro, Spirit, Oni and Birds. Preserve the original counts, multiply signs and digits.
- Make both title-menu blue backgrounds translucent so the character remains visible; retain solid text, borders and highlights.
- Audit the reported cutscene Yes/No graphic: it is already English in the current asset. Movie data is unchanged. Cold boot the updated image to load current code and assets.

### Validation and testing status

This promotes the exact tested 0.8.9 reports image without changing game bytes. Silent native checks cover all new and retained choices and branches, all support-counter categories, complete fast/slow dialogue pages and original voice controls, all 12 commodity Buy/Sell flows, funds updates, confirmations, Back, General Store entry and reopen. Eight native-layout/decoded views were inspected; their panels are schematic, not emulator screenshots. Final ordinary Dolphin cold boot reached the title menu and its translucent panels were visually inspected. Translation remains in progress.

Physical GameCube play, memory-card IO, a full playthrough, natural access to the newly reported NPC/shop/battle/cutscene scenes and voice playback remain untested. HD font testing remains deferred. Native and Dolphin passes are not real-hardware validation. Full provenance, risks and inherited limits are in [TESTING.md](https://github.com/retro-trans/Tengai-Makyou-II/blob/main/docs/TESTING.md).

Live **Retro Trans Tools 0.5.29 Automatic** passed from the original and all nine earlier public English versions (v0.8.0–v0.8.8). Fresh catalog and patch downloads produced the exact v0.8.9 ISO, recognized it as current, preserved inputs and rejected overwrites. Latest, explicit-version and Next version only plans were checked. The actual published Windows app passed original and v0.8.8 ISO → ISO and RVZ → RVZ with fresh patch caches and independent full ISO verification. Installation was tested; this is not gameplay or physical-hardware validation. [Automatic evidence](https://github.com/retro-trans/Tengai-Makyou-II/blob/main/docs/AUTOMATIC-0.8.9.json) · [Windows ISO/RVZ evidence](https://github.com/retro-trans/Tengai-Makyou-II/blob/main/docs/WINDOWS-0.8.9.json) · [Catalog refresh](https://github.com/retro-trans/retro-trans-tools/actions/runs/51239370607).

### Translation and acknowledgements

Maintained by **binhlt0402 / retro-trans**. Translation is LLM-assisted with a shared glossary, accuracy review, editorial review and proofreading. English font: **Balsamiq Sans Regular**, under the included SIL Open Font License. Original game, characters, artwork and media belong to their respective rights holders. This is an unofficial fan translation, distributed as patches only; no game image is included.

Report bugs on [GitHub Issues](https://github.com/retro-trans/Tengai-Makyou-II/issues) or join the [Discord community](https://discord.gg/nZBZfTDfCP). Share feedback with your version, location, reproduction steps and screenshots.
