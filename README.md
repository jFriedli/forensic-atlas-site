# ForensicAtlas: published site

This repository holds the built static site of ForensicAtlas, served at <https://jfriedli.com/labs/forensic-atlas/>. ForensicAtlas is a research overview of digital evidence and forensics in published Swiss criminal decisions. Each commit is one approved release, built by the project's operator tooling. Do not edit the files by hand.

- `data/release.sqlite` is the approved dataset the site queries in the browser:
  - judgment metadata, German research summaries, approved claims and short original-language excerpts
  - no full judgment texts, review records or official statistics
  - `data/release.json` pins its SHA-256
- Query pages run in your browser with SQLite WebAssembly. The site sets no cookies and sends no queries anywhere.
- Corrections and removal requests: use the contact details on <https://jfriedli.com/>.

## Licences

See `NOTICE`. The software is Apache-2.0. Project editorial material (summaries, taxonomy and claims) is CC BY 4.0. Decisions and excerpts are credited to the originating courts and to OpenCaseLaw.
