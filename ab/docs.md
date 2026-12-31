# bohic

bohic checks email addresses and headers for mbox quota problems and prints a short, stable report you can diff in CI.

bohic - mbox quota for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Motivation

It is easy to assume this is solved. It is not: internationalized addresses need SMTPUTF8 support end to end, while plus addressing (user+tag) is supported by many providers but not all.

## Running it

```sh
python -m bohic sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- Display names with commas must be quoted.
- The local part is case-sensitive by spec but almost never in practice.
- Header lines must be folded under 998 characters.

## Getting it

```sh
pip install git+https://github.com/tahuq/gevakuni
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice. Header lines must be folded under 998 characters.

## Sample output

```
bohic [repair] address #1: internationalized addresses need SMTPUTF8 support end to end
bohic [repair] address #2: plus addressing (user+tag) is supported by many providers bu
bohic [pass] address #3: a valid syntax says nothing about whether the mailbox exists
bohic [repair] address #4: display names with commas must be quoted
bohic [note] address #5: the local part is case-sensitive by spec but almost never in
bohic [note] address #6: header lines must be folded under 998 characters
bohic [pass] address #7: internationalized addresses need SMTPUTF8 support end to end
bohic [note] address #8: plus addressing (user+tag) is supported by many providers bu
bohic [repair] address #9: a valid syntax says nothing about whether the mailbox exists
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

bohic only handles mbox quota for email addresses and headers. Anything else is left to other tools.
