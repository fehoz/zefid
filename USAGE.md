# Using zefid

This repository holds zefid, a dependency-free Python helper that makes rate bucket on log files predictable.


```sh
python -m zefid input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N lines |
| `--stdin` | read from standard input instead of a file |
