# hokum

hokum exists because nullsender baseline on email addresses and headers kept going wrong in our scripts.

hokum - nullsender baseline for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Motivation

The short version: plus addressing (user+tag) is supported by many providers but not all. Also, a valid syntax says nothing about whether the mailbox exists.

## Running it

```sh
python -m hokum sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- Display names with commas must be quoted.
- Internationalized addresses need SMTPUTF8 support end to end.

## Getting it

```sh
pip install git+https://github.com/tahuq/gevakuni
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters.

## Sample output

```
hokum [repair] address #1: plus addressing (user+tag) is supported by many providers bu
hokum [note] address #2: a valid syntax says nothing about whether the mailbox exists
hokum [repair] address #3: the local part is case-sensitive by spec but almost never in
hokum [pass] address #4: display names with commas must be quoted
hokum [pass] address #5: internationalized addresses need SMTPUTF8 support end to end
hokum [note] address #6: header lines must be folded under 998 characters
hokum [pass] address #7: plus addressing (user+tag) is supported by many providers bu
hokum [note] address #8: a valid syntax says nothing about whether the mailbox exists
hokum [pass] address #9: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

hokum only handles nullsender baseline for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
