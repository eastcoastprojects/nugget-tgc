# Changelog

## 1.1.0: 28 November 2026

**macOS version.**
- **The app:** `nugget-tgc.app` is universal, so one app runs natively on Apple Silicon and
  Intel Macs. SDL is built in, so there's nothing else to install.
  - It has the nugget-tgc logo as its icon, and **Open With > nugget-tgc** for `.bin`, `.tgc`
    and `.zip` games.
  - It runs on macOS 11+ (Apple Silicon) and 10.13+ (Intel).
- **Building it:** `tools/build-macos.sh` builds, self-tests, signs (ad-hoc) and packages it as a
  `.zip` and a `.dmg`. The GitHub workflow now produces the macOS app as a download on every push.
- **Mac conventions:**
  - The `bios` folder and `nugget-tgc.ini` go next to `nugget-tgc.app`; nothing is written
    inside the app.
  - Screenshots go to `~/Pictures/nugget-tgc`.
  - Fullscreen is Cmd+F.
  - Ctrl-click and two-finger click open the menu.

**All platforms:**
- Hotkeys can use `Cmd+` (also written `Win+` or `Super+`) and `Option+`.
- Firmware is also found in a `bios` folder inside the save folder.
- Fixed: a remote modem connection dropping mid-send could close the program on Linux and macOS.
  It now just disconnects.

## 1.0.0: 25 November 2026

The first full release. It's the same as 0.9.3, which passed testing on Windows and Linux with
nothing left to fix.

**What 1.0.0 includes:**
- **Accuracy and speed:** a port of MAME's Game.com core, with the SM8521 CPU at 4.9152 MHz.
  - Interrupts latch, the timer prescalers are measured against real hardware, and DMA
    starts when HALT executes. Games run at full speed.
  - 21 cartridges are tested, including the Internet and Web Link cartridges.
- **Games and firmware:** load from `.bin` or `.zip`.
  - Games start automatically: the console's CARTRIDGE icon is tapped for you.
  - The firmware location can be set in the ini, or by dragging gamecom.zip onto the window.
- **The console's memory:** one shared `gamecom.nv` holds the phone book, calendar and high
  scores.
  - It's saved atomically, with a backup copy and autosave.
  - It can't be cleared by accident at start-up.
- **The emulator menu (Esc):** load game (folder browser), recent games, save and load state,
  reset, screenshot, display, sound and controls.
  - It works with the keyboard, the mouse or a controller.
- **Controls:**
  - remap screens for the keyboard and controllers
  - XInput and DirectInput on Windows, SDL controllers on Linux
  - every hotkey can be changed
  - the mouse and the right stick share one pointer, which hides itself in fullscreen
- **Display:** pixel-perfect integer scaling plus sharp, fit and stretch modes. Also palettes,
  LCD ghosting and an LCD grid.
- **Internet cartridge:** a virtual modem and a built-in text web gateway.
- **Web Link:** uploads scores to a local Hall of Fame and a recreated 1990s scoreboard page.
- **Screenshots:** saved to a `screenshots` folder next to the program.
- **Windows:** a single self-contained `.exe` with the nugget-tgc logo as its icon. Linux uses
  the system's SDL2.

## Pre-releases

- **0.9.3** (20 Nov): the nugget-tgc logo is the program icon, and appears in the menu and on
  the firmware screen.
- **0.9.2** (17 Nov): Windows build.
  - Program icon, a manifest (UTF-8 file names, DPI awareness) and version information.
  - Fixed a Windows start-up crash.
- **0.9.1** (17 Nov): the mouse and the right stick share one pointer.
  - The pointer hides itself in fullscreen.
  - Fixed: a stylus button still held after clicking Reset could stop the saved-data prompt
    being answered.
- **0.9.0** (17 Nov):
  - the emulator menu, the game browser and recent games
  - automatic cartridge start
  - lowercase letters in the on-screen font
- **0.8.1** (17 Nov): renamed from tgcemu to nugget-tgc.
- **0.8.0** (17 Nov):
  - remap screens for the keyboard and controllers
  - configurable hotkeys
  - a screenshot folder
  - the firmware path setting and the drag-and-drop firmware screen
  - on-screen messages
- **0.7.1** (17 Nov): saving of the console's memory made safe for long-term use.
  - Atomic saves, a backup copy, autosave, and protection from blank saves.
  - The memory can't be cleared at start-up.
- **0.7.0** (16 Nov):
  - Web Link support, the local Hall of Fame and the recreated scoreboard
  - one memory file shared by all games
- **0.6.0** (16 Nov): the built-in text web gateway for the Internet cartridge.
- **16 November**:
  - the first port of MAME's Game.com core with the SDL2 frontend
  - CPU clock set to 4.9152 MHz
  - latched interrupts
  - DMA timing
  - timer prescalers measured against real hardware
  - `.zip` loading
  - Internet cartridge support: the SM8521 serial port and a virtual Hayes modem
