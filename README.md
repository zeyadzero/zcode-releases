[English](README.md) · [العربية](README.ar.md)

# Z Code

A native DevOps IDE for Linux, built with Python, PyQt5 and QScintilla.

One window holds the editor, the file tree, a real terminal, and more than 50 tool tabs for the work
around the code: containers, servers, databases, logs, secrets, diagrams and documents.
It runs on the desktop, it does not need a browser, and nothing leaves the machine unless
you ask it to.

![Z Code main window](docs/screenshots/erd-from-sql.png)

## What it does

Write SQL in a text tab and get an entity diagram with relations. Open a folder and get a
digest of it. Edit a `.env` file with the secrets masked. Run a `dotnet build`, a `docker
compose up` or an SSH command without leaving the window. The point is one place for the
work, with the tool already open when you need it.

## Features

**Editing**

- Code editor with syntax highlighting, multiple tabs, find and replace.
- `Ctrl+P` finds a file by name; `Ctrl+Shift+P` runs any command in the program.
- Outline of the symbols in the current file, diff view, shell trace.

**Terminal**

- A terminal inside the window, plus the ability to open an external one.
- The shell is selectable, and any shell that runs in a terminal can be added.

**Containers and servers**

- Docker, Compose, Kubernetes, Docker build.
- SSH and SFTP with a host list, tunnels and transfers.
- Servers, cloud, server features, web servers, IaC, remote workspaces.
- Network, ports, monitor, metrics, Linux panel, logs.

**Data**

- SQL databases and MongoDB: browse the tree, run queries, build queries, explain plans.
- JSON and YAML converter, JSON graph, ERD from text, sample data, schema migration.

**Diagrams and documents**

- Mermaid, Z Draw, charts, net lab, ERD canvas, repo architecture.
- Notes vault with links and a board, canvas, PDF as code (write Markdown, build the PDF),
  repo digest.

**Daily work**

- `.env` editor with masked values, package manager, security scan, crypto tools.
- Cron, runbooks that run step by step, TODO list, snippets, toolbox, quick commands.
- AI and ML tabs, a browser tab, JWT, API client.

**Plugins**

- A built-in catalogue installs a plugin and its tab appears without a restart.

## Screenshots

| | |
|---|---|
| ![ERD from SQL](docs/screenshots/erd-from-sql.png) | ![PDF as code](docs/screenshots/pdf-as-code.png) |
| SQL text becomes a diagram with its relations | Markdown becomes a PDF, built in the window |
| ![.env editor](docs/screenshots/env-editor.png) | ![Notes vault](docs/screenshots/notes-vault.png) |
| `.env` with sensitive values masked | A notes library with search and links |

**Docker commands**

![Docker commands](docs/screenshots/docker-commands.png)

The Commands tab with the Docker filter on: 116 commands, each with its exact command line and a
Copy button, and a terminal one click away to run it.

## Requirements

- Linux. The package is built and tested on Debian and Ubuntu (Linux Mint included).
- Python 3.8 or newer, PyQt5, QScintilla, Qt WebEngine, PyYAML, cryptography,
  prompt-toolkit, and the usual command line tools (`openssl`, `openssh-client`, `ping`).
  The `.deb` declares all of them, so `apt` installs them with the program.

## Install

Download `z-code_3.92.53_all.deb` and its checksum from the releases page, then:

```
sha256sum -c SHA256SUMS
sudo apt install ./z-code_3.92.53_all.deb
```

Start it from the applications menu, or type:

```
z-code
```

To remove it: `sudo apt remove z-code`.

## Run from source

```
sudo apt install python3-pyqt5 python3-pyqt5.qsci python3-pyqt5.qtsvg python3-pyqt5.qtwebengine
PYTHONPATH=src python3 -m zcode.main
```

## Build

```
bash build_deb.sh     # Debian, Ubuntu, Mint
bash build_rpm.sh     # RPM
```

`build-install.sh` does both steps in one go: it checks the tools, builds the package into
`dist/` and installs it.

## Links

- Source: https://github.com/zeyadzero/zcode
- Releases: https://github.com/zeyadzero/zcode-releases

## License

MIT. See [LICENSE](LICENSE).

Copyright (c) 2026 Zeyad Hossam-Eldeen Mahmoud.
