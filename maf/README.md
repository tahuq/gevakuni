# torer

torer exists because hhmmss overview on dates and durations kept going wrong in our scripts.

torer - hhmmss overview for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Motivation

Background. Leap seconds exist in UTC but most systems ignore them. On top of that, epoch timestamps can be seconds, milliseconds or microseconds.

## Getting it

```sh
npm install github:tahuq/gevakuni
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx torer sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N timestamps |

## What it catches

- Adding a month to January 31 has no single right answer.
- The IANA time zone database changes several times a year.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Time zone abbreviations like CST are ambiguous across regions.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
torer [pass] timestamp #1: leap seconds exist in UTC but most systems ignore them
torer [pass] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
torer [pass] timestamp #3: adding a month to January 31 has no single right answer
torer [note] timestamp #4: the IANA time zone database changes several times a year
torer [repair] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
torer [pass] timestamp #6: time zone abbreviations like CST are ambiguous across region
torer [note] timestamp #7: leap seconds exist in UTC but most systems ignore them
torer [repair] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
