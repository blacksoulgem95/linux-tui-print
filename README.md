# linux-tui-print

Modern terminal UI (TUI) for printing PDFs on Linux via CUPS.

Built with [Textual](https://textual.textualize.io/). It lets you pick a PDF and a CUPS printer, tune print options, watch job status, and see diagnostics when a printer is unreachable.

## Features

- CUPS printer picker (auto-refresh) with status/queue info (configured queues only, with disabled/not-accepting warnings)
- PDF picker (scan folder + common locations) with filter
- Print settings: copies, page ranges, scale, color/mono, duplex (long/short edge), CUPS quality, dedicated **Cassetto (InputSlot)** and **Tipo carta (MediaType)** selectors populated from the printer driver and filtered against the device IPP `media-type-supported` / `media-source-supported` (emitting explicit IPP `media-type` / `media-source`)
- Sheet/raster estimate accounts for duplex (2 sides per physical sheet, raster counted per printed side)
- Dynamic printer options loaded from the driver (`lpoptions -l`), so printer-specific options are exposed
- Live `lp` command preview before printing
- Print safety checks:
  - estimated sheets and raster size (`pages × copies`, dpi, color) shown before printing
  - extra confirmation for very large jobs (CUPS printers cancel oversized jobs with `canceled-at-device`)
  - quality choices restricted to what the driver actually supports
  - page ranges validated against the PDF page count
  - no conflicting `Duplex`/`sides` options
- Job monitoring, cancel active job, diagnostics/log tabs (CUPS state, queue, error log tail)
- Notifications when a job completes, is canceled or fails: in-app popup and desktop notification (`notify-send`/`gdbus`)

## Requirements

- Python 3.11+
- `python-textual`
- CUPS (`lp`, `lpstat`, `lpoptions`, `cancel`, `ipptool`)
- Poppler (`pdfinfo`) for PDF info
- Optional: Avahi for mDNS printer discovery

## Install

### Arch Linux (from GitHub release / local)

Download the `.pkg.tar.zst` from [Releases](https://github.com/blacksoulgem95/linux-tui-print/releases), then:

```bash
sudo pacman -U linux-tui-print-*.pkg.tar.zst
```

Or build locally:

```bash
git clone https://github.com/blacksoulgem95/linux-tui-print.git
cd linux-tui-print
makepkg -si
```

### Debian / Ubuntu (from GitHub release)

Download the `.deb` from [Releases](https://github.com/blacksoulgem95/linux-tui-print/releases), then:

```bash
sudo apt install ./linux-tui-print_*_all.deb
```

### Manual

```bash
sudo pacman -S python python-textual cups poppler   # Arch
# or: sudo apt install python3 python3-textual cups-client poppler-utils  # Debian/Ubuntu
install -Dm755 linux-tui-print /usr/local/bin/linux-tui-print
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

## Packaging / CI

- GitHub Actions builds **Arch** (`.pkg.tar.zst`) and **Debian/Ubuntu** (`.deb`) packages on tag push and attaches them to the GitHub Release.
- `debian/` contains packaging metadata for `.deb` builds (and can be used as a base for PPA/OBS).
- AUR publish workflow exists (`.github/workflows/release-aur.yml`) but requires `AUR_SSH_PRIVATE_KEY` and an AUR account/registration.

## License

MIT
