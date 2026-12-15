# Address Book Management System in C

A menu-driven command-line application for maintaining contact records using C.

## Features

- Create, search, edit and delete contacts.
- List all stored contacts.
- Validate contact details and prevent duplicate entries.
- Load contacts from a text file at startup and save them on exit.

## Implementation

The project uses structures to represent contacts and the address book. Its functionality is separated across C source and header files, with file handling used for persistence.

## Tech Stack

- Language: C
- Compiler: GCC
- Concepts: structures, pointers, arrays, strings, modular programming, input validation and file handling.

## Build

Run from the repository root:

```bash
gcc -std=c11 -Wall -Wextra -Wpedantic main.c contact.c file.c populate.c -o address_book
```

## Run

Linux / macOS / WSL:

```bash
./address_book
```

Windows (MinGW):

```powershell
.address_book.exe
```

The application reads and writes `contacts.txt` in the current working directory. Keep this file writable when running the program.

## Project Structure

```text
.
├── main.c          # Menu and program entry point
├── contact.c       # Contact operations and validation
├── contact.h       # Contact and address-book declarations
├── file.c          # Loading and saving contact records
├── file.h          # File-handling declarations
├── populate.c      # Address-book initialization helpers
├── populate.h
├── contacts.txt    # Sample/persistent contact data
└── README.md
```

## Notes

- The repository's `contacts.txt` is a sample data file. Replace it with your own local test data when experimenting.
- Executables and object files are generated locally and should not be committed.

## Author

Prajjwal Madhav Aware — [GitHub](https://github.com/PrajjwalAware)
