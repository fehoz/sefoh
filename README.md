# sefoh

This repository holds sefoh, a dependency-free Python helper that makes dedup scan on log files predictable.

sefoh: compact log utility for dedup scan (python)


## Links

- [Releases](https://github.com/fehoz/sefoh/releases) and [wiki](https://github.com/fehoz/sefoh/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: timestamps come in several formats in the same file once services are mixed, and time zones are often implied rather than written.

## Usage

```sh
python -m sefoh input.log
```

Or from code:

```python
from main import run

status = run(["--report", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Multi-line stack traces break line-oriented tools.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- Log rotation can split one event across two files.
- ANSI colour codes end up in files when a TTY is detected wrongly.

## Install

```sh
pip install git+https://github.com/fehoz/sefoh
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N lines |
| `--report json` | print findings as one JSON object per line |

## Limitations

It does not try to repair every malformed line; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Timestamps come in several formats in the same file once services are mixed. Time zones are often implied rather than written. Multi-line stack traces break line-oriented tools. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Log rotation can split one event across two files. ANSI colour codes end up in files when a TTY is detected wrongly.

## Example report

```
sefoh: line 1: fix - timestamps come in several formats in the same file once ser
sefoh: line 2: fix - time zones are often implied rather than written
sefoh: line 3: ok - multi-line stack traces break line-oriented tools
sefoh: line 4: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
sefoh: line 5: warn - log rotation can split one event across two files
sefoh: line 6: ok - ANSI colour codes end up in files when a TTY is detected wro
sefoh: line 7: ok - timestamps come in several formats in the same file once ser
sefoh: line 8: fix - time zones are often implied rather than written
sefoh: line 9: warn - multi-line stack traces break line-oriented tools
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
