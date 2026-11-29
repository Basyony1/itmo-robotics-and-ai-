# Robotics

Lab reports for the course "Программирование промышленных роботов" (Robotics), ITMO University, Faculty of Control Systems and Robotics, group R3336.

Robot: Mitsubishi Melfa RV-3SDB, programmed in MELFA BASIC through CIROS Studio.

| Lab | Topic | File |
|-----|-------|------|
| 1 | Преобразования координат и циклы (coordinate transformations and loops) | [Lab1/Lab1_Robotics.pdf](Lab1/Lab1_Robotics.pdf) |
| 2 | Порты ввода-вывода и условия (I/O ports and conditions) | [Lab2/Lab2_Robotics.pdf](Lab2/Lab2_Robotics.pdf) |

## Lab 1
Moves a stack of 9 parts from one table to another in a loop, using only two saved points (P3 for pickup, P2 for placement). The other positions are computed with offset vectors PX and PY (75 mm steps) and nested FOR loops.

## Lab 2
Infinite loop that checks for parts in a row of three using one saved point and a 75 mm offset. Reset starts the loop (WAIT on M_IN(2)), and Stop triggers an interrupt (DEF ACT on M_IN(3)) that ends the program. The part sensor is read on M_IN(4).
