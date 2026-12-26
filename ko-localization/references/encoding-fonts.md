# Encodings, fonts, glyphs, and line breaking

> Titles in parentheses come from Japanese localization work. Japanese and Korean share the hard parts (double-byte text through single-byte code, thousands of glyphs, small DOS fonts), so the engine lessons carry over almost unchanged. Sourced facts are in [korean-notes.md](korean-notes.md).

## Character set to support
- **Modern Hangul is 11,172 precomposed syllables** (U+AC00–U+D7A3). A real translation uses far fewer: build the set from the whole translation, including strings that live in the exe, and fail the build on any character outside the planned set (LEGO SW was missing one character).
- **KS X 1001 / EUC-KR has only 2,350 of them.** Common gaps include 똠 쌰 햏 뷁 펲 샾 쬬 뢔 쎼 쓔 잌 숖 믜, which show up in transliterated names, slang and onomatopoeia. If the text path is limited to KS X 1001:
  1. Prefer giving the game a CP949 or Unicode path (the glyph table is yours anyway when you supply the font).
  2. Otherwise check every syllable at build time and rephrase or re-transliterate around missing ones (record the choice in the glossary).
  3. Do not rely on KS X 1001's 8-byte jamo sequences; games do not render them. Python's `euc_kr` codec emits them silently, so encode with an explicit check (or `cp949` and a range test).
- **Hanja** are rarely needed in game text; Microsoft's guide prefers plain Korean words over hard Sino-Korean ones. Plan none unless the style sheet calls for them (e.g. a title or a seal).
- **Symbols:** “ ” ‘ ’, … (single character), · (middle dot, used in lists and names), ~ (ranges, playful endings). Latin letters and digits stay half-width.

## Choosing an encoding
- **UTF-8 / UTF-16 engines** (Unity, Unreal, Infinity EE, Electron, most modern code): the encoding is solved; only glyphs may be missing (FoT, Enforcer, SpellForce used the engine's UTF-16).
- **If the game already speaks a Korean code page, keep it.** Games built for Korean Windows use CP949 (the same rule as keeping SJIS in Hexplore and Darkest Hour).
- **Default for a custom path: EUC-KR-style bytes, both 0xA1 or higher.** They never collide with ASCII control symbols (~ @ % ^ etc.) (EUC-JP served the same role in Dungeon Lords, HoMM3, Arcanum, IVAN, fheroes2, LoL). Since you supply the glyphs, the 94×94 space can carry any syllables you assign, not only the KS X 1001 set: map them through a frozen table.
- **CP949 trail bytes can be ASCII letters** (0x41–0x5A, 0x61–0x7A). Byte-level `toupper`, `isalpha`, keyword searches and `strchr('a')` all misfire on the extended syllables. **Johab trail bytes include 0x5C**, so path code and escape handling break, as with SJIS. Avoid both for custom paths unless the game was written for them.
- **Custom encodings built around a game's constraints** (all from the Japanese patches; the same tricks fit Korean):
  - lead 0x80-0xBF / trail 0xC0-0xFE (Al-Qadim, HoMM2), excluding control codes and special glyphs.
  - lead 0x80-0x9F / trail 0xA0-0xFF, excluding 0xE1 (UFO).
  - lead 0x01-0x1F / trail 0x21-0x7F (DragonStrike); Stronghold used lead 0x02-0x1F minus 09/0a/0d/1a/1b.
  - Single-byte dynamic codes 0x80-0xFF with a 128-entry LRU, glyphs written into the slots (Gold Box, Krynn); reused strings must be reassigned and their LRU stamps refreshed right before drawing (Dark Sun 1).
  - Only the most frequent syllables single-byte (MM2: 87, Stronghold: 128), or a ring that assigns only the syllables on screen (Wasteland: 96 slots). Take the frequencies from your own translation; particles and verb endings repeat constantly, so a small static set can cover much of the text.
  - For data that only passes 7-bit, lowercase a-z as lead bytes and no lowercase in the translation (WotL). If only ASCII passes, self-synchronizing 6-bit symbols (UA).
  - In a Unicode engine with towupper, map into a range it leaves alone (SpellForce used 0x4E00 + an index), or the Private Use Area (Grimoire, Darkest Hour's F0xx).
- **Freeze glyph codes in a file (codes.json).** If codes change on every rebuild, names stored in saves turn into garbage (BaA, Apocalypse).

## Places where the game's own text handling breaks things (search for all of them)
- **Uppercasing**: toupper, CharUpperBuff, `add/sub 0x20`, Latin-1 conversion corrupt lead bytes, and with CP949 also trail bytes in 0x61–0x7A (HoMM1/2, Darkest Hour, ToEE, Apocalypse, Dungeon Lords). Scan the whole code and NOP the offending spots.
- **Signed reads**: `movsx`, signed isalnum, `cbw` make 0x80 and above negative. Change to movzx or route every site through a callback (Menzoberranzan: 11 sites; HoMM4; Krynn).
- **MultiByteToWideChar(CP_ACP)** and A-family APIs depend on the player's system code page: they work on Korean Windows (949) and break elsewhere or with the UTF-8 beta option. Pass the code page explicitly (Divine Divinity, ToEE used 28591/20932 for their encodings; use 949 or your own table).
- **wcstombs under the C locale**: non-ASCII text becomes empty or "(null)" (FoT, SpellForce).
- **Control codes**
  - 0x1F discarded the next byte, dropping the lead byte (MOO2).
  - Writing 0xFF as `{c0}` during extraction wiped out NPC action codes (Ultima V).
  - `%` is read as a format string (UA); `^` is the hotkey marker (Spelljammer, UA).
- **Collisions with symbols used for other purposes**: rune codes decoded as lead bytes (Ultima V); a frame tile mistaken for ■ (Ultima II).
- **Characters missing from the code page**: a full-width minus was missing in EUC-JP (HoMM3), × in cp932 (SpellForce 2). For Korean, the 8,822 syllables outside KS X 1001 are the big case.
- **Shadow drawn several times**: keep the lead-byte state past the trail byte (MOO2).
- **Strings cut byte by byte**: `%s-%c`, class[0]+'/', the first 3-4 bytes of a name, `%c%c%c%c`, strncpy. Force the first character single-byte or pad with spaces, and guard with build-time asserts (MM2, MM3, Stronghold's FORCE1). A Korean name's first syllable is two bytes in any DBCS and three in UTF-8.
- **Length limits in bytes**: a name field of 8 bytes holds 4 syllables in a DBCS but only 2 in UTF-8. Count in the encoding the game stores.

## Supplying glyphs
- **The standard DOS approach**: skip the lead byte; on the trail byte, write the glyph into a one-character font slot (0x7F/0xFF etc.) and let the game draw it (Al-Qadim, Collection 3, Krynn), or the DLL draws it and makes the game skip the byte (Spelljammer, HoMM2, UFO).
- **A fake one-glyph font or a Mode X sprite** (Collection 3).
- **Build glyphs in the game's own format so its renderer adds color and shadow** (HoMM4, Divine Divinity's shadow font). For the text color, draw an "H" once and read the pixels back (Interceptor).
- **Composing syllables from jamo**: Hangul can be drawn from pieces (initial, medial, final), and DOS-era Hangul drivers are commonly described as doing this with several shape variants per jamo (unverified here). It saves glyph slots on tiny fonts but looks worse than whole-syllable glyphs; prefer full syllables rendered from an OFL font, and compose only when memory or slots force it. Composition needs at least position-dependent variants (initial beside a vertical vowel vs above a horizontal one, with or without a final).
- **Atlases**
  - Add glyphs per texture and recompute the UVs of the original glyphs (SpellForce). Enlarge the font page (Dragonshard's A8L8), merge pages at runtime (Enforcer), composite into an existing font (Elite's DefineFont3).
  - Enlarging the font file overflowed a fixed buffer; swap the font in the setup function instead. Fill unused cells with space records; zero-width records broke loading (Demon Stone).
  - **GL**: a cache per context, a dedicated texture-name range from 0x7f000000, width checks and regeneration; no glPixelTransfer (KOTOR).
  - Budget: a game translation uses far fewer than 11,172 distinct syllables; count them from the translation. Generate glyphs on demand when the set is open-ended (fheroes2) or players can edit the text (then include all 11,172, as Darkest Hour included every cp932 character).
- **Load OS fonts at runtime** to avoid shipping a font: TMP's CreateFontAsset (W3), CreateDynamicFontFromOSFont (Fallout Shelter).
- **Check every font file for every syllable used.** Noto Serif JP lacked two characters the translation used, filled from another OFL font (Arcanum, HoMM4); pixel fonts often cover only part of the syllable block.
- **When the game's font lacks a glyph it may fall back to English**; provide a path that can draw Korean even in small fonts (Grimoire).

## Fonts to use (free licences only; verify each licence file)
- **High-resolution atlases and images**: Noto Sans KR / Noto Serif KR (OFL), Nanum Gothic / Nanum Myeongjo (OFL), IBM Plex Sans KR (OFL), Pretendard (OFL), Spoqa Han Sans (OFL); D2Coding (OFL) for monospace.
- **Pixel sizes**: Galmuri is OFL, but its README says some glyphs follow the Nintendo DS system font design, so do not ship it without checking that provenance (the 8 px Galmuri7 also covers only 4,358 syllables); Neo둥근모 / NeoDunggeunmo (OFL; based on a DOS-era 16 px bitmap design), GNU Unifont (OFL; 16 px, full coverage).
- **Do not use** Gulim, Batang, Dotum, Malgun Gothic or other fonts bundled with Windows or office software in anything you distribute.
- **Choosing a size**: Hangul needs a full em box. At 8 px, complex syllables (닭, 읽, 뷁) are hard to read; check them on screen and prefer the hi-res overlay or a bigger line height when they blur. Add padding around punctuation (Hexplore, HoMM3).

## High-resolution overlay (DOSBox)
- Have the game draw at 8px and record glyph positions. In GFX_EndUpdate / RENDER_EndUpdate, overdraw 12/14/16px glyphs onto the scaled output (Drakkhen, Arena, MOO1). This matters more for Korean than for Latin scripts: an 8px Hangul glyph is barely legible.
- Support every scaler (normal/hq/sai/tv/scan, 2x/3x) and aspect correction; take the row mapping from Scaler_Aspect (Drakkhen).
- Read scalerSourceCache (320-wide, 8-bit); reading output-side VRAM dropped the game to 16 fps (MOO1).
- On screens that reuse buffers, search the screen every frame and paint over the matches (Arena's QScan).
- Judge stroke thickness on an enlarged image, not a downscaled one.

## Advance widths
- **EE engines advance by ink width.** Fixed-pitch full-width fonts leave gaps; use a proportional version (IWDEE).
- **LEGO ft2 adds letter spacing**; set the advance to the ink width.
- **Scaleform places the baseline at the hhea ascent**; adjust Noto's ascent/descent or the bottom of the syllables is clipped (HoMM6).
- **Give trail bytes zero width** or skip them in width calculation; lead bytes return width 0.
- **When only inline widths exist**: make bytes 0x80 and up measure as half a full-width character (HoMM1's sprite 5Fh).
- Hangul syllables are all one advance in most Korean fonts; Latin and digits are narrower. Measure in pixels, not characters.

## Line breaking
- **Decide per title: break at spaces (keep-all) or at any syllable.** Both are accepted in Korean (W3C CSS and KLREQ). Breaking only at spaces keeps words whole; per-syllable breaking fills lines evenly and suits narrow boxes. Write the choice in the style sheet.
- **Korean has spaces between words (띄어쓰기).** A game whose wrap breaks only at spaces therefore works unchanged with keep-all style, with no inserted break spaces (the Japanese patches needed separator spaces; Spelljammer, UFO, Interceptor, Enforcer, Eschalon 2). Make sure the wrap measures double-byte characters correctly.
- **Correct spacing is part of the translation**, and LLMs get it wrong (attached dependent nouns: 할 수 있다, not 할수있다; compounds without a space: 작은아버지). With keep-all wrapping, a missing space makes an over-long unbreakable word that overflows.
- **When replacing wrap itself**: break at spaces; if one word is longer than the line, fall back to breaking between syllables. Never break before . , ! ? ) ] … or a closing quote, or after an opening bracket or quote; do not split runs of digits or "…" (KLREQ). Forbid a lone last syllable on the next line where possible (Krynn, HoMM2, fheroes2, SpellForce 2, Demon Stone used the same structure for Japanese).
- **Two wrap functions**: fix the one that measures the box too, or the last line is cut (Al-Qadim).
- **Changing the line height**: fix downstream layout (button y positions) (EoB1).
- **EE engines**: half-width space + line break + long CJK text dropped sentences in Japanese; test long Korean paragraphs there (BGEE, IWDEE).
- **Auto-wrap stops** if the string contains `\r\n` (LEGO). **NGUI's WrapText**: replace it and insert '\n' to satisfy keepCharCount (Fallout Shelter).
- **Bytes vs characters**: wraps that count bytes break UTF-8 lines early (3 bytes per syllable) and can split a character; patch the count or measure in pixels.
- **Overflow**: shrink the em size until the text fits, and clip so nothing vanishes outside the window (Arcanum).
- **String concatenation**: "%s %s %s" assumes English word order and no particles; reorder and remove spaces where Korean writes none (Beyond Divinity, Divine Divinity, SpellForce 2; translation.md).

## Text length
- Korean usually needs fewer characters than English but each syllable is a full-width glyph, so pixel width ends up in the same range; short labels can be shorter, explanations longer. Netflix allows 16 Korean characters per subtitle line where Latin-script guides allow 42. Measure every string against its box in pixels (texttest.py) instead of assuming either way.
- Abbreviation is rare in Korean UI; shorten by rephrasing (공격력 → 공격) or by dropping particles in labels.

## Numbers, dates
- **Only if the engine formats them itself; otherwise leave the game's output alone.**
- 1,234.5 (same separators as English); 50%; ₩1,234. Dates y. M. d. (2026. 12. 5.) or 2026년 12월 5일; times 오후 6:30 or 18:30.
- Counters follow the number without a space: 3개, 10골드, 5턴, 2레벨/레벨 2 (pick one), 3회. A bare "%d" before a noun often needs a counter in Korean.
- Large amounts may be written with 만/억 (1.2만) in tight UI; decide once in the style sheet.

## Wrap tables, paragraph marks, glyph order and code pages
- **Break-space insertion can overflow the game's word or line table.** The crash came several screens later, in a confirmation dialog, so the cause looked unrelated. Break the lines yourself and insert `\n` instead. Pass calls that only measure text (zero-width boxes) through unchanged. An exception handler in the test build that logs the address and the return addresses on the stack led to the caller (Sacred).
- **Paragraph and line marks (`*`, `<pb>`, `<cr>`) are often read as words.** The source always has a space before them. Without it, the last word before the mark was thrown away. Put a break space before the mark and read the end of each paragraph at full size (Eschalon).
- **Some games cut lines by the byte length of the original string.** If the replacement is shorter, its end disappears. Pad with U+200B to the original length (Democracy 3).
- **Decisions based on text length change with the language.** A narration over 600 characters opened a large window; the shorter translation went to the message line instead. Scale the count (Eschalon: Book I).
- **Text aligned with spaces** needs its padding recomputed after translation, and tokens such as `<2>` must not be split at a line end (Gothic 3).
- **A character that touches the right edge of the box may be dropped by the renderer.** Wrap 1-2 pixels earlier (X3).
- **Never reorder glyphs after release; append only.** Saves may store text as positions in the font atlas, or as your custom codes (Silent Storm, X: Beyond the Frontier). Keep the order in a file and feed it to the font builder.
- **A hard-coded code page garbles typed names.** One game always converted with 1250; replacing it with the system code page for calls from the exe fixed save names (Port Royale 2).
- **Dialog controls choose the code page from the font's character set.** Edit and combo boxes were garbled while labels and buttons looked right; send a font with the right charset (WM_SETFONT) before setting the text (X2).
- **Translated default names become file names.** Save, list, load, overwrite and delete with the default name on a system whose code page is a double-byte one. Hook the A-series file functions, and check `_splitpath` and `_fullpath` in the CRT: a lead byte can swallow the `.` (SpellForce 2).
- **Thin strokes fade when they fall between two pixels.** Render at 4x, try quarter-pixel shifts, and keep the sharpest result; leave a 1-pixel border around each glyph (Gothic II).
- **Switch off synthetic italics** for scripts that have none; they left stray marks (Gothic 3).
- **Line height**: a font with large ascent and descent makes message boxes too tall. Reducing the metrics to about 1.2 em fixed it (Sacred).
- **Selection shown by background colour**: if you draw text yourself, check GetBkMode and fill the band, or the selected line looks like the others (The Longest Journey).
- **High-resolution overlay**: record when each glyph was drawn and drop older glyphs that overlap newer ones, or text from the previous page shows through (Betrayal at Krondor).
- **Check where a font file came from.** The font installed with the OS and the freely licensed one can share a name; compare hashes with the official download before you bundle it. Their glyph sets differ too (Gothic, Rune Classic).
