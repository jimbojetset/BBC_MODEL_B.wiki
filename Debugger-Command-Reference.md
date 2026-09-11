# Debugger command reference

Commands are entered in the lower command pane. Commands and aliases are case-insensitive. Addresses are hexadecimal; counts are decimal.

## Execution

| Command | Description |
|---|---|
| `run` or `g` | Resume host 6502 execution. |
| `pause` | Pause and report the current PC. |
| `n [count]` or `step [count]` | Execute one or more instructions. Count range: 1–10,000. |
| `o` or `over` | Step over `JSR`; otherwise single-step. |
| `out` | Run until the current subroutine returns. |
| `r` or `regs` | Print PC, A, X, Y, SP, P and decoded flags. |

Backward stepping is controlled by the **Undo**, **Back (F8)** and **Start** toolbar buttons. Recent instruction recording uses **HISTORY → Record**. These are separate from the forward-step commands; see [Backward stepping](Debugger#backward-stepping).

## Memory and disassembly

| Command | Description |
|---|---|
| `m [address] [count]` or `memory ...` | Display memory. Default count: 32 bytes; maximum: 256. |
| `e address byte [byte ...]` | Write one or more hexadecimal bytes through the normal BBC memory bus. Maximum: 256 bytes. |
| `d [address] [count]` or `disassemble ...` | Disassemble instructions. Default count: 6; maximum: 32. |

`e` requires the host CPU to be paused. Values accept the same `$`, `&`, and `0x` hexadecimal prefixes as addresses; unprefixed values are also hexadecimal. Writes to RAM change memory, writes to a selected sideways-RAM bank change that bank, writes to ROM are ignored by the emulated hardware, and writes to memory-mapped I/O retain their device side effects.

```text
e 0241 FF
e 0400 41 42 43
e screen_base FF 00 FF
```

All values are validated before the first byte is written. A malformed value therefore cannot leave a partially edited range.

If the address is omitted, the corresponding pane's current address is used. Supplying an address also moves that pane to the address.

Examples:

```text
m 0400 64
m &FE40 16
d D9CD 12
d 0xFFF4 4
```

## Execution breakpoints

| Command | Description |
|---|---|
| `b address` or `breakpoint address` | Toggle one execution breakpoint. |
| `b start end` | Add a breakpoint at every address in the inclusive range. |
| `b address [end] if condition` | Set a conditional breakpoint or inclusive range. |
| `bc` | Clear all execution breakpoints. |

Conditions compare `A`, `X`, `Y`, `SP`, `P`, or `PC` using `=`, `==`, `<>`, `!=`, `<`, `<=`, `>`, or `>=`. Values are hexadecimal.

## Data watchpoints

| Command | Description |
|---|---|
| `wr address [end] [if condition]` | Toggle or set a read watchpoint or inclusive range. |
| `ww address [end] [if condition]` | Toggle or set a write watchpoint or inclusive range. |
| `wc` | Clear every read and write watchpoint. |
| `clear` | Clear execution breakpoints, watchpoints, and hardware rules. |

Repeating exactly the same `wr` or `ww` range removes it. Overlapping ranges remain separate watchpoints and are counted separately.

Watchpoint conditions accept the register names above plus `VALUE` and `ADDRESS`. Supplying a condition for an existing range updates that range; repeat it without a condition to remove it.

## Hardware access

| Command | Description |
|---|---|
| `ht r|w|rw device/range` | Toggle tracing of matching hardware bus accesses. |
| `hb r|w|rw device/range` | Toggle a break after a matching hardware bus access. |
| `hl` | List hardware trace and break rules. |
| `hc` | Clear all hardware trace and break rules. |

Devices: `fred`, `jim`, `sheila`, `video`, `romsel`, `sysvia`, `uservia`, `disc`, `serial`, `adc`, and `tube`. Explicit addresses and inclusive ranges must lie within `$FC00-$FEFF`.

## Hardware state

| Command | Selected tab and output |
|---|---|
| `ss` | System 6522 VIA. |
| `su` | User 6522 VIA. |
| `sv` | CRTC and Video ULA. |
| `sd` | Active Intel 8271 or WD1770 disc controller. |
| `st` | Tube ULA, or Tube-disabled status. |

Each command selects the matching hardware tab and copies its current state into command-output history.

## Symbols

| Command | Description |
|---|---|
| `sl path` or `symbols-load path` | Load an external symbol file, replacing the previous external set. Quote paths containing spaces. |
| `sc` or `symbols-clear` | Unload external symbols; built-in BBC symbols remain. |
| `symbols [filter]` | List symbols, optionally restricting names by a case-insensitive substring. At most 100 matches are displayed. |
| `symbol name/address` | Resolve a name, numeric address, or symbol expression. |

Examples:

```text
sl /Users/me/project/game.labels
sl "/Users/me/My Project/game.sym"
symbols OS
symbols SYSVIA
symbol OSBYTE
symbol game_loop+$10
sc
```

See [Symbols and labels](Debugger-Symbols-and-Labels) for file formats and BeebAsm generation.

## Help and history

| Input | Description |
|---|---|
| `help` or `?` | Show the compact command summary. |
| Up | Recall an older command. |
| Down | Move toward newer commands or a blank input line. |
| Mouse wheel over output | Scroll command history. |
| Ctrl+C / Cmd+C | Copy the selected text panel. Command output copies all retained scrollback. |
| Ctrl+V / Cmd+V | Paste clipboard text into command entry without executing it. |

Select a panel by clicking it before copying. Memory and disassembly produce plain-text versions of their 20 visible rows, including ASCII and decoded instructions respectively. The hardware panel copies the selected tab. The BBC display preview is image-only and is not placed on the text clipboard.

The **Clear** button in the COMMAND OUTPUT title row clears scrollback while preserving command-entry history. It is separate from the `clear` command, which removes stop rules. The MEMORY pane also provides byte/text searches and a read-only SIDEWAYS inspector; see [Memory pane](Debugger#memory-pane).

## Address syntax

All of these forms identify hexadecimal address `$D9CD`:

```text
D9CD
$D9CD
&D9CD
0xD9CD
```

An unprefixed value is still hexadecimal. Thus `m 1000` means address `$1000`, not decimal 1000.

An address argument may instead be a symbol or a symbol plus/minus a hexadecimal offset:

```text
d OSBYTE
b game_loop
m table+$20
ww player_score-1 player_score+1
```
