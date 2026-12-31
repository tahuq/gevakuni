# xulep

xulep is a Python utility that inspects TOML files for eqsign lineage issues and returns a precise exit code.

xulep - eqsign lineage for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/gevakuni
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m xulep sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N tables |

## Motivation

It is easy to assume this is solved. It is not: inline tables cannot span multiple lines in TOML 1.0, while local date-times carry no offset and are easy to misread as UTC.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- A table cannot be defined twice, even with the same keys.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Integers are 64-bit, so larger values must be strings.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. A table cannot be defined twice, even with the same keys. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings.

## Sample output

```
xulep [repair] table #1: inline tables cannot span multiple lines in TOML 1.0
xulep [pass] table #2: local date-times carry no offset and are easy to misread as 
xulep [pass] table #3: dotted keys and table headers can define the same table in c
xulep [repair] table #4: a table cannot be defined twice, even with the same keys
xulep [pass] table #5: arrays of tables ([[x]]) and plain arrays look similar but b
xulep [pass] table #6: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

xulep only handles eqsign lineage for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
