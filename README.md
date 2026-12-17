# What would make a paper recommendation explainable?

[Open the discovery interface](https://github.com/thechenyuzhang/research-paper-recommender-sys) · **Proposed API example**

A reader asks for work on “feedback” and “programming.” Before implementing a ranking service, a reviewer could try this tiny fixture with a transparent rule. Award one point per distinct query term present in the title, ignoring case. Break ties by ID.

| Fictional paper | Matched terms | Score |
| --- | --- | ---: |
| P02 · Feedback in programming labs | Both | 2 |
| P01 · Writing feedback | feedback | 1 |
| P03 · Programming with loops | programming | 1 |

The expected order is `P02, P01, P03`. For an unrelated query the service would return an empty list. This exercise exposes an immediate limitation. A strong paper on “formative code review” could score zero.

The repository holds the proposed contract only. The linked dashboard uses sample rows. There is no runnable ranking service or measured retrieval quality here.
