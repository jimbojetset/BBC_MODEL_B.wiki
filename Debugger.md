# Debugger manual

The debugger is a separate SDL window for inspecting and controlling the emulated host 6502. It provides memory and disassembly views, execution control, breakpoints, memory watchpoints, a command pane, and read-only views of BBC Micro hardware.

![Debugger window overview](images/debugger-overview.png)

## Opening and closing the debugger

Open the debugger using either:

- **Debugger** on the emulator's menu bar; or
- **Ctrl+Home** while the main emulator window has keyboard focus.

Opening the debugger leaves the host 6502 running. Press **F6** or enter `pause` when a stable machine state is required; the current program counter is then highlighted in the disassembly pane. While the debugger is open, the main window's **Debugger** menu item is disabled.

Close it using the window's close button. Closing the debugger:

- clears all execution breakpoints, data watchpoints, and hardware trace/break rules;
- removes temporary step-over and step-out stops; and
- resumes normal emulation.

This clearing behaviour prevents an old breakpoint from immediately reopening a debugger that the user has deliberately closed.

## Window layout

The debugger uses a 1324×766 logical-pixel layout. The memory and disassembly panes each show 20 rows. The wider right column contains the shortened hardware view above a live preview of the BBC display, while the command-output pane occupies the lower-left area.

### Execution toolbar

The toolbar controls the host 6502:

| Button | Key | Action |
|---|---:|---|
| Run | F5 | Resume execution. |
| Break | F6 | Pause execution. |
| Step | F10 | Execute one 6502 instruction. |
| Over | F11 | Execute a `JSR` and stop at the following instruction. On other opcodes it performs a single step. |
| Out | Shift+F11 | Run until the current subroutine returns to its caller. |

Hold **Ctrl** while pointing at any toolbar button to display a fuller description of its action.

The right side reports the number of permanent execution breakpoints and data watchpoints. Step-over and step-out use temporary breakpoints and do not increase the permanent count.

### Memory pane

The left pane displays memory as hexadecimal bytes with an ASCII interpretation.

- Click the address field, type a four-digit hexadecimal address, and press **Enter**.
- Press **Escape** while editing to cancel the address change.
- Use the mouse wheel over the pane to move through memory.

Debugger inspection is non-destructive. In particular, displaying the memory-mapped I/O area does not acknowledge interrupts or consume bytes from hardware FIFOs; harmless backing bytes are shown for I/O locations.

### Disassembly pane

The centre pane decodes host 6502 instructions. The blue row and arrow identify the current program counter.

- Click the address field to enter a hexadecimal address.
- Click **PC** to return immediately to the current program counter.
- Use the mouse wheel to move through decoded instructions.
- Click an instruction's left gutter to toggle an execution breakpoint.
- Press **F9** to toggle a breakpoint at the first displayed disassembly address.

A red circle marks a permanent breakpoint. An amber circle marks a temporary breakpoint used internally by step-over or step-out.

### CPU and hardware pane

The right pane contains six tabs:

| Tab | Contents |
|---|---|
| CPU | Host registers, processor flags, IRQ line and run state. |
| SYS | System 6522 VIA ports, data-direction registers, timers, control registers, interrupt state, IC32 latch, VSYNC and screen-memory window. |
| USER | User 6522 VIA ports, timers, interrupt state, printer state and external port-B input. |
| VIDEO | Video ULA control, selected CRTC register, CRTC registers R0–R15, CRTC horizontal and vertical counters, raster counter and memory address. |
| DISC | State of the selected Intel 8271 or WD1770 controller. |
| TUBE | Tube ULA status, FIFO levels and interrupt/reset lines, or `Tube disabled`. |

These displays use internal read-only snapshots rather than reading SHEILA registers, so viewing them cannot alter emulated hardware state.

On the **CPU** tab, the processor-status flags are shown as binary values beneath `N V - B D I Z C`. The IRQ line and current CPU run state appear alongside the flags.

After a step or run-to-stop operation, register values and individual flag bits that changed are shown in amber. Bytes that changed within the 20 memory rows visible when execution began are highlighted in the same colour. Hardware pages are excluded because their debugger values are non-invasive backing bytes rather than live device reads.

![System VIA hardware view](images/debugger-hardware.png)

### BBC display preview

The unlabelled panel below the hardware view contains a 384×288 preview of the emulator's 768×576 display framebuffer: exactly half the native width and height. It reuses the frame rendered for the main emulator window rather than running a second BBC video renderer.

The preview:

- preserves the 4:3 aspect ratio;
- uses high-quality filtered downscaling;
- refreshes from completed frames while the emulator runs;
- shows the frame currently being constructed when execution is paused;
- marks the paused raster position with a small radial white indicator; and
- updates the partial frame and marker after **F10**, **F11**, or **Shift+F11** advances execution.

The marker uses the renderer's bitmap coordinates. These are distinct from the `CRTC H` and `V` values on the **VIDEO** tab, which are 6845 character timing counters rather than literal pixel coordinates. Pressing **F5** or entering `run` removes the marker and returns both windows to normal completed-frame presentation.

The preview is intended to correlate machine state with visible output while debugging. The main emulator window remains the authoritative full-size display.

### Command output and entry

The lower-left panel contains scrollable command output and a command-entry line beginning with `>`. Its right edge aligns with the disassembly pane so the BBC display preview can occupy the full width of the right column.

- Type `help` for a concise command summary.
- Press **Enter** to execute a command.
- Use **Up** and **Down** to move through command history.
- Use the mouse wheel over the output pane to review earlier output.
- Click the memory, disassembly, hardware, or command-output panel and press **Ctrl+C** (or **Cmd+C**) to copy it as text. Memory and disassembly copy all 20 visible rows; hardware copies the selected tab's visible state; command output copies its complete retained scrollback rather than only the six visible lines.
- Click the command-entry line and press **Ctrl+V** (or **Cmd+V**) to paste clipboard text. Line breaks and tabs are converted to spaces so pasted text remains one command and is never executed automatically.
- Addresses are hexadecimal and may be written as `D9CD`, `$D9CD`, `&D9CD`, or `0xD9CD`; symbol names and `name+offset` expressions are also accepted.
- Counts are decimal.

The `e address byte [byte ...]` command edits memory while the CPU is paused. It writes through the normal BBC bus, so RAM, sideways RAM, ROM protection and memory-mapped hardware behave as they do for processor writes.

See the [complete command reference](Debugger-Command-Reference).

![Debugger commands, breakpoint and watchpoint](images/debugger-commands.png)

### Status bar

The bottom line reports whether the CPU is running or paused, why it stopped, the current program counter, and the total host CPU cycle count.

## Execution control in detail

### Single step

**F10** or `n` executes exactly one complete host 6502 instruction. `n count` repeats this operation for a decimal number of instructions. Video and other cycle-driven hardware advance with the instruction, so the paused partial frame and raster marker update accordingly.

### Step over

When the current opcode is `JSR`, **F11** or `over` places a temporary breakpoint at the instruction following the three-byte call and resumes execution. It therefore follows all code executed by the subroutine but presents the operation as one debugger step.

If the current instruction is not `JSR`, step-over behaves like single-step.

### Step out

**Shift+F11** or `out` reads the return address from the real emulated 6502 stack, places a temporary breakpoint immediately after the caller's `JSR`, and resumes execution.

Step-out requires a valid subroutine return address on the stack. It should be used while stopped inside a routine entered by `JSR`; using it during interrupt handling or where software has repurposed the stack may not identify the intended caller.

## Breakpoints

An execution breakpoint stops before the instruction at its address runs. Breakpoints can be toggled in the disassembly gutter, with **F9**, or using `b`.

Entering the same single-address `b` command twice toggles that breakpoint off. A range command adds a breakpoint at every address in the inclusive range. Use `bc` to clear all execution breakpoints without clearing watchpoints.

Append `if condition` to stop only when a register comparison succeeds. Conditions accept `A`, `X`, `Y`, `SP`, `P`, and `PC`, with `=`, `==`, `<>`, `!=`, `<`, `<=`, `>`, or `>=`:

```text
b game_loop if A=00
b 8000 BFFF if X<>FF
```

When execution resumes from a breakpoint, the CPU is allowed to execute the stopped instruction once rather than immediately stopping on the same breakpoint again.

## Data watchpoints

Watchpoints stop after a watched bus access has completed and before the next instruction begins. This preserves correct 6502 instruction atomicity: the debugger never leaves a read-modify-write instruction or peripheral access half-finished.

- `wr address [end] [if condition]` watches reads.
- `ww address [end] [if condition]` watches writes.
- `wc` clears all watchpoints.

Repeating an identical watchpoint command toggles that watchpoint off. The stop message reports the access type, address, byte value, and address of the instruction responsible.

Read watchpoints observe genuine 6502 bus activity, including opcode and operand fetches. Watching an address containing executing code can therefore stop on the instruction fetch itself.

Watchpoint conditions accept the CPU registers plus `VALUE` (the byte read or written) and `ADDRESS` (the actual address within a range):

```text
ww 0400 07FF if VALUE=FF
wr FE40 FE4F if ADDRESS=FE4D
```

## Hardware access tracing and breaks

Hardware rules observe genuine host-6502 accesses to the BBC's FRED, JIM and SHEILA pages. They do not fire for debugger inspection reads.

- `ht r|w|rw device/range` toggles trace output without stopping.
- `hb r|w|rw device/range` toggles a break after the hardware access completes.
- `hl` lists active rules and `hc` clears them.

Named regions are `fred`, `jim`, `sheila`, `video`, `romsel`, `sysvia`, `uservia`, `disc`, `serial`, `adc`, and `tube`. An explicit address or inclusive range from `$FC00` to `$FEFF` can be used instead.

```text
ht rw sysvia
hb w FE30
ht r FE80-FE84
```

Trace lines report direction, device, address, value, responsible instruction PC, and cycle count. Pending output is bounded; if a busy polling loop outruns the debugger display, an omission count is printed rather than allowing trace data to grow without limit. Hardware breaks stop at the next instruction boundary, so a peripheral access or read-modify-write instruction is never left half-complete.

## Symbols and labels

The debugger includes names for documented MOS calls, MOS RAM vectors, both 6522 VIAs, the CRTC and Video ULA, disc interfaces, and the Tube ULA. Exact built-in names appear automatically in disassembly:

```text
LDA SYSVIA_IER
JSR OSBYTE
```

External program symbols can be loaded with `sl path`. They add labels to instruction addresses, replace numeric branch and call targets, and can be used anywhere a command or pane accepts an address:

```text
d game_loop
b game_loop
ww player_score
m screen_base
```

External names take precedence while loaded. `sc` unloads them without removing built-in BBC symbols. See [Symbols and labels](Debugger-Symbols-and-Labels) for supported formats, BeebAsm instructions, lookup commands, and precedence rules.

![Debugger showing built-in and external symbols](images/debugger-symbols.png)

## Hardware inspection

Hardware tabs update from the emulated devices' internal state. The same information can be sent to command output using `ss`, `su`, `sv`, `sd`, and `st`. This is useful when comparing state before and after a single instruction or retaining values in the scrollback. Hardware-access commands are covered in the [complete command reference](Debugger-Command-Reference).

For suggested investigations, see [practical debugging examples](Debugger-Practical-Examples). To verify debugger behaviour after a change, use the [functional test guide](Debugger-Testing).

## Current limitations

- The debugger controls the host NMOS 6502, not the optional Tube parasite processor.
- Symbols map names to addresses, but source-file line mapping and source-level stepping are not available.
- Step-out derives its target from the current hardware stack; it does not maintain a speculative high-level call stack.
