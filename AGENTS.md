# AGENTS.md — Title Cover Page Generator (TPG)

## Project Overview
**Title Cover Page Generator** is a single-file static web application for generating, previewing, and printing legal/property document cover pages (Sale Deed, Partnership Deed, etc.).
- **Repository:** `https://github.com/kkwebworld/Title-Cover-Page-Generator.git` (branch: `main`)
- **Primary File:** `index.html` (all HTML, CSS, and JavaScript live in this single file)
- **Tech Stack:** Vanilla HTML/JS, Tailwind CSS (CDN), Lucide Icons (CDN), Google Fonts, browser `window.print()` for PDF/printing. No build step, package manager, or backend is required.

## Running & Verifying
- Open `index.html` directly in any modern browser (`file://` or local HTTP server).
- **Smoke Test (Windows / Edge headless):**
  ```powershell
  & 'C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe' --headless --disable-gpu --dump-dom 'file:///path/to/index.html' | Select-String -Pattern 'printArea'
  ```

## Architecture of `index.html`
1. **Styles & Print Rules (`<style>`):**
   - `@page` & `@media print`: Strips parent layout geometry (`display: contents !important`) so `#printArea` prints cleanly at exact paper dimensions (`A4`, `Legal`, `Letter`, etc.) in Portrait or Landscape.
   - `#previewViewport`: Uses `max-height: calc(100vh - 120px)`, `overflow-y: auto`, and `overscroll-behavior: contain` so scrolling stops at top/bottom without dragging the outer page.
   - `.logo-bounded-box` & `.logo-shape-*`: Uses `overflow: visible` and `object-fit: contain` with dynamic CSS variables (`--logo-max-h`, `--logo-max-w`) so logos never clip.
   - `.frame-*`: Outer border frame styles.
2. **Left Panel (Form & Design Controls):**
   - **Design Controls:** 12 Document Themes (`#layoutThemeSelect`), 8 Outer Frame Styles (`#frameStyleSelect`), Google Fonts (`#fontFamilySelect`), Accent/Text/Background colors, Page Size & Orientation.
   - **Language & Indic Transliteration:** Supports English, Gujarati, Hindi, Marathi, Tamil, Telugu, Kannada, Bengali, and Punjabi (`i18n` dictionary + online/offline transliteration).
   - **1. Firm Header Information:** Firm Logo upload with auto-fit aspect ratio detection, height slider (`30px`–`150px`), presets (`Compact`, `Default`, `Large`, `XL`), Display Frame (`Natural`, `Rounded`, `Circle`, `Card`), Firm Name, Office Address.
   - **2. Document Numbers & Execution Date:** Document No. (`#deedNoInput`), Date (`#dateInput`), and Date Format (`#dateFormatSelect` supporting `long`, `dd-mm-yyyy`, `dd/mm/yyyy`, `dd.mm.yyyy`, `dd-mmm-yyyy`, `dd mmm yyyy`, `dd mmmm yyyy`, `yyyy-mm-dd`, `mm/dd/yyyy`).
   - **3. Property Description**, **4. Parties Involved** (dynamically switches between Seller/Purchaser and Partners/Signing Authority for `PARTNERSHIP DEED`), and **5. Remarks / Note**.
3. **Right Panel (Live Preview):**
   - Sticky on desktop (`lg:sticky lg:top-[68px] lg:self-start`) so it stays visible while scrolling the left form.
   - Zoom controls (`Fit`, `100%`, `75%`, `50%`) managed by `setPreviewZoom()` and `updatePreviewScale()`.
4. **State & Persistence:**
   - Global `state` object synced via `syncInputsToState()`, `initForm()`, `resetDefaults()`, `exportData()` (JSON download), and `importData()` (JSON upload).
   - Whenever adding new fields to `state`, update: initial `state`, `resetDefaults()`, `initForm()`, and `importData()` if special UI sync is needed.

## Important Implementation Rules
- **`whitespace-pre-line` Elements:** Never place literal newlines or indentation between an opening tag with `whitespace-pre-line` and `${...}` (e.g., `${remarks}`, `${propDesc}`, `${firmAddress}`), or the browser will render extra blank lines above/below the text.
- **Blank Document Number:** When `deedNo` is empty, always render a clean blank writing space of at least 15 digits (`deedNoBlank` / `min-w-[15ch]`) with no dash (`—`) so users can handwrite the deed number on printed PDFs.
- **Firm Logo:** Never wrap `${logoHtml}` in fixed small `overflow-hidden` boxes; use `shrink-0` and `object-fit: contain`.
- **Remark Alignment:** In Theme 1 (`layout-original-diagonal`), keep both the Remarks label cell (`col-span-4`) and content cell (`col-span-8`) vertically centered (`flex items-center`). In Themes 2–12, keep remarks centered (`flex items-center justify-center text-center`).
