# Translation pipeline

Cases cited in parentheses come from Japanese localization work; the lessons carry over to Italian. Sources for Italian facts: [italian-notes.md](italian-notes.md).

## Standard flow
```
extract.py       source -> src.json / units.json (ID, speaker, context, max width/bytes, gender/number/article tags)
chunk(s).py      chunks in dialogue order with speakers (text/chunks/cNNN.json)
(translate)      light-model subagents (Haiku class) via Workflow: 7 agents x 4 chunks, max 20 concurrent
check_chunk.py   tokens, tags, length, untranslated, article/elision/accent lint; re-translate failures
merge.py         priority fixes.json (English key) > fixes_auto > out/; normalizes
postfix.py       postfix.tsv (term normalization, E'→È, pò→po'); * and regex allowed
make_patch.py    patch blob, data files, TLK (and a female TLK where the engine has one)
make_font.py     collect every character used (à è é ì ò ù È ’ « » …) and check glyph coverage
build.bat [test] build the DLL; make_release.py zips (refuses a test DLL)
```

## Which Italian
- **Write Italy's standard Italian** (it-IT) by default; it is what Italian-published games, platforms and Swiss Italian players read too.
- **Swiss Italian** (it-CH) differs mainly in number and currency formats (12'345.50, CHF) and in some administrative vocabulary (Natel, azione = special offer). A game rarely needs a separate it-CH build; if it does, add a postfix pass for formats and the few words, not a second translation.
- **Regional speech** is a per-character choice recorded in the sheet; use it sparingly, never as the default voice.

## Register
- **Forms:** tu (default toward the player and between peers), Lei (formal singular, 3rd-person verb, capitalized Lei/La/Le in formal writing), voi as a courtesy singular (historical, courtly, rural or southern speech; fantasy nobles and servants), Loro (formal plural, rare and stiff), Vostra Maestà / Vostra Grazia.
- **UI text:** tu, as on Steam, PlayStation and Minecraft ("Premi Invio", "Vuoi continuare?"). Microsoft's older impersonal infinitive ("Selezionare un file") reads like a manual; use it only for software-like UI, recorded in the style sheet.
- **Decide per character in the character sheet:** address form toward the player (tu / Lei / voi), formality, quirks. For medieval fantasy a workable default is tu among companions and commoners and voi toward and between nobles and superiors (BG2 EE Italian uses mostly tu, with voi for courtly speech); Lei in a fantasy court reads as modern. Whatever you choose, keep it consistent per pair of speakers.
- **An NPC addresses the player the same way in every line** unless the story changes it. Switching tu ↔ voi ↔ Lei means switching every verb, possessive, clitic and imperative (hai / avete / ha; tuo / vostro / Suo; ti / vi / La; vieni / venite / venga). Lei is easy to misread as "she" and voi as plural; tag each line with the addressee.

## Runtime-assembled text
- **Article choice depends on the next word's first sounds**, not only on gender: il cavaliere, lo scudo, lo zaino, lo gnomo, lo psionico, l'arco, l'ascia, la spada, gli scudi, gli elmi, i guanti, le frecce; un elmo, uno scudo, un'ascia, una spada. An adjective in front moves the choice: "l'elmo" but "il vecchio elmo", "lo scudo" but "il grande scudo".
- **Articled prepositions fuse:** di+il=del, di+lo=dello, di+l'=dell', a+lo=allo, in+la=nella, su+gli=sugli, da+i=dai. "Hai trovato %s" is easy; "Il potere di %s" or "Sei entrato in %s" needs the noun's article class (del/dello/dell'/della; nel/nello/nell'/nella).
- **Agreement with %s:** "%s è rotto" fails for "la spada è rotta"; adjectives and past participles follow the inserted noun ("%s è stato distrutto/a").
- **Numbers select the article too:** "l'8", "l'11", "dell'80%", "gli 11 orchi" (CLDR ordinal category "many": 8, 11, 80, 800). "il %d° livello" fails for 8 and 11.
- **Plurals:** "1 monete". Use singular/plural keys if the engine has them, else "Monete: %d". CLDR: one = exactly 1, 0 is plural, exact millions take "di" ("1 milione di monete"). Invariable nouns (i file, le città) still change their articles. In ICU MessageFormat put `select` (gender) outermost, `plural` inside, a whole sentence in every branch.
- **Word order:** Long Sword → Spada Lunga; Sword of Fire → Spada di Fuoco; possessive 's → "di X" (Raistlin's Staff → Bastone di Raistlin). Name+noun concatenation must be reordered.
- **Capitalization** of item names mid-sentence: decide one style in the style sheet (older Italian games kept Title Case: "Spada Lunga"; sentence case "Spada lunga" is the modern norm).
- **Strategies:** tags in item and name tables (`m/f/mp/fp` plus article class `il/lo/l'` or `la/l'`) with template variants (`{il}`, `{del}`, `{nel}`, `{un}`, `{-o/-a}`) resolved at draw time; whole-sentence keys rather than fragments. Generate the tags by script from the translated noun (first letters + glossary gender) and hand-check exceptions (pn, foreign words: il whisky, l'hobgoblin). Write the natural Italian sentence with its articles and agreement; do not flatten it to avoid them.
- **Player gender:** sei stato/stata, benvenuto/benvenuta, amico mio/amica mia, in NPC lines and in the player's own lines. Keep a masculine and a feminine string per gender token (BG2 EE Italian ships dialogf.tlk for this). If the engine has no token, add one in the patch: read the player's sex from the game state and pick the string at draw time. Use the gender the original gives each character.

## Before translating
- **Glossary and style sheet** fixing each speaker's register (SpellForce 2).
- **Proper nouns and context-heavy texts with a stronger model (Sonnet class), body text with the light model** (fheroes2).
- **Reuse existing translations.**
  - Sister titles by exact English match (TFTD from UFO 559 lines, HoMM1 from HoMM2 689, FiD from SF2 21,093).
  - Official Italian editions of tabletop rules, tie-in novels and earlier official releases for setting terms (Dungeon Lords). D&D: 5e Italian material (Punti Ferita, Classe Armatura, Tiro salvezza, Grado di sfida, Trucchetto) and the 2nd-edition vocabulary of the Italian Infinity Engine games (THAC0, PE, Tiri-salvezza, Neutrale Puro); pick one per series glossary, never mix editions.
  - Italian fan translation groups host patches and glossaries for many older games; same license rule as below.
  - Fan wikis (FoT, Elite), community translation mods (DA:O, Darkest Hour): **check the license and ask the authors; do not copy without permission.** If the English changed, take a line only when its % formats match.
  - Existing proper nouns beat glossary guesses (BG2EE). One series-wide glossary (classes, races, alignments, skills) for every title.
- **Length.**
  - Running text grows about 15–25%; short labels much more (W3C/IBM: +200–300% up to 10 characters). Give the translator each string's max width or bytes. Accents are 1 byte in CP1252/CP850, 2 in UTF-8.
  - Read loader limits from the exe (MOO2: over-long text aborts). Enforce fixed fields in merge (Dungeon Lords 21/31 bytes); overflow corrupts stats or crashes (Dungeon Hack).
  - Abbreviation glossary used everywhere: PF, PE, CA, FOR/DES/COS/INT/SAG/CAR, GS, CD, Liv. Keep THAC0 and XP-style English abbreviations only where the established Italian release did.
  - Too-tight limits make the model butcher terms; re-expand by regex (Stronghold). What cannot fit stays English and is listed (UA).
- **UI conventions:** buttons and commands in the tu imperative (Salva, Esci, Riprendi la partita); progress messages with a noun + "in corso" ("Salvataggio in corso…") or noun + "…" ("Caricamento..."); errors "Non è possibile + infinitive" (Microsoft avoids "Impossibile…"), drop the verb where natural ("Memoria insufficiente"); no Please/Sorry; lowercase after a colon; sentence case in labels (only the first word capitalized: "Nuova partita").
- **Hotkeys:** reassign from the translated label's letters (Esci → E, Opzioni → O, Carica → C), unique per menu, never accented letters (È, À are not single keys), mark the key in the label. Hard-coded keys are shown: "[Q] Esci". Press every key before release.

## After translating: bilingual review
**After the format checks, always check meaning against the source**; sheet and glossary first, body after. See [review.md](review.md).
- Build the character sheet before translating, from introductions, pronouns and lines.
- Decide short terms from kind, definition and usage (general-goods Plate = piatto, not armatura a piastre).

## Strings the game compares: do not translate
**Strings the game compares, stores or parses stay English; translate only at draw time.**
- **Detection:** intersect strings in scripts/data with exe constants; for each hit, check the exe: push offset then strcmp/strncmp means a keyword. List them in the builder's NEVER list (keep_en.json).
- **Cases:** Dark Sun END/CLOSE/MAP/BOOK (translated, conversations stalled); Wizardry 7 answer lists `{02}…/`; Arena's Seth temple name (same padding as the compare source); BTTF LED dates, `[empty]`, resource IDs (HoMM4 "Middle" crashed); cheat codes (MOO1/2), NPC party names (Ravenloft), "paragraph N" (Wasteland); name tables that build sprite file names (HoMM1: keep an English copy, repoint); literals merged with config keys (BaA), save names, input fields.
- **Save-folder and profile names stay English** (BG2EE: "disk full" on one reporter's PC). Accented folder names add path bugs, and an apostrophe in a folder name breaks quoting in scripts.
- **Translated labels compared with English: map back before the compare** (Arcanum follower commands).
- **Engines using a name's first N letters** for compares or file names: keep an Italian→English map (LoL voice files, Ultima V JOIN).
- **Words used as exe literals and in file I/O:** handle each use separately (Eschalon EMPTY).
- **Typed answers and passwords:** if the patch can hook the compare, accept English and Italian, case- and accent-insensitive, with or without the apostrophe. Otherwise show the keyword: "il sindaco (MAYOR)" plus "type the answer in English".
- **Riddles:** never print the answer. Check needed numbers and names survived (MM3). Multiple choice: the answer, decoys, "type it yourself" (Bard's Tale). Manual-lookup copy protection is the opposite: showing the answer is fine.

## LLM pitfalls and post-processing
- **Deduplicated short strings lose context:** E/N/S/W (Italian E/N/S/O), Space (spazio vs Barra spaziatrice), Save → "Salva" also means rescue, Open → "Aperto" (shop sign) vs "Apri", Light (luce vs leggero), "OK" → "Normale". Review short UI strings separately (ui_short.py); fix per ID (keyfix.json).
- **unify_dupes erases per-speaker, per-register and per-gender variants** (Geneforge). A line shared by several speakers must fit each of them; split it per speaker where the engine allows (Arcanum).
- **Glossary general words get over-forced** (Divine Divinity). Unify by explicit replacement, not fuzzy (DA:O Shade/Fade).
- **Names:** accents added or dropped (Hexplore dropped é); names that should stay get translated (Stone, Hawk). Restore % format case (HoMM4).
- **Lyrics may be refused**; translate by hand (DA:O). Reject fixes that drop English brand names (Elite). No quotation marks the English lacks (SpellForce).
- **"it"** → lo/la/esso/essa by the Italian noun (la spada → la), not English.
- **Italian-specific:**
  - Articles: "il scudo", "un'elmo", "un ascia", "gli" vs "i" wrong; "l'" before a consonant. Elision errors: "qual'è", "un pò", "perchè", "E'" where È fits.
  - False friends: actually ≠ attualmente, eventually ≠ eventualmente, library ≠ libreria, pretend ≠ pretendere, parents ≠ parenti (full list in italian-notes.md). Push/pull mistakes break lever puzzles: push = spingere, pull = tirare.
  - Calques: redundant subject pronouns ("Tu hai trovato", "Io sono"), redundant possessives ("Alza la tua mano" → "Alza la mano"), passive everywhere, "realizzare" for "notice" (rendersi conto), "fa senso" for "makes sense" (ha senso), English Title Case in sentences.
  - Indicative where Italian needs the subjunctive ("Credo che è…" → "Credo che sia…"; "Se venivi…" → "Se fossi venuto…" in written dialogue unless the character speaks that way on purpose).
  - Euphonic d everywhere ("ed anche", "ad un"): only before the same vowel (ed Enrico, ad Arturo).
  - Drift into Spanish or Portuguese: y, pero, muy, ñ, también, usted, hechizo, -ción, "lo que", "nao".
  - orc → Orco, but orco is also the fairy-tale ogre; keep ogre distinct (BG2 EE: Orco vs Ogre).
  - Missing accents (perche, citta, puo) usually mean an ASCII fallback in the pipeline; fix the encoding step.
- **False "keep English" detection** ("Ghost Planet 1.1" taken as a file name, HoMM2). Split long texts: empty pieces marked "-" (Gold Box).

## Check scripts
- **check_all.py:** MISSING / TOKENS / NOACCENT / MOJIBAKE / NO_GLYPH (SpellForce 2). Lints (articles, elision, accents, Spanish drift, false friends, agreement): lists in [review.md](review.md); name_scan.py, glosscheck.py for spelling variants.
- **English left:** scan_gap.py, cache_scan.py. **Overflow:** texttest.py (every string through width, wrap, draw).
- **qa_text.py:** conditional prompts, quantity fragments, color spans (Eschalon). *_slots.py: shared pointers.

## Voice and movie transcription
- faster-whisper with word timestamps; re-run some videos with VAD off.
- movie_words.py → movie_units.py (FIX dictionary) → hand translation into movies_it.txt → movie_build.py → gen_moviesub.py (FoT, SpellForce, KOTOR, DeathKeep).
- Subtitle norms (Netflix Italian; details in italian-notes.md): 2 lines of 42 characters, 17 characters per second, "- " for two speakers, one … character, numbers one to ten in words.
- Never split article/noun, preposition/article, noun/adjective, first name/surname, auxiliary/participle, clitic/verb or negation across lines.

## Review builds (for helpers)
- F12 toggles English/Italian and shows bilingual-table IDs (MOO2, BaA). ID tags in short fixed fields crashed; test save/load.
- Review code inside `#review{ }` markers, stripped at release (pkg.py); rebuild the normal version afterwards.

## Post-release fixes
- `fixes.json` (English key, highest priority). If re-extracting shifts IDs, add via fixes (HoMM6). Per-key overrides (keyfix.json); output without overrides must stay byte-identical (HoMM7).
- Translation in a UTF-8 TSV outside the DLL: players can fix it, fewer AV false positives (W3, Darkest Hour).

## Template and list pitfalls
- **Strip placeholders before testing "English left?"** `$day`, `=name=`, `*x*` counted as English and good templates were discarded (CoQ).
- **Reorder "A, B and C" → "A, B e C" only when every item is translated.** Passing capitalized words as names turned "Save and Quit" into "Save, Quit". Italian uses no comma before "e" in a list.
