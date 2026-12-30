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

## Auto Word-Sync Lyrics Maker (Demucs + stable-ts)
Convert line-synced `.lrc`/`.ttml` (or plain `.txt`) lyrics into Apple Music-style **word-synced `.ttml`** using vocal separation + Whisper forced alignment on a free Colab T4 GPU:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/CircleSideisCOOL/mochy-lyrics/blob/main/auto_word_sync.ipynb)

1. Open the notebook and switch to **Runtime → Change runtime type → T4 GPU**.
2. Upload your audio file (`.mp3`, `.wav`, `.m4a`, `.flac`, etc.).
3. Upload or paste your line-synced `.lrc`/`.ttml` (or plain `.txt`) lyrics.
4. Run all cells — it isolates vocals with **Demucs**, aligns every word with **`stable-ts`**, applies Mochy's 5 ms zero-overlap timing guard, and auto-downloads `<song>.ttml` ready to import into **Mochy Lyrics Hub**.

