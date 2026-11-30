## README

## HACKATHON - Attendance Eligibility & Debar Alert System in C

A lightweight, terminal-based attendance utility written in standard C. It stores student details, calculates attendance percentages, compares each student against a

user-defined eligibility criterion, and generates ELIGIBLE or DEBARRED alerts.

## Table of Contents

- Features

- Project Structure

- Architecture and Data Structures

- Attendance Calculation & Eligibility Logic

- Compilation and Setup

- Program Workflow / Input

- Sample Output

## Features

- Custom Eligibility Criteria: Enter the minimum attendance percentage required for examination eligibility.

- Student Records: Stores roll number, name, total classes, attended classes, and calculated attendance.

- Automatic Percentage Calculation: Computes attendance for every student using attended / total × 100.

- Eligibility Status: Marks students meeting the criterion as ELIGIBLE and students below it as DEBARRED.

- Input Validation: Rejects invalid student count and impossible attendance values.

- Formatted Report: Displays a table of all students followed by individual notifications.

attendance-debar-system/

`-- Attendance_README.pptx

## Project Structure

|-- main.c

|-- README.md


## Core Program Flow

- Read the eligibility attendance criterion (for example, 75%).

- Read the number of students and validate that it is between 1 and 100.

- For each student, accept roll number, name, total classes, and attended classes.

- Validate attendance values before performing the calculation.

- Calculate each student-s attendance percentage.

- Print the attendance report and determine ELIGIBLE / DEBARRED status.

- Print an individual notification for every student.

## Attendance Calculation & Eligibility Logic

Attendance percentage is calculated using:

```
attendance = ((float) attendedClasses / totalClasses) * 100.0f;
```

## Decision rule:

```
if (attendance >= criteria)
ELIGIBLE
else
DEBARRED
```

## Compilation and Setup

## Prerequisites

- A standard C compiler such as GCC, Clang, or MinGW.

## Build and Run

```
\# Compile
gcc -Wall -Wextra -std=c99 main.c -o attendance_system
# Run on Linux / macOS
./attendance_system
# Run on Windows
Program Input attendance_system.exe
```

- Eligibility attendance criteria (example: 75)

- Number of students

HACKATHON | Attendance Eligibility & Debar Alert System

- For each student: roll number, single-word name, total classes conducted, and classes attended


## Sample Output

```
=== Attendance Eligibility & Debar Alert System ===
Criteria for exam eligibility: 75.00%
Roll Name Total Attended Percent Status
101 Jatin 100 82 82.00% ELIGIBLE
102 Aman 100 63 63.00% DEBARRED
--- Individual Notifications ---
Roll 101 (Jatin): Eligible for examination. Attendance = 82.00%.
Roll 102 (Aman): DEBAR ALERT - Not eligible for examination. Attendance = 63.00%.
```

## Input Validation

- The number of students must be greater than 0 and no more than 100.

- Total classes must be greater than 0.

- Attended classes cannot be negative.

- Attended classes cannot be greater than total classes.

- If invalid attendance data is entered, the program displays an error and terminates.

## Planned Improvements

- Allow full student names containing spaces.

- Store student attendance records in a file and load them on the next run.

- Add subject-wise attendance tracking.

- Generate shortage warnings before a student reaches the debar threshold.

- Export reports to CSV / PDF and add charts in a future GUI or web version.

- Add safer input handling for non-numeric entries.

## License

This project may be distributed as an open-source educational / hackathon project. If publishing publicly, add the license file that your team chooses (for example, MIT License).
