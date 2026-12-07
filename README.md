# G&W Ebook Reader — v1.0.0



Standalone Retro-Go SD homebrew e-book reader for the Game & Watch.
Author: **dadagm**

<img src="./cover-final-704x384.png" width="320" height="240">


- Version: `v1.0.0` (single source of truth: `CORE_VERSION` in the Makefile)
- 320×240 interface, 8 background styles
- Reads **TXT** (UTF-8) and **EPUB** from `/books`
- Bilingual UI (English / Simplified Chinese)
- One pixel face everywhere: 12 px CJK + 6 px ASCII, so the book, the library
  titles and every dialog look the same

## Features

**Library**

- Scans `/books` at launch and lists up to 128 books, 5 rows on screen
- Each row shows the title (cut short with `...` when it does not fit), the
  format and the file size, and **how far you have read** it, on the right
- Favourites are pinned to the top with a star and keep their order
- A opens a book's action sheet: continue reading, add / remove favourite,
  delete the book (with confirmation), close
- GAME opens the menu, TIME switches background style, B asks before quitting

**Reader**

- No header: text fills the screen, with the clock and battery in the top-right
  corner and the reading progress in the bottom-right one
- Three type sizes (1 = small, 2 = medium, 3 = large); the page count is
  recalculated when the size changes, and the position is preserved
- Reading position is stored per book, so switching books resumes each one
  where it was left
- Long books track progress in 0.1 % steps
- A next page, B asks whether to leave the book, TIME switches style,
  GAME opens the menu; left/right/up/down also turn pages

**Menus**

- App menu (GAME): language, background style, type size, close
- Footer shows `by dadagm   v1.0.0` / `作者:达达gm  版本:1.0.0`
- Leave confirmations follow the same look as the music and video players:
  A confirms, B cancels

## SD layout

```text
SD:/books/novel.txt           UTF-8 plain text
SD:/books/book.epub           EPUB 2 / EPUB 3
SD:/books/.pins               favourites (written automatically)
SD:/books/.prog2              reading positions (written automatically)
SD:/books/<name>.cache        EPUB text cache (written on first open)
SD:/books/<name>.meta         cache stamp for the file above
SD:/roms/homebrew/EbookReader.bin
```

## Controls

| Screen | Button | Action |
|---|---|---|
| Library | Up / Down | Move the cursor |
| Library | A | Open the action sheet |
| Library | GAME | App menu |
| Library | TIME | Next background style |
| Library | B | Ask to quit back to the launcher |
| Reading | A | Next page |
| Reading | B | Ask to leave the book |
| Reading | GAME | App menu |
| Reading | TIME | Next background style |
| Reading | Left / Up, Right / Down | Previous / next page |
| Any | PAUSE/SET | Retro-Go system menu |

## Formats

- **TXT** must be UTF-8 (BOM optional). Other encodings are not converted; the
  reader shows a `not UTF-8 text` hint instead of silently garbling the page.
- **EPUB** is flattened to plain text the first time it is opened and cached
  next to the book, so later opens are instant. Cover art and inline images are
  not displayed — only the text.
- A single chapter that expands past the internal buffer is skipped; books
  split into normal chapters open fine.

## Notes

- Books are scanned at launch. Add or remove files, then restart the app.
- Background styles: paper, white, night, green, slate, sepia, mint, purple.
  The choice is stored in app settings together with the language and type size.
- The clock reads `--:--` if the RTC has no time set.
- Characters outside the built-in 8836-glyph subset (GB2312 plus Big5 level 1)
  render as `?`.
