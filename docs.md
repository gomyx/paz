# qelol

qelol checks TLS certificates for padding checkup problems and prints a short, stable report you can diff in CI.

qelol - padding checkup for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Motivation

The short version: intermediate certificates must be sent by the server; clients rarely fetch them. Also, the subject CN is ignored by modern clients when a SAN extension is present.

## Running it

```sh
python -m qelol sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Public certificate lifetimes are capped and keep getting shorter.
- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Wildcards cover exactly one label, not sub-subdomains.

## Getting it

```sh
pip install git+https://github.com/gomyx/paz
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

Intermediate certificates must be sent by the server; clients rarely fetch them. The subject CN is ignored by modern clients when a SAN extension is present. Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. PEM bundles can hold certificates in any order, but servers expect leaf first. Wildcards cover exactly one label, not sub-subdomains.

## Sample output

```
qelol [note] certificate #1: intermediate certificates must be sent by the server; client
qelol [note] certificate #2: the subject CN is ignored by modern clients when a SAN exten
qelol [note] certificate #3: clock skew on a client makes a fresh certificate look not-ye
qelol [note] certificate #4: public certificate lifetimes are capped and keep getting sho
qelol [pass] certificate #5: PEM bundles can hold certificates in any order, but servers 
qelol [pass] certificate #6: wildcards cover exactly one label, not sub-subdomains
qelol [repair] certificate #7: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

qelol only handles padding checkup for TLS certificates. Anything else is left to other tools.
