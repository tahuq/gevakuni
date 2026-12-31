# vujep

vujep is a TypeScript utility that inspects DNS records for tlsa review issues and returns a precise exit code.

vujep - tlsa review for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Getting it

```sh
npm install github:tahuq/gevakuni
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx vujep sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N records |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. A CNAME cannot coexist with other records at the same name. On top of that, TXT records longer than 255 bytes are split into several strings.

## What it catches

- Wildcard records do not match names that exist with other types.
- SPF allows at most 10 DNS lookups during evaluation.
- Trailing dots make a name absolute; without one it may be completed with a search domain.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. TXT records longer than 255 bytes are split into several strings. Wildcard records do not match names that exist with other types. SPF allows at most 10 DNS lookups during evaluation. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Sample output

```
vujep [pass] record #1: a CNAME cannot coexist with other records at the same name
vujep [pass] record #2: TXT records longer than 255 bytes are split into several str
vujep [pass] record #3: wildcard records do not match names that exist with other ty
vujep [note] record #4: SPF allows at most 10 DNS lookups during evaluation
vujep [repair] record #5: trailing dots make a name absolute; without one it may be co
vujep [note] record #6: TTLs are cached by resolvers, so lowering one takes effect o
vujep [repair] record #7: a CNAME cannot coexist with other records at the same name
vujep [note] record #8: TXT records longer than 255 bytes are split into several str
vujep [repair] record #9: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
