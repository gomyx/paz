# lufaw

lufaw checks color values for clut triage problems and prints a short, stable report you can diff in CI.

lufaw - clut triage for color values, in Python


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Motivation

The short version: WCAG contrast uses relative luminance, not perceived lightness. Also, hex colors come in 3, 4, 6 and 8 digit forms.

## Getting it

```sh
pip install git+https://github.com/gomyx/paz
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m lufaw sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## What it catches

- HSL lightness is not perceptually uniform; OKLCH is closer.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- Named CSS colors differ slightly from X11 names with the same spelling.
- Alpha may be written as 0-1 or as a percentage.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.


## Known gaps

Malformed colors are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. Hex colors come in 3, 4, 6 and 8 digit forms. HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
lufaw [repair] color #1: WCAG contrast uses relative luminance, not perceived lightne
lufaw [note] color #2: hex colors come in 3, 4, 6 and 8 digit forms
lufaw [repair] color #3: HSL lightness is not perceptually uniform; OKLCH is closer
lufaw [repair] color #4: sRGB values are gamma-encoded, so averaging them darkens the
lufaw [pass] color #5: named CSS colors differ slightly from X11 names with the sam
lufaw [note] color #6: alpha may be written as 0-1 or as a percentage
lufaw [repair] color #7: WCAG contrast uses relative luminance, not perceived lightne
lufaw [repair] color #8: hex colors come in 3, 4, 6 and 8 digit forms
lufaw [repair] color #9: HSL lightness is not perceptually uniform; OKLCH is closer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
