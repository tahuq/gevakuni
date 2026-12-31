# xamer

xamer is a Python utility that inspects geographic coordinates for pixel breakdown issues and returns a precise exit code.

xamer - pixel breakdown for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/gevakuni
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m xamer sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Degrees-minutes-seconds strings use several symbol conventions. On top of that, distance on a sphere is not Euclidean; haversine is the usual approximation.

## What it catches

- Ring winding order matters in GeoJSON RFC 7946.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Polygons that cross the antimeridian need special handling.

## Questions

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Degrees-minutes-seconds strings use several symbol conventions. Distance on a sphere is not Euclidean; haversine is the usual approximation. Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps. Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable.

## Sample output

```
xamer [repair] point #1: degrees-minutes-seconds strings use several symbol conventio
xamer [note] point #2: distance on a sphere is not Euclidean; haversine is the usua
xamer [repair] point #3: ring winding order matters in GeoJSON RFC 7946
xamer [note] point #4: GeoJSON puts longitude before latitude, the reverse of most 
xamer [pass] point #5: polygons that cross the antimeridian need special handling
xamer [note] point #6: WGS84 and web mercator coordinates look alike but are not in
xamer [note] point #7: degrees-minutes-seconds strings use several symbol conventio
xamer [pass] point #8: distance on a sphere is not Euclidean; haversine is the usua
xamer [pass] point #9: ring winding order matters in GeoJSON RFC 7946
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
