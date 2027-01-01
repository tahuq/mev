# mev

mev is a Python utility that inspects email addresses and headers for spamtrap review issues and returns a precise exit code.

mev - spamtrap review for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/mev/releases) and [wiki](https://github.com/tahuq/mev/wiki)

## Motivation

It is easy to assume this is solved. It is not: a valid syntax says nothing about whether the mailbox exists, while the local part is case-sensitive by spec but almost never in practice.

## Getting it

```sh
pip install git+https://github.com/tahuq/mev
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m mev sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## What it catches

- Internationalized addresses need SMTPUTF8 support end to end.
- Display names with commas must be quoted.
- Header lines must be folded under 998 characters.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. The local part is case-sensitive by spec but almost never in practice. Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. Header lines must be folded under 998 characters. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
mev [pass] address #1: a valid syntax says nothing about whether the mailbox exists
mev [note] address #2: the local part is case-sensitive by spec but almost never in
mev [note] address #3: internationalized addresses need SMTPUTF8 support end to end
mev [pass] address #4: display names with commas must be quoted
mev [note] address #5: header lines must be folded under 998 characters
mev [pass] address #6: plus addressing (user+tag) is supported by many providers bu
mev [repair] address #7: a valid syntax says nothing about whether the mailbox exists
mev [note] address #8: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
