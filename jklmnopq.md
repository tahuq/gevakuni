# hibij

hibij checks measured quantities for decade listing problems and prints a short, stable report you can diff in CI.

hibij - decade listing for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Motivation

It is easy to assume this is solved. It is not: dimensionless ratios still need a stated base to compare, while kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Running it

```sh
npx hibij sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- US customary and imperial gallons differ by about 20 percent.
- The abbreviation m can mean metre or minute depending on context.

## Getting it

```sh
npm install github:tahuq/gevakuni
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
hibij [pass] quantity #1: dimensionless ratios still need a stated base to compare
hibij [repair] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
hibij [pass] quantity #3: floating-point rounding makes repeated unit conversion drift
hibij [pass] quantity #4: US customary and imperial gallons differ by about 20 percent
hibij [note] quantity #5: the abbreviation m can mean metre or minute depending on con
hibij [pass] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
hibij [note] quantity #7: dimensionless ratios still need a stated base to compare
hibij [repair] quantity #8: kB means 1000 bytes and KiB means 1024, and tools mix them f
hibij [repair] quantity #9: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

hibij only handles decade listing for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
