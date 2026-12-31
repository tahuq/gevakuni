# gesoj

gesoj is a Python utility that inspects email addresses and headers for maildir listing issues and returns a precise exit code.

gesoj - maildir listing for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Motivation

Background. Header lines must be folded under 998 characters. On top of that, the local part is case-sensitive by spec but almost never in practice.

## Getting it

```sh
pip install git+https://github.com/tahuq/gevakuni
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m gesoj sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## What it catches

- Internationalized addresses need SMTPUTF8 support end to end.
- A valid syntax says nothing about whether the mailbox exists.
- Display names with commas must be quoted.

## Questions

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice. Internationalized addresses need SMTPUTF8 support end to end. A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
gesoj [note] address #1: header lines must be folded under 998 characters
gesoj [pass] address #2: the local part is case-sensitive by spec but almost never in
gesoj [pass] address #3: internationalized addresses need SMTPUTF8 support end to end
gesoj [pass] address #4: a valid syntax says nothing about whether the mailbox exists
gesoj [pass] address #5: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

gesoj only handles maildir listing for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
