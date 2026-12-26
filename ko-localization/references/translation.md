# Translation pipeline

Cases cited in parentheses come from Japanese localization work; the lessons carry over to Korean. Sources for the Korean facts: [korean-notes.md](korean-notes.md).

## Standard flow
```
extract.py       source -> src.json / units.json (ID, speaker, context, max width/bytes, slot type of each %s)
chunk(s).py      chunks in dialogue order with speakers (text/chunks/cNNN.json)
(translate)      light-model subagents (Haiku class) via Workflow: 7 agents x 4 chunks, max 20 concurrent
check_chunk.py   tokens, tags, length, untranslated, particle markers, register lint, CJK/kana leakage; re-translate failures
merge.py         priority fixes.json (English key) > fixes_auto > out/; normalizes
postfix.py       postfix.tsv term and spelling unification (* and regex allowed)
make_patch.py    patch blob, data files, TLK
make_font.py     collect every syllable used, check coverage per font and code page (KS X 1001 or not)
build.bat [test] build the DLL; make_release.py zips (refuses a test DLL)
```

## Register and speech levels
- **Decide the speech level per character before translating** and record it in the character sheet: how the character speaks to the player (하십시오체 -ㅂ니다, 해요체, 해체/반말, 하게체, 하오체 for an archaic or royal voice if the style sheet adopts it), how the player character speaks back, and any quirks (dialect, broken speech, verbal tics).
- **Choose the way Korean speakers do: by age, rank and closeness, plus the setting and the original's tone.** Age and status matter in Korean: the younger or lower party normally uses 존댓말 upward, elders and superiors may speak down (하게체 from older to younger, 해체 to children and close friends), strangers and customers get 하십시오체 or 해요체. A shopkeeper is 해요체 to customers; a king speaks down and receives 하십시오체; a gruff mercenary may be 반말 to peers. (Netflix's house rule says not to decide by gender or age alone; it is one subtitling vendor's policy, not a default here.)
- **One speaker keeps one level toward one listener** unless the story changes the relationship (then switch deliberately, and note the line in the sheet). Mixing 해요 and 합니다 inside one line or one conversation is the most visible LLM error.
- **Narration and descriptions**: 해라체 (-다) is the usual written plain style; second-person narration ("You see a door") becomes subjectless (문이 보인다) rather than 당신은…
- **"you"**: Korean omits it far more often than English (Microsoft drops you/your/my where meaning survives). 당신 in direct address can sound distant or confrontational; prefer the name, a title (용사님, 손님, 대장), or no pronoun. Record the chosen form of address per NPC.
- **Honorific -시-** marks respect for the subject: an NPC who uses 해요체 to the player still says 오셨군요, not 왔군요, when being polite. Never put -시- on the speaker's own actions.
- **UI text (menus, system messages)**: buttons and menu items as nouns (저장, 불러오기, 설정, 게임 종료: Minecraft, Steam); messages in the -니다 style (Minecraft "죽었습니다!", PlayStation's explanatory text); instructions with -세요 (PlayStation) or -십시오 for a more formal game. Progress as "저장하는 중…" or "저장 중". Microsoft's house style prefers -세요 and keeps -십시오 for legal text; follow the game's tone instead. Record the choice in the style sheet.

## Runtime-assembled text
- **Particles depend on the last syllable of the inserted word.** "%s을 얻었습니다" breaks for 검 vs 활 vs 지팡이. Pairs (after a final consonant / after a vowel): 은/는, 이/가, 을/를, 과/와, 아/야 (vocative), 이나/나, 이랑/랑, 이에요/예요, (이)다; and 으로/로, where ㄹ-final words take 로 (칼로, 활로, 지팡이로).
- **Strategies, in order of preference:**
  1. **Resolve at draw time.** Write particle markers in the translation (`{을}`, `{은}`, `{으로}` or Unreal-style `|hpp(을,를)`) and let the hook pick the form from the preceding syllable: final index = (code − 0xAC00) % 28; 0 means no final; 8 (ㄹ) counts as no final for 으로/로. The patch already owns the draw path, so this is usually cheap.
  2. **Digits and Latin text** before a marker: decide by pronunciation. Digits read in Sino-Korean (1 일, 2 이, 3 삼, 6 육, 7 칠, 8 팔, 0 영 end in consonants; 2, 4 사, 5 오, 9 구 in vowels; 10 십); Latin acronyms by the English letter name (HP → 피, vowel; NPC → 씨, vowel; L → 엘, ㄹ). When unknown, fall back to 3.
  3. **Rephrase so no particle follows the variable**: "아이템 획득: %s", "%s 획득!", "%s — 장착 완료". Natural in UI and logs.
  4. **Double forms** 을(를), 이(가), 은(는), (으)로, 과(와): Microsoft's house convention for unknown placeholders in software. Readers understand it, but it reads as machine text in game dialogue; Unreal instead ships automatic selection (hpp). Use double forms only where 1–3 are impossible, and say so in the style sheet.
  Write the natural Korean sentence with its particles; do not strip particles from prose to dodge the problem.
- **Names that take -이**: Korean speakers add -이 to consonant-final given names in familiar speech (주영이가, 주영이예요); foreign fantasy names normally do not. Decide once.
- **Counters instead of plurals.** Korean has no plural inflection; 들 is optional and usually dropped. "%d coins" → "동전 %d개" or "%d골드"; people 명, times 번/회, turns 턴, days 일. A number placeholder always needs its counter, written without a space (%d개). Microsoft: "Page %d of %d" → "%d/%d 페이지".
- **Word order:** modifiers precede the head, and possessive 's becomes 의 or nothing: Sword of Fire → 화염의 검 or 화염 검; Raistlin's Staff → 레이스틀린의 지팡이. Verb-final order means "Do you want to %s %s?" templates must be rebuilt as whole sentences, not word-by-word.
- **Player gender:** Korean marks it in forms of address and kinship terms (an NPC calls an older male 오빠 or 형, an older female 언니 or 누나, depending on the NPC's own gender), in 아가씨/청년-type vocatives, and in 그/그녀. Keep one string per player gender where the Korean differs (like dialog/dialogF in BG/EE); if the engine has no token, add one in the patch and pick at draw time. Characters keep the gender the original gives them.
- **Capitalization** does not exist; English emphasis by capitals becomes wording, quotes or color.

## Before translating
- **Glossary and style sheet** fixing each speaker's speech level, form of address and quirks (SpellForce 2).
- **Proper nouns and context-heavy texts with a stronger model (Sonnet class), body text with the light model** (fheroes2).
- **Transliterate names by the 외래어 표기법** (only ㄱ ㄴ ㄹ ㅁ ㅂ ㅅ ㅇ as finals, no ㄲ ㄸ ㅃ for plosives) unless an established Korean form exists; one spelling per name in the glossary. Translate descriptive names only when the original intends the meaning.
- **Reuse existing translations.**
  - Sister titles by exact English match (TFTD from UFO 559 lines, HoMM1 from HoMM2 689, FiD from SF2 21,093).
  - Official Korean releases, novels and tabletop editions for established terms (Dungeon Lords used an official release's proper nouns); one source per series glossary.
  - Fan wikis (FoT, Elite), community mods (DA:O, Darkest Hour): **check the licence and ask the authors first.** Take a line only when its % formats match.
  - Existing proper nouns beat glossary guesses (BG2EE). One series-wide glossary (classes, races, alignments, skills) for every title.
- **Length.**
  - Give the translator each string's max width in pixels or bytes, and the encoding's bytes per syllable (2 in CP949/EUC-KR, 3 in UTF-8).
  - Read loader limits from the exe (MOO2); enforce fixed fields in merge (Dungeon Lords 21/31 bytes, HoMM3 hero names 6 characters); overflow corrupts stats or crashes (Dungeon Hack).
  - Too-tight limits make the model butcher terms; re-expand by regex (Stronghold). What cannot fit stays English and is listed (UA).
  - Short labels: drop particles and 하다 (공격하기 → 공격), use established short forms (HP, MP, Lv., EXP if the style sheet keeps English abbreviations; 체력, 경험치 otherwise).
- **Hotkeys:** Hangul letters cannot be pressed as single keys (they need the IME), so keep Latin letters and show them: "저장(S)", "[Q] 게임 종료" (Microsoft puts (&X) at the end of the Korean label). Unique per menu; press every key before release.

## After translating: bilingual review
**After the format checks, always check meaning against the source**; sheet and glossary first, body after. See [review.md](review.md).
- Build the character sheet before translating, from introductions, pronouns and lines.
- Decide short terms from kind, definition and usage (general-goods Plate = 접시, not 판금 갑옷).

## Strings the game compares: do not translate
**Strings the game compares, stores or parses stay English; translate only at draw time.**
- **Detection:** intersect script/data strings with exe constants; push offset then strcmp/strncmp means a keyword. List them in keep_en.json.
- **Cases:** Dark Sun END/CLOSE/MAP/BOOK (translated, conversations stalled); Wizardry 7 answer lists `{02}…/`; Arena's Seth temple name (same padding as the compare source); BTTF LED dates, `[empty]`, resource IDs (HoMM4 "Middle" crashed); cheat codes (MOO1/2), NPC party names (Ravenloft), "paragraph N" (Wasteland); name tables that build sprite file names (HoMM1: keep an English copy, repoint); literals merged with config keys (BaA), save names, input fields.
- **Save-folder and profile names stay English** (BG2EE: "disk full" on one reporter's PC).
- **Translated labels compared with English: map back before the compare** (Arcanum follower commands).
- **Engines using a name's first N characters** for compares or file names: keep a Korean→English map (LoL voice files, Ultima V JOIN).
- **Words used as exe literals and in file I/O:** handle each use separately (Eschalon EMPTY).
- **Typed keywords and answers:** players type through the IME, which many old games cannot receive. If the patch can hook the compare, accept English and Korean; otherwise show the keyword: "촌장(MAYOR)" and "정답은 영어로 입력하세요".
- **Riddles:** never print the answer. Check that needed numbers and names survived (MM3). Multiple choice: the answer, decoys, "직접 입력" (Bard's Tale). Manual-lookup copy protection is the opposite: showing the answer is fine.

## LLM pitfalls and post-processing
- **Deduplicated short strings lose context:** E/N/S/W (동/북/남/서 vs letters on a compass rose), Space (우주 vs 스페이스 바), Save (저장 vs 구하다 "rescue"), Open (영업 중 shop sign vs 열기), "OK" (괜찮다 vs 확인), Fire (불 vs 발사). Review short UI strings separately (ui_short.py); fix per ID (keyfix.json).
- **unify_dupes erases per-speaker speech levels** (Geneforge). A line shared by several speakers must fit each of them; split it per speaker where the engine allows (Arcanum).
- **Glossary general words get over-forced** (Divine Divinity). Unify by explicit replacement, not fuzzy (DA:O Shade/Fade).
- **Names:** spellings drift between chunks (레이스틀린 / 라이스트린); names that should stay get translated (Stone, Hawk). Restore % format case (HoMM4).
- **Lyrics may be refused** (translate by hand, DA:O); reject fixes that drop English brand names (Elite); no quotation marks the English lacks (SpellForce).
- **Korean-specific:**
  - Translationese (번역투): 그/그녀 for every he/she where Korean would use the name, a title or nothing (그녀 itself is normal Korean in narration; do not ban it), 들 on every plural, "~에 대한", "~을 가지고 있다" for have, "~되어지다" double passives, "~하는 것이 가능하다", padding with 수행/제공.
  - Speech level drift: 해요 and 합니다 mixed, 반말 NPCs turning polite mid-scene, -시- on the speaker's own actions.
  - Leftover 을(를) double forms or literal markers in prose; wrong particle after a fixed word (검를, 활으로).
  - Spacing errors: 할수있다, 할 수있다; compounds split (구름 다리).
  - Leakage of Hanja, Japanese kana or Chinese characters (models trained on CJK mixes); flag any character outside Hangul, ASCII and the planned symbols.
  - English word order kept: long modifier chains, "의" stacked three deep.
  - Over-literal idioms ("rolls her eyes" → 눈을 굴리다 where 눈을 흘기다 or a rephrase is meant).
- **False "keep English" detection** ("Ghost Planet 1.1" taken as a file name, HoMM2). Split long texts: empty pieces marked "-" (Gold Box).

## Check scripts
- check_all.py: MISSING / TOKENS / ASCII / MOJIBAKE / NO_GLYPH (SpellForce 2), plus NOT_KSX1001 for EUC-KR paths. Lints in [review.md](review.md); name_scan.py, glosscheck.py for spelling variants; scan_gap.py, cache_scan.py for missed text; texttest.py for overflow; qa_text.py for conditional prompts and color spans (Eschalon); *_slots.py for shared pointers.

## Voice and movie transcription
- faster-whisper with word timestamps (re-run some videos with VAD off) → movie_words.py → movie_units.py (FIX dictionary) → hand translation into movies_ko.txt → movie_build.py → gen_moviesub.py (FoT, SpellForce, KOTOR, DeathKeep).
- Netflix's Korean norms as a reference: 2 lines of 16 characters (Latin, spaces and punctuation count half), adults 12 characters per second. Break lines at spaces between words.
- Two speakers: "- " at each line start; a single … character; no period or comma at the end of a subtitle (Netflix house rules; game subtitles may keep the game's own punctuation).

## Review builds (for helpers)
- F12 toggles English/Korean and shows bilingual-table IDs (MOO2, BaA); ID tags in short fixed fields crashed, so test save/load. Review code goes inside `#review{ }` markers, stripped at release (pkg.py).

## Post-release fixes
- `fixes.json` (English key, highest priority). If re-extracting shifts IDs, add via fixes (HoMM6). Per-key overrides (keyfix.json); output without overrides must stay byte-identical (HoMM7).
- Translation in a UTF-8 TSV outside the DLL: players can fix it, fewer AV false positives (W3, Darkest Hour).

## Template and list pitfalls
- **Strip placeholders before testing "English left?"** `$day`, `=name=`, `*x*` counted as English and good templates were discarded (CoQ).
- **Reorder "A, B and C" → "A, B, C" or "A, B와 C" only when every item is translated** (and the 와/과 follows B's last syllable). Passing capitalized words as names turned "Save and Quit" into "Save, Quit".

## Names, shared lines and leftovers
- **Names in scripts must match the translated table.** `drop_item (Name)` found no match and created the last item in the table instead. Translate every script that looks names up, or none (Eschalon).
- **A lookup without a match can loop forever.** A shop scanned its list until a name was found. If you map translated names back to the source, make sure every name used in scripts has an entry, and report names that map back to two sources (Eschalon: Book III).
- **Hints that paraphrase an item name can collide with another item.** "The sword of courage" was translated as the name of a different sword. Check the item number in the event data (Might and Magic II).
- **Glossary entries of one kind overwrite another kind.** A creature got the name of its trophy, and a skill the name of a profession. List every row where the glossary replaced a better translation (Gothic 3).
- **The same choice text used by several characters** needs either a neutral voice or a key that includes the place of use (Gothic II). For other words with one spelling and two meanings, key by the preceding string (The Quest).
- **Tokens may expand to whole phrases.** A key token became "press 'z'" or "hold 'z'"; write the rest of the sentence to follow that. Test each token type once (Sniper Elite).
- **Runtime word order**: mark the slots, then reorder in one function just before drawing ("Slay 8 X", prefix + item + suffix) (Din's Curse, SpellForce 2).
- **Half-translated lines pass the untranslated check.** Log lines that mix a translated part and a source part (Return to Krondor), and finally read every line that contains only Latin letters; a choice "END" had been missed (ArcaniA).
- **Lines the original gets wrong.** If a label and its action are swapped in the source, translate what actually happens, and note it (Ten Dates, Geneforge 5).
- **Know the order of your override files.** Layers applied after the term replacement keep old terms. Run the term check on the merged result, not on the inputs (Return to Krondor, Queen's Wish 2).
- **Sequels**: reuse by ID + source text first, then by source text alone. For one expansion only about 4,500 lines were left to translate (Gothic 3: Forsaken Gods).
