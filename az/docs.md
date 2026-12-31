# dulib

dulib is a TypeScript utility that inspects YAML documents for document survey issues and returns a precise exit code.

dulib - document survey for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Motivation

It is easy to assume this is solved. It is not: YAML 1.1 and 1.2 disagree on octal literals and boolean spellings, while anchors and aliases can expand exponentially (the billion laughs pattern).

## Running it

```sh
npx dulib sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- A document can hold several streams separated by ---.

## Getting it

```sh
npm install github:tahuq/gevakuni
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N documents |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Anchors and aliases can expand exponentially (the billion laughs pattern). The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. A document can hold several streams separated by ---. Tabs are not allowed for indentation, only spaces.

## Sample output

```
dulib [repair] document #1: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
dulib [note] document #2: anchors and aliases can expand exponentially (the billion la
dulib [repair] document #3: the Norway problem: unquoted NO, off and y become booleans u
dulib [repair] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
dulib [repair] document #5: a document can hold several streams separated by ---
dulib [pass] document #6: tabs are not allowed for indentation, only spaces
dulib [note] document #7: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
dulib [pass] document #8: anchors and aliases can expand exponentially (the billion la
dulib [repair] document #9: the Norway problem: unquoted NO, off and y become booleans u
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

dulib only handles document survey for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
