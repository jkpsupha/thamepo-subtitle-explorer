# ThamePo Subtitle Translation Explorer

A static, GitHub Pages-ready prototype for the English–Traditional Chinese subtitle corpus.

## Files
- `index.html` — website interface and interactive functions
- `data/corpus.json` — 774 corpus records exported from the Excel main sheet
- `data/stats.json` — corpus totals and per-part statistics

## Run locally
Open `index.html` in a browser. If your browser blocks local JSON loading, run a local server from this folder:
```bash
python3 -m http.server 8000
```
Then visit `http://localhost:8000`.

## Publish with GitHub Pages
1. Create a GitHub repository (for example, `thamepo-subtitle-explorer`).
2. Upload `index.html`, the `data` folder, and this README to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for GitHub Pages to publish the site.

## Data notes
The website preserves the source spreadsheet's entry-level fields. In the YouTube auto-translation field, `/` is displayed as unavailable. Empty cells remain empty.
Current corpus summary: 774 entries; 732 with English source text; 676 with all three subtitle versions; 56 English-source entries without an available YouTube auto-translation; 42 fan-subtitle entries without a matching English source line. Coverage is 676 / 732 = 92.3%.

Translation strategy categories are presented as a proposed codebook framework only. Strategy frequencies and quality ratings are not fabricated or displayed because full annotation has not yet been completed.

Before submission, update the AI declaration to match the exact course requirements and the tools actually used.
