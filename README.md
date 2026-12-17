# xovef-epoch-map

xovef-epoch-map handles epoch map for dates and durations with no configuration and no third-party packages.

xovef-epoch-map - epoch map for dates and durations, in TypeScript


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about epoch map
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/xovef-epoch-map/releases) and [wiki](https://github.com/gomyx/xovef-epoch-map/wiki)

## Getting it

```sh
npm install github:gomyx/xovef-epoch-map
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx xovef-epoch-map sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. Leap seconds exist in UTC but most systems ignore them. On top of that, epoch timestamps can be seconds, milliseconds or microseconds.

## What it catches

- The IANA time zone database changes several times a year.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Adding a month to January 31 has no single right answer.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
xovef-epoch-map [pass] timestamp #1: leap seconds exist in UTC but most systems ignore them
xovef-epoch-map [pass] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
xovef-epoch-map [pass] timestamp #3: the IANA time zone database changes several times a year
xovef-epoch-map [note] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
xovef-epoch-map [note] timestamp #5: adding a month to January 31 has no single right answer
xovef-epoch-map [note] timestamp #6: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
