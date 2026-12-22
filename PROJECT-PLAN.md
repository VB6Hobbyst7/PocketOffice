# PocketOffice — Remaining Work Plan

Last updated: 2026-12-22 (v2.1.12)

## Status
Core suite (Writer, Calc, Impress, Text Editor, PDF Tools, Markdown) is feature-complete for an offline, zero-dependency browser app. Tests: 80 unit + e2e (CI). Remaining items are large, opt-in enhancements.

## Remaining items

### 1. Tracked changes (Writer) — XL
- **Goal:** record insertions/deletions with accept/reject, like Word.
- **Approach:** wrap edits in `<ins>`/`<del>` via a MutationObserver or input handler; store a change log with author + timestamp; accept/reject rewrites HTML.
- **Risks:** contenteditable mutation tracking is fragile; undo integration; export to .docx.
- **Effort:** 2-3 weeks.

### 2. Module split + bundler — XL
- **Goal:** convert monolithic JS to ES modules + Vite, keep single-file build artifact.
- **Approach:** introduce `src/` modules, Vite build producing `PocketOffice-standalone.html`; update tests to import modules; keep `lib/` vendored.
- **Risks:** breaks file:// usage if not careful; CI changes.
- **Effort:** 2-3 weeks.

### 3. OCR for scanned PDFs — L
- **Goal:** extract text from image-only PDFs offline.
- **Approach:** bundle tesseract.js + eng.traineddata (~10MB+) or lazy-load from CDN with service-worker cache; add "OCR page" button.
- **Risks:** bundle size, performance, accuracy.
- **Effort:** 1-2 weeks.

### 4. i18n expansion — L
- **Goal:** translate all UI strings; add locales beyond en/es.
- **Approach:** extract strings into locale JSON; replace literals with `I18n.t()`; community translations.
- **Effort:** 2-4 weeks (mechanical).

### 5. Data safety polish — M
- Auto-snapshot version history (named versions, roll back) — builds on snapshots.
- Encrypted backups already done; add password strength hints.

### 6. UX polish — M
- Mobile/tablet layout.
- Recent files reopen (already Text Editor; extend to Writer/Calc/Impress).
- Command palette: add recent files + more actions.

### 7. PDF Tools polish — M
- Black out (black rectangles + flatten) — done in v2.1.10. It covers an area; it does **not** remove the text under it, and the dialog says so.
- True redaction (take the text out of the file) — still open. It needs the content stream rewritten, which pdf.js/pdf-lib cannot do today; the honest way is to rasterise the page and put the picture back in.
- AcroForm filling already done; add form creation? (out of scope).

### 8. Performance — M
- Virtualize Calc grid (already chunked); benchmark 10k rows.
- Lazy-load heavy libs (already on first use).

## Recommended sequence
1. Module split + bundler (foundation) — enables safer future work.
2. i18n (mechanical, can run in parallel).
3. OCR (high user value, isolated to PDF Tools).
4. Tracked changes (largest, needs stable foundation).
5. Data safety / UX polish (incremental).

## Done (v2.1.12)
Command palette, shortcuts help, Calc find/replace/conditional formatting/arrays/pivot/charts, PDF text export/find/form fill, encrypted backups, snapshots (named), Writer comments, Impress themes, Text Editor recent files, i18n scaffold, CSP hardening, PDF black out, docs.

v2.1.10 also took `frame-ancestors` out of the CSP `<meta>` tag. It was ignored there and logged an error, which failed the end-to-end check for a clean console — and with it the v2.1.8 and v2.1.9 releases, which is why the last published release was v2.1.7.

v2.1.11 took the Windows-1252 table into the app. The unit job runs on Node 20, whose decoder for that label reads 0x80-0x9F as Latin-1, so an em dash read back as a control character and was written back as '?' — the last thing still standing between the repo and a green build.

v2.1.12 undid the cost of that: the host's decoder is asked once whether it agrees with the table, and the file is read with it whenever it does — every browser — so 10 MB reads in 28 ms instead of 1.85 s. The unit job moved to Node 22 with it, the runtime the browser checks and the release already used, and Black out gained end-to-end coverage on a turned page.

## Notes
- Keep zero-dependency runtime for the folder version; bundler only for dev/build.
- Any new feature must keep `npm test` green and the standalone build working.
