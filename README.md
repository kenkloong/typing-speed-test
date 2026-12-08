# Typing Speed Test

A clean, single-file typing speed test that runs entirely in the browser — no build step, no dependencies, no server.

Open `index.html` and start typing. The timer begins on your first keystroke.

## Features

- **Live WPM and accuracy** — updated as you type
- **Three difficulty levels** — Easy, Medium, Hard passages
- **30 / 60 / 120 second tests** — pick your length
- **Per-character feedback** — correct, wrong, and current character highlighting
- **Personal best** — your best WPM is saved in `localStorage`
- **Quick restart** — press `Tab` or click Restart for a fresh passage

## Usage

Just open the file in any modern browser:

```bash
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

Or serve it locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## How scoring works

- **WPM** = (correct characters / 5) / minutes elapsed (standard 5-characters-per-word rule)
- **Accuracy** = correct keystrokes / total keystrokes

## License

MIT
