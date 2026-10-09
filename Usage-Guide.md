# Usage Guide

TF2autoswap has two modes — interactive and command line.

---

## Interactive mode

Run with no arguments to open the main menu:

```
python3 tf2autoswap.py
```

Throughout this page `python3` means the interpreter inside your virtualenv, so
`venv/bin/python tf2autoswap.py` on Linux and `venv\Scripts\python tf2autoswap.py` on
Windows. If you use fish, `./run.fish` handles this for you.

The menu has eight options:

| Option | What it does |
| --- | --- |
| 1. Create a cosmetic swap | Guided flow for swapping cosmetic items |
| 2. Create a weapon swap | Guided flow for swapping weapon models |
| 3. Create a skin / material swap | Swap the textures on an item |
| 4. Create a map prop swap | Swap map prop models, with size checking |
| 5. List / remove mods I've made | Browse and delete built mods |
| 6. List addons in the preloader folder | See what is installed in the preloader |
| 7. Load inventory from file | Pick items from your own inventory |
| 8. What's changed in this version | Show the changelog for this release |

Options 3 and 4 only appear when `tf2_material.py` is present alongside the other modules.
If it is missing, the menu shows six options and skips those two.

---

## Searching for items

The tool searches TF2's internal file names (keywords) for items.

Search is flexible:

- Spaces and underscores both work — searching `hot air` finds `hot_air`
- Punctuation is ignored — `crusader's getup` finds `crusaders_getup`
- If a keyword returns no results, the tool searches item names automatically
- If there is only one match, it is selected automatically
- Typos get a "did you mean" suggestion

### Finding keywords manually

If you need to find a keyword yourself, use backpack.tf:

1. Go to `https://backpack.tf/overview/Item Name`
2. Find the line that says **Player model defined as** — the keyword is the file name shown there

---

## Risk warning

On first run the tool shows a risk warning covering VAC bans, competitive league policies,
and using the tool while TF2 is closed. Type `agree` to accept and continue. On subsequent
runs a one-line reminder is shown instead.

To reset the acknowledgement (for testing or a fresh install), delete
`.tf2autoswap/.acknowledged` from the tool folder.

---

## Command line reference

The first two arguments are the replacement source and the item to replace. Everything else
is a flag.

| Flag | What it does |
| --- | --- |
| `--version` | Print the version and exit |
| `--weapon` | Swap weapons instead of cosmetics |
| `--prop` | Map prop model swap mode |
| `--skin` | Skin / material swap mode (interactive only) |
| `--filter CLASS` | Restrict to items for one class, e.g. `--filter pyro` |
| `--import PATH` | Use a local `.mdl` file as the replacement source |
| `--out PATH` | Custom output path, file or folder |
| `--to-preloader` | Write straight to the Casual Preloader addons folder |
| `--preloader PATH` | Override the preloader addons folder location |
| `--tf2 PATH` | Override the TF2 `tf/` directory |
| `--dry-run` | Show what would be built without writing anything |
| `--list` | Search for items without building |
| `--list-mods` | List mods you have built |
| `--list-installed` | List addons in the preloader folder |
| `--debug-inventory FILE` | Diagnose why items in an inventory JSON file are not matching as swap sources |

### Dry run

Use `--dry-run` to preview a swap without writing any files:

```
python3 tf2autoswap.py scattergun pistol --weapon --dry-run
```

This shows the files that would be built and their sizes, then exits without saving anything.
Also available as a preview in interactive mode at the confirm step.
