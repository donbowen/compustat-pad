# Prompts

These are the two questions put to the language model, verbatim. `{{ scenario.x }}` marks a field
filled in for each party. [construction.md](construction.md) explains where they fit (steps 6 and 7).

The models saw only what is in the prompt. They had no web access, and were not shown which rule proposed
a candidate or how many patents supported it.

## 1. Who owned the party, and when?

Asked about one `entity_id` (cleaned name) at a time. Claude Sonnet 5.5 ran at low effort. Claude Haiku 5.5 ran without extended thinking.

- `strings`: up to five spellings of the name, with the number of transfers of each.
- `locations`: up to two addresses from its records as assignee.
- `n_ee`, `n_or`, `years`: its transfers by side and by year.
- `candidates`: up to seven firms. Each line gives a letter, the gvkey, the firm's Compustat names, country, years of coverage,
  the date and reason its coverage ended, and up to four recorded deals.
- `fy`, `ly`: the first and last year in which the party appears.

```text
You are linking parties named in USPTO patent assignment records (patent sales and licences) to companies in Compustat, year by year. Decide, for each year this party appears, which Compustat company the party was, or was majority-owned by.

PARTY
Spellings in the assignment records (transactions): {{ scenario.strings }}
Address on its records: {{ scenario.locations }}
Role: buyer/licensee in {{ scenario.n_ee }} transactions, seller/licensor in {{ scenario.n_or }}
Transactions by year: {{ scenario.years }}

CANDIDATE COMPUSTAT COMPANIES (proposed by automated matching; any or all may be wrong)
{{ scenario.candidates }}

Conventions:
- A Compustat company keeps its identity through name changes; a rename is not a new company.
- A subsidiary, division or IP-holding company maps to the listed company that owned more than 50% of it in that year. A minority stake or a 50/50 joint venture is not ownership.
- An acquired company maps to its acquirer from the completion date of the acquisition. A company bought by a private-equity fund or other private buyer is NOT_LISTED from then, even if the fund's manager is itself listed.
- NOT_LISTED: in those years the party was not a listed company and was not majority-owned by one -- a private firm (including before its IPO or after a sale to a private buyer), a university, hospital, government body or national laboratory, an individual, or a private patent-holding vehicle.
- OTHER: the party was, or was majority-owned by, a listed company that is not among the candidates. Give that company's name.
- UNKNOWN: you cannot tell. Use this rather than guessing. A candidate needs a positive reason (you know the company, or the name and address make the identity plain), not merely a similar name. Names that differ in a distinctive word, in initials, or share only a generic root are different companies unless you know otherwise.
- The candidate names come from the same automated sources that proposed them, so a listed name is not confirmation.

Answer with JSON only, no other text:
{"party_type": "company" | "university" | "hospital" | "government" | "individual" | "other",
 "periods": [{"from": YYYY, "to": YYYY, "answer": "A" | "B" | ... | "NOT_LISTED" | "OTHER" | "UNKNOWN",
              "other_company": "name if OTHER, else empty",
              "start_event": "event that starts this period, with its date if known, else empty"}],
 "confidence": "high" | "medium" | "low",
 "reason": "one or two sentences"}
The periods must run from {{ scenario.fy }} to {{ scenario.ly }}, in order, without gaps or overlaps.
```

## 2. Which Compustat firm is the owner the model named?

Asked of Claude Sonnet 5.5 when the first answer was `OTHER` and the named firm did not match one gvkey by exact cleaned
name. The candidates are up to eight Compustat firms with similar names.

```text
Which Compustat company, if any, is "{{ scenario.name }}"? It was named as the owner of "{{ scenario.party }}" in {{ scenario.years }}.

Candidates (Compustat North America; found by name similarity, so most will be wrong):
{{ scenario.cands }}

Answer A, B, ... only if that candidate is the same company (under any of its names) or the listed company that wholly owned it in those years. Answer NONE if none is. Different initials, a different distinctive word, or a shared generic word mean a different company.
Answer with JSON only: {"answer": "A" | "B" | ... | "NONE", "reason": "one sentence"}
```
