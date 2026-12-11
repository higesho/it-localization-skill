# Encoding, fonts, glyphs, and line breaking

> The game titles cited in parentheses come from earlier Japanese localization work. The engine lessons carry over; the Italian-specific parts are written for Italy's Italian (it-IT), with Swiss Italian (it-CH) noted where it differs. Sources: [italian-notes.md](italian-notes.md).

## Character set to support
- **Letters:** à è é ì ò ù and the capitals À È É Ì Ò Ù. That is 12 glyphs beyond ASCII and covers almost all Italian text. È is the capital that matters most: every sentence that starts with "È" needs it.
- **Occasional letters:** í ó ú (some publishers mark closed vowels: "pésca"), î (old plurals: principî), and foreign names (Müller, Björn). Budget them only if the script uses them; scan to find out.
- **Apostrophe:** the elision apostrophe is everywhere (l'arma, un'ascia, dell'oro, po'). Decide per title: ASCII ' (safe in every font) or typographic ’ (needs a glyph, and breaks code that splits or searches on '). Never mix them inside one build.
- **Symbols:** « » (CLDR and much Italian print; Netflix uses " " with ' ' inside), “ ”, ellipsis … (or three dots), en/em dash for dialogue and asides (Microsoft forbids the em dash in UI; books use it), º ª for ordinals (1º, 1ª; the degree sign ° is a common stand-in, even in official D&D text), € and the no-break space. Straight ASCII quotes are an acceptable fallback; decide once per title and record it in the glossary.
- **Scan the whole translation** (including strings that live in the exe) for every character outside the planned set, and fail the build on any miss. A single unplanned character shows up as a blank or a garbled glyph (LEGO SW).

## The "E'" fallback
- **Correct Italian writes È, À, Ì, Ò, Ù as accented capitals.** "E'" is a typing workaround (the Italian keyboard has no key for È), common in old software and still found in shipped games: the Italian BG2 EE text mixes "E'" and "È", and its all-caps labels write "CAPACITA'".
- **Use the accented capital whenever the font can carry it.** Fall back to E' only when the font has no free slot and no room for an accent above the capital, and then use it everywhere, including all-caps labels (CITTA', PIETA'). Record the choice in the glossary and on the release page.
- **Never use É for È** in running text: the accent direction is wrong (È is grave). If CP437's É (0x90) is the only capital available, it is still the wrong letter; draw È instead.

## Choosing the byte encoding
- **Start from what the game's text path and font actually support**, not from what the OS supports. Dump the font and test one string with each candidate letter before writing anything.
- **UTF-8 / UTF-16 engines** (Unity, Unreal, Infinity EE, Electron, most modern code): the encoding is solved; only glyphs may be missing from the atlas.
- **Windows cp1252 / Latin-1 games:** every Italian letter fits (à E0, è E8, é E9, ì EC, ò F2, ù F9, À C0, È C8, Ì CC, Ò D2, Ù D9). Latin-1 lacks “ ” ’ — … (they sit in cp1252's 0x80–0x9F), so check which one the code really uses; the typographic apostrophe ’ is the usual casualty.
- **DOS games and CP437:** CP437 has every lowercase Italian letter (à 85, è 8A, é 82, ì 8D, ò 95, ù 97) and É, but no À È Ì Ò Ù. Options:
  - CP850 (the default DOS code page for Italy and Switzerland) adds À B7, È D4, Ì DE, Ò E3, Ù EB while keeping the lowercase letters at their CP437 bytes. It replaces some box-drawing and Greek/math glyphs in 0xB5–0xFF, which matters only for the VGA text-mode font; graphics-mode games draw from their own font table, whose layout is the real encoding.
  - Since the lowercase letters often already exist in a CP437-derived game font, the usual job is only to add 5 capitals (or just È) in free slots.
- **Custom mapping into free slots** when the font is ASCII-only or the high half is taken:
  - Exclude every code the engine treats specially: string terminators, color and hotkey markers, format characters (`%`, `^`, `@`, `~`), 0xFF and other sentinels (Ultima V lost an NPC action code that was written as 0xFF), codes that skip the following byte (MOO2's 0x1F), tile and rune codes that share the range (Ultima II, Ultima V).
  - Prefer the same codes as cp1252/Latin-1 or CP850 when they are free; that keeps the text files readable in an ordinary editor.
  - Italian needs few slots: 6 lowercase + 6 capitals, often fewer. Assign them statically (MM2, Stronghold); a dynamic glyph ring (Gold Box, Krynn, Wasteland) is rarely needed.
  - A 7-bit or 6-bit packed alphabet has no room at all; use an escape code, or the E' fallback with the decision recorded per title (Krynn's 7-bit text).
- **Freeze the mapping in a file (codes.json).** If a rebuild reassigns codes, names stored in save files turn into garbage (BaA, Apocalypse).

## What the game's own text code breaks (search for all of it)
- **Case conversion:** toupper/tolower, CharUpperBuff, `add/sub 0x20`, per-byte uppercase tables. In the C locale accented letters stay lowercase ("CITTà"); `sub 0x20` happens to work for Latin-1 letters (è 0xE8 → È 0xC8) but garbles CP437 and custom codes. Find every call site and patch it to a correct table or a no-op (HoMM1/2, ToEE, Apocalypse, Dungeon Lords).
- **Signed bytes:** `movsx`, signed `isalpha`/`isalnum`, `cbw` make 0x80 and above negative, so accented letters index outside tables or count as separators. Change to `movzx` or route every site through a callback (Menzoberranzan had 11 sites; HoMM4, Krynn).
- **The apostrophe as a delimiter:** formats that quote with `'` (SQL-like tables, INI values, script literals, CSV with ' quoting) break on "l'arma". Escape it, use ’ if the font has it, or check the parser.
- **MultiByteToWideChar(CP_ACP)** and the A-family APIs depend on the player's system code page. They work on an Italian Windows (1252) and break on other locales or with the UTF-8 beta option. Pass 1252 (or 28591) explicitly (Divine Divinity, ToEE). Save and file names built from player text need the same care (HoMM3 had to move to W APIs).
- **C-locale `wcstombs` / `wctomb`:** non-ASCII becomes empty or "(null)" (FoT, SpellForce).
- **Input filters:** name entry often accepts only A–Z. The Italian keyboard types à è é ì ò ù directly (no dead keys needed), but games reading scan codes or WM_KEYDOWN get the US key instead (è arrives as `[`). Either widen the filter and read WM_CHAR, or keep entry ASCII-only and say so on the page.
- **Sorting and comparison:** strcmp sorts È after Z; case-insensitive compares miss accented pairs. Matters for sorted lists and for typed commands or passwords the game compares (keep compared words untranslated unless the comparison is patched too).
- **Fixed-byte copies:** strncpy, `%c%c%c`, "first 3 characters of the name" truncate mid-character in UTF-8. With one-byte codes they are safe but can still collide (Chierico/Cavaliere both become "C"). Check every slice and guard it with a build-time assert (MM2, MM3, Stronghold).
- **Shadow passes:** engines that draw the text several times for a shadow or outline must apply the mapping on every pass (MOO2).

## Supplying glyphs
- **Draw into the existing bitmap font, matching its style:** same cell, same stroke weight, same shadow or outline. Make the font draw the glyph through the game's own routine so color and shadow come for free (HoMM4, Divine Divinity's shadow font). To get the text color, draw a known glyph once and read the pixels back (Interceptor).
- **Compose at draw time when slots are scarce:** draw the base letter, then a grave or acute accent as a small overlay at a per-letter offset. Italian needs only two accent shapes, so this is cheap.
- **Accented capitals need headroom.** An 8px cell may clip È À. Options, in order of preference:
  1. Shorten the capitals by one pixel in the whole font so accents fit.
  2. Squeeze the accent to one pixel high, or let it touch the letter.
  3. Raise the line height if the layout allows (and fix everything positioned from it; see below).
  4. Last resort: the E' fallback (above), consistently and documented. Never drop the accent silently (CITTA).
- **Atlases (modern engines):**
  - Add glyphs per texture and recalculate the UVs of the original glyphs (SpellForce). Enlarge the font page (Dragonshard), merge pages at runtime (Enforcer), or composite into an existing font (Elite's DefineFont3).
  - Enlarging the font file overflowed a fixed buffer; leave the file alone and swap the font in at the setup function. Fill unused cells with space records; zero-width records broke loading (Demon Stone).
  - GL: keep a glyph cache per context, use a reserved texture-name range, and regenerate when widths change (KOTOR).
  - After building an atlas, decode it and compare it with the original; new glyphs must not overlap existing ones (LEGO LOTR).
- **Runtime OS fonts** avoid distributing a font at all (TMP CreateFontAsset in W3, CreateDynamicFontFromOSFont in Fallout Shelter).
- **Missing glyphs often fail silently:** the game skips the character, prints "?", or falls back to an English font. Test every planned letter in every font size the game uses (Grimoire).

## Fonts (free licenses only)
- **Only SIL OFL or similarly free fonts** for anything distributed: glyphs drawn into bitmap fonts, atlases, and re-rendered images. Never Windows or other commercial fonts. Credit the font and include OFL.txt.
- **High-resolution text and images:** Noto Sans / Noto Serif, Source Sans 3, PT Sans / PT Serif, Fira Sans, Titillium Web all cover the Italian set and the typographic punctuation.
- **Small pixel sizes:** drawing the few extra glyphs by hand in the game's own style usually looks better than swapping the font. If a replacement is needed, check the license and the coverage; many pixel fonts are ASCII-only. GNU Unifont (OFL) covers everything at 8x16.
- **DOSBox high-resolution overlay** (Drakkhen, Arena, MOO1): rarely needed, but an option when an 8px font cannot hold accented capitals; draw sharper glyphs over the scaled output at recorded positions.

## Advance widths and metrics
- **Proportional fonts need width-table entries** for every new glyph; a missing entry often defaults to 0 (letters overlap) or to the full cell (gaps). The apostrophe needs a narrow advance, or "l' arma" looks spaced.
- **Know who adds letter spacing.** Some engines advance by ink width (Infinity EE); some add their own spacing on top of the advance (LEGO ft2). Set the advance accordingly.
- **Baselines:** Scaleform places the baseline at hhea ascent; without adjusting ascent/descent, accents on capitals and descenders were clipped (HoMM6).

## Text expansion and layout
- **Italian running text is about 15–25% longer than English**, much more in short UI labels (W3C/IBM: +200–300% up to 10 characters). This, not encoding, is the main layout problem. Short English commands become phrases ("Inventory" key → "Apri o chiudi l'inventario" in Minecraft).
- **Detect overflow, don't guess:** log each drawn string with its box width, list the overflows, then check them at full size in screenshots.
- **Fixes, roughly in order:** rephrase shorter (with the translator), allow an extra line, widen the box when the layout is data-driven, condense the font or reduce letter spacing, shrink the em until it fits and clip to the window so nothing disappears (Arcanum).
- **Two wrap functions:** if one measures the box and another draws, patch both, or the last line gets cut (Al-Qadim).
- **Changing line height** means fixing everything positioned from it, such as button y coordinates (EoB1).
- **Abbreviations** for tight fields: cut after a consonant with a period (Impostaz., Liv., Esp., Att., Dif., Q.tà). Common game abbreviations: PF (Punti Ferita), PE (Punti Esperienza), CA, FOR DES COS INT SAG CAR. Keep each abbreviation in the glossary and use it everywhere, so the same word is never abbreviated two ways.
- **Concatenated strings:** templates like "%s %s %s" assume English word order and no gender. Reorder (adjective after noun: "Spada Lunga"; "Sword of Fire" → "Spada di Fuoco") and give the parts gender/number/initial-sound tags so the template can pick the article (Beyond Divinity, Divine Divinity, SpellForce 2; see translation.md).

## Line breaking
- **Space-based wrapping usually just works.** No kinsoku rules and no inserted break spaces are needed.
- **Never break after an elision apostrophe:** "l'" / "arma" on two lines is wrong. If the wrap treats `'` as a break point, patch it.
- **Hyphens:** games rarely hyphenate Italian; if the engine hyphenates, it must follow Italian syllables (ca-sa, ar-ma), which English patterns do not. Turning hyphenation off is the safe choice.
- **Bytes vs characters:** wraps that count bytes break UTF-8 lines early (each accented letter counts as 2) and can split a character in half. Patch the count, or measure in pixels.
- **Hard line breaks:** some engines stop auto-wrapping when a string contains `\r\n` (LEGO); keep the original newline convention.

## Numbers, dates, ordinals
- **Only if the engine formats them itself; otherwise leave the game's output alone.**
- it-IT: decimal comma, thousands dot, no grouping for four digits (1234,5 but 12.345,5; CLDR minimumGroupingDigits 2). it-CH: 12'345.5 with an apostrophe and a decimal point.
- Currency: 1.234,56 € (it-IT), CHF 1'234.56 (it-CH). Percent: 50%.
- Dates: D/M/Y, dd/MM/yy (31/12/26); it-CH dd.MM.yy. Long dates "5 dicembre 2026"; months and weekdays lowercase. Time 24-hour, 18:30 (also 18.30 in prose).
- Ordinals 1º, 1ª (° is a common stand-in). A number after an article changes it: "l'8", "l'11", "dell'80%"; a template "il %d" breaks for 8, 11, 80, 800 (CLDR ordinal category "many").
