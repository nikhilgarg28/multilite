# multilite

Multi-writer SQLite with end-to-end encrypted sync, built on [homebase](https://github.com/nikhilgarg28/homebase).

**Not ready for use.** This repo reserves the `multilite` name on [crates.io](https://crates.io/crates/multilite), [npm](https://www.npmjs.com/package/multilite), and PyPI until the SQL layer ships. API unstable.

See [LAUNCH_CHECKLIST.md](https://github.com/nikhilgarg28/homebase/blob/main/LAUNCH_CHECKLIST.md) for launch gates.

## Layout

| Path | Registry | Publish from |
|------|----------|--------------|
| `crate/` | [crates.io/crates/multilite](https://crates.io/crates/multilite) | `cargo publish -p multilite` |
| `npm/` | [npmjs.com/package/multilite](https://www.npmjs.com/package/multilite) | `cd npm && npm publish` |
| `python/` | PyPI `multilite` | `cd python && python -m build && twine upload dist/*` |

## Publish (maintainers)

```bash
# Rust
cargo publish -p multilite

# npm
cd npm && npm publish --access public

# PyPI
cd python && python -m venv .venv && source .venv/bin/activate
pip install build twine && python -m build && twine upload dist/*
```
