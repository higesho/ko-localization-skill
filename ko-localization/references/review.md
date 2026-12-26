# Bilingual review (meaning check after translation)

Cases cited in parentheses come from Japanese localization work; the lessons carry over to Korean.

**Before release, compare the translation with the source line by line.** Format checks (length, encoding, tokens, untranslated text, glossary application) find no meaning errors at all. A title shipped without this step had to be fully re-reviewed after players reported errors (Spiderweb Software RPGs).

Error rates found by review (a title of ~18,000 sentences):
- Body text: ~1.2%
- Per-character notes (character sheet): ~4.5%

One error in the character sheet or glossary spreads to many lines and names, so fix those before the body text.

## Sources of errors (cut them off at translation time)

### Character sheet
- **Notes written by the first agent and inherited by later ones spread errors.** With parallel chunks, the first agent guesses the character from a name and a few lines without the introduction; later agents conform, and the error runs through the whole game.
  - Example: an innkeeper woman became a "haughty scholar"; a fortress's chief administrator became a "timid young apprentice", and that voice entered dozens of lines.
  - In Korean the damage is larger: a wrong speech level or form of address changes the ending of every sentence the character speaks, and a wrong gender changes kinship terms (오빠/형, 언니/누나) and 그/그녀.
- **Build the sheet before translating, from evidence, with a stronger model.** Decide from:
  1. The introduction: the narration at first appearance ("A tall, matronly woman ...").
  2. Counts of he / she pronouns in narration.
  3. All of the character's lines (at least the original manner: polite or coarse, broken speech).
- **Record per character:** gender (write "unknown" explicitly), approximate age and status, speech level toward the player and toward others (하십시오체 / 해요체 / 해체 / 하게체 / 하오체), how they address the player (name, title, 자네, 너, no pronoun), honorific -시- use, quirks (dialect, archaic endings, verbal tics). No gendered speech habits and no 반말 or archaic endings for a character without evidence.
- **Do not group characters by English name alone.** Use "file (town) + name"; different people share names.
  - Examples: mayors of different towns, multiple ghosts or statues, a merchant and a mayor with one name.
  - One speaker code may be shared by many townsfolk. Split the code by file or town where possible; otherwise write those lines in the polite level (해요체) the townsfolk would use and list exceptions for hand fixes.

### Glossary and names
- **Decide short words from kind, definition source and usage.** A name plus one example is not enough.
  - Examples: general-goods Plate translated as "판금 갑옷" (should be 접시), general-goods Scales as "비늘" (저울), Divine Host as "호스트" (군세).
  - Comments in item definitions ("crap items", "junk") and presence in ability lists are clues.
- **Do not fix homographs to one glossary translation** (Ward = rank title vs magical ward; Bolts = 볼트/석궁 화살 vs 번개). Translate each name-field entry separately.
- **Shortening a name to fit a limit is fine; replacing it with another word or cutting syllables into a different name is not.**
  - Not allowed: Drake → "용"; Glantris → "글라트리스".
  - Always keep personal names; shorten the title ("Trinket Mage Pryss" → "마법사 프리스" is fine; "장신구 마법사" loses the name).
- **One transliteration per name.** Check every variant spelling (레이스틀린 / 라이스트린) and pick one by the 외래어 표기법 or the established form.

## Procedure

```
1 make review jobs (character sheet -> glossary -> body text)
2 review sheet/glossary jobs in parallel -> human checks and applies -> push terms into body text
3 rebuild body jobs (to carry the fixed sheet/glossary) -> review in parallel
4 human checks (read every meaning-type fix) -> apply -> format checks + lints -> build -> release
```

### 1. Make jobs
Three kinds; one job = 1,000–2,000 lines (~400 units).

- **Character-sheet job:** per character:
  - current notes
  - English introduction
  - he-type / she-type counts in narration
  - number of lines and sample translations (KO examples), including the speech level and form of address actually used
- **Glossary job:** per term:
  - English, current translation
  - kind (person, monster, item, ability, quest name, in-text term)
  - length limit and short form, if any
  - definition notes (comments in definition files)
  - usage examples
- **Body job:** in dialogue order.
  - At the top: the sheet entries for characters in that range and the glossary table.
  - Each unit: `@key [kind] {speaker → listener}` with EN / KO, the length limit, and a hint whether it is a fragment displayed joined to its neighbors (runtime-assembled, a %s whose final consonant is unknown).
  - Identical source + identical translation listed once; a fix applies to all.
  - Add mechanical suspicions as `Note:` lines (see the lint lists below). Tell the reviewer to check each one and fix only real errors.

### 2–3. Parallel review
- Reviewers are a stronger model (Sonnet class). Do not have the light model review its own output.
- Run about 15 in parallel; start the next as each finishes.
- Reviewers return only the fixed units as JSON.
  - Shape: `{"key", "type", "why", "ko"}`
  - `type`: meaning / omission / addition / register / speaker / term / fragment / particle / spacing
  - `ko`: the full text of the fixed unit
- Check returned JSON with a script: key exists, token and marker rules, length limit, delimiter count, leading/trailing whitespace, characters outside the planned set.

### 4. Human check and apply
- **meaning / omission / addition / speaker / fragment: read all, with source, old and new side by side.**
- register / term / particle / spacing: read the list of reasons (why), open the source only for doubtful ones.
- Rejected fixes go to a reject list; hand rewrites to a manual list that beats reviewer output. Log what was applied; back up first.
- **If the glossary overrides body text, fix the glossary entry too.** Glossary-locked strings (quest names etc.) revert otherwise.
- After applying, redo format checks, lints, term propagation and the build.
- State in the release notes that the text was checked against the source, and the main error types.

## Mechanical flags for Korean (`Note:` lines and post-checks)
- **Speech level vs sheet:** per speaker → listener pair, classify sentence endings: 하십시오체 (`니다[.!?]?$`, `니까\??$`, `십시오`), 해요체 (`요[.!?]?$`), 해체 (`(어|아|야|지|네|군|거든)[.!?]?$` without 요), 하게체 (`(하게|하네|하는가|자네)`), 하오체 (`(하오|이오|구려|구료)[.!?]?$`). Flag a pair that mixes levels, or that differs from the sheet. Narration: flag 요/니다 endings where the sheet says 해라체.
- **Honorific misuse:** -시- on first-person verbs (제가 가시겠습니다); 께서/께 and 드리다 toward the speaker's own inferiors where the sheet says otherwise.
- **Particles:** unresolved markers (`{을}`, `|hpp(`), double forms 을(를) etc. in dialogue when the style sheet forbids them, and mismatches after fixed words: final consonant + 는/가/를/와/예요/로 (except ㄹ + 로), no final + 은/이/을/과/이에요/으로. Also particle directly after a %s with no marker.
- **Translationese:** 그녀/그 counts per 1,000 lines far above the original's he/she count; "에 대한", "을 가지고 있", "되어지", "하는 것이 가능", "수행", "제공" (review only; each can be correct).
- **"you":** 당신 in direct address where the sheet gives a name, title or no pronoun.
- **Spacing:** bound nouns glued (`할수`, `한적`, `할때`), auxiliary splits (`할 수있`), counters spaced (`3 개`), particles spaced from their noun (`검 을`). Many hits mean the model ignored 띄어쓰기; fix by rules plus review.
- **Character set:** any Hanja, kana or CJK punctuation not in the plan; syllables outside KS X 1001 when the target path is EUC-KR.
- **Leftover English** outside tokens and agreed abbreviations (HP, MP, Lv.).
- **Length and short forms:** the same short form for the same term everywhere (공격 vs 공격력 in one screen); counts of each spelling variant of a name or term.

## What to put in the reviewer instructions
- The goal is fixing errors, not polishing wording to taste. When unsure, do not submit.
- No skimming. Read 250 lines at a time to the end; for each unit map every EN clause, subject, object, negation and number to KO. Korean drops subjects: check that the reader can still tell who does what.
- Errors to catch:
  - **Polysemy and syntax misreadings.** "Haste is requested" (hurry, please) → "가속이 요청된다" (the spell); "So I gathered" (so it seems) → "그래서 모아 두었다"; "more than one space" (two or more squares) → "한 칸 이상".
  - **Subject/object reversal.** "You know what I know", "If I were you".
  - **Negation, wish and certainty confused.** "I hope ..." → "…일 것이다"; "You can't return" → "돌아오지 않아도 된다".
  - **Literal idioms.** "as far as I can throw one"; "rolls her eyes" → "눈을 굴렸다" (rephrase: 어이없다는 표정을 지었다).
  - **Onomatopoeia misread.** "Hawk! Ptooo!" (hawking and spitting) → "매다!". Korean has rich 의성어/의태어; use the native sound (퉤!).
  - **Omitted sentences and additions** not in the source.
  - **Speaker swaps:** player-side lines translated as NPC lines, or lines addressed to the wrong listener (wrong speech level).
- Register: the sheet is the authority, narration's he/she overrides it. Party lines follow the player character's gender and age through a token where Korean differs (add one in the patch if the engine lacks it). Narration does not address the party in a level that contradicts the style sheet.
- Before applying a sheet entry to a same-named character, confirm identity from the introduction or location.
- Respect length limits and token rules. When fixing register, fix every ending, honorific -시-, pronoun and form of address in the line.
- Do not "fix" correct Korean into English-shaped Korean, and do not replace established game terms with dictionary words.
- Final reply: count, breakdown by type, keys of the 3 most serious fixes only (no full text).

## Fixes not to apply
- Register fixes applied to a different character with the same name (giving a young ghost another ghost's archaic 하오체).
- Names over the length limit; fixes that cut syllables from a name or replace part of it with another word.
- Fixing a homograph general word to one glossary translation.
- Changing the spelling of only some entries so they no longer match the rest (if some entries cannot be fixed within limits, keep them all consistent).
- With English-keyed lookup, rewording a one-word shared fragment (verb "break" in DidX, standalone "more"/"less") for one context; every other use of that English changes too. Same for attaching a fixed particle to a fragment inserted at run time.
- Rewriting a line shared by both player-gender paths into one gender.
- Rewording that removes gendered terms or speech the original intends, to make a line "neutral".
- Conforming to general words in an auto-built bilingual table (capitalized ordinary words: Great, Around, A rope). Build those tables only from proper-noun-like terms: multi-word, all-capitalized entries.
- Conforming to bilingual tables that disagree with each other (Freehold vs Yd Freehold translated differently). Count which form dominates the current text, pick one, unify via manual.json (Caves of Qud).
- Reviewer Korean that reads unnaturally. Where English leaves age, gender or relation open (sibling, cousin, friend, singular they), decide in Korean (형/오빠/누나/언니/동생 need it), record it in the sheet, and rewrite the line by hand.

## Making sure the review is complete and lands in the right rows
- **Write the reading range as numbers in the request.** "Read to the end" is not enough: 3 of 44 reviewers stopped after about 500 of 1,650 lines and reported the job as done (Queen's Wish). Count the lines first and write, for example: `The file has 1782 lines: read it with offsets 1, 251, 501, ... (limit 250 each) until line 1782 and review every unit; stopping early is not acceptable.`
- **Require the last line number read in the reply**, and compare it and the number of tool calls with the file length. If it falls short, run the job again from the start.
- **Check that fixes did not shift to a neighbouring row.** After applying, compare each new text with the old text of the rows within 4 lines; high similarity to a neighbour means a shift. This was found in released patches (Geneforge 2 and 3). Tell reviewers to look for it as well.
- **Characters whose lines need a different voice get their own job.** Body jobs fix only part of a broken or dialect voice. Collect all lines of that character and review them together (Jagged Alliance).
- **Review what was added later.** For DLC or a new version, extract the pairs that were not in the earlier review and review only those (Caves of Qud).
- **Search term variants from the game's own name lists**, lower-case item names included. Capitalized words alone miss many. Run a separate term job for the units that contain variants, and tell reviewers which words are also used in a general sense.
- **If following the term table gives an unnatural sentence, suspect the table.**
- **Placeholders that the game fills with source text**: rewrite the sentence without them and record it as a manual fix, even if the token check complains.
- **Do not split sentences at key markers** into choice parts; the pieces end up in other sentences.
- **Check subtitle fixes against the sound.** A reviewer can be misled by an error in the transcription.
- **Same name, different person**: a name mentioned in dialogue may be the nickname of someone else (Jagged Alliance 2).
