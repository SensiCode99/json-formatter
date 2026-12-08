# { } JSON Formatter

Format, minify, and validate JSON in your browser — no uploads, no server, no sign-up.

## What it does

JSON Formatter takes raw JSON — the kind you get back from an API, a config
file, or a log line — and makes it readable, compact, or simply tells you
whether it is valid. Paste a wall of single-line JSON and get a clean,
indented document back. Paste hand-written JSON and find out immediately
whether it parses, and if it doesn't, you get the parser's own error message
instead of a silent failure.

Everything runs locally in the page. Your JSON is never sent anywhere, which
makes it safe for payloads you would not paste into a random online tool.

## Features

- **Format** — pretty-print JSON with your choice of indentation: 2 spaces,
  4 spaces, or a tab.
- **Minify** — strip all unnecessary whitespace down to a single line, ready
  to embed in a request, a config value, or a test fixture.
- **Validate** — check JSON without changing it. A valid document gets a
  green confirmation; an invalid one shows the exact parse error
  (for example, an unexpected token and its position).
- **Copy output** button copies the result to the clipboard.
- **Clear** button resets input, output, and status in one click.
- Separate input and output panes, so your original text stays untouched
  while you experiment.

## How to use

1. Paste (or type) your JSON into the **Input JSON** box.
2. Pick an indent style if you plan to format: 2 spaces, 4 spaces, or Tab.
3. Click **Format**, **Minify**, or **Validate**.
4. Read the result in the **Output** box and click **Copy output** to take
   it with you.
5. If the status line shows a red error, fix the input at the position the
   message names and run it again.

## Example

Input (single line, as it might come from an API):

```json
{"name":"SensiCode99","tools":10,"cool":true}
```

After clicking **Format** with 2-space indent:

```json
{
  "name": "SensiCode99",
  "tools": 10,
  "cool": true
}
```

Clicking **Minify** on the formatted version returns the original
single-line string exactly.

## Run it

This tool is **one self-contained `index.html` file**. There is nothing to
install and nothing to build:

- Download or clone this repo and open `index.html` in any modern browser.
- Or just double-click the file — it works from `file://` too.

It works **fully offline**, has **no dependencies**, and **no data ever
leaves your device**.

**Live demo:** https://sensicode99.github.io/json-formatter/

Project demos are also linked from the author's site:
https://sensicode99.com

## Tech note

Vanilla HTML, CSS, and JavaScript in a single file. Zero external assets —
no frameworks, no CDNs, no fonts, no trackers. Formatting and validation use
the browser's built-in `JSON.parse` / `JSON.stringify`, so the behavior
matches the JSON spec exactly.

## License

MIT — see [LICENSE](LICENSE).

Copyright (c) 2026 SensiCode99 — https://github.com/SensiCode99
