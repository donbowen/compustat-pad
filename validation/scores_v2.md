# v2.0 validation scores

Labels from rounds 1-3 whose claim is unchanged in v2.0 (`v1.0` column), plus a fresh random draw of v2.0 party-sides per stratum (`v2.0`). Precision = CORRECT / (CORRECT + SUCCESSOR + WRONG); UNVERIFIABLE excluded. 95% Wilson interval. Share = share of all v2.0 party-sides.

| stratum | share | labels v1.0 | labels v2.0 | C | S | W | U | n judged | precision | interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| LLM_CONFIRMED | 15.45% | 76 | 26 | 100 | 1 | 0 | 1 | 101 | 99.0% | 95%-100% |
| LLM | 4.25% | 75 | 29 | 94 | 6 | 3 | 1 | 103 | 91.3% | 84%-95% |
| LLM_OTHER | 4.51% | 36 | 71 | 92 | 2 | 10 | 3 | 104 | 88.5% | 81%-93% |
| DS_PATENT | demoted to UNRESOLVED | 0 | 107 | 79 | 4 | 17 | 7 | 100 | 79.0% | 70%-86% |
| HAIKU_CONFIRMED | 0.01% | 1 | 107 | 103 | 1 | 1 | 3 | 105 | 98.1% | 93%-99% |
| CLASS_RULE_NOT_LISTED | 33.75% | 12 | 97 | 108 | 0 | 0 | 1 | 108 | 100.0% | 97%-100% |
| LLM_NOT_LISTED | 9.12% | 50 | 60 | 104 | 0 | 1 | 5 | 105 | 99.0% | 95%-100% |
| HAIKU_NOT_LISTED | 1.06% | 13 | 94 | 100 | 0 | 3 | 4 | 103 | 97.1% | 92%-99% |
| LLM_OTHER_NOT_LISTED | 1.70% | 19 | 88 | 93 | 0 | 13 | 1 | 106 | 87.7% | 80%-93% |

- LISTED, weighted by share of party-sides: **95.7%**
- NOT_LISTED, weighted by share of party-sides: **99.3%**
