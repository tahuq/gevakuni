# sikak

sikak checks email addresses and headers for xmailer sweep problems and prints a short, stable report you can diff in CI.

sikak - xmailer sweep for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Running it

```sh
python -m sikak sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: a valid syntax says nothing about whether the mailbox exists, while display names with commas must be quoted.

## Getting it

```sh
pip install git+https://github.com/tahuq/gevakuni
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- Internationalized addresses need SMTPUTF8 support end to end.
- The local part is case-sensitive by spec but almost never in practice.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed addresss are flagged, not repaired.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice. Header lines must be folded under 998 characters.

## Sample output

```
sikak [note] address #1: a valid syntax says nothing about whether the mailbox exists
sikak [repair] address #2: display names with commas must be quoted
sikak [repair] address #3: plus addressing (user+tag) is supported by many providers bu
sikak [repair] address #4: internationalized addresses need SMTPUTF8 support end to end
sikak [pass] address #5: the local part is case-sensitive by spec but almost never in
sikak [note] address #6: header lines must be folded under 998 characters
sikak [note] address #7: a valid syntax says nothing about whether the mailbox exists
sikak [note] address #8: display names with commas must be quoted
sikak [repair] address #9: plus addressing (user+tag) is supported by many providers bu
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
