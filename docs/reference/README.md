# docs/reference/

## medicare-sb-index-2027.csv

Index of the 2027 Elevance Health Medicare Advantage Summary of Benefits (SB) PDFs, English versions only:
233 files covering 234 plans in 23 states (Anthem, Anthem Blue Cross, Wellpoint, Simply Healthcare, Healthy Blue),
including D-SNP and C-SNP plans.

Built on 2026-12-05 from the public shopper flow on `shop.anthem.com` (a ZIP/county search for every county),
with each plan's document page giving its SB link on `file.anthem.com/MED2027/`.

Columns: `state`, `brand`, `plan_name`, `contract_plan_id`, `plan_type`, `sb_url`, `sb_file`, `county_count`,
`counties`. One row per state and plan; the files are deduplicated by `sb_url`, so a URL can appear on more than one
row (R5941-016 is sold in IN and KY).

The PDFs themselves are not committed, in line with `data/README.md`; fetch them from `sb_url`.
Wellpoint Dual Advantage (HMO D-SNP) in WA (H8849-016-000) listed no Summary of Benefits on its plan page and is not indexed.
