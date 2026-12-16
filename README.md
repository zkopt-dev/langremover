# langremover

A command-line tool that strips characters belonging to selected Unicode scripts from text files — useful for cleaning mixed-language corpora, logs, subtitles, datasets, and source trees.

## Features

- **18 script categories**: Latin/Alphabet, Greek, Cyrillic, Armenian, Georgian, Mongolian, Korean (Hangul), Arabic, Hebrew, Khmer, Tamil, Thai, Tibetan, Burmese, Lao, Devanagari, Gujarati, Kana
- **Single file or recursive directory** processing
- **Binary detection**: files are skipped if they contain control characters in the first 8 KB (BOM-aware) or a NUL byte anywhere in content
- **In-place editing** by default, or write to stdout with `--stdout`
- **Per-script removal statistics** and configurable output verbosity

## Installation / Build

```bash
nim c -d:release langremover.nim
```

Requires [Nim](https://nim-lang.org) (uses the standard library only).

## Usage

```
langremover <file> [options]
langremover -r <directory> [options]
langremover --list
langremover --help
```

### Options

| Option | Description |
|---|---|
| `--remove:<Script>[,<Script>...]` | Remove the selected scripts (also accepts `--remove=` and a separate-value form `--remove <list>`). Use `all` to select every script. |
| `-r`, `--recursive` | Process directories recursively (required when passing a directory) |
| `--stdout` | Print results to stdout instead of overwriting input files |
| `--show:on\|off\|all` | `on`: summary only (default) · `off`: errors only · `all`: per-file details + summary |
| `--list` | List available script names and aliases |
| `-h`, `--help` | Show help |
| `--` | Treat everything after as file paths |

### Script names & aliases

Canonical names: `Alphabet`, `Greek`, `Cyrillic`, `Armenian`, `Georgian`, `Mongolian`, `Korean`, `Arabic`, `Hebrew`, `Khmer`, `Tamil`, `Thai`, `Tibetan`, `Burmese`, `Lao`, `Devanagari`, `Gujarati`, `Kana`.

Aliases (case-insensitive) include: `latin`, `alpha`, `basiclatin`, `extendedlatin`, `english`, `hangul`, `myanmar`, `hiragana`, `katakana`, `japanesekana`, and `all`.

## Examples

```bash
# Remove all Japanese kana from a file (in place)
langremover input.txt --remove:Kana

# Recursively strip Korean + Latin characters under ./src
langremover -r ./src --remove:Greek,Alphabet

# Recursive with per-file details
langremover -r ./data --remove:Cyrillic --show:all

# Quiet mode (errors only)
langremover -r ./logs --remove:Thai --show:off

# Preview without modifying files
langremover input.txt --remove:Kana,Hangul --stdout
```

## Output

With `--show:on` (default), a summary is printed after processing:

```
═══════════════════════════════════════
Scanned files : 42
Changed files : 17
Skipped files : 3
Total removed : 5820
───────────────────────────────────────
  Korean : 4102
  Alphabet : 1718
═══════════════════════════════════════
```

With `--show:all`, each file also reports its status (`removed=N (Script=count)`, `unchanged`, or `skipped`).

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | CLI/argument error, no input, or no script selected |
| 2 | File processing error or an invalid target path (processing continues for other files) |

## Notes & caveats

- **Binary heuristic**: a file is skipped if any control character (other than `\t`, `\r`, `\n`) appears in the first 8192 bytes, or if content contains NUL. BOM-prefixed UTF-8 files are checked after the BOM.
- **Script ranges** cover the main Unicode blocks per script; some supplementary/extended blocks (e.g., certain punctuation shared between scripts) may not be included.
- Files are processed in sorted order and de-duplicated, so overlapping targets are safe.
- With `--stdout`, multiple input files are concatenated to stdout — best used with a single file or piped per-file.

## Library use

The core is exported for reuse:

```nim
import langremover

var stats: RemoveCharsStats
let cleaned = classifyAndRemove("カタカナとひらがな + English", {skKana}, stats)
echo cleaned          # "と + English"
echo stats.removed    # 10
```
