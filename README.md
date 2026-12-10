# GameKit Translation Workbench

A desktop workbench for editing Game Boy translation JSON, building a local disassembly, and exporting BPS patches. This release supports the Pokémon Green and U.S. Red comparison workflow. Supply the game sources and any project-specific setup files separately.

## Downloads

[macOS 13 or later, Apple silicon](https://github.com/Wulf0123/gamekit-translation-workbench/releases/download/v1.0.0/GameKit-Translation-Workbench-macOS-arm64.zip) · [Windows 10 or 11, x64](https://github.com/Wulf0123/gamekit-translation-workbench/releases/download/v1.0.0/GameKit-Translation-Workbench-Windows-x64.exe)

Put the macOS app or Windows executable in your project folder. The Workbench includes Python and RGBDS for building.

- **macOS.** Run `xcode-select --install` if you need Git, Make, or a C compiler.
- **Windows.** Install MSYS2 in its default location. In **MSYS2 UCRT64**, run the commands below. If the update asks you to close the terminal, reopen **MSYS2 UCRT64** and repeat the update. [MSYS2 setup](https://www.msys2.org/)

```sh
pacman -Syu
pacman -S --needed git make mingw-w64-ucrt-x86_64-gcc
```

## Edit and build

1. Set up your local disassemblies and obtain any setup patch from the translation project. For the Green workflow, check out Japanese Green at `953f41b34108621b2bf13c3b1e53abfc9c3e5aec` and U.S. Red at `1982c0c7c5fee5ce28c6e3406cca1f4dc6b2b9c7`. [Japanese Green disassembly](https://github.com/Narishma-gb/pokegreen) · [U.S. Red disassembly](https://github.com/pret/pokered) · [Green translation setup files](https://github.com/Wulf0123/pokegreen-translation/tree/main/translator)
2. Choose the disassembly folders in the Workbench. If **Prepare Green** appears, select the setup patch supplied by that project. Click **Scan disassemblies**.
3. Use **Import** to load an edits JSON, then edit in **Strings**. **Export** saves your edits as JSON.
4. Click **Build**, or use **Run → Export ROM & patch** to write a build and BPS patch to a folder you choose.

## Optional side-by-side play

Install Python 3.14 on your system, create a separate virtual environment, and install PyBoy there. [Python downloads](https://www.python.org/downloads/) · [PyBoy 2.9.0](https://pypi.org/project/pyboy/2.9.0/)

**macOS Terminal**

```sh
python3.14 -m venv workbench-runner
workbench-runner/bin/python -m pip install pyboy==2.9.0
```

**Windows PowerShell**

```powershell
py -3.14 -m venv workbench-runner
.\workbench-runner\Scripts\python.exe -m pip install pyboy==2.9.0
```

In **Run**, click **Choose runner Python**. Select `workbench-runner/bin/python` on macOS or `workbench-runner\Scripts\python.exe` on Windows. The Workbench remembers the chosen interpreter. Use **Start both** to compare builds or **Build & play** to launch the translation.

## Third-party software

The executable packages include their dependency notices for Electron, Chromium, Python, RGBDS, and the Windows NSIS launcher. PyBoy comes from your separately installed environment and is licensed under LGPL-3.0-only. [Bundled dependency notices](THIRD_PARTY_NOTICES.txt) · [PyBoy license](https://spdx.org/licenses/LGPL-3.0-only.html)

The packages use Electron’s Chromium FFmpeg library with proprietary codecs disabled. [Matching FFmpeg source and build details](https://github.com/Wulf0123/gamekit-translation-workbench/releases/download/v1.0.0/FFmpeg-Source-Electron-45.5.0.tar.gz)
