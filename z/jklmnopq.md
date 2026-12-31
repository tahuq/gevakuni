# guviq

guviq is a Python utility that inspects TLS certificates for ecdhe catalog issues and returns a precise exit code.

guviq - ecdhe catalog for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Motivation

Background. The subject CN is ignored by modern clients when a SAN extension is present. On top of that, PEM bundles can hold certificates in any order, but servers expect leaf first.

## Running it

```sh
python -m guviq sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Public certificate lifetimes are capped and keep getting shorter.

## Getting it

```sh
pip install git+https://github.com/tahuq/gevakuni
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N certificates |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first. Intermediate certificates must be sent by the server; clients rarely fetch them. Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. Wildcards cover exactly one label, not sub-subdomains.

## Sample output

```
guviq [repair] certificate #1: the subject CN is ignored by modern clients when a SAN exten
guviq [repair] certificate #2: PEM bundles can hold certificates in any order, but servers 
guviq [note] certificate #3: intermediate certificates must be sent by the server; client
guviq [note] certificate #4: clock skew on a client makes a fresh certificate look not-ye
guviq [repair] certificate #5: public certificate lifetimes are capped and keep getting sho
guviq [pass] certificate #6: wildcards cover exactly one label, not sub-subdomains
guviq [repair] certificate #7: the subject CN is ignored by modern clients when a SAN exten
guviq [note] certificate #8: PEM bundles can hold certificates in any order, but servers 
guviq [repair] certificate #9: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
