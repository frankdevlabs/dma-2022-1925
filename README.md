# Digital Markets Act (DMA) Tracker — File 2020/0374 (COD)

A personal, open tracker for the EU **Digital Markets Act**, adopted as [Regulation (EU) 2022/1925](http://data.europa.eu/eli/reg/2022/1925/oj). It sets rules
for a small group of very large digital companies, the gatekeepers: on personal data, app stores, search, default settings, interoperability and
cloud services. The tracker follows who is designated, how the rules are explained and enforced, and how the act fits with the GDPR.

> **Built from the [EU legislative-tracker template](https://github.com/frankdevlabs/eu-legislative-tracker-template).**
> The file this repo follows is set once in [`tracker.yaml`](tracker.yaml). The act is adopted, so the pages follow the
> **post-adoption profile** in the [reporting standard](docs/reporting-standard.md): who applies the law, not who negotiated it.

> **Scope.** This repo tracks **one file only: `2020/0374 (COD)`** — Commission proposal **COM(2020) 842 final** of 2020-12-15, now
> Regulation (EU) 2022/1925 — its application, and changes to it by other acts.
> It is **not** the Digital Services Act (`2020/0361`), the EU Kids Act (`2026/0286`), the Digital Fairness Act (`2026/0356`), the digital
> omnibus (`2025/0360`), the Data Act or general competition law. Of other files only the provisions that touch a DMA article are followed here.
> See [`tracker.yaml`](tracker.yaml) (`file_id` vs `keep_apart`).

**Current status (high level):** The DMA is **in force and not amended**. The Commission has imposed **four fines, together EUR 1.59 billion**, on
Apple, Meta and twice Google, the last two on **23 July 2026**. **Amazon Web Services and Microsoft Azure** are the first cloud services under
the act, since **8 December 2026**. The guidelines on the DMA and the GDPR are still a draft. Snapshot: **[`STATUS.md`](STATUS.md)**.

---

## How this repo is organised

The repo deliberately separates three layers so that links stay stable over time:

| Layer | Folder | What it is | Mutable? |
|---|---|---|---|
| **Primary sources** | [`sources/`](sources/) | Register of every official document, with links to authoritative copies | append-only |
| **Operative-text extracts** | [`extracts/`](extracts/) | Plain text: [`adopted/`](extracts/adopted/) is the text in force, [`implementation/`](extracts/implementation/) the implementing regulation and the review, [`edpb/`](extracts/edpb/) the draft guidelines with the EDPB, [`enforcement/`](extracts/enforcement/) decisions of the Commission, [`court/`](extracts/court/) court cases, [`parliament/`](extracts/parliament/) the resolution, [`prior-law/`](extracts/prior-law/) the P2B Regulation and the GDPR, [`proposals/`](extracts/proposals/) pending files, [`transposition-nl/`](extracts/transposition-nl/) the Netherlands | versioned |
| **Analysis** | [`docs/`](docs/) | The human-readable analysis that links *to* the layers above | living |

### Navigation

- **[`STATUS.md`](STATUS.md)** — where the file stands right now (one screen).
- **[`TIMELINE.md`](TIMELINE.md)** — full chronology, every entry linked to a source.
- **[`docs/summary.md`](docs/summary.md)** — the plain-language summary, with [what the articles say](docs/summary.md#obligations).
- **[`docs/gdpr-interplay.md`](docs/gdpr-interplay.md)** — what the draft guidelines say about the GDPR and the DMA, per article.
- **[`docs/enforcement.md`](docs/enforcement.md)** — gatekeepers, fines, open investigations and court cases.
- **[`docs/pipeline.md`](docs/pipeline.md)** — implementing rules, guidelines, reports and planned steps.
- **[`docs/provisions/`](docs/provisions/)** — one page per subject.
- **[`docs/what-changed.md`](docs/what-changed.md)** — the rules before the DMA against the DMA, and what other proposals would add.
- **[`docs/netherlands.md`](docs/netherlands.md)** — the Dutch act, the ACM and Dutch positions.
- **[`docs/fault-lines.md`](docs/fault-lines.md)** — what is contested now, by whom and why it matters.
- **[`docs/stakeholders.md`](docs/stakeholders.md)** — positions of parties outside the institutions.
- **[`docs/institutional-positions.md`](docs/institutional-positions.md)** — who applies the act, and the pending files that touch it.
- **[`docs/instruments/related-instruments.md`](docs/instruments/related-instruments.md)** — amended and related law.
- **[`docs/reporting-standard.md`](docs/reporting-standard.md)** — how the status pages are written.
- **[`sources/README.md`](sources/README.md)** — the document register.
- **Dutch memo** (private; needs access) — [Memo DMA: stand van zaken 31 december 2026](https://claude.ai/artifact/WiRjAiVgmnpCZmvhkZQt9b)

---

## Linking conventions

1. **Relative links only.** Never link to `github.com/...` absolute URLs inside the repo — relative
   paths survive renames, forks and a move to a private mirror.
2. **Deep-link into extracts, not PDFs.** GitHub's PDF viewer does not support reliable
   `#page=` anchors, so to point at a specific article use the markdown extract's heading anchor,
   e.g. `extracts/adopted/REG-2022-1925_obligations-art5-7.md#article-5-2`.
3. **Source PDFs are committed in `sources/`.** The register also records the authoritative URL of each document. See
   [`NOTICE`](NOTICE) §2. The markdown extracts in [`extracts/`](extracts/) are the *linkable* working copies — link
   `extracts/...md#anchor`, not `sources/...pdf#page`.

## Naming convention for documents

`<INSTITUTIONAL-ID>_<short-description>_<ISO-date>.<ext>` — the stable document number first,
ISO date last, so chronological sort always works
(e.g. `REG-2022-1925_dma_2022-09-14`).

## Contributing / adding a document

Open an issue using [`.github/ISSUE_TEMPLATE/new-document.md`](.github/ISSUE_TEMPLATE/new-document.md),
or run the `register-document` skill: it adds the entry to [`data/documents.yaml`](data/documents.yaml)
and regenerates the register row in [`sources/README.md`](sources/README.md). A draft or final implementing measure also gets a text
version; see the [guide](extracts/implementation/_TRANSCRIPTION_GUIDE.md).

---

## Reusing this template for another EU file

This repo was made from the [EU legislative-tracker template](https://github.com/frankdevlabs/eu-legislative-tracker-template).
To track a different file: *Use this template* → fill `tracker.yaml` → run `python3 bootstrap.py` →
follow the template's `SETUP.md`.

## Disclaimer & licence

This is a **personal project** published in a personal capacity. It is **not legal advice** and does
**not** represent the views of any employer. See **[`DISCLAIMER.md`](DISCLAIMER.md)**.

- Original analysis and commentary in this repo: licensed under **CC BY 4.0** — see [`LICENSE`](LICENSE).
- EU documents and third-party works are **not** covered by that licence — see [`NOTICE`](NOTICE).
