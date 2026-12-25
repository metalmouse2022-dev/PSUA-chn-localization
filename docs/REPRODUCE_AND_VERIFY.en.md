# Reproduce and Verify

[简体中文](复现与验证.md) | **English**

This page defines the boundary of the published source code and explains how to verify the project with legally obtained local game inputs. Game images, original/patched binaries, full translation files, textures, audio, fonts, and saves are not part of this repository.

## Environment

Organized on Windows x64 with Python 3.12.10. Observed package versions: Pillow 13.0.0, numpy 2.5.3, pycdlib 1.22.0, requests 2.34.2, capstone 5.0.9, pyelftools 0.33. Install only what your target scripts need: Pillow for font/image tools; Pillow + NumPy for 4-bit menu textures; pycdlib for ISO listing/extraction; requests for optional online translation; capstone (+ pyelftools) for disassembly and ELF cross-referencing.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install Pillow numpy pycdlib requests capstone pyelftools
```

That command covers optional packages used across the full local workspace (numpy and requests are only used by unpublished scripts).

## Asset-Free Check

```powershell
python -B scripts/smoke_check.py
```

Reads no game files, performs no network access, and writes no assets. Compiles Python syntax and tests PRS compression/decompression, AFS/MiniAFS rebuilding, and UTF-16LE grouped text parsing/round-tripping on small in-memory fixtures. Passing does **not** equate to full game input testing or gameplay verification.

## Local Inputs and Pipeline

The full pipeline requires a legally obtained Japanese PS2 disc image (`SLPM_666.63`, logged Data SHA1 `a0f572a27b0984f813d1f740f8453c0e8d564066`) placed in `work/original/`. Historical working directories (all git-ignored) include `work/cvm_extracted/`, `work/cvm_replace/`, and `work/translation/`.

Outline workflow:
1. Extract ISO from CHD and inspect CVM, NBL/AFS, and text containers per [Disc Structure Notes](TECH_NOTES_DISC_STRUCTURE.en.md).
2. Prepare local text exports and translation TXT files per [Translation Format Specification](TRANSLATION_FORMAT.en.md), then validate with `scripts/trans_validate.py`.
3. Inspect `scripts/trans_import.py --help` to generate replacement containers. Several modules with unverified third-party licenses are omitted—see [Provenance, Licenses, and Exclusions](PROVENANCE_AND_RELEASE.en.md).
4. `scripts/build_patched.py [output_filename]` consumes pre-built font output, CVM extracts, replacement directories, and packing tools in order: font → CVM → ISO → CHD. It does not invoke `trans_import.py`, translate text, or apply specialized UI/drop/stat patches.
5. Test builds in PCSX2 with your own BIOS across boot, menus, item/mission text, glyphs, layout, and save compatibility. Record emulator tests and real PS2 hardware tests separately.

## Code Behavior Notes

`scripts/patch_game_cheat.py` adjusts EXP, weapon grinding, and positive Meseta settlement instructions, restores native 30 FPS, and calls standalone drop-table / player-growth helpers. It does **not** implement damage multipliers, free synthesis, or 60 FPS. Earlier addresses `0x004455B4` / `0x0044561C` sat inside an entity notification delay slot where `$v0` holds an entity pointer; shifting them broke damage handling and was reverted.

`scripts/trans_validate.py` checks format specifiers and character ranges in translated lines, but does not diff against the original export baseline to guarantee untouched IDs, source strings, or ordering.

## Optional Online Translation & Local Font Dependencies

- Full local workspace script `scripts/translate_all_items.py` optionally sends text to `translate.googleapis.com`; it is excluded pending license review of its core dependency.
- Full local workspace script `scripts/patch_title_menu.py` references Windows font `C:/Windows/Fonts/msyhbd.ttc`; excluded pending GPL review of its swizzle dependency. Never commit system font files.
