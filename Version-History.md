# Version History

A summary of all releases. Full release notes are on the [releases page](https://github.com/TF2Autoswap/releases/releases).

---

## v4.8 — Current release

Skin and material swaps, map prop swaps, prop size checking, and security hardening.

**Security**
- CRITICAL: schema file size validation — `load_schema()` enforces a 200MB limit on `items_game.txt`
- CRITICAL: cache file size validation — 100MB limit; oversized caches are deleted and regenerated
- 12 new security regression tests in `tests/test_security_schema.py`

**Added**
- Skin / material swaps — apply a custom reskin to any weapon or cosmetic, either by importing a folder from disk or copying another in-game item's textures. All materials pass through the non-optional safety layer, which refuses anything usable as a wallhack
- Prop size checking — prop swaps compare hull bounding boxes and warn at 2.5x or more difference on the longest axis
- Material transport for disk imports — sibling `materials/` folders are bundled and safety checked
- Organised import folders — `imports/` with `cosmetics/`, `weapons/`, `props/` and `inventory/` subfolders

**Changed**
- State directory moved from `output/.tf2autoswap/` to `.tf2autoswap/` at the project root
- Dependencies are declared in `pyproject.toml` and installed with the project, rather than fetched at run time

---

## v4.7 [Legacy]

Bug fixes, schema caching, and the startup risk acknowledgement system.

**Fixed**
- World model flat path generation — minigun and similar flat-structure weapons now pack correctly
- Windows pip PATH warning suppressed on first run
- Custom output paths with no `.vpk` extension now have the filename appended automatically
- Shell-special characters (`|`, `&`, `;`, etc.) added to invalid path character checks
- Festive ornament models excluded from weapon searches via path-based blocklist

**Changed**
- All-class items with no class-specific variants now appear in all class searches

**Added**
- Schema caching — `items_game.txt` parsed once, cached to `output/schema_cache.json`. Refreshes automatically after TF2 updates.
- Startup risk warning — shown on every run. First run requires typing `agree` before continuing. Covers VAC risk, competitive league policies, and using the tool while TF2 is closed.
- Acknowledgement flag — stored in `output/.acknowledged` as a SHA256 hash for light tamper-resistance. Verifiable with: `hashlib.sha256(b"tf2autoswap_acknowledged").hexdigest()`. In v4.8 this moved to `.tf2autoswap/.acknowledged` at the project root.

---

## v4.6 [Legacy]

- World model detection fixed — weapons now pack both viewmodel and worldmodel correctly
- All-class cosmetic class filtering fixed — correct class variants shown per class search
- Duplicate weapon search results removed
- Weapon search clutter filtered — animation rigs, arm models, skin variants removed from results by default
- Path validation on custom output paths
- Subfolder mod scanning in the mod manager
- Keyword normalisation — apostrophes and punctuation stripped before searching
- Friendly name reverse search — search by item name, not just internal keyword
- Auto-select when only one result is found
- Menu selection confirmation line added
- Smarter "did you mean" suggestions
- Melee world model note — clarifies viewmodel-only is expected for melee weapons

---

## v4.5 [Legacy]

- Broadened equip region mismatch warnings for cosmetics
- Preloader write warning — requires typing `yes` before writing to the preloader folder
- Output folder and log file moved to be self-contained within the tool folder

---

## v4.4 [Legacy]

- Weapon swaps — swaps both viewmodel and worldmodel in one operation
- Slot mismatch warnings for weapons
- `--weapon` CLI flag
- Interactive menu expanded to 4 options

---

## v4.3 [Legacy]

- Preloader native addon folder output format
- Dry run preview — `--dry-run` flag and interactive preview at confirm step
- `--list-installed` shows native addon folders and loose VPKs

---

## v4.2 [Legacy]

- TF2autoswap rename
- Top-level interactive menu
- List and remove built mods
- Direct output to preloader folder — `--to-preloader` flag
- `--version` flag

---

## v4.0-beta [Legacy]

- Core/interface architecture split — `tf2_core.py` separated from interface
- Error logging to `tf2autoswap.log`
- Typed exceptions for error handling

---

## v3 [Legacy]

- Schema parsing via `tf2_schema.py`
- Friendly item names from `items_game.txt`
- Head-clip warnings

---

## v2 [Legacy]

- Interactive guided mode
- Import custom models from disk with automatic materials bundling
- "Did you mean" typo suggestions
- Cross-platform TF2 path detection
- Auto-install of `vpk` library

---

## v1 [Legacy]

- Initial release — command line only
- Core swap engine
- Linux only
- The proof of concept that started everything