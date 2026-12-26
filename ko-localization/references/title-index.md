# Case index by engine and method

A table for finding past cases that used the same engine or method as a new game. Wherever a title name appears in parentheses in the reference files, the specific technique is described there.

> **Note.** These titles were localized into **Japanese**. The engine-specific techniques (injection method, hook points, file formats, archive rebuilding, test harness) transfer directly to a Korean patch, and so do most of the encoding and font techniques: Japanese and Korean both need double-byte encodings, glyph sets in the thousands, and hi-res overlays for small DOS fonts. What differs is the code page (CP949/EUC-KR/Johab instead of Shift-JIS/EUC-JP), the glyph set (Hangul syllables), line breaking (at spaces between words) and the grammar of assembled text (particles). See encoding-fonts.md and translation.md for the Korean side.

## DOS games on DOSBox (a winmm.dll proxy in the DOSBox folder)
| Type | Titles | Main techniques |
|---|---|---|
| Gold Box (Turbo Pascal, ECL scripts) | Pool of Radiance and the other Gold Box games | Unpack EXEPACK inside the DLL, assign 1-byte dynamic codes with LRU, keep hotkeys |
| Krynn / Dark Sun (Borland, GFF, 7-bit compression) | Champions of Krynn, Death Knights of Krynn, The Dark Queen of Krynn, Dark Sun 1/2 | Do not translate command words compared with strcmp; do not translate while buttons are being assembled |
| Westwood | Eye of the Beholder 1/2, DragonStrike, Lands of Lore | Draw-time FNV table, 2-character dictionary, map voice file names back to the English names |
| SSI Watcom LE games | EoB3 (AESOP), Dungeon Hack, Menzoberranzan | LE analysis, turn every movsx site into a callback |
| Dragonlance silver box | Shadow Sorcerer, Dragons of Flame, Heroes/War of the Lance | QuickBASIC EXEPACK, 7-bit data, Mode X sprites |
| GPL (Mac NFNT) | Al-Qadim | Move strings to unused space; there are two wrap functions |
| DreamForge | Ravenloft (both games) | An 8x12 CJK font at 320x400 (k8x12 for Japanese); do not hook shared exit paths |
| Other SSI | Spelljammer, Stronghold, Fantasy Empires, DeathKeep | Tail-shared strings, VROOMM, DM voice subtitles, Smacker subtitles |
| High-resolution overlay | Arena, Drakkhen, Master of Orion | Draw 12-16px text over the post-scaler image |
| LE string relocation | Heroes of Might and Magic 1/2, X-COM UFO/TFTD | Rewrite fixups, place strings after vsize, NOP the uppercasing arithmetic |
| Redrawing LBX images | Master of Orion 2, Battle at Antares (Godot) | Image frame format, read length limits from the exe, fixed glyph codes |
| TSR COM + DAT | Might and Magic 2/3, Ultima V | Make frequent characters single-byte; make the first byte a single-byte character |
| OpenGL proxy | Ultima II | Match and replace 8x8 glyphs |
| inXile DOSBox | Wasteland | Redraw paragraph images, glyph ring |
| wing32.dll (Win3.x) | Wizardry 7 Gold | Do not translate answer lists |
| ROM on an emulator | Dragon View (SNES) | Patch the ROM in memory, RAM layout table |
| Sierra SCI (SCI0 parser, SCI1.1, SCI32) | Quest for Glory 1-4 | Insert strings before the relocation table, rebuild the message map, command picker for the parser, one DLL for four games |
| MicroProse, New World Computing | Darklands, Planet's Edge | Search-based DOSBox addresses, private copies of the executables, 12-16px overlay |
| Dynamix | Betrayal at Krondor | Repacked dialogue files, file positions in command arguments |
| id Software (LZEXE, EGAGRAPH) | Commander Keen 1-5 | Hash lookup, tiles redrawn at 16x16 |

## Builds from modified source
| Title | Main techniques |
|---|---|
| fheroes2 | EUC-JP (EUC-KR would work the same way), glyphs generated on demand, GPL source included |
| ScummVM (Xeen) | Modifications to the engine itself |
| Orion2 Re (GPL) | `Tr()` at call sites, translated override layer, source included |

## Native Windows games (proxy DLLs and hooks)
| Method / engine | Titles |
|---|---|
| dinput.dll, replacing draw functions | Arcanum |
| wsock32, 9 draw functions, HD Mod support | Heroes of Might and Magic III |
| Building glyphs in the game's own font format | Heroes of Might and Magic IV |
| version.dll, replacing font APIs | Divine Divinity, Beyond Divinity |
| dinput8.dll, D3D9, EUC-JP (the EUC-KR analogue) | Dungeon Lords |
| Swapping fonts in the font setup function | Demon Stone |
| Locating hook sites by pattern search | Dragonshard |
| DWrite.dll | The Temple of Elemental Evil |
| dsound.dll, Bink subtitles | Fallout Tactics, Hexplore |
| Display-time template matching | IVAN |
| The game's own double-byte code page (SJIS there; CP949 is the Korean analogue), translation kept in external files | Darkest Hour |
| SDL_ttf, PhysicsFS | Dungeons of Dredmor |
| BlitzMax, XOR image diffs | Eschalon: Book I/II |
| Cross-checking with the drawn log | Geneforge, Avernum |
| PUA labels | Grimoire |
| Relocating the exe's string pool | X-COM: Apocalypse |
| Sprite fonts | X-COM: Interceptor |
| Unreal Engine 1 | X-COM: Enforcer |
| Atlases, movie subtitles, SteamStub | SpellForce 1/2 |
| RTTI vtables, DirectShow subtitles | Divinity II |
| Bink IAT subtitles, GL | Star Wars: Knights of the Old Republic 1/2 |
| Masked pattern search, everything found at startup | Eschalon: Book I/II/III, Queen's Wish 1/2, Two Worlds, X-Tension, X: Beyond the Frontier, X2, X3 |
| Hooks by export name or import name | Gothic 3, Gothic 3: Forsaken Gods, Rune Classic (Unreal Engine 1), Two Worlds II |
| ZenGin (wsock32/winmm proxy, compiled script text keyed by source line) | Gothic, Gothic II |
| DirectDraw + GDI, or OpenGL with bitmap fonts | Geneforge 2-5 |
| GDI functions replaced through the import table | Return to Krondor, The Longest Journey |
| Resource API replacement, own line breaking | Sacred Gold |
| UTF-16 text file merged at load, subtitles over cutscenes | Arx Fatalis |
| Merged text file at load, bitmap map labels | Divinity: Dragon Commander |
| Archive directory pointed at virtual data | Dreamfall: The Longest Journey, ArcaniA |
| SCUMM and its remakes, bundled ScummVM, GrimE | LOOM, Monkey Island 1-4 |
| Lua engine, subtitles added for voice without text | Battlestations: Midway, Battlestations: Pacific |
| Own engine, text looked up by hash, image diffs | Capitalism II, Silver, The Quest, Din's Curse, Prince of Qin, Port Royale 2 |
| Glyph positions stored in saves (append-only order) | Silent Storm, Silent Storm: Sentinels |
| Asura (.asr text and fonts rebuilt in a cache) | Sniper Elite, Sniper Elite V2 |
| Override archive built on first launch | HELLGATE: London |
| Win32 SCI successor, GDI glyphs, movie subtitles | Quest for Glory V |
| Win32, movie subtitles | Betrayal in Antara |

## Newer engines
| Engine | Titles |
|---|---|
| Infinity Engine EE (no DLL, WeiDU) | Baldur's Gate EE/SoD/EET, Baldur's Gate II EE, Icewind Dale EE |
| Eclipse (override folder, TLK) | Dragon Age: Origins |
| Unreal Engine 3 (Localization folder) | Might & Magic Heroes VII |
| Custom archives, Scaleform | Might & Magic Heroes VI |
| pak priority | Heroes of Might and Magic V |
| Unity IL2CPP | Wasteland 3 |
| Unity | Wasteland 2 |
| Unity Mono + C# DLL | Fallout Shelter |
| Telltale | Back to the Future: The Game |
| Electron | Emerald Woods |
| Virtools (GDI drawing; subtitles wrap only at spaces) | Syberia |
| Virtools (the CJK font used there broke lines only at the 2-character "\n"; images live inside .syb files, so hook VxBigFile::Find) | Syberia II |
| Unity Mono (version.dll + embedded C# DLL; replace the old TMP font assets including their contents) | Syberia 3 |
| Unity 2022 Mono x64 (version.dll + embedded C# DLL, Harmony shipped with the game; display-time template translation; generated history text is translated with a DF-style template table built by extracting sentence skeletons and parts from the code (lazy loading, anchor-word index); one DLL supports several game versions by locating hook targets by name and argument signature and comparing IL member references) | Caves of Qud |
| id Tech 3 | Return to Castle Wolfenstein, RealRTCW |
| LEGO TT (ft2 fonts, DAT) | The LEGO games |
| Online games (mind the EULA) | Elite Dangerous |
| SteamStub, in-memory tables | Mystara HD |
| Unity IL2CPP, classes and methods found by name | Five Dates, Ten Dates |
| Unity Mono with Utage (text columns rewritten in memory) | Rail of Mobius |
| Unity Mono with NGUI (hard-coded English replaced at the wrap stage) | Dreamfall Chapters |
| KEX remasters and the original engines (console files and pak merged in a cache) | Quake, Quake II |
| id Tech 3 without code changes (in-memory pk3) | Quake III Arena |
| Positech engine (official translations folder, Pango) | Democracy 3 |
| SBCL Lisp image (scripts loaded through the game's own LOAD) | Jettatura |
| inkle engine (Objective-C, content replaced by index) | Sorcery! 1-4 |
