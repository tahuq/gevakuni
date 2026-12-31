# lahop

lahop exists because saturation outline on color values kept going wrong in our scripts.

lahop - saturation outline for color values, in Python


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/gevakuni
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m lahop sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N colors |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Motivation

The short version: alpha may be written as 0-1 or as a percentage. Also, sRGB values are gamma-encoded, so averaging them darkens the result.

## What it catches

- HSL lightness is not perceptually uniform; OKLCH is closer.
- Named CSS colors differ slightly from X11 names with the same spelling.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- WCAG contrast uses relative luminance, not perceived lightness.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

Alpha may be written as 0-1 or as a percentage. SRGB values are gamma-encoded, so averaging them darkens the result. HSL lightness is not perceptually uniform; OKLCH is closer. Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
lahop [pass] color #1: alpha may be written as 0-1 or as a percentage
lahop [pass] color #2: sRGB values are gamma-encoded, so averaging them darkens the
lahop [pass] color #3: HSL lightness is not perceptually uniform; OKLCH is closer
lahop [repair] color #4: named CSS colors differ slightly from X11 names with the sam
lahop [note] color #5: hex colors come in 3, 4, 6 and 8 digit forms
lahop [repair] color #6: WCAG contrast uses relative luminance, not perceived lightne
lahop [note] color #7: alpha may be written as 0-1 or as a percentage
lahop [note] color #8: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

lahop only handles saturation outline for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
