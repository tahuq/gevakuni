# riret

riret exists because localhost checkup on URLs kept going wrong in our scripts.

riret - localhost checkup for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Motivation

The short version: the WHATWG URL standard and RFC 3986 parse some inputs differently. Also, default ports (80, 443) are usually dropped in canonical form.

## Running it

```sh
python -m riret sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- Query parameter order is not significant to most servers but breaks naive caching.
- Internationalized domain names are compared in punycode form.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Getting it

```sh
pip install git+https://github.com/tahuq/gevakuni
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N URLs |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip. Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
riret [note] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
riret [repair] URL #2: default ports (80, 443) are usually dropped in canonical for
riret [pass] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
riret [repair] URL #4: query parameter order is not significant to most servers but
riret [repair] URL #5: internationalized domain names are compared in punycode form
riret [repair] URL #6: percent-encoding is case-insensitive in hex digits but many 
riret [pass] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
riret [note] URL #8: default ports (80, 443) are usually dropped in canonical for
riret [note] URL #9: a path of /a/../b normalizes to /b, which some proxies skip
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
