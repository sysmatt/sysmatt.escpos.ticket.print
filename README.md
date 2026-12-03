# sysmatt.escpos.ticket

A command-line Python utility for printing formatted tickets to ESC/POS-compatible thermal printers. Supports logos, headers, titles, body text, images, QR codes, and barcodes — with optional TTF font rendering, landscape mode, and remote spooling.

---

## Requirements

- Linux or macOS (serial `--device` output uses `termios`, so the script doesn't start on Windows)
- Python 3.8+
- [`python-escpos`](https://github.com/python-escpos/python-escpos) 3.1 or newer (see install note below)
- python-barcode (also installed by python-escpos)
- Pillow 9.1 or newer
- NumPy

### Installing dependencies

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

If the PyPI release of `python-escpos` is outdated, install it from source after the above:

```bash
pip install pyusb qrcode pyserial python-barcode
git clone --recurse-submodules https://github.com/python-escpos/python-escpos.git
cd python-escpos && pip install .
```

---

## Usage

```
sysmatt.escpos.ticket.print [OPTIONS] TITLE
```

Body text is read from **stdin**.

### Minimal example

```bash
echo "Your order is ready." | ./sysmatt.escpos.ticket.print "Order #42"
```

### Full example

```bash
echo -e "Line 1\nLine 2\nLine 3" | ./sysmatt.escpos.ticket.print \
    --logo /path/to/logo.png \
    --header "ACME CORP" \
    --dest my-printer \
    --cut \
    --qrdata "https://example.com" \
    --trailer "Thank you!" \
    "Receipt #1234"
```

---

## Options

### General

| Flag | Default | Description |
|------|---------|-------------|
| `TITLE` | — | The ticket title (required, positional) |
| `-v`, `--verbose` | off | Increase output verbosity |
| `-D`, `--debug` | off | Enable debug output and save intermediate images to `/tmp/` |
| `--dummy` | off | Run everything except sending output to the printer |

### Printer destination

| Flag | Default | Description |
|------|---------|-------------|
| `-d`, `--dest` | `citizen-raw` | CUPS printer destination name; sent with `lp -o raw` |
| `--device` | _(none)_ | Write directly to this device instead of CUPS (e.g. `/dev/usb/lp0`, `/dev/ttyUSB0`). Serial ports are written without any LF → CR LF translation; flow control is left as configured |
| `-R`, `--remote` | _(local)_ | Remote print spooler host (`lp -h HOST`) |
| `-p`, `--profile` | _(none)_ | python-escpos printer profile name — see [Printer profiles](#printer-profiles) |
| `--list-profiles` | | List profile names with their pixel widths and exit |
| `-P`, `--pixwidth` | from `--profile`, else `576` | Printable pixel width — CT-S310: `576`, generic 58 mm: `384` |
| `--impl` | `bitImageColumn` | How images are sent: `bitImageRaster`, `graphics`, or `bitImageColumn` (anything else is an error) — see [Choosing `--impl`](#choosing---impl) |
| `--fragment-height` | `256` | Send images in slices of at most this many rows. `bitImageColumn` rounds to a multiple of 24; `graphics` is capped to fit its length field |
| `--density` | _(unset)_ | Print density (alpha; ESC/POS fn=49, not supported on all models) |

### Layout & text sizing

| Flag | Default | Description |
|------|---------|-------------|
| `-C`, `--center` | off | Centre-align a plain-text header and title (default: left). TTF-rendered ones are always centred |
| `-S`, `--size` | `1` | Body text size multiplier |
| `-T`, `--tsize` | `2` | Title text size multiplier |
| `--hsize` | `4` | Header text size multiplier |
| `-e`, `--eject` | `1` | Number of blank lines printed after the ticket to advance paper (with `0` and no `--cut`, one newline is still sent to finish the footer line) |
| `--landscape` | off | Rotate all output 90° for banner/landscape printing (alpha) |

### Logo

| Flag | Default | Description |
|------|---------|-------------|
| `-l`, `--logo` | _(none)_ | Image file to print at the top of the ticket. If it can't be read, the rest still prints and the exit code is 1 |
| `--logomax` | _(auto)_ | Resize logo so neither dimension exceeds this many pixels (it is never made wider than the paper) |

### Header & title fonts

| Flag | Default | Description |
|------|---------|-------------|
| `--header` | _(none)_ | Super-header text printed above the title |
| `--headerttf` | _(none)_ | TTF font file — renders the header as an image instead of native ESC/POS text |
| `--titlettf` | _(none)_ | TTF font file — renders the title as an image |

### Body text fonts

| Flag | Default | Description |
|------|---------|-------------|
| `--bodyttf` | _(none)_ | TTF font file — renders the entire body as an image |
| `--bodyttfwrap` | `0` | Force word-wrap at N characters when rendering body with TTF (0 = auto) |
| `-H`, `--head` | `0` | Print only the first N lines of body text (0 = no limit) |

### TTF rendering engine

| Flag | Default | Description |
|------|---------|-------------|
| `--new-text-render` | off | Use the improved `textbbox`-based TTF renderer — see [TTF font rendering](#ttf-font-rendering) |

### Images

| Flag | Default | Description |
|------|---------|-------------|
| `--image FILE` | _(none)_ | Image file to print after the body (repeatable); resized to fit and rotated per EXIF. If one can't be read, the rest still prints and the exit code is 1 |
| `--imagesep` | off | Print a separator bar before each image |
| `--imagename` | off | Print the filename below each image |
| `--autorotate` | off | Auto-rotate landscape images to maximise print size |

### Photo adjustments

Photos given with `--logo` or `--image` are adjusted before dithering, to make up for thermal printing. These settings don't affect text, separators, QR codes or barcodes. Images that are mostly black and white (fewer than 10% mid-grey pixels), such as line art and most logos, are left exactly as they are.

| Flag | Default | Description |
|------|---------|-------------|
| `--no-enhance` | off | Turn off `--autocontrast`, `--gamma` and `--sharpen` |
| `--autocontrast` | `1` | Stretch contrast, clipping this % of the darkest and lightest pixels; `0` = off. Can turn dark backgrounds solid black |
| `--gamma` | `2.2` | Lighten mid-tones to offset thermal dot spread; `1` = off, higher = lighter. Black and white are unchanged |
| `--sharpen` | `80` | Unsharp-mask strength in %; `0` = off |
| `--dither` | `floyd` | `floyd` (Floyd–Steinberg) or `atkinson` (cleaner highlights, more contrast) |

The best values depend on the printer and paper. `tools/photo-test-tickets` prints the same photo with a range of settings for comparison. With `--debug`, each dithered photo is also saved to `/tmp/`.

### QR codes & barcodes

| Flag | Default | Description |
|------|---------|-------------|
| `--qrdata DATA` | _(none)_ | Print a QR code at the bottom (repeatable) |
| `--qrsize` | `3` | QR code size, 1–16 |

Inline **CODE39 barcodes** can be embedded in body text by surrounding a word with asterisks: `*BARCODE*`. It can be anywhere on a line, with only whitespace or the line's start/end on either side. Only `A`–`Z` and `0`–`9` are valid, up to 20 characters. Anything else is printed as plain text with a warning. Long barcodes are printed with narrower bars to fit the paper. Bars are never narrower than 2 dots, as they wouldn't scan reliably. If a barcode still doesn't fit (more than 17 characters at 576 dots), its text is printed, an error is logged and the exit code is 1.

### Finishing

| Flag | Default | Description |
|------|---------|-------------|
| `-c`, `--cut` | off | Partial-cut the paper after printing |
| `-b`, `--beep` | off | Sound the printer buzzer after printing (not all printers have one) |
| `-t`, `--trailer` | _(none)_ | Small text appended after the timestamp in the ticket footer |

---

## Ticket structure

A printed ticket is laid out in this order:

```
┌─────────────────────────────┐
│  Logo (optional)            │
├─────────────────────────────┤  ← separator bar
│  Header (optional)          │
├─────────────────────────────┤  ← separator bar
│  Title                      │
├─────────────────────────────┤  ← separator bar
│  Body text (stdin)          │
│  Extra images (optional)    │
│  QR codes (optional)        │
├─────────────────────────────┤  ← separator bar
│  [timestamp] trailer        │
│                             │  ← eject lines
└─────────────────────────────┘
```

---

## Printer profiles

`--profile NAME` (e.g. `TM-T20II`, `POS-5890`) uses a python-escpos profile to set:

- **Width:** used unless `--pixwidth` is given. Profiles without a width fall back to `576`.
- **Character tables:** which code pages are used for accented text.
- **Barcodes:** profiles without hardware barcodes print them as images.
- **Font and cutter:** profiles without font B print the footer in font A; `--cut` warns if there is no cutter.

`--impl` is never changed by the profile; a warning is shown if the profile doesn't list it. An unknown profile name is an error.

---

## Choosing `--impl`

The graphics implementation flag controls how images are sent to the printer. There is no universal default — experiment with your hardware:

| Value | Works well with |
|-------|----------------|
| `bitImageRaster` | Citizen CT-S310, some EPSON models |
| `graphics` | EPSON |
| `bitImageColumn` | Generic 58 mm printers (default) |

Each job starts with a printer reset (`ESC @`), and text lines are always finished before an image is sent. An unterminated line (e.g. `printf 'hello' |`) may make `bitImageRaster` images print as junk on some Epson printers.

---

## TTF font rendering

When `--bodyttf`, `--headerttf`, or `--titlettf` are specified, text is rasterised into an image using Pillow before being sent to the printer. This allows custom fonts regardless of what the printer natively supports. The image is scaled to fit `--pixwidth`.

Use `--debug` to save intermediate render images to `/tmp/` for inspection.

### Legacy renderer (default)

Renders text onto a large scratch canvas (up to 40 megapixels), then uses `ImageChops` differencing to detect and crop the text bounding box. Word-wrap width is calculated against the scratch canvas width rather than `--pixwidth`.

### New renderer (`--new-text-render`)

Uses Pillow's `draw.textbbox()` to measure exact text dimensions before allocating the canvas, so the image is sized to fit the text from the start — no scratch canvas, no `ImageChops` autocrop. Word-wrap width is calculated against `--pixwidth` directly, which is more accurate.

---

## Known limitations

- `--landscape` is **alpha** quality and only works reliably with TTF-rendered text.
- `--density` is **alpha** and may have no effect on some printer models.
- Image output quality varies significantly by printer and `--impl` setting.
- With CUPS, a zero exit code only means `lp` accepted the job; an offline or out-of-paper printer isn't reported.

---

## License

See the original project repository for license information.
