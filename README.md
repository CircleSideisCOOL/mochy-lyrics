# mochy-lyrics

Imported `.ttml` lyrics index for **Mochy Smooth Lyrics (v3.5.8)**.

## Setup in Mochy Music
In Smooth Lyrics module settings:
- **Imported Lyrics URL / JSON Index:**
  `https://raw.githubusercontent.com/CircleSideisCOOL/mochy-lyrics/main/index.json`
- **Imported Lyrics (Paste TTML/LRC):** leave blank

## Adding more songs
1. Upload a `.ttml` or `.lrc` file to this repo (e.g. `my-song.ttml`).
2. Add an entry to `index.json`:
   ```json
   {
     "title": "Song Title",
     "artist": "Artist Name",
     "url": "https://raw.githubusercontent.com/CircleSideisCOOL/mochy-lyrics/main/my-song.ttml"
   }
   ```
