# Bilingual review (meaning check after translation)

Cases cited in parentheses come from Japanese localization work; the lessons carry over to Italian.

**Before release, compare the translation with the source line by line.** Format checks (length, encoding, tokens, untranslated text, glossary application) find no meaning errors at all. A title shipped without this step had to be fully re-reviewed after players reported errors (Spiderweb Software RPGs).

Error rates found by review (a title of ~18,000 sentences):
- Body text: ~1.2%
- Per-character notes (character sheet): ~4.5%

One error in the character sheet or glossary spreads to many lines and names, so fix those before the body text.

## Sources of errors (cut them off at translation time)

### Character sheet
- **Notes written by the first agent and inherited by later ones spread errors.** With parallel chunks, the first agent guesses the character from a name and a few lines without the introduction; later agents conform, and the error runs through the whole game.
  - Example: an innkeeper woman became a "haughty scholar"; a fortress's chief administrator became a "timid young apprentice", and that voice entered dozens of lines.
  - In Italian the damage is larger: a wrong gender changes every self-referring adjective and participle (stanco/stanca, sono andato/andata, grato/grata), and a wrong address form changes every verb, possessive and clitic.
- **Build the sheet before translating, from evidence, with a stronger model.** Decide from:
  1. The introduction: the narration at first appearance ("A tall, matronly woman ...").
  2. Counts of he / she pronouns in narration.
  3. All of the character's lines (at least the original manner: polite or coarse, broken speech).
- **Record per character:** gender (write "unknown" explicitly), how they address the player (tu / voi / Lei), own formality, regional colouring if any, quirks. No gendered self-agreement and no voi, dialect or coarse slang for a character without evidence.
- **Do not group characters by English name alone.** Use "file (town) + name"; different people share names.
  - Examples: mayors of different towns, multiple ghosts or statues, a merchant and a mayor with one name.
  - One speaker code may be shared by many townsfolk. Split the code by file or town where possible; otherwise write for the speakers who actually use the line and list the exceptions for hand fixes.

### Glossary and names
- **Decide short words from kind, definition source and usage.** A name plus one example is not enough.
  - Examples: general-goods Plate translated as "armatura a piastre" (should be piatto), general-goods Scales as "scaglie" (bilancia), Divine Host as "ospite divino" (schiera).
  - Comments in item definitions ("crap items", "junk") and presence in ability lists are clues.
- **Do not fix homographs to one glossary translation** (Ward = rank title vs magical ward; Bolts = quadrelli vs fulmini). Translate each name-field entry separately.
- **Record each term's gender and article class** (lo scudo, l'ascia, gli elmi): runtime templates and the agreement lint depend on it.
- **Shortening a name to fit a limit is fine; replacing it with another word or cutting letters into a different name is not.**
  - Not allowed: Drake → "Drago"; Glantris → "Glatris".
  - Always keep personal names; shorten the title ("Trinket Mage Pryss" → "Maga Pryss" is fine; "Maga dei Ninnoli" loses the name). The sheet decides mago/maga.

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
  - number of lines and sample translations (IT examples), including the address form and self-agreement actually used
- **Glossary job:** per term:
  - English, current translation, gender and article class
  - kind (person, monster, item, ability, quest name, in-text term)
  - length limit and abbreviation, if any
  - definition notes (comments in definition files)
  - usage examples
- **Body job:** in dialogue order.
  - At the top: the sheet entries for characters in that range and the glossary table.
  - Each unit: `@key [kind] {speaker}` with EN / IT, the length limit, and a hint whether it is a fragment displayed joined to its neighbors (runtime-assembled, %s with unknown gender or article class).
  - Identical source + identical translation listed once; a fix applies to all.
  - Add mechanical suspicions as `Note:` lines (see the lint lists below). Tell the reviewer to check each one and fix only real errors.

### 2–3. Parallel review
- Reviewers are a stronger model (Sonnet class). Do not have the light model review its own output.
- Run about 15 in parallel; start the next as each finishes.
- Reviewers return only the fixed units as JSON.
  - Shape: `{"key", "type", "why", "it"}`
  - `type`: meaning / omission / addition / register / speaker / term / fragment / agreement / article
  - `it`: the full text of the fixed unit
- Check returned JSON with a script: key exists, token rules, length limit, delimiter count, leading/trailing whitespace, missing accents, apostrophe style.

### 4. Human check and apply
- **meaning / omission / addition / speaker / fragment: read all, with source, old and new side by side.**
- register / term / agreement / article: read the list of reasons (why), open the source only for doubtful ones.
- Rejected fixes go to a reject list; hand rewrites to a manual list that beats reviewer output. Log what was applied; back up first.
- **If the glossary overrides body text, fix the glossary entry too.** Glossary-locked strings (quest names etc.) revert otherwise.
- After applying, redo format checks, lints, term propagation and the build.
- State in the release notes that the text was checked against the source, and the main error types.

## Mechanical flags for Italian (`Note:` lines and post-checks)
- **Articles and elision:**
  - `\bil\s+(s[bcdfghlmnpqrstvz]|z|gn|ps|x)`, `\bi\s+(s[bcdfghlmnpqrstvz]|z|gn|ps)` (il scudo, i zaini), and the same for del/al/dal/nel/sul/un (`\bun\s+(s[^aeiou]|z|gn|ps)`).
  - `\b(lo|uno|dello|allo|dallo|nello|sullo)\s+[bcdfghlmnpqrtv][aeiou]` (lo cavaliere).
  - `\bun'\s*[a-z]` followed by a masculine noun from the glossary (un'elmo), `\bun\s+[aeiou]` followed by a feminine noun (un ascia).
  - `\bl'\s*[bcdfghlmnpqrstvz]`, `\b(il|la|lo)\s+[aeiouàèéìòù]` (la arma, il elmo; "lo iato", "lo ione" are correct: review).
  - `\bgl'`, `qual'è`, `\bun pò\b`, `\bpò\b`, `perchè`, `poichè`, `benchè`, `affinchè`, `\bnè\b` (all take é).
  - `(^|[.!?]\s+|["«]\s*)E'\s` and `[A-Z]{2,}[AEIOU]'(\s|$)` where the font has È/À (E' fallback leaked or was not needed).
  - `\b(ed|ad|od)\s+[^aeiouAEIOU]` (ed anche, ad un: euphonic d before a different vowel or a consonant).
- **Agreement vs sheet:** female speaker with masculine self-agreement (`\bsono (stato|andato|pronto|stanco|grato|sicuro)\b`, "Grazie, sono lieto") or the reverse; tu, voi and Lei mixed in one speaker's lines (`\b(sei|hai|puoi|vuoi)\b` together with `\b(siete|avete|potete|volete)\b` or `\b(Lei|Suo|Sua|La prego)\b`); %s followed by a gendered participle or adjective, or preceded by a fused article (del/dello/della/nel/nella/al/allo/alla/sul/sulla/dal/dalla %s).
- **Spanish and Portuguese contamination:** standalone y, pero, muy, ñ, ¿ ¡, también, usted, hechizo, ahora, "el"/"los" as articles, -ción; não, você, -ção. Skip tokens and variables (y as a coordinate).
- **False-friend pairs** (EN word → IT word in the same unit): actually/attualmente, eventually/eventualmente, library/libreria (review only: Steam calls a game collection "Libreria"), sensible/sensibil-, pretend/pretend-, parents/parenti, argument/argoment-, educated/educat-, confront/confront-, realize/realizz- (review only: "realizzare un sogno" is fine).
- **Missing accents:** perche, citta, puo, gia, piu, cosi, liberta, verita, e' as a word inside a sentence. Many hits mean an ASCII fallback in the encoding or font step; fix the pipeline, not the lines.
- **Calques:** sentence-initial "Tu" / "Io" before a conjugated verb; "la tua mano / la tua testa" after a reflexive or body-part verb; English Title Case inside sentences (`\b[A-Z][a-z]+ [A-Z][a-z]+ [A-Z][a-z]+\b` outside names).
- **Length and abbreviations:** same abbreviation for the same term everywhere (FOR, not FRZ in one screen); counts of each spelling variant of a name or term.

## What to put in the reviewer instructions
- The goal is fixing errors, not polishing wording to taste. When unsure, do not submit.
- No skimming. Read 250 lines at a time to the end; for each unit map every EN clause, subject, object, negation and number to IT.
- Errors to catch:
  - **Polysemy and syntax misreadings.** "Haste is requested" (hurry, please) → "Si richiede Velocità" (spell name); "So I gathered" (so it seems) → "Così ho raccolto"; "more than one space" (two or more squares) → "più di uno spazio".
  - **Subject/object reversal.** "You know what I know", "If I were you".
  - **Negation, wish and certainty confused.** "I hope ..." → "dev'essere ..."; "You can't return" → "Non hai bisogno di tornare".
  - **Literal idioms.** "as far as I can throw one"; "rolls her eyes" → "rotola gli occhi" (alza gli occhi al cielo).
  - **Onomatopoeia misread.** "Hawk! Ptooo!" (hawking and spitting) → "Falco!".
  - **False friends**, and **"it" given the English gender** instead of the Italian noun's (la spada → la).
  - **Omitted sentences and additions** not in the source.
  - **Speaker swaps:** player-side lines translated as NPC lines.
- Register: the sheet is the authority, narration's he/she overrides it. Party lines follow the player character's gender through a gender token (add one in the patch if the engine lacks it). Narration does not address the party in a register that contradicts the style sheet.
- Before applying a sheet entry to a same-named character, confirm identity from the introduction or location.
- Respect length limits and token rules. When fixing register, fix every pronoun, verb form, possessive, clitic and imperative in the line (hai / avete / ha; tuo / vostro / Suo; ti / vi / La; vieni / venite / venga).
- Do not "fix" correct forms: "ad esempio", "un po'", "qual è", the masculine "un" before a vowel (un elmo), a deliberate E' fallback recorded in the style sheet, voi as a singular courtesy form.
- Final reply: count, breakdown by type, keys of the 3 most serious fixes only (no full text).

## Fixes not to apply
- Register fixes applied to a different character with the same name (giving a young female ghost another ghost's courtly voi).
- Names over the length limit; fixes that cut letters from a name or replace part of it with another word.
- Fixing a homograph general word to one glossary translation.
- Changing the spelling of only some entries so they no longer match the rest (if some entries cannot be fixed within limits, keep them all consistent).
- With English-keyed lookup, rewording a one-word shared fragment (verb "break" in DidX, standalone "more"/"less") for one context; every other use of that English changes too. Same for adding an article or gender ending to a fragment inserted at run time.
- Rewriting a line shared by both player-gender paths into one gender.
- Conforming to general words in an auto-built bilingual table (capitalized ordinary words: Great, Around, A rope). Build those tables only from proper-noun-like terms: multi-word, all-capitalized entries.
- Conforming to bilingual tables that disagree with each other (Freehold vs Yd Freehold translated differently). Count which form dominates the current text, pick one, unify via manual.json (Caves of Qud).
- "Corrections" toward a corporate house style the style sheet did not choose (impersonal infinitives replacing tu imperatives, em dashes removed from dialogue).
- Reviewer Italian that reads unnaturally. Where English leaves gender or relation open (cousin, friend, sibling, singular they), decide in Italian, record it in the sheet, and rewrite the line by hand.
