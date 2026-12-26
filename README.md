# Folio

A personal ebook library and reader. Your books stand on a wooden shelf, and reading feels like holding a paper book.

**Open Folio:** https://saifurrahmanantor.github.io/folio/

## What it does

- A shelf you swipe along, with folders, search, sorting, and spine or cover view.
- Reads your own PDF, EPUB and text files.
- A catalogue of free classics: 151 chosen books on eight shelves, and search across about 72,000 Project Gutenberg titles.
- Page turns that bend, zoom, and paper, sepia and night pages.
- Pen, pencil, highlighters and eraser, with lines, curves, arrows, boxes, ovals and triangles.
- Flags, coloured marks and notes.
- English and Bangla.

## Your books and privacy

Books, notes and drawings are kept in your browser (IndexedDB). There is no account and no server. The page contacts another site only to fetch a catalogue book you tap, from the public GITenberg copy of Project Gutenberg on GitHub, or when you choose Look up, which opens Wiktionary.

Clearing site data erases your library. Use Settings, Save a backup.

## Copyright

Project Gutenberg books are free of copyright in the United States. Rules differ in other countries, so check yours.

## Code

| File | Job |
|---|---|
| store.js | Storage, language, icons, ZIP |
| parse.js | Reading PDF, EPUB and text files |
| shelf.js | The room and the shelf |
| catalogue.js, catalogue.json, titles.txt | The catalogue |
| reader.js | Layout and page turning |
| ink.js | Touch, drawing and marks |
| ui.js | Menus, settings, backup |

There is no build step. To run it on your computer, serve the folder, for example with `python3 -m http.server`.

## Credits

PDF.js by Mozilla (Apache License 2.0). Fonts under the SIL Open Font License: Literata, Figtree, Instrument Serif, Hind Siliguri, Noto Serif Bengali. Texts from Project Gutenberg.
