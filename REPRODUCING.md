# Reproducing the ISM Printer

Standalone generator: `scripts/build_printer.py`. Tree keeps `kicad/`, `fab/`, `firmware/`, `shell/`, and `scripts/` at the repository root.

## Shared pins (CAD CI)

Checkout beside this tree (same layout CI uses):

- `ism-kicad-library` @ `03ef1296e7b5082cb1ba091fed146666599f1cbb` → `.deps/library`, then `ln -sfn .deps/library common` and `ln -sfn library .deps/common`
- `ism-hardware-build-tools` @ `c3c0c61636a2f96c0ee50e68ff98bfe933381b8f` → overlay as `scripts/` (keep a copy of `build_printer.py`)
- `ism-cad-verifier` @ `69b12c03051669784ef25d67d9bab177906ffdce` → `tools/` for `cad_verify.py`

Historical source baseline: monorepo revision [1e7f6c93](https://github.com/squirelworks/international-squirrel-machines/tree/1e7f6c93bb9fa88a6060b67d5cb8532861da5914/printer).
