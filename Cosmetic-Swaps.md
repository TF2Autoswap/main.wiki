# Cosmetic Swaps

This guide covers swapping cosmetic items — hats, miscs, and other wearable items.

For weapon swaps see [Weapon Swaps](https://github.com/TF2Autoswap/main/wiki/Weapon-Swaps).

---

## Step by step — interactive mode

Select **option 1** from the main menu. The flow has five steps.

### Step 1 — Class

Choose which class the item belongs to, or select "all (no filter)" to search all classes.

### Step 2 — Cosmetic to replace

Search for the cosmetic you want to replace. This is the slot that will show the new model.

The search is flexible — try the item's name, part of its name, or its internal keyword.

If the item database is available, "Pick from my inventory file" is offered alongside search, so
you can choose the target from items you own.

### Step 3 — Replacement source

Choose where the replacement model comes from:

| Option | When to use |
| --- | --- |
| TF2's built-in cosmetics | Swapping one TF2 item for another |
| Import a model from disk | Using a custom model downloaded from Gamebanana or elsewhere |
| My inventory file | Picking an item you actually own |

The inventory option is always offered. If you have not loaded an inventory file yet, the tool
asks for its path on the spot rather than making you go back to the main menu.

### Step 4 — Confirm

Review what will be built. Warnings are shown here if there is a potential issue, for
example an equip region mismatch between the two items.

You can still proceed past any warning. The choice is yours.

### Step 5 — Output location

Choose where to save the result: the `output/` folder, the Casual Preloader addons folder,
or a custom path.

---

## Command line examples

These use `python3` as shorthand for the interpreter inside your virtualenv, so
`venv/bin/python tf2autoswap.py` on Linux and `venv\Scripts\python tf2autoswap.py` on
Windows.

Basic swap — replace one cosmetic with another:

```
python3 tf2autoswap.py hollowhead hot_air
```

With class filter for all-class items:

```
python3 tf2autoswap.py cozy_camper cozy_camper --filter pyro
```

Import a custom model from disk:

```
python3 tf2autoswap.py --import ~/Downloads/mymod/models/player/items/pyro/myhat.mdl hot_air
```

Preview without building:

```
python3 tf2autoswap.py hollowhead hot_air --dry-run
```

---

## Notes

- Only one replacement per cosmetic slot can be active at a time
- Re-run the preloader install step after any TF2 update
- Changes are client-side only — other players see the original item
