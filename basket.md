# gaqez

I wrote gaqez after the third time onbuild summary in Dockerfiles broke a release; it is one Python file.

gaqez - onbuild summary for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

It is easy to assume this is solved. It is not: ADD auto-extracts local tar archives while COPY does not, while a .dockerignore file controls what reaches the build context.

## Running it

```sh
python -m gaqez sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Build arguments declared before FROM are only visible to FROM lines.
- The latest tag is mutable and breaks reproducible builds.

## Getting it

```sh
pip install git+https://github.com/tahuq/fakazu
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N instructions |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Build arguments declared before FROM are only visible to FROM lines. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
gaqez [pass] instruction #1: ADD auto-extracts local tar archives while COPY does not
gaqez [pass] instruction #2: a .dockerignore file controls what reaches the build context
gaqez [pass] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
gaqez [repair] instruction #4: each RUN line creates a layer, so cleanup in a later line do
gaqez [note] instruction #5: build arguments declared before FROM are only visible to FRO
gaqez [note] instruction #6: the latest tag is mutable and breaks reproducible builds
gaqez [pass] instruction #7: ADD auto-extracts local tar archives while COPY does not
gaqez [repair] instruction #8: a .dockerignore file controls what reaches the build context
gaqez [note] instruction #9: shell-form CMD runs under /bin/sh -c and does not receive si
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
