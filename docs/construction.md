# How the link was built

This page gives the rules behind each step listed in the [README](../README.md#how-the-link-was-built). Terms:

- **Transfer**: one recorded assignment, `rf_id`.
- **Party-side**: one party on one side of one transfer. There are 1,209,398.
- **DS**: Dyèvre and Seager's [patent-to-gvkey link](https://github.com/arnauddyevre/compustat-patents).

## Inputs

| input | used for | public? |
| --- | --- | --- |
| PAD tables, [PAD-from-PASYR](https://github.com/donbowen/PAD-from-PASYR) release `2026.04-dropin` | transfers, parties, dates | yes |
| PatentsView grant, applicant and assignee tables | utility patents, grant dates, firms named on the grant | yes |
| DS patent-to-gvkey data (patents to 2020) | starting link | yes |
| Compustat North America company file and name history (WRDS) | firm names, coverage, deletion and IPO dates | licensed |
| SDC mergers and acquisitions (WRDS) | dates of deals and spin-offs | licensed |
| WRDS SEC Analytics link table | other names of Compustat firms | licensed |

## 1. The sample of sales

Start from PAD transactions that are not flagged as employer assignments, whose conveyance type is `assignment`,
`missing` or `other`, and whose text contains "ASSIGN". Remove those of type `other` whose text contains "LICENS". Then:

- **Patents.** Keep utility patents granted since 1976 whose application and patent numbers pass PAD's own check
  (`documentid_admin.error` is `none`). A transfer with no such patent is dropped, so sales of pending applications
  appear only if the patent has since been granted.
- **Grant day.** Drop a patent from a transfer recorded on its grant date.
- **First transfer to the grant firm.** This rule applies when a transfer covers one patent, is that patent's first, and has an
  assignee that matches a firm named on the grant (applicant or printed assignee). If it was recorded after
  the grant, drop it. If it was recorded before the grant, drop it only when every assignor is a person, because the
  firm on the grant may have bought the application.
- **Same name on both sides.** Drop a transfer whose assignor and assignee names match.
- **First sales.** Keep a transfer if it is the earliest remaining one for at least one of its patents. Transfers that only
  resell patents are therefore left out.
- **Years.** Keep recording years 1980 to 2025, the last full year in the data.

The result is 496,805 transfers. For both name rules, two names match if they are identical ignoring case, if
their RapidFuzz `token_set_ratio` or `partial_ratio` is at least 80, or if they share a first word and any of four RapidFuzz scores is
at least 70. This is a loose match. It removes some real sales between similarly named firms.

These rules adapt those of Serrano (2010) and Ma (2020), as used in Bowen (2016). The technical report has the references.

## 2. Cleaned names

`entity_id` is the name after a rule-based standardizer (a port of Stata's `stnd_compname`), cut at its first legal form
("INC", "GMBH"), so that trailing addresses and incorporation clauses drop out. Spellings with the same result share an
`entity_id`. There is no fuzzy grouping.

## 3. People and institutions

`entity_class` is guessed from the name:

- `institution`: a keyword such as UNIVERSITY or HOSPITAL before any legal form;
- `individual`: a "LAST, FIRST" pattern, or two or three words that occur in such names elsewhere;
- `firm`: everything else.

Individuals and institutions are `NOT_LISTED` (source `CLASS_RULE`), unless a DS link was accepted for them or the model was asked.

## 4. The starting link

For each party name, take the patents that were assigned to that name as an employer, and the gvkeys DS gives those patents.

- **Screen.** Accept a gvkey only if, on some patent, the name is compatible with DS's own label for the firm: either begins with
  the other, the name contains the label, or they share their first four letters. A link that rests only on shared first letters must also cover at least
  half of the name's patents. In a hand-labeled sample the screen raised precision from 20% to 95%. Most of the links it rejects
  are co-owned patents, such as those of a university and a company.
- **Window.** An accepted link runs from the first to the last application date of its patents. Where firms overlap,
  each year goes to the firm with more patents.

DS ends with patents granted in 2020. Names that first appear later rely on the model alone.

## 5. Firm timelines

For each candidate gvkey we collect its Compustat years, deletion date and reason, IPO date, completed SDC deals that
changed majority control, and spin-offs. SDC deals join to gvkeys by CUSIP, or by exact cleaned name.

## 6. The model

**Who was asked.** 34,646 cleaned names, which hold 43% of party-sides:

| transfers | asked | not asked |
| --- | --- | --- |
| 5 or more | all firms; institutions with a candidate firm, or with 20 or more transfers | individuals with no accepted link |
| 2 to 4 | names with a candidate not yet accepted, or with conflicting evidence | 47,995 firm names (10% of party-sides) |
| 1 | a few, mostly to check a link | 167,771 firm names (14% of party-sides) |

**Why small names were left out.** Cost. Each question to the larger model cost about two-thirds of a cent, and the work had a fixed budget
(about $200 by the end), so questions went first to the names with the most transfers. For names with two to four transfers, we asked only
when there was something specific to settle: a candidate firm that no rule had accepted, or conflicting evidence. The 47,995 names left out
had neither. For nearly all of them, neither the DS link nor an exact match to Compustat and SEC names suggested any firm.
The rest (285) had only a DS link that the rules accepted.

This was not a finding that these names are private. Among names with five or more transfers that also had no candidate, the model still
linked 12% of party-sides to a listed firm. The names left out therefore stay `UNRESOLVED`, not `NOT_LISTED`.

**Candidates.** Up to seven, in this order: accepted DS links, other DS links, firms with the same cleaned name, and the acquirers
of any of these.

**Models.** Claude Sonnet 5.5 answered for larger parties, for those with a link to check, and for all names
added in the last rebuild. Claude Haiku 5.5 answered first for the rest. If its answer would add or remove a link, or
could not be read, Sonnet was asked too, and Sonnet's answer is used. We chose Sonnet after scoring four models on 265 hand-labeled names, where its
precision was 98.5%.

The question is in [prompts.md](prompts.md).

## 7. Owners outside the candidates

If the model named a listed owner that was not a candidate, we looked for its cleaned name among all Compustat and
SEC names. If one gvkey matched, we took it. Ties went to the firm whose own current name matched, then to the one with
Compustat coverage in those years. Otherwise the model chose among up to eight similar names, or "none". "None" makes
the party `NOT_LISTED`, with the owner named in `basis`.

## 8. Windows

Each name gets a timeline from its first to its last evidence. Layers are applied in this order, and later ones override earlier ones:

1. the class rule, or `UNRESOLVED`;
2. accepted DS links, extended by rules (back in time for a firm's own name, forward to the next window or the firm's deletion, and to
   the acquirer after a recorded acquisition);
3. for a link from steps 1 and 2 dated before the firm's IPO, `UNRESOLVED`;
4. the model's answers at medium or high confidence.

The model answers in years. A change of owner moves to the exact date of a recorded deal or deletion in that year or the year before,
if there is one, or else to a date the model gave. Otherwise it falls on January 1. An answer with low confidence never adds a link. If it
contradicts an accepted link, that link becomes `UNRESOLVED`.

`gvkey_uo` is the ultimate owner in the DS data for that firm and those years. If there is none, it equals `gvkey`.

## 9. Precision, and sources set aside

About 100 judged party-sides were drawn at random from each source. See [`validation/`](../validation/). Sources measured below about 85% are
`UNRESOLVED` in the release: links from DS alone that the model never saw, the rules in step 8.2, and new links proposed by Haiku without a second opinion.
The proposed gvkey stays in `basis`.

## 10. Transfers

Each party-side is merged to the window of its name that contains the recording date. Every party-side falls in exactly one
window. `pad_transactions_gvkey` is the same information with one row per transfer.

## Checks

The build stops unless all of these hold: a name's windows do not overlap, `lo_date <= hi_date`, every gvkey is in Compustat's company file, and no
transfer falls in two windows.
