<p align="center">
  <img src="assets/banner.svg" alt="Billfold: drag-and-drop invoice maker" width="100%">
</p>

<p align="center">
  <a href="https://Iftakhan.github.io/billfold/"><b>Live demo</b></a> ·
  <a href="#features">Features</a> ·
  <a href="#run-it-locally">Run locally</a> ·
  <a href="#roadmap">Roadmap</a>
</p>

<p align="center">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-C6F432?labelColor=0E0F12">
  <img alt="No build step" src="https://img.shields.io/badge/build-none-C6F432?labelColor=0E0F12">
  <img alt="Single file" src="https://img.shields.io/badge/app-one%20HTML%20file-C6F432?labelColor=0E0F12">
  <img alt="Data stays local" src="https://img.shields.io/badge/data-stays%20in%20your%20browser-C6F432?labelColor=0E0F12">
</p>

# Billfold

Billfold is a browser-based document builder for freelancers and small teams. Drag blocks onto an A4 page, pick a template, and download a PDF. There is no account, no server and no build step. The whole app is one `index.html`.

## Features

- **Drag and drop editor.** Add blocks from a library (header, bill to, line items, totals, payment details, notes, signature, image or QR, divider, footer) and reorder them by dragging. Selected blocks also have move, duplicate and delete buttons.
- **Live maths.** Quantity, rate, discount, tax and currency (USD, EUR, GBP, BDT, INR and more) update totals as you type.
- **Document types.** Invoice, Estimate, Quote, Proforma, Receipt, Credit note or a custom title. Labels follow the type, so "Due" becomes "Valid until" on an estimate. One click converts an estimate or quote into an invoice.
- **13 templates.** Classic, Modern Indigo, Minimal Mono, Swiss Grid, Freelancer, Agency, Studio Serif, Consultant, Bold Lime, Sunset, Eco Green, Slate Statement and Midnight.
- **Full spacing controls.** Compact, Comfortable and Roomy presets, plus separate sliders for page margins (top and bottom), the gap between sections, padding inside sections, text size and line spacing. Any single block can have its own margin and padding too.
- **Wages invoices.** A Wages document type and a ready-made internal wages example (one department billing its parent company), with one line per employee and multi-line details.
- **One-page PDFs.** Documents that run slightly over an A4 page are scaled to fit on one page (you can switch this off in the Document tab).
- **Rename any heading, right on the page.** Click Billed to, From, Due, column names, Subtotal, Total, the title and more, then type. The Document tab lists them all too.
- **Fonts and colours.** Eight font families, brand and highlight colours, and a switch to apply the font to the whole page or headings only.
- **Logo upload.** Drag in a PNG, JPG or SVG (up to 2 MB), set its size, and show or hide the company name beside it.
- **PDF export with searchable text.** The page is rendered to A4 and an invisible text layer is added so the text can be selected and searched.
- **Saved clients and history.** Keep a client list, save documents to history, and duplicate any past document as a new one with the next number.
- **Email helper.** To, Cc and Bcc with chips, a pre-filled subject and message, and an "Open in email app" button.

## Privacy

Everything is stored in your browser's local storage: your draft, saved clients and history. Nothing is uploaded anywhere. Clearing your browser data removes it.

## Run it locally

No install needed.

```bash
git clone https://github.com/Iftakhan/billfold.git
cd billfold
# open index.html in your browser, or serve the folder:
python3 -m http.server 8000
```

## Deploy

This repo includes a GitHub Actions workflow that publishes the site to GitHub Pages on every push to `main`.

1. In your repository, open **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Push to `main`. The live URL appears in the workflow run and under **Settings → Pages**.

## How it works

- **Rendering.** The page is plain HTML and CSS built from your data. Each block has a small render function, and the right panel edits the same data.
- **PDF.** [html2canvas](https://html2canvas.hertzen.com/) captures the page and [jsPDF](https://github.com/parallax/jsPDF) builds an A4 PDF. An invisible text layer is positioned over the image so the text stays searchable.
- **Libraries** load from a CDN, so a connection is needed for PDF export and fonts.

## Limitations

- The PDF text layer uses a standard font for searching, so it can look slightly different when copied. Characters outside basic Latin may not copy correctly.
- Email cannot attach the PDF for you. Download the PDF first, then attach it in your email app.
- There are no accounts or cloud sync. Data lives in one browser on one device.

## Roadmap

- [ ] Send email directly with the PDF attached
- [ ] Import and export your data as a file
- [ ] Recurring documents
- [ ] Payment links and QR codes
- [ ] More languages and right-to-left support

## License

[MIT](LICENSE)
