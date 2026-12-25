# Translation Format Specification (AI Translator Guide)

[简体中文](翻译格式说明.md) | **English**

> **Validation scope**: `trans_validate.py` verifies format specifiers and character ranges in the data it reads, but does not diff `#`, `>`, or `=` lines against the original export baseline. Verify structural fields against your export before delivery.

## Target Files

`work/translation/` holds categorized `.txt` files (~300 entries per file). Each entry uses 4 lines plus a blank separator:

```text
# 00042 [窗口/菜单] @GA_TEXT_J.NBL/WindowText_J.bin:12
> キャンセル
< 取消

```

- `#` line: **Do not modify.** Global ID, context tag, and source location (`container:index`).
- `>` line: Japanese source text. **Do not modify.**
- `=` line (optional): Official Traditional Chinese reference from built-in multilingual data. **Do not modify or delete.** May be converted to Simplified Chinese and polished as a basis.
- `<` line: Simplified Chinese translation. **Edit only this line.** Leaving it empty falls back to Japanese in-game.

## Escape Rules

| Escape | Meaning | Handling |
|---|---|---|
| `\n` | Line break | Keep or adjust per UI box width |
| `\\` | Literal backslash | Preserve |
| `%s`, `%d`, `%05d`, etc. | Format specifier | **Preserve exact text, count, and order** |

## Hard Rules

1. **Format specifiers**: Exact count and order of `%s`/`%d`/`%f`/`%%` must match source.
2. **Character set**: Stay within GB2312 Level-1 Hanzi (3,755 common characters), Japanese kana, original atlas kanji, and common full-width punctuation (`，。！？、：；「」『』（）…—・～`). Avoid rare characters, Traditional forms, and emojis.
3. **ASCII/numeric/code strings**: Keep unchanged (e.g., `OK`, `A`, `Lv.%d`).
4. **Length guidelines**: Menu/buttons ≤ 6 Hanzi; item/skill names ≤ 10 Hanzi; dialogue ~60%–110% of source length; keep similar line counts with ≤ 20 Hanzi per line.
5. **Tone**: Crisp written style for system prompts; preserve character voice for dialogue; use full-width `！`/`？` in game text.
6. **Proper nouns**: Follow your local glossary consistently (`docs/名词规范.md` is withheld from the public repo).
7. **Blank/placeholder strings**: Keep empty entries empty; leave test strings (e.g., `あああ`) unchanged.

## Delivery & Priority

Run `python scripts/trans_validate.py work/translation` and fix all errors (exit code `0`).  
Recommended translation order:
1. `词条库_*.txt` (12,179 unique strings; covers all 245k occurrences automatically)
2. `系统与菜单_*.txt`
3. `道具与装备_*.txt` / `敌人与战斗_*.txt`
4. `任务文本_*.txt` / `剧情文本_*.txt` / `剧情事件_*.txt`
5. `角色台词_*.txt` (72 combat voice sets)
6. `其他文本_*.txt` (endings/credits/misc)

Per-file line translations override phrase-bank defaults for context-specific tuning.
