# gamej

Need frontmatter map for Markdown files without pulling in a framework? gamej does that one job in plain TypeScript.

gamej: compact md utility for frontmatter map (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about frontmatter map
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/gamej/releases) and [wiki](https://github.com/fehoz/gamej/wiki)

## Why

Two details cause most bugs here. First, heading anchors differ between renderers when titles contain punctuation or emoji. Second, HTML blocks inside Markdown switch the parser into a different mode.

## Usage

```sh
npx gamej input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.
- Setext headings (underlined with === or ---) are easy to miss with a regex.
- Fenced code blocks can use backticks or tildes, and the fence length matters.
- Trailing double spaces create hard line breaks that editors often strip.

## Install

```sh
npm install github:fehoz/gamej
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Heading anchors differ between renderers when titles contain punctuation or emoji. HTML blocks inside Markdown switch the parser into a different mode. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Setext headings (underlined with === or ---) are easy to miss with a regex. Fenced code blocks can use backticks or tildes, and the fence length matters. Trailing double spaces create hard line breaks that editors often strip.

## Example report

```
gamej: file 1: warn - heading anchors differ between renderers when titles contain
gamej: file 2: fix - HTML blocks inside Markdown switch the parser into a differe
gamej: file 3: fix - CommonMark and GitHub Flavored Markdown disagree on some lis
gamej: file 4: warn - setext headings (underlined with === or ---) are easy to mis
gamej: file 5: warn - fenced code blocks can use backticks or tildes, and the fenc
gamej: file 6: warn - trailing double spaces create hard line breaks that editors 
gamej: file 7: fix - heading anchors differ between renderers when titles contain
gamej: file 8: fix - HTML blocks inside Markdown switch the parser into a differe
gamej: file 9: ok - CommonMark and GitHub Flavored Markdown disagree on some lis
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
