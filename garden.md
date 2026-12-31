# kusas

I wrote kusas after the third time forwarder stats in DNS records broke a release; it is one TypeScript file.

kusas - forwarder stats for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

The short version: TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Also, a CNAME cannot coexist with other records at the same name.

## Running it

```sh
npx kusas sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- SPF allows at most 10 DNS lookups during evaluation.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TXT records longer than 255 bytes are split into several strings.

## Getting it

```sh
npm install github:tahuq/fakazu
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N records |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. Wildcard records do not match names that exist with other types.

## Sample output

```
kusas [repair] record #1: TTLs are cached by resolvers, so lowering one takes effect o
kusas [repair] record #2: a CNAME cannot coexist with other records at the same name
kusas [note] record #3: SPF allows at most 10 DNS lookups during evaluation
kusas [note] record #4: trailing dots make a name absolute; without one it may be co
kusas [note] record #5: TXT records longer than 255 bytes are split into several str
kusas [pass] record #6: wildcard records do not match names that exist with other ty
kusas [repair] record #7: TTLs are cached by resolvers, so lowering one takes effect o
kusas [pass] record #8: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

kusas only handles forwarder stats for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
