# sevat

sevat checks TLS certificates for crl lineage problems and prints a short, stable report you can diff in CI.

sevat - crl lineage for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Motivation

It is easy to assume this is solved. It is not: clock skew on a client makes a fresh certificate look not-yet-valid, while PEM bundles can hold certificates in any order, but servers expect leaf first.

## Running it

```sh
python -m sevat sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Intermediate certificates must be sent by the server; clients rarely fetch them.
- The subject CN is ignored by modern clients when a SAN extension is present.
- Public certificate lifetimes are capped and keep getting shorter.

## Getting it

```sh
pip install git+https://github.com/gomyx/paz
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. PEM bundles can hold certificates in any order, but servers expect leaf first. Intermediate certificates must be sent by the server; clients rarely fetch them. The subject CN is ignored by modern clients when a SAN extension is present. Public certificate lifetimes are capped and keep getting shorter. Wildcards cover exactly one label, not sub-subdomains.

## Sample output

```
sevat [pass] certificate #1: clock skew on a client makes a fresh certificate look not-ye
sevat [pass] certificate #2: PEM bundles can hold certificates in any order, but servers 
sevat [pass] certificate #3: intermediate certificates must be sent by the server; client
sevat [note] certificate #4: the subject CN is ignored by modern clients when a SAN exten
sevat [pass] certificate #5: public certificate lifetimes are capped and keep getting sho
sevat [note] certificate #6: wildcards cover exactly one label, not sub-subdomains
sevat [pass] certificate #7: clock skew on a client makes a fresh certificate look not-ye
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

sevat only handles crl lineage for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
