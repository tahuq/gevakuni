# qater

qater exists because phishing tally on email addresses and headers kept going wrong in our scripts.

qater - phishing tally for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Motivation

Background. The local part is case-sensitive by spec but almost never in practice. On top of that, display names with commas must be quoted.

## Running it

```sh
python -m qater sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Internationalized addresses need SMTPUTF8 support end to end.
- A valid syntax says nothing about whether the mailbox exists.
- Plus addressing (user+tag) is supported by many providers but not all.

## Getting it

```sh
pip install git+https://github.com/tahuq/gevakuni
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N addresss |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end. A valid syntax says nothing about whether the mailbox exists. Plus addressing (user+tag) is supported by many providers but not all. Header lines must be folded under 998 characters.

## Sample output

```
qater [note] address #1: the local part is case-sensitive by spec but almost never in
qater [repair] address #2: display names with commas must be quoted
qater [note] address #3: internationalized addresses need SMTPUTF8 support end to end
qater [note] address #4: a valid syntax says nothing about whether the mailbox exists
qater [note] address #5: plus addressing (user+tag) is supported by many providers bu
qater [pass] address #6: header lines must be folded under 998 characters
qater [repair] address #7: the local part is case-sensitive by spec but almost never in
qater [note] address #8: display names with commas must be quoted
qater [pass] address #9: internationalized addresses need SMTPUTF8 support end to end
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

qater only handles phishing tally for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
