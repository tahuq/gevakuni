# hakut

hakut is a Python utility that inspects URLs for backslash findings issues and returns a precise exit code.

hakut - backslash findings for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Motivation

It is easy to assume this is solved. It is not: a path of /a/../b normalizes to /b, which some proxies skip, while internationalized domain names are compared in punycode form.

## Running it

```sh
python -m hakut sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Default ports (80, 443) are usually dropped in canonical form.
- Query parameter order is not significant to most servers but breaks naive caching.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Getting it

```sh
pip install git+https://github.com/tahuq/gevakuni
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Default ports (80, 443) are usually dropped in canonical form. Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Sample output

```
hakut [note] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
hakut [pass] URL #2: internationalized domain names are compared in punycode form
hakut [repair] URL #3: percent-encoding is case-insensitive in hex digits but many 
hakut [pass] URL #4: default ports (80, 443) are usually dropped in canonical for
hakut [pass] URL #5: query parameter order is not significant to most servers but
hakut [pass] URL #6: the WHATWG URL standard and RFC 3986 parse some inputs diffe
hakut [repair] URL #7: a path of /a/../b normalizes to /b, which some proxies skip
hakut [note] URL #8: internationalized domain names are compared in punycode form
hakut [repair] URL #9: percent-encoding is case-insensitive in hex digits but many 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
