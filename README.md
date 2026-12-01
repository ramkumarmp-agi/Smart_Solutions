# Smart Solutions

Smart Solutions is a collection of practical desktop utilities built around a simple goal:
help users complete everyday work without requiring administrator privileges.

The repository brings focused, portable, and user-centric tools together under one
place. Each solution is intended to be simple to use, independent of complex
enterprise deployment, and suitable for day-to-day local work.

## Solutions

### LOKE

**Large-scale Operational Knowledge Editor**

LOKE is a simple text editor for creating and maintaining knowledge, notes,
documentation, and operational information.

- **Status:** Available
- **Distribution:** Portable Windows executable
- **Executable:** [`LOKE/LokeTextEditor.exe`](LOKE/LokeTextEditor.exe)
- **License:** Apache License 2.0

### MEDHA

**Multi-Engine Data Hub & Access**

MEDHA is a user-centric application for accessing and working with data across
different relational database management systems (RDBMS).

- **Status:** Available
- **Distribution:** Windows setup installer
- **Version:** 0.9.0
- **Installer:** [`MEDHA/MEDHA-Setup-0.9.0.exe`](MEDHA/MEDHA-Setup-0.9.0.exe)
- **Purpose:** Connect to multiple database engines through a consistent interface
- **Target experience:** User-friendly data access without administrator-level setup
- **License:** Apache License 2.0

## Core Principles

- **User-first:** Designed for normal, non-administrator users.
- **Portable:** No unnecessary installation or system-wide configuration.
- **Simple:** Focused interfaces and workflows for everyday tasks.
- **Independent:** Each solution can be useful on its own.
- **Cross-database ready:** MEDHA is designed to support different RDBMS engines.

## Repository Structure

```text
Smart_Solutions/
|-- LOKE/
|   |-- LokeTextEditor.exe
|   `-- LICENSE
`-- MEDHA/
    |-- MEDHA-Setup-0.9.0.exe
    `-- LICENSE
```

## Getting Started

### LOKE

1. Download or clone this repository.
2. Open the `LOKE` folder.
3. Run `LokeTextEditor.exe`.

The executable is provided as a ready-to-use Windows application. It does not
require administrator privileges for normal use, although security or policy
settings on an organization-managed computer may still restrict executable files.

### MEDHA

1. Download or clone this repository.
2. Open the `MEDHA` folder.
3. Run `MEDHA-Setup-0.9.0.exe`.
4. Follow the installer prompts.

MEDHA is distributed as a Windows setup application. Configuration and database
connection instructions should be added here as features and supported engines
are documented.

## Windows Security Notice

Downloaded executable files may be flagged by Windows SmartScreen or antivirus
software. Only run files obtained from a trusted source. If SmartScreen displays a
warning, review the publisher and file details before choosing to continue.

## Contributing

Contributions are welcome. Useful contributions include:

- Bug reports and reproducible test cases
- Feature proposals
- Documentation improvements
- Portable Windows packaging improvements
- Database connector support for MEDHA
- UI and accessibility improvements

Please keep contributions focused, well-documented, and consistent with the
goal of running as a normal user without administrator privileges.

## License

LOKE and MEDHA include Apache License 2.0 license texts:

- [`LOKE/LICENSE`](LOKE/LICENSE)
- [`MEDHA/LICENSE`](MEDHA/LICENSE)

Both license files are covered by this copyright notice:
`Copyright 2026-2027 Ramkumar M P`.
