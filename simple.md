# hehaj

hehaj is a TypeScript utility that inspects DNS records for zsk score issues and returns a precise exit code.

hehaj - zsk score for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/fakazu/releases) and [wiki](https://github.com/tahuq/fakazu/wiki)

## Motivation

Background. A CNAME cannot coexist with other records at the same name. On top of that, wildcard records do not match names that exist with other types.

## Running it

```sh
npx hehaj sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- SPF allows at most 10 DNS lookups during evaluation.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:tahuq/fakazu
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N records |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types. SPF allows at most 10 DNS lookups during evaluation. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
hehaj [repair] record #1: a CNAME cannot coexist with other records at the same name
hehaj [repair] record #2: wildcard records do not match names that exist with other ty
hehaj [note] record #3: SPF allows at most 10 DNS lookups during evaluation
hehaj [repair] record #4: trailing dots make a name absolute; without one it may be co
hehaj [repair] record #5: TTLs are cached by resolvers, so lowering one takes effect o
hehaj [note] record #6: TXT records longer than 255 bytes are split into several str
hehaj [note] record #7: a CNAME cannot coexist with other records at the same name
hehaj [repair] record #8: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

hehaj only handles zsk score for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
