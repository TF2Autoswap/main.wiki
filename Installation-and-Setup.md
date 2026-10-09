# Installation & Setup

## Requirements

| Requirement      | Details                                                                                             |
| ---------------- | --------------------------------------------------------------------------------------------------- |
| Python           | 3.8 or later — [python.org/downloads](https://www.python.org/downloads/)                             |
| TF2              | Installed via Steam                                                                                 |
| `vpk` library    | Declared in `pyproject.toml`, installed with the project                                            |
| `vdf` library    | Declared in `pyproject.toml`, installed with the project (optional but recommended)                 |
| Casual Preloader | Recommended for using output files — [download here](https://cueki.github.io/casual-pre-loader/)     |

---

## Downloading TF2autoswap

1. Go to the [releases page](https://github.com/TF2Autoswap/releases/releases)
2. Download the latest release zip — `TF2autoswap_v4.8.zip`
3. Extract the zip to a folder of your choice

The extracted folder should contain:

```
TF2autoswap_v4.8/
  tf2autoswap.py
  tf2_core.py
  tf2_schema.py
  tf2_material.py
  pyproject.toml
  run.fish
  README.md
  CHANGELOG.md
  docs/
```

Keep all files in the same folder. Do not move them separately.

---

## Running for the first time

Dependencies are declared in `pyproject.toml` and are installed with the project. They are
no longer fetched at run time: on externally managed interpreters (PEP 668) `python -m pip`
does not exist, so the old auto-install silently failed there. You need a virtualenv.

If you use fish:

```
./run.fish
```

`run.fish` creates the virtualenv and installs the project into it on first use, then hands
any arguments straight through to `tf2autoswap.py`.

On any other shell:

```
python3 -m venv venv
venv/bin/pip install -e .
venv/bin/python tf2autoswap.py
```

On Windows the last two lines become `venv\Scripts\python -m pip install -e .` and
`venv\Scripts\python tf2autoswap.py`, because Windows puts the interpreter in `Scripts`
rather than `bin`.

On the first run the tool will:

1. Detect your TF2 installation automatically
2. Load item names from TF2's item database
3. Show the risk warning — type `agree` to continue
4. Open the main menu

---

## Platform notes

| Platform | Status         | Notes                                                                 |
| -------- | -------------- | --------------------------------------------------------------------- |
| Linux    | Fully tested   | Primary development platform                                          |
| Windows  | Tested         | See Windows note below                                                |
| macOS    | Not supported  | TF2 does not run natively on macOS. The Casual Preloader has no macOS support. |

### Windows note

Everything works the same as on Linux. The one difference is the virtualenv layout: use
`venv\Scripts\python -m pip install -e .` and `venv\Scripts\python tf2autoswap.py` where Linux
instructions say `venv/bin/pip install -e .` and `venv/bin/python tf2autoswap.py`.

---

## TF2 path detection

The tool checks common Steam installation paths on all platforms. It also reads Steam's own
`steamapps/libraryfolders.vdf`, so a TF2 install on a second drive or an external disk is
found even though it is not in one of the usual places.

If TF2 is not found automatically, you can set the path manually:

```
python3 tf2autoswap.py --tf2 "C:/path/to/steamapps/common/Team Fortress 2/tf"
```

---

## Output folder

Built mods and the log file are saved inside the tool folder itself:

```
TF2autoswap_v4.8/
  output/             ← built VPKs saved here
  .tf2autoswap/       ← state, including the risk acknowledgement flag
  tf2autoswap.log     ← errors and build history
```

Note that the log sits in the tool folder, not inside `output/`.

This keeps everything self-contained. To move or share the tool, zip the whole folder.
