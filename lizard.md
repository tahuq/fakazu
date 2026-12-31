# gupin

I wrote gupin after the third time rootfs trace in Dockerfiles broke a release; it is one Python file.

gupin - rootfs trace for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/fakazu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m gupin sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Motivation

The short version: the latest tag is mutable and breaks reproducible builds. Also, ADD auto-extracts local tar archives while COPY does not.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- Build arguments declared before FROM are only visible to FROM lines.
- A .dockerignore file controls what reaches the build context.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
gupin [repair] instruction #1: the latest tag is mutable and breaks reproducible builds
gupin [pass] instruction #2: ADD auto-extracts local tar archives while COPY does not
gupin [pass] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
gupin [pass] instruction #4: build arguments declared before FROM are only visible to FRO
gupin [note] instruction #5: a .dockerignore file controls what reaches the build context
gupin [pass] instruction #6: each RUN line creates a layer, so cleanup in a later line do
gupin [repair] instruction #7: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

gupin only handles rootfs trace for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
