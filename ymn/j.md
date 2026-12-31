# volaj

I wrote volaj after the third time sortkeys hygiene in URLs broke a release; it is one Python file.

volaj - sortkeys hygiene for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/gevakuni
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m volaj sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Motivation

The short version: the WHATWG URL standard and RFC 3986 parse some inputs differently. Also, internationalized domain names are compared in punycode form.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- Query parameter order is not significant to most servers but breaks naive caching.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- A path of /a/../b normalizes to /b, which some proxies skip.

## Questions

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. A path of /a/../b normalizes to /b, which some proxies skip.

## Sample output

```
volaj [repair] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
volaj [repair] URL #2: internationalized domain names are compared in punycode form
volaj [repair] URL #3: default ports (80, 443) are usually dropped in canonical for
volaj [note] URL #4: query parameter order is not significant to most servers but
volaj [pass] URL #5: percent-encoding is case-insensitive in hex digits but many 
volaj [repair] URL #6: a path of /a/../b normalizes to /b, which some proxies skip
volaj [pass] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
volaj [repair] URL #8: internationalized domain names are compared in punycode form
volaj [note] URL #9: default ports (80, 443) are usually dropped in canonical for
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
