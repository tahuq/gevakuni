# xatog

xatog is a Python utility that inspects color values for premult health issues and returns a precise exit code.

xatog - premult health for color values, in Python


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Motivation

Background. HSL lightness is not perceptually uniform; OKLCH is closer. On top of that, WCAG contrast uses relative luminance, not perceived lightness.

## Running it

```sh
python -m xatog sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- Named CSS colors differ slightly from X11 names with the same spelling.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- Alpha may be written as 0-1 or as a percentage.

## Getting it

```sh
pip install git+https://github.com/tahuq/gevakuni
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N colors |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
xatog [pass] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
xatog [note] color #2: WCAG contrast uses relative luminance, not perceived lightne
xatog [pass] color #3: sRGB values are gamma-encoded, so averaging them darkens the
xatog [repair] color #4: named CSS colors differ slightly from X11 names with the sam
xatog [pass] color #5: hex colors come in 3, 4, 6 and 8 digit forms
xatog [pass] color #6: alpha may be written as 0-1 or as a percentage
xatog [note] color #7: HSL lightness is not perceptually uniform; OKLCH is closer
xatog [repair] color #8: WCAG contrast uses relative luminance, not perceived lightne
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

xatog only handles premult health for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
