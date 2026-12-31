# qobol

I wrote qobol after the third time cgroup outline in Dockerfiles broke a release; it is one Python file.

qobol - cgroup outline for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Motivation

Background. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. On top of that, a .dockerignore file controls what reaches the build context.

## Getting it

```sh
pip install git+https://github.com/gomyx/paz
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m qobol sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N instructions |
| `--fail-fast` | stop at the first finding |

## What it catches

- Build arguments declared before FROM are only visible to FROM lines.
- ADD auto-extracts local tar archives while COPY does not.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- The latest tag is mutable and breaks reproducible builds.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
qobol [note] instruction #1: each RUN line creates a layer, so cleanup in a later line do
qobol [pass] instruction #2: a .dockerignore file controls what reaches the build context
qobol [repair] instruction #3: build arguments declared before FROM are only visible to FRO
qobol [note] instruction #4: ADD auto-extracts local tar archives while COPY does not
qobol [pass] instruction #5: shell-form CMD runs under /bin/sh -c and does not receive si
qobol [note] instruction #6: the latest tag is mutable and breaks reproducible builds
qobol [pass] instruction #7: each RUN line creates a layer, so cleanup in a later line do
qobol [note] instruction #8: a .dockerignore file controls what reaches the build context
qobol [repair] instruction #9: build arguments declared before FROM are only visible to FRO
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
