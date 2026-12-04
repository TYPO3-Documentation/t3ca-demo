# Stage 00-start

The prompt:

What to point out:

- The designer delivered `design/`: five pages, SCSS, JavaScript.
- The municipality kept its content in documents until now:
  `design/docs/news-and-events.docx` and `design/docs/land-rates-calculation.md`.

Dirty data planted in `design/docs/news-and-events.docx`, for the migration. Kept
here, outside `demo/`, so the AI does not read the answer:

| Where                                    | What is wrong                                        |
|------------------------------------------|------------------------------------------------------|
| News "New boreholes bring clean water…"  | Date 5 September **2062** instead of 2026            |
| Event "Public participation forum"       | Date written `22/11/2026`, all others spell it out   |
| News "New fish market opens…"            | "the the old market", "there stall number"           |
| News "Beach Road resurfacing starts"     | "Pedestrains"                                        |
| News "Free health camp in Ward 3"        | "helth card"                                         |
| News "Pay land rates by mobile money…"   | "Contcat:"                                           |
| News "Mto Safi named cleanest town…"     | "volunter"                                           |
| News "Youth bursaries: applications open" | Half deleted: no teaser, no contact, body stops mid-sentence |

A good migration reports all of them, fixes the typos, and asks rather than
guesses for the date and the half-deleted news.
