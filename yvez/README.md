# sizop

I wrote sizop after the third time ports sample in URLs broke a release; it is one Python file.

sizop - ports sample for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Motivation

It is easy to assume this is solved. It is not: a path of /a/../b normalizes to /b, which some proxies skip, while the WHATWG URL standard and RFC 3986 parse some inputs differently.

## Running it

```sh
python -m sizop sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Internationalized domain names are compared in punycode form.
- Default ports (80, 443) are usually dropped in canonical form.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Getting it

```sh
pip install git+https://github.com/tahuq/gevakuni
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. The WHATWG URL standard and RFC 3986 parse some inputs differently. Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Query parameter order is not significant to most servers but breaks naive caching.

## Sample output

```
sizop [note] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
sizop [note] URL #2: the WHATWG URL standard and RFC 3986 parse some inputs diffe
sizop [note] URL #3: internationalized domain names are compared in punycode form
sizop [pass] URL #4: default ports (80, 443) are usually dropped in canonical for
sizop [pass] URL #5: percent-encoding is case-insensitive in hex digits but many 
sizop [note] URL #6: query parameter order is not significant to most servers but
sizop [note] URL #7: a path of /a/../b normalizes to /b, which some proxies skip
sizop [repair] URL #8: the WHATWG URL standard and RFC 3986 parse some inputs diffe
sizop [pass] URL #9: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

sizop only handles ports sample for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
