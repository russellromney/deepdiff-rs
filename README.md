# deepdiff-rs

Faster recursive structural diffs for Python. PyO3-bridged Rust implementation that mirrors the most-used surface of the Python [`deepdiff`](https://pypi.org/project/deepdiff/) library.

> **Status:** alpha. v0.1 targets the 80% case (`DeepDiff(a, b)` with default behavior); the long tail of `deepdiff`'s options follows in later milestones.

## Why

`deepdiff` is everywhere in CI: snapshot tests, config drift detection, API response comparison, golden-file checks. The Python implementation walks two object trees recursively in pure Python and gets slow on real-world payloads (5k-row API responses, deeply nested config dicts). A Rust core walking the same tree shape fixes that.

```python
# Before
from deepdiff import DeepDiff
diff = DeepDiff(old, new)

# After
from deepdiff_rs import DeepDiff
diff = DeepDiff(old, new)
```

## Caveat

Unlike `jmespath-rs`, this isn't a pure thin wrapper — there's no canonical Rust crate that does what `deepdiff` does. The diff algorithm is implemented here. The "thin wrapper" is over standard Rust JSON-like value handling (`serde_json::Value` or a native PyO3 walk).

## Install

```bash
pip install deepdiff-rs
```

## API (v0.1)

```python
from deepdiff_rs import DeepDiff

diff = DeepDiff(old, new)              # default: ordered, no path filtering
diff = DeepDiff(old, new, ignore_order=True)
diff = DeepDiff(old, new, exclude_paths=["root['secret']"])

# Result is a mapping with the same shape `deepdiff` produces:
# - values_changed
# - dictionary_item_added
# - dictionary_item_removed
# - iterable_item_added
# - iterable_item_removed
# - type_changes
```

The full `deepdiff` option matrix (`math_epsilon`, `significant_digits`, `report_repetition`, custom operators, etc.) is on the roadmap — see [ROADMAP.md](ROADMAP.md).

## Develop

```bash
make build     # maturin develop --release
make test      # pytest tests/
make bench     # benchmark vs reference deepdiff
```

## License

MIT.
