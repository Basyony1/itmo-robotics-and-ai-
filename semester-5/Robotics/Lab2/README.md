# Lab 2: I/O ports and conditions

**Course:** Программирование промышленных роботов (Robotics), ITMO University
**Robot:** Mitsubishi Melfa RV-3SDB, programmed in MELFA BASIC via CIROS Studio
**Group:** R3336

## Goal
Write a program that checks for parts in a row of three in an infinite loop, using one saved point and offsets.
- Find the discrete input ports for the **Reset** and **Stop** buttons and for the part sensor on the gripper, using the I/O Monitor in CIROS Studio.
- Use `WAIT`, `IF ... THEN ... ENDIF`, `WHILE ... WEND`, and interrupts (`DEF ACT`, `ACT`) with `GOSUB` / `RETURN`.

## Task
The robot stays still until **Reset** is pressed. It then moves to each of three positions and checks the gripper sensor. If a part is present, the gripper rises 100 mm, comes back down, and moves on. **Stop** ends the loop.

## Input ports (from the report)

| Element | Port | Not pressed / no part | Pressed / part present |
|---------|------|----------------------|------------------------|
| Reset button | M_IN(2) | 0 | 1 |
| Stop button | M_IN(3) | 1 | 0 |
| Gripper sensor | M_IN(4) | 0 | 1 |

The Stop button is normally closed, so pressing it changes the signal from 1 to 0. The interrupt therefore triggers on `M_IN(3)=0`.

## Algorithm
1. Declare variables and the Stop interrupt, then turn on the motors. The robot does not move.
2. Wait for Reset (`WAIT M_IN(2)=1`), then enable the interrupt.
3. In an infinite loop, for each of the three positions:
   - Approach from above and lower to the position.
   - Pause (`DLY`) so the robot stops fully and the sensor signal settles.
   - If the sensor detects a part, rise 100 mm and come back down.
   - Rise above the position and move to the next one.
4. When Stop is pressed, the interrupt calls `*SUBSTOP`, which disables the interrupt, turns off the motors, and ends the program.

Positions are computed as `P4 + PX*IX` for `IX = 0..2`, with `PX = (+74, +2, 0, 0, 0, 0)`, so only one saved point is needed.

## Key points
- `DLY` is needed before reading the sensor. Without it, the signal may be read before the robot stops.
- The interrupt (`DEF ACT`) runs in the background and fires at any time, including during motion. Checking the button inside the loop would not do this.
- The `SERVO OFF` and `END` lines after `WHILE 1` run only through the interrupt path, but `END` must stay at the end of the main program.

## Files
- `Lab2_Robotics.pdf`: full lab report with the port tables, the program listing, the command table, and photos of the setup.
