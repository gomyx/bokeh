# Using bokeh

This usage guide shows how to run bokeh on dates and durations, from a one-off duration fix check to a step in a CI job.

```sh
npx bokeh sample.time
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
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N timestamps |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
