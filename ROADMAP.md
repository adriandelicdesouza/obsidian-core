# Roadmap

Current version: 0.3.1 (see CHANGELOG.md).

## Done

- Frontmatter and Obsidian property parsing and writing.
- `[[wiki link]]` parsing and creation.
- Raw (immutable, append-only) and generated record stores.
- Versioning and relationships between entities.
- Test suite and CI (`.github/workflows/ci.yml`).
- 0.3.1: generated metadata uses JSON values like raw logs (parser consistency); CHANGELOG.md with release notes.

## Next

1. Search foundation. The README lists search as a future goal. On hold: the owner cancelled the
   knowledge index / retrieval work (homeserver-ai D-R-23), so a search module needs a fresh decision
   that it is not an index.
2. Atomic writes for the stores (temp file, `os.replace`, fsync) against concurrent writers
   (homeserver-ai finding OBS-08, deferred).
3. Keep CHANGELOG.md updated with every version bump.
