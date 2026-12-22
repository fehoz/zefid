# zefid

This repository holds zefid, a dependency-free Python helper that makes rate bucket on log files predictable.

zefid: compact log utility for rate bucket (python)

## Docs

- [Usage guide](./USAGE.md)
- [Design notes](./DESIGN.md)
- [Releases](https://github.com/fehoz/zefid/releases)
- [Wiki](https://github.com/fehoz/zefid/wiki)

## Why

Two details cause most bugs here. First, multi-line stack traces break line-oriented tools. Second, log rotation can split one event across two files.

## Install

```sh
pip install git+https://github.com/fehoz/zefid
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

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

## Edge cases it handles

- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- Time zones are often implied rather than written.
- ANSI colour codes end up in files when a TTY is detected wrongly.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Multi-line stack traces break line-oriented tools. Log rotation can split one event across two files. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Time zones are often implied rather than written. ANSI colour codes end up in files when a TTY is detected wrongly. Timestamps come in several formats in the same file once services are mixed.

## Example report

```
zefid: line 1: ok - multi-line stack traces break line-oriented tools
zefid: line 2: fix - log rotation can split one event across two files
zefid: line 3: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
zefid: line 4: fix - time zones are often implied rather than written
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
