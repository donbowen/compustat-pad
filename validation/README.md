# Validation sample

| file | contents |
| --- | --- |
| `labels_v2.1.csv` | 988 labeled party-sides |
| `scores_v2.md` | Precision by source, with 95% intervals. The report's precision figures come from here. |
| `LABELLER_BRIEF.md` | The instructions given to the labelers |

**How it was done.** Party-sides were drawn at random within each source, until each had about 100 judged labels (935 in all, plus 26
that could not be verified). The other 27 rows are `UNRESOLVED` party-sides labeled to see what that status holds. The labelers saw the party, date and claim, but not the source. They
judged the claim **on the date of the transfer**.

**Who labeled.** AI agents (Claude, with web search), not people. The model named in our records for the v2.0 labels is Claude
Opus 5.5. The link itself comes from smaller Claude models without web access. Both come from the same developer, so
they may share blind spots.

**What to keep in mind**

- Personal names, and many universities and government bodies, were judged from the name alone, without a search, as the brief allows. This covers nearly all of
  the `CLASS_RULE` labels, so its 100% is a check on the rule's logic more than on ownership.
- Three verdicts (`sample_id` 3379, 3393 and 3659) were changed from `WRONG` to `CORRECT` after labeling. The labeler had confirmed the firm, but had treated
  a foreign firm with a Compustat North America gvkey as unlisted.
- `DS_PATENT` was `LISTED` when labeled. Because of its score (79%) it is `UNRESOLVED` in v2.1.

## Variables in `labels_v2.1.csv`

| variable | description |
| --- | --- |
| `sample_id` | Row ID |
| `round` | `v2.0`: drawn from the current build. `v1.0`: labeled for an earlier, unreleased build, and kept because the claim had not changed. |
| `status`, `source`, `gvkey` | The claim that was judged |
| `pad_name`, `side`, `rf_id`, `record_dt` | The party-side |
| `verdict` | `CORRECT`; `SUCCESSOR` (right corporate family, wrong date); `WRONG`; `UNVERIFIABLE`. For `UNRESOLVED` rows: `NOT_LISTED`, `LISTED_BY` or `UNVERIFIABLE`. |
| `true_owner`, `note` | The owner the labeler found, and the evidence. Notes on personal names are replaced by "personal name". |

Precision is `CORRECT / (CORRECT + SUCCESSOR + WRONG)`.
