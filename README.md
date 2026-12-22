# bokeh

Repairing durations within date data broke my releases thrice; bokeh, a single TypeScript script, is the response.

bokeh: TypeScript fixer of durations in time data


## Reference material

- [Instructions](./USAGE.md) - running it, switches, status codes
- [Architecture notes](./DESIGN.md) - boundaries and output shape
- [Questions](./FAQ.md) - on repairing durations
- [History of changes](./CHANGELOG.md) - each release
- [Demonstrations](./EXAMPLES.md) - files with their output
- [Packaged builds](../../releases) plus [wiki notes](../../wiki)

## Setting up

```sh
npm install github:gomyx/bokeh
```

Single file, standard library only. Node from version 20 is expected.

## Running it

```sh
npx bokeh sample.time
```

From code:

```ts
import { run as repair } from "./index";

process.exitCode = repair(["--format ndjson", "schedule.time"]);
```

You receive 0 when everything is fine, 1 if something deserves review and 2 for unusable input.

## Flags

| Switch | Result |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N timestamps |
| `--fail-fast` | quit at the earliest problem |
| `--silent` | suppress output; rely on the exit code |

## Motivation

It is easy to assume this is solved. Hardly: civil time gains leap adjustments that typical software disregards, and short zone labels such as CST point to differing offsets around the globe.

## What it catches

- The IANA time zone database changes several times a year.
- One month past the end of January could fall on more than one date.
- Week numbers and day-of-year forms are legal under the ISO standard alongside the usual one.
- A Unix number may count whole seconds, thousandths or millionths.

## Questions

**Is there a size ceiling?**
Stamps are read singly, therefore disk capacity matters long before memory.

**Does it work in pipelines?**
That is the main use. Branch on the status or read the JSON lines.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.


## Contributing

Patches with a fixture are easy to merge.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. An abbreviation alone cannot identify an offset. Zone data goes stale because governments keep altering it. Month arithmetic from a month's end forces a choice. Calendar, week and ordinal notations are all permitted by 8601. Check the magnitude of an epoch value before assuming its unit.

## Sample output

```
bokeh <ok> stamp 1: leap adjustments exist even if clocks ignore them
bokeh <ok> stamp 2: letter codes for zones can mean several offsets
bokeh <info> stamp 3: zone rules are revised often
bokeh <fix> stamp 4: month end arithmetic has multiple readings
```

## Verification

Fixtures in tests/ sit beside expected output for each check, and any byte of difference fails. Repairing a defect means adding one more fixture.

## Choices made

The error stream takes notes, the standard stream takes results. Where something is unclear, it says so instead of assuming. Results keep a fixed order, so reruns match.

## History

- v0.1.0: the first tag.
