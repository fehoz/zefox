# larog

larog grew out of a script I kept copying between projects to handle excerpt summary in Markdown files.

larog: compact md utility for excerpt summary (typescript)


## Links

- [Releases](https://github.com/fehoz/zefox/releases) and [wiki](https://github.com/fehoz/zefox/wiki)

## Why

The tool exists because CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. A related trap is that heading anchors differ between renderers when titles contain punctuation or emoji.

## Install

```sh
npm install github:fehoz/zefox
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx larog input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N files |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- Fenced code blocks can use backticks or tildes, and the fence length matters.
- Setext headings (underlined with === or ---) are easy to miss with a regex.
- HTML blocks inside Markdown switch the parser into a different mode.

## FAQ

**Does it change my Markdown files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It does not try to repair every malformed file; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Heading anchors differ between renderers when titles contain punctuation or emoji. Fenced code blocks can use backticks or tildes, and the fence length matters. Setext headings (underlined with === or ---) are easy to miss with a regex. HTML blocks inside Markdown switch the parser into a different mode. Trailing double spaces create hard line breaks that editors often strip.

## Example report

```
larog: file 1: ok - CommonMark and GitHub Flavored Markdown disagree on some lis
larog: file 2: warn - heading anchors differ between renderers when titles contain
larog: file 3: fix - fenced code blocks can use backticks or tildes, and the fenc
larog: file 4: ok - setext headings (underlined with === or ---) are easy to mis
larog: file 5: fix - HTML blocks inside Markdown switch the parser into a differe
larog: file 6: warn - trailing double spaces create hard line breaks that editors 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
