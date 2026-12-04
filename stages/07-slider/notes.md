# Stage 07-slider

Planned as "what's next on the home page" with questions first. Recorded with
a single, confident prompt instead: after six stages the user knows what they
want.

## The prompt (as recorded)

    The tiles look good. Lets do the slides next

## What it built

- A "Slider" content element with its own slide records (TCA for the slide
  table, a backend preview, labels), and the editor group may use it.
- The three slides from the design, with their images as normal files in
  `fileadmin/user_upload/slides/`, so editors can replace them.
- `slider.js` in the site package: previous/next, dots, arrow keys, autoplay
  with a pause button. Autoplay stays off for visitors who prefer reduced
  motion, as the design's README asks. The agent did that unasked.

## What to point out

- The arc of the talk: careful questions in stages 01–04, choosing from
  suggestions in 05–06, a short instruction here. Ask again when something is
  new or risky.
- For web developers new to TYPO3: open the generated code briefly.
  - `Configuration/TCA/tx_mtosafisitepackage_slide.php`: the database schema
    and the admin form in one place.
  - `Resources/Private/Templates/Content/Slider.fluid.html`: Fluid, like
    Twig or Blade.
  - A content element is TYPO3's equivalent of a block.
- The dev companion was called many times: the agent looked up how TYPO3 v14
  does content elements and child records rather than guessing.
