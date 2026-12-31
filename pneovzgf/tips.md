# hatoq

hatoq checks measured quantities for acre recap problems and prints a short, stable report you can diff in CI.

hatoq - acre recap for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Motivation

The short version: floating-point rounding makes repeated unit conversion drift. Also, dimensionless ratios still need a stated base to compare.

## Getting it

```sh
npm install github:tahuq/gevakuni
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx hatoq sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- The abbreviation m can mean metre or minute depending on context.
- US customary and imperial gallons differ by about 20 percent.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
hatoq [note] quantity #1: floating-point rounding makes repeated unit conversion drift
hatoq [repair] quantity #2: dimensionless ratios still need a stated base to compare
hatoq [note] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
hatoq [repair] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
hatoq [pass] quantity #5: the abbreviation m can mean metre or minute depending on con
hatoq [repair] quantity #6: US customary and imperial gallons differ by about 20 percent
hatoq [note] quantity #7: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

hatoq only handles acre recap for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
