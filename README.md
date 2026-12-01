# Topic Notepad

A simple notepad with an expandable topic tree. Add topics and subtopics on the left, write the note for the selected topic on the right. Installs on a phone like an app and works offline.

**Open the app:** https://sudhir-dotchem.github.io/Topic-notepad/

## Features

- Topics and subtopics that expand and collapse, nested as deep as you like
- Toolbar above the note: Add subtopic, Up, Down, Outdent, Indent, Delete
- Search across topic titles and note text
- Projects: keep different sets of notes in separate project files
- Export all notes as a single Markdown file
- Works offline after the first visit
- Light and dark mode follow your device

## Install on Android

1. Open the app link above in Chrome.
2. Tap the three dots at the top right.
3. Tap **Install app** (or **Add to Home screen**).
4. Open **Topic Notepad** from your home screen.

## How your notes are stored

Your notes are not stored on any server and not inside the app. They live in a **project file** (`.json`) that you keep on your device.

- **Save** writes the project file. In browsers that support it (Chrome or Edge on a computer), the first Save asks where to save, and you can pick an existing file to replace it. Later saves update that same file. Shortcut: Ctrl+S. In browsers that do not support this, such as Chrome on Android, Save downloads the file to your Downloads folder.
- **Save as** (where supported) always asks for a file.
- **Open** loads a project file you saved earlier.
- **New project** starts an empty project.
- **Export .md** downloads all notes as one Markdown file for reading elsewhere.

Save before you close the app. Anything not saved to a file is lost when the page closes. The app shows "Unsaved changes" until you save.

## Files in this repository

| File | Purpose |
| --- | --- |
| `index.html` | The whole app |
| `manifest.webmanifest` | Lets the app be installed |
| `sw.js` | Makes the app work offline |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | App icons |

## Run it locally

Serve the folder with any static server and open it in a browser, for example:

```
python3 -m http.server 8000
```

Then visit http://localhost:8000.
