# SigmaOS-pacsearch

Enhanced package search with pretty output. Inspired by Arch Linux `pacsearch` from `pacman-contrib`.

## Overview

`sigmaos-pacsearch` provides enhanced package searching with pretty, colorized output. It can search by package name, description, or files, and displays results in a user-friendly format.

## Features

- **Multiple search modes**: Search by name, description, or files
- **Pretty output**: Colorized, formatted results
- **Detailed info**: Show comprehensive package information
- **File search**: Find packages by file path
- **Repository filtering**: Search specific or all repositories

## Installation

```bash
./tools-sigmaos.sh install
```

## Commands

`sigmaos-pacsearch` — Package search tool.

- `search/info/files/update`

## What's next

- Declared next milestone: Integration with sigmaos-pm dispatcher
- Regression-watch: keep parity audits green, respond to fleet issues, and document behavior changes in `wiki/`.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector & registry
- [SigmaOS-meta](https://github.com/AaryanSinghChauhan09/SigmaOS-meta) — fleet status & agent guide
- [SigmaOS-ISO](https://github.com/AaryanSinghChauhan09/SigmaOS-ISO) — bootable images + installers
- [SigmaOS-pacman](https://github.com/AaryanSinghChauhan09/SigmaOS-pacman) — declared dependency
