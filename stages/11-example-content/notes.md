# Stage 11-example-content

Example content for the empty pages: text with images, so the site looks
like a site. Only the home page, the news, the search and the 404 page have
content so far. Rename after recording if it ends up elsewhere.

## Before recording

- Stage 10 is saved, and `ddev start` in `demo/`.
- Plain terminal tab, window about 100 × 30 with a large font.
- Click through the menu once: Revenue & payments, Land rates, Health, … are
  all empty.

## What the agent should notice (don't tell it)

- TYPO3 has a core content element for exactly this: "Text & Media"
  (`textmedia`). No new content element needed. Editors know it.
- There are hardly any images: `design/images/` has the logo and three
  slider SVGs. The agent has to decide where images come from: draw
  placeholders, generate them, or download stock photos. Downloaded photos
  need a licence, and every image needs alternative text.
- Captions and alternative text are two different things. In TYPO3 both sit
  on the file reference of the content element: "Description" is shown as
  the caption under the image, "Alternative text" is read by screen readers.
  Watch whether it fills both, and with different texts. A caption that
  repeats the alternative text is read twice.
- Does the site package's template render the caption (`figcaption`) at all?
  The design has no example of it, so the agent may need to style it.
- Mto Safi is fictional, so made-up text is fine here. On a real municipality
  site, invented fees, opening hours or legal statements would be dangerous.
  `design/docs/land-rates-calculation.md` has the real (fictional) rates, so
  the Land rates page should use them instead of inventing new ones.
- The design has its own pages for Land rates and Contact (calculator,
  contact form). Those are features, not example text: leave them for later.
- Since stage 05 the content ships in the site package (`data.xml`, seed
  scripts), and stage 10 made fresh installs work. Example content should go
  the same way, or it's lost on a fresh install.

## The prompts

1. What you see:

       The pages in the menu are all empty. Can you fill them with example
       content, text with images and captions, so we can see what the site
       will look like?

2. The one question worth asking here (images are new and risky):

       Where will the images come from?

   Choose from its answer in your own words.

3. Look:

       Show me the Land rates page in my browser.

4. If it hasn't said so:

       Is this content also there on a fresh install?

## What to point out

- The TYPO3 way: a core content element ("Text & Media") instead of building
  one. Ask "Is there something in TYPO3 for this already?" when in doubt.
- Captions vs alternative text: the caption is for everyone, the alternative
  text replaces the image for those who can't see it. TYPO3 keeps both per
  image use, so the same picture can have a different caption on each page.
- Images: licence and alternative text are the human's responsibility. An
  agent that downloads photos from the web without asking is a risk.
- Example content on a fictional site is harmless. On a real one, every fee,
  date and promise has to come from the municipality. The docs folder is the
  source of truth, not the agent's imagination.
- Content that ships in the package survives a fresh install (stage 10).

## As recorded

1. The pages in the menu are all empty. Can you fill them with example
   content, text with images, so we can see what the site will look like?
2. pictures need a lightbox where you can see them full size after a click
3. We also need subtitles for the images
4. Put multiple images on one page to test it out

The beginner added wishes one by one, as a client would. The image question
wasn't needed: the agent drew its own SVG illustrations (16 files in
`Build/Initialisation/images/`), so there's no licence question.

Built:
- Every page gets a core "Text & Images" element (`textpic`), most also a
  table, list or subpage menu. Texts are made up for the fictional
  municipality; Land rates follows `design/docs/land-rates-calculation.md`.
- Lightbox: own small script (`lightbox.js`, a `<dialog>`), hooked into
  fluid_styled_content's "Enlarge on click" by overriding one partial
  (`Media/Type/Image`). "Enlarge on click" is on by default for new elements
  (TCAdefaults). Labels in `frontend.xlf`. Keyboard: Escape, arrow keys,
  focus returns to the link.
- Captions: "Captions are already part of fluid_styled_content", the image's
  "Description" field. It only added captions and a style. Captions and
  alternative text differ, e.g. alt "Two market stalls with fruit and
  vegetables", caption "Mangoes, tomatoes and sukuma wiki at the central
  market."
- A four-image gallery "Impressions of Mto Safi" on Trade & tourism,
  tested with previous/next in headless Chrome.
- Shipped in `data.xml` via a new seed script `seed-pages.php`; the editors
  got a file mount for the images.

Worth pointing out:
- The TYPO3 way twice: a core content element, and the caption that was
  already there. The agent said so instead of building it.
- It tested in a real browser (headless Chrome over the DevTools protocol)
  and said what it did not test: wrapping from the last image to the first,
  and the fresh install (needs `ddev delete`, which wipes the database).
- Each wish was small; the agent kept the seed script and `data.xml` in sync
  every time.
