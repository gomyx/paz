# jowiz

I wrote jowiz after the third time nsec3 quota in DNS records broke a release; it is one TypeScript file.

jowiz - nsec3 quota for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Motivation

The short version: TXT records longer than 255 bytes are split into several strings. Also, a CNAME cannot coexist with other records at the same name.

## Running it

```sh
npx jowiz sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- SPF allows at most 10 DNS lookups during evaluation.
- Wildcard records do not match names that exist with other types.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- Trailing dots make a name absolute; without one it may be completed with a search domain.

## Getting it

```sh
npm install github:gomyx/paz
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain.

## Sample output

```
jowiz [note] record #1: TXT records longer than 255 bytes are split into several str
jowiz [note] record #2: a CNAME cannot coexist with other records at the same name
jowiz [repair] record #3: SPF allows at most 10 DNS lookups during evaluation
jowiz [note] record #4: wildcard records do not match names that exist with other ty
jowiz [repair] record #5: TTLs are cached by resolvers, so lowering one takes effect o
jowiz [note] record #6: trailing dots make a name absolute; without one it may be co
jowiz [pass] record #7: TXT records longer than 255 bytes are split into several str
jowiz [repair] record #8: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

jowiz only handles nsec3 quota for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
