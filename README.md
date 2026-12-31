# How to Fix LIMBO on Arch Linux (32-bit Game)

## Symptom

Run the game:

```bash
./start
```

It fails with:

```
bash: line 1: ./limbo: cannot execute: required file not found
```

The file `limbo` is there. The message is misleading.

## Cause

`limbo` is a 32-bit (i386) program.

A 32-bit Linux program needs a 32-bit loader at `/lib/ld-linux.so.2`.

Arch Linux is 64-bit only by default. It does not install the 32-bit loader.

This system has no 32-bit packages. `/usr/lib32` is almost empty.

## How to Find the Cause

1. Read the start scripts: `ReadMe`, `start`, `desktop`, `game/README-linux.txt`.
   The game binary is `game/limbo`.
2. Run `./limbo` and read the error.
3. Run `file game/limbo`.
   Output: `ELF 32-bit LSB executable, Intel i386 ... interpreter /lib/ld-linux.so.2`.
   This shows the program is 32-bit.
4. Check the loader:
   ```bash
   ls -la /lib/ld-linux.so.2
   ```
   It does not exist.
5. Check the 32-bit packages:
   ```bash
   pacman -Q lib32-glibc
   ```
   It is not installed. `/usr/lib32` is empty.
6. Check the `multilib` repo in `/etc/pacman.conf`.
   It is already enabled.
7. Check the graphics driver:
   ```bash
   pacman -Q | grep -Ei 'mesa|nvidia|libglvnd'
   ```
   This machine has `nvidia-open`, `nvidia-utils` and `libglvnd`.
   The game needs 32-bit OpenGL too.

## Fix

Install the 32-bit runtime packages:

```bash
sudo pacman -S lib32-glibc lib32-gcc-libs lib32-libglvnd lib32-nvidia-utils
```

What each package does:

- `lib32-glibc` gives the 32-bit loader `/lib/ld-linux.so.2` and the basic C library.
- `lib32-gcc-libs` gives the 32-bit `libstdc++.so.6` and `libgcc_s.so.1`.
- `lib32-libglvnd` gives the 32-bit `libGL.so.1`.
- `lib32-nvidia-utils` gives the 32-bit NVIDIA OpenGL driver for this machine.

Then start the game:

```bash
./start
```

The game loads its own `libSDL2-2.0.so.0` from the `game` folder. You do not need to install SDL2.

## Arch Linux State on This Machine

- OS: Arch Linux, kernel `7.3.11-arch1-2`, x86_64.
- Session: Wayland.
- The `multilib` repo is already enabled in `/etc/pacman.conf`.
- No 32-bit packages are installed. `/lib32` does not exist. `/usr/lib32` is almost empty.
- `lib32-glibc` is not installed.
- `/lib/ld-linux.so.2` is missing. This is why the game cannot start.
- Installed graphics packages: `mesa`, `nvidia-open`, `nvidia-utils`, `libglvnd`, `egl-x11`, `egl-wayland`, `vulkan-icd-loader`.

## If It Still Fails

Read the new error. The next likely cause is the bundled SDL2 library or the OpenGL driver.
