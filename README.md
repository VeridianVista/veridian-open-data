# Veridian Vista — Open VC Data

Open datasets built from the **public record**: venture funds and open-source company
rounds, each row linked to the source it was taken from. Released under **CC BY 4.0** —
use them, with attribution.

Built and maintained by [Veridian Vista](https://vervista.com). The live, always-current
versions are the public boards:

- **Funds that closed →** https://vervista.com/vc/
- **Rounds, with the star curve either side →** https://vervista.com/signals/funded/
- **The write-ups →** https://vervista.com/research/

## Datasets

### `data/vc-funds.csv` — first & second venture funds that closed

First and second venture funds that closed capital on the record in roughly the last six
months, plus later/other closings in the same window. Where no one reported a close, it is
taken from the manager's own **SEC Form D** filing — the public, signed document — and
linked. The figure is the one the source states. A snapshot of
[vervista.com/vc](https://vervista.com/vc/); a new snapshot every two weeks, on the Wednesday a
write-up goes out on https://vervista.com/research/ (each pull is a dated snapshot).

**Snapshot: 2026-11-23 — 128 closings, 66 of them first or second funds.**

| Column | Meaning |
|---|---|
| `fund_name` | The fund as the source names it. |
| `fund_number` | `I` or `II` **only when the cited source states it**; blank otherwise (we never assert an ordinal the source does not). |
| `amount_usd` | Amount raised, in USD, as reported (converted where necessary). Blank if the source gives none. |
| `announced_on` | Date of the close as reported, `YYYY-MM-DD`. |
| `announced_precision` | `day` or `month` — how precisely the source dates it. |
| `source_host` | The host of the citation (e.g. `sec.gov`, a press outlet). |
| `source_url` | Direct link to the filing or report the row was taken from. |
| `tier` | `first_second` (a first or second fund) or `later` (a later/other closing in the same window). |
| `offering_target_usd` | For a fund still raising on its SEC Form D (sold so far under 95% of the target the filing states): that target, in USD. Blank otherwise, and blank when the filing gives no fixed target. |

**What it is not.** Not a ranking, not an endorsement, and not a claim any manager will
return a dollar. No scores, no thesis, no contact details — only facts a reader could verify
from the linked source. A closing with no citation is not listed.

## How to cite

> Veridian Vista, *Open VC Data — first & second funds*, https://vervista.com/vc/,
> snapshot 2026-11-23. CC BY 4.0.

## License

[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
You may share and adapt the data for any purpose, including commercially, with attribution to
*Veridian Vista* and a link to https://vervista.com. See [`LICENSE`](./LICENSE).

## Method & provenance

Each row's `source_url` is the primary record — a filing or a report. For how the board is
built and curated (de-SPV, de-tranche, ordinal only where stated, press de-duplicated against
filings), see the data note: https://vervista.com/research/emerging-funds-02 and the board's
own "How we built it" section at https://vervista.com/vc/.

Found an error, or want a column added? Open an issue.
