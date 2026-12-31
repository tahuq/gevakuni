# zirax

zirax exists because vacation checkup on email addresses and headers kept going wrong in our scripts.

zirax - vacation checkup for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Motivation

The short version: plus addressing (user+tag) is supported by many providers but not all. Also, internationalized addresses need SMTPUTF8 support end to end.

## Running it

```sh
python -m zirax sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Header lines must be folded under 998 characters.
- Display names with commas must be quoted.
- The local part is case-sensitive by spec but almost never in practice.
- A valid syntax says nothing about whether the mailbox exists.

## Getting it

```sh
pip install git+https://github.com/tahuq/gevakuni
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N addresss |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters. Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists.

## Sample output

```
zirax [repair] address #1: plus addressing (user+tag) is supported by many providers bu
zirax [repair] address #2: internationalized addresses need SMTPUTF8 support end to end
zirax [note] address #3: header lines must be folded under 998 characters
zirax [repair] address #4: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

zirax only handles vacation checkup for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest address that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
