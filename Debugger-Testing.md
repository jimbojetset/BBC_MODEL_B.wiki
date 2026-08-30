# Debugger functional tests

Use these checks after changing debugger, CPU-loop, memory-map or hardware-inspection code. Start with the standard Intel 8271 configuration unless a test says otherwise.

## 1. Open, pause and close

1. Start the emulator normally.
2. Open **Debugger** from the menu.
3. Confirm the host CPU reports `PAUSED` and the highlighted disassembly address matches the status-bar PC.
4. Confirm the main window's **Debugger** menu item is disabled.
5. Close the debugger using its window close button.

Expected: the debugger closes, normal emulation resumes, and the menu item becomes available again. Repeat using **Ctrl+Home** to open it.

## 2. Single-step accuracy

1. Record the highlighted PC.
2. Press **F10** once.
3. Confirm the PC advances by the displayed instruction length or changes to the instruction's branch/jump target.
4. Enter `n 3`.

Expected: exactly three additional complete instructions execute and command output reports the final address.

## 3. Step over and out

1. Stop on a displayed `JSR` instruction and record the following address.
2. Press **F11**.

Expected: execution stops at the following address with `STEP OVER COMPLETE`. Repeat **F11** on a non-`JSR`; it should single-step.

Next use **F10** on a `JSR` to enter it, then press **Shift+F11**. Expected: execution stops immediately after the caller's `JSR` with `STEP OUT COMPLETE`.

## 4. Execution breakpoints

1. Click the disassembly gutter beside a reachable instruction.
2. Confirm a red marker and `1 break` appear.
3. Press **F5**.

Expected: the debugger stops before executing that instruction. Press **F5** again; the instruction should execute once rather than immediately retriggering. Enter `bc` and confirm the marker disappears.

## 5. Write watchpoint

Choose a location that the test program will write:

```text
ww 0400
run
```

Expected: the stop reports the watched address, written value, and responsible instruction. The PC is at the next instruction boundary. Enter `ww 0400` again to toggle it off.

## 6. Read watchpoint

Set a read watchpoint on a reachable instruction address:

```text
wr D9CD
run
```

Expected: it triggers when the 6502 fetches the opcode, demonstrating that read watchpoints observe real bus reads. Enter `wc` and confirm the watchpoint count returns to zero.

## 7. Cleanup on close

Set at least one breakpoint and one watchpoint, close the debugger, then reopen it.

Expected: both counts are zero and the debugger does not reopen itself because of an old stop condition.

## 8. Navigation and commands

1. Enter `0400` in the memory address field.
2. Enter `FFF4` in the disassembly address field.
3. Click **PC** and confirm disassembly returns to the live PC.
4. Test `m D9CD 8`, `m $D9CD 8`, `m &D9CD 8`, and `m 0xD9CD 8`.

Expected: all four commands display the same bytes. Verify command history, output scrolling, invalid-address errors, and count-range errors.

## 9. Hardware tabs

Check every tab while paused, then run `ss`, `su`, `sv`, `sd`, and `st`. Expected: each command selects the correct tab and copies its state into command output.

Restart with WD1770 selected and repeat **DISC**/`sd`; it should identify WD1770 and show track, sector, DRQ and INTRQ. Enable the 6502 co-processor and repeat **TUBE**/`st`; Tube ULA state should replace the disabled message.

## 10. Non-invasive inspection

Stop while a VIA interrupt flag or disc request is active. Switch repeatedly between hardware tabs without stepping.

Expected: viewing state does not acknowledge an interrupt, consume disc data, or otherwise change the device.

## 11. Run while open

1. Enter `clear`.
2. Press **F5** without closing the debugger.
3. Press **F6** after a short interval.

Expected: status changes from `RUNNING` back to `PAUSED`, cycle count increases, and the views update to the new PC and hardware state.
