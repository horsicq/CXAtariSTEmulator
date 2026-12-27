# CXAtariSTEmulator

Run Atari ST programs, games and floppy disks.

## Run

```sh
CXAtariSTEmulator PROGRAM.TOS
CXAtariSTEmulatorGUI game.st
CXAtariSTEmulatorGUI --tos tos102.img --floppy B=data.msa game.st
```

The guest is a program (`.PRG`, `.TOS`, `.TTP`, `.APP`), a floppy disk image (`.ST`, `.MSA`) or a TOS ROM image. Programs and disks run on a built-in replacement of TOS and GEM, which has no desk accessories. A disk that does not boot starts its first program. Software that depends on a certain version of the original system needs `--tos` with a ROM image of an ST (192 or 256 KB, EmuTOS works too). ROM images are not included.

The folder of a program is drive C:. `--mount D=DIR` adds more folders. `--mono` selects the monochrome monitor.

In the window, click the picture to capture the mouse. The numeric keypad with Num Lock off is the joystick, and 0, 5 or right Ctrl is the fire button. The Atari ST menu changes disks, the ROM and the monitor.

A disk given with `--floppy` or inserted from the menu is written back to its `.ST` file. Changes to a disk opened as the guest, and to `.MSA` files, are lost when the emulator closes.

## Build and package

Initialize the pinned dependencies under `dep/`. The Linux GUI requires GTK 3 development headers.

```sh
git submodule update --init --recursive
cmake -S . -B build -DBUILD_TESTING=OFF
cmake --build build --config Release
```

The maintained layout also works with a sibling `_mylibs/` directory.

Run `bash packaging/linux.sh` on Linux or `packaging\windows.cmd` on Windows. The archive is written to `release/`.
