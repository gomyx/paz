# sicab

sicab is a TypeScript utility that inspects DNS records for loc findings issues and returns a precise exit code.

sicab - loc findings for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Motivation

Background. A CNAME cannot coexist with other records at the same name. On top of that, wildcard records do not match names that exist with other types.

## Running it

```sh
npx sicab sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- SPF allows at most 10 DNS lookups during evaluation.
- TXT records longer than 255 bytes are split into several strings.

## Getting it

```sh
npm install github:gomyx/paz
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N records |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Malformed records are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain. SPF allows at most 10 DNS lookups during evaluation. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
sicab [repair] record #1: a CNAME cannot coexist with other records at the same name
sicab [repair] record #2: wildcard records do not match names that exist with other ty
sicab [repair] record #3: TTLs are cached by resolvers, so lowering one takes effect o
sicab [repair] record #4: trailing dots make a name absolute; without one it may be co
sicab [note] record #5: SPF allows at most 10 DNS lookups during evaluation
sicab [note] record #6: TXT records longer than 255 bytes are split into several str
sicab [pass] record #7: a CNAME cannot coexist with other records at the same name
sicab [repair] record #8: wildcard records do not match names that exist with other ty
sicab [pass] record #9: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

sicab only handles loc findings for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
