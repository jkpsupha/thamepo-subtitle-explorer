# ThamePo Subtitle Translation Explorer

A static, GitHub Pages-ready interactive explorer for an English–Traditional Chinese subtitle corpus from Episode 1 of *ThamePo: Heart That Skips a Beat*.

## Files
- `index.html` — website interface and interactive functions
- `data/corpus.json` — 774 corpus records, including preliminary annotation fields where available
- `data/stats.json` — corpus totals, per-part statistics and pilot annotation summary
- `downloads/ThamePo_EP1_GitHub_Ready_AI_Assisted_Annotation.xlsx` — Excel workbook with the corpus, codebook and annotation-status tracking

## Publish with GitHub Pages
1. Upload `index.html`, the `data` folder, the `downloads` folder and this README to the repository root.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch `main` and folder `/ (root)`, then save.

## Corpus summary
- Total entries: 774
- English source lines: 732
- Three-way comparable entries: 676
- English-source entries without an available YouTube auto-translation: 56
- Fan-subtitle entries without a matching English source line: 42
- Three-way coverage among English-source entries: 92.3%

## Annotation status and limitations
Only the first 40 entries have AI-assisted preliminary annotations. The remaining 734 entries are marked as pending annotation. The pilot labels and 1–3 quality ratings are provisional and require human verification. Pilot results are displayed separately and must not be interpreted as statistics for the full 774-entry corpus. Do not describe the pilot as completed manual human coding.

The strategy framework includes literal translation, paraphrase, omission, addition and cultural adaptation. Quality dimensions are accuracy, naturalness and tone. Strategy and quality are assessed separately. A `/` in the YouTube auto-translation field indicates that no corresponding auto-translated subtitle was available.

## AI use
ChatGPT (OpenAI) assisted with project planning, data organisation, preliminary coding of the first 40 entries, and website code drafting. The researcher remains responsible for verification, final coding decisions and interpretation. Update the declaration if the course requires a more specific format or prompt log.
