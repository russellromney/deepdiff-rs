# ROADMAP

## v0.1 — Core diff with the most-used options (target: 1-2 weekends)

Goal: `from deepdiff_rs import DeepDiff; diff = DeepDiff(a, b)` produces a result structure indistinguishable from `deepdiff.DeepDiff(a, b)` for the common case.

### "Common case" defined

Walking real-world `deepdiff` usage (CI tests, config diff, snapshot tests), the heavy users hit:

- `DeepDiff(a, b)` with no options
- `ignore_order=True` for set/list comparison
- `exclude_paths=[...]` for ignoring known-volatile fields (timestamps, generated IDs)
- `verbose_level=2` for full value reporting

These four cover ~80% of real usage. Everything else is the long tail.

### Scope (v0.1)

Inputs:

- Python `dict`, `list`, `tuple`, `set`, `frozenset`, `str`, `int`, `float`, `bool`, `None`.
- Nested arbitrarily.
- Out of scope for v0.1: `datetime`, custom classes, numpy arrays, `Decimal`. Raise `TypeError` with a clear message ("type X not supported in v0.1; see ROADMAP for v0.2 plans").

Options:

- `ignore_order: bool = False` — match unordered iterables by content.
- `exclude_paths: list[str] = []` — paths in `deepdiff`'s `root['x']['y']` notation.
- `verbose_level: int = 1` — 1 = compact, 2 = full old/new values.

Output:

A mapping (subclass of `dict` for compatibility) with these keys when populated:
- `values_changed`
- `type_changes`
- `dictionary_item_added`
- `dictionary_item_removed`
- `iterable_item_added`
- `iterable_item_removed`
- `set_item_added`
- `set_item_removed`

Each value is a mapping path → `{old_value, new_value}` (verbose=2) or path → omitted-value (verbose=1).

### Non-goals (v0.1)

- `math_epsilon`, `significant_digits`, `truncate_datetime` — defer to v0.2.
- `ignore_string_case`, `ignore_numeric_type_changes` — defer to v0.2.
- `custom_operators`, `report_repetition`, `cutoff_distance_for_pairs` — defer to v0.3.
- `DeepHash`, `DeepSearch` — separate exports, defer to v0.4.

### Implementation shape

```
deepdiff-rs/
├── Cargo.toml              # pyo3 deps
├── pyproject.toml          # maturin
├── src/
│   ├── lib.rs              # PyO3 module entry, ~80 lines
│   ├── value.rs            # internal Value enum (PyAny → Value tree), ~150 lines
│   ├── diff.rs             # recursive diff algorithm, ~250 lines
│   ├── path.rs             # deepdiff-style path strings, ~80 lines
│   └── exclude.rs          # exclude_paths matching, ~50 lines
├── python/
│   └── deepdiff_rs/
│       └── __init__.py     # re-exports + DeepDiff result-dict subclass (~100 lines)
├── tests/
│   ├── test_basic.py
│   ├── test_compat.py      # cross-check against `deepdiff` reference
│   └── test_options.py
├── bench/
│   └── compare.py
└── Makefile
```

### Algorithm

Two passes over the input:

**Pass 1: Materialize.** Walk the Python object tree once, producing a Rust `Value` tree. Hash sets/dicts up front so `ignore_order` lookups are O(1). Materializing means we pay GIL crossing once instead of per-comparison.

**Pass 2: Diff.** Recursively compare two `Value` trees, accumulating differences into a typed result struct keyed by deepdiff-style path strings (`"root['users'][0]['name']"`).

Path strings: built lazily during diff via a path stack (`Vec<PathSegment>`), serialized only when emitting a difference. Avoids string allocation for matching subtrees.

Output marshaling: emit a Python dict-of-dicts that mirrors `deepdiff`'s structure exactly. The `__init__.py` wraps it in a `DeepDiff` class that subclasses `dict` so `bool(diff)`, `diff == {}`, and `diff.to_json()` all behave like the reference.

### Compatibility testing

The hardest part. `deepdiff`'s output format is fiddly — exact key names, exact path-string syntax, exact value formatting. v0.1 ships with a property-test rig:

1. Generate random Python data structures via `hypothesis`.
2. Mutate one randomly to produce `b`.
3. Run both `deepdiff.DeepDiff(a, b)` and `deepdiff_rs.DeepDiff(a, b)`.
4. Assert structural equality of the result dicts.

Run a few thousand cases in CI. Any divergence is a v0.1 blocker.

### Benchmarks

Workloads:

1. **Config diff:** two ~1MB JSON files (Kubernetes manifests, terraform plans). Few diffs.
2. **API response diff:** two 10MB JSON arrays of objects. Many diffs scattered through.
3. **Snapshot test:** small dicts (~100 keys), but called 10k times in a loop (representative of pytest).

Target: ≥10× on (1) and (2); ≥5× on (3). The (3) case is the test-suite use case where startup cost matters and may dominate at small sizes.

### Estimated LLM coding effort

| Slice | Tokens (rough) |
|-------|----------------|
| Repo skeleton + Cargo + pyproject + Makefile | 5k |
| `src/value.rs` (PyAny → Value, hashing for unordered) | 30k |
| `src/path.rs` (path stack + serialization) | 10k |
| `src/diff.rs` (recursive diff + emit) | 50k |
| `src/exclude.rs` (path-pattern match) | 15k |
| `src/lib.rs` (PyO3 entry, marshal result back to Python) | 25k |
| `python/deepdiff_rs/__init__.py` (DeepDiff result class) | 15k |
| `tests/test_basic.py` + `test_options.py` | 25k |
| Hypothesis-driven `test_compat.py` | 35k |
| Bench harness + tuning | 15k |
| Iteration / API parity debugging (this is the long tail — `deepdiff`'s output format has surprises) | 80k |
| README/CHANGELOG/CI workflow | 10k |
| **Total** | **~315k tokens** |

Significantly bigger than `jmespath-rs` (~125k) — half of that is the compatibility-debugging tail. `deepdiff`'s output format is precise enough that "close enough" doesn't ship; you have to match it exactly or users get false-positive test failures during migration.

Reasonable timeline: a focused weekend gets you to "passes hand-written tests"; the second weekend is the property-test grind to ship.

## v0.2 — Numeric tolerances + datetime + numpy

The "long tail of useful options":

- `math_epsilon: float` — float comparison with absolute tolerance.
- `significant_digits: int` — float comparison with relative tolerance.
- `truncate_datetime: str` — bucket datetimes to year/month/day/hour/minute.
- `ignore_string_case: bool`.
- `ignore_numeric_type_changes: bool` — `1 == 1.0` instead of `int → float`.
- `datetime` support (compare and emit ISO strings in paths).
- `numpy.ndarray` support (delegate to numpy element-wise compare for the leaf check).

Estimated effort: ~150k tokens. Most of this is testing — the implementations are individually small.

## v0.3 — Custom operators + report_repetition

The genuinely complex bits:

- `custom_operators: list[BaseOperator]` — user-defined comparison rules per type.
- `report_repetition: bool` — for `ignore_order`, report when an item appears N times in `b` vs M times in `a`.
- `cutoff_distance_for_pairs` and the LCS-based pairing heuristic for `ignore_order`.

Estimated effort: ~200k tokens. The pairing heuristic is the tricky one — it's an O(n²) cost for accurate output and `deepdiff` has years of optimization on top of it.

## v0.4 — Sibling exports

`deepdiff` ships several related utilities. Bundle them into the same wheel for true drop-in:

- `DeepHash` — content-addressed hashing of arbitrary objects. Native fit for Rust.
- `DeepSearch` — search nested structures for a substring or value.
- `extract` — XPath-like field extraction by deepdiff path string.

Estimated effort: ~120k tokens combined. `DeepHash` is the biggest piece and the most Rust-friendly (hash combination over a tree walk).

## v1.0 — Wheel distribution + adoption

- `cibuildwheel` for manylinux + macOS (x86_64 + arm64) + Windows.
- Publish to PyPI as `deepdiff-rs`.
- Blog post + Show HN with benchmark numbers.
- Once `pytest-deepdiff` and a couple of CI-tooling repos add `deepdiff-rs` as their faster-path import, call it 1.0.
