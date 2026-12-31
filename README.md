# ruwap

ruwap is a Python utility that inspects color values for overlay overview issues and returns a precise exit code.

ruwap - overlay overview for color values, in Python


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Motivation

The short version: HSL lightness is not perceptually uniform; OKLCH is closer. Also, named CSS colors differ slightly from X11 names with the same spelling.

## Running it

```sh
python -m ruwap sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Getting it

```sh
pip install git+https://github.com/tahuq/gevakuni
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. Named CSS colors differ slightly from X11 names with the same spelling. Alpha may be written as 0-1 or as a percentage. SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
ruwap [pass] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
ruwap [note] color #2: named CSS colors differ slightly from X11 names with the sam
ruwap [pass] color #3: alpha may be written as 0-1 or as a percentage
ruwap [repair] color #4: sRGB values are gamma-encoded, so averaging them darkens the
ruwap [repair] color #5: hex colors come in 3, 4, 6 and 8 digit forms
ruwap [pass] color #6: WCAG contrast uses relative luminance, not perceived lightne
ruwap [pass] color #7: HSL lightness is not perceptually uniform; OKLCH is closer
ruwap [note] color #8: named CSS colors differ slightly from X11 names with the sam
ruwap [repair] color #9: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

ruwap only handles overlay overview for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
