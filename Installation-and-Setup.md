<html><head></head><body><h1>Installation &amp; Setup</h1>
<h2>Requirements</h2>

Requirement | Details
-- | --
Python | 3.8 or later — python.org/downloads
TF2 | Installed via Steam
vpk library | Installed automatically on first run
vdf library | Installed automatically on first run (optional but recommended)
Casual Preloader | Recommended for using output files — download here


<h3>Windows note</h3>
<p>On first run, Windows may show a warning about pip installing scripts to a location not on PATH. This is standard Windows behaviour and does not affect the tool. The warning is suppressed as of v4.7.</p>
<hr>
<h2>TF2 path detection</h2>
<p>The tool automatically checks common Steam installation paths on all platforms.</p>
<p>If TF2 is not found automatically, you can set the path manually:</p>
<pre><code>python3 tf2autoswap.py --tf2 "C:/path/to/steamapps/common/Team Fortress 2/tf"
</code></pre>
<hr>
<h2>Output folder</h2>
<p>Built mods and the log file are saved inside the tool folder itself:</p>
<pre><code>TF2autoswap_v4.7/
  output/             ← built VPKs saved here
  tf2autoswap.log     ← errors and build history
</code></pre>
<p>This keeps everything self-contained. To move or share the tool, zip the whole folder.</p></body></html># Installation & Setup

## Requirements

| Requirement      | Details                                                                                             |
| ---------------- | --------------------------------------------------------------------------------------------------- |
| Python           | 3.8 or later — [[python.org/downloads](https://www.python.org/downloads/)](https://www.python.org/downloads/)                           |
| TF2              | Installed via Steam                                                                                 |
| `vpk` library    | Installed automatically on first run                                                                |
| `vdf` library    | Installed automatically on first run (optional but recommended)                                     |
| Casual Preloader | Recommended for using output files — [[download here](https://cueki.github.io/casual-pre-loader/)](https://cueki.github.io/casual-pre-loader/)   |

---

## Downloading TF2autoswap

1. Go to the [[releases page](https://github.com/TF2Autoswap/releases/releases)](https://github.com/TF2Autoswap/releases/releases)
2. Download the latest release zip — `TF2autoswap_v4.7.zip`
3. Extract the zip to a folder of your choice

The extracted folder should contain:

```
TF2autoswap_v4.7/
  tf2autoswap.py
  tf2_core.py
  tf2_schema.py
  README.md
  CHANGELOG.md
```

Keep all files in the same folder. Do not move them separately.

---

## Running for the first time

Open a terminal in the folder and run:

```
python3 tf2autoswap.py
```

On the first run the tool will:

1. Detect your TF2 installation automatically
2. Install the `vpk` library if not already present
3. Install the `vdf` library if not already present
4. Load item names from TF2's item database
5. Open the main menu

---

## Platform notes

| Platform | Status            | Notes                                                                 |
| -------- | ----------------- | --------------------------------------------------------------------- |
| Linux    | ✅ Fully tested    | Primary development platform                                          |
| Windows  | ✅ Tested          | See Windows note below                                                |
| macOS    | ❌ Not supported   | TF2 does not run natively on macOS. The Casual Preloader has no macOS support. |

### Windows note

On first run, Windows may show a warning about pip installing scripts to a location not on PATH. This is standard Windows behaviour and does not affect the tool. The warning is suppressed as of v4.7.

---

## TF2 path detection

The tool automatically checks common Steam installation paths on all platforms.

If TF2 is not found automatically, you can set the path manually:

```
python3 tf2autoswap.py --tf2 "C:/path/to/steamapps/common/Team Fortress 2/tf"
```

---

## Output folder

Built mods and the log file are saved inside the tool folder itself:

```
TF2autoswap_v4.7/
  output/             ← built VPKs saved here
  tf2autoswap.log     ← errors and build history
```

This keeps everything self-contained. To move or share the tool, zip the whole folder.