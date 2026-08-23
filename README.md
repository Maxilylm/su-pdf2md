# PDF2MD

> Drop a PDF and get clean, structured Markdown — entirely in the browser, no uploads.

**[Live demo](https://pdf2md-mlx.vercel.app)**

PDF2MD converts documents to clean Markdown without ever sending them to a server. It extracts text with PDF.js, then detects structure — headings, lists, paragraphs, and tables — and emits readable Markdown. For scanned or image-only PDFs it falls back to in-browser OCR via Tesseract.js. Everything runs client-side, so files stay private on your machine.

## Features

- Drag-and-drop conversion of PDFs to structured Markdown
- Automatic detection of headings, lists, paragraphs, and tables
- OCR fallback (Tesseract.js) for scanned or image-based PDFs
- Also handles TXT, HTML, and DOCX inputs
- Copy-to-clipboard and download of the generated Markdown
- 100% in-browser — no file ever leaves the page

## Stack

- Vanilla JS + HTML, bundled with Vite
- PDF.js (Mozilla) for PDF text extraction
- Tesseract.js for optical character recognition
- No backend and no external API — all processing is client-side

## Running locally

```bash
npm install
npm run dev
```

No environment variables are required.

---

Part of a series of 91 small web apps. [Browse them all](https://lorenzoylosada.vercel.app).
