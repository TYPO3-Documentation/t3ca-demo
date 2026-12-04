# Stage 03-site-package

Follows "Ask first, then give a task" in the Getting Started tutorial:
https://github.com/TYPO3-Documentation/TYPO3CMS-Tutorial-GettingStarted/pull/919

## Before recording

- Stage 02 is saved, and Claude in `demo/` has the dev companion.
- `ddev start` in `demo/`.
- Plain terminal tab, window about 100 × 30 with a large font.

## The prompts (as recorded)

1. The question:

       How should I turn the static design in design/ into a TYPO3 v14 site
       package? What are the options, and which do you suggest and why?

   It offered three options: write the site package by hand (recommended),
   the Site Package Builder at get.typo3.org, or build on theme_camino.

2. The choice:

       go ahead with option 1

## What it built

`packages/mtosafi_sitepackage`: a site set, the five page layouts, Fluid
templates, header, footer and breadcrumb, and the designer's SCSS compiled to
CSS. The site uses it. No pages were created: the frontend shows only "Home"
with the installation's welcome text, so the menu, search and language switch
stay hidden. Stage 04 creates the pages.

## What to point out

- A question gets you the options and the reasons, so you decide. A command
  only gets you the AI's choice.
- The dev companion calls on screen: it looks up how TYPO3 14 does site sets,
  page layouts and Fluid, rather than relying on memory.
- The designer's SCSS was copied into the site package and is built there
  (`npm run build` in the package). A later design update has to be copied in
  again. Worth asking the agent about in a later stage.
- Only core, no third-party extensions.
- The components (slider, forms, calculator, search, login, news migration)
  each get their own later stage.
