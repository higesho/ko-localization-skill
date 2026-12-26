---
name: ko-localization
description: Step-by-step guide for building Korean (ko-KR, 한국어) translation patches for English PC games. Targets DOS/DOSBox games, native Windows games and newer engines (Unity, Unreal, Infinity Engine EE, Electron and others). Covers engine identification and choosing an injection method, Hangul encodings (EUC-KR/KS X 1001, CP949, Johab, UTF-8/16) and glyph supply, free Korean fonts, line breaking at word spaces, Korean grammar in runtime-assembled text (particles such as 을/를 and 이/가 chosen by the final consonant, counters), speech levels and honorifics per character, LLM-assisted parallel translation with glossaries and style sheets, bilingual review, test harnesses, pre-release checks and handling player bug reports. Use for requests such as "translate this game into Korean", "make a Korean patch", "KO patch", "한글화", "한국어 패치", "한글 패치 만들기", or "fix a bug in the Korean patch".
---

# Korean Game Localization Patch Skill

A guide for turning English PC games into Korean with a patch. It was derived from a skill written after localizing about 250 games into Japanese: the engine-level techniques (finding text, injecting it, testing, releasing) carry over directly, and so does most of the double-byte and font work, since Japanese and Korean share those problems. Encodings, fonts, line breaking, grammar and register were rewritten for Korean. Game titles in parentheses name the game where a technique or lesson came from; use them as leads when you meet a similar engine.

## Rules

1. **Never overwrite the game's files.** Removing the patch DLL or data must bring back the English game. Keep the translation outside the DLL where possible, as UTF-8 text the players can edit. If the game already has an override mechanism that needs no DLL, use it first.
2. **Never ship the original program or data.** Ship images as diffs (XOR etc.) restored at run time, or generate them at run time.
3. **Draw distributed glyphs and images only with freely licensed fonts** (SIL OFL and similar: Noto Sans/Serif KR, Nanum, Pretendard, IBM Plex Sans KR, Neo둥근모). Include the licence text and credit the fonts in the readme. Never use Gulim, Batang, Malgun Gothic or other fonts bundled with the OS or office software.
4. **Do not translate strings the game compares or parses**: command words, keywords, resource IDs, strings used to build file names, save-folder names, cheat codes. Translate them only at draw time (references/translation.md, "Strings the game compares").
5. **Every menu item keeps a working hotkey.** Hangul cannot be pressed as a single key, so keep Latin letters and show them with the label ("저장(S)"). Before release, press every key of every menu in the real game, and finish character creation.
6. **Never print riddle answers outright.** Offer multiple choice with plausible decoys plus "type it yourself". Manual-lookup copy protection is the opposite: showing the answer is fine. If the shipped build already accepts any answer, nothing is needed; check the comparison first.
7. **Check every syllable against every font and code page.** A text path limited to KS X 1001 (EUC-KR) has only 2,350 of the 11,172 Hangul syllables. Build the glyph set from the whole translation and fail the build on any miss.
8. **Resolve particles after inserted words.** 을/를, 이/가, 은/는, 과/와, 으로/로 depend on the last syllable of the name or item that the game inserts. Choose them at draw time, or rephrase; leave 을(를)-style double forms as the last resort.
9. **Do not disturb the person using the PC.** During tests do not bring the game to the foreground, move the real mouse or go fullscreen. Inject input in the background and capture the screen without taking focus (references/testing.md). If foreground input is unavoidable, ask first.
10. **Keep test code out of release builds.** Guard it with `#ifdef <PREFIX>_TEST` and build it only with `build.bat test`. Give every PE you ship a VERSIONINFO resource (author, project URL, language 0x0412). Test code and missing VERSIONINFO invite antivirus false positives.
11. **A proxy DLL forwards every export of the real system DLL** (winmm has 192). Generate the list from the real DLL; never hand-pick. A partial list breaks other system DLLs that import from it on users' machines.
12. **Write scripts containing backslashes with a file-writing tool**, not a shell heredoc, which mangles `\\`, `\n` and `\1`. Keep Windows batch files in CRLF.
13. **Ask before downloading** fonts, mods, packages or any other external files.
14. **For games with online features, read the EULA first** (translation, modification, mods, server communication) and make sure data sent to servers stays identical to the English game.
15. **Write the Korean that Korean players actually use.** Korean vocabulary and conventions, speech levels and honorifics chosen the way Korean speakers choose them (age, status, closeness, setting), forms of address that fit each relationship, natural particles and endings. Characters keep the gender and manner the original gives them; keep one string per player gender where Korean marks it (오빠/형, 언니/누나, 그/그녀). Do not flatten text into neutral wording or adopt inclusive-language forms as a default. Corporate style guides (Microsoft, Netflix) are house styles: use them as one source, not as the norm.

## Workflow

```
0 Triage → 1 Investigation → 2 Injection method → 3 Encoding, fonts, line breaking
 → 4 Extract, translate, merge → 4b Bilingual review → 5 Testing
 → 6 Pre-release checks → 7 Bug reports
```

Details live in references/. Read only what the current stage needs.

| Stage | Read |
|---|---|
| 0–1 Investigation, versions, engine identification | [references/investigation.md](references/investigation.md) |
| 2 Injection methods | [references/injection.md](references/injection.md) |
| 3 Encoding, fonts, glyph supply, line breaking, text length | [references/encoding-fonts.md](references/encoding-fonts.md) |
| 4 Translation pipeline, speech levels, particles in assembled text | [references/translation.md](references/translation.md) |
| 4b Bilingual review (meaning, register, glossary) | [references/review.md](references/review.md) |
| Sourced facts: encodings, grammar, register, UI conventions, game terms, locale formats, subtitles, fonts | [references/korean-notes.md](references/korean-notes.md) |
| 5 Test harness | [references/testing.md](references/testing.md) |
| 6–7 Pre-release checklist, bug reports | [references/release.md](references/release.md) |
| Find cases by engine | [references/title-index.md](references/title-index.md) |

### 0. Triage
- Identify the editions: Steam, GOG, Epic, classic vs. remaster, fan patches and mods.
- Look up the same engine or sister titles in [references/title-index.md](references/title-index.md). Translations of sister titles can be reused by exact English match.
- Check for existing official or community Korean translations (한글 패치). Use them for terminology only, and respect their licences.
- For games with online features, read the EULA (rule 14).

### 1. Investigation
- Create a work folder inside the game folder (e.g. `_ko\`) with `src/ tools/ text/ work/ build/ capture/ orig/ test/`. Keep findings in a notes file, one section per edition.
- Identify the executable format: for DOS, Watcom LE, Borland, EXEPACK, Turbo Pascal; for Windows, 32/64-bit, ASLR, SteamStub, RTTI. Identify the engine.
- Find the text storage format and the fonts. Identify the whole set of drawing functions (draw, width, wrap, line break).
- Text rarely lives in one place. Check exe strings, data files, save data, maps, scripts and text baked into images.
- Look for leftover CJK support (double-byte text paths, Korean or Japanese font loaders); it saves most of the work.

### 2–3. Choosing the approach
1. Consider injection methods in this order:
   1. Override without a DLL
   2. File redirection through a proxy DLL
   3. Replacement at load time
   4. Replacement at draw time (hash of the English string → translation)
2. Choose the byte encoding from what the game's text path can carry: UTF-8/UTF-16 where supported; CP949 if the game already uses it; otherwise an EUC-KR-style range with both bytes 0xA1 or higher, mapped through your own frozen table so any syllable can be used. Beware CP949 trail bytes that are ASCII letters and Johab trail bytes that include `\`.
3. Plan glyph supply (bitmap slots, atlases, runtime fonts, or a hi-res overlay for small DOS fonts) and the line-breaking style (at spaces between words, or between syllables).

### 4. Translation
1. extract (with per-string length limits and the slot type of every %s)
2. chunk (dialogue order, with speakers and listeners)
3. Translate in parallel with LLM subagents, attaching the glossary and the style sheet. Decide proper nouns (transliterated by the 외래어 표기법 unless established) and the character sheet (gender, age and status, speech level toward the player and others, form of address, quirks) first with a stronger model; translate the body with a lighter model.
4. check_chunk (placeholders, tags, particle markers, length, leftover English, speech-level lint, CJK leakage, spacing)
5. merge (priority: fixes.json, then automatic fixes, then out/)
6. postfix (term and spelling normalization)
7. make_data / make_font
8. build
9. **Bilingual review**: compare against the source line by line and re-check the character sheet, glossary, meaning and register ([references/review.md](references/review.md)). Do not release on format checks alone.

Share one glossary across a series.

### 5. Testing
- **Acceptance evidence**: 0 untranslated strings, 0 format-check errors, 0 mismatches between the drawn-text log and the translation, 100% of the lines read in the bilingual review, and source/target pictures of the main screens side by side. For anything left over, write the count and the reason.
- Test builds get a unique window title, input through shared memory, and a drawn-text log (drawn.txt).
- Capture the screen from the back buffer or the SDL surface.
- Read drawn text at full size and compare it with the translation: look for boxes or "?" in place of syllables, wrong particles after names, words broken across lines, clipped glyphs, truncation and overflow.
- After testing, restore cfg files, saves, registry entries, placed DLLs and steam_appid.txt.

### 6. Pre-release checks
- Complete the checklist in [references/release.md](references/release.md). Distribution and hosting are out of scope.

### 7. Bug reports
- Try to reproduce first. Even without a reproduction, fix it if the cause is plausible. Suspect differences in the reporter's setup (edition, mods, settings, Hangul user-folder paths, DLC, system code page 949 vs others).
- After a fix, look for the same cause elsewhere: other patches using the same engine or encoding, and every instance of the same code pattern.
- Add lessons that generalize to the references of this skill.
