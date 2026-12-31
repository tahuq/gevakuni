# zutuj

zutuj checks URLs for unescape baseline problems and prints a short, stable report you can diff in CI.

zutuj - unescape baseline for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/gevakuni
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m zutuj sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N URLs |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. Default ports (80, 443) are usually dropped in canonical form. On top of that, a path of /a/../b normalizes to /b, which some proxies skip.

## What it catches

- Internationalized domain names are compared in punycode form.
- Query parameter order is not significant to most servers but breaks naive caching.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Questions

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
zutuj [repair] URL #1: default ports (80, 443) are usually dropped in canonical for
zutuj [repair] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
zutuj [pass] URL #3: internationalized domain names are compared in punycode form
zutuj [pass] URL #4: query parameter order is not significant to most servers but
zutuj [repair] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
zutuj [repair] URL #6: percent-encoding is case-insensitive in hex digits but many 
zutuj [repair] URL #7: default ports (80, 443) are usually dropped in canonical for
zutuj [repair] URL #8: a path of /a/../b normalizes to /b, which some proxies skip
zutuj [repair] URL #9: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
