# pimen

pimen is a Python utility that inspects geographic coordinates for raster verdict issues and returns a precise exit code.

pimen - raster verdict for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Motivation

Background. GeoJSON puts longitude before latitude, the reverse of most maps. On top of that, degrees-minutes-seconds strings use several symbol conventions.

## Getting it

```sh
pip install git+https://github.com/gomyx/paz
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m pimen sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N points |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## What it catches

- Ring winding order matters in GeoJSON RFC 7946.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Questions

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Malformed points are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

GeoJSON puts longitude before latitude, the reverse of most maps. Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation. Polygons that cross the antimeridian need special handling.

## Sample output

```
pimen [note] point #1: GeoJSON puts longitude before latitude, the reverse of most 
pimen [repair] point #2: degrees-minutes-seconds strings use several symbol conventio
pimen [repair] point #3: ring winding order matters in GeoJSON RFC 7946
pimen [note] point #4: WGS84 and web mercator coordinates look alike but are not in
pimen [note] point #5: distance on a sphere is not Euclidean; haversine is the usua
pimen [note] point #6: polygons that cross the antimeridian need special handling
pimen [note] point #7: GeoJSON puts longitude before latitude, the reverse of most 
pimen [note] point #8: degrees-minutes-seconds strings use several symbol conventio
pimen [repair] point #9: ring winding order matters in GeoJSON RFC 7946
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
