# goxan

goxan is a Python utility that inspects URLs for slashes leak issues and returns a precise exit code.

goxan - slashes leak for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Motivation

The short version: the WHATWG URL standard and RFC 3986 parse some inputs differently. Also, a path of /a/../b normalizes to /b, which some proxies skip.

## Running it

```sh
python -m goxan sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Query parameter order is not significant to most servers but breaks naive caching.
- Default ports (80, 443) are usually dropped in canonical form.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Getting it

```sh
pip install git+https://github.com/gomyx/paz
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N URLs |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip. Query parameter order is not significant to most servers but breaks naive caching. Default ports (80, 443) are usually dropped in canonical form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Internationalized domain names are compared in punycode form.

## Sample output

```
goxan [note] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
goxan [note] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
goxan [repair] URL #3: query parameter order is not significant to most servers but
goxan [note] URL #4: default ports (80, 443) are usually dropped in canonical for
goxan [repair] URL #5: percent-encoding is case-insensitive in hex digits but many 
goxan [pass] URL #6: internationalized domain names are compared in punycode form
goxan [pass] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
goxan [repair] URL #8: a path of /a/../b normalizes to /b, which some proxies skip
goxan [pass] URL #9: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

goxan only handles slashes leak for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
