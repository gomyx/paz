# kupum

kupum is a Python utility that inspects geographic coordinates for nmea rubric issues and returns a precise exit code.

kupum - nmea rubric for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Motivation

It is easy to assume this is solved. It is not: polygons that cross the antimeridian need special handling, while ring winding order matters in GeoJSON RFC 7946.

## Running it

```sh
python -m kupum sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Degrees-minutes-seconds strings use several symbol conventions.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Getting it

```sh
pip install git+https://github.com/gomyx/paz
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N points |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. Ring winding order matters in GeoJSON RFC 7946. Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
kupum [repair] point #1: polygons that cross the antimeridian need special handling
kupum [note] point #2: ring winding order matters in GeoJSON RFC 7946
kupum [repair] point #3: degrees-minutes-seconds strings use several symbol conventio
kupum [repair] point #4: WGS84 and web mercator coordinates look alike but are not in
kupum [pass] point #5: distance on a sphere is not Euclidean; haversine is the usua
kupum [pass] point #6: GeoJSON puts longitude before latitude, the reverse of most 
kupum [pass] point #7: polygons that cross the antimeridian need special handling
kupum [note] point #8: ring winding order matters in GeoJSON RFC 7946
kupum [pass] point #9: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

kupum only handles nmea rubric for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
