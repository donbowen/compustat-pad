# compustat-pad: patent assignments linked to Compustat firms

Donald E. Bowen III (Lehigh University) and William Mann (Emory University)

We link buyers and sellers in **496,805 U.S. patent transfers from 1980 through 2025** to Compustat firms.
The USPTO's Patent Assignment Dataset (PAD) identifies parties by name. We add the Compustat identifier
(`gvkey`) for each party or its majority owner when we can identify one.

Ownership can change between signing and recording. We use the **USPTO recording date** (`record_dt`).
For example, if a public firm acquires a private company between those dates, we link the
acquired company to the new parent.

**Download the data (release v2.1, zipped CSV)**

| file | one row per | rows | download |
| --- | --- | ---: | --- |
| `pad_transactions_gvkey` | recorded transfer, with the gvkeys on each side. **Most users want this one.** | 496,805 | [14 MB](https://github.com/donbowen/compustat-pad/releases/download/v2.1/pad_transactions_gvkey.csv.zip) |
| `pad_transactions_long` | transfer, side and party name | 1,209,398 | [25 MB](https://github.com/donbowen/compustat-pad/releases/download/v2.1/pad_transactions_long.csv.zip) |
| `pad_name_gvkey_map` | party name and date window: the link itself | 619,549 | [15 MB](https://github.com/donbowen/compustat-pad/releases/download/v2.1/pad_name_gvkey_map.csv.zip) |

All files are on the [v2.1 release page](https://github.com/donbowen/compustat-pad/releases/tag/v2.1). Checksums are in [`SHA256SUMS.txt`](SHA256SUMS.txt).

If you use these data, please cite the [technical report (PDF)](https://github.com/donbowen/PAD-from-PASYR/blob/main/paper/main.pdf).
[Copy the citation or BibTeX](#citation).

For patent numbers, addresses, and conveyance types, use the [PAD tables](https://github.com/donbowen/PAD-from-PASYR#download-pad)
through April 9, 2026. Join the transaction or long file to PAD on `rf_id`, using the same data type in both files.
A single transfer can cover multiple patents.

## Before you use it

1. **Read gvkeys as text.** They have leading zeros (`006066` is IBM).
2. **`UNRESOLVED` does not mean unlisted.** We could not determine whether the party had a Compustat link. Do not recode it to
   `NOT_LISTED`. Counts of listed firms' trades are therefore lower bounds.
3. **The files include transfers within corporate groups.** The example identifies 62,159 such transfers.
   It can miss transfers within private groups or where ownership is unresolved. The code is [below](#using-the-files).
4. **The sample focuses on first sales.** We keep a transfer only if it is the first qualifying transfer for at least one patent.
   This excludes 177,046 otherwise eligible recordings involving only resales. See [known issue 6](docs/known_issues.md#6-some-later-sales-are-missing) for how the order of the filters affects coverage.
5. **Read the [known issues](docs/known_issues.md).** Some firms appear under two gvkeys. The two largest cases:
   - DuPont before the 2017 merger often carries `004060`, which was then Dow Chemical, instead of `004087`.
   - Subsidiaries of General Electric often carry `020357`, a duplicate Compustat record, instead of `005047`.

## How the link was built

We construct the link in ten steps. [`docs/construction.md`](docs/construction.md) gives the rules and thresholds.

1. **Find the patent sales.** We start from every recorded assignment in PAD. We remove
   licenses, inventor-to-employer assignments, transfers recorded on the grant date, single-patent first
   transfers to the firm named on the patent, and transfers between parties with nearly the same name. We
   keep a transfer if it is the first remaining one for at least one utility patent granted since 1976.
2. **Clean the names.** We standardize legal forms, punctuation and common words, so that spelling
   variants of one name share a key (`entity_id`). There is no fuzzy grouping.
3. **Set aside people and institutions.** Personal names, universities, hospitals and government
   bodies are marked `NOT_LISTED`, unless a later step links them to a firm.
4. **Start from an existing patent-to-firm link.** [Dyèvre and Seager](https://github.com/arnauddyevre/compustat-patents)
   link patents to gvkeys. If a name received patents at grant, their gvkeys are candidates. We accept
   one only if the name is compatible with their own label for that firm.
5. **Date each candidate firm.** From Compustat and SDC we take the firm's years of coverage, its
   deletion date and reason, its IPO date, and its acquisitions and spin-offs.
6. **Ask a language model who owned the party, and when.** The model (Claude Sonnet 5.5, or Haiku 5.5 for
   smaller parties) sees the party's spellings, address and transfers by year, and up to seven candidate firms
   with their timelines. For each period it picks a candidate, names another listed firm, or answers
   "not listed" or "cannot tell". We asked about 34,646 cleaned names: all firms with five or more transfers,
   and those with two to four where there was a candidate or a conflict to settle. To keep the cost down, we did
   not ask about the other small names ([details](docs/construction.md#6-the-model)). The prompts are in
   [`docs/prompts.md`](docs/prompts.md).
7. **Match other firms the model named to gvkeys,** by exact cleaned name, or else by a second
   question that offers similar Compustat names and "none".
8. **Assemble the windows.** Later evidence overrides earlier evidence, and changes of owner move to the
   recorded deal date where there is one. A low-confidence answer can cancel a link but never create one.
9. **Validate the links and exclude low-precision sources.** We checked about 100 party-sides from each source.
   Links from sources that were right less than about 85% of the time were reset to `UNRESOLVED`, with the
   proposed gvkey kept in `basis`.
10. **Merge the windows onto the transfers** by name and recording date.

## How accurate is it?

Weighted by how often each source is used, about **95.7% of `LISTED`** and **99.3% of
`NOT_LISTED`** party-sides are correct as of the recording date. The right firm in the wrong year counts as an
error. A *party-side* is one party on one side of one transfer.

The checks were made by AI agents with web search (Claude models), working from a written brief and
without seeing the source. They were not made by people, and the labelers may share blind spots with the
models that built the link. All 988 labels, the brief and the scores are in
[`validation/`](validation/).

| status | share of party-sides |
| --- | ---: |
| `LISTED` | 24.2% |
| `NOT_LISTED` | 45.6% |
| `UNRESOLVED` | 30.2% |

Of the 496,805 transfers, 34.3% have a listed buyer, 23.9% a listed seller, and 17.1% both. Coverage
is lowest in the 1980s (49% `UNRESOLVED`) and in 2025 (40%).

## Using the files

**Python**

```python
import pandas as pd
tx = pd.read_csv('pad_transactions_gvkey.csv.zip', dtype=str)

# Drop transfers within a corporate group: a buyer and a seller share a gvkey or an ultimate owner
def overlap(a, b):
    return pd.Series([bool(set(x.split('|')) & set(y.split('|')))
                      for x, y in zip(a.fillna(''), b.fillna(''))])

both = tx.gvkey_ee.notna() & tx.gvkey_or.notna()
within = both & (overlap(tx.gvkey_ee, tx.gvkey_or) | overlap(tx.gvkey_uo_ee, tx.gvkey_uo_or))
sales = tx[~within]          # 434,646 estimated sales
```

**Why the technical report has 434,126 sales, not 434,646.** The code above uses the gvkeys as released. The report first
gives each firm a single gvkey, because the link sometimes uses two for the same company
([known issues 1–3](docs/known_issues.md)), and it treats 13 pairs of related gvkeys as one group. That
identifies 520 more transfers as within a group. To reproduce the report's count, use `sales_link()` and `within_group()` in its
[`common.py`](https://github.com/donbowen/PAD-from-PASYR/blob/main/paper/code/common.py).

**Stata**

```stata
unzipfile pad_transactions_gvkey.csv.zip, replace
import delimited using pad_transactions_gvkey.csv, stringcols(_all) varnames(1) ///
    bindquote(strict) maxquotedrows(unlimited) encoding("utf-8") clear
gen date = daily(record_dt, "YMD")
format date %td
destring n_ee n_listed_ee n_or n_listed_or, replace
```

**Other PAD transactions.** To link security interests, for example, merge them to `pad_name_gvkey_map`
on `pad_name`, and keep the row where `lo_date <= date <= hi_date`. The map covers only names that appear in the 496,805
transfers, and only between its window dates.

## Variables

### `pad_transactions_gvkey`

If a side has several parties, their values are joined with `|`.

| variable | description |
| --- | --- |
| `rf_id` | Transfer ID: PAD's reel and frame number. Merges to every PAD table. |
| `record_dt` | Date recorded at the USPTO, used as the transfer date. Signing is often months earlier; see `exec_dt` in PAD's `assignor` table. |
| `ee_names`, `or_names` | Names of the assignees (`ee`, buyers) and the assignors (`or`, sellers). |
| `gvkey_ee`, `gvkey_or` | Distinct gvkeys of the `LISTED` parties on that side. Empty if none. |
| `gvkey_uo_ee`, `gvkey_uo_or` | The same for their ultimate owners. |
| `n_ee`, `n_or` | Number of names on that side. |
| `n_listed_ee`, `n_listed_or` | How many of them are `LISTED`. Empty, not 0, if none. |

An empty gvkey here can mean `NOT_LISTED` or `UNRESOLVED`. The long file tells them apart.

### `pad_transactions_long`

| variable | description |
| --- | --- |
| `rf_id`, `record_dt` | As above. |
| `side` | `ee` (assignee, buyer) or `or` (assignor, seller). |
| `pad_name` | The party's name exactly as in PAD. |
| `status`, `gvkey`, `gvkey_uo`, `source` | From the map row whose window contains `record_dt`. |

### `pad_name_gvkey_map`

The windows of one name never overlap.

| variable | description |
| --- | --- |
| `pad_name` | The party's name exactly as in PAD (`ee_name` or `or_name`). |
| `entity_id` | Cleaned name shared by spelling variants. It is not a firm identifier: two `entity_id`s can have the same gvkey. |
| `status` | `LISTED`: the party was a Compustat firm, or one owned more than 50% of it. `NOT_LISTED`: neither. `UNRESOLVED`: not decided. |
| `gvkey` | The Compustat firm that the party was, or that owned it. Filled only if `LISTED`. |
| `gvkey_uo` | Ultimate owner, if that firm was itself majority-owned by another Compustat firm. Otherwise equal to `gvkey` (99.6% of `LISTED` rows). |
| `lo_date`, `hi_date` | The window, inclusive. It runs from the first to the last evidence for the name, so it can start before 1980. |
| `source` | What decided the row. See the next table. |
| `basis` | One-line reason: the model's explanation (cut to 200 characters) or the name of the rule. |
| `n_patents` | Patents behind a Dyèvre–Seager link. Otherwise empty. |
| `n_transactions` | Party-sides that fall in the window. Can be 0. |
| `confidence` | The model's own rating (`high`, `medium`, `low`). Empty for rules. |
| `entity_class` | `firm`, `individual` or `institution`, guessed from the name alone. |

"Compustat" means Compustat North America. A company listed only on a foreign exchange counts as `NOT_LISTED`.

### Values of `source`

"DS" is the Dyèvre–Seager link. Precision is the share judged right, with the number judged in parentheses.

| status | `source` | what decided it | share of party-sides | precision |
| --- | --- | --- | ---: | ---: |
| `LISTED` | `LLM_CONFIRMED` | The model picked the firm that the DS link gives. | 15.4% | 99.0% (101) |
| | `LLM_OTHER` | The model named a listed owner outside the candidates. | 4.5% | 88.5% (104) |
| | `LLM` | The model picked a candidate that the DS link does not give. | 4.3% | 91.3% (103) |
| | `HAIKU_CONFIRMED` | The smaller model confirmed the DS link. | <0.1% | 98.1% (105) |
| `NOT_LISTED` | `CLASS_RULE` | Personal name or institution, with no accepted link. | 33.8% | 100% (108) |
| | `LLM` | The model found no listed owner. | 9.1% | 99.0% (105) |
| | `LLM_OTHER` | The model named an owner that we did not find in Compustat. | 1.7% | 87.7% (106) |
| | `HAIKU` | The smaller model found no listed owner. | 1.1% | 97.1% (103) |
| `UNRESOLVED` | `NONE` | Never examined. | 23.1% | |
| | `HAIKU`, `LLM` | The model could not tell, or its answer was not accepted. | 6.4% | |
| | `DS_PATENT` | DS link, name never shown to the model. Set aside after testing. | 0.1% | 79.0% (100) |
| | `DS_PATENT_UNANCHORED` | DS link whose firm label does not fit the name. | 0.3% | |
| | `DS_PATENT_EXT`, `DS_PATENT_KEY`, `DS_PATENT_KEY_EXT`, `DS_PATENT_BACK`, `DEAL_RULE` | A rule that extended or borrowed a DS link. Set aside after testing. | 0.3% | 67–83% (small samples) |
| | `PRE_IPO` | A rule-based link dated before the firm's IPO. | <0.1% | |

To accept a source that we set aside, take the gvkey from `basis` (`candidate gvkey 010243 (SYNTEX CORP); ...`).

## Citation

If you use the PAD tables or the Compustat link, please cite the technical report:

> Bowen, Donald E., III, and William Mann. 2026. "The USPTO Patent Assignment Dataset, 1980–2025:
> A Rebuild from the Assignment Backfile, and a Link to Compustat Firms." Technical report.
> https://github.com/donbowen/PAD-from-PASYR

```bibtex
@techreport{bowenmann2026pad,
  title  = {The {USPTO} {Patent Assignment Dataset}, 1980--2025: A Rebuild from the Assignment
            Backfile, and a Link to {Compustat} Firms},
  author = {Bowen, III, Donald E. and Mann, William},
  institution = {Lehigh University and Emory University},
  year   = {2026},
  url    = {https://github.com/donbowen/PAD-from-PASYR}
}
```

The link starts from the patent-to-firm data of Dyèvre and Seager, released under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). They ask users to cite their working paper, so please cite it too:

> Dyèvre, A. & Seager, O. (2023). "70 Years of Patents Matched to Compustat Firms: Methodology and Insights
> About Firm Heterogeneity." Working paper. https://github.com/arnauddyevre/compustat-patents

```bibtex
@unpublished{dyevreseager2023,
  title  = {70 Years of Patents Matched to {Compustat} Firms: Methodology and Insights About
            Firm Heterogeneity},
  author = {Dy{\`e}vre, Arnaud and Seager, Oliver},
  year   = {2023},
  note   = {Working paper, \url{https://github.com/arnauddyevre/compustat-patents}}
}
```

## In this repository

| path | contents |
| --- | --- |
| [`docs/construction.md`](docs/construction.md) | Each step of the link, with its rules and thresholds |
| [`docs/known_issues.md`](docs/known_issues.md) | Errors and limits we know of, with fixes where we have them |
| [`docs/prompts.md`](docs/prompts.md) | The two questions put to the language model, verbatim |
| [`validation/`](validation/) | The labeled sample, the labelers' brief and the scores |
| [`LICENSE`](LICENSE) | MIT license |

The data are in the [release](https://github.com/donbowen/compustat-pad/releases/tag/v2.1), not in git. This
repository does not include the build code or the inputs. Several inputs (Compustat, SDC, and the
WRDS SEC link table) are licensed. Compustat financials are not included: merge your own on gvkey.

Found an error? Please [open an issue](https://github.com/donbowen/compustat-pad/issues) with the `rf_id` or
`pad_name`, and the evidence.
