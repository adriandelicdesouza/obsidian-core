# Changelog

## 0.3.1 (2026-12-06)

### Fixed

- Generated record metadata now round-trips exactly. `GeneratedStore` wrote each value with `str()`
  and `GeneratedParser` read it back as YAML, so the string `"true"` came back as `True`, `"01"` as `1`,
  `None` as the string `"None"`, and dicts in Python repr form. Values are now written as JSON and read
  as JSON, the same convention `RawStore`/`RawParser` use since #57. The metadata is not part of
  `generated_id`, so the old path lost information without failing the integrity check.

### Compatibility

- Files written by 0.3.0 still parse: a metadata value that is not valid JSON is read with YAML, as
  before. New files quote string values (`` `"generated"` `` instead of `` `generated` ``).

## 0.3.0

- Raw records: `RawRecord` with timezone-aware timestamps and a content-derived `record_id`;
  `RawStore` (append-only daily logs) and `RawParser`, with JSON values for identifiers, metadata
  and payload (#57) and an integrity check on read.
- Generated records: `GeneratedRecord`, `GeneratedStore` (`append`, `append_many`, `read_day`) and
  `GeneratedParser` with header and section validation; generation chains (`generation_chain`,
  `is_successor`).
- Notes: frontmatter and Obsidian property parsing and writing that preserves the body; `append`,
  `append_generated` and `delete`; vault path safety (no escapes, symlink handling).
- Links: `[[wiki link]]` parsing and creation; note relationships.
- Public API tests, Ruff lint and pytest with coverage in CI across Python versions.
