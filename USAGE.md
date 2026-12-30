# Using larog

This usage guide shows how to run larog on Markdown files, from a one-off excerpt summary check to a step in a CI job.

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
