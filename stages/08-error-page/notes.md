# Stage 08-error-page

A bug report instead of a feature: searching shows an error page. The agent
explains the cause before changing anything, and the conversation leads to
TYPO3's 404 handling. Rename after recording if it ends up elsewhere.

## Before recording

- Stage 07 is saved, and `ddev start` in `demo/`.
- Plain terminal tab, window about 100 × 30 with a large font.
- Try it yourself once: type something into the search box on
  https://demo.ddev.site/ and press Search. You get TYPO3's grey
  "Page Not Found" page.

## What is really going on (don't tell the agent)

- The form sends `/search?q=water`. TYPO3 rejects unknown query parameters
  without a valid `cHash` (a hash that protects the page cache), because
  `cacheHash.enforceValidation` is on in `config/system/settings.php`.
  So the request answers 404.
- Behind that: the Search page is empty, no search extension is installed.
- `errorHandling` in `config/sites/main/config.yaml` is empty, so visitors
  get TYPO3's default error page instead of one in the site's design.

## The prompts

1. The bug report, in the words of the tutorial ("explain before you change"):

       When I search for something on the website, I get an error page.
       Find the cause and explain it to me before you change anything.

2. When it explains the cHash, ask the web developer's question:

       Why does TYPO3 do that? I've never seen that in other systems.

3. Lead to the 404 handling, still only describing what you see. The agent
   should be the one to say "404 handling" and "site configuration":

       And that error page looks nothing like our site. Can it look like the
       rest of the website?

4. Decide, in your own words. Keep the search engine for its own stage:

       Yes, do the error page. Leave the search for later, I want to decide
       on a search engine separately.

5. Check it:

       Show me a page that doesn't exist in my browser.

## What to point out

- "Find the cause and explain it to me before you change anything" turns the
  agent from a fixer into a teacher. The prompt comes from the tutorial.
- The cHash is new to web developers coming from other systems, and the
  reason (protecting the page cache from arbitrary parameters) is worth a
  sentence on stage.
- The prompts only describe what a web developer sees: "an error page". The
  agent names the TYPO3 concepts. That's how the audience learns them.
- 404 handling lives in the site configuration (`errorHandling`): a TYPO3
  concept, per site, and it can point to a normal page that editors maintain.
- The search itself is a decision, not a bug fix, so it gets its own stage:
  "Which search engine do you suggest, and why?" from the tutorial.

## As recorded

1. when I click on the search button an error page appears
2. https://demo.ddev.site/apple-tree gives me the same error page
3. yes go ahead

Shorter and in the user's own words: testing a made-up URL is exactly what a
web developer does, and it led straight to the 404 handling.

Built:
- `q` added to `FE.cacheHash.excludedParameters` in the site package's
  `ext_localconf.php`, with a comment why. `/search?q=…` now answers 200; the
  Search page has no results yet, as no search engine is installed.
- A "Page not found" page in the site's design, with links to the home page
  and the search, set as the 404 handler in `config/sites/main/config.yaml`
  (`errorHandling`, `errorHandler: Page`). Editors can maintain it.
- It still answers with HTTP status 404, not 200. Worth a sentence for web
  developers.
