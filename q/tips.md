# tobug

tobug checks color values for hlg sample problems and prints a short, stable report you can diff in CI.

tobug - hlg sample for color values, in Python


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Motivation

It is easy to assume this is solved. It is not: sRGB values are gamma-encoded, so averaging them darkens the result, while named CSS colors differ slightly from X11 names with the same spelling.

## Running it

```sh
python -m tobug sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- WCAG contrast uses relative luminance, not perceived lightness.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Getting it

```sh
pip install git+https://github.com/tahuq/gevakuni
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling. Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. Hex colors come in 3, 4, 6 and 8 digit forms.

## Sample output

```
tobug [repair] color #1: sRGB values are gamma-encoded, so averaging them darkens the
tobug [repair] color #2: named CSS colors differ slightly from X11 names with the sam
tobug [pass] color #3: alpha may be written as 0-1 or as a percentage
tobug [pass] color #4: WCAG contrast uses relative luminance, not perceived lightne
tobug [pass] color #5: HSL lightness is not perceptually uniform; OKLCH is closer
tobug [pass] color #6: hex colors come in 3, 4, 6 and 8 digit forms
tobug [repair] color #7: sRGB values are gamma-encoded, so averaging them darkens the
tobug [repair] color #8: named CSS colors differ slightly from X11 names with the sam
tobug [pass] color #9: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

tobug only handles hlg sample for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
