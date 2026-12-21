# DeFi Incident Tracker — Dataset

A continuously-updated, machine-readable, **source-linked** record of DeFi
security incidents: exploits, suspicious events, protocol responses, and loss
estimates where the source stated one.

> **Published by [DeFi Safety Tools](https://defisafetytools.com/incidents/)** —
> the live tracker is always at or ahead of this copy.
> Every record carries at least one primary source URL.

## Current snapshot

- **2,342 records** (this copy refreshed 2026-12-21; data through 2026-12-20)
- Coverage window: **2026-09-10 → 2026-12-20** — a rolling window, *not* a historical archive
- Status: **353 confirmed** / **1,989 under review**
- **629** records carry a loss estimate; **all 2,342** carry ≥1 source URL
- Loss figures are estimates **as reported by the original source**, not independently audited

## Files

| File | Format | Notes |
|---|---|---|
| `incidents.json` | JSON | Full dataset (schema.org/Dataset wrapper), 16 fields per record incl. per-record `qualityFlags` — honest markers of data quality (see *Quality, honestly* below) |
| `incidents.csv` | CSV | Same records, RFC 4180 escaped, 13 columns |
| `data/incidents-sample.csv` | CSV | First 100 records — byte-identical rows to `incidents.csv`, for schema inspection and quick loads |

The JSON records also carry three fields the CSV omits: `lossBasis`, `revision`, and `sourceHeadline` — the last is optional, present when the source provided one.

## How it updates

| Channel | Cadence | Address |
|---|---|---|
| Live endpoints | continuously | [incidents.json](https://defisafetytools.com/incidents.json) · [incidents.csv](https://defisafetytools.com/incidents.csv) |
| This GitHub repo | periodically, to match the latest published snapshot (last refresh **2026-12-21**) | you are here |
| Hugging Face | weekly full re-sync | [datasets/defisafetytools/incidents](https://huggingface.co/datasets/defisafetytools/incidents) |
| Zenodo | versioned snapshots with DOI | concept DOI [10.5281/zenodo.23209336](https://doi.org/10.5281/zenodo.23209336) — always resolves to the latest version (current: [10.5281/zenodo.25362934](https://doi.org/10.5281/zenodo.25362934), [zenodo.org/records/25362934](https://zenodo.org/records/25362934)) |

For the freshest data, use the live endpoints or Hugging Face; this repo is a
versionable mirror refreshed to match.

## Field schema

| Field | In CSV | Meaning |
|---|---|---|
| `id` | ✓ | Stable record id |
| `protocol` | ✓ | Affected protocol (some rows carry a source-fed headline — flagged `protocol-may-be-headline`, not removed) |
| `sourceHeadline` | – | Headline of the primary report — optional; present when the source provided one |
| `chain` | ✓ | Blockchain (blank / "Not specified" when the source did not state one) |
| `technique` | ✓ | Attack technique where known |
| `lossUsd` | ✓ | Loss estimate in USD, or `null` when unsourced (never defaulted to 0) |
| `lossBasis` | – | How to read the USD figure: `event` (single-event loss) · `aggregate` (multiple or periodic totals) · `market` (market-cap/scale move, not a loss) · `unknown` (cannot be verified as a loss; excluded from money totals) |
| `status` | ✓ | `confirmed` / `review` / `unverified` / `resolved` — `review` means a source reports the event but loss or cause is not settled yet |
| `severity` | ✓ | Editor-assessed severity |
| `confidence` | ✓ | `0..1` — reviewer confidence in the record's *sourcing*, not in the loss figure |
| `firstSeen` | ✓ | Date the event was first observed |
| `updatedAt` | ✓ | Date the record was last revised; `null` until a revision happens |
| `summary` | ✓ | Short summary |
| `sourceUrls` | ✓ | Primary source links, ≥1 per record (`" \| "`-joined in CSV) |
| `qualityFlags` | ✓ | Objective quality markers: `protocol-empty`, `protocol-may-be-headline`, `chain-unspecified`, `loss-unknown`, `under-review` |
| `revision` | – | Number of editorial revisions this record has been through |

## Quality, honestly

Records are **not** silently cleaned. Suspect values are retained and flagged
(`qualityFlags`): a news headline scraped into `protocol` is marked, not
deleted — the dataset's value is honesty, not polish. Aggregate counts live in
the `qualityProfile` object at the top of `incidents.json`.

## License

**CC BY 4.0 (attribution required, link back to the Incident Tracker)** —
see [LICENSE](LICENSE) and
[creativecommons.org/licenses/by/4.0](https://creativecommons.org/licenses/by/4.0/).

Suggested credit line:

> "DeFi Incident Tracker", DeFi Safety Tools,
> https://defisafetytools.com/incidents/ (CC BY 4.0). Underlying facts are
> from their respective original sources.

## How to cite

> DeFi Safety Tools. "DeFi Incident Tracker" [dataset].
> https://defisafetytools.com/incidents/. CC BY 4.0 (attribution required,
> link back to the Incident Tracker). Archived snapshot: Zenodo concept DOI
> 10.5281/zenodo.23209336 (version DOI 10.5281/zenodo.25362934).

The same string is machine-readable in `incidents.json` → `citation`.

## Related datasets (same publisher)

- [DeFi Safety Tools](https://defisafetytools.com/) — DeFi safety tooling; home of this tracker
- [Guía Cripto Fácil](https://guiacriptofacil.com/) — Spanish-language crypto guides · dataset: [country-crypto-guides](https://huggingface.co/datasets/defisafetytools/country-crypto-guides)
- [RWA Crypto Watch](https://rwacryptowatch.com/) — real-world-asset tokenization watch · dataset: [rwa-directory](https://huggingface.co/datasets/defisafetytools/rwa-directory)

## Planned paid tier — the data stays free

The full dataset is and stays **free** under CC BY 4.0: live endpoints, Zenodo,
Hugging Face, and this repo all carry the same files. A planned **Annual
Update Pass** ($19 one-time) would add convenience on top — 4 quarterly
curated update packs (CSV+JSON deltas + briefing) and a `since`-filter API
call. It sells freshness and delivery, **not exclusivity**. Pricing details
and the interest list: [defisafetytools.com/incidents/](https://defisafetytools.com/incidents/).