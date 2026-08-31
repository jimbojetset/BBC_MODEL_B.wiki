# Debugger functional tests

Use these checks after changing debugger, CPU-loop, memory-map or hardware-inspection code. Start with the standard Intel 8271 configuration unless a test says otherwise.

## 1. Open, pause and close

1. Start the emulator normally.
2. Open **Debugger** from the menu.
3. Confirm the host CPU continues to report `RUNNING`.
4. Press **F6**, then confirm the CPU reports `PAUSED` and the highlighted disassembly address matches the status-bar PC.
5. Confirm the main window's **Debugger** menu item is disabled.
6. Close the debugger using its window close button.

Expected: the debugger closes, normal emulation resumes, and the menu item becomes available again. Repeat using **Ctrl+Home** to open it.

## 2. Toolbar tooltips

1. Point at each of the five execution buttons without pressing a modifier key.
2. Hold **Ctrl** while the pointer remains over each button.
3. Release **Ctrl**, then move the pointer away.

Expected: no tooltip appears without **Ctrl**. While **Ctrl** is held, a description for the pointed-at button appears below the toolbar and remains within the debugger window. Releasing **Ctrl** or leaving the button hides it.

## 3. Single-step accuracy

1. Press **F6** to pause execution, then record the highlighted PC.
2. Press **F10** once.
3. Confirm the PC advances by the displayed instruction length or changes to the instruction's branch/jump target.
4. Enter `n 3`.

Expected: exactly three additional complete instructions execute and command output reports the final address.

## 4. Step over and out

1. Stop on a displayed `JSR` instruction and record the following address.
2. Press **F11**.

Expected: execution stops at the following address with `STEP OVER COMPLETE`. Repeat **F11** on a non-`JSR`; it should single-step.

Next use **F10** on a `JSR` to enter it, then press **Shift+F11**. Expected: execution stops immediately after the caller's `JSR` with `STEP OUT COMPLETE`.

## 5. Execution breakpoints

1. Click the disassembly gutter beside a reachable instruction.
2. Confirm a red marker and `1 break` appear.
3. Press **F5**.

Expected: the debugger stops before executing that instruction. Press **F5** again; the instruction should execute once rather than immediately retriggering. Enter `bc` and confirm the marker disappears.

## 6. Write watchpoint

Choose a location that the test program will write:

```text
ww 0400
run
```

Expected: the stop reports the watched address, written value, and responsible instruction. The PC is at the next instruction boundary. Enter `ww 0400` again to toggle it off.

## 7. Read watchpoint

Set a read watchpoint on a reachable instruction address:

```text
wr D9CD
run
```

Expected: it triggers when the 6502 fetches the opcode, demonstrating that read watchpoints observe real bus reads. Enter `wc` and confirm the watchpoint count returns to zero.

## 8. Cleanup on close

Set at least one breakpoint and one watchpoint, close the debugger, then reopen it.

Expected: both counts are zero and the debugger does not reopen itself because of an old stop condition.

## 9. Navigation and commands

1. Enter `0400` in the memory address field.
2. Enter `FFF4` in the disassembly address field.
3. Click **PC** and confirm disassembly returns to the live PC.
4. Test `m D9CD 8`, `m $D9CD 8`, `m &D9CD 8`, and `m 0xD9CD 8`.

Expected: all four commands display the same bytes. Verify command history, output scrolling, invalid-address errors, and count-range errors.

While paused, enter `e 0241 FF` followed by `m 0241 1`. Expected: memory reports `$FF`. Enter `e 0241 00` to restore the original value. Start the CPU and try another `e` command; expected: it is rejected with `Pause the CPU before editing memory`. Also enter `e 0241 11 invalid`; expected: neither byte is written because the complete value list is validated first.

## 10. Hardware tabs

Check every tab while paused, then run `ss`, `su`, `sv`, `sd`, and `st`. Expected: each command selects the correct tab and copies its state into command output.

Restart with WD1770 selected and repeat **DISC**/`sd`; it should identify WD1770 and show track, sector, DRQ and INTRQ. Enable the 6502 co-processor and repeat **TUBE**/`st`; Tube ULA state should replace the disabled message.

## 11. Non-invasive inspection

Stop while a VIA interrupt flag or disc request is active. Switch repeatedly between hardware tabs without stepping.

Expected: viewing state does not acknowledge an interrupt, consume disc data, or otherwise change the device.

## 12. Run while open

1. Enter `clear`.
2. Press **F5** without closing the debugger.
3. Press **F6** after a short interval.

Expected: status changes from `RUNNING` back to `PAUSED`, cycle count increases, and the views update to the new PC and hardware state.

## 13. Built-in symbols

Enter:

```text
symbol OSBYTE
d OSBYTE 4
m SYSVIA_IFR 1
symbols SYSVIA
```

Expected: `OSBYTE` resolves to `$FFF4`, disassembly starts there, the memory pane moves to `$FE4D`, and the filtered list contains system VIA registers. Disassembly of exact MOS and hardware references uses their names.

## 14. External symbol files

Create a small file:

```text
game_loop = &1900
0400 screen_base
player_score 0070
```

Load and exercise it:

```text
sl /path/to/test.sym
d game_loop
m screen_base 8
b game_loop
ww player_score
symbol game_loop+$5
```

Expected: all commands accept the names, the instruction at `$1900` is prefixed `game_loop:`, and lookup reports `game_loop+$5` at `$1905`.

Enter `sc`. Expected: the three external names disappear, built-in `OSBYTE` still resolves, and disassembly no longer displays the external labels.

Repeat with a real file produced by `beebasm -d -labels output.labels`. Expected: its Swift-style decimal label data loads without conversion.

## 15. Symbol precedence and error handling

Load an external file that defines `OSBYTE` at a test address. Expected: the external definition is used until `sc`; unloading restores built-in `$FFF4`.

Then test a missing file and a malformed symbol line. Expected: command output reports the problem, the debugger remains open, and the previously loaded external set remains unchanged.

## 16. BBC display preview

1. Open the debugger after the BBC has reached a visible prompt or game screen.
2. Confirm the preview beneath the hardware panel matches the main emulator display and retains a 4:3 aspect ratio.
3. Press **F6** and confirm that both windows show the partially constructed raster frame with one small radial white marker at the current beam position.
4. Press **F10** repeatedly and confirm that the partial frame and marker advance without leaving old marker trails.
5. Exercise **F11** and **Shift+F11** from suitable code and confirm that their final paused displays reflect the video cycles executed.
6. Press **F5** and confirm that the marker disappears immediately and normal completed-frame display resumes.

Expected: the 384×288 preview follows completed frames while running and the in-progress framebuffer while paused. Its marker has a bright centre and progressively dimmer edge, moves after stepping, never accumulates, and is absent while running. The main display and preview must depict the same BBC frame with no colour-channel reversal or stretched pixels.

Select the **VIDEO** tab while paused. Expected: the line is labelled `CRTC H ... V ...`, followed by the raster counter and memory address. `H` and `V` are CRTC timing counters; the visual marker identifies the separate bitmap raster position.

Return to the **CPU** tab. Expected: `P` remains hexadecimal, the eight flags appear as binary values under `N V - B D I Z C`, and the IRQ/CPU state appears to their right.

## 17. Clipboard

Click the memory pane and press **Ctrl+C** (or **Cmd+C**). Paste into a host text editor. Expected: all 20 visible rows are present with address, hexadecimal bytes, and ASCII. Repeat with disassembly and hardware; expected: all 20 decoded instructions or the selected hardware tab's visible state is copied.

Run enough commands to create more than six output lines, click command output, and copy it. Expected: the clipboard contains the complete retained scrollback, including lines outside the visible six-line window.

Copy `m 0241 1` from a host application, click command entry, and press **Ctrl+V** (or **Cmd+V**). Expected: the command appears but does not execute until **Enter** is pressed. Paste multiline text and confirm line breaks and tabs become spaces rather than executing multiple commands.

## 18. Conditional and ranged stops

Set `b D9CD D9CF if A=FF`, run with A unequal to `$FF`, and confirm execution passes the range. Set A to `$FF` through code or stop where that value is naturally present and repeat; expected: execution stops within the range. Repeat with each comparison operator and with `X`, `Y`, `SP`, `P`, and `PC`.

Enter `ww 0241 0243 if VALUE=FF`, then write a different byte and `$FF` within the range. Expected: only the `$FF` write stops. Repeat a conditional command to update it, then issue the same range without `if` and confirm it is removed. Test `ADDRESS` on a multi-byte range.

## 19. Hardware access trace and break

Enter `ht rw sysvia`, press **F5** briefly, then **F6**. Expected: command output contains genuine System VIA reads/writes with direction, address, value, instruction PC, and cycle count. Enter `hl` and confirm the rule is listed. Repeat `ht rw sysvia` and confirm it is removed.

Enter `hb w romsel` and run code that selects a sideways ROM. Expected: the current instruction completes, then the debugger stops with a write-hardware status and reports the `$FE30` access. Verify named `fred`, `jim`, `sheila`, `video`, `uservia`, `disc`, `serial`, `adc`, and `tube` rules, plus an explicit range. Addresses outside `$FC00-$FEFF` must be rejected. Enter `hc` and verify all hardware rules disappear; closing the debugger must also clear them.

## 20. Changed-value highlighting

While the CPU is paused, display memory containing a location the next instruction will change. Record the CPU registers and flags, then single-step.

Expected: changed register values, individual changed flag bits, and changed bytes among the 20 previously visible memory rows appear in amber. Unchanged values retain their normal colour. A byte that is written but finishes with its original value is not highlighted. FRED, JIM and SHEILA memory rows are not highlighted because debugger inspection deliberately avoids live device reads.
