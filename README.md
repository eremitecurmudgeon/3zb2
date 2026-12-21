[![Testbuild for Linux (x86_64)](https://github.com/eremitecurmudgeon/3zb2/actions/workflows/linux_x86_64.yml/badge.svg)](https://github.com/eremitecurmudgeon/3zb2/actions/workflows/linux_x86_64.yml)
[![Testbuild for Linux (aarch64)](https://github.com/eremitecurmudgeon/3zb2/actions/workflows/linux_aarch64.yml/badge.svg)](https://github.com/eremitecurmudgeon/3zb2/actions/workflows/linux_aarch64.yml)
[![Testbuild for Windows (x86) with MinGW](https://github.com/eremitecurmudgeon/3zb2/actions/workflows/win_mingw_x86.yml/badge.svg)](https://github.com/eremitecurmudgeon/3zb2/actions/workflows/win_mingw_x86.yml)
[![Testbuild for Windows (x86_64) with MinGW](https://github.com/eremitecurmudgeon/3zb2/actions/workflows/win_mingw_x86_64.yml/badge.svg)](https://github.com/eremitecurmudgeon/3zb2/actions/workflows/win_mingw_x86_64.yml)
[![Testbuild for MacOS](https://github.com/eremitecurmudgeon/3zb2/actions/workflows/macos.yml/badge.svg)](https://github.com/eremitecurmudgeon/3zb2/actions/workflows/macos.yml)

## Eremite Curmudgeon Fork Notes

- Case-indifferent path resolution and forward-slash normalization
  via Bot_OpenFile() across Yamagi user directories, basedir, and
  ./3zb2 (commit 70f87cd).
- Checked fread() return values in CTFSetupNavSpawn() and via static
  ReadChecked() in src/g_save.c to resolve -Wunused-result warnings
  (commit d0c8016).
- Verified builds on Linux (x86_64 and aarch64), Windows (x86 and
  x86_64 MinGW), and macOS.

# 3rd Zigock Bot II for Yamagi Quake II

This is a best effort port of the  3rd Zigock Bot II to Yamagi Quake II. 
The code is nearly unchanged from the original, just some scary compiler
warning were fixes and some hard coded pathes were changed to make use
of Yamagi Quake IIs enhanced, unix compatible VFS.

## Installation

* Extract the ZIP archive *misc/assets.zip* to your Quake II directory.
* Build the game.so by calling `make` and copy it to the 3zb2/ dir.

For more informations refer to the user guide, included with the assets.

