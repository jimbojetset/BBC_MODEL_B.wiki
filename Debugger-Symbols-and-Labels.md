# Debugger symbols and labels

Symbols give names to 16-bit BBC Micro addresses, so you can use `OSBYTE` or `game_loop` in place of a hexadecimal address.

![External program labels and built-in hardware symbols in disassembly](images/debugger-symbols.png)

## Built-in BBC symbols

Built-in symbols are available whenever the debugger opens. They cover:

- MOS entry points such as `OSBYTE`, `OSWORD`, `OSCLI`, `OSWRCH`, `OSFILE`, and `OSGBPB`;
- MOS RAM vectors such as `IRQ1V`, `BYTEV`, `WRCHV`, and `FSCV`;
- system and user 6522 VIA registers;
- CRTC and Video ULA registers;
- Intel 8271 and WD1770 register names; and
- Tube ULA host registers.

Built-in names are displayed only for exact addresses. Nearby workspace addresses keep their numeric values, so they are not mistaken for offsets into a MOS vector.

## External program symbols

Load a file with:

```text
sl /path/to/program.labels
```

The debugger checks the whole file before replacing the loaded symbols. If it cannot read or parse the file, your existing symbols stay loaded.

External symbols:

- label instructions in the disassembly pane;
- replace numeric absolute and branch operands;
- work in memory, disassembly, breakpoint and watchpoint commands;
- work in the clickable memory and disassembly address fields; and
- may be followed by a hexadecimal `+offset` or `-offset`.

Names are case-insensitive during command lookup. The spelling from the file is retained for display.

## BeebAsm labels

Generate a labels file alongside a BeebAsm build:

```text
beebasm -i game.asm -d -labels game.labels
```

Then load it in the debugger:

```text
sl /full/path/to/game.labels
```

The debugger reads BeebAsm's native Swift-compatible output, including its decimal addresses and scoped label names. No conversion is necessary.

## Simple text formats

Hand-written files and other assembler outputs may use any mixture of these forms:

```text
game_loop = &1900
screen_base = $0400
os_entry = 0xFFF4
0400 screen_base
player_score 0070
```

In the simple format, unprefixed addresses are hexadecimal. A semicolon or backslash begins a comment.

Symbol names may contain letters, digits, underscores and dots, and must start with a letter, underscore or dot.

## Precedence and unloading

External names take precedence over a built-in name with the same spelling. This lets you use the same names as your source code.

Unload external symbols with:

```text
sc
```

The debugger then uses the built-in BBC names again. Symbols also remain loaded when the debugger window is closed and reopened during the same emulator session; `sc` or loading a replacement file changes the external set.

## Labels and offsets in disassembly

An exact external instruction address is displayed as a label:

```text
game_loop: LDA #$40
```

For targets up to `$FF` bytes after an external label, the debugger shows the label and an offset:

```text
BNE game_loop+$1A
```

This applies only to external symbols within that range. Built-in registers and MOS vectors appear only at their exact addresses.

## Listing and lookup

List every symbol, or filter names using a case-insensitive substring:

```text
symbols
symbols OS
symbols SYSVIA
symbols player
```

The first 100 results are shown. Use a more specific filter when the list is truncated.

Use `symbol` to look up an address by name, or a name by address:

```text
symbol OSBYTE
symbol FFF4
symbol game_loop+$10
```

## Address expressions

Symbols and hexadecimal offsets are accepted anywhere an address is accepted:

```text
d game_loop
m table+$20 32
b update_player
wr buffer buffer+$FF
ww player_score-1 player_score+1
```

An expression must stay within `$0000–$FFFF`.

## Source code

The debugger works with machine code and address labels. It cannot display source files, match addresses to source lines or step through source code one line at a time.
