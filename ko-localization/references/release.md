# Pre-release checks and handling bug reports

The distribution steps (hosting, release pages, announcements) are not covered here. This file covers only the steps for verifying the quality of what you distribute. Cases in parentheses come from Japanese localization work.

## Pre-release checklist

### Build
- [ ] The build is clean, with no test code.
  - Confirm by string search that no test identifiers, cmd.txt, or log strings remain in the DLL.
  - Make the script that builds the release zip reject test DLLs.
- [ ] Your own PE files have VERSIONINFO (author, project URL, language 0x0412 ko-KR with code page 949 or 1200), no RWX sections, and as few raw English strings as possible.
- [ ] The proxy DLL has the same number of exports as the real one (192 for winmm).
  - With the proxy loaded first, confirm that LoadLibrary of other system DLLs such as dinput.dll still succeeds.
- [ ] For DOSBox titles, checks for every build (Steam, GOG, SVN, etc.) are included.
- [ ] A version check is included, and the patch does nothing on a different version.
- [ ] In the release build, dbg() is removed together with its arguments, so never put calls with side effects in dbg() arguments.

### In-game checks
- [ ] **Pressed every hotkey in every menu.**
  - Go through character creation to the end. Check that the key letter appears with each Korean item (e.g. "저장(S)" or "[S] 저장"; Hangul itself cannot be a hotkey).
  - Open at least one script-driven choice menu (such as the destination from the first town) and compare its buttons with the English version.
  - Translating while the button row is being assembled (sprintf, etc.) loses the initial letters. Prepend the initial letter at draw time.
- [ ] **Played one conversation through to the end.** Check the whole flow: the line appears -> choose -> the reply appears -> close.
- [ ] **Read the drawn text at full size and compared it with the translation.**
  - Read at least one each of: a confirmation dialog, help or reference text, and a long description.
  - If the drawn log allows automatic cross-checking, do that too.
- [ ] Command words that the game compares are not translated (translation.md).
- [ ] Riddle answers are not printed. Copy-protection answers are displayed (not needed if the store version has already disabled the check).
- [ ] Tested with the settings players actually use.
  - Example: HoMM3's HD Mod defaults to mode 5 (32-bit color), which differed from the mode used in testing.
  - Also test without DLC, with mods, on derivative editions, on the GOG version, and with each scaler.
- [ ] Works with non-ASCII paths.
  - Korean players' Windows user names, and therefore their profile and Documents paths, can be in Hangul (e.g. a profile folder named "홍길동"). Reproduce it by creating a fake Personal folder in a test registry setup.
  - Passing Hangul file names to A-series APIs works only when the system code page is 949, and breaks with the "Beta: UTF-8" option or on other locales. Convert to W-series APIs (SetCurrentDirectoryA included).
  - Test with the Korean system locale (ANSI code page 949, the default on Korean Windows) and with a non-Korean one.
- [ ] Every font and size the game uses has every syllable the translation uses (glyph inventory check), including small fonts for status lines, numbers and tooltips.
- [ ] Particles after inserted names and items are correct, or use the agreed fallback (translation.md); no raw markers like `{을}` reach the screen.
- [ ] Typed input (character names, riddle and copy-protection answers, save names) accepts Hangul through the IME, or the readme says what to type instead. Name length limits count syllables, not bytes.
- [ ] Checked save compatibility.
  - Glyph codes are fixed.
  - Text is converted back to English on save, or only the display is translated.
  - Checked the behavior after removing the patch, and wrote it in the readme.
  - If some features do not work with original saves, announce it.
- [ ] Listed every kind of entry skipped during extraction, and checked each one.
- [ ] Inventoried the images and noted in the readme where baked-in English was left.
- [ ] Extracted the release zip, installed it following the included instructions, and launched the game (smoke test).
  - For games where the release DLL's window appears on screen and steals focus, do the launch check of the release layout with the test DLL. Load the release DLL with the 32-bit `C:\Windows\SysWOW64\rundll32.exe "<dll>",<export name>` and confirm exit code 0 (Syberia).
- [ ] No path in the zip contains `\`. Confirm that the output of `python -c "import zipfile,sys;print([n for n in zipfile.ZipFile(sys.argv[1]).namelist() if chr(92) in n])" X.zip` is empty. A zip with `\` separators opens in 7-Zip or Expand-Archive but is reported as "corrupt" by other extractors (Eschalon Book I).
- [ ] Cleaned up after testing (last section of testing.md).
- [ ] Kept the previous version's zip and DLL.

## What goes into the release
- **Zip contents**
  - The patch DLL or data.
  - Instructions as UTF-8 with BOM and CRLF, so old Notepad versions show the Hangul (e.g. `README_KO.txt`, or 읽어주세요.txt "please read").
  - Font license text (OFL.txt, etc.).
  - If you modified a GPL engine, include the modified source.
- **Notes on building the zip**
  - Prefer ASCII-only file names inside the zip. If a name must contain Hangul, decide between CP949 names without the UTF-8 flag (what older Korean extractors expect) and UTF-8 names with the UTF-8 flag (Python's zipfile sets it automatically). Never mix them: a UTF-8 name without the flag, or a CP949 name with it, is garbled by extractors.
  - Do not use PowerShell's Compress-Archive, because it writes `\` as the path separator inside the zip.
  - Check that files the release script does not pick up (extra DLLs, etc.) are not missing.
- **When making an update**, base it on the previous version's zip and replace only the changed files; this causes fewer accidents.
- **What to write in the instructions**
  - Overview, how to install, how to uninstall (deleting the files returns the game to English).
  - Supported versions and untested areas (e.g. the GOG version of the base game is untested).
  - Known issues. Before listing one, zoom in and compare with the English version to see whether it happens there too. There have been cases where an issue that also occurs in the English version was listed as a known issue.
  - Credits.
  - A sentence stating that the release contains none of the original game's programs or data.
- **When posting screenshots**
  - Focus on actual gameplay screens: title screen, field, combat, and so on.
  - Capture DOS games at native resolution. Shrinking an upscaled image makes every other line disappear.
  - Blur personal information such as a Steam user name if it appears.

## Handling bug reports
1. Read the report and try to reproduce it locally. Even if it does not reproduce, fix it if there is a plausible cause. Suspect differences in the reporter's environment (version, mods, settings, paths, DLC).
2. Identify the cause. For things like randomly occurring struct overflows, track them down by reading the code rather than by bisecting.
3. After fixing, **look sideways for other occurrences of the same cause.**
   - Other patches that use the same engine or the same character encoding.
   - Every place with the same kind of code (fixed-length copies, uppercasing, control codes, shared pointers, etc.).
   - When a rendering quirk is found in one port, check every patch of the same lineage.
4. Bump the version and record the changes. Confirm with the requester before replying to the reporter or closing the issue.

### Prevention lessons from past reports
| Symptom | Type of cause | Prevention |
|---|---|---|
| Character creation never finishes / cannot leave town | Hotkey letter lost / translated while the buttons were being assembled | Press every key; add initial letters at draw time |
| Conversation does not advance | Translated a command word (END/CLOSE) | Find the exe's strcmp targets |
| Nearly all text is garbled | A control code discarded the following byte | Read at full size; cross-check with the drawn log |
| Class names etc. are garbled | Fixed-length copy / cutting out the first N bytes | Make the first character single-byte; add asserts |
| A different line appears | Missed a shared pointer / mid-string reference | Slots check; search for mid-string references |
| Clicks do not work | Dropped the trailing mask when rebuilding an image | Keep the trailing data |
| "Not enough disk space" / garbled folder names | Translated the save-folder name / used A-series APIs | Keep folder names in English; use W-series APIs |
| Does not start / DLL error | Missing exports / a compatibility shim preloads DLLs | Forward all exports; test LoadLibrary |
| Antivirus false positive | Test code, RWX, raw English strings | Clean build, VERSIONINFO, translation in an external file, scan locally before release |
| Some parts stay in English | Extraction gaps (wrong column, misjudged tag, mod packages) | Validate the column structure, list of skipped kinds, scan every package |
| Garbled text after movies | The GL context was recreated | Use a separate range of texture names; recreate on width check |
| Text does not fit in the box / disappears | Overflow from a fixed rectangle | Shrink, clip, overflow log |
| Boxes or "?" instead of some syllables | Font or code page limited to KS X 1001's 2,350 syllables | Glyph inventory against the whole translation; CP949/Unicode path or extra glyphs |
| "철수을", "검를" after names or items | Fixed particle after a runtime-inserted word | Particle markers resolved at draw time (translation.md) |
| The game stops when a conversation or choice screen is closed | File positions inside command arguments were not updated after repacking | Test which arguments are positions; leave every choice screen through its exit |
| The end of each paragraph is missing in books | No space before the paragraph mark | Break space before the mark; read paragraph ends |
| An item turns into a different item | A script still uses the source name | Translate names in every script type, or none |
| The shop freezes | A name lookup without a match loops | Reverse table that covers every name used in scripts |
| Save names are garbled or saves do not load | A translated default name went through A-series functions | Save, list, load and delete with the default name |
| The patch does nothing with a mod loader or on some PCs | A compatibility layer loads the system DLL first | Choose another proxy DLL; test with the common mods |
| The patch does nothing with another DOSBox | A build the patch does not know | Support the official build; list unsupported forks |
| Text in old saves is garbled after an update | The glyph order changed | Append only |

## More checks before publishing
- [ ] Opened the text files inside the zip and confirmed that the source text is not in them. If the source is only a lookup key, replace it with a hash. One release had shipped the whole original text until just before publication (Silver).
- [ ] Confirmed by hash that each bundled font is the freely licensed file, not the one installed with the OS.
- [ ] Looked at every picture for the page at full size, next to its caption, before uploading.
- [ ] Read the license agreement of offline games too. Some forbid translation, modification or derived works by name. Report it to the requester and let them decide before anything is published.
- [ ] For games with online play, the readme says to remove the patch before playing online, or says that online play is untested.
- [ ] If the file set changed since the last version, the readme tells players which old files to delete.
- [ ] Listed what was not checked (full playthrough, full screen, other stores, multiplayer) instead of leaving it out.
- [ ] After uploading, downloaded the published zip and compared its hash.
