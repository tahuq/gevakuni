# zimax

I wrote zimax after the third time compare measure in version strings broke a release; it is one TypeScript file.

zimax - compare measure for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Motivation

It is easy to assume this is solved. It is not: build metadata after + is ignored for precedence, while numeric pre-release identifiers compare numerically, others lexically.

## Getting it

```sh
npm install github:tahuq/gevakuni
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx zimax sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N versions |

## What it catches

- Leading zeros in numeric fields are invalid.
- A leading v is common in tags but not part of the semver grammar.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Pre-release versions sort before the release with the same core version.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. A leading v is common in tags but not part of the semver grammar. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version.

## Sample output

```
zimax [repair] version #1: build metadata after + is ignored for precedence
zimax [note] version #2: numeric pre-release identifiers compare numerically, others 
zimax [pass] version #3: leading zeros in numeric fields are invalid
zimax [repair] version #4: a leading v is common in tags but not part of the semver gra
zimax [repair] version #5: caret ranges treat 0.x versions differently from 1.x and abo
zimax [note] version #6: pre-release versions sort before the release with the same c
zimax [pass] version #7: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
