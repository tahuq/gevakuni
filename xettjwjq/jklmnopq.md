# gukom

I wrote gukom after the third time hsb sample in color values broke a release; it is one Python file.

gukom - hsb sample for color values, in Python


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/gevakuni
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m gukom sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N colors |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Motivation

The short version: WCAG contrast uses relative luminance, not perceived lightness. Also, alpha may be written as 0-1 or as a percentage.

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- Named CSS colors differ slightly from X11 names with the same spelling.
- HSL lightness is not perceptually uniform; OKLCH is closer.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling. HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result.

## Sample output

```
gukom [repair] color #1: WCAG contrast uses relative luminance, not perceived lightne
gukom [note] color #2: alpha may be written as 0-1 or as a percentage
gukom [pass] color #3: hex colors come in 3, 4, 6 and 8 digit forms
gukom [pass] color #4: named CSS colors differ slightly from X11 names with the sam
gukom [pass] color #5: HSL lightness is not perceptually uniform; OKLCH is closer
gukom [note] color #6: sRGB values are gamma-encoded, so averaging them darkens the
gukom [pass] color #7: WCAG contrast uses relative luminance, not perceived lightne
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

gukom only handles hsb sample for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

gukom only handles hsb sample for color values. Anything else is left to other tools.
