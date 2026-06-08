# Roadmap

This page covers planned features and upcoming versions. Items may shift between versions as development progresses.

---

## Current version

**v4.6** — bug fixes and quality of life improvements. See [Version History](Version-History) for details.

---

## v4.7 — Search & stability

**Bug fixes:**
- `derive_world_base()` path fix — world models now pack correctly for standard weapons
- Custom path auto-appends filename if no `.vpk` extension is given
- Explicit invalid character check on custom output paths
- Suppress pip PATH warning on Windows on first run

**Search improvements:**
- All-class items with no class-specific variants show on all class searches
- Fix for festive prefix returning incorrect results in weapon search

---

## v4.75 — War paint & skin support

- Dedicated war paint and skin swap section, separate from standard weapon swaps
- War paints use a different system to standard model swaps and require their own handling

---

## v4.8 — Material swaps & map assets

- Standard material and texture swapping (VMT/VTF)
- Basic prop and model swapping for maps
- Map asset support kept deliberately simple given the complexity of Hammer

---

## v4.85 — Backend & site integration prep

- Headless / silent mode for automated pipelines
- Structured JSON output so external systems can parse results
- Proper exit codes for scripting and error handling
- Batch processing — swap multiple items in one invocation
- Config file support for setting TF2 path, output directory etc

---

## v4.9 — Final cleanup

- Bug fixes from v4.7 through v4.85
- Full code audit and tidy
- Documentation fully up to date
- Everything stable and tested before v5

---

## v4.95 — Final backend polish

- Any remaining site integration requirements
- Performance pass
- Edge case hardening

---

## v5 — GUI release

The major release. Everything changes here.

- **Frutiger Aero aesthetic** — glossy, glassy, soft, rounded
- **Colours** — black main, orange accent (TF2 colours)
- **Technology** — pywebview + HTML/CSS/JS for the glass/gradient look
- The clean core architecture means the GUI is a new front layer on a finished engine

**Features held for GUI:**
- Back navigation between steps
- Scrollable browsable result lists
- Settings memory
- Open output folder button
- Full visual polish

---

## Beyond v5

- Gamebanana release (planned to coincide with v5)
- mods.tf revival integration (in discussion)
- Ongoing community feedback and iteration