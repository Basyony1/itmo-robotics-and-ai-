# Lab 1: Coordinate transformations and loops

**Course:** Программирование промышленных роботов (Robotics), ITMO University
**Robot:** Mitsubishi Melfa RV-3SDB, programmed in MELFA BASIC via CIROS Studio
**Group:** R3336

## Goal
Move a cluster of 9 parts from the source table to the second table in a loop, using only two saved points from the point table:
- **P3**: pick up the first part on the first table
- **P2**: place the first part on the second table

The other positions are computed in the program with nested loops and offset vectors.

## Method
- Offset vectors `PX = (+74, +2, 0, 0, 0, 0)` and `PY = (-2, +75, 0, 0, 0, 0)` shift the position along the X and Y axes by about 75 mm per step.
- Two nested loops, `FOR I1 = 0 TO 2` and `FOR I2 = 0 TO 2`, cover the 3×3 grid of 9 parts.
- Pickup uses `P3 + PX*I2 - PY*I1`, and placement uses `P2 + PX*I2 + PY*I1`.
- Each move approaches from 50 mm above the point (`, -50`), and the gripper opens or closes with `HOPEN 1` / `HCLOSE 1` and short `DLY 0.1` pauses.

## Saved points

| Point | X, mm | Y, mm | Z, mm | A, ° | B, ° | C, ° | Config | Purpose |
|-------|-------|-------|-------|------|------|------|--------|---------|
| P3 | 122.8 | -284.9 | 100.2 | 176 | 1 | -177 | R, A, N | Pick up the first part on table 1 |
| P2 | 342.0 | -119.7 | 107.2 | 178 | 0 | -173 | R, A, N | Place the first part on table 2 |

## Files
- `Lab1_Robotics.pdf`: full lab report with the program listing, command descriptions, and photos of each stage.

## Result
The robot moved all 9 parts from the first table to the second table according to the algorithm.
