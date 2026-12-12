<div align="center">

<img src="../../assets/icons/asup.pdf.svg" width="80" alt="">

# PDF

**Read, annotate, fill, sign and edit PDF files in aSup, and let your agents do the same.**

`asup.pdf` · Linux and Windows (x86_64) · ≈ 9 MB · an add-on of [aSup](../../README.md)

</div>

<p align="center"><img src="../../assets/screenshots/asup.pdf.webp" alt="PDF: an exported report with an Approved stamp and its comment" width="900"></p>

## What it adds

- **A fast PDF view**: sharp pages at any zoom, search and a night mode.
- **Pages**: reorder, rotate, delete, extract and merge, pictures included.
- **Annotations**: pen, highlighter, text, rectangles, arrows, pictures and signatures; forms filled in place.
- **Editing**: change the text and the pictures of a page; add watermarks, headers, footers and page numbers; edit bookmarks, links and page labels; create and edit form fields.
- **OCR** of scanned pages, in pure Rust, for Latin-script languages (English, French, Spanish, Italian, German, Portuguese and more).
- **Digital signatures** (PAdES) with your `.p12` or `.pfx` certificate (or a personal one made for you), and a check of existing signatures.
- **Redaction, passwords, flattening and compression.**
- **Comparison** of two PDFs, page by page and word by word.
- **Export** of pages to Word, Excel or PowerPoint, or to pictures.

## For your agents

The `asup_pdf` server holds 24 tools, from `pdf_info` and `pdf_render` to `pdf_fill`, `pdf_annotate`, `pdf_sign`, `pdf_ocr`, `pdf_redact`, `pdf_compare` and `pdf_edit_text`. They also work outside aSup: `asup-pdf mcp` serves them to any MCP client.

## Install

The aSup installer adds it with every other add-on. Otherwise, open the **Extensions** view in aSup
and click **Install** on it. It is installed once for the whole PC, and each profile turns it on or
off.

## Good to know

- Pure Rust (hayro, pdf-writer): no C library, nothing else to install.
- Without it, the PDF view is hidden and a PDF opens in a web tab (with the Web add-on).
