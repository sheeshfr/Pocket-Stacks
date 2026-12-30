<div align="center">

<img src="assets/brand/pocketstacks-wordmark-dark.png" alt="Pocket Stacks" width="100%" />

<p>A simple desktop companion for your <b>BOOX Picco</b> on <b>Windows &amp; Linux</b> — organize a huge library, queue up your next reads, and sync over USB in one click.</p>

<p>Vibe coded by <a href="https://github.com/sheeshfr"><b>SheeshFr</b></a></p>

</div>

---

## Features

- **A huge library, neatly organized** — Keep as many books as you want on your computer, sorted automatically by **Fiction genre** (Sci-Fi, Fantasy, Horror, Poetry, and more) or **Dewey Decimal section** for Nonfiction, plus your own custom stacks.
- **Selective Transfer Queue** — Don't dump your whole library onto your Picco at once. Queue up just the 3 or 4 books you actually want to read next, finish them, then swap them out for the next batch.
- **Automatic `.opub` conversion & `480×800` optimization** — Drop in EPUB, Markdown, TXT, or RTF files and Pocket Stacks automatically converts them to `.opub`, formats them for the Picco's `480×800` E-Ink screen, and sets each book's cover automatically.
- **Built-in Art Studio** — Missing a cover or want a custom sleep screen? Drop or paste an image into the **Art Studio**, crop and frame it, and tune it to look sharp on monochrome E-Ink.
- **One-click device sync** — Plug in your Picco over USB and sync your queued books, covers, sleep images, fonts, and reading settings with a single click.
- **Reading stats & finished books** — Keeps track of how many hours you've spent reading, your daily streak, and a running log of every book you've finished.

---

## Screenshots

<p align="center">
  <img src="assets/preview_library.png" width="48%" alt="Pocket Stacks Library" />
  &nbsp;
  <img src="assets/preview_detail.png" width="48%" alt="Pocket Stacks Book Detail" />
</p>

---

## Download & Install

### Windows
Download the latest `PocketShelf-v*-win-x64.zip` from [Releases](https://github.com/sheeshfr/Pocket-Stacks/releases/latest), unzip it anywhere, and run **`PocketShelf.exe`** — no extra setup needed.

### Linux
One-line install:
```bash
curl -fsSL https://github.com/sheeshfr/Pocket-Stacks/releases/latest/download/install-linux.sh | bash
```
Or download `PocketShelf-v*-linux-x64.tar.gz` from [Releases](https://github.com/sheeshfr/Pocket-Stacks/releases/latest), extract it, and double-click **`Install Pocket Shelf.desktop`** (or run `./install.sh`). Your library is preserved across updates.

---

## Building from Source

Requires the **.NET 8 SDK**.

```bash
# Windows
dotnet publish src/PocketShelf.csproj -c Release -r win-x64 --self-contained false -o app
app\PocketShelf.exe --self-test

# Linux
dotnet publish src/PocketShelf.csproj -c Release -r linux-x64 --self-contained false -o app-linux
./launch_linux.sh --self-test

# Build self-contained release packages for Windows & Linux
python3 tools/build_release.py
```

---

## License

Licensed under **GNU GPL v3.0** — see [LICENSE](LICENSE).
