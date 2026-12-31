# xucon

xucon checks version strings for snapshot catalog problems and prints a short, stable report you can diff in CI.

xucon - snapshot catalog for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Motivation

It is easy to assume this is solved. It is not: numeric pre-release identifiers compare numerically, others lexically, while caret ranges treat 0.x versions differently from 1.x and above.

## Running it

```sh
npx xucon sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Pre-release versions sort before the release with the same core version.
- A leading v is common in tags but not part of the semver grammar.
- Build metadata after + is ignored for precedence.
- Leading zeros in numeric fields are invalid.

## Getting it

```sh
npm install github:tahuq/gevakuni
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid.

## Sample output

```
xucon [pass] version #1: numeric pre-release identifiers compare numerically, others 
xucon [pass] version #2: caret ranges treat 0.x versions differently from 1.x and abo
xucon [note] version #3: pre-release versions sort before the release with the same c
xucon [pass] version #4: a leading v is common in tags but not part of the semver gra
xucon [pass] version #5: build metadata after + is ignored for precedence
xucon [pass] version #6: leading zeros in numeric fields are invalid
xucon [note] version #7: numeric pre-release identifiers compare numerically, others 
xucon [pass] version #8: caret ranges treat 0.x versions differently from 1.x and abo
xucon [repair] version #9: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

xucon only handles snapshot catalog for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
