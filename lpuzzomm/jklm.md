# venug

venug exists because ports overview on URLs kept going wrong in our scripts.

venug - ports overview for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/gevakuni
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m venug sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. A path of /a/../b normalizes to /b, which some proxies skip. On top of that, query parameter order is not significant to most servers but breaks naive caching.

## What it catches

- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Internationalized domain names are compared in punycode form.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently. Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Default ports (80, 443) are usually dropped in canonical form.

## Sample output

```
venug [pass] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
venug [repair] URL #2: query parameter order is not significant to most servers but
venug [repair] URL #3: the WHATWG URL standard and RFC 3986 parse some inputs diffe
venug [repair] URL #4: internationalized domain names are compared in punycode form
venug [note] URL #5: percent-encoding is case-insensitive in hex digits but many 
venug [repair] URL #6: default ports (80, 443) are usually dropped in canonical for
venug [repair] URL #7: a path of /a/../b normalizes to /b, which some proxies skip
venug [note] URL #8: query parameter order is not significant to most servers but
venug [repair] URL #9: the WHATWG URL standard and RFC 3986 parse some inputs diffe
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
