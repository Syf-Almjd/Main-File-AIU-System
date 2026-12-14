# AIU Student Admission System

A menu-driven C console program that manages student records (add, search, update, delete, list) in a dynamically allocated linked list, behind a staff login.

[![C](https://img.shields.io/badge/C-console-A8B9CC?logo=c&logoColor=black)](AIU.c)
[![Last commit](https://img.shields.io/github/last-commit/Syf-Almjd/Main-File-AIU-System)](https://github.com/Syf-Almjd/Main-File-AIU-System/commits)

> **Academic project.** Written in early 2022 as a first-year programming assignment at Albukhary International University (course code CCC1123, per the included report). It demonstrates core C concepts and is not intended for real student data.

## What it does

`AIU.c` simulates an admissions desk. After a staff login (3 attempts), the user chooses operations from a text menu. Records are held **in memory only** (they are lost when the program exits).

## Features

- **Staff login** - username/password check with up to three attempts (demo credentials are hard-coded in the source; this is an exercise, not a secure design).
- **Add student** - stores first name, last name, student ID, course and CGPA; rejects duplicate student IDs.
- **Search** - look up a student by ID.
- **Update** - edit an existing record by ID.
- **Delete** - remove a record by ID and free its node.
- **List** - print all stored students in a formatted table.

## Tech and concepts

| Area | Detail |
|---|---|
| Language | C (standard library only: `stdio.h`, `stdlib.h`, `string.h`) |
| Data structure | Singly linked list of `struct Student` nodes, new records inserted at the head |
| Memory | `malloc` / `free` per record |
| I/O | `scanf` / `printf` menu loop |

## Architecture

```mermaid
flowchart TD
    M["main()<br/>staff login, 3 attempts"] -->|"valid credentials"| S["start_system()<br/>menu loop"]
    M -->|"3 failures"| X["Exit"]
    S --> I["insert()<br/>+ check_id() duplicate guard"]
    S --> Q["search()"]
    S --> U["update()"]
    S --> D["Delete()"]
    S --> L["display()"]
    I & Q & U & D & L --> LL[("Linked list of struct Student<br/>head pointer, in memory")]
```

## Repository contents

```
AIU.c                                         # Complete program source
AIU.exe                                       # Prebuilt Windows binary (committed)
CCC1123 Project Done By SaifAlmajd.docx       # Project report
AIU System Future Implemtations and Objective.pptx   # Presentation of objectives / future work
.vscode/                                      # Editor settings
```

## Getting started

**Prerequisites:** a C compiler such as GCC or Clang.

```bash
git clone https://github.com/Syf-Almjd/Main-File-AIU-System.git
cd Main-File-AIU-System
gcc AIU.c -o aiu
./aiu
```

The program compiles with GCC on macOS and starts at the login prompt. The prebuilt `AIU.exe` targets 64-bit Windows. The demo login is in `main()` in `AIU.c`.

## Status and limitations

Archived coursework. Known limitations: no persistence, no input length checks on `scanf`, plain-text hard-coded credentials, and CGPA stored as a string.

## Author

**Saif Almajd** - [github.com/Syf-Almjd](https://github.com/Syf-Almjd)
