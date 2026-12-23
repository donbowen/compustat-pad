# Known issues in v2.1

The first four are errors in specific rows. The rest are limits of the method. The released files are not
patched. The technical report corrects issues 1 to 3 in its own code before it computes statistics on sales
([`common.py`](https://github.com/donbowen/PAD-from-PASYR/blob/main/paper/code/common.py)). Please [report others](https://github.com/donbowen/compustat-pad/issues).

## Errors in specific rows

### 1. General Electric appears under a duplicate gvkey (`020357`)

Compustat has two records for General Electric: `005047`, the main one, and `020357`, "GENERAL ELECTRIC CO-PRE FASB", a
second record for the same firm. When the model named General Electric as an owner, step 7 matched the name to the
duplicate. This affects 421 party-sides (74 names), all with source `LLM_OTHER`, of two kinds:

- **348 belong to the American GE** and should carry `005047`. Examples: GE Infrastructure Technology,
  GE Hybrid Technologies, Dharmacon under GE Healthcare.
- **73 belong to a different company**, Britain's General Electric Company plc (GEC, later Marconi). Examples: GEC-Marconi,
  Picker International, Plessey. We found no Compustat North America record for GEC, so they should be `NOT_LISTED`.

**Why it matters.** Transfers between GE (`005047`) and these subsidiaries look like sales. With the fix below, 143 more
transfers, covering 6,294 patents, count as within the group. The largest moved 5,523 patents to GE Infrastructure Technology in 2023
(`rf_id` 657270001).

**Fix**, on `pad_transactions_long`:

```python
ge = lg.gvkey == '020357'
uk = ge & ((lg.record_dt < '2000-01-01') | lg.pad_name.str.startswith('MARCONI'))
lg.loc[ge & ~uk, ['gvkey', 'gvkey_uo']] = '005047'
lg.loc[uk, ['status', 'gvkey', 'gvkey_uo']] = ['NOT_LISTED', '', '']
```

The date rule fits these files. It is not a general rule.

### 2. DuPont before the 2017 merger often carries Dow's gvkey (`004060`)

Dow Chemical and DuPont merged on August 31, 2017. Compustat kept Dow's old gvkey, `004060`, for the merged company and now calls it
"DUPONT DE NEMOURS INC". So for dates before the merger, `004060` is Dow Chemical, and the original DuPont (E. I. du Pont de
Nemours) is `004087`. The model saw the current name and often picked `004060` for the original DuPont.

This affects **658 party-sides (53 names)** recorded from 1980 to July 2017. Most are E. I. du Pont itself, and nearly all have source
`LLM`. That is more rows than the General Electric error.

**Why it matters.** DuPont's trades are credited to Dow. And since another 201 DuPont party-sides do carry `004087`, transfers between
DuPont and its own units can look like sales. With the fix below, 105 more transfers, covering 147 patents, count as within the group.

**Fix**, on `pad_transactions_long`:

```python
dupont = (lg.pad_name.str.contains(r'DU ?PONT|PIONEER HI|DANISCO') & ~lg.pad_name.str.contains(r'\bDOW\b')
          & (lg.gvkey == '004060') & (lg.record_dt < '2017-09-01'))
lg.loc[dupont, ['gvkey', 'gvkey_uo']] = '004087'
```

Two smaller groups are not covered by this fix, or by the report's:

- 10 party-sides of Genencor International from 2012 to 2014 carry `004060`. DuPont had owned Genencor since 2011, so they should carry `004087`.
- 58 party-sides of E. I. du Pont after June 1, 2019 carry `004060`. It went to Corteva (`077301`) in
  the spin-off on that date.

### 3. Other duplicate Compustat records

Another 415 party-sides carry a gvkey that Compustat labels "PRO FORMA" or "PRE FASB". These are usually
second records for a firm that also has a main gvkey. With issue 1, they are 0.3% of `LISTED` party-sides. The files keep them as
they are. The report maps them to the main gvkeys: see `MAIN_RECORD` in its
[`common.py`](https://github.com/donbowen/PAD-from-PASYR/blob/main/paper/code/common.py). The exception is `148709`, whose only
party is a former Black & Decker unit, not Hewlett-Packard. Apply the mapping before merging financials.

A few other companies, such as ABB and Unilever, have two gvkeys that both have financials. `SAME_GROUP` in the same file lists
13 such pairs, including some parents with a listed subsidiary.

<details><summary>The 23 gvkeys</summary>

| gvkey | Compustat name | party-sides |
| --- | --- | ---: |
| `186555` | ROVI CORP -PROFORMA | 115 |
| `023361` | ACTAVIS PLC -PRO FORMA | 47 |
| `020355` | GENERAL MOTORS CORP-PRE FASB | 44 |
| `024189` | TENNECO INC-PRE FASB | 31 |
| `179892` | NATIONAL OILWELL VC-PROFORMA | 30 |
| `024144` | HARRIS CORP -PRO FORMA | 26 |
| `020952` | ALCO STANDARD CORP-PRE FASB | 19 |
| `163116` | NATL OILWELL VARCO-PRO FORMA | 18 |
| `179120` | NEWS CORP-PROFORMA | 12 |
| `162370` | QLT INC-PRO FORMA | 11 |
| `020363` | AMERICAN BRANDS INC-PRE FASB | 11 |
| `164273` | SYMANTEC CORP-PRO FORMA | 9 |
| `187337` | ROCK-TENN CO -PRO FORMA | 7 |
| `162727` | COOPER COMPANIES-PRO FORMA | 7 |
| `024632` | FIAT SPA -ADR-PRE FASB | 6 |
| `165682` | ADOBE SYSTEMS INC-PRO FORMA | 6 |
| `148709` | HEWLETT-PACKARD-PRO FORMA | 5 |
| `020578` | FIGGIE INTL-PRE FASB | 3 |
| `020367` | DIAL CORP/AZ-PRE FASB | 2 |
| `176984` | CVS/CAREMARK CORP -PRO FORMA | 2 |
| `145439` | PANCANADIAN ENERGY-PRO FORMA | 2 |
| `017458` | LEUCADIA NATL CP -PRO FORMA | 1 |
| `179126` | ARRIS GROUP INC-PROFORMA | 1 |

</details>

### 4. Excalibur IP is not linked to Yahoo

Excalibur IP, LLC is `NOT_LISTED` in all 43 of its party-sides. In 2016 it was a subsidiary of Yahoo (`062634`), which moved 2,155 patents to it
and recorded the transfer twice (`rf_id` 383830466 and 389500592). Both recordings look like sales, and should be dropped.

## Limits

### 5. Within-group transfers are only partly identified

The rule in the README needs both sides to be `LISTED`. It cannot find transfers within private groups, or those where one side is
`UNRESOLVED` or wrong.

### 6. Some later sales are missing

The sample keeps each patent's first remaining transfer, and that choice was made before within-group transfers could be
identified. If a patent moved within a group and was later sold, the later sale is missing unless it was the first sale of some
other patent. Removing the within-group transfers first would add 9,048 recordings, about 2% of the 434,646 sales that the README's rule leaves. Their
parties have not been linked, so some may be within-group transfers too.

More generally, the sample is not a full history of resales. Another 177,046 recordings meet the other rules but contain
no patent's first sale.

### 7. Most errors in `LISTED` rows are about dates

Common cases are an acquisition placed a year early or late, a former parent kept after a sale, and an intermediate parent instead of the top one.
In an early validation round, rows within a year of a change of owner were right 84% of the time (25 rows). Take extra
care when studying trades around mergers.

### 8. A `LISTED` party may have no Compustat data in that year

For 6,232 party-sides (2.1% of `LISTED`), the transfer is dated before the gvkey's first year in Compustat's name history, or more than a year
after its last. Many are foreign firms with a US listing for only part of the period, such as NEC after 2011 and Takeda before 2020.
Drop them if you need the firm to be listed in North America at the time.

### 9. `NOT_LISTED` with source `LLM_OTHER` is the weakest `NOT_LISTED` source

It is right 88% of the time. In the errors, the owner named in `basis` was in fact a Compustat firm.

### 10. Coverage is uneven

- **Small firms.** Most firm names in one transfer (167,771), and most of those in two to four (47,995), were never put to the model,
  [to limit its cost](construction.md#6-the-model). They are `UNRESOLVED`. In an earlier labeled sample of 37 `UNRESOLVED`
  party-sides, 24 were not listed, 4 were, and 9 could not be determined.
- **2021 onward.** The DS link ends with 2020 grants, so newer firms depend on the model.
- **2025.** 40% of party-sides are `UNRESOLVED`, mostly names seen only once so far. Late recordings will also add transfers.
- **The 1980s.** The USPTO's current files omit most properties of patents granted before 1981, so sales of those
  patents are missing. PAD-from-PASYR documents this.

### 11. Formatting

- Five party names contain `|`, the separator in `pad_transactions_gvkey`. Use the long file to split names.
- `n_listed_ee` and `n_listed_or` are written as `1.0`, `2.0`, and are empty when no party is listed.
