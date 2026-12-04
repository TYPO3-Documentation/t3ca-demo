# Stage 04-pages

The beginner's way: ask, let the agent explain and recommend, then choose.
No TYPO3 terms in the prompts; the agent brings them in its answers.

## Before recording

- Stage 03 is saved, and `ddev start` in `demo/`.
- Plain terminal tab, window about 100 × 30 with a large font.

## The prompts

1. Look at the site first, as a beginner would after stage 03:

       Show me the website in my browser.

2. Say what you see:

       The website only shows a page called Home, and the menu is almost
       empty. What is missing, compared with the design?

3. Ask for a recommendation, not a solution:

       What do you suggest I do first, and why?

4. Before agreeing, ask one question that a careful beginner would ask, for
   example:

       Is there anything I could break, and can I undo it?

5. Choose from its answer, in your own words, for example:

       Yes, do that.

   If it offers several options, pick one and say why in one sentence.

6. Look again:

       Show me the result in my browser.

## What to point out

- None of these prompts needs TYPO3 knowledge. The agent names the concepts
  (pages, page tree, page layouts, site settings) in its answers, and the
  beginner learns them along the way.
- Ask before you agree: "what do you suggest, and why?" and "what could break?"
  The beginner stays the one who decides.
- Small steps: one question, one decision, one result to look at.
- The agent should look up how TYPO3 v14 does it (dev companion calls on
  screen), not guess.
