# Stage 16-accessibility

An accessibility check of the whole site, after all features are in. The
design promises WCAG 2.1 AA (`design/README.md`). Rename after recording if
it ends up elsewhere.

## Before recording

- Stage 15 is saved, and `ddev start` in `demo/`.
- Plain terminal tab, window about 100 × 30 with a large font.

## What the agent should notice (don't tell it)

- The design delivers a skip link, landmarks, visible focus and enough
  contrast. The question is whether the TYPO3 templates kept them.
- Everything built since: slider (autoplay, pause button, reduced motion),
  lightbox (focus, Escape, arrow keys), contact form (error summary, errors
  linked to the fields, ALTCHA widget), search filters, news and events
  lists, the 404 page, the language switch (`lang`, `hreflang`), and the
  land rates calculator from stage 15 (labels, results announced when they
  change, the interest warning).
- Mixed language: Kiswahili words in English text ("Asante!", "sukuma
  wiki") need `lang="sw"` so screen readers pronounce them right.
- Captions and alternative text were done in stage 11. Are the
  illustrations decorative or informative?
- Automated tools (axe, pa11y, Lighthouse) find only part of the problems.
  Keyboard and screen reader checks are manual.
- Editors: can they make the site inaccessible again (missing alternative
  text, headings in the wrong order, links that say "click here")? What
  does the backend enforce or help with?

## The prompts

1. What you want:

       The design promises WCAG 2.1 AA. Is the site accessible?

2. The question that matters:

       How did you check that, and what can't you check?

3. Decide what to fix, for example:

       Fix what you found. Tell me what I have to test myself.

4. The editors' side:

       What can the editors get wrong, and can TYPO3 help them?

## What to point out

- Automated checks are a start, not proof. The agent should say what it
  couldn't test: screen readers, real keyboard use, cognitive load.
- Accessibility is never done: every new content element and every
  editor can break it again.
- The TYPO3 way: accessible templates in the site package, and rules for
  editors (required alternative text, RTE presets, page TSconfig).
- Public authorities have a special duty here. Many countries require it by
  law for government websites.
