# Emulator manual

The BBC Model B emulator is written in C# and .NET. It aims to behave like a complete BBC Micro rather than only launching disc images. It emulates the NMOS 6502, OS 1.20, BASIC II, DFS, selectable Intel 8271 and WD1770 disc interfaces, both 6522 VIAs, CRTC and Video ULA, sound, keyboard matrix, sideways RAM, cassette and serial hardware, joysticks, AMX-style mouse input, a Hayes modem, a Jessop floor turtle, the Acorn Speech System, an Epson FX-80-compatible printer, an Acorn ANE01 Teletext adapter, and an optional 65C02 Tube second processor.

<p>
  <img src="images/emulator-basic.png" alt="BBC Model B emulator at the BASIC prompt" width="49%">
  <img src="images/emulator-phoenix.png" alt="Phoenix running from a mounted DFS disc" width="49%">
</p>

*A normal Acorn DFS and BASIC boot (left), and Phoenix running from a mounted DFS disc (right). Both show the windowed emulator menu bar, cassette deck, drive, and keyboard LEDs.*

## Requirements

- .NET 10 SDK
- SDL2 runtime support through `ppy.SDL2-CS`
- BBC ROM images in the repository's `ROMS/` directory

Normal boot requires:

```text
ROMS/OS12.rom
ROMS/BASIC2.rom
ROMS/DFS-0.9.rom
```

Optional hardware and modes use:

```text
ROMS/HiBASIC.rom        Tube BASIC
ROMS/DNFS302.rom        BBC-side Tube host ROM
ROMS/6502tube_120.rom   65C02 Tube parasite ROM
ROMS/AMXMSE331.rom      AMX mouse ROM
ROMS/LOGO-1.rom        Acornsoft Logo, first ROM
ROMS/LOGO-2-1201387.rom Acornsoft Logo, second ROM
ROMS/Logotron LOGO 1.01 1984.rom  Logotron Logo (single ROM alternative)
ROMS/ATS-3.0-1.rom      Advanced Teletext System 3.0 (16 KB)
ROMS/PHROM.rom          Acorn Word PHROM A speech data (16 KB)
ROMS/DFS-2.26.rom       Acorn 1770 DFS 2.26 (16 KB)
ROMS/ADFS-1.30.rom      Acorn ADFS 1.30 (16 KB)
```

## Build and run

From the repository root:

```bash
dotnet build BBC_MODEL_B.csproj
dotnet run --project BBC_MODEL_B.csproj
```

Boot a disc image:

```bash
dotnet run --project BBC_MODEL_B.csproj -- Games/Phoenix.ssd
```

Mount a disc without booting it:

```bash
dotnet run --project BBC_MODEL_B.csproj -- --no-autoboot Games/Phoenix.ssd
```

Load a tape or start with optional hardware:

```bash
dotnet run --project BBC_MODEL_B.csproj -- --tape Games/Elite-v1.0_B.uef
dotnet run --project BBC_MODEL_B.csproj -- --tube-6502 Games/Elite-v1.0_B.uef
dotnet run --project BBC_MODEL_B.csproj -- --modem
dotnet run --project BBC_MODEL_B.csproj -- --print
dotnet run --project BBC_MODEL_B.csproj -- --speech
dotnet run --project BBC_MODEL_B.csproj -- --wd1770 Games/Phoenix.ssd
dotnet run --project BBC_MODEL_B.csproj -- --wd1770 Discs/Utilities.adf
```

## Command line

Plain media paths are accepted. Disc images boot by default, tape images enable the cassette player, and explicit drive options enable the corresponding drive before mounting.

```text
--help              Show options and examples, then exit.

--disc PATH
--disk PATH
--file PATH         Mount a disc image, tape image, or host file.
--tape PATH         Enable the tape player and open a UEF tape or ZIP archive.

--drive0 PATH
--drive1 PATH       Enable that physical drive and mount SSD, DSD, or ZIP media.
--drive2 PATH
--drive3 PATH       Mount an SSD in a DFS logical drive slot.

--blank-ssd PATH    Create a blank SSD image if needed.
--blank-dsd PATH    Create a blank DSD image if needed.

--boot-disc         Boot mounted discs; this is the default.
--no-boot-disc
--no-autoboot       Mount media and leave the BBC at BASIC.

--type TEXT         Type text into the BBC keyboard buffer after boot; may be repeated.
--load-state PATH   Restore a .sav state before running.
--headless-ms N     Run without a window for N milliseconds.
--print-autoload PATH
                    Print the !BOOT command for a bootable DFS image.

--tube-6502         Start with the 65C02 Tube co-processor enabled.
--tube-enable       Alias for --tube-6502.
--tube-host-rom PATH
--tube-6502-rom PATH
                    Use non-default Tube ROMs.

--modem             Start with the Hayes modem enabled.
--print             Start with the dot-matrix printer enabled.
--speech            Start with the Acorn Speech System enabled.
--wd1770            Start with the WD1770, Acorn 1770 DFS, and ADFS 1.30.
```

Examples:

```bash
dotnet run --project BBC_MODEL_B.csproj -- --drive0 game.ssd --drive1 data.dsd
dotnet run --project BBC_MODEL_B.csproj -- --blank-ssd work.ssd --drive1 work.ssd --no-autoboot
dotnet run --project BBC_MODEL_B.csproj -- --load-state Saves/Elite.sav
```

## Menus

| Menu | Main functions |
|---|---|
| File | Load/eject tape and discs (drives 0 and 1), screenshot, save state, open state, quit |
| Machine | BREAK, reset, sound, pause |
| Peripherals | Tape player, modem, printer, Turtle, disc drives, speech, Tube, Teletext |
| Teletext (when enabled) | Select the NMS Ceefax region; London is the default |
| Disc interface | Intel 8271 with Acorn DFS 1.20, or WD1770 with Acorn 1770 DFS |
| Sideways Memory | Configure ROM, RAM and empty banks; import or export layouts |
| Keyboard Mapper | Remap BBC keys and import or export input profiles |
| Printer | Screen printing, output viewer, page controls, PNG export, sound |
| Debugger | Open the host 6502 debugger |
| View | Fullscreen, scanlines, BBC logo, optional FPS display, Turtle drawing floor |

Click an on-screen disc drive or cassette player to open its media and transport menu.
The **File** menu also provides **Load tape...**, **Eject tape**, **Load disc 0...**,
**Eject disc 0**, **Load disc 1...** and **Eject disc 1**, including in fullscreen mode.
Enable the relevant device under **Peripherals** before loading media. Load is available
when the device is empty; eject the current tape or disc before loading a replacement.
Eject is available when media is loaded.

Important behaviour:

- Disc menu loads accept `.ssd`, `.dsd`, `.adf`, `.ads`, `.adm`, `.adl`, and `.zip`. ZIP archives are browsed without extraction.
- ADFS floppy images require the WD1770 interface. S (160 KB), M (320 KB), and L (640 KB) geometries use 16 MFM sectors per track; ADFS 1.30 is fitted in sideways ROM bank 12 alongside 1770 DFS.
- Intel 8271 is selected by default. Changing the disc interface swaps the controller and filing-system ROM, preserves mounted media, and power-resets the BBC.
- Drive 0 and the tape player are enabled by default. Drive 1, modem, printer, speech, Tube, and Teletext are initially disabled.
- Menu disc mounts behave like inserting physical media and do not auto-boot. Use **Shift+BREAK** to boot them. With ADFS media mounted, the emulator selects ADFS and executes `$.!BOOT`; SSD and DSD media boot through DFS.
- Save states use `.sav` files. Screenshots are written to `Screenshots/`.

### Fullscreen

Choose **View → Fullscreen** or press **Ctrl+Shift+F**. Fullscreen hides the tape,
drive 0, drive 1, co-processor, Teletext and BBC logo graphics, along with the top menu.
Move the pointer to the top of the screen to reveal the menu. It stays visible while
the pointer is over the menu bar or its open dropdown, then hides when the pointer leaves.

Use the **File** menu to load or eject media while the graphics are hidden.
**Sideways Memory** and **Keyboard Mapper** panels remain open and usable independently
of the menu's visibility. Returning to windowed mode restores the usual graphics and menu.

## Keyboard

Most host keys pass through the BBC keyboard matrix, including games that scan it directly.

| Host key | BBC/emulator action |
|---|---|
| F12 | BREAK |
| Shift+F12 | Shift-BREAK |
| Ctrl+F12 | Ctrl-BREAK |
| Ctrl+P | Pause or resume |
| Space | Advance 10 frames while paused |
| F11 | Toggle scanlines |
| Ctrl+Shift+F | Toggle fullscreen |
| Ctrl+S / Cmd+S | Save screenshot |
| Ctrl+L / Cmd+L | Open disc picker |
| Ctrl+V / Cmd+V | Paste clipboard text into the BBC |
| Ctrl+Shift+P | Toggle printer |
| Ctrl+Shift+R | Open Sideways Memory |
| Ctrl+Shift+K | Open Keyboard Mapper |
| Ctrl+Home | Open debugger |
| Left Ctrl+Left Shift | Toggle BBC SHIFT LOCK |

Host arrow keys map to the BBC cursor keys, F1–F10 map to BBC function keys, and Insert or `§` maps to BBC COPY.

Use **Keyboard Mapper** to select a BBC key and assign a host key. A saved `Assets/DefaultInputProfile.json` is loaded at startup.

## Discs, tapes and drives

The emulator supports DFS `.ssd` and `.dsd` images, ADFS floppy images, UEF tapes, and ZIP archives containing disc or UEF tape images.

Physical drive 0 maps to DFS drives 0 and 2. Physical drive 1 maps to DFS drives 1 and 3. Mount double-sided DSD images through `--drive0` or `--drive1` so both sides remain associated with the same physical drive.

Blank SSD and DSD media can be created from the menu or command line. DFS operations inside the emulated BBC can catalogue, load, save, delete, copy, verify, and format mounted writable images.

Choose **Load tape...** from the File or cassette menu to open a `.uef` or `.zip` file. Tape ZIP archives use the same folder and search browser as discs; select a UEF to load it. Archives containing just one tape load directly. Tapes loaded from ZIP archives are write-protected.

Blank UEF tapes created from the cassette menu are recordable ten-minute tapes. Loaded game UEFs behave like tapes with the record tab removed, so recording is disabled.

5.25 inch drive sounds are mixed into the main audio path from WAV samples in `Assets/Sound/`. The sample source is credited in [THIRD_PARTY_NOTICES.md](https://github.com/jimbojetset/BBC_MODEL_B/blob/main/THIRD_PARTY_NOTICES.md).

## Sideways memory

The manager displays logical ROMSEL banks in hexadecimal, 0–F. Banks C–F are highlighted as the Model B's four motherboard sockets; banks 0–B represent expansion hardware.

- Banks 4–7 contain 16 KB RAM by default.
- RAM banks may be independently added, removed, or moved.
- ROM sockets are read-only; empty sockets read as `FF`. Sideways RAM starts cleared to `00`.
- In the debugger SIDEWAYS inspector, empty sockets are disabled and the initial selection is bank F.
- BREAK preserves sideways RAM; a power reset clears it.
- Save states preserve both RAM contents and socket configuration.

AMX mouse support is installed by fitting `ROMS/AMXMSE331.rom` into a sideways ROM bank. BBC software can then use commands such as `*MOUSE ON` and `*POINTER ON`.

## Printer

Enabling the printer opens the **Epson FX-80 Printer** window and adds a **Printer** menu between **Keyboard Mapper** and **View**. The display models continuous tractor-feed paper curling behind the printer, moving transparent sprocket holes, and animated form feeds between connected pages.

The Printer menu can:

- print the current screen or a PNG from `Screenshots/`;
- show a scrollable, undistorted view of every rendered page;
- invert screen-to-paper colours;
- save the paper as PNG;
- start a new connected page or a fresh roll;
- cancel a job; and
- enable or mute printer sounds.

**New page** advances to the next connected fanfold sheet while preserving the current paper roll. **New paper** clears the rendered document and loads a fresh roll.

Saved-screenshot printing lists only PNG files directly inside `Screenshots/`; an empty folder produces an on-screen notification.

Draft text runs at 160 characters per second. ESC/P bit-image graphics use an 80-cps-equivalent head speed.

## Teletext adapter

Enable **Peripherals → Teletext Adapter** to automatically fit ATS and reset the BBC, then type `*TELETEXT`. The **Teletext** menu appears while enabled and selects one of twelve NMS Ceefax services, including Worldwide, with London the default. Changing region retunes preset 1 without resetting the BBC. Each region has its own offline cache, and unavailable feeds are reported. Its connection icon sits below the Tube co-processor icon. Disabling unloads ATS and resets the BBC.

See the [Teletext adapter guide](Teletext) for the ROM download, startup checks, ATS controls, feed errors and hardware behaviour.

## Turtle drawing floor

The separate, fixed-size SDL Turtle window provides a 3 m floor with 2 m and 1 m zoom presets, a faint 0.25 m grid, four pen colours, clean PNG exports and custom reference backgrounds. The **Size** controls align above the pen buttons; the highlighted **Max speed** toggle beside **Clear** targets up to 10× wheel and pen speed while preserving polled encoder feedback. Actual acceleration depends on Logo’s overhead. The original `HOOT` command now produces speaker audio at its normal pitch, including during accelerated drawing. It renders text at native display density and animates the 300 mm turtle smoothly. Enable it through **Peripherals → Turtle**; reopen a hidden window with **View → Turtle drawing floor**, which is disabled while the turtle is detached.

See the [Turtle floor guide](Turtle) for the tested Acornsoft and Logotron ROMs, manual loading, driver commands, a rosette example, custom-grid controls, Max speed, hooter audio, save-state support and hardware limitations.

## Optional hardware

The Peripherals menu can add or remove hardware while the emulator is running:

- **Tape Player** controls cassette hardware and transport controls.
- **Hayes Modem** adds the modem and its front-panel LEDs.
- **Turtle** opens the drawing window and always prompts you to load your chosen Logo ROMs through **Sideways Memory**, even when ROMs are already fitted. Enabling it does not load, replace or require Logo ROMs and does not reset the BBC; disabling it unloads the ROMs, closes the window and resets the BBC. See [Turtle floor](Turtle).
- **Printer** attaches the Epson FX-80-compatible printer to the BBC printer port and opens its paper display and controls.
- **Acorn Speech System** installs the TMS5220 and `ROMS/PHROM.rom`. Enabling or disabling it power-resets the BBC.
- **Disc Drive 0/1** adds or removes each physical drive.
- **6502 Co-Processor** enables the Tube hardware. Enabling or disabling it power-resets the BBC so MOS detects the configuration.

The Hayes modem accepts `AT`, `ATZ`, `ATH`, `ATO`, `ATE0/1`, `ATV0/1`, `AT&F`, and `ATDThost:port`. Dialling opens a TCP connection and defaults to port 23. Configure the BBC serial side for 9600 baud, 8 data bits, and no parity.

The speech system accepts both PHROM vocabulary and speech data written through the TMS5220 FIFO. With Word PHROM A installed, `SOUND -1,160,0,0` says “ACORN”. `PHROM.rom` is the TMS6100 Word PHROM A speech data, not a sideways ROM, and must remain named `PHROM.rom` in `ROMS/`. Speech data can also be supplied from BBC RAM through the FIFO.

## Debugger

Open the separate host 6502 debugger from the **Debugger** menu or with **Ctrl+Home**. Opening it leaves emulation running; pause from inside the debugger when a stable state is required.

The debugger has its own complete documentation covering execution control, breakpoints, watchpoints, hardware inspection, symbols, commands, and the paused raster display. See the [Debugger manual](Debugger).

## Project layout

```text
SRC/                 Emulator hardware, SDL UI, audio, loading, and wiring
SRC/6502/            6502 CPU core
ROMS/                BBC ROM images
Games/               Disc and tape images
Assets/              Configuration, sounds, and sample media
Screenshots/         Runtime screenshot output
Drawings/            Turtle ink-only PNG exports
```

`Emulator.cs` connects the machine. Hardware implementations use domain names such as `Intel8271_Disk.cs`, `System6522Via.cs`, `User6522Via.cs`, `SerialACIA.cs`, `SN76489_Sound.cs`, `TMS5220_Speech.cs`, `TubeUla.cs`, and `HD6845_Video.cs`.

## Legal note

The emulator is distributed under GNU GPL version 2; see [LICENSE](https://github.com/jimbojetset/BBC_MODEL_B/blob/main/LICENSE). BBC Micro ROMs and commercial software remain the property of their respective rights holders. Use legally obtained copies.

For source code, releases, and the latest README, visit the [BBC_MODEL_B repository](https://github.com/jimbojetset/BBC_MODEL_B).
