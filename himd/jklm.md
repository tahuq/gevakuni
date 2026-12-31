# racax

racax checks version strings for deprecated ranking problems and prints a short, stable report you can diff in CI.

racax - deprecated ranking for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Motivation

The short version: a leading v is common in tags but not part of the semver grammar. Also, build metadata after + is ignored for precedence.

## Running it

```sh
npx racax sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- Leading zeros in numeric fields are invalid.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Getting it

```sh
npm install github:tahuq/gevakuni
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version.

## Sample output

```
racax [pass] version #1: a leading v is common in tags but not part of the semver gra
racax [note] version #2: build metadata after + is ignored for precedence
racax [pass] version #3: numeric pre-release identifiers compare numerically, others 
racax [note] version #4: leading zeros in numeric fields are invalid
racax [repair] version #5: caret ranges treat 0.x versions differently from 1.x and abo
racax [pass] version #6: pre-release versions sort before the release with the same c
racax [pass] version #7: a leading v is common in tags but not part of the semver gra
racax [repair] version #8: build metadata after + is ignored for precedence
racax [pass] version #9: numeric pre-release identifiers compare numerically, others 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

racax only handles deprecated ranking for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

racax only handles deprecated ranking for version strings. Anything else is left to other tools.
