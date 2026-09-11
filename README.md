# EmoRes — Interspeech 2026 demo

A complete static academic project website for **Word-level Emotional Intensity Control in TTS via Emotion Residual Vectors**.

## Deploy on GitHub Pages

1. Unzip the download. Copy the **contents of `DEMO/`** to your repository root, so `index.html` is at the root. Include `samples/`, `style.css`, `script.js`, `paper.pdf`, `favicon.svg`, and the hidden `.nojekyll` file. Do not upload the ZIP itself as your website.
2. Commit the files to `main`.
3. Open the repository's **Settings → Pages**.
4. Select **Deploy from a branch**, then **main** and **/(root)**. Save.
5. Wait for the Pages deployment to succeed, then open the URL shown in Pages settings. Check the paper link and play a sample.

For the repository named in the paper, the intended URL is `https://jjhh0210.github.io/EmoRes-tts-demo/`. This package has not been published to that repository.

Alternative: place the same contents in `docs/` and select `main` / `/docs`. Relative links support either publishing location and repository subpaths. No build step, package installation, API, external font service, or server backend is needed.

Official deployment reference: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Preview locally

Open `index.html` directly, or run `python3 -m http.server 8000` from inside `DEMO/` and visit `http://localhost:8000`.

## What changed

- A navy-and-blue academic identity with a clear paper title, author/affiliation mapping, corresponding-author note, full abstract, and bundled paper link.
- Sticky section navigation, numbered sections, clearer type hierarchy, restrained borders and spacing.
- The original dense tables become responsive audio cards grouped by sentence and emotion. Each emotion can be expanded independently to compare recordings.
- Word targets are repeated in context and highlighted. The HED-TTS / proposed-method example gets a dedicated two-column comparison.
- Native audio controls with descriptive accessible names, lazy audio loading, automatic pause when another sample starts, and playback stopping when its group is collapsed.
- Mobile stacking, keyboard focus indicators, a skip link, reduced-motion support, and audio-load error feedback.

## Files and preservation

`index.html` contains all paper content and all 62 audio elements, even with JavaScript disabled. `style.css` supplies the design. `script.js` only enhances playback behavior. The original `samples/` directory, filenames and WAV bytes are preserved unchanged. The supplied PDF is included unchanged as `paper.pdf`. macOS metadata files were omitted.

The 62 mappings retain the original source order: 40 utterance samples, 20 single-word samples, and 2 comparison samples. The labels and emotion mapping follow the original page, including “Surprise.” No unprovided word-level alpha values, external code repository, DOI, or paper results were invented.

## Design references

These public research pages informed the organization; their code, styles, text and assets were not copied:

- F5-TTS (2024): https://swivid.github.io/F5-TTS/ — concise abstract, content navigation, and grouped controllability demonstrations.
- StyleTTS 2 (2023): https://styletts2.github.io/ — experiment-oriented listening sections and baseline comparison organization.
- MaskGCT (ICLR 2025): https://maskgct.github.io/ — clear author/affiliation block and task-specific audio sections.

## Validation

- All 62 audio source paths match the original HTML in order; all referenced local assets and section anchors resolve.
- Every WAV file is byte-identical to the original and has a RIFF/WAVE container.
- JavaScript syntax validated; site responds over HTTP under a repository-style subdirectory.
- Browser visual inspection at desktop and 390px mobile widths; mobile layout has no page-wide horizontal overflow.
- Two word-level samples successfully played in the browser; starting the second paused the first.
- All audio was preserved; no claim is made that every recording was manually listened to or that all browser engines were tested.

## Editing

Edit paper text and sample labels in `index.html`; change design tokens at the beginning of `style.css`. When adding samples, use relative paths and unique descriptive `aria-label` values. Keep asset filename capitalization exact for GitHub Pages.
