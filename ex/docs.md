# dedex

dedex exists because contour findings on geographic coordinates kept going wrong in our scripts.

dedex - contour findings for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/paz/releases) and [wiki](https://github.com/gomyx/paz/wiki)

## Motivation

It is easy to assume this is solved. It is not: distance on a sphere is not Euclidean; haversine is the usual approximation, while ring winding order matters in GeoJSON RFC 7946.

## Running it

```sh
python -m dedex sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Degrees-minutes-seconds strings use several symbol conventions.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Polygons that cross the antimeridian need special handling.
- WGS84 and web mercator coordinates look alike but are not interchangeable.

## Getting it

```sh
pip install git+https://github.com/gomyx/paz
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N points |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Distance on a sphere is not Euclidean; haversine is the usual approximation. Ring winding order matters in GeoJSON RFC 7946. Degrees-minutes-seconds strings use several symbol conventions. GeoJSON puts longitude before latitude, the reverse of most maps. Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable.

## Sample output

```
dedex [repair] point #1: distance on a sphere is not Euclidean; haversine is the usua
dedex [note] point #2: ring winding order matters in GeoJSON RFC 7946
dedex [repair] point #3: degrees-minutes-seconds strings use several symbol conventio
dedex [repair] point #4: GeoJSON puts longitude before latitude, the reverse of most 
dedex [pass] point #5: polygons that cross the antimeridian need special handling
dedex [note] point #6: WGS84 and web mercator coordinates look alike but are not in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

dedex only handles contour findings for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
