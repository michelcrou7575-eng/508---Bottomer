# 508 Bottomer — S7-315-2 vs original S5 program

Comparison of the program running in the S7-315-2 (`508ALL261209.AWL`) with the
original S5 program as converted by the Siemens S5/S7 converter on 14 April 2011
(`S5toS7_Conversion.AWL`).

Method: both files were split into blocks. The S7 German absolute-address symbols
were converted to plain addresses (`"E 9.7"` = I9.7, `"A 22.4"` = Q22.4,
`"PEB 9"` = PIB9, `"Z 20"` = C20, `"FP x"` = edge memory M x). Each matched
S5/S7 block pair was then diffed instruction by instruction, ignoring formatting.

## 1. Block mapping (S5 → S7)

| S5 | S7 | Result |
|---|---|---|
| OB1 | `CYCLIC` | Same two call chains; see §2 |
| OB101 (OB21/22) | `START-UP` | FC300 (DB setup) dropped; DBs are now static |
| FC1 | `PLC RESP. TIME` | Identical |
| FC2 | `RESET FAULT MESSAGE` | Edge rewritten with `FP` |
| FC3 | `MACHINE SPEED` | Same logic (`FP` edge) |
| FC5 | `MACHINE PARAMETERS` | `SET / = M101.1` replaces the 'JA'/'NE' parameter call; same result |
| FC10 | `FAULT ACK` | + M90.1 resets feeder-monitor fault M47.1 |
| FC13 | `MAIN VFD` | Changed; see §3 |
| FC14 | `MAIN CONTROL` | Changed; see §3 |
| FC15 | `SIGNAL CHECK` | Same logic |
| FC16 | `PROCESSING` | BOTTOMING now unconditional; FC25 call removed; TEST FUNCTION added |
| FC20 | `VALVE UNIT` | Same logic (`FP` edges, no-op lines removed) |
| FC25 | — | Valve 2: never ran (M101.2 always 0) |
| FC30 | `PASTINGS` | I10.7 snapshot into M10.7; otherwise same |
| FC40 | `BOTTOMING` | Changed; see §3 |
| FC50 | `PATCH PRINTER` | Identical |
| FC60 | `CCS` | + `AN M70.7` (delivery blocking from messages 805/806) |
| FC70 | `DATA LOGGING` | + printer faults M88.3–88.7 |
| FC80 | `PCS` | Reject also driven by `DB4 PATCH TRACK`.Reject_Cmd and I28.0 |
| FC199 | `OPERATOR MESSAGES` | Changed; see §3 |
| FC200 + FC201 | `MACHINE FAULTS` | Merged; comparison runs on clock pulse M6.1 |
| FC202 | `FAULTS READ` | Same (parameters renamed) |
| FC303 | `CYCLE TIME` | Identical |
| FC304 | `SWITCHPOINT` | Identical |
| FC360 | — | Camera block, removed |
| FC400 | `SACK / MIN COUNTER` | Same (FC541/542/543 → WORD TO BCD / MULTIPLICATION / DIVISION) |
| FC401 | `DB100 - RESET` | Identical |
| FC404 | `VALVE 2` | Identical |
| FC500 | `MARK COMPARE` | Identical |
| FC501 / 502 / 503 | `WRITE / CLEAR / READ BUFFER` | Identical |
| FC504 | `DRO OUTPUT` | Identical |
| FC505 | `FLAG RESET` | Identical |
| FC538–551 | — | CP / analog handlers the converter could not translate (`ASM`) |
| DB100 / DB201 / DB202 | `UTILITY DB` / `MESSAGES DATA` / `FAULTS DATA` | |

Present only in the S7 program: `PATCHS TRACK`, `PATCH UNWINDER`, `NEW STOPPER`,
`FEEDER MONITOR`, `DIGITAL_IOs_DP_CTRL`, `TEST FUNCTION`, `FC 1001`,
`DB4 PATCH TRACK`, `DB_IO`, DB3, DB50, and error OBs 82/86/121/122 (all empty).

## 2. Scan structure

The S7 OB1 keeps the S5 layout. Two call chains run back to back with no jump
between them. `PROCESSING` (S5 FC16) runs between every block and executes
MACHINE SPEED, MAIN CONTROL, VALVE UNIT, PASTINGS, BOTTOMING, CCS and
TEST FUNCTION.

The S5 OB1 also called FC60 (CCS) directly. In S7, CCS runs only through
`PROCESSING`. OB1 then calls FEEDER MONITOR, PATCHS TRACK, NEW STOPPER,
DIGITAL_IOs_DP_CTRL and PATCH UNWINDER. MW2000 and MW2002 hold the previous
and maximum cycle times.

## 3. Changes from S5 to S7

**Patch reject tracking (`PATCHS TRACK`, DB4)**
- Each 470 mm printer pulse on I9.2 shifts the SHRB1 (OP) and SHRB2 (DR) registers left.
- Reject fires at DBX44.2 (bit 26, OP) or DBX64.4 (bit 28, DR); each window is 5 bits wide.
- That puts the reject about 10–12 m downstream on the OP side and about 11–13 m on the DR side.
- Until 19 s after the first printer VFD bit (T65), the window is filled with ones, so every patch is rejected.
- The registers are cleared while the printer is off (I15.4 and I15.5 both off, or I28.5 on).

**Patch unwinder (MAXCESS tension control, DP I/O IW50/QW50 through `DB_IO`)**
- At start, tension is zero until the dancer is pulled for 1 s, then tension is set by roll diameter (M400.1).
- At stop, a 3 s full-tension pulse (brake lock), then back to diameter tension.
- Tension power turns off automatically 30 minutes after the last activity (T84).

**Feeder monitor**
- During the first 30 s after the main drive starts, it counts tubes at I5.5 and I15.1.
- If both counts reach 3 or more, monitoring is enabled.
- While monitoring and running above speed 50, 5 s with no tubes latches fault M47.1.
- Fault reset M90.1 clears it.

**MAIN CONTROL**
- Edge flags converted to `FP`; dead terms removed. Examples: `A M27.6 / AN M27.6` and `A T25 / AN T25` can never be true.
- Signal horn (Q25.2/Q25.3) is also driven by I25.1.
- Copies of time-critical outputs go to M105.0–105.3 and are shown on scope outputs Q26.4–26.7.

**MAIN VFD**
- I25.1 no longer jogs; the 2013 comment says it is for the buzzer only.
- New output Q32.0 shows the jog-request flag M23.3.
- Limited jog on the bottom opener now also needs M100.0 and accepts I3.7.
- Quick stop now also triggers on printer faults M88.3–88.7.
- "SPEED >= 50" compares the BCD speed `UTILITY DB`.DBW12 with `80` (0x50 = BCD 50).
- S5 compared it with `50` (0x32 = BCD 32), so the S7 threshold is the correct one.
- `"H 17.3"` / `"H 17.4"` are Q17.3 / Q17.4, the OP / DR "READY" lamps (per `B508_Symboles.ASC`); same outputs as in S5.

**BOTTOMING**
- M180.0 forces patch apply (Q20.5 / Q20.6).
- M180.1 blocks the patch reject/eject reset.
- M180.2 forces pasting.
- The symbol table names them "PATCH TEST". Nothing in the program writes them; they are set by hand from a programming device or HMI for testing.

**OPERATOR MESSAGES**
- The valve-2 messages that depended on M101.2 were removed.
- New printer data-logging faults M88.3–88.7 come from I28.1–28.6, I15.4 and I15.5.
- Messages 805/806 set M70.7, which blocks delivery.

## 4. Problems found in the running program

1. **Timer T120 used twice — FIXED (see §5).**
   - FEEDER MONITOR uses T120 as a 30 s on-delay and reads it to end its start-up window.
   - NEW STOPPER runs later in OB1 and re-programmed T120 as a 3 s on-delay with different conditions (M20.7, I5.5, I15.1).
   - The start-up window was therefore controlled by NEW STOPPER's conditions, not the intended 30 s.
2. **NEW STOPPER has no effect on the machine.**
   - Its result M90.0 is named "FL STOP MACHINE" in the symbol table, so it was meant to stop the machine, but no logic reads it. Its MW460 counter is never used either.
   - MW450 counts every scan while I12.2 is on, not every tube.
3. **DIGITAL_IOs_DP_CTRL may delay output updates — FIXED (see §6).**
   - It writes QW50 (unwinder brake, tension E-stop, tension power) only when a sum-based test passes.
   - That test compares IW50+DBW0 against the previous IW50+DBW2, which are unrelated values.
   - An output change can therefore wait one or more scans.
4. **Leftovers that are never used**
   - FC1001 is never called.
   - MW600 counts jog presses (I4.4) and is never reset; M180.7, which it latches, is never read.
   - Test latches M300.0–300.3 (in BOTTOMING) are set and never reset or read.
   - OB82, OB86, OB121 and OB122 are empty: they keep the CPU from stopping, but no fault is recorded.
5. **Titles that don't match the code:** "Speed Went Over 60MM" (NEW STOPPER) is actually a 5 min timer on Q21.3.

## 5. Change made: T120 clash

`NEW STOPPER`, third network: `SD T 120` → `SD T 122`. T122 is not used anywhere else, and the CPU 315-2 has T0–T255.
NEW STOPPER never read its own T120, so this change affects only FEEDER MONITOR, which now gets its full 30 s
start-up window.

To put this in the CPU: compile the AWL source in STEP 7 and download only FC "NEW STOPPER".
FEEDER MONITOR is unchanged. Download the block while the machine is stopped, then check that FEEDER MONITOR's
M55.0 now stays on for 30 s after the main drive starts.

## 6. Change made: DIGITAL_IOs_DP_CTRL updates every scan

The old block copied IW50 → `DB_IO`.DBW0 and `DB_IO`.DBW2 → QW50 only when
`MW430 <> MW432`. Those two words held IW50+DBW0 and the previous IW50+DBW2, which
are unrelated sums. As a result, changes to the unwinder outputs written by
PATCH UNWINDER (brake Run/Stop, tension E-stop, tension power, air valve, LED) could be
held back.

New block (version 0.2), with no conditions:
- *DP Input Control*: `L IW 50` / `T DB_IO.DBW 0` every scan.
- *DP Output Control*: `L DB_IO.DBW 2` / `T QW 50` every scan.

MW430 and MW432 are no longer used (nothing else referenced them).

Timing: OB1 calls DIGITAL_IOs_DP_CTRL just before PATCH UNWINDER. Inputs are therefore
current when the unwinder runs, and its outputs reach QW50 on the next scan, one
cycle later (see MW2000 for the cycle time).

To put this in the CPU: compile the AWL source and download FC "DIGITAL_IOs_DP_CTRL" with the machine stopped.
Then check the MAXCESS outputs: start the machine and confirm tension power and the LED come on; stop it
and confirm the 3 s brake-lock pulse on QW50 (DB_IO OUT_1/OUT_2).
