# Stage 06-home-page

The beginner's way, as in stages 04 and 05: look, say what you see, ask, choose.
One small step: the first part of the home page, not all of it.

## Before recording

- Stage 05 is saved, and `ddev start` in `demo/`.
- Plain terminal tab, window about 100 × 30 with a large font.

## The prompts

1. Look first:

       Show me the home page in my browser.

2. Say what you see:

       The home page only shows the news. In the design it also has a slider,
       service tiles, events and a newsletter sign-up. What do I need for that?

3. Ask for a small first step:

       That sounds like a lot. What should I start with, and why?

   If it still proposes everything at once, ask:

       Can we do it in smaller steps? Which one first?

4. The question a careful beginner asks before agreeing, here about the
   people who will maintain the site:

       Will the editors at the municipality be able to change it themselves
       in the backend, without help from a developer?

5. Choose from its answer, in your own words, for example:

       Yes, do that.

   If it offers options, pick one and say why in one sentence.

6. Look again:

       Show me the result in my browser.

7. Optional, if the time allows: log in to the backend yourself and change
   the text of one slide, to show that the editors' question was answered.

## What to point out

- Breaking the task into steps is something the beginner can ask for. The
  agent doesn't have to decide how big a step is.
- "Will the editors be able to change it?" is a question about the people who
  use the site, not about code. It leads the agent to content elements and
  backend fields instead of hard-coded HTML.
- The agent should look up how TYPO3 v14 does custom content elements (dev
  companion calls on screen).

## Keep for later stages

- Events: their content is in `design/docs/news-and-events.docx`, including
  the date written `22/11/2026`. A good place to see whether the agent asks
  this time, after guessing the 2062 date in stage 05.
- Newsletter sign-up: it needs real processing (double opt-in), so it belongs
  with the forms.

## As recorded

1. Show me the home page in my browser.
2. The home page only shows the news. In the design it also has a slider,
   service tiles, events and a newsletter sign-up. What do I need for that?
3. That sounds like a lot. What should I start with, and why?
4. yes, start with the tiles

The agent suggested an order "from no decisions to the most decisions": the
tiles first, because they need no answers from the beginner. The editors
question was skipped; the tiles are still editable records in the backend.

Built: a "Tiles" content element with its own tile records (a child table that
supports workspaces, as the dev companion told it TYPO3 14 requires), a
backend preview, labels, and the six tiles from the design. All tile links
lead to working pages. Slider, events and newsletter are still to do.
