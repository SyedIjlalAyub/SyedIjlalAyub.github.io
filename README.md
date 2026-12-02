# syedijlalayub.github.io

Website for **Questyn**, the Android games studio of Syed Ijlal Ayub. Served by GitHub Pages from the `main` branch.

## Layout

| Path | What it is |
|---|---|
| `/` (`index.html`) | Questyn home: studio intro and a card for each game |
| `/puzzleverse/` | PuzzleVerse landing page (exact mirror of the PuzzleVerse site) |
| `/puzzleverse-privacy/` | PuzzleVerse privacy policy. **URL is registered in Play Console, never move it.** |
| `/shelf-sort/privacy.html` | Shelf Sort privacy policy (registered in Play Console) |
| `/app-ads.txt` | AdMob authorised sellers. One line per publisher ID; shared by all Questyn apps |
| `/icon.svg` | PuzzleVerse icon (kept at the root because outside sites link to it) |

The old copies of PuzzleVerse's `style.css`, `script.js`, `signup.js`, `walkthrough.*` and `android.svg` at the root are no longer used by any page and can be deleted.

## Mirror workflow (`.github/workflows/exact-mirror-puzzleverse-v2.yml`)

Written for the old layout: it syncs the PuzzleVerse source into the **root** with `rsync --delete`, which would wipe the Questyn home page and `shelf-sort/`. Keep it disabled (Actions → workflow → Disable workflow) until it is changed to sync into `puzzleverse/`.

## Local preview

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.
