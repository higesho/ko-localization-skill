# ko-localization — Korean game localization patch skill

> A combined edition that covers all 15 languages, with any of them as the source or the target, is at [game-localization-skill](https://github.com/higesho/game-localization-skill). Overview of all editions: https://higesho.github.io/ja/skills/

A guide for building Korean (ko-KR) translation patches for English PC games, written as a Claude skill (`SKILL.md` plus reference files).

It is derived from [jp-localization-skill](https://github.com/higesho/jp-localization-skill), which collects the techniques, decisions and pitfalls from localizing about 250 English PC games into Japanese, from DOS/DOSBox titles to native Windows games and newer engines (Unity, Unreal, Infinity Engine EE, Electron and others). The engine-level parts (finding text, injection, test harnesses, release checks) carry over directly, and so does most of the double-byte and glyph work, since Japanese and Korean share it. The language-specific parts have been rewritten for Korean: Hangul encodings (KS X 1001/EUC-KR with its 2,350 syllables, CP949, Johab, Unicode), glyph supply and free Korean fonts, line breaking at word spaces, particles chosen by the final consonant in runtime-assembled text, counters, and speech levels and honorifics per character.

*영어 PC 게임의 한국어 패치(한글화)를 만들기 위한 가이드입니다. 본문은 영어이고 예시는 한국어입니다.*

## Contents

| File | What it covers |
|---|---|
| `ko-localization/SKILL.md` | Rules and the overall workflow |
| `references/investigation.md` | Identifying executable formats and engines, finding text and fonts, leftover CJK support, DOSBox build differences, SteamStub, editions, copy protection |
| `references/injection.md` | Injection methods in order of preference, choosing a proxy DLL, string relocation, rebuilding resources, engine-specific runtime hooks, movie subtitles |
| `references/encoding-fonts.md` | Hangul character set and code pages, what the game's own text code breaks, glyph supply (bitmap slots, atlases, jamo composition), free fonts, hi-res overlay, line breaking, text length, numbers |
| `references/translation.md` | Extract → parallel LLM translation → merge → normalization pipeline, speech levels and forms of address, particles and counters in assembled text, strings that must not be translated, LLM pitfalls, transcription |
| `references/review.md` | Bilingual review after translation: line-by-line comparison, character-sheet and glossary errors, speech-level, particle and spacing lints, what not to apply |
| `references/korean-notes.md` | Sourced facts: encodings, IME, line breaking, particle rules, speech levels, UI conventions, game terms, CLDR formats, subtitles, loanword orthography, font licences |
| `references/testing.md` | Background input injection, screen capture, drawn-text logs and automatic comparison, Korean checks on drawn text, common traps, cleanup |
| `references/release.md` | Pre-release checklist, package contents, handling bug reports, recurrence-prevention table |
| `references/title-index.md` | Index of cases by engine and technique |

(`references/` means `ko-localization/references/`.)

## Usage

- **Claude Code**: put the `ko-localization` folder in `~/.claude/skills/` or in a project's `.claude/skills/`. Claude loads it for requests such as "translate this game into Korean" or "한글 패치 만들어 줘".
- **Claude apps (claude.ai etc.)**: zip the `ko-localization` folder and add it with the skill upload feature.
- It also works as a plain manual for people.

## Notes

- The cases cited in the references come from Japanese localization work. The engine techniques transfer, but always verify on the actual game and edition.
- The skill follows how Korean is actually written and spoken (platform UIs, games published in Korea, the National Institute of Korean Language). Corporate style guides (Microsoft, Netflix) are cited as house styles, not as the norm.
- Respect each game's EULA and copyright when making and distributing patches. Do not ship the original program or data, and use only fonts whose licence allows it. Be especially careful with games that have online features.
- Respect the licences of existing community translations (한글 패치); use them for reference only unless you have permission.
- Script and folder names (`extract.py`, `win.py`, `_ko/` etc.) are working names from the original projects. This repository contains no tools.

## License

[CC0 1.0 Universal](LICENSE): free to use, modify and redistribute.
