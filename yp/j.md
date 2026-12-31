# biquf

I wrote biquf after the third time plusbuild recap in version strings broke a release; it is one TypeScript file.

biquf - plusbuild recap for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Getting it

```sh
npm install github:tahuq/gevakuni
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx biquf sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N versions |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: numeric pre-release identifiers compare numerically, others lexically. Also, a leading v is common in tags but not part of the semver grammar.

## What it catches

- Leading zeros in numeric fields are invalid.
- Pre-release versions sort before the release with the same core version.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Build metadata after + is ignored for precedence.

## Questions

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence.

## Sample output

```
biquf [note] version #1: numeric pre-release identifiers compare numerically, others 
biquf [note] version #2: a leading v is common in tags but not part of the semver gra
biquf [pass] version #3: leading zeros in numeric fields are invalid
biquf [repair] version #4: pre-release versions sort before the release with the same c
biquf [note] version #5: caret ranges treat 0.x versions differently from 1.x and abo
biquf [note] version #6: build metadata after + is ignored for precedence
biquf [repair] version #7: numeric pre-release identifiers compare numerically, others 
biquf [pass] version #8: a leading v is common in tags but not part of the semver gra
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
