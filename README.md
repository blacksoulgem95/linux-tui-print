# linux-tui-print

Modern terminal UI (TUI) for printing PDFs on Linux via CUPS.

Built with [Textual](https://textual.textualize.io/). It lets you pick a PDF and a CUPS printer, tune print options, watch job status, and see diagnostics when a printer is unreachable.

## Features

- CUPS printer picker (auto-refresh) with status/queue info
- PDF picker (scan folder + common locations) with filter
- Print settings: copies, page ranges, scale, color/mono, duplex, CUPS quality
- Dynamic printer options loaded from the driver (`lpoptions -l`), so printer-specific options are exposed
- Live `lp` command preview before printing
- Job monitoring, cancel active job, diagnostics/log tabs (CUPS state, queue, error log tail)

## Requirements

- Python 3.11+
- `python-textual`
- CUPS (`lp`, `lpstat`, `lpoptions`, `cancel`, `ipptool`)
- Poppler (`pdfinfo`) for PDF info
- Optional: Avahi for mDNS printer discovery

## Install (Arch Linux / AUR)

```bash
# with an AUR helper
yay -S linux-tui-print
```

Manual:

```bash
sudo pacman -S python python-textual cups poppler
install -Dm755 linux-tui-print /usr/bin/linux-tui-print
```

## Usage

```bash
linux-tui-print                 # open the TUI
linux-tui-print ~/file.pdf      # open with a PDF preselected
linux-tui-print --help
```

Keys: `p` print, `r` refresh, `q` quit.

## Notes

- The app sends the PDF to CUPS (`lp`). Make sure the selected printer is reachable (`lpstat -p <printer>`).
- It reads CUPS options from the local system; available options depend on the printer driver.

## License

MIT
