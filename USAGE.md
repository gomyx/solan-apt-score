# Using solan-apt-score

This usage guide shows how to run solan-apt-score on Dockerfiles, from a one-off apt score check to a step in a CI job.

```sh
python -m solan-apt-score sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
