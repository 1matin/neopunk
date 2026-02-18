# NEOPUNK

Neopunk is an offline-first, command-line smolnet browser and feed reader for Gemini, Gopher, Spartan and the Web.

It is a maintained fork of Offpunk, originally created by Ploum and based on AV-98 by Solderpunk.

Maintainer: Matin Mohammadi [matin@disroot.org](mailto:matin@disroot.org)

---

## What Is Neopunk?

Neopunk follows a simple rule:

> Sync once. Browse anytime. Stay offline.

Fetch content on your schedule (daily, weekly, monthly), then read and organize it without network access, tracking, or distractions.

This fork tracks upstream closely, improves daily usability, clarifies the user experience, aligns more strictly with the Unix philosophy, and favors minimal, maintainable design.

---

## Core Principles

Neopunk works offline by default. It stores everything as plain text. It avoids databases entirely. It encourages scripting and composition with other Unix tools. It keeps behavior predictable and transparent.

Your cache stays readable and editable. You can inspect it directly. You can modify it manually. Other tools can reuse it without special adapters.

---

## Quick Start

Clone and run:

```
git clone <repo>
cd neopunk
./offpunk.py
```

or:

```
python3 offpunk.py
```

Inside the program, start the tutorial, list available commands, or inspect a specific command:

```
tutorial
help
help <command>
```

---

## Features

Browse HTTPS, Gemini, Gopher, and Spartan entirely from your keyboard. Read cached content offline without reconnecting. Subscribe to RSS and Atom feeds and track updates. Render HTML into clean, readable text. Navigate persistently using the tour system. Manage complex bookmark lists directly from the interface. Assign external handlers per MIME type. Redirect domains to privacy-friendly frontends. Build caches non-interactively with --sync. Use standalone tools like netcache, ansicat, and openk to inspect or render content outside the main interface.

---

## Installation & Dependencies

Neopunk runs on Python 3 and requires only minimal strict dependencies.

Install optional enhancements with:

```
pip install -r requirements.txt
```

Or install distribution packages as described in ubuntu_dependencies.txt.

Run the following inside Neopunk to detect missing optional components:

```
version
```

---

## Cache

Neopunk stores its cache in:

```
~/.cache/offpunk/
```

It writes plain .gmi and .html files. It avoids any database layer. It allows safe manual deletion. It lets you inspect and modify files directly.

Access or build the cache manually with:

```
netcache -h
```

---

## Configuration

Create an optional RC file named:

```
offpunkrc
```

Place it in:

```
$XDG_CONFIG_HOME/offpunk/
~/.config/offpunk/
~/.offpunk/
```

Write one command per line exactly as you would type it interactively. Neopunk executes those commands at startup.

---

## Development

This fork improves usability without adding bloat. It removes unnecessary dependencies where possible. It keeps behavior explicit and transparent. It tracks upstream changes carefully and integrates them responsibly.

---

## Testing

Install development requirements with:

```
pip install -r requirements-dev.txt
```

Run the test suite with:

```
pytest
```

