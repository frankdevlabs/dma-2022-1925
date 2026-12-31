# Transcription guide — implementing acts, decisions, guidelines, judgments

Rules for all text versions in this repo. The text must be exact, so that a later version can be compared with it.

## Which documents

| Kind | Folder | How much |
|---|---|---|
| Implementing or delegated act under the DMA, and its corrections | here | whole text |
| Report on the review | here | the main findings |
| Guidelines with the EDPB | [`../edpb/`](../edpb/) | all numbered paragraphs |
| Commission decision | [`../enforcement/`](../enforcement/) | the whole summary from the Official Journal |
| Judgment | [`../court/`](../court/) | key paragraphs and operative part |
| New case or appeal | [`../court/CJEU_pending-cases.md`](../court/CJEU_pending-cases.md) | the pleas |
| Resolution of Parliament on the DMA | [`../parliament/`](../parliament/) | all numbered paragraphs |
| Proposal that touches a DMA article | [`../proposals/`](../proposals/) | only those provisions, with the DMA article named |
| Dutch act or bill | [`../transposition-nl/`](../transposition-nl/) | the whole act, in Dutch |

The text of the DMA itself belongs in [`../adopted/`](../adopted/). Annual reports and factsheets stay as PDF or link in the
[register](../../sources/README.md).

## File names

Here: `<TYPE>-<year>-<number>_<topic>-art<NN>_final.md`, with the article of the DMA it is based on. Decisions:
`DEC-<date>_<company>-<subject>.md`. Judgments: `T-<number>-<year>_<company>.md`. In the other folders: the document number first, then a
short name.

## Making a text version

1. Get the Official Journal XHTML from Cellar: `http://publications.europa.eu/resource/celex/<CELEX>` with the headers
   `Accept: application/xhtml+xml` and `Accept-Language: eng`. No WAF. Get the PDF for `sources/implementation/` as well.
2. Run the script from the root of the repo:

   ```bash
   python3 -I .claude/skills/transcribe-council-extract/oj_extract.py <file.html> --list
   python3 -I .claude/skills/transcribe-council-extract/oj_extract.py <file.html> --articles 1-7 --recitals --annexes > /tmp/out.md
   ```

3. Add the header of the other files: title, source, status, hosted file, coverage, link to the analysis.
4. Check completeness: compare the words of the source with the words of the result; nothing may be missing or extra.
5. Run `linkcheck.py`. It must end with "0 broken".

## Texts that are not a legal act

`oj_extract.py` only reads legal acts with articles. For the other texts we used short scripts, with the same rules:

- **Decision summaries** (`5<year>DMA<case>`) and **judgments** (`6<year>TJ<number>`): the XHTML from Cellar, split on the numbered paragraphs.
  Anchors `#para-N`, `#section-N`, `#operative-part`. Leave out the names of the judges.
- **Guidelines** that exist only as PDF: `pdftotext`, then split on the paragraph numbers. Check headings by eye against the PDF.
- **Compare afterwards in both directions:** every line of the extract must be in the source, and every numbered paragraph of the source must be in
  the extract.

## Faithfulness

- Copy the text word for word, with the document's **own** numbering. **Keep errors in the source.**
- Leave out only page headers, page numbers and footnotes; say so in the header.
- A correction goes into a separate corrigenda file, not into the act.
