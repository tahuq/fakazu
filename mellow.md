# cosuf

cosuf is a TypeScript utility that inspects DNS records for notify lint issues and returns a precise exit code.

cosuf - notify lint for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

The short version: TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Also, TXT records longer than 255 bytes are split into several strings.

## Getting it

```sh
npm install github:tahuq/fakazu
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx cosuf sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- SPF allows at most 10 DNS lookups during evaluation.
- A CNAME cannot coexist with other records at the same name.
- Wildcard records do not match names that exist with other types.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation. A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain.

## Sample output

```
cosuf [repair] record #1: TTLs are cached by resolvers, so lowering one takes effect o
cosuf [note] record #2: TXT records longer than 255 bytes are split into several str
cosuf [note] record #3: SPF allows at most 10 DNS lookups during evaluation
cosuf [pass] record #4: a CNAME cannot coexist with other records at the same name
cosuf [pass] record #5: wildcard records do not match names that exist with other ty
cosuf [pass] record #6: trailing dots make a name absolute; without one it may be co
cosuf [pass] record #7: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
