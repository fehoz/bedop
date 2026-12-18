# bedop

bedop is a small Python tool for word fix on text strings: it reads input, reports what it finds, and exits with a clear status code.

bedop: compact text utility for word fix (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about word fix
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/bedop/releases) and [wiki](https://github.com/fehoz/bedop/wiki)

## Why

The tool exists because whitespace includes more than space and tab in Unicode. A related trap is that Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Usage

```sh
python -m bedop input.txt
```

Or from code:

```python
from main import run

status = run(["--fix", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Grapheme clusters, not code points, are what users see as characters.
- Case folding is not the same as lowercasing for some scripts.
- A similarity ratio needs a stated denominator to be comparable.

## Install

```sh
pip install git+https://github.com/fehoz/bedop
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N strings |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Whitespace includes more than space and tab in Unicode. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Grapheme clusters, not code points, are what users see as characters. Case folding is not the same as lowercasing for some scripts. A similarity ratio needs a stated denominator to be comparable. The longest common subsequence is quadratic in time without pruning.

## Example report

```
bedop: string 1: ok - whitespace includes more than space and tab in Unicode
bedop: string 2: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
bedop: string 3: fix - grapheme clusters, not code points, are what users see as ch
bedop: string 4: fix - case folding is not the same as lowercasing for some scripts
bedop: string 5: ok - a similarity ratio needs a stated denominator to be comparab
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
