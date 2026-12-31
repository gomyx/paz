# tefel

I wrote tefel after the third time pskid lineage in TLS certificates broke a release; it is one Python file.

tefel - pskid lineage for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/paz
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m tefel sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Motivation

Background. PEM bundles can hold certificates in any order, but servers expect leaf first. On top of that, clock skew on a client makes a fresh certificate look not-yet-valid.

## What it catches

- Wildcards cover exactly one label, not sub-subdomains.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- The subject CN is ignored by modern clients when a SAN extension is present.

## Questions

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

PEM bundles can hold certificates in any order, but servers expect leaf first. Clock skew on a client makes a fresh certificate look not-yet-valid. Wildcards cover exactly one label, not sub-subdomains. Intermediate certificates must be sent by the server; clients rarely fetch them. The subject CN is ignored by modern clients when a SAN extension is present. Public certificate lifetimes are capped and keep getting shorter.

## Sample output

```
tefel [note] certificate #1: PEM bundles can hold certificates in any order, but servers 
tefel [repair] certificate #2: clock skew on a client makes a fresh certificate look not-ye
tefel [note] certificate #3: wildcards cover exactly one label, not sub-subdomains
tefel [note] certificate #4: intermediate certificates must be sent by the server; client
tefel [repair] certificate #5: the subject CN is ignored by modern clients when a SAN exten
tefel [repair] certificate #6: public certificate lifetimes are capped and keep getting sho
tefel [note] certificate #7: PEM bundles can hold certificates in any order, but servers 
tefel [repair] certificate #8: clock skew on a client makes a fresh certificate look not-ye
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
