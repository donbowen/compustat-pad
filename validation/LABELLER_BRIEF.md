# Labeller brief: validation sample for the PAD name -> Compustat map

Each row is a party named in a USPTO patent assignment (a patent sale or licence) in a given
year, together with a claim about who that party was in that year. Your job is to check the claim
against real corporate history. Use web search. Judge the claim **at the transaction date**
(`record_dt`), not over the party's whole history.

## Columns you see

| column | meaning |
| --- | --- |
| `pad_name` | the party exactly as written in the assignment record |
| `year`, `record_dt` | the year and the date of the transaction |
| `side` | `ee` = the party received the patent (buyer/licensee), `or` = the party gave it (seller/licensor) |
| `claim` | what the map says about the party in that year |
| `gvkey`, `firm` | for a LISTED claim: the Compustat company the map says the party was, or was majority-owned by. `firm` shows its Compustat names and years. |

## Conventions the map follows (judge against these)

- **Subsidiaries map to their parent.** A subsidiary, division or IP-holding company maps to the
  listed company that owned more than 50% of it in that year. "GM Global Technology Operations"
  -> General Motors is CORRECT.
- **Renames are not changes.** A company keeps its identity through renames: Hewlett-Packard
  and HP Inc are the same gvkey.
- **Acquisitions move the party.** An acquired company maps to its acquirer from the completion
  date of the acquisition. Before that date it maps to itself if it was listed, or is NOT_LISTED
  if it was private.
- **What NOT_LISTED means.** No company in Compustat North America owned more than half of the
  party that year. This covers:
  - private firms, including before an IPO and after a sale to private equity;
  - universities, hospitals, government bodies and national labs;
  - individuals;
  - foreign companies listed only abroad (for example on the Tokyo exchange with no US listing).
  A minority stake or a 50/50 joint venture is not ownership.
- **Individuals.** A personal name (an inventor) is NOT_LISTED.

## Verdicts (write one per row)

| verdict | use when |
| --- | --- |
| `CORRECT` | The claim holds in that year. |
| `SUCCESSOR` | Right corporate family, wrong time. The gvkey is a later acquirer, or a former parent, of the party, but did not own it in that year. |
| `WRONG` | A different company, with no ownership link that year. Also a NOT_LISTED claim when a Compustat-listed company did own it, or a LISTED claim for a private, university or individual party. |
| `UNVERIFIABLE` | You cannot establish who the party was, or who owned it that year, after a reasonable search of a few minutes. Do not guess. |

**UNRESOLVED rows.** Some rows say "UNRESOLVED: say which listed company, if any, owned it
that year". For these:
- If no listed company owned it, write verdict `NOT_LISTED`.
- If one did, write verdict `LISTED_BY` and put the company in `true_owner`.
- If you cannot tell, write `UNVERIFIABLE`.

## Output

Write a CSV with columns `sample_id,verdict,true_owner,note`:
- `true_owner`: the real owner that year, whenever you know it.
- `note`: one short sentence with your evidence, such as "acquired by Seagate 2006-05-19 (press
  release)".

Be strict on dates. A party acquired on 2006-05-19 belongs to its acquirer for a record date of
2006-08-01, and to itself for 2006-03-01. If the record date falls within about a month of the
completion date, either answer is CORRECT; say so in `note`.
