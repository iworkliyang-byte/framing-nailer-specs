# Framing nailer specs (from Nailer Lab)

A row-for-row dump of the framing nail gun filter table published on **[Nailer Lab](https://nailerlab.com/)**.

Nailer Lab is an English-language framing-nailer comparison site operated by **ORBITLY LLC**. This dataset is the compiled table, not a field test and not a substitute for a manufacturer’s manual.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](LICENSE).

Please credit **Nailer Lab (https://nailerlab.com/)**, operated by ORBITLY LLC, and link back to that page as the source of the compilation.

## What’s in the CSV

File: [`framing-nailer-specs.csv`](framing-nailer-specs.csv)

15 models, captured from the live homepage on **2026-12-06 (America/Los_Angeles)**. Columns match the on-page table (model, angle, power, nail length, nails, bare-tool estimate, notes) plus source fields for each row.

| Field | Meaning |
|---|---|
| `brand`, `model` | As named on the homepage |
| `angle_degrees` | 21 or 30 (homepage 30° covers the usual 30–34° paper-tape family) |
| `power` | Cordless, Fuel-cell, or Pneumatic |
| `nail_length`, `nail_length_min_in`, `nail_length_max_in` | Length range from the table |
| `nails_collation` | Collation / head style as written on the page |
| `bare_tool_estimate_usd_low` / `_high` | Homepage “Bare tool” band |
| `estimate_month`, `price_disclaimer` | December 2026 estimates — **not live prices**, not checked against a retailer |
| `notes` | The short model note on the homepage |
| `nailerlab_guide_url` | On-site guide linked from that row |
| `related_nailerlab_pages` | A deeper comparison page, when one exists |
| `compiled_from` | Always `https://nailerlab.com/` |
| `official_source_urls` | Manufacturer product page and/or manual, when known |
| `official_source_notes` | What those URLs support, and where we found them |
| `official_source_status` | `cited_on_live_nailerlab_page`, `recorded_in_nailerlab_research_notes`, or `not_recorded` |
| `captured_at` | Date the homepage was read |

## How sources are marked

- **Every row** is compiled from the live homepage: [https://nailerlab.com/](https://nailerlab.com/).
- **DeWalt DCN920 / DCN930** and **Milwaukee 2744-20 / 2745-20**: official product pages and manuals are linked or named on the live comparison pages ([DCN920 vs DCN930](https://nailerlab.com/dcn920-vs-dcn930), [2744 vs 2745](https://nailerlab.com/2744-vs-2745)). Those URLs were re-checked on the live pages on 2026-12-06.
- **Some other models**: an official URL was recorded in Nailer Lab’s research notes when the homepage row was written, but it is **not** an href on the homepage table. Those rows are marked `recorded_in_nailerlab_research_notes`. We did not re-fetch those manufacturer pages for this release.
- **Rows marked `not_recorded`**: no official product-page URL is on the live homepage row, and none was in the research notes. The CSV still repeats the homepage values; it does not invent a manufacturer link.

If a manufacturer page and a manual disagree, Nailer Lab’s comparison pages say which figure they kept (for Milwaukee magazine counts, the operator’s manual wins). This CSV does not add new adjudication.

## What this is not

- Not live prices, not a buying recommendation, not a star rating.
- Not a claim that ORBITLY LLC or the site owner field-tested every tool.
- Not legal or building-code advice. Check local rules before you buy clipped-head nails.

## Related Nailer Lab pages

- Filter table (source of this file): https://nailerlab.com/
- Cordless guide: https://nailerlab.com/cordless-framing-nailer
- Pneumatic guide: https://nailerlab.com/pneumatic-framing-nailer
- 21° vs 30°: https://nailerlab.com/21-vs-30-degree
- Nail sizes: https://nailerlab.com/framing-nail-sizes
- DeWalt DCN920 vs DCN930: https://nailerlab.com/dcn920-vs-dcn930
- Milwaukee 2744 vs 2745: https://nailerlab.com/2744-vs-2745

## Contact

Questions or corrections: [contact@nailerlab.com](mailto:contact@nailerlab.com)
