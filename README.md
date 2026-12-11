# it-localization — Italian game localization patch skill

> A combined edition that covers all 13 languages, with any of them as the source or the target, is at [game-localization-skill](https://github.com/higesho/game-localization-skill). Overview of all editions: https://higesho.github.io/ja/skills/

A guide for building Italian translation patches for English PC games, written as a Claude skill (`SKILL.md` plus reference files). It targets Italy's standard Italian (it-IT) and notes Swiss Italian (it-CH) where formats or words differ.

It is derived from [jp-localization-skill](https://github.com/higesho/jp-localization-skill), which collects the techniques, decisions and pitfalls from localizing about 100 English PC games into Japanese, from DOS/DOSBox titles to native Windows games and newer engines (Unity, Unreal, Infinity Engine EE, Electron and others). The engine-level parts (finding text, injection, test harnesses, release checks) carry over directly. Encoding, fonts, layout and grammar have been rewritten for Italian: accented letters and the capital È (and the old E' workaround), the elision apostrophe, 15–25% text expansion, article choice (il/lo/l'/la) and articled prepositions in runtime-assembled text, gender/number agreement and player-gender strings, and register (tu/voi/Lei).

*Una guida (in inglese, con esempi in italiano) per creare patch di traduzione in italiano di videogiochi per PC in inglese.*

## Contents

| File | What it covers |
|---|---|
| `it-localization/SKILL.md` | Rules and the overall workflow |
| `references/investigation.md` | Identifying executable formats and engines, finding text and fonts, DOSBox build differences, SteamStub, editions, copy protection |
| `references/injection.md` | Injection methods in order of preference, choosing a proxy DLL, string relocation, rebuilding resources, engine-specific runtime hooks, movie subtitles |
| `references/encoding-fonts.md` | Italian character set and code pages, the E' fallback, adding glyphs to game fonts, what the game's own text code breaks, text expansion and layout, line breaking, numbers |
| `references/translation.md` | Extract → parallel LLM translation → merge → normalization pipeline, it-IT vs it-CH, register, articles and agreement in assembled text, strings that must not be translated, LLM pitfalls, check scripts, transcription |
| `references/review.md` | Bilingual review after translation: line-by-line comparison, character sheets and glossary errors, article/elision/agreement lints, what not to apply |
| `references/italian-notes.md` | Sourced facts: spelling and typography, articles, address forms, Microsoft/Netflix style rules, game and D&D terms, CLDR formats, code pages, keyboards, Swiss Italian |
| `references/testing.md` | Background input injection, screen capture, drawn-text logs and automatic comparison, common traps, cleanup |
| `references/release.md` | Pre-release checklist, package contents, handling bug reports, recurrence-prevention table |
| `references/title-index.md` | Index of cases by engine and technique |

(`references/` means `it-localization/references/`.)

`source-notes/it-as-source.md` (outside the skill folder) collects notes for the opposite direction: translating a game made in Italian into other languages.

## Usage

- **Claude Code**: put the `it-localization` folder in `~/.claude/skills/` or in a project's `.claude/skills/`. Claude loads it for requests such as "translate this game into Italian".
- **Claude apps (claude.ai etc.)**: zip the `it-localization` folder and add it with the skill upload feature.
- It also works as a plain manual for people.

## Notes

- The cases cited in the references come from Japanese localization work. The engine techniques transfer, but always verify on the actual game and edition.
- Respect each game's EULA and copyright when making and distributing patches. Do not ship the original program or data, and use only fonts whose license allows it. Be especially careful with games that have online features.
- Respect the licenses of existing official and community translations; use them for reference only unless you have permission.
- Script and folder names (`extract.py`, `win.py`, `_it/` etc.) are working names from the original projects. This repository contains no tools.

## License

[CC0 1.0 Universal](LICENSE): free to use, modify and redistribute.
