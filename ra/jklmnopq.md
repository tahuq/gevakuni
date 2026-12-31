# korah

korah exists because spam verdict on email addresses and headers kept going wrong in our scripts.

korah - spam verdict for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Motivation

The short version: the local part is case-sensitive by spec but almost never in practice. Also, display names with commas must be quoted.

## Running it

```sh
python -m korah sample.email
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
- Internationalized addresses need SMTPUTF8 support end to end.
- Header lines must be folded under 998 characters.

## Getting it

```sh
pip install git+https://github.com/tahuq/gevakuni
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
korah [pass] address #1: the local part is case-sensitive by spec but almost never in
korah [repair] address #2: display names with commas must be quoted
korah [pass] address #3: a valid syntax says nothing about whether the mailbox exists
korah [note] address #4: internationalized addresses need SMTPUTF8 support end to end
korah [repair] address #5: header lines must be folded under 998 characters
korah [pass] address #6: plus addressing (user+tag) is supported by many providers bu
korah [note] address #7: the local part is case-sensitive by spec but almost never in
korah [repair] address #8: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

korah only handles spam verdict for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

korah only handles spam verdict for email addresses and headers. Anything else is left to other tools.
