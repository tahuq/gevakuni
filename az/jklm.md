# qipaw

qipaw is a Python utility that inspects Dockerfiles for alpine sanity issues and returns a precise exit code.

qipaw - alpine sanity for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/gevakuni/releases) and [wiki](https://github.com/tahuq/gevakuni/wiki)

## Motivation

Background. The latest tag is mutable and breaks reproducible builds. On top of that, shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Running it

```sh
python -m qipaw sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ADD auto-extracts local tar archives while COPY does not.
- A .dockerignore file controls what reaches the build context.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Build arguments declared before FROM are only visible to FROM lines.

## Getting it

```sh
pip install git+https://github.com/tahuq/gevakuni
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N instructions |
| `-` | read from stdin |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Build arguments declared before FROM are only visible to FROM lines.

## Sample output

```
qipaw [note] instruction #1: the latest tag is mutable and breaks reproducible builds
qipaw [repair] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
qipaw [repair] instruction #3: ADD auto-extracts local tar archives while COPY does not
qipaw [pass] instruction #4: a .dockerignore file controls what reaches the build context
qipaw [repair] instruction #5: each RUN line creates a layer, so cleanup in a later line do
qipaw [note] instruction #6: build arguments declared before FROM are only visible to FRO
qipaw [pass] instruction #7: the latest tag is mutable and breaks reproducible builds
qipaw [pass] instruction #8: shell-form CMD runs under /bin/sh -c and does not receive si
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

qipaw only handles alpine sanity for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
