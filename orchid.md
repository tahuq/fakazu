# nohij

nohij is a TypeScript utility that inspects dates and durations for yearday report issues and returns a precise exit code.

nohij - yearday report for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

It is easy to assume this is solved. It is not: epoch timestamps can be seconds, milliseconds or microseconds, while adding a month to January 31 has no single right answer.

## Getting it

```sh
npm install github:tahuq/fakazu
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx nohij sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N timestamps |

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Time zone abbreviations like CST are ambiguous across regions.
- The IANA time zone database changes several times a year.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year.

## Sample output

```
nohij [note] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
nohij [pass] timestamp #2: adding a month to January 31 has no single right answer
nohij [pass] timestamp #3: leap seconds exist in UTC but most systems ignore them
nohij [pass] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
nohij [pass] timestamp #5: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
