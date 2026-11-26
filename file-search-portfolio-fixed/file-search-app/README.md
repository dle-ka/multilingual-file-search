# File Search

A lightweight, browser-based document search app. Add documents, search their extracted text, inspect surrounding context, and copy relevant passages — without uploading files to an application server.

## Features
- **Local-first processing:** files are read in your browser and are not sent to an application server.
- **Multilingual text search:** Unicode-aware, case-insensitive search across different languages and writing systems, with common Latin/Cyrillic look-alike letters folded together (for example, Latin `a` and Cyrillic `а`).
- **Two search modes:** match all query terms or any query term.
- **Context preview:** inspect neighboring text around a match.
- **Highlighted matches** and one-click copying of result passages.
- **Responsive interface** for desktop and mobile browsers.

## Supported formats

| Category | Extensions | Notes |
|---|---|---|
| Plain text and Markdown | `.txt`, `.md`, `.markdown`, `.log` | UTF-8 and UTF-16 BOM |
| Structured text and data | `.csv`, `.tsv`, `.json`, `.xml`, `.yaml`, `.yml`, `.toml`, `.ini` | Searches stored text |
| Source code | `.js`, `.ts`, `.tsx`, `.jsx`, `.py`, `.java`, `.c`, `.cpp`, `.h`, `.cs`, `.sql`, `.css` | Text-based source files |
| Web documents | `.html`, `.htm` | Searches document text |
| PDF | `.pdf` | Text-based PDFs; scanned PDFs need OCR |
| Word | `.docx` | Extracts document text |
| PowerPoint | `.pptx` | Extracts slide text |
| OpenDocument Text | `.odt` | Extracts document text |
| Rich Text Format | `.rtf` | Basic text extraction |
| Excel | `.xlsx`, `.xls`, `.xlsm` | Extracts worksheet cell values |

Legacy binary Word `.doc`, image-only PDFs, and password-protected documents are not supported.

## Multilingual search

The app does not translate documents or apply English- or Russian-specific stemming. It searches extracted text using Unicode normalization, case-insensitive matching, and a limited set of common Latin/Cyrillic homoglyph equivalences. Search is therefore language-neutral across Latin, Cyrillic, Greek, Arabic, Hebrew, and CJK scripts, provided the document parser extracts the text correctly.

For best results:
- Search for words or phrases that appear in the document.
- Put an exact phrase in quotation marks.
- Convert older text files saved in legacy encodings to UTF-8 if characters display incorrectly.
- Run OCR on scanned PDFs before adding them.

## Run locally

No build step is required.

1. Clone or download this repository.
2. Open `index.html` in a modern browser.
3. Click **Add files** or drag documents into the drop area.
4. Enter a search query.

If your browser restricts features when opening files directly from disk, run:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>.

PDF, DOCX, PPTX, ODT, and spreadsheet parsers are loaded from public CDNs when those formats are used, so an internet connection is required for those formats.

## Privacy

Document contents are processed in the browser. The app has no application backend or upload endpoint. Third-party parser libraries are fetched from CDNs for some formats. Review these dependencies and your browser environment before using sensitive documents.

## Technology
- HTML5
- CSS3
- Vanilla JavaScript
- PDF.js
- Mammoth.js
- SheetJS
- JSZip

## Limitations
- Search is text-based; it does not understand document meaning or translate between languages.
- Search quality depends on the text extracted by the relevant parser.
- Scanned PDFs require OCR.
- Complex layouts, charts, images, embedded objects, and some formatting may not be represented in extracted text.
- Legacy `.doc` files are not supported; convert them to `.docx` or PDF.
- Very large documents may use significant browser memory.

## Deploy with GitHub Pages

1. Push the project files to a public GitHub repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose the `main` branch and `/ (root)` folder.
5. Save. GitHub Pages will publish the app at `https://YOUR_USERNAME.github.io/REPOSITORY_NAME/`.

## License

Add a license file if you want to specify how others may use, modify, and distribute this project. Do not describe the project as MIT-licensed unless you include the MIT License text.
