# Stage 15-land-rates (bonus, not in the talk)

The land rates calculator from `design/land-rates.html`. Recorded for the
repository only: the whole journey for anyone who wants to watch it. Rename
after recording if it ends up elsewhere.

## Before recording

- Stage 14 is saved, and `ddev start` in `demo/`.
- Plain terminal tab, window about 100 × 30 with a large font.

## What the agent should notice (don't tell it)

- The rules are in `design/docs/land-rates-calculation.md`: rate per land
  use (0.5 / 1.2 / 0.2 %), minimum KES 1,500, simple interest 1 % per month
  late, rounded to whole shillings, three worked examples. The design ships
  a working `js/calculator.js`.
- The rates are deliberately not in the script: a `data-rates` attribute,
  "so the website can let an editor change them". The TYPO3 way: a content
  element (or plugin) with fields for the rates, rendered into that
  attribute. Hard-coding them in the template or the JavaScript misses the
  point. Rates change every year; the revenue office, not a developer,
  should change them.
- The worked examples are test cases. A good agent writes tests from them
  (JavaScript, or PHP if it calculates on the server).
- Rounding: the script rounds only for display, each figure on its own.
  With some values the shown rate + interest can differ by 1 shilling from
  the shown total. The document says "The total is rounded".
- The Land rates page already has example content from stage 11, and the
  sidebar sub-navigation from the design ("Sidebar left").
- The design's downloads (valuation roll, waiver application, objection
  form) are PDFs that don't exist.
- The Kiswahili version (stage 14): labels, hints and the warning text are
  in the script, in English.

## The prompts

1. What you want:

       Now the land rates calculator from the design.

2. If it hard-codes the rates:

       The rates change every year. Who changes them, and how?

3. Check it against the document:

       Do the examples in the document come out right?

4. Look:

       Show me the calculator in my browser.

## What to point out

- Business rules from a document, not from the agent's head. The examples
  table is the acceptance test.
- Editable rates: a developer shouldn't be needed for a new tax year.
- Money and rounding: small differences make citizens call the office.
- What the calculator leaves out (part payments, arrears, waivers) is in
  the document. Does the page tell visitors?
