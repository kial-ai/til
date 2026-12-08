# EDINET vs SEC: getting XBRL financial data

Both Japan (EDINET, run by the FSA) and the US (SEC EDGAR) publish company
financials as XBRL. The access patterns are very different.

## SEC EDGAR

- One JSON file per company with every reported fact:
  `https://data.sec.gov/api/xbrl/companyfacts/CIK{10-digit CIK}.json`
- Example: Applied Materials = CIK `0000006951`.
- No API key. A descriptive `User-Agent` (app name + contact) is required,
  and the fair-access limit is 10 requests per second.
- Tags come from the `us-gaap` taxonomy, e.g. `Revenues`,
  `ResearchAndDevelopmentExpense`. Companies pick different tags for the
  same idea, so map several tags to one metric.

## EDINET (API v2)

- No per-company facts endpoint. List filings **by date**, then filter:
  `https://api.edinet-fsa.go.jp/api/v2/documents.json?date=YYYY-MM-DD&type=2`
- A free API key (`Subscription-Key`) is required.
- Annual report (有価証券報告書) = `docTypeCode` `120`.
- Download one filing by `docID` from `/api/v2/documents/{docID}`:
  `type=1` XBRL zip, `type=2` PDF, `type=5` CSV (XBRL already flattened).
- Example: Tokyo Electron = EDINET code `E02652`.
- Tags: `jppfs_cor` for J-GAAP filers; IFRS filers use the `jpigp_cor` tags.

## What trips you up

| Issue | SEC | EDINET |
|---|---|---|
| Find filings | per company | per date, then filter |
| Key | none (User-Agent) | free key |
| Fiscal year | varies (AMAT ends Oct) | mostly March; some June / Dec |
| Currency | USD | JPY |
| Standards | US GAAP | J-GAAP, IFRS, some US GAAP |

To compare a Japanese and a US company, first align fiscal years and
currency, then map both taxonomies to one set of metric definitions.
