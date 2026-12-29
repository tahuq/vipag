# wavuj

wavuj exists because meta lint on HTML pages kept going wrong in our scripts.

Meta lint checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/vipag/releases) and [wiki](https://github.com/tahuq/vipag/wiki)

## Setup

```sh
npm install github:tahuq/vipag
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx wavuj sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |

## The problem

Heading levels are often skipped, which hurts navigation for screen readers. That alone justifies a check. Add the fact that browsers repair broken markup differently than strict parsers.

## Checks

- Relative links resolve against the base element when one is present.
- A canonical link only helps when it points to a reachable page.
- Inline event handlers block a strict content security policy.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads pages incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Heading levels are often skipped, which hurts navigation for screen readers. Browsers repair broken markup differently than strict parsers. Relative links resolve against the base element when one is present. A canonical link only helps when it points to a reachable page. Inline event handlers block a strict content security policy. The lang attribute affects hyphenation and screen reader voice.

## Example run

```
[FIXABLE] wavuj page=1 heading levels are often skipped, which hurts navigation for
[OK] wavuj page=2 browsers repair broken markup differently than strict parser
[FIXABLE] wavuj page=3 relative links resolve against the base element when one is 
[OK] wavuj page=4 a canonical link only helps when it points to a reachable pa
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

wavuj only handles meta lint for HTML pages. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest page that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
