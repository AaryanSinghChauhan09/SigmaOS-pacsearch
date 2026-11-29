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

## Usage

```bash
# Basic search
sigmaos-pacsearch firefox

# Detailed information
sigmaos-pacsearch --info firefox

# Search descriptions
sigmaos-pacsearch --desc "web browser"

# Search files
sigmaos-pacsearch --files /usr/bin/python

# Search all repositories with color
sigmaos-pacsearch --all --color chromium
```

## Options

| Option | Description |
|--------|-------------|
| `-i, --info` | Show detailed package information |
| `-d, --desc` | Search in package descriptions |
| `-f, --files` | Search in package files |
| `-a, --all` | Search in all repositories |
| `-c, --color` | Colorize output |
| `-n, --no-color` | Disable color output |
| `-v, --verbose` | Verbose output |
| `-h, --help` | Show this help |

## See Also

- [SigmaOS-pacman](https://github.com/AaryanSinghChauhan09/SigmaOS-pacman) - Pacman wrapper
- [SigmaOS-pkg-solver](https://github.com/AaryanSinghChauhan09/SigmaOS-pkg-solver) - Package solver
- [SigmaOS-pacman-contrib](https://github.com/AaryanSinghChauhan09/SigmaOS-pacman-contrib) - pacman-contrib utilities
