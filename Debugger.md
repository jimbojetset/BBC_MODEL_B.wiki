# Debugger manual

The debugger is a separate SDL window for inspecting and controlling the emulated host 6502. It provides memory search and sideways-bank inspection, disassembly and recent instruction history, stack inspection, execution control with optional backward stepping, breakpoints, memory watchpoints, a command pane, and read-only views of BBC Micro hardware.

![Debugger window overview](images/debugger-overview.png)

## Opening and closing the debugger

Open the debugger using either:

- **Debugger** on the emulator's menu bar; or
- **Ctrl+Home** while the main emulator window has keyboard focus.

Opening the debugger leaves the host 6502 running. Press **F6** or enter `pause` when a stable machine state is required; the current program counter is then brought into view and highlighted, just as if Break were followed by PC. While the debugger is open, the main window's **Debugger** menu item is disabled.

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
| Over | F9 | Execute a `JSR` and stop at the following instruction. On other opcodes it performs a single step. |
| Out | Shift+F9 | Run until the current subroutine returns to its caller. |
| Undo OFF / ON | — | Enable or disable snapshot recording for backward stepping. |
| Back | F8 | Restore the state before the previous recorded step action. |
| Start | — | Restore the starting paused state or breakpoint. |

**Step**, **Over** and **Out** remain highlighted for as long as their mouse button or keyboard shortcut is held. Disassembly follows each completed step, including jumps and branches, while preserving manual browsing between steps.

Hold **Ctrl** while pointing at any toolbar button to display a fuller description of its action.

The right side reports the number of permanent execution breakpoints and data watchpoints. Step-over and step-out use temporary breakpoints and do not increase the permanent count.

### Memory pane

The left pane has **MEMORY** and **SIDEWAYS** tabs, with hexadecimal bytes and an ASCII interpretation.

The **Find:** field accepts:

| Input | Action |
|---|---|
| `0400`, `$0400`, or a symbol | Navigate to an address. |
| `A9 00` | Search for a byte sequence. |
| `? FF` | Search for a single byte. |
| `"HELLO WORLD"` | Search for case-sensitive ASCII text. |

Press **Enter** to search from the displayed address; use **<** and **>** for previous and next matches. Matching bytes are highlighted and results or input errors appear in command output. **Ctrl+V** pastes into the field and **Escape** cancels editing. Mouse-wheel scrolling moves through memory.

MEMORY searches wrap through the mapped 64 KB address space, skipping FRED, JIM and SHEILA. A match cannot cross `$FFFF` to `$0000`.

In **SIDEWAYS**, choose a populated ROM/RAM bank with the hexadecimal **0–F** buttons. Empty sockets are dimmed and cannot be selected; the initial selection is **F**. The header shows the bank's status and title. Inspection is limited to `$8000–$BFFF` and does not change ROMSEL. Search, previous/next, scrolling and copying all operate on the inspected bank; scrolling wraps within its 16 KB window. The inspector is read-only. Each memory tab retains its address; changing banks clears the previous search and change highlights. Commands `m` and `e` return to mapped MEMORY.

![Debugger inspecting BASIC in sideways bank F](images/debugger-sideways.png)

Debugger inspection is non-destructive. In particular, displaying the memory-mapped I/O area does not acknowledge interrupts or consume bytes from hardware FIFOs; harmless backing bytes are shown for I/O locations.

### Disassembly pane

The centre pane decodes host 6502 instructions. The blue row and arrow identify the current program counter.

- Click the address field to enter a hexadecimal address.
- Click **PC** to return immediately to the current program counter.
- Use the mouse wheel to move through decoded instructions.
- Click an instruction's left gutter to toggle an execution breakpoint.
- Use `b address` to toggle an execution breakpoint without the mouse.

A red circle marks a permanent breakpoint. An amber circle marks a temporary breakpoint used internally by step-over or step-out.

### CPU and hardware pane

The right pane contains seven tabs:

| Tab | Contents |
|---|---|
| CPU | Host registers, processor flags, IRQ line and run state. |
| SYS | System 6522 VIA ports, data-direction registers, timers, control registers, interrupt state, IC32 latch, VSYNC and screen-memory window. |
| USER | User 6522 VIA ports, timers, interrupt state, printer state and external port-B input. |
| VIDEO | Video ULA control, selected CRTC register, CRTC registers R0–R15, CRTC horizontal and vertical counters, raster counter and memory address. |
| DISC | State of the selected Intel 8271 or WD1770 controller. |
| TUBE | Tube ULA status, FIFO levels and interrupt/reset lines, or `Tube disabled`. |
| STACK | PC, SP and nine bytes of the 6502 stack page, with next-pull and next-push markers. |

These displays use internal read-only snapshots rather than reading SHEILA registers, so viewing them cannot alter emulated hardware state.

On the **CPU** tab, the processor-status flags are shown as binary values beneath `N V - B D I Z C`. The flag labels and binary values use matching alignment. The IRQ line and current CPU run state appear alongside the flags.

After a step or run-to-stop operation, register values and individual flag bits that changed are shown in amber. Bytes that changed within the 20 memory rows visible when execution began are highlighted in the same colour. Hardware pages are excluded because their debugger values are non-invasive backing bytes rather than live device reads.

![System VIA hardware view](images/debugger-hardware.png)

### Stack and recent instruction history

**STACK** shows raw bytes from `$0100–$01FF`, highlighting the next pull and marking SP as the next push location when visible. Scroll to inspect the stack page; a change in SP follows the next pull automatically. Select the panel and use **Ctrl+C** to copy it. It does not guess return addresses or reconstruct high-level call frames.

The centre panel's **HISTORY** tab records the latest **8,192 operations** when **Record** is enabled, including IRQ/NMI entries and host-handled MOS calls. It displays 16 rows with the registers from **before** each operation. Selecting a row shows its flags and cycle count.

- Scroll to hold a position while recording continues, until those entries are overwritten.
- **Latest** resumes following the newest operations.
- Double-click a row to inspect its address in disassembly.
- **Clear** empties the trace without changing Record; **Ctrl+C** copies the visible history.
- Clear and Latest stay highlighted while pressed.

History is a trace, not a restore operation. To restore CPU and memory, use Undo/Back.

![Recorded instruction history beside the 6502 stack](images/debugger-history-stack.png)

### BBC display preview

The unlabelled panel below the hardware view contains a 384×288 preview of the emulator's 768×576 display framebuffer: exactly half the native width and height. It reuses the frame rendered for the main emulator window rather than running a second BBC video renderer.

The preview:

- preserves the 4:3 aspect ratio;
- uses high-quality filtered downscaling;
- refreshes from completed frames while the emulator runs;
- shows the frame currently being constructed when execution is paused;
- marks the paused raster position with a small radial white indicator; and
- updates the partial frame and marker after **F10**, **F9**, or **Shift+F9** advances execution.

The marker uses the renderer's bitmap coordinates. These are distinct from the `CRTC H` and `V` values on the **VIDEO** tab, which are 6845 character timing counters rather than literal pixel coordinates. Pressing **F5** or entering `run` removes the marker and returns both windows to normal completed-frame presentation.

The preview is intended to correlate machine state with visible output while debugging. The main emulator window remains the authoritative full-size display.

### Command output and entry

The lower-left panel contains scrollable command output and a command-entry line beginning with `>`. Its right edge aligns with the disassembly pane so the BBC display preview can occupy the full width of the right column.

- Type `help` for a concise command summary.
- **Clear**, at the far right of the COMMAND OUTPUT title row, empties retained output and resets scrolling without erasing command-entry history. It highlights while held. Later command results and hardware traces can still appear. This button is distinct from the `clear` command, which clears debugger stop rules.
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

The history **Clear** and **Latest** buttons, memory search arrows, and command-output **Clear** button remain highlighted while held; releasing the mouse button or losing debugger focus clears the highlight.

### Status bar

The bottom line reports whether the CPU is running or paused, why it stopped, the current program counter, and the total host CPU cycle count.

## Execution control in detail

### Single step

**F10** or `n` executes exactly one complete host 6502 instruction. `n count` repeats this operation for a decimal number of instructions. Video and other cycle-driven hardware advance with the instruction, so the paused partial frame and raster marker update accordingly.

### Step over

When the current opcode is `JSR`, **F9** or `over` places a temporary breakpoint at the instruction following the three-byte call and resumes execution. It therefore follows all code executed by the subroutine but presents the operation as one debugger step.

If the current instruction is not `JSR`, step-over behaves like single-step.

### Step out

**Shift+F9** or `out` reads the return address from the real emulated 6502 stack, places a temporary breakpoint immediately after the caller's `JSR`, and resumes execution.

Step-out requires a valid subroutine return address on the stack. It should be used while stopped inside a routine entered by `JSR`; using it during interrupt handling or where software has repurposed the stack may not identify the intended caller.

## Backward stepping

Backward stepping is off by default. Click `Undo OFF` to switch to `Undo ON` and record machine snapshots. When enabled while paused, the current state becomes the starting point; when enabled while running, recording starts at the next breakpoint. `Back` (`F8`) restores the state before the last completed STEP, OVER, or OUT and remains paused. OVER and OUT each undo as a whole action; counted command steps record each instruction separately. `Start` returns directly to the starting breakpoint or paused state. Stepping forward after Back creates a new execution path, and instruction history from the abandoned future is removed. The toolbar shows the number of saved actions; Back is available after an action completes. Restoring refreshes the registers, disassembly, stack and display preview. Command output remains available, with a message marking the restored state.

For example, enable Undo, run to a breakpoint, then Step three instructions. Press `F8` to undo the third instruction, or click `Start` to return straight to the breakpoint. Run resumes from the restored state and ends that Back history.

Back history retains up to 128 actions within a 96 MB budget for compressed snapshots. If the limit is reached, older intermediate actions are dropped, but the starting state remains available through `Start`. Run, closing the debugger, memory edits, loading a state, or input/configuration changes through the main emulator window end the current history; Undo mode remains enabled for subsequent paused steps or the next breakpoint. Snapshots include CPU/RAM/ROM state, interrupt queues, VIAs, video, sound, disc controllers and media, the Tube when enabled, and the Teletext adapter including its broadcast carousel. Downloaded Teletext updates are applied after execution resumes. Disc-file writes are deferred while Back history is retained and flushed when execution resumes or through normal disc flushing. For this version, Back requires the modem and printer disabled and no tape mounted. It cannot undo sound already played.

## Breakpoints

An execution breakpoint stops before the instruction at its address runs. Breakpoints can be toggled in the disassembly gutter or using `b`.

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

For suggested investigations, see [practical debugging examples](Debugger-Practical-Examples).

## Current limitations

- The debugger controls the host NMOS 6502, not the optional Tube parasite processor.
- Symbols map names to addresses, but source-file line mapping and source-level stepping are not available.
- Step-out derives its target from the current hardware stack; it does not maintain a speculative high-level call stack.
