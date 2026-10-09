# TF2autoswap Wiki

Welcome to the TF2autoswap wiki. This is the central reference for everything about the tool.

**Current version: 4.8**

---

## Quick links

| Page                                                                                              | What it covers                                        |
| ------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| [Installation & Setup](https://github.com/TF2Autoswap/main/wiki/Installation-and-Setup)          | Requirements, downloading, first run                  |
| [Usage Guide](https://github.com/TF2Autoswap/main/wiki/Usage-Guide)                              | Interactive menu and command line reference           |
| [Cosmetic Swaps](https://github.com/TF2Autoswap/main/wiki/Cosmetic-Swaps)                        | Step by step cosmetic swap guide                      |
| [Weapon Swaps](https://github.com/TF2Autoswap/main/wiki/Weapon-Swaps)                            | Step by step weapon swap guide                        |
| [Output Formats](https://github.com/TF2Autoswap/main/wiki/Output-Formats)                        | VPK vs addon folder, where files go                   |
| [Roadmap](https://github.com/TF2Autoswap/main/wiki/Roadmap)                                      | Planned features and upcoming versions                |
| [Version History](https://github.com/TF2Autoswap/main/wiki/Version-History)                      | Summary of all releases                               |
| [Troubleshooting](https://github.com/TF2Autoswap/main/wiki/Troubleshooting)                      | Common issues and fixes                               |
| [Development Process](https://github.com/TF2Autoswap/main/wiki/Development-Process)              | How the project is developed and released             |
| [Credits](https://github.com/TF2Autoswap/main/wiki/Credits-and-Acknowledgements)                 | People and projects that helped                       |
| [AI Assistance](https://github.com/TF2Autoswap/main/wiki/AI-Assistance)                          | AI usage policy and role within the project           |

---

## What is TF2autoswap?

TF2autoswap is a guided Python pipeline for client-side TF2 cosmetic and weapon model swapping.

- You choose two items — one to replace, and one to use as the replacement
- The tool swaps the model files and builds an output file
- Only you see the change — other players see the original item
- No game files are permanently changed

Output files work with the [Casual Preloader](https://cueki.github.io/casual-pre-loader/) by cukei.

---

## Getting started

1. Download the latest release from the [releases page](https://github.com/TF2Autoswap/releases/releases)
2. Extract the zip
3. Install the dependencies, then run the tool: `./run.fish` on fish, or `python3 -m venv venv && venv/bin/pip install -e . && venv/bin/python tf2autoswap.py` otherwise

See [Installation & Setup](https://github.com/TF2Autoswap/main/wiki/Installation-and-Setup) for full details.

---

## Project links

- [GitHub releases](https://github.com/TF2Autoswap/releases/releases)
- [Backpack.tf forum post](https://forums.backpack.tf/topic/88342-custom-tf2-modding-tool-client-side-testers-wanted-tf2autoswap/)
- [Casual Preloader](https://cueki.github.io/casual-pre-loader/)
