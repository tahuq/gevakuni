# gihej

I wrote gihej after the third time https survey in DNS records broke a release; it is one TypeScript file.

gihej - https survey for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Motivation

The short version: TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Also, wildcard records do not match names that exist with other types.

## Running it

```sh
npx gihej sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- SPF allows at most 10 DNS lookups during evaluation.
- TXT records longer than 255 bytes are split into several strings.
- Trailing dots make a name absolute; without one it may be completed with a search domain.

## Getting it

```sh
npm install github:tahuq/gevakuni
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N records |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Wildcard records do not match names that exist with other types. SPF allows at most 10 DNS lookups during evaluation. TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name.

## Sample output

```
gihej [repair] record #1: TTLs are cached by resolvers, so lowering one takes effect o
gihej [pass] record #2: wildcard records do not match names that exist with other ty
gihej [pass] record #3: SPF allows at most 10 DNS lookups during evaluation
gihej [pass] record #4: TXT records longer than 255 bytes are split into several str
gihej [pass] record #5: trailing dots make a name absolute; without one it may be co
gihej [repair] record #6: a CNAME cannot coexist with other records at the same name
gihej [repair] record #7: TTLs are cached by resolvers, so lowering one takes effect o
gihej [note] record #8: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

gihej only handles https survey for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
