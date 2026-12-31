# boboq

boboq exists because srgb hotspot on color values kept going wrong in our scripts.

boboq - srgb hotspot for color values, in Python


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/paz
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m boboq sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Motivation

It is easy to assume this is solved. It is not: alpha may be written as 0-1 or as a percentage, while WCAG contrast uses relative luminance, not perceived lightness.

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- Named CSS colors differ slightly from X11 names with the same spelling.
- HSL lightness is not perceptually uniform; OKLCH is closer.

## Questions

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness. Hex colors come in 3, 4, 6 and 8 digit forms. SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling. HSL lightness is not perceptually uniform; OKLCH is closer.

## Sample output

```
boboq [note] color #1: alpha may be written as 0-1 or as a percentage
boboq [note] color #2: WCAG contrast uses relative luminance, not perceived lightne
boboq [note] color #3: hex colors come in 3, 4, 6 and 8 digit forms
boboq [note] color #4: sRGB values are gamma-encoded, so averaging them darkens the
boboq [repair] color #5: named CSS colors differ slightly from X11 names with the sam
boboq [pass] color #6: HSL lightness is not perceptually uniform; OKLCH is closer
boboq [note] color #7: alpha may be written as 0-1 or as a percentage
boboq [note] color #8: WCAG contrast uses relative luminance, not perceived lightne
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
