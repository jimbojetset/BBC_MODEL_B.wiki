# Practical debugger examples

Raw addresses and symbol names may be freely mixed in debugger commands.

## Find code changing screen memory

In a bitmap mode, place a write watchpoint on a small part of the active screen:

```text
ww 3000 30FF
run
```

When the CPU stops, the command output identifies the exact address, value and instruction responsible. Inspect the highlighted PC and disassemble around the reported instruction. Use `wc` when finished; watching the entire screen can produce very frequent stops.

## Investigate a system VIA register access

The system VIA occupies `$FE40–$FE4F`:

```text
wr FE40 FE4F
run
```

After stopping, select **SYS** or enter `ss`. This captures the VIA state without performing another hardware-register read. For writes instead, use `ww FE40 FE4F`.

## Follow a subroutine

Pause at a `JSR` instruction, then choose one of two approaches:

- **F9** executes the complete call and stops at the following instruction.
- **F10** enters the subroutine; later use **Shift+F9** to return to the caller.

Use **F10** inside the routine when individual register or flag changes matter. Use **F9** when the routine is already trusted and only its result matters.

## Investigate an interrupt loop

1. Pause the CPU with **F6**.
2. Inspect the CPU tab's IRQ line.
3. Select **SYS** and **USER** to compare IFR and IER.
4. Single-step the interrupt handler.
5. Recheck which IFR bits are cleared and whether IRQ returns to `clear`.

The hardware views are safe for this task because they do not acknowledge VIA flags.

## Compare disc-controller state

Mount a disc and select the **DISC** tab. The pane automatically identifies Intel 8271 or WD1770 hardware.

Enter `sd` before and after stepping an instruction that accesses the controller. The two snapshots remain in command history, making changes in status, command, track, sector, DRQ, INTRQ or NMI easier to compare.

## Examine MOS code

Built-in MOS symbols make entry points immediately usable:

```text
d OSBYTE 12
b OSBYTE
run
```

The debugger stops at `$FFF4` and labels exact references to the entry point as `OSBYTE`.

## Debug your own labelled program

Generate or write a symbol file, then load it before setting stops:

```text
sl /path/to/game.labels
symbols player
b game_loop
ww player_score
run
```

After a watchpoint stop, branch targets close to an external label appear as offsets such as `game_loop+$1A`. Use `sc` before loading a different program if no replacement file is ready.

## Recover from an overly broad stop condition

If execution stops constantly:

```text
clear
run
```

`clear` removes execution breakpoints and data watchpoints together. Closing the debugger also clears all stop conditions and resumes the emulator.

## Inspect a change and step back

1. Enable **Undo** before running to a breakpoint, or while already paused.
2. Use **Step** to execute a few instructions and inspect changed registers/memory.
3. Press **F8** to restore the state before the latest recorded action.
4. Use **Start** to return to the starting breakpoint or paused state.

Stepping forward after Back creates a new path. Run ends the current Back history. The modem and printer must be disabled and no tape may be mounted for this version.

## Find a message or opcode sequence

Select MEMORY and enter `"HELLO"` in **Find:**, or `A9 00` for an opcode/data sequence. Press Enter, then use **<** and **>** to visit matches. To inspect ROM contents without changing ROMSEL, select SIDEWAYS and a populated bank before searching.

## Review the path to a stop

Enable **HISTORY → Record** before running. After a breakpoint, scroll back through the trace and select a row for flags and cycles. Double-click an address to open its disassembly. Use **STACK** to inspect raw stack bytes alongside the trace. History records past operations; only Undo/Back restores machine state.
