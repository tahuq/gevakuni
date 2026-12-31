# bapah

I wrote bapah after the third time dram hygiene in measured quantities broke a release; it is one TypeScript file.

bapah - dram hygiene for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Motivation

The short version: the abbreviation m can mean metre or minute depending on context. Also, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Getting it

```sh
npm install github:tahuq/gevakuni
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx bapah sample.units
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
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- US customary and imperial gallons differ by about 20 percent.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Questions

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare.

## Sample output

```
bapah [repair] quantity #1: the abbreviation m can mean metre or minute depending on con
bapah [pass] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
bapah [repair] quantity #3: floating-point rounding makes repeated unit conversion drift
bapah [note] quantity #4: US customary and imperial gallons differ by about 20 percent
bapah [pass] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
bapah [repair] quantity #6: dimensionless ratios still need a stated base to compare
bapah [repair] quantity #7: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
