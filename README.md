# /jlpt — JLPT N3–N1 practice generator

A Claude Code slash command that generates original JLPT-style practice
questions (vocab, kanji, grammar, reading, or a mixed mock set), calibrated
to N3/N2/N1 difficulty, with an answer key and explanations.

This repo is self-contained for the text-based sections (vocab, kanji,
grammar, reading, mock) — `jlpt.md` has no external file/script
dependency for those. There is no chain-mode or standing-directive
dependency at all for `/jlpt`; unlike `/jp`, everything it needs is inside
`jlpt.md`.

## Requirements
- [Claude Code](https://docs.claude.com/claude-code) installed and working
  (i.e. `~/.claude/` exists on your machine).
- Nothing else, for vocab/kanji/grammar/reading/mock.

## Not included: listening (聴解) mode

The original version of this command drove a companion script
(`jlpt-listen.sh`/`jlpt-listen.py`) that plays two-speaker audio dialogues
using **macOS's built-in `say` command** with the Kyoko/Otoya Enhanced
voices. That script is macOS-only — there's no `say` on Linux — so it is
**not part of this repo** and won't work on Arch (or any non-macOS system)
without a full rewrite against a different TTS backend (`espeak-ng`,
`piper`, a cloud TTS API, etc.).

`jlpt.md` already accounts for this: if you ask for `/jlpt <level>
listening` and the script isn't present, it will tell you listening mode
isn't available on this machine and offer the other sections instead,
rather than trying to fake the drill inline. No setup is needed to get
that graceful fallback — it's already the documented behavior.

If you want listening drills on Arch eventually, that's a separate,
from-scratch project: write a script that generates/plays audio via a
Linux-native TTS tool and wire it into the same `bash <script> <LEVEL>`
/`--reveal`/`--replay`/`--status`/`--reset`/`--recycle` interface `jlpt.md`
expects, then update the paths in `jlpt.md`'s Listening section to point
at it.

## Install

1. Clone this repo wherever you like on your machine, e.g.:
   ```bash
   git clone <your-repo-url> ~/dev/jlpt
   ```

2. Register it as a Claude Code command by symlinking it into
   `~/.claude/commands/`:
   ```bash
   mkdir -p ~/.claude/commands
   ln -s ~/dev/jlpt/jlpt.md ~/.claude/commands/jlpt.md
   ```
   A symlink means future `git pull`s in this repo update the live command
   automatically. Copying `jlpt.md` directly into `~/.claude/commands/`
   also works, but you'll need to re-copy it after every update.

3. Restart Claude Code (or start a new session) and confirm it's picked up:
   ```
   /jlpt N3 grammar 3
   ```
   If that returns three grammar questions followed by an answer key,
   you're set.

## Usage

```
/jlpt <level> [section] [count]
```

- **Level** (required): `N3`, `N2`, or `N1`. Omit it and you'll be asked
  before anything is generated.
- **Section** (optional, default 文法/grammar): `vocab`/語彙, `kanji`/文字,
  `grammar`/文法, `reading`/読解, `listening`/聴解 (see caveat above), or
  `mock` for a mixed mini-set across 語彙・文法・読解.
- **Count** (optional, default 5; `mock` does ~3 per section).

Examples:
```
/jlpt N2 grammar 5
/jlpt N1 reading
/jlpt N3 mock
```

Questions are generated fresh every time — never reproduced from real
exam material — and calibrated strictly to the requested level. Output
format:

1. All questions presented first, test-style, with 4 numbered options
   each. No furigana or readings on tested words (that would give the
   answer away).
2. A divider: `═══ 解答・解説 ═══`
3. For each question: the answer number, kana reading of the key word(s),
   a natural English gloss, and a short explanation of why it's correct.
